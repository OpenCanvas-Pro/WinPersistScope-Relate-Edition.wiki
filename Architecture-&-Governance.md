[Home](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/wiki) · [Agent SMITH](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/wiki/Agent-SMITH) · [Powered by Relate](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/wiki/Powered-by-Relate)

# <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/cpu.svg" width="32" height="32" alt="" /> Architecture & Governance

WinPersistScope Relate Edition is designed around a separation of responsibilities between interactive visualization, graph storage, semantic interpretation, operational authorization and evidence validation.

The architecture places application-controlled contracts above language-model proposals.

Its objective is bounded and auditable investigation assistance, rather than unrestricted autonomous execution.

**Research Preview v0.1.0 · Public release approved December 10, 2026.**

**The model does not control the evidence.**

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/mission.svg" width="25" height="25" alt="" /> Architectural Principles

| Principle | Design objective |
|---|---|
| Local-first | Keep graph retrieval and optional model inference local. |
| Separation of authority | Distinguish model proposals from operational authorization. |
| Dataset admission | Restrict investigations to admitted graph identities. |
| Bounded execution | Execute supported operations under explicit contracts. |
| Evidence grounding | Associate answers with retrieved and validated facts. |
| Traceability | Expose supporting evidence and execution information. |
| Controlled abstention | Reject or clarify requests that cannot be safely or adequately answered. |
| Scientific integrity | Preserve negative results, uncertainties and historical evidence. |

These principles describe the architecture and its research objectives, not an independent security certification.

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/layers.svg" width="25" height="25" alt="" /> System Components

| Component | Responsibility |
|---|---|
| WPF Desktop Application | User interface and investigation workspace |
| MSAGL and WPF Visualization | Interactive graph presentation |
| Workspace Python Runtime | Workspace and graph integration support |
| SMITH Python Runtime | Governed natural-language investigation support |
| Host Semantic Policy | Intent assessment and operation admission |
| Supervised Execution Bridge | Controlled interaction with the graph engine |
| Relate 1.2.0 | Local graph storage and bounded retrieval |
| Ollama | Optional local inference runtime |
| Gemma 4 | Approved experimental language-model profile |
| Evidence Validation | Fact binding, claim validation and response constraints |

The two Python runtime roles are explicitly distinguished in the integrated Research Preview.

Relate is accessed through a supervised CLI rather than native in-process .NET embedding.

The Core environment includes both Python runtime roles and Relate. Ollama and Gemma are optional for interactive graph exploration and deterministic Guided investigation on G02. See the [Setup Guide](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/SETUP.md) for the exact runtime versions and provisioning instructions.

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/cpu.svg" width="25" height="25" alt="" /> Conceptual System Architecture

```mermaid
flowchart TD
    U[Human Investigator] --> UI[WPF Investigation Workspace]

    UI --> VIS[Interactive Visualization]
    UI --> G[Guided Investigation]
    UI --> S[Agent SMITH]

    S <--> AI[Optional Local Gemma 4]

    G --> H[Host Policy and Admission]
    S --> H

    H --> B[Supervised Execution Bridge]
    H --> C[Controlled Clarification or Rejection]

    B --> R[Relate CLI]
    R <--> D[(Admitted Graph Snapshot)]

    B --> V[Evidence Binding and Validation]
    V --> A[Bounded Response]
    A --> E[Supporting Evidence and Execution Details]

    C --> UI

    classDef workspace fill:#102D3D,stroke:#7DF8E1,color:#ECFFFC,stroke-width:2px
    classDef ai fill:#302744,stroke:#C4ABF0,color:#F5EFFF,stroke-width:2px
    classDef policy fill:#382F22,stroke:#FFCA66,color:#FFF3D6,stroke-width:2px
    classDef evidence fill:#123C35,stroke:#7DF8E1,color:#ECFFFC,stroke-width:2px
    class U,UI,VIS,G,B workspace
    class S,AI ai
    class H,C policy
    class R,D,V,A,E evidence
```

The diagram illustrates conceptual responsibilities, not an exhaustive component diagram or runtime call trace.

Local schema answers, deterministic responses and other supported paths may not require model inference or graph retrieval. The diagram groups responsibilities; it does not imply that model planning always occurs before host assessment or that every admitted request requires a Relate query. The host retains authority over the proposed operation before execution.

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/safety.svg" width="25" height="25" alt="" /> Operational Authority

The central governance mechanism separates language-model interpretation from execution authority.

| Actor or component | Authority |
|---|---|
| Human investigator | Select datasets and submit investigation requests. |
| Language model | Assist with interpretation and bounded planning. |
| Application host | Assess intent, enforce policy and admit supported operations. |
| Execution bridge | Perform authorized and supervised operations. |
| Relate engine | Execute permitted graph queries. |
| Validation layer | Evaluate returned facts and applicable answer obligations. |

The language model does not receive unrestricted Cypher access, arbitrary command execution or graph-write authority.

The integrated preview uses the following execution policy:

`PRODUCT_GOVERNED_READ_ONLY`

This policy differs from the historical manual-consent research protocol.

The change in product workflow does not retroactively modify the requirements of historical experiments.

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/json.svg" width="25" height="25" alt="" /> Dataset Identity and Admission

The application operates on explicitly admitted synthetic graph snapshots.

Dataset admission establishes the permitted investigation context.

| Control | Purpose |
|---|---|
| Dataset identity | Distinguish admitted investigation corpora. |
| Snapshot integrity | Check the expected local data representation. |
| Entity authentication | Resolve subjects against the admitted context. |
| Schema constraints | Restrict operations to supported structural contracts. |
| Generation-specific admission | Associate investigation authority with the active admitted context. |

Matching graph counts do not establish graph identity.

The presence of a recorded entity in one corpus does not establish its presence in another.

Integrity verification does not independently prove the authenticity of real-world endpoint observations.

| Admitted snapshot | Nodes | Directed relationships | Persistent database |
|---|---:|---:|---|
| G02 | 51 | 47 | [Download .rl](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/raw/refs/heads/main/resources/datasets/g02-rev55/database.rl) |
| G02-VAR-01 | 62 | 59 | [Download .rl](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/raw/refs/heads/main/resources/datasets/g02-var-01-rev1/database.rl) |

[![Admitted synthetic datasets](https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/screenshots/02-datasets.png)](https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/screenshots/02-datasets.png)

*The two synthetic snapshots provide distinct recorded contexts. Dataset counts alone are not proof of identity.*

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/evidence.svg" width="25" height="25" alt="" /> Evidence Contracts

The application distinguishes several layers of information.

| Information layer | Meaning |
|---|---|
| Recorded observation | An attribute or relationship contained in the admitted dataset. |
| Visual context | Information presented by the graph workspace. |
| Retrieved fact | A record returned within an authorized investigation. |
| Validated claim | An applicable claim assessed against admitted evidence. |
| Generated narrative | A bounded explanation of the investigation result. |
| Execution information | Operational details associated with the investigation. |

These layers are related but not interchangeable.

Ghosted visual context is not automatically admitted as answer evidence.

Recorded provenance pointers identify documentary locations; they do not independently authenticate or reopen the original source material.

[![Supporting evidence and execution details](https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/screenshots/15-16-supporting-evidence-and-execution-details.png)](https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/screenshots/15-16-supporting-evidence-and-execution-details.png)

*Official application capture showing the separation of the answer, supporting evidence and execution diagnostics. Displayed diagnostics do not replace original execution receipts.*

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/findings.svg" width="25" height="25" alt="" /> Intent Preservation and Answer Sufficiency

A central research question is whether the system can preserve the investigator's intended operation while producing an evidence-supported answer.

These are separate requirements.

An answer may be grounded in valid retrieved facts and still address the wrong question.

The research architecture therefore distinguishes:

- Semantic interpretation.
- Requested operation and subject.
- Relationship direction.
- Authorization and answerability.
- Evidence retrieval.
- Claim validation.
- Answer sufficiency.

Controlled clarification or rejection can prevent an unsupported operation, but unnecessary abstention remains a functional limitation.

Correct containment must not be confused with correct semantic interpretation.

### Direction-sensitive example

With G02-VAR-01 admitted, the selected investigation `Show outgoing recorded connections of TASK-0000.` retrieved two outgoing `HAS_ACTION` relationships. The displayed claim, answer and narrative coverage metrics were each 2/2 for that selected result. This does not establish correct handling of all directional formulations.

[![Directed relationship investigation](https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/screenshots/14-smith-VAR-directed-relationships.png)](https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/screenshots/14-smith-VAR-directed-relationships.png)

*Selected documented result: direction is relative to the investigated subject. Highlighted evidence is distinct from surrounding visual context.*

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/safety.svg" width="25" height="25" alt="" /> Controlled Investigation Lifecycle

The following diagram describes a simplified conceptual decision process.

```mermaid
flowchart TD
    A[Investigation request] --> B{Supported intent and context?}

    B -->|No or uncertain| C[Clarify or reject]
    B -->|Yes| D{Operation admitted?}

    D -->|No| C
    D -->|Yes| E[Authorized investigation]

    E --> F[Retrieve or resolve recorded information]
    F --> G{Applicable evidence obligations satisfied?}

    G -->|Yes| H[Bounded evidence-grounded answer]
    G -->|No or uncertain| I[Controlled limited response or fallback]

    classDef workspace fill:#102D3D,stroke:#7DF8E1,color:#ECFFFC,stroke-width:2px
    classDef policy fill:#382F22,stroke:#FFCA66,color:#FFF3D6,stroke-width:2px
    classDef evidence fill:#123C35,stroke:#7DF8E1,color:#ECFFFC,stroke-width:2px
    class A,E,F workspace
    class B,C,D,G,I policy
    class H evidence
```

This is a conceptual representation of the governance approach, not a claim that every runtime request follows an identical sequence.

Technical failures, semantic failures, policy rejection and insufficient evidence must remain distinguishable.

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/settings.svg" width="25" height="25" alt="" /> Execution and Environment Boundaries

Core graph exploration is distinct from optional local AI readiness.

| Control | Purpose |
|---|---|
| Environment verification | Assess required dependency states. |
| Model identity verification | Establish compatibility with the approved model profile. |
| Model preparation | Prepare the already validated local model. |
| Investigation admission | Determine whether the requested operation is permitted. |

A successful dependency check does not authorize every investigation.

Model availability does not establish semantic correctness.

The application does not authorize the execution of recorded endpoint commands.

Governed read-only investigation does not mean that installation, application state, exports or dependency management perform no local filesystem writes.

[![Local environment verification](https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/screenshots/17-environment-readiness.png)](https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/screenshots/17-environment-readiness.png)

*Official readiness capture. Dependency checks, model identity, current residency and investigation authorization are separate conditions.*

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/book.svg" width="25" height="25" alt="" /> Auditability and Research Evidence

The research program distinguishes multiple evidence populations.

| Evidence type | Interpretation |
|---|---|
| Development experiments | Evaluation of candidate implementations and model behavior. |
| Offline verification | Contract, component and deterministic checks. |
| Local execution | Recorded observations from actual runtime operations. |
| Maintainer observations | Reported application behavior within a documented procedure. |
| Historical documentary evidence | Preserved records and provenance references. |
| NOT_RUN | Qualification or experiment not performed. |
| UNKNOWN | Information not established by available evidence. |

A successful component test does not establish complete application qualification.

Historical test populations must not be combined into a single accuracy measure without a valid experimental basis.

Negative results, missing telemetry and protocol deviations remain part of the scientific record.

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/findings.svg" width="25" height="25" alt="" /> Architectural Lessons From Research

The research identified several limitations that informed the architecture.

| Observation | Architectural implication |
|---|---|
| Grounded answers may address the wrong intent. | Evaluate semantic interpretation separately from evidence grounding. |
| Additional native structural context did not improve the evaluated R1.8B candidate. | Require empirical qualification of context-enrichment strategies. |
| Valid structured output did not establish semantic correctness in Level B.2. | Validate semantic obligations beyond output schema. |
| Historical directional formulations produced functional failures. | Preserve direction-sensitive cases and explicit semantic boundaries. |
| Some invocation telemetry remained inconclusive. | Improve request-bound observability without manufacturing missing measurements. |
| External telemetry transfer was rejected under current contracts. | Keep dataset admission and transfer qualification explicit. |

These findings describe recorded experimental results and their design implications.

They do not establish universal causal conclusions about language models or graph-based investigation.

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/safety.svg" width="25" height="25" alt="" /> Current Qualification Boundaries

The Research Preview remains limited to:

- Two admitted synthetic graph datasets.
- Selected experimental natural-language investigation operations.
- English-language investigation.
- Governed read-only retrieval.
- One-hop SMITH connection retrieval.
- At most 32 retrieved SMITH facts.

### Bounded release validation

The maintainer approved the public portable Research Preview on December 10, 2026. Windows validation covered standard-user launch, dataset admission, deterministic G02 Guided investigation, optional local AI readiness and selected SMITH executions on both datasets. Graph layouts, progressive exploration, evidence inspection and conversation interactions were manually exercised. Original execution receipts were reconciled privately against the published package identity.

For the selected same-question G02/VAR comparison, each execution returned 9/9 supported claims, 9/9 answer coverage and 7/9 displayed narrative coverage. Gemma participated in planning; final rendering used validated claims deterministically under the applicable budget policy. These are selected observations, not general model accuracy measurements.

Earlier planning timeout observations remain relevant. The conversation text-click crash was corrected and its focused Windows regression passed. Independent negative-dispatch and transition evidence remains incomplete.

Unrestricted semantic generalization, arbitrary external dataset admission, pristine-Windows qualification and production security certification are not established. The release has bounded distribution validation, not universal environment compatibility.

See the [Release Status](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/RELEASE-STATUS.md) for the authoritative qualification scope and limitations.

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/book.svg" width="25" height="25" alt="" /> Authoritative Technical Documents

The Wiki provides an editorial architecture overview.

The versioned repository documents remain the primary references for historical evidence, implementation boundaries and research classifications.

- [Architecture — Integrated Research Preview](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/architecture/README.md)
- [How We Use Relate](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/architecture/HOW-WE-USE-RELATE.md)
- [Relate Capability Utilization Matrix](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/architecture/RELATE-CAPABILITY-UTILIZATION-MATRIX.md)
- [Agent SMITH Consolidated Research Report](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/research/agent-smith/RESEARCH-REPORT.md)
- [Agent SMITH Investigation Cookbook](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/user-guide/AGENT-SMITH-INVESTIGATION-COOKBOOK.md)
- [Security Policy](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/SECURITY.md)
- [Privacy Notice](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/PRIVACY.md)

---

## Official Demonstration & Hackathon Submission

- [Official demonstration — YouTube (1:55)](https://www.youtube.com/watch?v=PIcwgZKBZEg)
- [Neo4j Relate Hackathon 2026 — Devpost submission](https://devpost.com/software/winpersistscope-relate-edition)
- [Official Screenshot Gallery](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/SCREENSHOT-GALLERY.md)
- [Public Research Preview v0.1.0](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/releases/tag/v0.1.0-relate)

**WinPersistScope — From recorded observations to governed graph intelligence.**

An independent open-source project by OpenCanvas Pro™.

---

[Return to Wiki Home](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/wiki)
