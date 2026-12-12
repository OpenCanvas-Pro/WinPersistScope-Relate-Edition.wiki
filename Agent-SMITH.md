[Home](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/wiki) · [Getting Started](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/wiki/Getting-Started) · [Graph Exploration](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/wiki/Graph-Exploration)

# <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/smith-glasses-d2.svg" width="36" height="32" alt="" /> Agent SMITH

**Official Documentation · Research Preview v0.1.0 · December 2026**

Agent SMITH is an experimental local AI investigation component developed for WinPersistScope Relate Edition.

It combines natural-language interaction, bounded investigation planning, governed graph retrieval and evidence-grounded response generation.

SMITH is designed to assist the interpretation of recorded evidence rather than independently determine whether an artifact is malicious.

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/mission.svg" width="25" height="25" alt="" /> Design Philosophy

The central design principle is to separate language-model capabilities from operational authority.

- The language model assists with interpretation and bounded planning.
- The application governs which investigation operations are permitted.
- Relate provides the local graph retrieval engine.
- Returned facts are validated against the admitted evidence.
- Unsupported or ambiguous requests may be rejected or require clarification.

The model does not receive unrestricted database access or write authority.

Fluent language is not a substitute for verified evidence.

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/cpu.svg" width="25" height="25" alt="" /> Governed Investigation Architecture

The following diagram illustrates the conceptual separation between language processing, operational authorization and evidence retrieval.

```mermaid
flowchart TD
    U[User question] --> S[Host semantic assessment and admitted context]
    S -->|Clarify or reject| C[Controlled terminal response]
    S -->|Local schema or snapshot answer| A[Typed response]
    S -->|Optional model planning| M[Local Gemma 4]
    M --> G{Host plan checks and authorization}
    S -->|Deterministic plan| G
    G -->|Not admitted| C
    G -->|Admitted retrieval| B[Supervised read-only execution bridge]
    B --> R[Relate CLI]
    R <--> D[(Admitted graph snapshot)]
    R --> V[Evidence binding and fact / claim validation]
    V --> A
    A --> E[Supporting evidence and execution details, when applicable]

    classDef workspace fill:#102D3D,stroke:#7DF8E1,color:#ECFFFC,stroke-width:2px
    classDef ai fill:#302744,stroke:#C4ABF0,color:#F5EFFF,stroke-width:2px
    classDef policy fill:#382F22,stroke:#FFCA66,color:#FFF3D6,stroke-width:2px
    classDef evidence fill:#123C35,stroke:#7DF8E1,color:#ECFFFC,stroke-width:2px

    class U,B workspace
    class M ai
    class S,G,C policy
    class R,D,V,A,E evidence
```

This is a conceptual overview, not a complete runtime call trace. Not every request requires a model invocation.

The integrated Research Preview uses governed read-only execution. Earlier research experiments used different controlled protocols, including explicit manual authorization.

Historical protocols and current product behavior must not be treated as interchangeable.

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/settings.svg" width="25" height="25" alt="" /> Local AI Environment

The integrated Research Preview uses an approved local model profile.

| Component | Reference configuration |
|---|---|
| Inference runtime | Ollama 0.40.2 |
| Language model | Gemma 4 E4B Instruct |
| Quantization | Q4_K_M |
| Model execution | Local |
| Investigation language | English |
| Execution policy | PRODUCT_GOVERNED_READ_ONLY |

The model must satisfy the application's identity and readiness requirements.

Installation, environment verification, model preparation and investigation admission are separate operations.

Local AI is optional for graph exploration and Guided investigation.

### Prepare and use Agent SMITH

1. Install the pinned runtimes and model using the [Official Setup Guide](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/SETUP.md).
2. Start Ollama with the documented loopback configuration and activate an admitted dataset.
3. Open **Settings → Local Engines** and run the environment check.
4. Verify the runtime and model identity; use **Prepare local AI** when necessary.
5. Open **Investigation Workspace → Agent SMITH → Ask SMITH**.
6. Enter a supported English question and submit it using the send button or `Enter` (`Ctrl + Enter` also submits; `Shift + Enter` inserts a newline).


![Environment readiness](https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/screenshots/17-environment-readiness.png)

*Five verified dependency states in the captured environment. Readiness does not itself authorize an investigation or establish current model residency.*

See [Getting Started](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/wiki/Getting-Started) for the environment overview.

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/contribute.svg" width="25" height="25" alt="" /> Supported Investigation Families

The historical Investigation Cookbook documents selected formulations covering several investigation families.

| Investigation family | Example |
|---|---|
| Entity inspection | Read the properties of E-0002. |
| Graph inventory | How many nodes are in the graph? |
| Graph overview | Summarize the graph. |
| Incoming relationships | Show incoming recorded connections of E-0002. |
| Outgoing relationships | Show outgoing recorded connections of TASK-0000. |
| Direct neighbors | Which nodes are connected to E-0002? |
| Recorded provenance | Read the recorded provenance pointer of E-0002. |
| Schema interpretation | Explain EvidenceReference. |

These are selected historical formulations, not a guarantee that every paraphrase or arbitrary investigation will be admitted.

The [Investigation Cookbook](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/user-guide/AGENT-SMITH-INVESTIGATION-COOKBOOK.md) provides the detailed experimental record.

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/evidence.svg" width="25" height="25" alt="" /> Same Question, Different Graph

One illustrative experiment demonstrates how the same natural-language question refers to different recorded attributes in two admitted synthetic datasets.

### Investigation question

> Describe the recorded attributes of TASK-0000.

### Recorded evidence

| Recorded field | G02 | G02-VAR-01 |
|---|---|---|
| Task | SyntheticTask | VarTaskPrimary |
| Path | `\WPS-LAB\` | `\WPS-VAR-01\` |
| State | Ready | Disabled |
| Triggers | 1 | 3 |
| Source pointer | /ScheduledTasks/0 | /ScheduledTasks/0 |

The question remains unchanged, while the admitted graph and its recorded evidence differ.

### Selected maintainer executions and reconciled receipts

| Displayed metric | G02 | G02-VAR-01 |
|---|---:|---:|
| Claims validated | 9/9 | 9/9 |
| Answer coverage | 9/9 | 9/9 |
| Narrative coverage | 7/9 | 7/9 |

These selected maintainer executions on the released package were reconciled with original VM receipts. Gemma participated in bounded planning; the narrator call was withheld under the applicable budget policy, and the final English responses were rendered deterministically from validated claims. The UI narrative coverage remained 7/9. Live outcomes depend on admission and runtime readiness.

They are not an unbiased model accuracy measurement or proof of unrestricted generalization.

The task names and states are synthetic recorded attributes, not malware verdicts.

### G02 — Reference Synthetic Corpus

![SMITH G02 response](https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/screenshots/12-smith-G02.png)

*SyntheticTask — Ready, one recorded trigger.*

### G02-VAR-01 — Controlled Structural Variation

![SMITH variant response](https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/screenshots/13-smith-G02-VAR-01.png)

*VarTaskPrimary — Disabled, three recorded triggers.*

To reproduce the selected comparison, activate G02, ask the exact question, inspect the evidence, then activate G02-VAR-01 and repeat the same question after verifying readiness.

### Directed relationship investigation

With G02-VAR-01 active, ask:

`Show outgoing recorded connections of TASK-0000.`

The selected documented execution returned two unique directly connected neighbors represented by two outgoing `HAS_ACTION` relationships. Claims validated, answer coverage and narrative coverage each displayed 2/2 for this example.

![Directed relationships in VAR](https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/screenshots/14-smith-VAR-directed-relationships.png)

*Two outgoing relationships highlighted in cyan, with the admitted answer nodes highlighted in green.*

Direction is relative to the investigated entity. Recorded relationships do not establish command execution or causality.

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/findings.svg" width="25" height="25" alt="" /> Evidence Transparency

SMITH separates the generated answer from the evidence and operational details associated with the investigation.

| Surface | Purpose |
|---|---|
| Investigation response | Presents the bounded answer. |
| Supporting evidence | Exposes retrieved facts supporting the investigation. |
| Execution details | Provides information about investigation execution. |
| Claims validated | Reports validation coverage for applicable claims. |
| Answer coverage | Reports evidence coverage for the evaluated answer contract. |
| Narrative coverage | Reports coverage of the applicable narrative contract. |

These metrics describe different aspects of the investigation contract.

They must not be combined or interpreted as a general percentage of language-model accuracy.

### Supporting evidence and execution details

Expand **Supporting evidence** to inspect the validated fact references associated with an answer. Expand **Execution details** to inspect the displayed diagnostic record. The UI diagnostic export is not the original execution receipt.

![Supporting evidence and execution details](https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/screenshots/15-16-supporting-evidence-and-execution-details.png)

*Supporting recorded relationship facts and the English execution diagnostic display.*

### Evidence visualization controls

| Control | Function |
|---|---|
| Highlight | Pulse admitted evidence without changing the graph scope or camera. |
| Center | Center admitted evidence while preserving contextual nodes. |
| Focus | Isolate the admitted evidence scope. |
| Restore | Restore the prior graph view while preserving Ask SMITH and its conversation. |

These actions require a validated active answer and matching snapshot. Context edges are not automatically answer evidence. Visual selection alone does not establish evidence admission.

### Guided investigation without local AI

Guided mode is available on G02 only. Choose a supported canonical investigation, run it explicitly and inspect its findings, limitations and receipt in Evidence Explorer. Ollama and Gemma are not required.

![Deterministic Guided investigation](https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/screenshots/10-guided-investigation.png)

*A supported G02 Guided investigation with bounded findings and limitations.*

![Evidence Explorer](https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/screenshots/11-evidence-explorer.png)

*Guided investigation provenance and retrieved evidence records.*


---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/safety.svg" width="25" height="25" alt="" /> Investigation Boundaries

| Boundary | Research Preview |
|---|---|
| Dataset scope | Admitted synthetic graphs |
| Retrieved facts | At most 32 |
| Connection depth | One hop |
| Database operations | Governed read-only |
| Arbitrary model-generated Cypher | Not authorized |
| Database write authority | Not authorized |
| Execution of recorded commands | Not authorized |
| Malware verdicts | Outside demonstrated scope |

SMITH may request clarification or decline unsupported investigations.

A controlled rejection is distinct from a technical execution failure.

Recorded evidence does not establish execution, maliciousness, causality or global absence.

Visual graph exploration has a separate scope from SMITH evidence retrieval.

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/book.svg" width="25" height="25" alt="" /> Investigation Cookbook

The project maintains two complementary documentation resources:

- [Investigation Recipes — Quick Reference](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/user-guide/SMITH-COOKBOOK.md)
- [Agent SMITH Investigation Cookbook — Full Historical Record](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/user-guide/AGENT-SMITH-INVESTIGATION-COOKBOOK.md)

The Cookbook preserves 13 selected formulations across historical and complementary observations.

The original G02-VAR-01 benchmark remains 7/13 functional PASS and 6/13 FAIL. Subsequent selected examples do not erase the original negative results.

Historical protocol deviations and unresolved qualification conditions remain documented. The complementary evaluation recorded 6/6 functional successes in selected cases; it does not replace the original 7/13 result or establish general accuracy.

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/evidence.svg" width="25" height="25" alt="" /> Research and Reproducibility

Agent SMITH is supported by a documented research program covering semantic interpretation, bounded planning, graph retrieval, evidence validation and operational governance.

The consolidated research report distinguishes development experiments, offline verification, controlled executions, maintainer observations and negative results.

Read the [Agent SMITH Consolidated Research Report](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/research/agent-smith/RESEARCH-REPORT.md) for methodology, experimental results, limitations and historical evidence references.

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/book.svg" width="25" height="25" alt="" /> Further Reading

- [How We Use Relate](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/architecture/HOW-WE-USE-RELATE.md)
- [Relate Capability Utilization Matrix](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/architecture/RELATE-CAPABILITY-UTILIZATION-MATRIX.md)
- [Architecture and Governance](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/tree/main/docs/architecture)
- [Research Documentation](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/tree/main/docs/research)

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/book.svg" width="25" height="25" alt="" /> Official Demonstration

- [Watch the official demonstration (1:55)](https://www.youtube.com/watch?v=PIcwgZKBZEg)
- [Official Screenshot Gallery](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/SCREENSHOT-GALLERY.md)
- [Devpost — Hackathon Submission](https://devpost.com/software/winpersistscope-relate-edition)

---

**WinPersistScope — From recorded observations to governed graph intelligence.**

An independent open-source project by OpenCanvas Pro™.

[Return to Wiki Home](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/wiki)