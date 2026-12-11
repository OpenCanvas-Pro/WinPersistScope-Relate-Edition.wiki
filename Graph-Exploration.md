[Home](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/wiki) · [Getting Started](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/wiki/Getting-Started) · [Screenshot Gallery](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/SCREENSHOT-GALLERY.md) · [Official Demo](https://www.youtube.com/watch?v=PIcwgZKBZEg)

# <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/layers.svg" width="32" height="32" alt="" /> Graph Exploration

**Official Documentation · Research Preview v0.1.0 · December 2026**

WinPersistScope Relate Edition transforms recorded Windows persistence evidence into an interactive graph investigation workspace.

The application combines persistent local Relate graph storage and governed retrieval with custom visualization, progressive exploration and evidence inspection mechanisms. Graph layout and visual interaction are provided by the application, not by Relate itself.

Interactive graph exploration does not require Ollama, Gemma or a cloud AI account. The required Core runtimes must still be installed.

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/json.svg" width="25" height="25" alt="" /> Admitted Synthetic Datasets

The Research Preview includes two controlled synthetic investigation scenarios.

| Dataset | Nodes | Directed relationships | Persistent database |
|---|---:|---:|---|
| G02 — Reference Synthetic Corpus | 51 | 47 | [Dataset resources](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/tree/main/resources/datasets/g02-rev55) |
| G02-VAR-01 — Controlled Structural Variation | 62 | 59 | [Dataset resources](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/tree/main/resources/datasets/g02-var-01-rev1) |

These datasets contain controlled structures designed to support graph exploration and bounded investigation experiments. The application does not claim unrestricted admission of external datasets.

[![Available synthetic datasets](https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/screenshots/02-datasets.png)](https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/screenshots/02-datasets.png)

*Dataset selection — two persistent local graph snapshots.*

See [Getting Started](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/wiki/Getting-Started) for installation and independent database download instructions.

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/map.svg" width="25" height="25" alt="" /> Graph Layouts

Three visualization layouts provide different perspectives of the admitted graph.

| Layout | Purpose |
|---|---|
| Organic | Explore connectivity and naturally distributed structures. |
| Hierarchical | Inspect directional relationships and structural levels. |
| Radial | Explore relationships through a radial arrangement. |

Changing the layout modifies the visual arrangement, not the underlying recorded graph. Visual hierarchy does not establish causality.

### Organic

[![Organic layout](https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/screenshots/03-organic-layout.png)](https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/screenshots/03-organic-layout.png)

*Organic arrangement of connected graph context.*

### Hierarchical

[![Hierarchical layout](https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/screenshots/04-hierarchical-layout.png)](https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/screenshots/04-hierarchical-layout.png)

*Layered visualization of recorded graph structure.*

### Radial

[![Radial layout](https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/screenshots/05-radial-layout.png)](https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/screenshots/05-radial-layout.png)

*Radial visualization of the admitted graph.*

The examples illustrate the available visualization modes; they are not a controlled comparison of layout performance.

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/contribute.svg" width="25" height="25" alt="" /> Progressive Graph Exploration

Progressive Graph Exploration allows users to investigate connections incrementally rather than displaying every relationship at once.

### Interactive exploration workflow

1. Select an eligible node in the graph.
2. Right-click the selected node to open its contextual radial menu. Alternatively, focus the node and press `Shift + F10` or the keyboard Menu key.
3. Use **Start here** when available to initiate progressive exploration from the selected node. Progressive Exploration can also be enabled using the workspace toggle and Explore panel.
4. Inspect the root and its Ghosted Frontier, representing known eligible neighbors that have not yet been revealed.
5. Use the available radial menu actions or the Explore panel to reveal additional nodes and successive hops.
6. Review exploration metrics and inspect recorded connections and properties.

### Contextual radial menu

| Action | Function |
|---|---|
| Connections | Inspect the recorded connections of the selected node. |
| Focus | Focus the visualization on the selected node. |
| Start here | Initiate progressive exploration from the selected node. |
| Expand | Reveal eligible neighboring graph elements. |
| Collapse | Collapse the selected exploration branch. |
| Full Graph | Return to the full eligible graph view, subject to active filters. |

Available actions depend on the current exploration state and node eligibility.

The contextual radial menu is distinct from the Radial graph layout. Opening it does not authorize evidence retrieval or execute an AI investigation.

### Select a node and open the radial menu

[![Progressive exploration A](https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/screenshots/06-a-progressive-root.png)](https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/screenshots/06-a-progressive-root.png)

*Contextual radial menu opened on the selected node.*

### Root and Ghosted Frontier

[![Progressive exploration B](https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/screenshots/06-b-progressive-root.png)](https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/screenshots/06-b-progressive-root.png)

*Initial exploration state — root and Ghosted Frontier.*

### First-hop expansion

[![Progressive exploration C](https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/screenshots/06-c-progressive-root.png)](https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/screenshots/06-c-progressive-root.png)

*First-hop expansion with revealed neighbors and remaining frontier.*

The visual exploration state remains distinct from evidence admitted to a SMITH investigation.

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/evidence.svg" width="25" height="25" alt="" /> Ghosted Frontier

The Ghosted Frontier provides visual awareness of known eligible connections that have not yet been explicitly revealed.

| Visual state | Interpretation |
|---|---|
| Solid node or relationship | Revealed graph context. |
| Ghosted or dashed element | Eligible unrevealed frontier context. |
| Selected node | Current exploration focus. |

Ghosted elements help users understand available exploration directions without treating unrevealed context as validated investigation evidence. See the three Progressive Graph Exploration screenshots above.

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/layers.svg" width="25" height="25" alt="" /> Structural Groups and Collection Sources

Structural Groups provide an additional visual layer for identifying related graph structures. Collection Sources offer another perspective on recorded context.

[![Structural Groups](https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/screenshots/07-a-structural-groups.png)](https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/screenshots/07-a-structural-groups.png)

*Structural grouping and contextual graph highlights.*

[![Collection Sources](https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/screenshots/07-b-collection-sources.png)](https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/screenshots/07-b-collection-sources.png)

*Visualization organized by recorded collection sources.*

Grouping and contextual highlights support navigation and investigation. They do not independently establish maliciousness, execution or a security verdict.

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/findings.svg" width="25" height="25" alt="" /> Investigation Priorities

The workspace provides visual mechanisms to identify recorded findings and investigation priorities. Conflict indicators and structural highlights help users locate elements that deserve further inspection.

A highlighted node is not automatically a malicious artifact. The underlying recorded evidence and its limitations must always be considered.

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/settings.svg" width="25" height="25" alt="" /> Floating Graph Toolbar

The Floating Graph Toolbar provides direct control over graph navigation through mouse interaction and keyboard shortcuts.

| Control | Keyboard shortcut | Function |
|---|---|---|
| Zoom In | `+`, `=` or `Num +` | Increase magnification around the viewport center. |
| Zoom Out | `-` or `Num -` | Reduce magnification around the viewport center. |
| Fit to View | `F` | Fit the currently visible graph scope inside the canvas. |
| Reset Layout | `R` | Recalculate node positions and clear node selection within the current scope. |
| Expand Graph / Restore Workspace | `F11` | Switch between expanded graph visualization and the standard workspace. |

**Complementary shortcut:** `Esc` exits the expanded workspace first, or restores the previous scoped graph view when applicable. It is not a separate Floating Graph Toolbar button.

Most graph navigation shortcuts require keyboard focus within the graph canvas. F11 can also operate within the Investigation Workspace outside text-entry controls. Shortcuts respect the current application state and control availability.

### Additional Mouse and Keyboard Controls

| Interaction | Mouse / Keyboard | Function |
|---|---|---|
| Zoom at pointer | Mouse wheel | Change graph magnification around the pointer. |
| Pan graph | Drag empty canvas | Move the graph viewport. |
| Select node | Left-click node | Select a visible node and inspect its recorded properties. |
| Move node | Drag node | Adjust the visual position of a node. |
| Open contextual radial menu | Right-click node / `Shift + F10` / Menu key | Access contextual node actions. |
| Inspect relationship | Click relationship | Inspect an exact recorded relationship and its properties. |
| Navigate focus | `Tab` / `Shift + Tab` | Move keyboard focus between enabled controls. |

For the complete control catalog, open **Settings → Controls & Shortcuts**.

[![Expanded graph workspace](https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/screenshots/09-expanded-workspace.png)](https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/screenshots/09-expanded-workspace.png)

*Expanded workspace for focused visualization and navigation.*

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

### Entity properties

[![Recorded entity properties](https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/screenshots/08-entity-properties.png)](https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/screenshots/08-entity-properties.png)

*Inspection of selected entity properties and structural context.*

### Directed investigation evidence

[![Directed relationship investigation](https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/screenshots/14-smith-VAR-directed-relationships.png)](https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/screenshots/14-smith-VAR-directed-relationships.png)

*Selected SMITH investigation on G02-VAR-01 — two outgoing HAS_ACTION relationships of TASK-0000.*

### Supporting evidence and execution details

[![Supporting evidence and execution details](https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/screenshots/15-16-supporting-evidence-and-execution-details.png)](https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/screenshots/15-16-supporting-evidence-and-execution-details.png)

*Recorded supporting evidence and UI execution details from a selected investigation.*

Visual proximity alone does not establish causality or evidentiary validity. Execution details describe the investigation workflow, not proof that a Windows persistence artifact executed.

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/terminal.svg" width="25" height="25" alt="" /> Guided and AI-Assisted Investigation

| Capability | G02 | G02-VAR-01 |
|---|---|---|
| Interactive graph exploration | Supported | Supported |
| Guided investigation | Supported | Unavailable |
| Selected experimental SMITH operations | Conditional | Conditional |

SMITH operations are subject to environment readiness, supported formulations and investigation admission. Guided investigation is deterministic and does not require Ollama or Gemma.

[![Guided investigation on G02](https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/screenshots/10-guided-investigation.png)](https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/screenshots/10-guided-investigation.png)

*Selected deterministic investigation on the reference synthetic corpus.*

[![Evidence Explorer](https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/screenshots/11-evidence-explorer.png)](https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/screenshots/11-evidence-explorer.png)

*Evidence Explorer displaying investigation evidence and provenance information.*

SMITH investigations are governed separately from interactive visual exploration. See the [selected investigation recipes](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/user-guide/SMITH-COOKBOOK.md) for supported examples.

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/safety.svg" width="25" height="25" alt="" /> Investigation Boundaries

The Research Preview supports exploration of recorded synthetic evidence.

- Recorded connections do not independently establish execution, maliciousness or global absence.
- Visual exploration does not authorize unrestricted graph queries.
- Unrevealed graph context is not automatically admitted as investigation evidence.
- SMITH retrieval is read-only and bounded to one hop and at most 32 facts; visual exploration has a separate scope.
- Production qualification, live endpoint investigation and arbitrary dataset admission are outside the demonstrated scope.

The screenshots illustrate selected application states, not a general accuracy benchmark or proof of security conclusions.

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/book.svg" width="25" height="25" alt="" /> Further Reading

- [Getting Started](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/wiki/Getting-Started)
- [How We Use Relate](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/architecture/HOW-WE-USE-RELATE.md)
- [Relate Capability Utilization Matrix](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/architecture/RELATE-CAPABILITY-UTILIZATION-MATRIX.md)
- [Architecture and Governance](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/tree/main/docs/architecture)
- [Agent SMITH Investigation Cookbook](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/user-guide/AGENT-SMITH-INVESTIGATION-COOKBOOK.md)
- [Official Screenshot Gallery](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/SCREENSHOT-GALLERY.md)
- [Official Demonstration — YouTube (1:55)](https://www.youtube.com/watch?v=PIcwgZKBZEg)
- [Neo4j Relate Hackathon 2026 — Devpost](https://devpost.com/software/winpersistscope-relate-edition)

---

**WinPersistScope — From recorded observations to governed graph intelligence.**

An independent open-source project by OpenCanvas Pro™.

[Return to Wiki Home](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/wiki)
