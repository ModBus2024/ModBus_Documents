# HLD – CoMod (Communication Module)

> **Module:** `CoMod` (CoMod Layer – between the Service Layer and low-level device / storage components)
> **Document type:** High-Level Design summary (Static View + Dynamic View)
> **Source diagrams:** `Static View/HLD-CoMod.png`, `Dynamic View/*.puml`
> **Reference:** Confluence – *HLD CoMod, §3.1 Interfaces*

> **Diagrams:** the sequence diagrams in this document are rendered from the PlantUML sources in `Dynamic View/*.puml` (PNG files next to each source). After editing a `.puml`, regenerate its image from this folder with:
> `plantuml -tpng -charset UTF-8 -pipe < "Dynamic View/<name>.puml" > "Dynamic View/<name>.png"`

---

## 1. Purpose

**CoMod** is the communication and device-runtime layer of ModBus. It sits between the **Service layer engines** and the **low-level components** (`QModBusClient` from the Qt framework, and the `DeviceConfigurationStore` database).

Its goals:

1. **Single gateway for Services** – Services send requests (open/close session, read/write data, …) through one validated interface: `CoModGateway`.
2. **Asynchronous processing** – requests are converted into **command envelopes**, queued, and processed on a separate thread so that Service threads are never blocked.
3. **Asynchronous notification** – results and runtime state changes (e.g. connection state) flow back through a **notification queue** to registered Service-facing listeners (`ICoMod***Listener`).
4. **Controlled life cycle** – `CoModManager` creates, wires, finalizes and destroys every sub-component in a deterministic order.

> **Key contract:** *The synchronous return value only means “validated and accepted”. The final operation result is always delivered later through the registered listener interface.*

---

## 2. Position in the Architecture (Static View)

![HLD-CoMod Static View](Static%20View/HLD-CoMod.png)

**Legend:** solid red = Call/Request flow · dashed red = Callback/Notify flow · dashed grey = Creation flow

### 2.1 Components

| Component | Stereotype | Responsibilities |
|---|---|---|
| **CoModManager** | «Module Bootstrap» | Creates/owns the lifetime of all CoMod sub-components (Gateway, Request Handler, Notification Handler, DeviceConfigurationPersistence, DeviceRuntimeManager). Builds and releases wired dependencies. Performs ordered initialization and best-effort shutdown. |
| **CoModGateway** (`CoModGatewayImpl`) | «CoMod Gateway» Gateway Interface | Service-facing API. Validates requests (mandatory parameters, identifiers, CoMod readiness), builds the **command envelope**, enqueues it to the Request Handler. Also accepts **listener registration** delegated by Services. |
| **CoModRequestHandler** | Async Request Handler | Owns the **request queue** and a processing thread. Dequeues, validates, resolves the target **Command Receiver** from command metadata (ReceiverId or Command Category), dispatches the command. |
| **CoModNotificationHandler** | Async Notification Handler | Owns the **notification queue**. Validates and enqueues notifications from producers, resolves registered listeners and dispatches Service-facing callbacks (`ICoMod***Listener`). |
| **DeviceRuntimeManager** | CommandReceiver / NotificationProducer | Handles **ModBusClient commands** (connect, read, write, …) on `QModBusClient`; receives state-change callbacks (e.g. `onConnectionStateChanged`) and reports them to the Notification Handler. |
| **DeviceConfigurationPersistence** | CommandReceiver / NotificationProducer | Handles **storage commands** on `DeviceConfigurationStore` (DB); receives “storage data changed” callbacks and reports them. |
| **QModBusClient** | «Qt Framework» | Low-level ModBus protocol client. |
| **DeviceConfigurationStore** | «DataBase» | Persistent device configuration storage (FileDB). |

### 2.2 External collaborators

| Collaborator | Interaction |
|---|---|
| **Service Layer – Engine (`XXXEngine`)** | *Send Request* and *Delegate listener registration* to `CoModGateway`; receives *async notification dispatch via `ICoMod***Listener`*. |
| **Backend Framework – ModBusApplication / ModBusFactory** | Calls `onInitCoMod()` / `onFinalizeCoMod()`; factory creates/destroys `CoModManager`. |
| **Thread / Timer modules** | CoMod also hosts the **Timer Algorithm** (temporary TimerId FIFO pool) and **Common Algorithm** used by other modules. |

---

## 3. Request & Notification Pipelines

```mermaid
flowchart LR
    E[Service Engine] -- request --> G[CoModGateway<br/>validate + envelope]
    G -- enqueueCommand --> RH[CoModRequestHandler<br/>request queue]
    RH -- dispatchCommand --> RM[DeviceRuntimeManager]
    RH -- dispatchCommand --> DP[DeviceConfigurationPersistence]
    RM -- ModBusClient cmd --> Q[QModBusClient]
    DP -- storage cmd --> DB[(DeviceConfigurationStore)]
    Q -. state changed .-> RM
    DB -. data changed .-> DP
    RM -. notification .-> NH[CoModNotificationHandler<br/>notification queue]
    DP -. notification .-> NH
    NH -. ICoMod***Listener callback .-> E
```

Two independent **queues** + two **handler threads** = full decoupling of Service threads from device I/O latency.

---

## 4. Dynamic View – Scenarios

### 4.1 Scenario: CoMod Initialization
**File:** `Scenario-CoMod-Initialization.puml`

<!-- puml-image -->
![Sequence diagram – CoMod Initialization](Dynamic%20View/Scenario-CoMod-Initialization.png)


| Phase | Steps |
|---|---|
| **Application booting** | `ModBusApplication::onInitCoMod()` → `ModBusFactory` creates the `CoModManager` instance. *If creation fails, initialization is terminated (CoMod is critical).* |
| **Sub-component initialization** | `CoModManager::onInitialize()` → `createSubComponent(subComponentId)` loops over all sub-component IDs: create → initialize. On failure: log, clean up/retry/abort, return `E_COMPONENT_CREATION_FAILED` + detail. |
| **Wire dependencies** | `buildWiredDependencies()` – for every sub-component identify dependencies and wire them (set pointers, register callbacks). On failure: return `E_WIRING_FAILED` + details. |
| **Done** | Return `E_OK`. |

**Why two phases?** Creating everything first and wiring afterwards removes ordering constraints between sub-components (no component needs another to exist at construction time).

### 4.2 Scenario: Service-Facing Request Submission Through CoMod Gateway
**File:** `Scenario-Service-Facing-Request-Submission-Through-CoMod-Gateway.puml`

<!-- puml-image -->
![Sequence diagram – Service Facing Request Submission Through CoMod Gateway](Dynamic%20View/Scenario-Service-Facing-Request-Submission-Through-CoMod-Gateway.png)


1. `XXXEngine` → `CoModGateway`: send request (e.g. *open/closeSession, read/write data*).
2. `validateRequest()` – mandatory parameters, request identifiers, **CoMod readiness state**.
   - Fail ⇒ `E_INVALID_REQUEST` + error details.
3. Build **command envelope** (convert request → command).
4. `CoModRequestHandler::enqueueCommand()` → push into the request queue (processed asynchronously on a separate thread).
5. Acceptance result returned to the Engine:

| Code | Meaning |
|---|---|
| `E_OK` | Command accepted |
| `E_QUEUE_FULL` / `E_MAXIMUM_COMMAND_REACHED` | Request queue reached its configured capacity |
| `E_HANDLER_NOT_READY` | Handler not ready |
| `E_INVALID_COMMAND` | Internal error while building/accepting the command |
| `E_INVALID_REQUEST` | Gateway validation failed |

### 4.3 Scenario: Asynchronous Command Processing by CoMod Request Handler
**File:** `Scenario-Asynchronous-Command-Processing-By-CoMod-Request-Handler.puml`

<!-- puml-image -->
![Sequence diagram – Asynchronous Command Processing By CoMod Request Handler](Dynamic%20View/Scenario-Asynchronous-Command-Processing-By-CoMod-Request-Handler.png)


1. Handler **waits** for a command in the request queue.
2. `DequeueCommand()` → `ValidateCommand()`.
   - Validation failure is **unexpected** (Gateway already validated) → error log, skip.
3. Read **routing** from command metadata → resolve the target `ICommandReceiver` (by ReceiverId or Command Category). Not found → error log, skip.
4. `dispatchCommand()` to the receiver (`DeviceRuntimeManager` / `DeviceConfigurationPersistence`).
5. Receiver **accepts and schedules** the work as a new asynchronous task, returning immediately so the dispatching thread is never blocked:

| Code | Meaning |
|---|---|
| `E_OK` | Dispatched successfully |
| `E_RECEIVER_NOT_READY` | Receiver not ready |
| `E_TIME_OUT` | Dispatching timed out |

   The handler applies a recovery mechanism according to the code.
6. Later, the receiver calls `processTask()` on the **CommandProcessor** (`ModBusDevice` / `FileDB`), which performs the operation.
7. Final result is delivered through the Service-facing listener (see 4.4).

### 4.4 Scenario: Result Callback and Runtime State Notification
**File:** `Scenario-CoMod-Result-Callback-And-Runtime-State-Notification.puml`

<!-- puml-image -->
![Sequence diagram – CoMod Result Callback And Runtime State Notification](Dynamic%20View/Scenario-CoMod-Result-Callback-And-Runtime-State-Notification.png)


1. Low-level component (`ModBusDevice` / `FileDB`) reports a result or runtime event to the **NotificationProducer** (e.g. `onConnectionStateChanged`).
2. Producer submits a **normalized notification** to `CoModNotificationHandler` (e.g. `onConnectionNotification`).
3. Handler validates the data:
   - Valid → enqueue to the **notification queue** → ack `E_OK`.
   - Invalid → log → `E_INVALID_NOTIFICATION_DATA`; the **producer** decides the recovery (retry / skip).
4. Asynchronously: dequeue → resolve the matching **registered listener(s)**.
   - No / unavailable listener → record diagnostics and **discard safely**.
5. Dispatch the corresponding Service-facing callback to `XXXEngine`.

### 4.5 Scenario: CoMod Shutdown and Resource Release
**File:** `Scenario-CoMod-Shutdown-And-Resource-Release.puml`

<!-- puml-image -->
![Sequence diagram – CoMod Shutdown And Resource Release](Dynamic%20View/Scenario-CoMod-Shutdown-And-Resource-Release.png)


`ModBusApplication::onFinalizeCoMod()` → `CoModManager::onFinalize()` runs **three phases**, each looping over all sub-components:

| Phase | Focus | Failure bit |
|---|---|---|
| **1. Finalize** (`finalizeSubComponent`) | Stop ongoing operations/tasks, cancel active requests/notifications, safely stop workers/threads | `E_COMPONENT_FINALIZATION_FAILED` |
| **2. Release wiring** (`releaseWiredDependencies`) | Unset pointers, unregister callbacks | `E_WIRING_RELEASE_FAILED` |
| **3. Destroy** (`destroySubComponent`) | Release sub-component memory | `E_COMPONENT_DESTRUCTION_FAILED` |

- **Best-effort cleanup:** a failure is logged, fallback cleanup applied, and the remaining components **continue** to be released.
- The final return is a **bitmask** of all errors encountered.
- Finally, the application asks `ModBusFactory` to **destroy the `CoModManager`** instance.

> Initialization is **fail-fast**; shutdown is **best-effort**. This asymmetry is intentional: a half-started system must not run, but a shutting-down system must release as much as possible.

---

## 5. Design Principles Summary

| Principle | Application |
|---|---|
| **Gateway / Façade** | Services see one interface (`CoModGateway`); internals are hidden. |
| **Command pattern** | Requests become command envelopes with routing metadata. |
| **Producer/consumer queues** | Request queue and notification queue with dedicated handler threads. |
| **Async-first contract** | Sync return = acceptance only; results via listeners (`ICoMod***Listener`). |
| **Observer** | Services register listeners; CoMod notifies them. |
| **Bootstrap / Composition root** | `CoModManager` creates, wires and destroys everything (create → wire → run → finalize → unwire → destroy). |
| **Fail-fast init, best-effort shutdown** | Error codes on init; error bitmask on shutdown. |
| **Defense in depth** | Validation at Gateway, Request Handler and Notification Handler. |

---

## 6. Key Takeaways

- CoMod has **two asynchronous pipelines**: requests go down (Gateway → Request Handler → Receivers → device/DB) and notifications come up (device/DB → Producers → Notification Handler → Service listeners).
- **Accepted is not Done**: the synchronous return only confirms that a request was validated and queued; the real result arrives later through the `ICoMod***Listener` interface.
- The life cycle is symmetric: *create → wire* on start-up (fail-fast) and *finalize → unwire → destroy* on shutdown (best-effort, errors collected in a bitmask).
- Every boundary (Gateway, Request Handler, Notification Handler) validates its input and returns a defined error code.

---

## 7. Open Points

Items still to be decided or completed in this HLD:

- In *Request Submission*, `E_HANDLER_NOT_READY` is described as "command processing has timed out"; the description should match the code name.
- In *Asynchronous Command Processing*, `E_RECEIVER_NOT_READY` has the same description as `E_TIME_OUT`; one of them needs a corrected description.
- The *Result Callback* scenario does not state which thread executes the Service listener callback.
- Recovery mechanisms for `E_RECEIVER_NOT_READY` / `E_TIME_OUT` are referenced but not yet described.
