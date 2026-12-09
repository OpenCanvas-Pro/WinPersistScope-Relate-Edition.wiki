[Home](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/wiki) · [Getting Started](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/wiki/Getting-Started)

# <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/layers.svg" width="32" height="32" alt="" /> Graph Exploration

WinPersistScope Relate Edition transforms recorded Windows persistence evidence into an interactive graph investigation workspace.

The application combines the native graph capabilities of Relate with custom visualization, progressive exploration and evidence inspection mechanisms.

Interactive graph exploration does not require a local language model.

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/json.svg" width="25" height="25" alt="" /> Admitted Synthetic Datasets

The Research Preview includes two synthetic investigation scenarios.

| Dataset | Nodes | Directed relationships |
|---|---:|---:|
| G02 | 51 | 47 |
| G02-VAR-01 | 62 | 59 |

These datasets contain controlled structures designed to support graph exploration and bounded investigation experiments.

The application does not claim unrestricted admission of external datasets.

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/map.svg" width="25" height="25" alt="" /> Graph Layouts

Three visualization layouts provide different perspectives of the same admitted graph.

| Layout | Purpose |
|---|---|
| Organic | Explore connectivity and naturally distributed structures. |
| Hierarchical | Inspect directional relationships and structural levels. |
| Radial | Explore relationships through a radial arrangement. |

Changing the layout modifies the visual arrangement, not the underlying recorded graph.

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/contribute.svg" width="25" height="25" alt="" /> Progressive Graph Exploration

Progressive Graph Exploration allows users to investigate connections incrementally rather than displaying every relationship at once.

The exploration workflow includes:

- Selection of an eligible root node.
- Progressive disclosure of connected nodes and relationships.
- Hop-based exploration.
- Exploration metrics.
- Inspection of recorded paths and properties.

The visual exploration state remains distinct from the evidence admitted to a SMITH investigation.

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/evidence.svg" width="25" height="25" alt="" /> Ghosted Frontier

The Ghosted Frontier provides visual awareness of connections that have not yet been explicitly revealed.

| Visual state | Interpretation |
|---|---|
| Solid node or relationship | Revealed graph context. |
| Ghosted or dashed element | Unrevealed frontier context. |
| Selected node | Current exploration focus. |

Ghosted elements help users understand potential exploration directions without treating unrevealed context as validated investigation evidence.

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/layers.svg" width="25" height="25" alt="" /> Structural Groups

Structural Groups provide an additional visual layer for identifying related graph structures.

Visual grouping and contextual highlights support investigation and navigation.

They do not independently establish maliciousness, execution or a security verdict.

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/findings.svg" width="25" height="25" alt="" /> Investigation Priorities

The workspace provides visual mechanisms to identify recorded findings and investigation priorities.

Conflict indicators and structural highlights help users locate elements that deserve further inspection.

A highlighted node is not automatically a malicious artifact.

The underlying recorded evidence and its limitations must always be considered.

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/settings.svg" width="25" height="25" alt="" /> Floating Graph Toolbar

The Floating Graph Toolbar provides direct control over graph navigation.

| Control | Function |
|---|---|
| Zoom In | Increase graph magnification. |
| Zoom Out | Reduce graph magnification. |
| Fit to View | Adjust the graph to the available viewport. |
| Reset Layout | Restore the graph layout. |
| Expand Graph / Restore Workspace | Switch between expanded graph visualization and the standard workspace. |

These controls affect the visualization workspace rather than the underlying recorded dataset.

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/evidence.svg" width="25" height="25" alt="" /> Evidence Inspection

Graph exploration is complemented by recorded entity properties, relationship inspection and investigation evidence.

The application distinguishes:

- Visual graph context.
- Recorded entity attributes.
- Retrieved relationships.
- Validated investigation facts.
- Investigation execution details.

Visual proximity alone does not establish causality or evidentiary validity.

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/terminal.svg" width="25" height="25" alt="" /> Guided and AI-Assisted Investigation

| Capability | G02 | G02-VAR-01 |
|---|---|---|
| Interactive graph exploration | Supported | Supported |
| Guided investigation | Supported | Unavailable |
| Selected experimental SMITH operations | Supported* | Supported* |

\* Subject to environment readiness, supported operations and investigation admission.

Guided investigation does not require Ollama or Gemma.

SMITH investigations are governed separately from interactive visual exploration.

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/safety.svg" width="25" height="25" alt="" /> Investigation Boundaries

The Research Preview supports exploration of recorded synthetic evidence.

- Recorded connections do not independently establish execution or maliciousness.
- Visual exploration does not authorize unrestricted graph queries.
- Unrevealed graph context is not automatically admitted as investigation evidence.
- SMITH retrieval limits are distinct from visual exploration limits.
- Production qualification and arbitrary dataset admission are outside the demonstrated scope.

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/book.svg" width="25" height="25" alt="" /> Further Reading

- [How We Use Relate](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/architecture/HOW-WE-USE-RELATE.md)
- [Relate Capability Utilization Matrix](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/architecture/RELATE-CAPABILITY-UTILIZATION-MATRIX.md)
- [Architecture and Governance](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/tree/main/docs/architecture)
- [Agent SMITH Investigation Cookbook](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/user-guide/AGENT-SMITH-INVESTIGATION-COOKBOOK.md)

---

[Return to Wiki Home](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/wiki)