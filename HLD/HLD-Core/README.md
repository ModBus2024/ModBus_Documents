# HLD – ModBus Core

> **Module:** `ModBusCore` (Backend Framework Layer)
> **Document type:** High-Level Design summary (Static View + Dynamic View)
> **Source diagrams:** `Static View/HLD-Core-Static-View.png`, `Dynamic View/*.puml`

> **Diagrams:** the sequence diagrams in this document are rendered from the PlantUML sources in `Dynamic View/*.puml` (PNG files next to each source). After editing a `.puml`, regenerate its image from this folder with:
> `plantuml -tpng -charset UTF-8 -pipe < "Dynamic View/<name>.puml" > "Dynamic View/<name>.png"`

---

## 1. Purpose

**ModBusCore** is the entry point and the heartbeat of the ModBus application. It is responsible for:

1. **Bootstrapping the program** – receiving control from the Operating System, creating the platform-specific creator, and initializing all foundational subsystems (Event System, platforms, screen, UI loader, QML engine).
2. **Running the main loop** – driving the application life cycle; on every cycle it asks the Event System to dispatch pending events and then refreshes the UI state.
3. **Translating events into business actions** – receiving *Method Events* from the Event System (via `ModBusScreen`) and executing the matching `ModBusMethod`, which delegates the real business logic to the **Services** layer.

In short: *Core owns the life cycle and the control flow; Services own the business logic; the Event System owns the message transport.*

---

## 2. Position in the Architecture (Static View)

![HLD-Core Static View](Static%20View/HLD-Core-Static-View.png)

### 2.1 Components inside ModBusCore

| Component | Role | Key responsibilities |
|---|---|---|
| **ModBusMain** (namespace) | Program entry point | Receives *System Start Up* from the OS, creates the **ModBusCreator** (OS-dependent), triggers application initialization and launches the main loop. Returns the exit code to the OS (`-1` on start-up failure). |
| **ModBusApplication** | Application controller | Initializes the Event Handler, platforms, `ModBusScreen`, UI Loader and `QQmlEngine`. Runs the main loop: *Update Application State → Request dispatch events → Update UI State*. |
| **ModBusScreen** | Event receiver for the Core | Registers itself to the Event System as a receiver (`ecModBusEventReceiverId::Screen`). When a *Method Event* arrives, it selects and executes the corresponding `ModBusMethod` (based on `MethodId`). |
| **ModBusMethod** | Command executor | Encapsulates one executable method. Performs method logic and calls into the **Services** layer to perform the business logic. Returns an execution result to `ModBusScreen`. |

### 2.2 External collaborators

| Collaborator | Relationship with Core |
|---|---|
| **Operating System** (execution environment) | Launches the program (`ModBusMain`). Receives the exit code. |
| **EventSystem** | `ModBusApplication` *requests dispatch events every life cycle*. EventSystem *dispatches Method Events* back to `ModBusScreen`. |
| **ModBusAPI / ModBusEventHelper** | Bridges UI events from QML to the EventSystem (*Forward Events*). |
| **UI_QML** | Front end. User interactions are forwarded through `ModBusEventHelper`. |
| **Services** | Business logic layer. Invoked by `ModBusMethod` (*Perform business logic*). |

### 2.3 End-to-end control flow (one picture)

```text
OS ──Launch──► ModBusMain ──Execute main loop──► ModBusApplication
                                                     │  (every life cycle)
                                                     ▼
UI_QML ◄─Forward─► ModBusEventHelper ◄─Forward─► EventSystem
                                                     │ Dispatch Method Events
                                                     ▼
Services ◄─Perform business logic─ ModBusMethod ◄─Execute (MethodId)─ ModBusScreen
```

---

## 3. Dynamic View – Scenarios

### 3.1 Scenario: Application Initialization (Start Up)

**File:** `Dynamic View/Scenario-Application_Initialization.puml`
**Participants:** Operating System, ModBusMain, ModBusApplication, ModBusScreen, ModBusEventHandler

<!-- puml-image -->
![Sequence diagram – Application Initialization](Dynamic%20View/Scenario-Application_Initialization.png)


**Flow**

| # | Step |
|---|---|
| 1 | OS → `ModBusMain`: *System Start Up*. |
| 2 | `ModBusMain` creates **ModBusCreator** (platform-specific, based on OS). |
| 3 | `ModBusMain` → `ModBusApplication`: *Initialize Application*. |
| 4 | `ModBusApplication` → `ModBusEventHandler`: *Initialize EventHandler*, receives initialized status. |
| 5 | **If EventHandler init NOT OK** → report failure to `ModBusMain` → OS receives *System Start Up Failure (Exit Code -1)*. |
| 6 | `ModBusApplication` initializes **Platforms**. |
| 7 | `ModBusApplication` → `ModBusScreen`: *Initialize ModBusScreen*. |
| 8 | `ModBusScreen` → `ModBusEventHandler`: *Register listen Events* (subscribe as receiver). |
| 9 | **If ModBusScreen init NOT OK** → report *Screen Initialization Failure* → exit code `-1`. |
| 10 | `ModBusApplication` initializes **UI Loader and QQmlEngine** (UI layer part). |
| 11 | `ModBusApplication` reports *Application Initialization Success* to `ModBusMain`. |

**Key design points**
- **Fail-fast start-up:** The Event System and the Screen are *critical* – any failure aborts start-up with exit code `-1`.
- **Strict initialization order:** EventHandler → Platforms → Screen (needs EventHandler to subscribe) → UI Loader / QML Engine (last, because UI depends on the backend being ready).
- **Platform abstraction:** the `ModBusCreator` is chosen based on the OS, keeping Core portable.

---

### 3.2 Scenario: Application Main Loop

**File:** `Dynamic View/Scenario-Application_MainLoop.puml`
**Participants:** ModBusMain, ModBusApplication, EventSystem

<!-- puml-image -->
![Sequence diagram – Application MainLoop](Dynamic%20View/Scenario-Application_MainLoop.png)


**Flow (loop while application is running)**

1. `ModBusMain` → `ModBusApplication`: *Run Main Loop*.
2. **Update Application State**
   - `ModBusApplication` → EventSystem: *Request dispatch Events*.
   - **Events available** → EventSystem processes the observed events and delivers them to **all receivers**.
   - **No events** → EventSystem returns *No Events*.
3. **Update UI State.**
4. Repeat.

**Key design points**
- **Single, cooperative main loop:** the Core *pulls* events from the Event System once per life cycle instead of letting producers call receivers directly. This gives a deterministic processing point and decouples producers from consumers.
- **Two-phase cycle:** backend state is updated first, then the UI is refreshed – the UI always reflects the latest processed backend state.

---

### 3.3 Scenario: Core Dispatch Method From Event

**File:** `Dynamic View/Scenario-Core_Dispatch_Method_From_Event.puml`
**Participants:** ModBusApplication, ModBusScreen, ModBusMethod, ModBusEventHandler, ModBusEventDispatcher

<!-- puml-image -->
![Sequence diagram – Core Dispatch Method From Event](Dynamic%20View/Scenario-Core_Dispatch_Method_From_Event.png)


**Flow (inside each main-loop cycle)**

| # | Step |
|---|---|
| 1 | `ModBusApplication` → `ModBusEventHandler`: *Request dispatch Events*. |
| 2 | `ModBusEventHandler` → `ModBusEventDispatcher`: *Check for Events*. |
| 3 | **Events available** → dispatcher collects all available events, then for **each event**: parses the event information. |
| 4 | **If the event requires Method Execution:** dispatcher asks the handler for the receiver with Id `ecModBusEventReceiverId::Screen` → handler returns the `ModBusScreen` instance. |
| 5 | Dispatcher → `ModBusScreen`: *Notify Event Received*. |
| 6 | `ModBusScreen` → `ModBusMethod`: *Execute Corresponding Method* → `ModBusMethod` performs the method logic → returns execution result. |
| 7 | `ModBusScreen` → Dispatcher: *Event Processed Status*. |
| 8 | **If the event does not require Method Execution:** dispatcher processes the event normally (other receivers). |
| 9 | **No events** → dispatcher returns *No Events*. |

**Key design points**
- **Command pattern:** each user/system action is mapped to a `MethodId` and executed by a dedicated `ModBusMethod` object – adding a new feature means adding a new method, not changing the dispatcher.
- **Receiver lookup by Id:** the dispatcher does not hold a hard reference to `ModBusScreen`; it resolves it through the Event Handler’s receiver registry.
- **Synchronous status return:** each event returns a processed status, allowing the dispatcher to know whether processing succeeded.

---

## 4. Design Principles Summary

| Principle | How Core applies it |
|---|---|
| **Separation of concerns** | Core = life cycle & control flow; EventSystem = transport; Services = business logic; QML = presentation. |
| **Event-driven architecture** | All actions reach Core as events; Core never polls the UI directly. |
| **Fail-fast initialization** | Critical subsystems (EventHandler, Screen) abort start-up with exit code `-1`. |
| **Platform independence** | `ModBusCreator` is selected based on the running OS. |
| **Extensibility** | New behaviour = new `ModBusMethod` keyed by `MethodId`. |
| **Deterministic processing** | Events are dispatched at a single, well-defined point of each main-loop cycle. |

---

## 5. Key Takeaways

- Core owns the **application life cycle and control flow**: it starts every subsystem, keeps the main loop running, and routes each action to the matching `ModBusMethod`.
- Start-up is **fail-fast**: if the Event System or `ModBusScreen` cannot initialize, the application exits with code `-1`.
- Events are **pulled from the Event System once per main-loop cycle**, which keeps processing deterministic and decouples event producers from consumers.
- Adding a feature means adding a new `ModBusMethod` keyed by `MethodId`; the dispatching logic does not change.

---

## 6. Open Points

Items still to be decided or completed in this HLD:

- The main-loop scenario has no **shutdown / exit-loop** path; a scenario describing how the loop ends and how EventSystem, CoMod, Threads and Timers are finalized is still needed.
- Behaviour when `ModBusMethod` returns an **error result** (logging, user feedback) is not yet described.
- Failures of *Initialize Platforms* and *Initialize UI Loader / QQmlEngine* have no error branch yet.
