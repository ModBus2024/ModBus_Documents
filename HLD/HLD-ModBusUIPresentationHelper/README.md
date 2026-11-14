# HLD – ModBusUIPresentationHelper

> **Module:** `ModBusUIPresentationHelper` (ModBusAPI Layer – UI helper)
> **Document type:** High-Level Design summary (Static View + Dynamic View)
> **Source diagrams:** `Static View/HLD-ModBusUIPresentationHelper.png`, `Dynamic View/*.puml`

> **Diagrams:** the sequence diagrams in this document are rendered from the PlantUML sources in `Dynamic View/*.puml` (PNG files next to each source). After editing a `.puml`, regenerate its image from this folder with:
> `plantuml -tpng -charset UTF-8 -pipe < "Dynamic View/<name>.puml" > "Dynamic View/<name>.png"`

---

## 1. Purpose

`ModBusUIPresentationHelper` controls **what is shown on screen**: creating, closing, destroying UI objects (popups, tabs, …) and switching scenes – but **only after the backend (SceneService) has approved it**.

Responsibilities:

1. **Presentation Registry** – loads the **UIManifest** route metadata at boot and knows every presentable object/scene (objectId/sceneId → object data: hostId, objectType, instanceName, arguments).
2. **Execute backend-approved presentation decisions** – receives *Presentation* / *Transition* events from the EventSystem and asks QML (via Qt signals) to create / close / destroy objects or switch scenes.
3. **Lifecycle tracking** – QML reports when objects are loaded, closed or destroyed; the helper updates runtime lifecycle state and notifies `ModBusUIDataHelper` to release binding scopes.

> **Golden rule:** *Only SceneService is allowed to publish UI presentation decision events. Other services report domain/application results to SceneService.*

---

## 2. Position in the Architecture (Static View)

![HLD-ModBusUIPresentationHelper Static View](Static%20View/HLD-ModBusUIPresentationHelper.png)

**Legend:** 🟢 Initialize flows · 🔴 Runtime flows

### 2.1 Components and collaborators

| Component | Layer | Role |
|---|---|---|
| **ModBusUIPresentationHelper** | API (ModBusAPI) | Receives presentation events, looks up registry, emits QML signals, receives lifecycle notifications. Registered as an **EventSystem receiver**. |
| **PresentationRegistry** | API (part of PresentationHelper) | Holds presentation types & object data from UIManifest; tracks lifecycle state per instance. |
| **ModBusUILoader** | API | Creates/initializes the helper; stores it for `getHelper(ecHelperType::PresentationHelper)`. |
| **ModBusUIDataHelper** | API | Notified when a binding scope’s lifecycle changes (destroyed/unloaded). |
| **ModBusResource** | Backend Framework | Provides the **UIManifest** resource path. |
| **ModBusApplication** (Core) | Backend Framework | Initializes the Loader, gets the helper, registers it into QML (`QQmlContext::setContextProperty`). |
| **EventSystem** (`ModBusEventHandler`) | Backend Framework | Transports **SceneService-approved presentation events** to the helper. |
| **SceneService – SceneControl** | Service Layer | Validates user requests and **adds UI presentation decision events**. |
| **ModBusUIEventHelper** | API | Forwards user actions from QML to the EventSystem (as Method events). |
| **Qt QML** | UI Layer | Performs the actual visual create/close/switch; notifies lifecycle status (loaded/closed/destroyed). |

---

## 3. The Round-Trip Pattern (Backend-Approved Presentation)

Every visual change follows the same round trip – the UI never changes itself on its own decision:

```mermaid
sequenceDiagram
    actor User
    participant QML
    participant EvH as ModBusUIEventHelper
    participant ES as EventSystem
    participant SS as SceneService
    participant PH as PresentationHelper
    participant Reg as PresentationRegistry
    User->>QML: UI action (click)
    QML->>EvH: invokeEvent(commandId, payload)
    EvH->>ES: Add MethodEvent
    ES->>SS: Scene::action(actionId, args)
    SS->>SS: Validate request
    SS->>ES: Add Presentation/Transition Event
    ES->>PH: dispatch event
    PH->>Reg: Get Object Data (objectId / sceneId)
    Reg-->>PH: Object Data
    PH->>QML: emit create/close/switch ...Requested
    QML->>QML: Perform visual change
    QML->>PH: notifyUIObjectLoaded/Closed/Destroyed
```

Benefits: business rules (e.g. *can this tab be closed now?*) are centralized in SceneService; QML stays a pure view.

---

## 4. Dynamic View – Scenarios

### 4.1 Scenario: Application Booting – Initialize PresentationHelper and Presentation Registry
**File:** `Scenario-Application-Booting-Initialize-PresentationHelper-And-Presentation-Registry.puml`

<!-- puml-image -->
![Sequence diagram – Application Booting Initialize PresentationHelper And Presentation Registry](Dynamic%20View/Scenario-Application-Booting-Initialize-PresentationHelper-And-Presentation-Registry.png)


| # | Step |
|---|---|
| 1 | `ModBusApplication` → `ModBusUILoader`: *Init UI Loader* → Loader creates the PresentationHelper. |
| 2 | On creation the helper **registers as a receiver** on `ModBusEventHandler` (for UI update events). Creation failure ⇒ `E_PRESENTATION_HELPER_CREATION_FAILED`. |
| 3 | Loader → helper: `onInitialize()` → get **UIManifest** path from `ModBusResource` → load & parse route metadata → initialize the **Presentation Registry** (register available presentation types). |
| 4 | Success ⇒ `E_OK`; Loader stores the instance for future `getHelper()` calls. Failure ⇒ `E_PRESENTATION_REGISTRY_INVALID` → Loader frees resources → `E_PRESENTATION_HELPER_INIT_FAILED`. |
| 5 | **Post-init:** Application → `getHelper(ecHelperType::PresentationHelper)` → registers it to QML. Actual presentation instances are created lazily later. |

### 4.2 Scenario: Backend-Approved Create UI Presentation Object
**File:** `Scenario-Backend-Approved-Create-UI-Presentation-Object.puml` · *Example: user clicks “New Device”.*

<!-- puml-image -->
![Sequence diagram – Backend Approved Create UI Presentation Object](Dynamic%20View/Scenario-Backend-Approved-Create-UI-Presentation-Object.png)


1. QML → EventHelper: `invokeEvent(commandId = Scene_Add_Device_Button_Clicked, payload)` → EventSystem adds a **MethodEvent**.
2. EventSystem → SceneService: `ModBus::Scene::action(ecActionId::Scene_New_Device_Added, args)`.
3. SceneService validates internally.
   - **Fail** → backend handles it (log, prepare error message); no UI error handling needed.
4. **Success** → prepare data → add `PresentationEvent(ecPresent::Create_UI_Object, payload)` (could also be Popup/Transition depending on scenario).
5. EventSystem → helper: dispatch → parse payload (objectId, instanceName, …) → `requestCreateUIObject(_objectId, _instanceName, _args)` → Registry lookup by objectId.
6. **Found** → optionally store object state → `emit createUIObjectRequested(_hostId, _objectType, _objectId, _instanceName, _args)` → QML loads the object → later sends the *loaded* lifecycle notification (SCN-2) → binding scope set up.
7. **Not found** → request failed → QML shows an error popup (policy-dependent fallback: error popup / default object / log & ignore / reject).

### 4.3 Scenario: Backend-Approved Close UI Presentation Object
**File:** `Scenario-Backend-Approved-Close-UI-Presentation-Object.puml` · *Example: user clicks Close on a “Device 0X” tab.*

<!-- puml-image -->
![Sequence diagram – Backend Approved Close UI Presentation Object](Dynamic%20View/Scenario-Backend-Approved-Close-UI-Presentation-Object.png)


- Method event `Scene_Close_Device_Tab_Clicked` → `ecActionId::Scene_Close_Device_Tab`.
- SceneService validates: device id valid, tab currently open, state allows closing, …
- Presentation event `Close_UI_Object` → helper parses `objectId, instanceName, closedReason` → `requestCloseUIObject(...)` → Registry lookup.
- Depending on **closedReason** the helper emits:
  - `closeUIObjectRequested` – close the visual object **without** forcing unload/destroy, or
  - `destroyUIObjectRequested` – directly **destroy** it.
- After close/destroy QML notifies the helper (SCN-2); binding-scope release happens after the destroyed/unloaded notification.

### 4.4 Scenario: Backend-Approved Switch Scene and Activate Presentation Instance
**File:** `Scenario-Backend-Approved-Switch-Scene-Activate-Presentation-Instance.puml` · *Example: user clicks the “Device 0X” tab.*

<!-- puml-image -->
![Sequence diagram – Backend Approved Switch Scene Activate Presentation Instance](Dynamic%20View/Scenario-Backend-Approved-Switch-Scene-Activate-Presentation-Instance.png)


- Method event `Scene_Switch_Device_Tab_Clicked` → `ecActionId::Scene_Switch_Device_Tab`.
- SceneService validates → adds `TransitionEvent(ecSceneId = Scene_Device_0X, ecTransitionType = Transition_Forward, payload)`.
- Helper → `requestSwitchScene(_sceneId, _instanceName, _args)` → Registry lookup by **sceneId**.
- Found → `emit switchSceneRequested(_hostId, _sceneId, _instanceName, _args)` → QML activates the scene → lifecycle notification → binding scope switched.

### 4.5 Scenario: QML Visual Object Lifecycle Notification (SCN-2)
**File:** `Scenario-QML-Visual-Object-Lifecycle-Notification.puml`

<!-- puml-image -->
![Sequence diagram – QML Visual Object Lifecycle Notification](Dynamic%20View/Scenario-QML-Visual-Object-Lifecycle-Notification.png)


| Notification | Helper behaviour | Result codes |
|---|---|---|
| `notifyUIObjectLoaded(objectName, instanceName)` | Validate, resolve objectId from Registry, update runtime lifecycle state (*loaded*). | `E_OK` / `E_OBJECT_ID_NOT_FOUND` |
| `notifyUIObjectClosed(objectName, instanceName, closeReason)` | Validate, mark instance **Closed** in Registry. **DataHelper is not notified** – the object still exists and may be reopened. | `E_OK` / `E_INVALID_CLOSE_NOTIFICATION` |
| `notifyUIObjectDestroyed(objectName, instanceName)` | Validate, resolve objectId, update state (*destroyed/unloaded*), **notify DataHelper via callback** → Monitor updates the data-binding scope → ack. | `E_OK` / `E_PRESENTATION_OBJECT_NOT_FOUND` |

```mermaid
stateDiagram-v2
    [*] --> Loaded : notifyUIObjectLoaded
    Loaded --> Closed : notifyUIObjectClosed
    Closed --> Loaded : reopened
    Loaded --> Destroyed : notifyUIObjectDestroyed
    Closed --> Destroyed : notifyUIObjectDestroyed
    Destroyed --> [*] : DataHelper releases binding scope
```

---

## 5. Signals & Events Summary

| Direction | Name | Purpose |
|---|---|---|
| Helper → QML (signal) | `createUIObjectRequested(hostId, objectType, objectId, instanceName, args)` | Load a new object |
| Helper → QML (signal) | `closeUIObjectRequested(hostId, objectType, objectId, instanceName, args)` | Close (keep alive) |
| Helper → QML (signal) | `destroyUIObjectRequested(...)` | Destroy directly |
| Helper → QML (signal) | `switchSceneRequested(hostId, sceneId, instanceName, args)` | Activate a scene |
| QML → Helper | `notifyUIObjectLoaded / Closed / Destroyed` | Lifecycle tracking |
| SceneService → EventSystem | `PresentationEvent` (`Create_UI_Object`, `Close_UI_Object`), `TransitionEvent` | Approved decisions |

---

## 6. Design Principles Summary

| Principle | Application |
|---|---|
| **Backend-approved UI** | QML never decides navigation itself; SceneService approves every presentation change. |
| **Single publisher** | Only SceneService publishes presentation decision events. |
| **Data-driven routing** | UIManifest + Presentation Registry map IDs to object data – no hard-coded routes. |
| **Signal-based decoupling** | Helper emits Qt signals; QML hosts implement the visual change. |
| **Lifecycle-driven cleanup** | Binding data is released only after QML confirms destruction. |
| **Policy-based fallback** | Missing object data → configurable fallback (popup, default, ignore, reject). |

---

## 7. Key Takeaways

- Every visual change (create, close, switch scene) follows the **same round trip**: QML → EventHelper → EventSystem → SceneService → EventSystem → PresentationHelper → QML.
- **Only SceneService decides** what is shown; QML stays a pure view, so business rules for navigation live in one place.
- *Closed* and *Destroyed* are different: a closed object may be reopened, so binding data is released only on *Destroyed*.
- The **UIManifest** file drives the Presentation Registry; routes are configuration, not code.

---

## 8. Open Points

Items still to be decided or completed in this HLD:

- In *Close* and *Switch Scene*, the "Object Data Not Found" branch reuses the *Create* failure (`requestCreateUIObject Failed`); a close/switch-specific failure should be defined.
- The *Closed* lifecycle notification does not resolve the objectId from the Registry before updating state, unlike *Loaded* and *Destroyed*.
