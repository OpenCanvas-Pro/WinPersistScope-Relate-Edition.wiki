[Home][home] · [Judges' Guide][judges] · [Official Demo][video] · [Devpost][devpost]

# <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/terminal.svg" width="32" height="32" alt="" /> Getting Started

**Official Documentation · Research Preview v0.1.0 · December 2026**

WinPersistScope Relate Edition provides two complementary investigation paths: interactive graph exploration and deterministic Guided investigations without AI, and optional natural-language investigation through Agent SMITH.

The application uses persistent local Relate databases and governed, read-only evidence retrieval. The public Research Preview includes two synthetic datasets, allowing users to explore connected Windows persistence evidence without collecting information from real endpoints.

New users are encouraged to begin with Path A before configuring optional local AI.

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/settings.svg" width="25" height="25" alt="" /> System Requirements

The following runtime versions describe the tested environment for the public WinPersistScope Relate Edition v0.1.0 Research Preview.

| Component | Core | Optional AI | Official download |
|---|---|---|---|
| Windows x64 | Required | Required | — |
| .NET Desktop Runtime 10.0.16 x64 | Required | Required | [Microsoft .NET 10 Downloads][dotnet] — select 10.0.16 Desktop Runtime x64 |
| Python 3.14.0 — Workspace | Required | Required | [Python 3.14.0][python314] |
| Python 3.13.0 — SMITH | Required | Required | [Python 3.13.0][python313] |
| Relate 1.2.0 | Required | Required | [Windows x64 executable][relateexe] · [Release v1.2.0][relaterelease] |
| Ollama 0.40.2 | Not required | Required | [Official Ollama Releases][ollama] — select 0.40.2 |
| Gemma 4 E4B Instruct Q4_K_M | Not required | Required | [Official Gemma 4 Model — Ollama][gemma] |

### Runtime considerations

- The native launcher requires .NET Desktop Runtime 10.0.16 x64 with RollForward disabled.
- The Workspace and SMITH Python runtimes have separate operational roles.
- Relate 1.2.0 is the tested persistent graph engine.
- Ollama and Gemma 4 are optional and are not required for Core graph exploration or G02 Guided investigations.
- External runtimes and model weights are provisioned separately.

Core, Guided and selected SMITH scenarios were validated on a serviced Windows virtual machine with four vCPUs and 16 GiB of fixed RAM. This describes a tested environment, not a minimum hardware specification or a general compatibility guarantee. Initial model loading and investigation latency may vary.

For complete installation and configuration instructions, follow the [Official Setup Guide][setup].

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/terminal.svg" width="25" height="25" alt="" /> Distribution

The public WinPersistScope Relate Edition v0.1.0 Research Preview is available through GitHub Releases.

### Download the application

- [Official GitHub Release — v0.1.0-relate][release]
- [Download WinPersistScope — Portable Windows ZIP][zip]
- [Download SHA-256 Checksums][checksums]

The portable package includes the native Windows application, integrity-checking launcher, required application resources, both synthetic datasets, persistent Relate databases, integrity metadata, licenses and third-party notices. External runtimes and model weights are not bundled.

### Package integrity

**File:** `WinPersistScope-Relate-Edition-v0.1.0.zip`

**SHA-256:**

`b4d037d89aca29fa66f1d97ac0e10a0ff753870034c474ce0863c66e6a426107`

> [!IMPORTANT]
> Verify the downloaded archive against the published SHA-256 checksum before extraction and execution. A matching checksum verifies package integrity, not software safety or publisher identity.

### Installation and first launch

1. Download the portable application archive and checksum file.
2. Verify the archive integrity.
3. Install the required Core runtime dependencies.
4. Extract the portable distribution into a dedicated local directory.
5. Configure external runtime paths according to the official Setup Guide.
6. Start the application using the native launcher.
7. Activate the G02 reference synthetic dataset.
8. Configure and verify the optional local AI environment only if you intend to use Agent SMITH.

Windows SmartScreen may display a reputation warning on first launch. Follow the documented checksum verification and first-launch guidance. Do not disable Windows security controls.

The current online Setup Guide is the authoritative reference for installation and runtime provisioning.

- [Complete Setup Guide][setup]
- [Quick Start][quick]
- [Troubleshooting][troubleshoot]
- [Release Status and Limitations][status]

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/settings.svg" width="25" height="25" alt="" /> Environment Verification

The application provides an explicit environment verification workflow in Settings, distinguishing required Core dependencies from optional local AI readiness.

1. Open Settings.
2. Access Local Engines.
3. Run the environment check.
4. Review the individual dependency states.
5. Resolve any missing or incompatible requirements.
6. Repeat the environment check after changes.

For optional AI, the approved Ollama runtime and Gemma 4 model identity must be verified.

![Environment Readiness][img17]

The environment verification interface exposes the individual readiness states of the Python runtimes, Relate, Ollama and Gemma 4.

Runtime availability, model identity, current model residency and investigation admission are separate conditions. A successful readiness result does not automatically authorize an investigation.

Optional AI is not required for interactive graph exploration or supported deterministic Guided investigations.

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/layers.svg" width="25" height="25" alt="" /> Path A — Explore Without AI

This is the recommended starting point for new users and hackathon evaluators.

### Interactive graph exploration

1. Open Datasets.
2. Activate G02 — Reference Synthetic Corpus.
3. Open Investigation Workspace.
4. Inspect the admitted graph containing 51 nodes and 47 directed relationships.
5. Explore the Organic, Hierarchical and Radial layouts.
6. Select an eligible node and inspect its recorded properties and connections.
7. Enable Progressive Exploration to reveal successive connected context.
8. Explore Structural Groups and Collection Sources.
9. Use the expanded graph workspace when additional visualization space is needed.

![Interactive Graph Exploration][img03]

Progressive Exploration distinguishes revealed graph elements from the Ghosted Frontier — known eligible neighbors that have not yet been revealed.

![Progressive Exploration][img06]

Visual selection and structural exploration do not establish admitted investigation evidence.

### Guided Investigation

1. Open the Agent SMITH panel within Investigation Workspace.
2. Select Guided.
3. Choose an available supported investigation.
4. Run the Guided investigation.
5. Review the findings, semantic state and limitations.
6. Inspect supporting evidence and the corresponding Evidence Explorer records.

![Guided Investigation][img10]

Guided Investigation is deterministic and available on the G02 reference corpus only. The application retrieves recorded evidence through governed Relate operations and renders supported findings without requiring a language model.

**This path does not require Ollama, Gemma or a cloud AI account.**

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/smith-glasses-d2.svg" width="25" height="25" alt="" /> Path B — Investigate With Agent SMITH

Agent SMITH provides optional, experimental natural-language investigation through the approved local AI environment. The supported release profile uses Google Gemma 4 E4B through Ollama.

### Prepare the local AI environment

1. Install the approved Ollama runtime.
2. Acquire the approved Gemma 4 model according to the Setup Guide.
3. Start Ollama using the documented local loopback configuration.
4. Activate a supported synthetic dataset.
5. Open Settings and verify the local environment.
6. Confirm the approved runtime and model identity.
7. Use Prepare local AI when preparation is required.
8. Return to Investigation Workspace and select Ask SMITH.

Model acquisition, identity verification, preparation, current residency and investigation admission are separate operations. Preparing a model does not execute an investigation.

For supported configuration and troubleshooting procedures, consult the [Official Setup Guide][setup].

### Example 1 — Recorded attributes

With G02 active, ask:

`Describe the recorded attributes of TASK-0000.`

Review the response, supporting evidence, execution details and coverage metrics.

![Agent SMITH — G02][img12]

### Example 2 — Same question, different evidence

Activate G02-VAR-01 — Controlled Structural Variation. Verify the required investigation readiness and repeat the identical question:

`Describe the recorded attributes of TASK-0000.`

![Agent SMITH — G02-VAR-01][img13]

The selected documented executions returned the following recorded attributes:

| Recorded attribute | G02 | G02-VAR-01 |
|---|---|---|
| Task name | SyntheticTask | VarTaskPrimary |
| Recorded state | Ready | Disabled |
| Trigger count | 1 | 3 |
| Claims validated | 9/9 | 9/9 |
| Answer coverage | 9/9 | 9/9 |
| Narrative coverage | 7/9 | 7/9 |

In these selected executions, Gemma participated in bounded planning. The narrator call was withheld under the applicable budget policy, and final English responses were rendered deterministically from validated claims.

These are selected experimental observations, not a general model accuracy benchmark or a guarantee of identical outcomes for arbitrary formulations.

### Example 3 — Directed relationships

With G02-VAR-01 active, ask:

`Show outgoing recorded connections of TASK-0000.`

The selected documented execution retrieved two directly connected neighbors, represented by two outgoing `HAS_ACTION` relationships.

![Directed Relationship Investigation][img14]

Inspect the highlighted graph evidence, supporting facts and execution details.

![Supporting Evidence and Execution Details][img15]

The model does not have unrestricted database access or write authority. The host application governs admission, authorization, retrieval and evidence validation.

- [Agent SMITH — Selected Investigation Recipes][recipes]
- [Full Agent SMITH Investigation Cookbook][cookbook]

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/json.svg" width="25" height="25" alt="" /> Available Synthetic Datasets

WinPersistScope Relate Edition includes two persistent synthetic graph snapshots.

| Dataset | Nodes | Directed relationships | Guided investigation |
|---|---:|---:|---|
| G02 — Reference Synthetic Corpus | 51 | 47 | Supported |
| G02-VAR-01 — Controlled Structural Variation | 62 | 59 | Unavailable |

![Available Synthetic Datasets][img02]

### Download persistent Relate databases

Both datasets are available as individual persistent `.rl` database files. They can be downloaded and independently inspected using Relate 1.2.0, without installing WinPersistScope or enabling Agent SMITH.

| Dataset | Persistent database | Repository resources |
|---|---|---|
| G02 | [Download database.rl][g02db] | [Dataset directory][g02dir] |
| G02-VAR-01 | [Download database.rl][vardb] | [Dataset directory][vardir] |

Each dataset has its own recorded graph structure and associated integrity metadata. The application activates existing admitted snapshots rather than rebuilding the graph during dataset selection.

Preserve the original distributed database files and their integrity metadata. Any independent experimentation that modifies a database should be performed on a separate copy.

Both datasets support selected experimental SMITH operations, subject to runtime readiness, investigation admission and applicable semantic contracts. Guided Investigation is supported on G02 only.

For additional technical details, see [How We Use Relate][relatehow].

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/safety.svg" width="25" height="25" alt="" /> Important Boundaries

WinPersistScope Relate Edition v0.1.0 is a publicly available Research Preview with a bounded, documented validation scope.

- Use admitted synthetic datasets only.
- Do not bypass Windows security controls.
- Do not modify runtime identity or integrity controls to force investigation admission.
- The application does not perform live endpoint investigation.
- Recorded observations do not establish execution, maliciousness or global absence.
- Structural context and visual selection are distinct from admitted answer evidence.
- SMITH investigations are governed, bounded and read-only.
- Supported SMITH retrieval is limited to one hop and a maximum of 32 facts.
- Runtime readiness does not guarantee investigation admission or semantic correctness.
- Unsupported or ambiguous requests may result in clarification or abstention.
- Selected experimental successes do not establish general model accuracy.
- Production security use and arbitrary dataset generalization remain outside the Research Preview's scope.

See the [Release Status][status], [Security Policy][security] and [Privacy Notice][privacy] for additional information.

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/book.svg" width="25" height="25" alt="" /> Official Demonstration & Hackathon Submission

[![Watch the WinPersistScope Relate Edition Official Demo][thumbnail]][video]

Watch the official 1:55 demonstration of WinPersistScope Relate Edition, featuring actual application footage, graph exploration, deterministic investigation, Agent SMITH and the project's research methodology.

- [Official Demonstration — YouTube][video]
- [Neo4j Relate Hackathon 2026 — Devpost Submission][devpost]
- [Official Screenshot Gallery][gallery]

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/book.svg" width="25" height="25" alt="" /> Further Reading

### Installation and operation

- [Official Setup Guide][setup]
- [Quick Start][quick]
- [Troubleshooting][troubleshoot]
- [Release Notes][notes]

### Evaluation and technical documentation

- [Judges' Guide][judges]
- [How We Use Relate][relatehow]
- [Architecture and Governance][architecture]
- [Agent SMITH Investigation Cookbook][cookbook]
- [Research and Scientific Evidence][research]
- [Documentation Index][docs]

### Project resources

- [Public GitHub Repository][repo]
- [Download Research Preview v0.1.0][release]
- [MIT License][license]

---

**WinPersistScope — From recorded observations to governed graph intelligence.**

An independent open-source project by OpenCanvas Pro™.

Research Preview · December 2026

[Return to Wiki Home][home]

[home]: https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/wiki
[judges]: https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/JUDGES-GUIDE.md
[video]: https://www.youtube.com/watch?v=PIcwgZKBZEg
[devpost]: https://devpost.com/software/winpersistscope-relate-edition
[dotnet]: https://dotnet.microsoft.com/en-us/download/dotnet/10.0
[python314]: https://www.python.org/downloads/release/python-3140/
[python313]: https://www.python.org/downloads/release/python-3130/
[relateexe]: https://github.com/relatedb/relate/releases/download/v1.2.0/relate-windows-amd64.exe
[relaterelease]: https://github.com/relatedb/relate/releases/tag/v1.2.0
[ollama]: https://github.com/ollama/ollama/releases
[gemma]: https://ollama.com/library/gemma4:e4b-it-q4_K_M
[setup]: https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/SETUP.md
[release]: https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/releases/tag/v0.1.0-relate
[zip]: https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/releases/download/v0.1.0-relate/WinPersistScope-Relate-Edition-v0.1.0.zip
[checksums]: https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/releases/download/v0.1.0-relate/SHA256SUMS
[quick]: https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/QUICK-START.md
[troubleshoot]: https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/TROUBLESHOOTING.md
[status]: https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/RELEASE-STATUS.md
[recipes]: https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/user-guide/SMITH-COOKBOOK.md
[cookbook]: https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/user-guide/AGENT-SMITH-INVESTIGATION-COOKBOOK.md
[g02db]: https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/raw/refs/heads/main/resources/datasets/g02-rev55/database.rl
[vardb]: https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/raw/refs/heads/main/resources/datasets/g02-var-01-rev1/database.rl
[g02dir]: https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/tree/main/resources/datasets/g02-rev55
[vardir]: https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/tree/main/resources/datasets/g02-var-01-rev1
[relatehow]: https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/architecture/HOW-WE-USE-RELATE.md
[security]: https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/SECURITY.md
[privacy]: https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/PRIVACY.md
[gallery]: https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/SCREENSHOT-GALLERY.md
[notes]: https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/RELEASE-NOTES.md
[architecture]: https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/architecture/README.md
[research]: https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/tree/main/docs/research
[docs]: https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/README.md
[repo]: https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition
[license]: https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/LICENSE
[thumbnail]: https://img.youtube.com/vi/PIcwgZKBZEg/hqdefault.jpg
[img02]: https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/screenshots/02-datasets.png
[img03]: https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/screenshots/03-organic-layout.png
[img06]: https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/screenshots/06-b-progressive-root.png
[img10]: https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/screenshots/10-guided-investigation.png
[img12]: https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/screenshots/12-smith-G02.png
[img13]: https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/screenshots/13-smith-G02-VAR-01.png
[img14]: https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/screenshots/14-smith-VAR-directed-relationships.png
[img15]: https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/screenshots/15-16-supporting-evidence-and-execution-details.png
[img17]: https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/screenshots/17-environment-readiness.png
