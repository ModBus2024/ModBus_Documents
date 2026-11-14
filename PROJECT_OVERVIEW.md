# ModBus Desktop Application – Project Overview

> A cross-platform **Qt/QML + C++** desktop application for monitoring and configuring industrial meters over the **ModBus** protocol (Serial RTU / TCP), inspired by the *ModBus Poll* tool.
> **Status:** In active development since May 2024 · Architecture & High-Level Design phase largely complete · Core framework implemented · Device communication in progress.

---

## 1. Project in One Minute

| | |
|---|---|
| **Problem** | A customer operates 4–5 power/energy meters, each described by a register specification. They need one desktop tool to connect to every meter, read its registers in real time, and store the values in a database. |
| **Solution** | A desktop application where each connected device gets its own window with connection setup (Serial or TCP), Slave ID selection, one-shot or periodic reading, and writing results to a database. |
| **Tech stack** | C++ (Qt 5/6 compatible), Qt Quick / QML, CMake, spdlog, PlantUML + Enterprise Architect for design, GitHub (issues, PRs, code review), Jira + Confluence for planning and documentation. |
| **Codebase** | ~15k lines of C++/QML (excluding third-party), 270+ commits, 9 contributors. |
| **Design docs** | Software Architecture Document (SAD) + 9 module-level High-Level Designs with 49 sequence diagrams. |

### Customer requirements (scope)

1. **Device window per connected device**
   - Connect / Disconnect, choose connection type (**Serial** or **TCP**).
   - **Read** data from the device, **Write** data to the database.
   - Select **Slave ID** when several devices share one port.
   - Serial-port and TCP setup panels.
   - **Sampling period:** start / stop periodic reading.
2. **Read / Write functions**
   - Real-time reading from multiple devices using **multi-threading**.
   - Persist data to a database.
   - Reset function (optional).

---

## 2. Architecture

The application follows a **layered, event-driven architecture** that strictly separates presentation, UI-binding API, backend framework, business services, and device communication.

![High-Level Component Diagram](SAD/Architectural%20Overview/High-Level%20Component%20Diagram.png)

| Layer | Responsibility | Main components |
|---|---|---|
| **Frontend (QML)** | Pure view: layout, animation, user input. No business logic. | Scenes, Windows, reusable components, QML state machines |
| **ModBusAPI (UI helpers)** | Bridge between QML and C++ backend. | `ModBusUIFormatHelper`, `ModBusUIDataHelper`, `ModBusUIEventHelper`, `ModBusUIPresentationHelper`, `ModBusUILoader` |
| **Backend Framework** | Application life cycle and infrastructure. | `Core`, `EventSystem`, `Thread`, `Timer`, `Monitors`, `Factory`, `SharedData`, `WatchDog` |
| **Services** | Business logic, one service per domain. | `SystemService`, `ConnectService`, `CommService`, `ConfigurationService`, `SceneService`, `DiagService` |
| **CoMod (Communication Module)** | Asynchronous gateway to devices and storage. | `CoModGateway`, request / notification handlers, `DeviceRuntimeManager`, `DeviceConfigurationPersistence` |
| **Device / Data** | Protocol and persistence. | ModBus interface (`QModbusClient`), FileDB / DeviceDB |

![System Context View](SAD/System%20Context%20View/Level-1%20Internal%20Context%20View.png)

### Key architectural decisions

| Decision | Why |
|---|---|
| **Event-driven backend** (`EventSystem` with publish/subscribe receivers) | Decouples UI, services and framework; every user action becomes an event that is dispatched once per application cycle. |
| **Backend-approved UI** – only `SceneService` decides what is shown | Navigation and UI rules live in one testable place; QML stays a pure view (one-way data flow, similar to MVVM/Flux). |
| **Styling externalized to CSS files** (exported from Figma) | Designers change the look without touching QML; styles are parsed once at boot and served from an in-memory map. |
| **Lazy data binding** (`ModBusUIDataHelper`) | Window/Scene/Model binding objects are created only when QML first needs them; updates are applied in the UI thread. |
| **Asynchronous CoMod gateway** | Service threads never block on device I/O; "accepted" and "done" are separate (result arrives through listener callbacks). |
| **Centralized thread & timer management** | Every worker thread and timer is owned by a monitor, has a bounded lifetime, and is cleaned up safely. |
| **Platform abstraction** via a `ModBusCreator` factory | OS-specific parts are isolated (Windows first, Linux-ready); platform headers guarded with `Q_OS_*`. |

---

## 3. What Is Finished

### 3.1 Design & documentation ✅

| Deliverable | Content |
|---|---|
| **Software Architecture Document (SAD)** | System context view, high-level component diagram, package and module breakdown. |
| **HLD – Core** | Application start-up, main loop, event-to-method dispatching. |
| **HLD – EventSystem** | Subscribe / unsubscribe, enqueue with 4 running types (`RunNow`, `AddFront`, `AddBack`, `Delayed`), dispatching, clear-all. |
| **HLD – Thread** | Worker creation/destruction with graceful → forced shutdown, immediate & delayed tasks. |
| **HLD – Timer** | Timer state machine (STOPPED / STARTED / PAUSED), periodic & single-shot timers, thread affinity, safe destruction. |
| **HLD – CoMod** | Gateway, async request & notification pipelines, fail-fast init and best-effort shutdown. |
| **HLD – ModBusUIFormatHelper** | CSS property loading and QML property / padding / window-size APIs. |
| **HLD – ModBusUIDataHelper** | Lazy binding registry, dirty-flag UI refresh, binding-scope release. |
| **HLD – ModBusUIEventHelper** | Policy-driven event coalescing (QUEUE / REPLACE / MERGE), scheduling, cancellation. |
| **HLD – ModBusUIPresentationHelper** | Backend-approved create / close / switch-scene flows, QML lifecycle tracking. |
| **Class diagrams** | Framework, ModBusModel, UI components, DataHelper, Thread/Timer monitors, ConnectService. |

Each HLD folder (`HLD/HLD-*/README.md`) contains a static view, rendered sequence diagrams for every scenario, error-code tables, and open points.

### 3.2 Implementation ✅

| Area | Implemented |
|---|---|
| **Project foundation** | CMake build, precompiled headers, logging with spdlog, platform-specific `ModBusCreator` factory, dynamic resource loading. |
| **Core** | `ModBusMain`, `ModBusApplication` (Win64), `ModBusScreen`, `ModBusMethod` – start-up flow and main loop. |
| **EventSystem** | `ModBusEventHandler`, `ModBusEventDispatcher`, `ModBusEventReceiver`, `ModBusMethodEvent`. |
| **Thread management** | `ModBusThreadMonitor` (create / assign task / register object / destroy), `ModBusThread` main loop, `ModBusTask` (immediate & delayed). |
| **Timer management** | `ModBusTimerMonitor`, `ModBusTimer` with owner-thread tracking and temporary-TimerId pool. |
| **UI framework migration** | Migrated the whole UI from **Qt Widgets to Qt Quick (QML)** (Jan 2025), keeping both builds switchable through CMake. |
| **ModBusUIFormatHelper** | Loads Figma-exported CSS, exposes properties, padding, spacing and types to QML via `Q_INVOKABLE`. |
| **Data binding foundation** | `ModBusComponent`, `ModBusUIData`, `ModBusItemModel`, list models (main menu, device list). |
| **QML frontend** | Main window (custom header bar, resize, rounded frame), left option panel, connect-method scene, **TCP settings window**, device list, reusable controls (button, dropdown, spin box, text field, scroll bar). |
| **Read-mode state machine (QML)** | State pattern for read modes: Start, Connected, Disconnected, periodic variants. |
| **Services** | `SystemService`; `ConnectService` structure (Service / Control / Engine / Data + listener interfaces) with initialize/finalize flow. |
| **Data structures library** | Singly, doubly and circular linked lists. |

### 3.3 Engineering problems solved (examples)

- **High CPU usage in the worker-thread loop** – fixed in the `ModBusThread` main loop.
- **Task scheduled twice** – fixed a `ModBusTask` being moved into a single-shot timer twice.
- **Crash during timer clean-up** – fixed in the `ModBusTimer` clean-up path.
- **Temporary TimerId overflow** – fixed in the temporary TimerId pool.
- **Portability** – isolated platform headers behind `Q_OS_*` guards.
- **Widgets → QML migration** – restructured the architecture so the backend is independent of the UI technology.

---

## 4. What Is Planned

### 4.1 Design (next)

| Item | Description |
|---|---|
| **HLD – SceneService** | *In progress.* Asynchronous UI request handling and presentation decisions (Service / Control / Engine). |
| **HLDs for the remaining services** | `ConnectService`, `CommService`, `ConfigurationService`, `DiagService`, `SystemService`. |
| **Event-flow redesign** | Revise the EventHelper / EventSystem / receiver interaction (timing and single-shot handling). |
| **Threading model document** | One view of which thread owns which component and where calls cross threads. |
| **Detailed design (SDD)** | Locking model, scheduler algorithm, configuration values deferred from the HLDs. |

### 4.2 Implementation (next)

| Item | Description |
|---|---|
| **CoMod** | Gateway, request & notification handlers, `DeviceRuntimeManager` on top of `QModbusClient` (Serial RTU + TCP). |
| **Device communication** | Connect / disconnect, read & write registers, multiple devices sharing one port by Slave ID. |
| **Periodic real-time reading** | Start / stop sampling loop per device, running on worker threads. |
| **Configuration & storage** | Load register specifications into FileDB / DeviceDB; write read values to the database. |
| **UI helpers** | `ModBusUIEventHelper` (event coalescing), `ModBusUIPresentationHelper` (backend-approved navigation), complete `ModBusUIDataHelper` refresh cycle. |
| **Remaining screens** | Serial settings window, per-device window, data tables bound to live values, error / diagnostic popups. |
| **Diagnostics & robustness** | `DiagService`, WatchDog, DTC reporting, unified error-code policy. |
| **Quality** | Unit tests for framework modules, CI build on GitHub. |

### 4.3 Roadmap

```mermaid
flowchart LR
    A["Done<br/>Architecture + 9 HLDs<br/>Core, EventSystem<br/>Thread & Timer<br/>QML UI foundation"] --> B["Next<br/>SceneService & service HLDs<br/>Event-flow redesign<br/>Threading model"]
    B --> C["Then<br/>CoMod + QModbusClient<br/>Connect / Read / Write<br/>Periodic reading"]
    C --> D["Finally<br/>Database & config loading<br/>Diagnostics, WatchDog<br/>Tests & CI"]
```

---

## 5. Way of Working

- **Design first:** every module goes through an architecture view (SAD) and a High-Level Design (static + dynamic views, success and failure paths) before implementation.
- **Traceability:** work items are tracked in **Jira** and GitHub Issues, designs are published on **Confluence**, and commits follow a structured format that references the ticket and module.
- **Code review:** feature branches (`feature/<Module>_<Purpose>`) are merged through pull requests with review comments resolved before merge.
- **Diagrams as code:** sequence diagrams are written in PlantUML and versioned with the documents; structural diagrams are maintained in Enterprise Architect.

---

## 6. Repository Map

| Repository / folder | Content |
|---|---|
| `ModBus` (source) | `Framework/`, `Service/`, `CoMod/`, `UI_QML/`, `Resource/`, `Vendors/` |
| `ModBus_Documents/SAD/` | Architecture views |
| `ModBus_Documents/HLD/` | One folder per module, each with a `README.md` overview |
| `ModBus_Documents/Diagram/` | Class and component hierarchy diagrams |
| `ModBus_Documents/Specification/` | Register configuration database (customer spec) |
| `ModBus_Documents/Presentations/` | Review decks (e.g. ModBusThreadMonitor / ThreadPool) |
