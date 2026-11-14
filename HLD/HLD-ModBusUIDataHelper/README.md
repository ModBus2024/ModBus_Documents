# HLD – ModBusUIDataHelper

> **Module:** `ModBusUIDataHelper` (ModBusAPI Layer – UI helper)
> **Document type:** High-Level Design summary (Static View + Dynamic View)
> **Source diagrams:** `Static View/HLD-ModBusUIDataHelper.png` (+ EA export `HLD-ModBusUIDataHelper.xml`), `Dynamic View/*.puml`

> **Diagrams:** the sequence diagrams in this document are rendered from the PlantUML sources in `Dynamic View/*.puml` (PNG files next to each source). After editing a `.puml`, regenerate its image from this folder with:
> `plantuml -tpng -charset UTF-8 -pipe < "Dynamic View/<name>.puml" > "Dynamic View/<name>.png"`

---

## 1. Purpose

`ModBusUIDataHelper` is the **data-binding bridge** between backend presentation state and QML. It exposes **binding data objects** – *Window data*, *Scene data* and *Model data* (`QObject` / `QAbstractItemModel`) – that QML binds to through `Q_PROPERTY` and model signals.

Responsibilities:

1. **Lazy binding registry** – binding objects are created on first use (`getWindow()`, `getScene()`, `getModel()`), not at boot.
2. **Backend → UI refresh** – periodically scans `ModBusSharedData` for changed (“dirty”) presentation entries and applies them to the binding objects **in the Qt UI thread**.
3. **Binding life-cycle** – releases binding data when the owning QML Window / Scene / Popup is destroyed.

> **Important distinction:** “Window / Scene / Model” here are **data-binding references** holding presentation data – **not** the QML visual objects themselves. QML owns the visual objects; DataHelper owns the binding data.

---

## 2. Position in the Architecture (Static View)

![HLD-ModBusUIDataHelper Static View](Static%20View/HLD-ModBusUIDataHelper.png)

**Legend:** 🟢 Initialize flows · 🔴 Runtime flows

### 2.1 Components and collaborators

| Component | Layer | Role |
|---|---|---|
| **ModBusUIDataHelper** | API Layer (ModBusAPI) | QML-facing entry point: `getWindow / getScene / getModel`, scan changes, release scopes. |
| **ModBusUILoader** | API Layer | Creates/initializes DataHelper, stores and returns the instance. |
| **ModBusComponentMonitor / ModBusModelMonitor** | Backend Framework | Internal monitors: cache containers, lookup tables, **factories/registries** (`WindowDataFactory`, `SceneDataFactory`, …). Create, update and release binding objects; emit Qt signals. |
| **ModBusSharedData** | Backend Framework | Holds the **UI presentation-state region**; marks entries dirty; returns changed entries on `ConsumeChangedPresentationEntries()`. |
| **ModBusApplication** (Core) | Backend Framework | Initializes the UILoader; gets the DataHelper instance; registers it to QML. |
| **ModBusTimerMonitor / ModBusTimer** | Backend Framework | Periodic **scan timer** that triggers `onDataChanged()`. |
| **SceneService – SceneControl** | Service Layer | **Only writer** of the UI presentation-state region (*Set UI presentation state / result state*). |
| **ModBusUIPresentationHelper** | API Layer | Notifies DataHelper when a visual scope is destroyed so binding data can be released. |
| **Qt QML** | UI Layer | Gets Window/Scene/Model instances; binds via `Q_PROPERTY` / model signals. |

### 2.2 Architectural rules (from static view notes)
- **“Only SceneService writes the UI presentation-state region.”**
- **“Update QObject, model must be performed in UI Thread.”**

---

## 3. Data Flow Overview

```mermaid
flowchart LR
    SS[SceneService] -- UpdateUIPresentationData --> SD[(ModBusSharedData<br/>dirty flags)]
    T[Scan Timer] -- onDataChanged --> DH[ModBusUIDataHelper]
    DH -- ConsumeChangedPresentationEntries --> SD
    DH -- UpdateWindow/Scene/ModelData --> M[Component / Model Monitor]
    M -- Q_PROPERTY / model signals --> Q[QML bindings]
    Q -- getWindow/getScene/getModel --> DH
```

This is a **pull-based, batched** refresh: the backend only marks data dirty; the UI side decides when to consume and apply changes – keeping all QObject updates on the UI thread.

---

## 4. Dynamic View – Scenarios

### 4.1 Scenario: Application Booting – Initialize DataHelper and Lazy Binding Registry
**File:** `Scenario-Application-Booting-Initialize-DataHelper-and-Lazy-Binding-Registry.puml`

<!-- puml-image -->
![Sequence diagram – Application Booting Initialize DataHelper and Lazy Binding Registry](Dynamic%20View/Scenario-Application-Booting-Initialize-DataHelper-and-Lazy-Binding-Registry.png)


| # | Step |
|---|---|
| 1 | `ModBusApplication` → `ModBusUILoader`: *Init UI Loader* → Loader creates DataHelper. Creation failure ⇒ error code. |
| 2 | Loader → DataHelper: `onInitialize()` → initialize internal data structures and resources. |
| 3 | DataHelper creates & initializes the **internal monitors** (`ModBusComponentMonitor`, `ModBusModelMonitor`): cache containers, lookup tables, factories/registries. *No Window/Scene/Model instance is created eagerly.* Failure ⇒ `E_BINDING_REGISTRY_INVALID` → `E_DATA_HELPER_INIT_FAILED`. |
| 4 | DataHelper → `ModBusTimerMonitor`: create the **periodic DataChanged scan timer** (configured interval). Failure ⇒ `E_SCAN_TIMER_CREATION_FAILED` → `E_DATA_HELPER_INIT_FAILED`. |
| 5 | Return `E_OK`. |
| 6 | Application gets the DataHelper instance from the Loader and **registers it to QML** (Qt Meta-Object system). |

### 4.2 Scenario: QML Binding Lookup – Get Window / Scene / Model Binding Data
**File:** `Scenario-QML-Binding-Lookup-Get-Window-Scene-Model-Binding-Data.puml`

<!-- puml-image -->
![Sequence diagram – QML Binding Lookup Get Window Scene Model Binding Data](Dynamic%20View/Scenario-QML-Binding-Lookup-Get-Window-Scene-Model-Binding-Data.png)


1. QML → DataHelper: `getWindow / getScene / getModel (bindingId)`.
2. Validate: `bindingId` (windowId / sceneId / modelId) and readiness of the registry/factory.
   - Fail ⇒ `nullptr` + `E_INVALID_BINDING_ID`; QML handles it (error message, default instance, …).
3. DataHelper → Monitor: **getOrCreate** binding data instance.
   - **In cache** → return existing instance (`E_EXISTING_INSTANCE_RETURNED_OK`).
   - **Not in cache** → create & initialize → update cache → return new instance (`E_NEW_INSTANCE_CREATED_OK`). Creation failure ⇒ `nullptr` + `E_BINDING_OBJECT_CREATION_FAILED`.

**Ownership rule:** instances are **owned by DataHelper/Monitor**; QML only holds references and **must not delete** them. Creation/access happens in the Qt UI thread.

### 4.3 Scenario: Backend UI Presentation State Update and UI Refresh
**File:** `Scenario-Backend-UI-Presentation-State-Update-And-UI-Refresh.puml`

<!-- puml-image -->
![Sequence diagram – Backend UI Presentation State Update And UI Refresh](Dynamic%20View/Scenario-Backend-UI-Presentation-State-Update-And-UI-Refresh.png)


**Part A – Backend update**
1. `SceneService` → `ModBusSharedData`: `UpdateUIPresentationData(scopeId, bindingId, dataKey, newValue)`.
2. SharedData validates: scopeId / bindingId / dataKey / target type, value format/range, and that the **region is writable by SceneService**. Fail ⇒ `E_INVALID_UPDATE_REQUEST`.
3. Update internal state and **mark data dirty** (flags / bitmasks / timestamps / version numbers, or signals).

**Part B – UI refresh**
1. `ModBusTimer` → DataHelper: `onDataChanged()` (periodic or on demand; interval configurable).
2. DataHelper → SharedData: `ConsumeChangedPresentationEntries()` → changed flags/data.
3. If at least one bit is set → for each changed item: Monitor `UpdateWindowData / UpdateSceneData / UpdateModelData (bindingId, dataKey, newValue)` → updates the cached instance → emits Qt signals → **QML bindings react automatically**.
   - Model updates may carry row range, role, update type or reset operation.
   - Multiple updates to the same `bindingId/dataKey` in one scan cycle may be **coalesced** (only the latest value applied).
4. No changes → skip refresh.

### 4.4 Scenario: Binding Object Finalization – Release Window / Scene / Model Binding Data
**File:** `Scenario-Binding-Object-Finalization-Release-Window-Scene-Or-Model-Binding-Data.puml`

<!-- puml-image -->
![Sequence diagram – Binding Object Finalization Release Window Scene Or Model Binding Data](Dynamic%20View/Scenario-Binding-Object-Finalization-Release-Window-Scene-Or-Model-Binding-Data.png)


1. A QML Scene / Popup / Window is unloaded or destroyed (`onDestruction`, `onClosed`).
2. QML → `ModBusUIPresentationHelper`: notify destruction `(releaseScopeId)` → PresentationHelper → DataHelper: *finalize binding data*.
   *Only parent scopes (Window incl. Popup, Scene) are released; child binding data is destroyed with its parent.*
3. DataHelper validates `releaseScopeId`:
   - **Valid & data found** → Monitor `ReleaseBindingData()` → `deleteLater()` / safe release **in the UI thread** → clear cache entry → `E_OK` (or `E_FINALIZATION_FAILED`).
   - **No binding data** (already released with parent, or Popup without data) ⇒ `E_NO_BINDING_DATA` **without error log** (expected case).
4. After finalization, upstream logic must stop producing updates for that scope; updates to finalized scopes are lifecycle/configuration errors.

> DataHelper **never destroys QML visual objects** – it only releases the binding data it owns.

---

## 5. Return Code Summary

| Code | Scenario | Meaning |
|---|---|---|
| `E_OK` | Init / Release | Success |
| `E_BINDING_REGISTRY_INVALID` | Init | Monitor/registry initialization failed |
| `E_SCAN_TIMER_CREATION_FAILED` | Init | Scan timer could not be created |
| `E_DATA_HELPER_INIT_FAILED` | Init (Loader) | DataHelper initialization failed |
| `E_INVALID_BINDING_ID` | Lookup | Invalid binding Id / registry not ready |
| `E_NEW_INSTANCE_CREATED_OK` | Lookup | New binding instance created |
| `E_EXISTING_INSTANCE_RETURNED_OK` | Lookup | Cached instance returned |
| `E_BINDING_OBJECT_CREATION_FAILED` | Lookup | Factory failed to create instance |
| `E_INVALID_UPDATE_REQUEST` | Backend update | SharedData rejected update |
| `E_FINALIZATION_FAILED` | Release | Release failed |
| `E_NO_BINDING_DATA` | Release | Nothing to release (expected) |

---

## 6. Design Principles Summary

| Principle | Application |
|---|---|
| **Lazy initialization** | Binding objects created on first QML access → fast boot, low memory. |
| **Single writer** | Only SceneService writes the presentation-state region → no conflicting UI state. |
| **Dirty-flag + periodic scan** | Decouples backend update frequency from UI refresh frequency; enables coalescing. |
| **UI-thread affinity** | All QObject/model creation, updates and deletion happen in the Qt UI thread. |
| **Clear ownership** | DataHelper owns binding data; QML owns visual objects; PresentationHelper tracks lifecycle. |
| **Factory + cache** | Monitors use factories/registries and a cache for `getOrCreate`. |

---

## 7. Key Takeaways

- Data flows in one direction: **SceneService writes → SharedData marks dirty → scan timer fires → monitors update binding objects → QML bindings refresh**.
- Two rules protect consistency: **only SceneService writes** the UI presentation-state region, and **all QObject / model updates happen in the Qt UI thread**.
- Binding objects are created **lazily** on first QML access (`getOrCreate` with a cache), which keeps boot fast and memory low.
- Binding data is released only after `ModBusUIPresentationHelper` reports that the owning Window / Scene was destroyed.

---

## 8. Open Points

Items still to be decided or completed in this HLD:

- The scan interval and the coalescing policy are described as "configurable"; concrete values and their configuration source are to be defined in the SDD.
- Behaviour when an update targets a binding scope that was already finalized is classified as a lifecycle/configuration error, but how it is reported (log, DTC) is not defined.
