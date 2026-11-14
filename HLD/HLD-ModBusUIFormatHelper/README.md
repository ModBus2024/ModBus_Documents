# HLD – ModBusUIFormatHelper

> **Module:** `ModBusUIFormatHelper` (ModBusAPI Layer – UI helper)
> **Document type:** High-Level Design summary (Static View + Dynamic View)
> **Source diagrams:** `Static View/HLD-ModBusUIFormatHelper.png`, `Dynamic View/*.puml`

> **Diagrams:** the sequence diagrams in this document are rendered from the PlantUML sources in `Dynamic View/*.puml` (PNG files next to each source). After editing a `.puml`, regenerate its image from this folder with:
> `plantuml -tpng -charset UTF-8 -pipe < "Dynamic View/<name>.puml" > "Dynamic View/<name>.png"`

---

## 1. Purpose

`ModBusUIFormatHelper` is the **styling / formatting provider** for the QML front end. Instead of hard-coding colours, fonts, paddings and sizes inside QML files, all visual properties are defined in **CSS property files** (`:/Resource/Properties/*.css`). The helper loads and pre-formats them once at start-up and exposes simple query APIs to QML.

Benefits:
- **Single source of truth** for UI look & feel – change a CSS file, not dozens of QML files.
- **Fast runtime lookups** – everything is parsed once at boot into an in-memory map.
- **Theme / state support** – properties can be queried per *State* (e.g. normal, pressed, disabled).

---

## 2. Position in the Architecture (Static View)

![HLD-ModBusUIFormatHelper Static View](Static%20View/HLD-ModBusUIFormatHelper.png)

**Legend:** 🟢 Initialize flows · 🔴 Runtime flows

### 2.1 Components and collaborators

| Component | Layer | Role |
|---|---|---|
| **ModBusUIFormatHelper** | ModBusAPI | Loads CSS properties, stores the formatted property map, answers QML property / padding / window-size requests. |
| **ModBusUILoader** (Singleton) | ModBusAPI | Creates and initializes the helper (*Initialize/Get*), keeps the instance. |
| **ModBusApplication** | Backend Framework – ModBusCore | Initializes the UILoader, gets the FormatHelper instance and **registers it to the QML RootContext**. |
| **ModBusSharedData** (Singleton) | Backend Framework | Provides the **Common Algorithm** (as a function pointer) used to format CSS rules. |
| **Common Algorithm** | CoMod | Converts a raw CSS rule into a formatted rule usable by QML. |
| **QML** | UI_QML / UI Layer | Requests properties at runtime (*Request get Prop*). |
| **CSS resources** | UI_QML / Resources | `«file» CSS` (and PNG assets) – the property source files. |

---

## 3. Internal Data Model

| Member | Content |
|---|---|
| `m_cssMap` | Raw parsed CSS: `{Item_Name : Format_Rule}` for the file being loaded. |
| `m_format` | Temporary working object for one formatted rule (reset after each item). |
| `m_propertyMap` | Final lookup table: `{Item_Name : Formatted_CSS_Rule}` for **all** files. |

---

## 4. Dynamic View – Scenarios

### 4.1 Scenario: Application Booting Up and UI Properties Loaded
**File:** `Scenario-Application-Booting-Up-and-UI-properties-loaded.puml`

<!-- puml-image -->
![Sequence diagram – Application Booting Up and UI properties loaded](Dynamic%20View/Scenario-Application-Booting-Up-and-UI-properties-loaded.png)


| # | Step |
|---|---|
| 1 | `ModBusApplication` → `ModBusUILoader`: *Init UILoader*. |
| 2 | UILoader creates the `ModBusUIFormatHelper` instance. Creation failure ⇒ *init failed*. |
| 3 | UILoader → FormatHelper: *Init (`:/Resource/Properties`)*. |
| 4 | FormatHelper → `ModBusSharedData`: get **Common Algorithm** (function pointer). |
| 5 | If the folder `:/Resource/Properties` **does not exist** ⇒ *init failed*. |
| 6 | Collect all CSS files. **For each file:** load the **CSS map** (parse file → store `{Item_Name : Format_Rule}` in `m_cssMap`). |
| 7 | **For each Item_Name:** pass the rule to the Common Algorithm → receive the formatted rule → set into `m_format` → store `{Item_Name : m_format}` into `m_propertyMap` → reset `m_format`. |
| 8 | Return init success → UILoader → Application. |
| 9 | `ModBusApplication` **registers the FormatHelper instance to the QML context**. |

```mermaid
flowchart TD
    A[UILoader init] --> B[Create FormatHelper]
    B --> C[Get Common Algorithm from SharedData]
    C --> D{Properties folder exists?}
    D -- No --> X[Init failed]
    D -- Yes --> E[For each CSS file: parse to m_cssMap]
    E --> F[For each item: Common Algorithm -> m_format]
    F --> G[Store into m_propertyMap]
    G --> H[Register helper to QML context]
```

### 4.2 Scenario: QML Component Requests a Property
**File:** `Scenario-QML-Component-Request-Get-Property.puml`

<!-- puml-image -->
![Sequence diagram – QML Component Request Get Property](Dynamic%20View/Scenario-QML-Component-Request-Get-Property.png)


1. Application loads the main QML file.
2. QML → FormatHelper: *Request UI Properties* `(Item_Name, PropertyId, State)`.
3. Lookup `Item_Name` in `m_propertyMap`:
   - **Found** → return the property value for `PropertyId` and `State` → QML applies the formatted CSS rule.
   - **Not found** → return an **empty** value → QML handles the missing-property case.

### 4.3 Scenario: QML Component Requests Padding
**File:** `Scenario-QML-Component-Request-Get-Padding.puml`

<!-- puml-image -->
![Sequence diagram – QML Component Request Get Padding](Dynamic%20View/Scenario-QML-Component-Request-Get-Padding.png)


- QML → FormatHelper: *get Component Padding* `(Item_Name, PaddingIndex)`
- `enum ePadding { TOP_PADDING, LEFT_PADDING, BOTTOM_PADDING, RIGHT_PADDING }`
- Found → padding value for the index; not found → **empty** padding (QML handles it).

### 4.4 Scenario: QML Component Requests Window Size
**File:** `Scenario-QML-Component-Request-Get-Window_Size.puml`

<!-- puml-image -->
![Sequence diagram – QML Component Request Get Window Size](Dynamic%20View/Scenario-QML-Component-Request-Get-Window_Size.png)


- QML → FormatHelper: *get Window Size* `(SizeId)` where `0 = Width`, `1 = Height`.
- Valid `SizeId` → return the value; invalid → return **0** and QML handles the invalid size.

---

## 5. Public API Summary (QML-facing)

| API (conceptual) | Parameters | Returns | Failure behaviour |
|---|---|---|---|
| Get property | `Item_Name, PropertyId, State` | Property value | Empty value |
| Get padding | `Item_Name, PaddingIndex (ePadding)` | Padding value | Empty value |
| Get window size | `SizeId (0 = W, 1 = H)` | Size | `0` |

---

## 6. Design Principles Summary

| Principle | Application |
|---|---|
| **Externalized styling** | Look & feel defined in CSS resources, not in QML code. |
| **Pre-computation at boot** | All rules are parsed and formatted once; runtime is a map lookup (O(1)/O(log n)). |
| **Reuse of shared algorithms** | Formatting logic comes from CoMod’s Common Algorithm via `ModBusSharedData`. |
| **Non-throwing runtime API** | Missing items return empty / 0 values; QML decides the fallback. |
| **Loader-managed lifetime** | `ModBusUILoader` owns creation; Application only exposes it to QML. |

---

## 7. Key Takeaways

- QML asks for styling values and FormatHelper answers from a **map built once at boot**.
- CSS property files under `:/Resource/Properties` are the **single source of truth** for the UI look and feel.
- Three query APIs (property, padding, window size) return **safe fallbacks** (empty value or `0`) instead of failing; QML decides how to handle them.
- Parsing all files at boot costs some start-up time but makes every runtime lookup fast.

---

## 8. Open Points

Items still to be decided or completed in this HLD:

- Handling of a single malformed CSS file (abort initialization or skip the file) is not defined.
- There is no hot-reload / theme-switch scenario; properties are loaded once at boot.
- The static view mentions **CSS/PNG** resources, but only CSS loading is described in the dynamic view.
