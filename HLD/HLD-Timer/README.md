# HLD – Timer Management

> **Module:** `Timer` – `ModBusTimerMonitor`, `ModBusTimer`, `ModBusTimerState` (Backend Framework Layer)
> **Document type:** High-Level Design summary (Static View + Dynamic View)
> **Source diagrams:** `Static View/HLD-Timer.png`, `Dynamic View/*.puml`

> **Diagrams:** the sequence diagrams in this document are rendered from the PlantUML sources in `Dynamic View/*.puml` (PNG files next to each source). After editing a `.puml`, regenerate its image from this folder with:
> `plantuml -tpng -charset UTF-8 -pipe < "Dynamic View/<name>.puml" > "Dynamic View/<name>.png"`

---

## 1. Purpose

The **Timer Management** module provides a unified timing service for the whole application (Core, EventSystem, Thread Management, Services/Controllers, UI helpers).

It provides:

1. **Timer life cycle** – create, start, stop, pause, resume, refresh, restart and destroy timers identified by a `TimerId`.
2. **Thread affinity** – a timer can be attached to a specific `ModBusThread`, so its timeout callback runs in that worker’s event loop.
3. **Periodic and single-shot scheduling** – including a lightweight static *single-shot* API that needs no TimerId.
4. **Safe clean-up** – timers notify the monitor when destroyed so IDs can be recycled (temporary IDs return to a pool in CoMod).

---

## 2. Position in the Architecture (Static View)

![HLD-Timer Static View](Static%20View/HLD-Timer.png)

**Legend:** 🔴 Request flow · 🟢 Notify flow

### 2.1 Components

| Component | Role | Key responsibilities |
|---|---|---|
| **ModBusTimerMonitor** (Singleton) | Timer registry & entry point | Receives *Create / Destroy / Cancel / Stop / Resume / Restart* requests, validates `TimerId`, distinguishes **Main** vs **Temp** timers, limits the Temp-timer buffer (**max 100 active**), forwards requests to the right `ModBusTimer`, asks `ModBusThreadMonitor` to move timers to a thread, receives clean-up callbacks. |
| **ModBusTimer** | Timer instance (wraps `QTimer`) | Holds delay, timeout, callback and owner thread. Delegates behaviour to its **current state** (State pattern). Registers / unregisters timeout events in the owner thread’s event loop. Invokes the callback on expiry. |
| **ModBusTimerState** | State objects (`STOPPED`, `STARTED`, `PAUSED`) | Implement *Start / Stop / Pause / Resume / Refresh* actions for each state, compute delay / remaining time, set the Paused/Stopped flags. |

### 2.2 External collaborators

| Collaborator | Interaction |
|---|---|
| **Core – ModBusApplication / EventSystem** | Request timer operations; receive *Notify CallBack*. |
| **Service – Controller** | Request timer operations; receive *Notify CallBack*. |
| **ModBusThreadMonitor / ModBusThread** | Timers are *registered to a specified thread loop*; the thread creates a POSIX thread in the kernel and *notifies timeout events*. |
| **CoMod – Timer Algorithm** | Pool of **temporary TimerIds**; IDs are enqueued back on destruction. |
| **Kernel** | Underlying POSIX thread used by `ModBusThread`. |

---

## 3. Timer State Machine

```mermaid
stateDiagram-v2
    [*] --> STOPPED : create / init all states
    STOPPED --> STARTED : start()
    STARTED --> PAUSED : pause() (store remaining time)
    PAUSED --> STARTED : resume() (use remaining time)
    STARTED --> STOPPED : stop() / refresh()
    PAUSED --> STOPPED : stop() / refresh()
    STOPPED --> STOPPED : refresh() (update values only)
    STOPPED --> [*] : destroy()
```

| Action | Allowed from | Result |
|---|---|---|
| **Start** | `STOPPED` | → `STARTED`; computes delay interval (based on previous state); flags Paused/Stopped = false; if delay = 0 the job executes immediately, then `QTimer::start()` registers timeout event in owner thread. |
| **Stop** | `STARTED`, `PAUSED` | → `STOPPED`; if not paused, `QTimer::stop()`; Paused = false, Stopped = true; interval reset. |
| **Pause** | `STARTED` | → `PAUSED`; stores remaining time until timeout; `QTimer::stop()`; Paused = true, Stopped = false. |
| **Resume** | `PAUSED` | → `STARTED`; restarts with the **remaining time** (executes job first if remaining = 0). |
| **Refresh** `(newDelay, newTimeout)` | any valid state | Updates values; if `STARTED`/`PAUSED` → transitions to `STOPPED`. Timer always ends in `STOPPED`. |
| **Restart** `(delay, timeout)` | any valid state | = **Refresh** + **Start** → timer runs with the new values. |

Any action in a wrong state returns *Cannot <Action> on Current State*; an invalid state returns *Invalid State*.

---

## 4. Dynamic View – Scenarios

### 4.1 Create Timer
**File:** `Scenario-Create-Timer.puml` · **Input:** `(_TimerId, _delayed, _timeout, _pCallBack, _threadId)`

<!-- puml-image -->
![Sequence diagram – Create Timer](Dynamic%20View/Scenario-Create-Timer.png)


1. Validate `TimerId` → invalid ⇒ *error (invalid TimerId)*.
2. If **Temp Timer** → check Temp buffer; if **100 temp timers are active** ⇒ *Temp Timer buffer overflow*.
3. If TimerId **already exists** ⇒ return *success (already existed)* – idempotent.
4. Create and initialize `ModBusTimer` → failure ⇒ *creation failed*.
5. If `_threadId` valid → ask `ModBusThreadMonitor` to **attach the timer to the thread** → on success set owner ThreadId; if thread not found → warning log.
   *If `_threadId` is invalid / not existing, the timer runs in the caller’s thread.*
6. Set the **Cleaning Callback** → return success.

### 4.2 Schedule Periodic Timer
**File:** `Scenario-Schedule-Periodic-Timer.puml`
Same as *Create Timer*, plus: on creation the timer **initializes all states** and sets its current state to `STOPPED`; exceptions during creation are caught and returned as *error (exception message)*; the periodic timer is **stored** in the monitor.

<!-- puml-image -->
![Sequence diagram – Schedule Periodic Timer](Dynamic%20View/Scenario-Schedule-Periodic-Timer.png)


### 4.3 Schedule Single-Shot Timer
**File:** `Scenario-Schedule-Single-Shot-Timer.puml` · **Input:** `(_delayMs, _pCallBack, _threadId)` – no TimerId needed.

<!-- puml-image -->
![Sequence diagram – Schedule Single Shot Timer](Dynamic%20View/Scenario-Schedule-Single-Shot-Timer.png)


1. Validate the callable → invalid ⇒ *Callable is invalid*.
2. Call the **static** `ModBusTimer` single-shot method.
3. If `_threadId` valid → create a context `QObject (pContext)` → register it to the target `ModBusThread` via `ModBusThreadMonitor` → `QTimer::singleShot(_delayMs, pContext, callback)` → callback executes **in the specified thread** → `pContext` cleaned up.
4. **Fallback:** if thread invalid / context creation failed / thread not found → temporary `QTimer` in the **same thread**.

### 4.4 Start Timer
**File:** `Scenario-Start-Timer.puml` – see state table (`STOPPED → STARTED`). Executed asynchronously **in the owner ModBusThread**.

<!-- puml-image -->
![Sequence diagram – Start Timer](Dynamic%20View/Scenario-Start-Timer.png)


### 4.5 Stop Timer
**File:** `Scenario-Stop-Timer.puml` – `STARTED/PAUSED → STOPPED`; unregisters timeout event from owner thread via `QTimer::stop()`.

<!-- puml-image -->
![Sequence diagram – Stop Timer](Dynamic%20View/Scenario-Stop-Timer.png)


### 4.6 Pause Timer
**File:** `Scenario-Pause-Timer.puml` – `STARTED → PAUSED`; saves remaining time.

<!-- puml-image -->
![Sequence diagram – Pause Timer](Dynamic%20View/Scenario-Pause-Timer.png)


### 4.7 Resume Timer
**File:** `Scenario-Resume-Timer.puml` – `PAUSED → STARTED`; continues from the remaining time.

<!-- puml-image -->
![Sequence diagram – Resume Timer](Dynamic%20View/Scenario-Resume-Timer.png)


### 4.8 Refresh Timer
**File:** `Scenario-Refresh-Timer.puml` – updates delay/timeout; always ends in `STOPPED`.

<!-- puml-image -->
![Sequence diagram – Refresh Timer](Dynamic%20View/Scenario-Refresh-Timer.png)


### 4.9 Restart Timer
**File:** `Scenario-Restart-Timer.puml` – Refresh flow followed by Start flow.

<!-- puml-image -->
![Sequence diagram – Restart Timer](Dynamic%20View/Scenario-Restart-Timer.png)


### 4.10 Destroy Timer
**File:** `Scenario-Destroy-Timer.puml` · **Input:** `(_TimerId)`

<!-- puml-image -->
![Sequence diagram – Destroy Timer](Dynamic%20View/Scenario-Destroy-Timer.png)


1. Validate TimerId → invalid ⇒ error.
2. Find the timer and read its running status (Stopped/Paused flags):
   - `E_TIMER_RUNNING` → timer **must be stopped first** → stop request executed in the owner thread (unregister timeout event).
   - `E_TIMER_NOT_RUNNING` → proceed.
   - `E_TIMER_NOT_ACTIVE` (not found) ⇒ *error (Timer is not active)*.
3. Destroy request executed **in the owner thread**:
   - Timer cleans all `TimerState` objects.
   - Timer calls back the monitor → monitor **locks `m_cleanTimerLock`** → removes the timer from its list/map → if **Temp timer**, enqueues its TimerId back to CoMod’s Temp-timer pool → unlocks.
4. Return *success (ModBusTimer destroyed)*.

### 4.11 Timer Expiration and Event Notification
**File:** `Scenario-Timer-Expiration-and-Event-Notification.puml`

<!-- puml-image -->
![Sequence diagram – Timer Expiration and Event Notification](Dynamic%20View/Scenario-Timer-Expiration-and-Event-Notification.png)


1. Caller creates and starts the timer → timer registers the timeout event in its owner thread.
2. **Loop while running:** after each timeout interval the thread notifies the timer → timer handles the timeout → if the callback is **not null**, invoke it.

---

## 5. Design Principles Summary

| Principle | Application |
|---|---|
| **State pattern** | Each action is delegated to the current `ModBusTimerState`; illegal transitions are rejected cleanly. |
| **Singleton registry** | `ModBusTimerMonitor` is the only owner of timers → global view, ID uniqueness. |
| **Thread affinity** | Timer operations and callbacks execute in the owner thread’s event loop – no cross-thread `QTimer` misuse. |
| **Bounded resources** | Max **100** temporary timers; temporary IDs recycled via CoMod FIFO pool. |
| **Idempotent creation** | Re-creating an existing TimerId returns success instead of duplicating. |
| **Thread-safe clean-up** | Clean-up callback guarded by `m_cleanTimerLock`. |
| **Graceful fallback** | Single-shot timer falls back to the caller thread if the target thread is not available. |

---

## 6. Key Takeaways

- Six of the eleven scenarios are transitions of one **state machine** (`STOPPED` / `STARTED` / `PAUSED`); illegal transitions are rejected with a clear result.
- Timers are either **Main** or **Temporary**; at most **100** temporary timers may be active, and their IDs are recycled through a pool in CoMod.
- Timer operations and callbacks run in the **owner thread's event loop**, so timers can safely live on worker threads.
- Destruction is safe by design: stop before destroy, execute in the owner thread, remove under a mutex, recycle the ID.

---

## 7. Open Points

Items still to be decided or completed in this HLD:

- In *Create Timer*, the success return is drawn only for the case where `_threadId` is valid; the success path for an invalid / missing thread (timer runs in the caller thread) should be drawn explicitly.
- *Refresh Timer* and *Restart Timer* do not show the result returned to the caller.
- The static view lists a **Cancel** operation that has no dynamic scenario yet.
- Callbacks run in the owner thread; thread-safety requirements for callers' callbacks should be documented.
