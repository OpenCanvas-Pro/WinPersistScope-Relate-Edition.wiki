[Home](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/wiki) · [Graph Exploration](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/wiki/Graph-Exploration) · [Agent SMITH](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/wiki/Agent-SMITH)

# <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/contribute.svg" width="32" height="32" alt="" /> Powered by Relate

Relate is the local graph database engine at the foundation of WinPersistScope Relate Edition.

Its property graph model, typed relationships and query capabilities provide the structural foundation for connecting and retrieving recorded Windows persistence evidence.

WinPersistScope extends this foundation with a governed investigation environment, interactive visualization, evidence validation and optional local AI.

**Reference graph engine: Relate 1.2.0**

**Storage mode:** single-file persistent local graph databases (`.rl`).

**Public release:** [Research Preview v0.1.0](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/releases/tag/v0.1.0-relate).

[Official demonstration — YouTube (1:55)](https://www.youtube.com/watch?v=PIcwgZKBZEg) · [Hackathon submission — Devpost](https://devpost.com/software/winpersistscope-relate-edition)

![Application overview showing the Relate engine and active synthetic dataset.](https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/screenshots/01-overview.png)

*Application overview showing the Relate engine and active synthetic dataset.*


---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/mission.svg" width="25" height="25" alt="" /> Why Relate?

Windows persistence observations are naturally interconnected.

Registry entries, scheduled tasks, recorded paths, findings and evidence references can describe different aspects of related system artifacts.

Representing these observations as a graph allows investigators to examine structural relationships rather than interpret every record in isolation.

Relate provides the local graph foundation for this investigation model.

Its role in the Research Preview includes:

- Local graph storage.
- Structured representation of recorded entities.
- Typed and directed relationships.
- Graph pattern matching.
- Bounded evidence retrieval.
- Controlled structural investigation.

The presence of a recorded relationship does not independently establish execution, causality or maliciousness.

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/cpu.svg" width="25" height="25" alt="" /> Integration Architecture

WinPersistScope integrates Relate through a supervised execution bridge and the Relate CLI.

The current Research Preview does not use native in-process .NET embedding.

```mermaid
flowchart TD
    subgraph APP["WinPersistScope Application"]
        UI[WPF Investigation Workspace]
        G[Guided Investigation]
        S[Agent SMITH]
        H[Host Policy and Admission]
        V[Evidence and Claim Validation]

        UI --> G
        UI --> S
        G --> H
        S --> H
    end

    subgraph BRIDGE["Controlled Integration"]
        B[Supervised Execution Bridge]
    end

    subgraph ENGINE["Relate 1.2.0"]
        R[Relate CLI]
        Q[Graph Query Engine]
        D[(Admitted Local Graph Store)]

        R --> Q
        Q --> D
        D --> Q
    end

    H --> B
    B --> R
    Q -->|Retrieved records via CLI and bridge| V
    V --> UI
```

This diagram represents conceptual responsibilities and integration boundaries, not a complete runtime call trace.

The application controls which investigation operations are admitted and how returned records are interpreted.

Relate provides graph retrieval capabilities; WinPersistScope supplies the investigation policy, evidence binding and validation mechanisms.

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/contribute.svg" width="25" height="25" alt="" /> Native Relate Capabilities

The Research Preview uses documented native graph capabilities within a controlled application scope.

| Relate capability | WinPersistScope application |
|---|---|
| Local graph database | Admitted synthetic investigation snapshots |
| Local .rl stores | Persistent local graph storage |
| Property graph model | Structured representation of recorded evidence |
| Node labels | Entity classification |
| Node properties | Recorded attributes and metadata |
| Relationship types | Connection semantics |
| Directed relationships | Incoming and outgoing connection analysis |
| Cypher query engine | Governed evidence retrieval |
| Graph pattern matching | Approved structural investigation patterns |
| Bounded traversal | Guided structural investigation |
| Graph construction and import | Reconstruction from validated synthetic corpora |
| Graph data retrieval | Inspection of nodes, relationships and properties |
| Relate CLI | Supervised execution interface |
| Local store reopening | Reuse of admitted graph snapshots |

Cycle exploration is also documented in the historical capability matrix as an experimental investigation capability.

The availability of a native capability does not imply unrestricted use or production qualification.

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/evidence.svg" width="25" height="25" alt="" /> Evidence Graph

The Evidence Graph organizes recorded entities, attributes, relationships and provenance references into a connected investigation structure.

The Research Preview includes two admitted synthetic graph datasets.

| Dataset | Nodes | Directed relationships |
|---|---:|---:|
| G02 | 51 | 47 |
| G02-VAR-01 | 62 | 59 |

These graphs support controlled investigation scenarios and comparative experiments.

They do not represent independently verified endpoint telemetry.

Dataset identity, admission and integrity verification are WinPersistScope application responsibilities rather than native Relate cryptographic guarantees.

![The two admitted synthetic datasets in the published application.](https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/screenshots/02-datasets.png)

*The two admitted synthetic datasets in the published application.*

### Persistent storage — download the actual Relate databases

Each admitted snapshot uses a separate persistent `.rl` file. The application reopens existing snapshots rather than rebuilding them during dataset activation. Single-file storage supports portability, independent inspection and reproducible dataset comparisons.

| Dataset | Persistent file | Repository resources |
|---|---|---|
| G02 | [Download database.rl](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/raw/refs/heads/main/resources/datasets/g02-rev55/database.rl) | [Dataset directory](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/tree/main/resources/datasets/g02-rev55) |
| G02-VAR-01 | [Download database.rl](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/raw/refs/heads/main/resources/datasets/g02-var-01-rev1/database.rl) | [Dataset directory](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/tree/main/resources/datasets/g02-var-01-rev1) |

The files can be independently inspected with Relate 1.2.0. Preserve the original files and their integrity metadata; use separate copies for any experiments that modify the database.

[Relate 1.2.0 Windows x64 executable](https://github.com/relatedb/relate/releases/download/v1.2.0/relate-windows-amd64.exe) · [Official Setup Guide](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/SETUP.md)


---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/safety.svg" width="25" height="25" alt="" /> Governed Graph Retrieval

Relate provides the query engine, while WinPersistScope controls operational authority.

The investigation layer uses approved query templates and bounded execution contracts.

| Responsibility | Application boundary |
|---|---|
| Dataset admission | WinPersistScope host |
| Investigation authorization | WinPersistScope host policy |
| Query execution | Relate through the supervised bridge |
| Fact validation | WinPersistScope |
| Evidence binding | WinPersistScope |
| Response generation | Governed application and optional local AI |

SMITH investigations remain bounded to one hop and at most 32 retrieved facts.

Guided investigation on G02 includes separately defined structural investigation contracts.

The language model is not authorized to issue unrestricted Cypher or modify the graph database.

![Selected SMITH execution on G02-VAR-01: two outgoing HAS_ACTION relationships retrieved and highlighted.](https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/screenshots/14-smith-VAR-directed-relationships.png)

*Selected SMITH execution on G02-VAR-01: two outgoing HAS_ACTION relationships retrieved and highlighted.*

The question `Show outgoing recorded connections of TASK-0000.` illustrates directional retrieval relative to the subject. This selected execution displayed 2/2 claims validated, 2/2 answer coverage and 2/2 narrative coverage. These are contract-specific observations, not a general accuracy benchmark.


![Supporting facts and execution details for the selected directed relationship investigation.](https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/screenshots/15-16-supporting-evidence-and-execution-details.png)

*Supporting facts and execution details for the selected directed relationship investigation.*


---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/layers.svg" width="25" height="25" alt="" /> What WinPersistScope Adds

The application extends the graph engine with a dedicated investigation and visualization environment.

### Investigation and governance

- Dataset identity and admission.
- Snapshot integrity verification.
- Governed query templates.
- Evidence binding and recorded provenance.
- Supervised execution.
- Semantic policy and controlled rejection.
- Fact and claim validation.
- Evidence-grounded responses and deterministic fallback.

### Visualization and interaction

- Organic, Hierarchical and Radial layouts.
- Progressive Graph Exploration.
- Ghosted Frontier.
- Structural Groups.
- Conflict node highlighting.
- Investigation priorities.
- Floating Graph Toolbar.
- Node and relationship inspection.
- Expanded graph workspace.

These visualization features belong to the WPF/MSAGL/application layer rather than the native Relate engine.

Interactive exploration of an already loaded graph does not necessarily execute a new database query on each interaction.

![Structural grouping provided by the application visualization layer.](https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/screenshots/07-a-structural-groups.png)

*Structural grouping provided by the application visualization layer.*


See [Graph Exploration](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/wiki/Graph-Exploration) for the visualization overview.

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/settings.svg" width="25" height="25" alt="" /> Two Investigation Paths

| Characteristic | Guided | Agent SMITH |
|---|---|---|
| Graph engine | Relate | Relate |
| Local language model | Not required | Gemma 4 |
| Investigation planning | Predefined governed contracts | Bounded semantic planning |
| Dataset scope | G02 | G02 and G02-VAR-01 |
| Operational authority | Application-controlled | Application-controlled |
| Execution | Governed read-only | Governed read-only |

The integrated Research Preview offers deterministic Guided investigation on G02.

![Deterministic Guided investigation on G02, without a language model.](https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/screenshots/10-guided-investigation.png)

*Deterministic Guided investigation on G02, without a language model.*


![Evidence Explorer exposing recorded provenance and investigation evidence.](https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/screenshots/11-evidence-explorer.png)

*Evidence Explorer exposing recorded provenance and investigation evidence.*


Agent SMITH provides selected experimental natural-language operations, subject to local AI readiness, semantic support and investigation admission.

Earlier Gemma 3 experiments and historical manual-consent protocols are not the current product workflow.

For a documented comparison of identical questions across the two snapshots, see [Agent SMITH](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/wiki/Agent-SMITH).

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/book.svg" width="25" height="25" alt="" /> Relate Capability Utilization Matrix

The project maintains a detailed capability inventory documenting the relationship between the Relate engine and WinPersistScope.

The English condensed edition preserves 67 inventory identifiers from the historical matrix, revision 0.11.0, dated December 2, 2026.

| Inventory category | Identifier range | Entries |
|---|---|---:|
| Native Relate capabilities | REL-01 to REL-15 | 15 |
| WinPersistScope capabilities built on Relate | WPS-REL-01 to WPS-REL-13 | 13 |
| Visual and interaction layer | VIS-01 to VIS-13 | 13 |
| Future investigation candidates | FUT-01 to FUT-26 | 26 |
| **Total documented inventory** | | **67** |

These are inventory entries, not 67 implemented features.

The matrix distinguishes documented use, experimental implementation, exclusions, unidentified capabilities and future proposals.

It also separates local execution evidence, offline verification, documentary observations and tests that have not been performed.

### Complete technical documents

- **[Relate Capability Utilization Matrix](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/architecture/RELATE-CAPABILITY-UTILIZATION-MATRIX.md)** — Detailed capability inventory, evidence classifications, implementation boundaries and future investigation candidates.
- **[How We Use Relate](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/architecture/HOW-WE-USE-RELATE.md)** — Integration overview and application responsibilities.

No overall percentage of Relate utilization is claimed.

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/map.svg" width="25" height="25" alt="" /> Future Research Opportunities

The capability inventory identifies several directions for future investigation.

| Research direction | Potential application |
|---|---|
| Vector and hybrid retrieval | Semantic evidence selection |
| Native .NET integration | Alternative application-to-engine integration |
| Governed graph memory | Persistent knowledge with explicit provenance |
| Native schema discovery | Portable structural context |
| Graph analytics | Structural investigation and analysis |
| Ontology Graph Spec | Explicit dataset semantics |
| Native CLI telemetry | Operational observability |
| MCP integration | Alternative governed tool access |
| Investigation audit graph | Traceable operational records |
| Scalability and memory sizing | Resource-aware graph investigation |
| Crash recovery and concurrency | Operational resilience |

These are research candidates, not features claimed for the current hackathon submission.

Their availability, compatibility and suitability require version-specific verification.

Historical native schema discovery experiments were performed, but the R1.8B structural-context enrichment candidate was rejected after its recorded decision results declined from 7/10 to 6/10.

No retrieval was performed in that experiment.

Negative results are preserved as part of the scientific research record.

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/safety.svg" width="25" height="25" alt="" /> Integration Boundaries

The current Research Preview does not claim:

- Native in-process .NET integration.
- Unrestricted model-generated Cypher.
- Arbitrary external dataset admission.
- Production-scale graph qualification.
- Qualified concurrent access or crash recovery.
- Generalized malware detection.
- Unrestricted natural-language multi-hop investigation.
- Implementation of all capabilities listed in the future research inventory.

Graph connectivity and recorded properties must be interpreted within their evidentiary and operational context.

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/book.svg" width="25" height="25" alt="" /> Official Relate Resources

- [Relate Documentation](https://relatedb.ai/docs/)
- [Relate GitHub Repository](https://github.com/relatedb/relate)
- [Relate 1.2.0 Release](https://github.com/relatedb/relate/releases/tag/v1.2.0)
- [Sizing and Memory Documentation](https://relatedb.ai/docs/guides/operate/sizing-and-memory/)

WinPersistScope Relate Edition is an independent open-source project developed by OpenCanvas Pro™ for the Neo4j Relate Hackathon.

Technology integration does not imply endorsement by the respective technology providers.

---

## Project resources

- [Public repository](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition)
- [Judges' Guide](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/JUDGES-GUIDE.md)
- [Official Screenshot Gallery](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/SCREENSHOT-GALLERY.md)
- [Official demonstration — YouTube](https://www.youtube.com/watch?v=PIcwgZKBZEg)
- [Devpost submission](https://devpost.com/software/winpersistscope-relate-edition)

---

**WinPersistScope — From recorded observations to governed graph intelligence.**

[Return to Wiki Home](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/wiki)