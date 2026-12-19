---
title: "Reliable Draft Persistence in Kotlin & KMP: Avoiding Race Conditions with PersistedStateStore"
date: 2026-12-20T00:19:06+08:00
slug: "kmp-draft-saving-best-practice"
description: "How ImLog eliminates race conditions, lost writes, and redundant I/O when saving text, voice, and quote drafts with Kotlin Coroutines, StateFlow, and Mutex."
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

<!-- Summary -->

In input-heavy apps like messaging clients, note-taking tools, and social composers, "auto-save drafts to the local database" sounds like a 10-line task. In production, however, once **async initialization, rapid taps, send-and-clear, screen exit, and write failures** collide, naive implementations quickly produce subtle, hard-to-reproduce data corruption.

Based on real-world lessons from building ImLog, this article walks through:
1. Common race conditions and pitfalls in draft-to-DB synchronization
2. A comparison of common approaches and their trade-offs
3. A clean, reusable best practice: `PersistedStateStore`

<!--more-->

<!-- Body -->

{{< callout icon="!" type="warning" border="true" >}}

This post was compiled from conversations with Gemini 4 Hydrogen during development and generated entirely by Gemini Helium.

{{< /callout >}}

## 1. Common Pitfalls in Draft Synchronization

Whether you are persisting a text draft, a quoted message ID, or a voice recording draft, simply calling `launch { repository.save(value) }` on every change exposes at least six classic issues:

### 1. Out-of-Order Writes (The Sneakiest Bug)
Suppose a user quotes message `A` (launching coroutine 1) and immediately cancels the quote to `null` (launching coroutine 2). Without serialization, coroutine 2 can finish first and write `null`, while coroutine 1 finishes later and overwrites it with `A`. Now **in-memory state is `null`, but the database holds `A`**—a ghost draft resurrects the next time the user opens the screen.

### 2. Overwriting Existing Drafts During Initialization
Before the old draft finishes loading from the database, in-memory state typically starts empty (`null` or `""`). If auto-save or exit logic fires during this window, it silently wipes the valid draft stored in the database.

### 3. Lost Writes on Screen Exit (Coroutine Cancellation)
If auto-save runs in `viewModelScope` and the user navigates back while a change is still inside a `debounce` window (or mid-flight), `viewModelScope` is cancelled and the last edit is lost. Worse, if a database transaction commits just before resumption and cancellation hits on resume, the database is updated while your in-memory `lastPersistedValue` stays stale.

### 4. Redundant I/O from `null` vs. `""`
Missing database rows often come back as `null`, whereas UI inputs (such as Compose `TextFieldState`) represent an empty input as `""`. In Kotlin, `"".contentEquals(null)` evaluates to `false`. Comparing them naively causes an unnecessary empty-string write even when the user opens a screen and leaves without typing a single character.

### 5. Send-and-Clear Fighting with Auto-Save
Consider a text composer:
- `startAutoSave` is asynchronously writing `"hello"` to the database.
- The user hits **Send**, which clears the input and kicks off another coroutine to write `""`.
- Each path updates its own `lastSavedText` independently, racing to overwrite both the database and the cached baseline. The result: sent messages occasionally reappear as drafts.

### 6. Stale Baseline After Write Failures
If you update `lastSavedText = newValue` *before* the database write actually succeeds, a failed SQLite write leaves your cache lying. Subsequent `close()` calls or auto-save ticks assume the value is already persisted and skip retrying, silently losing the draft.

---

## 2. Comparing Possible Solutions

| Approach                                | How It Works                                                       | Pros                                                                             | Cons                                                                                                    |
| :-------------------------------------- | :----------------------------------------------------------------- | :------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------ |
| **1. `launch` per change**              | Fire a coroutine calling `repo.save()` on every edit               | Minimal code                                                                     | Out-of-order overwrites, lost writes on exit, no coalescing                                             |
| **2. `debounce` only**                  | `snapshotFlow { text }.debounce(500ms)`                            | Cuts down high-frequency I/O                                                     | Doesn't stop send/auto-save races or lost edits on immediate exit                                       |
| **3. Manual `Mutex` + version flags**   | Hand-roll locks, `generation` counters, and `lastSaved` per holder | Fixes ordering                                                                   | Boilerplate duplicated across holders; easy to forget `NonCancellable` or failure handling              |
| **4. `Channel` / `Actor` queue**        | Push every write command into a single-consumer queue              | Strictly ordered                                                                 | Piles up stale intermediate states (`A -> B -> C -> A` performs 4 DB writes)                            |
| **5. Atomic CAS + `Mutex` pull-latest** | See `PersistedStateStore` below                                    | **Strictly ordered, coalesces intermediate states, cancellation-safe, reusable** | Requires modeling transient/init states as `Skip`; high-frequency input still needs upstream `debounce` |

The core idea behind approach 5 boils down to a single rule:

> **In-memory state advances immediately and atomically. Persistence coroutines never carry historical snapshots—once a coroutine acquires the lock, it reads whatever the latest target value is right now and compares it against `lastPersistedValue`.**

---

## 3. Best Practice: `PersistedStateStore`

### Core Design Principles

1. **Explicit target semantics (`PersistTarget`)**:
   - `PersistTarget.Skip`: Used for initialization (`Initializing`) or transient in-flight states (such as voice `Sending`). **Triggers no writes and leaves the DB baseline untouched.**
   - `PersistTarget.Value(v)`: A concrete value to persist (`v == null` clears the record in the database).
2. **Non-blocking in-memory CAS**: All state changes flow through `tryTransition`, backed by `MutableStateFlow.compareAndSet`. The UI thread is never blocked by SQLite I/O.
3. **Serialized writes with automatic coalescing**: Every write executes under `appScope` + `NonCancellable + Dispatchers.IO`, serialized by a `Mutex`. If state flips `null -> A -> null` rapidly, the first coroutine acquires the lock, sees `null == lastPersistedValue`, and performs **zero DB writes**.
4. **Failure-safe baseline**: `lastPersistedValue` is updated *only* after `persist(target.value)` succeeds, so any later transition or explicit `persistLatestNow()` naturally retries.

### Data Flow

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

### Reference Implementation (Kotlin)

```kotlin
sealed interface PersistTarget<out P> {
  /** Not ready (e.g., Initializing) or transient (e.g., Sending) — skip persistence */
  data object Skip : PersistTarget<Nothing>

  /** Target value to persist (null clears the record in DB) */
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

  /** Called once after loading from DB to establish the baseline without triggering a write */
  suspend fun markInitialized(
      initialState: S,
      initialPersistedValue: P?,
  ) {
    dbPersistMutex.withLock {
      lastPersistedValue = initialPersistedValue
      _state.update { initialState }
    }
  }

  /** Atomic CAS transition; asynchronously persists if the persist target changed */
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

  /** Suspending update that waits until the latest state is persisted (for appScope + NonCancellable) */
  suspend fun updateAndPersist(nextState: S) {
    _state.update { nextState }
    persistLatestNow()
  }

  /** Waits for the latest state to finish persisting, always reading _state.value inside the lock */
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

> **Implementation tips:**
> - Ensure `MutableStateFlow.tryTransition` loops on `compareAndSet` (just like `update`) for lock-free thread safety.
> - Because `decide` may be retried under CAS contention, **keep it pure and side-effect-free**. Read the previous state from the returned `TransitionResult.Done.previous` instead of mutating a captured local variable.

---

## 4. Unifying Three Real-World Draft Types

With `PersistedStateStore`, all three draft types inside a chat composer share the exact same foundation:

### Case 1: Quoted Message Draft (Discrete, Nullable)
- `Initializing` → `PersistTarget.Skip`
- `Ready(quotedMessageId)` → `PersistTarget.Value(quotedMessageId)`
- On send success, `clearIfMatches(expectedId: MessageId)` runs via `tryTransition` so it **never wipes out a new quote** the user selected while the send transaction was in flight.

### Case 2: Voice Recording Draft (Complex Transient States)
- `Initializing` / `Sending` → `PersistTarget.Skip`
- `Idle` / `ActiveRecording.Holding` → `PersistTarget.Value(null)`
- `ActiveRecording.Locked` / `CommittedDraft` → `PersistTarget.Value(draft)`

Mapping `Sending` to `PersistTarget.Skip` is especially clean:
- **`CommittedDraft(d) -> Sending.Draft(d)`**: Skips writing; the database safely retains `d`.
  - On send success (`-> Idle`): performs exactly **1** `persist(null)`.
  - On send failure (`-> CommittedDraft(d)`): `d == lastPersistedValue`, performing **0** DB writes.
- **`Locked(active) -> Sending.Draft(d)`**: Skips writing so you never write `d` only to immediately overwrite it with `null` milliseconds later.

### Case 3: Text Draft (High-Frequency Typing + `debounce` + Exit Flush)
With Compose's `TextFieldState`, users edit `textFieldState` directly while `PersistedStateStore` tracks the target text to persist:
1. **Normalize empty values**: In `markInitialized`, convert `val normalized = initialDraftText.orEmpty()` so `null` and `""` never cause redundant I/O.
2. **Funnel all three triggers through one helper**:
   - `startAutoSave()`: `snapshotFlow { textFieldState.text }.debounce(500.milliseconds)` → `updatePersistTarget(...)`
   - Clear after send: `clearText()` → `updatePersistTarget("")`
   - `close()`: `updatePersistTarget(textFieldState.text.toString())`
   Even when `debounce` emits `""` 500ms after sending, `current.text == ""` immediately yields `TransitionDecision.Skip`.

---

## 5. Limitations and Trade-Offs

No pattern is a silver bullet—know where `PersistedStateStore` stops:

1. **Do not feed unthrottled high-frequency streams into it**
   Every meaningful `tryTransition` launches a coroutine on `appScope` to acquire the mutex. Discrete taps and `debounce(500ms)` text updates are trivial, but keystroke-by-keystroke or 30–60Hz streams would queue unnecessary coroutines.
2. **Not bulletproof against abrupt OS process death**
   With a 500ms debounce on text drafts, if the OS kills the process before either the debounce fires or `close()` runs, the last few hundred milliseconds of edits can still be lost—an intentional trade-off between I/O cost and durability.
3. **Cross-draft atomic transactions live in the domain layer**
   If multiple independent drafts must be cleared inside the **same** SQLite transaction, separate `PersistedStateStore` instances cannot coordinate that atomicity. Handle those clears directly inside your send `UseCase` transaction instead.

---

## Conclusion

Reliable client-side draft persistence isn't about clever coroutine tricks—it's about cleanly separating **atomic state advancement**, **serialized persistence**, **cancellation safety**, and **change deduplication** into one small, reusable abstraction. As long as your updates are discrete or debounced, `PersistedStateStore` handles nearly every "update memory now, sync DB later" state cleanly.

---

## Appendix: Companion Helpers

For direct copy-paste reuse, here are the atomic transition and coroutine helpers used by `PersistedStateStore`:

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
 * Atomically attempts to transition a [MutableStateFlow] to the next state.
 *
 * Note: Under contention, [decide] may be retried multiple times. Keep it pure,
 * side-effect-free, and exception-free.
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

And the two lightweight coroutine helpers (making sure `CancellationException` is never swallowed):

```kotlin
import kotlinx.coroutines.CancellationException
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.Job
import kotlinx.coroutines.launch

/** Like runCatching, but rethrows CancellationException to preserve structured concurrency */
inline fun <R> runSuspendCatching(block: () -> R): Result<R> =
    try {
      Result.success(block())
    } catch (e: CancellationException) {
      throw e
    } catch (e: Throwable) {
      Result.failure(e)
    }

/** Safely launches a coroutine, catching non-cancellation exceptions to avoid crashes */
inline fun CoroutineScope.launchCatching(
    crossinline onError: (Throwable) -> Unit = { /* log error */ },
    crossinline block: suspend CoroutineScope.() -> Unit,
): Job = launch {
  runSuspendCatching { block() }.onFailure(onError)
}
```