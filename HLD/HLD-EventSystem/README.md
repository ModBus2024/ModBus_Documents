# HLD – Event System

> **Module:** `EventSystem` (Backend Framework Layer)
> **Document type:** High-Level Design summary (Static View + Dynamic View)
> **Source diagrams:** `Static View/HLD-EventSystem-StaticView.png`, `Dynamic View/*.puml`

> **Diagrams:** the sequence diagrams in this document are rendered from the PlantUML sources in `Dynamic View/*.puml` (PNG files next to each source). After editing a `.puml`, regenerate its image from this folder with:
> `plantuml -tpng -charset UTF-8 -pipe < "Dynamic View/<name>.puml" > "Dynamic View/<name>.png"`

---

## 1. Purpose

The **Event System** is the asynchronous message backbone of the ModBus application. It decouples **event producers** (UI via `ModBusEventHelper`, Services, Core, …) from **event consumers** (receivers such as `ModBusScreen`, Services, UI helpers).

It provides:

1. **Subscription management** – receivers subscribe / unsubscribe to listen to events.
2. **Event intake** – any sender can add an event with a *Running Type* (`RunNow`, `AddBack`, `AddFront`, `Delayed`).
3. **Event dispatching** – once per application life cycle, `ModBusApplication` asks the Event System to dispatch queued events to all matching receivers.
4. **Queue maintenance** – clearing all queued events on shutdown, reset or fatal-error recovery.

---

## 2. Position in the Architecture (Static View)

![HLD-EventSystem Static View](Static%20View/HLD-EventSystem-StaticView.png)

### 2.1 Internal components

| Component | Role | Key responsibilities |
|---|---|---|
| **ModBusEventHandler** | Façade / entry point of the Event System | Receives *add event*, *dispatch*, *subscribe/unsubscribe* and *clear* requests. Validates event information. Owns the **receiver registry** (`ReceiverId → list of receivers`). |
| **ModBusEventDispatcher** | Queue owner and dispatcher | Holds the **event queue** and the **playing queue**. Applies the Running Type policy, collects events per life cycle, resolves receivers through the handler and notifies them. |
| **ModBusEventReceiver** | Base class for consumers | Abstract receiver interface. Concrete receivers (e.g. `ModBusScreen`, Services) **extend** it and implement *Handle Events*. Subscribes / unsubscribes through the handler. |

### 2.2 External collaborators

| Collaborator | Interaction |
|---|---|
| **ModBusCore / ModBusApplication** | *Request dispatch events every life cycle* → `ModBusEventHandler`. |
| **ModBusAPI / ModBusEventHelper** | *Forward Events* between UI_QML and the Event System. |
| **UI_QML** | Source of user-originated events (through `ModBusEventHelper`). |
| **Services** | *Request to add new events*; also **extend** `ModBusEventReceiver` to handle events. |
| **ModBusTimerMonitor** | Provides single-shot timers for `Delayed` events. |

### 2.3 Legend of the static view
- **Black** – Operation flow · **Red** – Perform action · **Green** – Inheritance (Services *extend* `ModBusEventReceiver`).

---

## 3. Key Concepts

### 3.1 Running Types

| Running Type | Behaviour |
|---|---|
| **RunNow** | Receiver is notified **immediately** (synchronously), bypassing the queue. |
| **AddBack** | Event is appended to the **back** of the event queue (normal FIFO). |
| **AddFront** | Event is inserted at the **front** of the event queue (high priority). |
| **Delayed** | Dispatcher asks `ModBusTimerMonitor` for a **single-shot timer**; when it expires the receiver is notified. |

### 3.2 Queues
- **Event queue** – events waiting to be dispatched.
- **Playing queue** – events currently being processed in the active life cycle.

### 3.3 Receiver Id
Every event carries a **ReceiverId**. On dispatch, the dispatcher asks the handler for *all registered receivers* for that Id – one event may be delivered to several receivers (fan-out).

---

## 4. Dynamic View – Scenarios

### 4.1 Scenario: Subscribe to Listening Events

**File:** `Dynamic View/Scenario-Subscribe-Listening-Event.puml`

<!-- puml-image -->
![Sequence diagram – Subscribe Listening Event](Dynamic%20View/Scenario-Subscribe-Listening-Event.png)


1. Receiver → `ModBusEventHandler`: *Register listen Events*.
2. Handler checks the registered-receiver list.
   - **Not registered** → add the receiver to the list → return *Events Registered success*.
   - **Already registered** → return *Already Registered* (idempotent, no duplicate).

### 4.2 Scenario: Un-Subscribe from Listening Events

**File:** `Dynamic View/Scenario-UnSubscribe-Listening-Event.puml`

<!-- puml-image -->
![Sequence diagram – UnSubscribe Listening Event](Dynamic%20View/Scenario-UnSubscribe-Listening-Event.png)


1. Receiver → `ModBusEventHandler`: *Request Un-Register listen Events*.
2. Handler checks the registered-receiver list.
   - **Not registered** → return *Receiver Not Exist*.
   - **Exists** → remove the receiver → return *Remove register success*.

### 4.3 Scenario: Receiving and Enqueuing an Event

**File:** `Dynamic View/Scenario–Receiving and Enqueuing a UI Event.puml`
**Senders:** Services, Core, EventHelper, etc.

<!-- puml-image -->
![Sequence diagram – Receiving and Enqueuing a UI Event](Dynamic%20View/Scenario%E2%80%93Receiving%20and%20Enqueuing%20a%20UI%20Event.png)


| # | Step |
|---|---|
| 1 | Sender → `ModBusEventHandler`: *Request to add an event* `(ReceiverId, Concrete Event, Running Type)`. |
| 2 | Handler **validates event information**. |
| 3 | **Valid** → Handler → Dispatcher: *Request enqueue event*. Dispatcher validates the Running Type: |
|   | • **RunNow** → notify receiver immediately → receive processed status. |
|   | • **AddBack** → add to back of event queue. |
|   | • **AddFront** → add to front of event queue. |
|   | • **Delayed** → request `ModBusTimerMonitor` to set a single-shot timer → after the delay, timer asynchronously triggers the dispatcher → receiver notified. |
| 4 | Dispatcher → Handler → Sender: *Event Added Success*. |
| 5 | **Invalid** → *Event Enqueue Failure* → *Event Added Failure* returned to sender. |

```mermaid
flowchart LR
    S[Sender] -->|add event| H[ModBusEventHandler]
    H -->|validate| V{Valid?}
    V -- No --> F[Return Failure]
    V -- Yes --> D[ModBusEventDispatcher]
    D --> R{Running Type}
    R -- RunNow --> N[Notify receiver now]
    R -- AddBack --> B[Push back of queue]
    R -- AddFront --> FR[Push front of queue]
    R -- Delayed --> T[TimerMonitor single-shot] --> N2[Notify after delay]
```

### 4.4 Scenario: Dispatching Events

**File:** `Dynamic View/Scenario–Dispatching-Event.puml`

<!-- puml-image -->
![Sequence diagram – Dispatching Event](Dynamic%20View/Scenario%E2%80%93Dispatching-Event.png)


Loop while the application is running:

1. `ModBusApplication` → Handler: *Request dispatch Events*.
2. Handler → Dispatcher: *Request dispatch Events from event queue*.
3. **Events available** → Dispatcher **collects all events available in the current life cycle**, then for each event:
   1. Parse event information.
   2. Ask the Handler for receivers with the event’s `ReceiverId` → receive a **list of all registered receivers**.
   3. **Receivers found** → notify **each** receiver → each handles the event and returns a processed status → **remove the event** from the queue.
   4. **No receiver found** → *Handle No Receiver Scenario* (log warning / discard event).
4. Dispatcher → Handler: *Dispatching Events Completed*.
5. **No events** → return *No Events*.

**Design highlights**
- **Life-cycle snapshot:** only events present at the start of the cycle are processed – events added during processing wait for the next cycle, preventing starvation of the main loop.
- **Fan-out delivery** to all receivers registered for an Id.
- **Safe discard** of events without receivers (no crash, warning log).

### 4.5 Scenario: Clear All Events

**File:** `Dynamic View/Scenario–Clear-All-Events.puml`
**Triggers:** Application shutting down / Reset / Fatal-error recovery.

<!-- puml-image -->
![Sequence diagram – Clear All Events](Dynamic%20View/Scenario%E2%80%93Clear-All-Events.png)


1. Caller → Handler: *Request clear all Events*.
2. Handler → Dispatcher: *Request clear all Events in event queue*.
3. Dispatcher checks the **event queue** → if not empty, clear it.
4. Dispatcher checks the **playing queue** → if not empty, clear it.
5. Dispatcher → Handler → Caller: *Clear all Events Success*.

---

## 5. Design Principles Summary

| Principle | Application |
|---|---|
| **Publish / Subscribe** | Producers never know concrete consumers; routing is done by `ReceiverId`. |
| **Façade** | `ModBusEventHandler` is the single entry point; dispatcher internals are hidden. |
| **Inheritance-based extension** | New consumers simply extend `ModBusEventReceiver`. |
| **Priority control** | `AddFront` / `RunNow` for urgent events, `AddBack` for normal flow, `Delayed` for timed events. |
| **Robustness** | Validation before enqueue; no-receiver events logged and discarded; full queue reset for recovery. |
| **Integration with Timer module** | Delayed events reuse `ModBusTimerMonitor` single-shot timers instead of custom timing logic. |

---

## 6. Key Takeaways

- Senders add events with a **ReceiverId** (who gets it) and a **Running Type** (when it runs); the Event System delivers queued events once per application life cycle.
- Four Running Types control timing: `RunNow` (immediately), `AddFront` (high priority), `AddBack` (normal FIFO) and `Delayed` (via a single-shot timer).
- One event can be delivered to **several receivers**; events without any receiver are logged and discarded safely.
- *Clear All Events* supports application shutdown, reset and fatal-error recovery.

---

## 7. Open Points

Items still to be decided or completed in this HLD:

- In *Receiving and Enqueuing*, the invalid-event branch shows the failure coming from the Dispatcher although validation happens in the Handler; the failure should originate from the Handler.
- `RunNow` events execute synchronously in the sender's context; thread-safety requirements for receivers should be stated.
- Event-queue capacity and overflow behaviour are not defined yet.
- The locking strategy for adding events from worker threads (Services, CoMod callbacks) while the main loop dispatches is not documented yet.
