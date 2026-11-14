# HLD – Thread Management

> **Module:** `Thread` – `ModBusThreadMonitor`, `ModBusThread`, `ModBusTask` (Backend Framework Layer)
> **Document type:** High-Level Design summary (Static View + Dynamic View)
> **Source diagrams:** `Static View/HLD-Thread.png`, `Dynamic View/*.puml`

> **Diagrams:** the sequence diagrams in this document are rendered from the PlantUML sources in `Dynamic View/*.puml` (PNG files next to each source). After editing a `.puml`, regenerate its image from this folder with:
> `plantuml -tpng -charset UTF-8 -pipe < "Dynamic View/<name>.puml" > "Dynamic View/<name>.png"`

---

## 1. Purpose

The **Thread Management** module provides a controlled, centralized way for Core and Services to run work on **worker threads** without dealing with raw POSIX/Qt threads directly.

It provides:

1. **Worker life-cycle management** – create, start, stop and destroy worker threads identified by a `ThreadID`.
2. **Task scheduling** – assign **immediate** or **delayed** tasks to a specific worker.
3. **Task execution** – each worker runs a main loop that picks up queued tasks and executes them when their deadline is reached.
4. **Object affinity** – registering objects (e.g. timers, QObjects) to a specific thread so their events are processed in that thread.

---

## 2. Position in the Architecture (Static View)

![HLD-Thread Static View](Static%20View/HLD-Thread.png)

### 2.1 Components

| Component | Role | Key responsibilities |
|---|---|---|
| **ModBusThreadMonitor** | Central manager (entry point) | Validates `ThreadID`, creates/destroys `ModBusThread` instances, keeps the internal management list, forwards *Register Object / Assign Task* requests to the right worker, validates thread state (*LEGAL*, *ACTIVE*). Attaches timers / QObjects to a thread on request of the Timer module. |
| **ModBusThread** | Worker thread (wraps `QThread`) | Creates/uses a **POSIX thread** via the OS. Owns a **Task Queue** and a **Running Task Queue**. Runs the main loop. Non-core workers own an **Internal Timer** that drives the main loop. |
| **ModBusTask** | Unit of work | Wraps the caller’s callback + **deadline** (`std::chrono::steady_clock`). Can tell whether its deadline is reached and how much time remains. Destroyed after execution. |

### 2.2 External collaborators

| Collaborator | Interaction |
|---|---|
| **Services / Core** | *Register Object / Assign Task* to `ModBusThreadMonitor`. |
| **Operating System** | `ModBusThread` *creates / uses POSIX Thread*. |
| **ModBusTimerMonitor** | Used by `ModBusThread` to *schedule single-shot tasks / periodic execution* (internal main-loop timer, deferred task re-execution). |
| **CoMod – Timer Algorithm** | Provides **temporary TimerIDs** from a FIFO pool for worker internal timers; IDs are rolled back on failure/destruction. |

---

## 3. Key Concepts

| Concept | Description |
|---|---|
| **ThreadID** | Identifier of a worker. Must be valid; the monitor rejects invalid IDs. |
| **CORE THREAD** | The main/core thread – it does **not** create an internal timer (it already has the application main loop). |
| **Internal Timer** | A `ModBusTimer` owned by a non-core worker, created with a *temporary TimerID* and the worker’s `mainLoop` callback. It periodically triggers the worker’s main loop. |
| **LEGAL / ACTIVE** | State checks before destroying or assigning tasks: *LEGAL* = managed by the monitor; *ACTIVE* = currently running. |
| **Task Queue / Running Task Queue** | Double-buffer: new tasks go to the Task Queue; at the start of each cycle all tasks are moved to the Running Task Queue and executed. |
| **Deadline** | Immediate task: `deadline = steady_clock::now()`. Delayed task: `deadline = steady_clock::now() + delayVal`. |

---

## 4. Dynamic View – Scenarios

### 4.1 Scenario: Create Worker

**File:** `Dynamic View/Scenario-Create-Worker.puml`

<!-- puml-image -->
![Sequence diagram – Create Worker](Dynamic%20View/Scenario-Create-Worker.png)


| # | Step |
|---|---|
| 1 | Caller (Core, Services, …) → `ModBusThreadMonitor`: *Request to create Worker (ThreadID)*. |
| 2 | Monitor validates `ThreadID` → **invalid** ⇒ return *Invalid ThreadID*. |
| 3 | Monitor creates `ModBusThread(ThreadID)` → **creation failed** ⇒ return *Failed to create ModBusThread*. |
| 4 | Monitor → Thread: *Request start MainLoop*. |
| 5 | Thread checks whether it is the **CORE THREAD**. If **not**: |
|   | • **Internal timer not created yet:** request a **temporary TimerID** from CoMod *Timer Algorithm* → ask `ModBusTimerMonitor` to create a `ModBusTimer(tempTimerID, mainLoop callback)`. On success → store Internal TimerID → start the timer. On failure → **roll back** the TimerID into the FIFO pool and throw *Failed to create Internal Timer*. |
|   | • **Internal timer already exists:** request *Re-Start* of the internal timer. |
| 6 | Thread runs the base `QThread` main loop → *ModBusThread is now running*. |
| 7 | Success returned to Monitor → Caller. |

**Design highlights:** TimerID pool with rollback prevents ID leaks; restart path supports re-using a worker after it was stopped.

### 4.2 Scenario: Destroy Worker

**File:** `Dynamic View/Scenario-Destroy-Worker.puml`
**Input:** `(ThreadID, WaitTime, ForceDestroyFlag)`

<!-- puml-image -->
![Sequence diagram – Destroy Worker](Dynamic%20View/Scenario-Destroy-Worker.png)


| Check | Failure result |
|---|---|
| ThreadID valid? | *Invalid ThreadID* |
| Thread LEGAL? | *Thread is NOT LEGAL* |
| Thread ACTIVE? | *ModBusThread is NOT ACTIVE* (request skipped) |

**Stop procedure (inside `ModBusThread`):**

1. Verify the caller is **not running on the target thread** – otherwise `E_CALLED_FROM_SAME_THREAD` (a thread cannot join itself).
2. Post a **Quit event** into the thread main loop and **wait** up to `WaitTime`.
3. Results:

| Situation | Result code |
|---|---|
| Main loop exited within `WaitTime` | `E_STOP_OK` ✅ |
| Timed out, `ForceDestroyFlag = TRUE`, terminate succeeded within `FORCE_TERMINATE_TIME_OUT` | `E_FORCE_TERMINATED_ISSUED` ✅ |
| Timed out, force terminate failed | `E_FORCE_JOIN_TIMED_OUT` ❌ |
| Timed out, `ForceDestroyFlag = FALSE` | `E_WAIT_TIMED_OUT` ❌ |
| Called from the same thread | `E_CALLED_FROM_SAME_THREAD` ❌ |

**Clean-up on success:** Monitor calls `QThread::deleteLater()` and removes the thread from its management list. When Qt emits `QThread::finished()`:
1. The worker’s **Internal Timer** is destroyed automatically (QObject parent/child binding).
2. The monitor is notified and **rolls back the temporary TimerID** into the FIFO pool.

**On failure:** the monitor shall raise a **DTC** to `DiagManagerService` (*still in development*).

### 4.3 Scenario: Schedule an Immediate Task

**File:** `Dynamic View/Scenario–Schedule-an-immediate-task.puml`

<!-- puml-image -->
![Sequence diagram – Schedule an immediate task](Dynamic%20View/Scenario%E2%80%93Schedule-an-immediate-task.png)


1. Caller → Monitor: *Assign Task (ThreadID, Task Information)*.
2. Monitor validates ThreadID (*Invalid ThreadID*) and ACTIVE state (*Thread is NOT ACTIVE*).
3. Monitor → Thread: *Schedule immediate Task*.
4. Thread checks **Task Queue not full** → otherwise *Immediate Task Queue is FULL*.
5. Thread wraps the information into a `ModBusTask(wrapped callback, deadline = now())`.
6. Enqueue into the Task Queue → the worker executes it **ASAP** in its main loop.
7. Errors in task creation → *Failed to create ModBusTask*.

### 4.4 Scenario: Schedule a Delayed Task

**File:** `Dynamic View/Scenario–Schedule-a-delayed-task.puml`

<!-- puml-image -->
![Sequence diagram – Schedule a delayed task](Dynamic%20View/Scenario%E2%80%93Schedule-a-delayed-task.png)


Same validation chain as the immediate task, with input `(ThreadID, delayVal, Task Information)`:
- `ModBusTask` is created with `deadline = steady_clock::now() + delayVal`.
- Enqueued in FIFO order; when picked up, the worker **checks the deadline** to decide whether to execute now or wait.
- Errors: *Invalid ThreadID*, *Thread is NOT ACTIVE*, *Delayed Task Queue is FULL*, *Failed to create ModBusTask*.

### 4.5 Scenario: Execute Task (worker main loop)

**File:** `Dynamic View/Scenario-Execute-Task.puml`

<!-- puml-image -->
![Sequence diagram – Execute Task](Dynamic%20View/Scenario-Execute-Task.png)


In each main-loop cycle:
1. Move **all** task pointers from the Task Queue to the **Running Task Queue**.
2. For each task in the Running Task Queue:
   - **Invalid task** → skip execution.
   - Ask the task whether its **deadline is reached** (compare current time with deadline).
     - **Reached** → execute the caller’s callback → task destroyed.
     - **Not reached** → ask the remaining time → request `ModBusTimerMonitor` to create a **single-shot timer** for that remaining time → when the timer fires, the thread re-performs the task → callback executed → task and timer destroyed.

```mermaid
flowchart TD
    A[MainLoop cycle] --> B[Move Task Queue -> Running Task Queue]
    B --> C{For each task}
    C --> D{Valid?}
    D -- No --> X[Skip]
    D -- Yes --> E{Deadline reached?}
    E -- Yes --> F[Execute callback, destroy task]
    E -- No --> G[Single-shot timer for remaining time]
    G --> H[Timer fires -> execute callback]
```

**Design highlights:** double-buffered queues avoid holding locks during execution; delayed tasks do not block the loop – they are re-armed via single-shot timers.

---

## 5. Design Principles Summary

| Principle | Application |
|---|---|
| **Centralized management** | One `ModBusThreadMonitor` owns all workers – no unmanaged threads. |
| **Defensive validation** | Every request checks ThreadID, LEGAL and ACTIVE state; queue capacity is bounded. |
| **Graceful → forced shutdown** | Cooperative quit with timeout, optional forced termination, explicit result codes. |
| **Qt-native memory safety** | `deleteLater()` + QObject parent/child ownership for timers. |
| **Resource pooling** | Temporary TimerIDs come from a FIFO pool and are always returned. |
| **Non-blocking scheduling** | Deadline-based tasks + single-shot timers instead of sleeping in the worker. |

---

## 6. Key Takeaways

- Callers request a worker by `ThreadID` and assign tasks to it; they never create or manage threads directly.
- Worker shutdown is **graceful first** (quit + wait), **forced only on request**, and every outcome has an explicit result code.
- Each non-core worker's main loop is paced by its own **internal `ModBusTimer`**, which is where the Thread and Timer modules meet.
- Immediate and delayed tasks share one **deadline-based** mechanism; tasks that are not yet due are re-armed with single-shot timers instead of blocking the worker.

---

## 7. Open Points

Items still to be decided or completed in this HLD:

- Raising a DTC to `DiagManagerService` when worker destruction fails is **still in development**.
- In *Execute Task*, each not-yet-due task creates its own single-shot timer; behaviour under many delayed tasks (e.g. the 100 temporary-timer limit in the Timer module) should be verified.
- Capacities of the immediate and delayed task queues are not specified yet.
