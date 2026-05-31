# ModBus Documents

![Documentation](https://img.shields.io/badge/type-documentation-blue)
![Project](https://img.shields.io/badge/project-ModBus2026-brightgreen)
![Status](https://img.shields.io/badge/status-active-success)
![Repository](https://img.shields.io/badge/repository-private-lightgrey)

## Overview

`ModBus_Documents` is the central documentation repository for the **ModBus Project**. It contains architecture documents, high-level designs, system architecture descriptions, diagrams, presentations, specifications, and project requirements used during design, implementation, and review.

The purpose of this repository is to keep the project design knowledge consistent, traceable, and reviewable across modules such as:

- ModBus application architecture
- Backend service layer
- UI helper modules
- Event-driven communication flow
- Thread and monitor components
- QML-facing API design
- High-level and system-level module documentation

This repository is intended to be used together with the project source repositories, Jira tickets, and Confluence pages.

---

## Repository Structure

```text
ModBus_Documents/
├── Architecture/                     # Architecture overview and architectural diagrams
├── Diagram/                          # General diagrams and visual design assets
├── HLD/                              # High-Level Design documents by module
├── Presentations/                    # Presentation materials and review decks
│   └── ModBusThreadMonitor/
├── SAD/                              # Software Architecture Design documents
├── Specification/                    # Technical specifications and configuration references
├── Requirement.txt                   # Customer and project requirements
└── README.md                         # Repository guide
```

---

## Documentation Categories

| Category | Purpose |
|---|---|
| `Architecture/` | Describes overall system architecture, module placement, and architectural decisions. |
| `Diagram/` | Stores reusable diagrams, exported images, and visual references. |
| `HLD/` | Contains High-Level Design documents for project modules and features. |
| `SAD/` | Contains Software Architecture Design documents and architectural rationale. |
| `Specification/` | Stores detailed technical specifications, configuration formats, and design contracts. |
| `Presentations/` | Stores review decks and presentation materials. |
| `Requirement.txt` | Captures project-level or customer-level requirements. |

---

## Current Focus Areas

The repository currently includes documentation for several ModBus project areas, including but not limited to:

- `ModBusUIPresentationHelper`
- `ModBusUIDataHelper`
- `ModBusUIEventHelper`
- `ModBusThreadMonitor`
- UI helper runtime architecture
- Event-driven backend-to-frontend presentation flow
- QML lifecycle notification and data binding scope management

---

## Documentation Principles

All documents in this repository should follow these principles:

1. **Clear ownership boundary**  
   Each document should define which module owns the responsibility, which module consumes the behavior, and which module only acts as infrastructure.

2. **Traceable design flow**  
   Design decisions should be linked to Jira tickets, Confluence pages, commits, or review discussions when applicable.

3. **Consistent terminology**  
   Use consistent module names, interface names, event names, and scenario names across diagrams and documents.

4. **Layered and event-driven design clarity**  
   Runtime event flow may cross layers through EventSystem or callbacks, but compile-time ownership and dependency direction must remain clear.

5. **Diagram and document alignment**  
   Static view, dynamic view, interface tables, and sequence diagrams should describe the same behavior consistently.

---

## Naming Guidelines

### Document Naming

Recommended naming format:

```text
<ModuleName>_<DocumentType>_<Description>_v<Major.Minor>.<ext>
```

Examples:

```text
ModBusUIPresentationHelper_HLD_v1.0.docx
ModBusUIDataHelper_SAD_v1.1.docx
ModBusThreadMonitor_HLD_v1.0.pptx
```

### Scenario Naming

Recommended scenario naming format:

```text
SCN-<Number>: <Scenario Name>
```

Examples:

```text
SCN-1: Application Booting - Initialize PresentationHelper and Presentation Registry
SCN-2: QML Visual Object Lifecycle Notification
SCN-3: Backend Approved Create UI Presentation Object
SCN-4: Backend Approved Switch Scene and Activate Presentation Instance
SCN-5: Backend Approved Close UI Presentation Object
```

### Commit Message Format

Recommended commit message format:

```text
[ModBus2026][Document][<DocType>][<ModuleName>] <Summary>
[JIRA] <Jira link>
[Confluence] <Confluence link>
[Module] <Module path or module name>
[DESC][0] <Description item>
[DESC][1] <Description item>
[Verified] 1. Reviewed.
```

Example:

```text
[ModBus2026][Document][HLD][ModBusUIPresentationHelper] Completed Dynamic View SCN-3 SCN-4 and SCN-5 Diagrams
[JIRA] https://chuquocvu1234.atlassian.net/browse/MODBUS-107
[Confluence] https://chuquocvu1234.atlassian.net/wiki/spaces/ModBus/pages/58556417/HLD+ModBusUIPresentationHelper
[Module] ModBusAPI/ModBusUIPresentationHelper
[DESC][0] Added backend-approved create UI presentation object flow
[DESC][1] Added backend-approved switch scene and activate presentation instance flow
[DESC][2] Added backend-approved close UI presentation object flow
[Verified] 1. Reviewed.
```

---

## Contribution Workflow

1. Create a feature branch from `master`.

   ```text
   Feature/<ModuleName>_<Purpose>
   ```

   Example:

   ```text
   Feature/ModBusUIPresentationHelper_Designing_Document
   ```

2. Add or update the related documentation files.

3. Review document consistency:
   - Static view matches module responsibility.
   - Dynamic view matches runtime behavior.
   - Interface table matches sequence diagram.
   - Event payload and ownership are clearly described.
   - Failure and fallback paths are included if applicable.

4. Commit changes using the standard commit format.

5. Create a pull request into `master` with:
   - Summary
   - Change list
   - Review scope
   - Verification result
   - Related Jira and Confluence links

---

## Review Checklist

Before merging documentation changes, verify the following:

- [ ] Document title, module name, and version are correct.
- [ ] Architecture boundary is clearly described.
- [ ] Static view and dynamic view are consistent.
- [ ] Sequence diagrams include success and failure paths.
- [ ] Interface parameters match the latest agreed design.
- [ ] Backend, framework, API helper, and QML responsibilities are separated clearly.
- [ ] Event ownership is described when EventSystem is involved.
- [ ] Jira and Confluence references are included if applicable.
- [ ] Commit message follows the agreed format.
- [ ] Document has been reviewed.

---

## Related Links

- Jira: `https://chuquocvu1234.atlassian.net/`
- Confluence: `https://chuquocvu1234.atlassian.net/wiki/`
- ModBusUIPresentationHelper HLD: `https://chuquocvu1234.atlassian.net/wiki/spaces/ModBus/pages/58556417/HLD+ModBusUIPresentationHelper`

---

## Maintainer Notes

This repository should be treated as the source of truth for ModBus design documentation. When implementation changes affect architecture, module responsibilities, interface contracts, event payloads, or runtime behavior, the corresponding documents should be updated in the same development cycle.

