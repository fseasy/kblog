---
title: "客户端草稿同步到数据库的最佳实践：从竞态陷阱到 PersistedStateStore"
date: 2026-12-20T00:19:06+08:00
slug: "kmp-draft-saving-best-practice"
description: "ImLog 里需要保存文本、voice 和 QuotedMessageId 等状态到 db，这些状态保存看起来简单，但严格来看，却有非常多的竞态，需要仔细撰写。本文梳理了其可能的问题以及最佳实践方式。"
draft: false
image: 
math: true
license: CC BY-SA 4.0
comments: true
hidden: false

tags:
  - KMP
  - Kotlin
  - Coroutines
  - StateFlow
  - Draft-Saving
  - imlog
categories:
  - Android
---

<!-- 开始写作; 摘要开始 -->

在 IM、笔记、发帖这类重输入型应用里，“草稿自动保存到本地 DB”看起来是个只有十几行代码的小需求。但真到了生产环境，一旦把**异步初始化、快速连击、发送清空、页面退出、写库失败**这几种事件叠在一起，朴素的写法很快就会冒出各种诡异的数据错乱问题。

这篇文章结合实际踩坑经验，梳理一下：
1. 草稿状态同步到底会遇到哪些问题？
2. 常见的几种解法及优缺点对比
3. 一套可复用的最佳实践：`PersistedStateStore`

<!--more-->

<!-- 开始写作; 正文开始 -->

{{< callout icon="!" type="warning" border="true" >}}

本文整理自开发中与 Gemini 4 Hydrogen 的对话，并完全由 Gemini Helium 生成。

{{< /callout >}}

## 一、草稿状态同步可能会遇到的问题

假设我们要同步一份简单的草稿（比如文本、引用消息、语音草稿）。看起来只需要“状态变了就 `launch` 写一次 DB”，实际至少会遇到以下 6 个坑：

### 1. 并发写库乱序覆盖（最隐蔽）
用户先引用消息 `A`（触发协程 1 写库），紧接着取消引用变成 `null`（触发协程 2 写库）。如果两次写入没有串行化，协程 2 跑得快先落盘了 `null`，协程 1 后完成把 `A` 覆盖了回去——**内存是 `null`，DB 里却是 `A`**，下次进页面幽灵草稿又复活了。

### 2. 初始化阶段误覆盖 DB
页面刚打开、还没从 DB 读完旧草稿时，内存里的初始值通常是空的（`null` 或 `""`）。如果此时触发了自动保存或退出逻辑，就会把 DB 里本来好好的旧草稿给清空。

### 3. 退页面时协程被取消，草稿丢失
自动保存如果绑在 `viewModelScope` 上，用户改完草稿（尤其是还卡在 `debounce` 等待窗口内）立刻按返回退出页面，`viewModelScope` 被取消，最后一次修改永远不会落盘。更糟糕的是，如果写库**已经提交了一半**再被取消，还可能出现 DB 已更新但内存里的 `lastPersistedValue` 没推进。

### 4. `null` 与 `""` 导致的无效 IO
DB 里没有记录时读出来往往是 `null`，而输入框（如 Compose `TextFieldState`）空值则是 `""`。在 Kotlin 中 `"".contentEquals(null)` 是 `false`，如果直接判等，用户什么都没输入、打开页面又退出，也会多写一次无意义的空字符串到 DB。

### 5. 发送与自动保存打架
以文本草稿为例：
- `startAutoSave` 正在后台异步写 `"hello"`；
- 用户点发送成功，调用 `clearText()` 并启动另一个协程写 `""`；
- 两条路径各自维护 `lastSavedText`，写库完互相回写，轻则状态滞后，重则出现“发完消息退出再进，草稿还在”。

### 6. 写库失败后的脏缓存
如果内存里在**写库成功之前**就提前把 `lastSavedText = newValue` 改掉了，一旦本次 SQLite 写入抛异常，后续 `onClose()` 或下次检查就会误以为“已经保存过了”而不再重试，草稿就静默丢了。

---

## 二、可以有哪些解决办法？

| 方案                                     | 做法                                          | 优点                                              | 缺点                                                                   |
| :--------------------------------------- | :-------------------------------------------- | :------------------------------------------------ | :--------------------------------------------------------------------- |
| **1. 每次变更直接 `launch` 写库**        | 改状态就起协程调 `repo.save()`                | 写法最简单                                        | 乱序覆盖、退页面取消、无法合并中间态                                   |
| **2. 纯 `debounce` 防抖保存**            | `snapshotFlow { text }.debounce(500ms)`       | 减少高频 IO                                       | 依然解决不了发送清空与 `autoSave` 的竞态、退页面丢最后一次修改         |
| **3. `Mutex` + 版本号 / 标记位**         | 每个 Holder 手写锁、`generation`、`lastSaved` | 能解决乱序                                        | 逻辑分散在每个 Holder 里，极易漏写 `NonCancellable` 或失败回滚         |
| **4. `Channel` / `Actor` 单线程队列**    | 所有写命令塞进队列逐个消费                    | 严格保序                                          | 容易堆积过时中间态（如 `A -> B -> C -> A` 会老老实实写 4 次 DB）       |
| **5. 原子 CAS + `Mutex` 锁内拉取最新值** | 见下文 `PersistedStateStore`                  | **严格保序 + 天然合并中间态 + 抗取消 + 通用复用** | 需要约定“初始化态 / 悬空态”用 `Skip` 表示；高频流需外层先做 `debounce` |

其中方案 5 的核心思想其实非常简单，只有一句话：

> **内存状态负责“立刻且原子地推进”，落盘协程不携带历史快照参数——它只在抢到锁后，去读此刻内存中最新的目标值，并与 `lastPersistedValue` 比对。**

---

## 三、最佳实践：`PersistedStateStore`

### 核心设计原则

1. **三态区分（通过 `PersistTarget` 表达）**：
   - `PersistTarget.Skip`：状态正在初始化（`Initializing`）或处于悬空过渡态（如语音的 `Sending`），**不触发写库，也不改动 DB 基准**。
   - `PersistTarget.Value(v)`：需要落盘的目标值（`v == null` 表示清空 DB 记录）。
2. **内存 CAS 非阻塞**：对外统一用 `tryTransition` 基于 `MutableStateFlow.compareAndSet` 做原子状态迁移，UI 线程永远不会被 SQLite IO 卡住。
3. **落盘串行 + 合并中间态**：所有落盘操作运行在 `appScope` + `NonCancellable + Dispatchers.IO` 下，通过 `Mutex` 串行化。如果用户快速完成 `null -> A -> null`，第一个协程抢到锁时直接读到最新态 `null == lastPersistedValue`，**0 次 DB 写入**。
4. **失败不推进基准**：只有 `persist(target.value)` 真正成功后才更新 `lastPersistedValue`，下次变更或显式 `persistLatestNow()` 会自动重试对齐。

### 完整流转图

```text
  UI / Business Thread                  App Scope (IO + NonCancellable)
  ────────────────────                  ───────────────────────────────
  tryTransition(decide)
        │
        ├─▶ CAS update _state
        │
        └─▶ next is Value && prev != next
                  │
                  └─▶ schedulePersistLatest() ──▶ dbPersistMutex.withLock
                                                        │
                                                        ├─ read latest _state.value
                                                        ├─ Skip? -> return
                                                        ├─ value == lastPersistedValue? -> return
                                                        └─ persist(value)
                                                              └─ onSuccess: update lastPersistedValue
```

### 参考实现（Kotlin）

```kotlin
sealed interface PersistTarget<out P> {
  /** 尚未就绪（如 Initializing）或悬空过渡态（如 Sending）——不应该触发落盘 */
  data object Skip : PersistTarget<Nothing>

  /** 需要落盘的目标值（value 为 null 表示清空 DB 中的记录） */
  data class Value<P>(val value: P?) : PersistTarget<P>
}

class PersistedStateStore<S, P>(
    initialState: S,
    private val appScope: CoroutineScope,
    private val extractPersistTarget: (S) -> PersistTarget<P>,
    private val persist: suspend (P?) -> Unit,
    private val onPersistError: (Throwable) -> Unit = { Timber.e(it, "Failed to persist state") },
) {
  private val _state = MutableStateFlow(initialState)
  val state: StateFlow<S> = _state.asStateFlow()

  private val dbPersistMutex = Mutex()
  private var lastPersistedValue: P? = null

  /** 初始化加载完成后调用一次，建立落盘基准并离开 Initializing，不触发写库 */
  suspend fun markInitialized(
      initialState: S,
      initialPersistedValue: P?,
  ) {
    dbPersistMutex.withLock {
      lastPersistedValue = initialPersistedValue
      _state.update { initialState }
    }
  }

  /** 原子 CAS 状态迁移；若待持久化目标发生变化，自动异步触发最新值写库 */
  fun tryTransition(
      decide: (current: S) -> TransitionDecision<S>,
  ): TransitionResult<S> {
    val result = _state.tryTransition(decide)
    if (result is TransitionResult.Done) {
      val prev = extractPersistTarget(result.previous)
      val next = extractPersistTarget(result.current)
      if (next is PersistTarget.Value && prev != next) {
        schedulePersistLatest()
      }
    }
    return result
  }

  /** 适用于已经在 appScope + NonCancellable 内的挂起迁移（阻塞至落库完成） */
  suspend fun updateAndPersist(nextState: S) {
    _state.update { nextState }
    persistLatestNow()
  }

  /** 显式等待当前最新状态完成落库，锁内总是读取最新 _state.value 并跳过重复状态 */
  suspend fun persistLatestNow() {
    withContext(NonCancellable + Dispatchers.IO) {
      dbPersistMutex.withLock {
        val target = extractPersistTarget(_state.value)
        if (target !is PersistTarget.Value) return@withLock
        if (target.value != lastPersistedValue) {
          runSuspendCatching { persist(target.value) }
              .onSuccess { lastPersistedValue = target.value }
              .onFailure(onPersistError)
        }
      }
    }
  }

  private fun schedulePersistLatest() = appScope.launchCatching { persistLatestNow() }
}
```

> **实现小提示**：
> - `MutableStateFlow.tryTransition` 内部应当和 `update` 一样使用 `compareAndSet` 循环，确保多线程并发原子性。
> - `decide` lambda 在 CAS 竞争重试时可能被执行多次，因此**不要在 `decide` 里修改外部局部变量**，需要旧状态时直接读取返回的 `TransitionResult.Done.previous`。

---

## 四、三种典型草稿场景的统一接入

用同一套 `PersistedStateStore`，可以非常优雅地覆盖聊天输入框里的全部三种草稿：

### 场景 1：引用消息草稿（离散、可空）
- `Initializing` → `PersistTarget.Skip`
- `Ready(quotedMessageId)` → `PersistTarget.Value(quotedMessageId)`
- 发送成功清理时提供 `clearIfMatches(expectedId: MessageId)`，利用 `tryTransition` 保证**不会误清用户在异步写库期间新选的引用**。

### 场景 2：语音草稿（带复杂过渡态）
- `Initializing` / `Sending` → `PersistTarget.Skip`
- `Idle` / `ActiveRecording.Holding` → `PersistTarget.Value(null)`
- `ActiveRecording.Locked` / `CommittedDraft` → `PersistTarget.Value(draft)`

把 `Sending` 映射为 `PersistTarget.Skip` 是这套设计最舒服的地方：
- **`CommittedDraft(d) -> Sending.Draft(d)`**：`Skip` 不写库，DB 安全保留着 `d`；
  - 发送成功转 `Idle`：仅 1 次 `persist(null)`；
  - 发送失败退回 `CommittedDraft(d)`：`d == lastPersistedValue`，**0 次 DB 写入**。
- **`Locked(active) -> Sending.Draft(d)`**：`Skip` 避免了“先写 `d` 再立刻清成 `null`”的双重 IO。

### 场景 3：文本草稿（高频输入 + `debounce` + 退出兜底）
对于 Compose `TextFieldState`，用户直接编辑 `textFieldState`，`PersistedStateStore` 只负责同步“应该落盘的目标文本”：
1. **归一化空值**：`markInitialized` 时统一做 `val normalized = initialDraftText.orEmpty()`，彻底消灭 `null` vs `""` 的无效 IO。
2. **三处收口到一个入口**：
   - `startAutoSave()`：`snapshotFlow { textFieldState.text }.debounce(500.milliseconds)` → `updatePersistTarget(...)`
   - 发送成功清空：`clearText()` → `updatePersistTarget("")`
   - `close()`：`updatePersistTarget(textFieldState.text.toString())`
   这样哪怕发送完 500ms 后 `debounce` 再吐出一次 `""`，也会因为 `current.text == ""` 直接 `TransitionDecision.Skip`。

---

## 五、适用边界与权衡

没有银弹，`PersistedStateStore` 也有它明确的边界：

1. **不要直接接未经节流的高频流**
   每次有效的 `tryTransition` 都会向 `appScope` 派发一个协程去抢锁。对于离散点击或已经过 `debounce(500ms)` 的文本流毫无压力，但如果每敲一个字甚至每帧（30~60Hz）都直接调 `tryTransition`，会产生不必要的协程排队。
2. **不保证极端强杀下的绝对零丢失**
   例如文本草稿做了 500ms 防抖，在防抖窗口内App被系统强杀（连 `onCleared` / `close()` 都来不及跑），未刷入 DB 的那几百毫秒内容仍然会丢失——这是性能和实时性之间的正常权衡。
3. **跨字段复合事务需自行协调**
   如果多个独立草稿必须同时在**同一个** SQLite 事务中原子清空，单纯靠各自的 `PersistedStateStore` 是彼此独立的，这种情况更适合在领域层的发送 UseCase 事务里直接处理。

---

## 总结

实现客户端草稿同步，核心不是“想办法少写几行协程”，而是把**状态推进**、**持久化串行化**、**抗取消**和**去重/跳过**拆开并收口到一个小而清晰的抽象里。只要满足“离散或已防抖”的前提，`PersistedStateStore` 几乎可以覆盖你 App 里所有“内存先动、DB 跟上”的状态同步场景。


---

## 附录：完整配套工具函数

为了方便直接复用，以下是 `PersistedStateStore` 依赖的原子状态迁移工具：

```kotlin
import kotlinx.coroutines.flow.MutableStateFlow

sealed interface TransitionDecision<out T> {
  data object Skip : TransitionDecision<Nothing>

  data class Next<out T>(val state: T) : TransitionDecision<T>
}

sealed interface TransitionResult<out T> {
  data object Skipped : TransitionResult<Nothing>

  data class Done<out T>(val previous: T, val current: T) : TransitionResult<T>
}

/**
 * 原子地尝试将 [MutableStateFlow] 从当前状态迁移到下一个状态。
 *
 * 注意：并发竞争时 [decide] 可能会被重试执行多次，请确保其为无副作用的纯函数，且不要抛出任何异常！
 */
inline fun <T> MutableStateFlow<T>.tryTransition(
    decide: (current: T) -> TransitionDecision<T>,
): TransitionResult<T> {
  while (true) {
    val current = value
    when (val decision = decide(current)) {
      TransitionDecision.Skip -> return TransitionResult.Skipped
      is TransitionDecision.Next -> {
        if (compareAndSet(current, decision.state)) {
          return TransitionResult.Done(previous = current, current = decision.state)
        }
      }
    }
  }
}
```

文中用到的另外两个协程小工具（核心是保证不吞掉 `CancellationException`）：

```kotlin
import kotlinx.coroutines.CancellationException
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.Job
import kotlinx.coroutines.launch

/** 等价于 runCatching，但会重新抛出 CancellationException 以保持结构化并发 */
inline fun <R> runSuspendCatching(block: () -> R): Result<R> =
    try {
      Result.success(block())
    } catch (e: CancellationException) {
      throw e
    } catch (e: Throwable) {
      Result.failure(e)
    }

/** 在指定 Scope 中安全启动协程，捕获非取消异常避免崩进程 */
inline fun CoroutineScope.launchCatching(
    crossinline onError: (Throwable) -> Unit = { /* log error */ },
    crossinline block: suspend CoroutineScope.() -> Unit,
): Job = launch {
  runSuspendCatching { block() }.onFailure(onError)
}
```