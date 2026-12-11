<html>
<body>
<!--StartFragment--><p><a href="https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/wiki"><span>Home</span></a><span> · </span><a href="https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/JUDGES-GUIDE.md"><span>Judges' Guide</span></a><span> · </span><a href="https://www.youtube.com/watch?v=PIcwgZKBZEg"><span>Official Demo</span></a><span> · </span><a href="https://devpost.com/software/winpersistscope-relate-edition"><span>Devpost</span></a></p><h1><span>&lt;img src="</span><a href="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/terminal.svg"><span>https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/terminal.svg</span></a><span>" width="32" height="32" alt="" /&gt;</span><span> Getting Started</span></h1><p><strong><span>Official Documentation · Research Preview v0.1.0 · December 2026</span></strong></p><p><span>WinPersistScope Relate Edition provides two complementary investigation paths: interactive graph exploration and deterministic Guided investigations without AI, and optional natural-language investigation through Agent SMITH.</span></p><p><span>The application uses persistent local Relate databases and governed, read-only evidence retrieval.</span></p><p><span>The public Research Preview includes two synthetic datasets, allowing users to explore connected Windows persistence evidence without collecting or exposing information from real endpoints.</span></p><p><span>New users are encouraged to begin with Path A before configuring the optional local AI environment.</span></p><div><hr></div><h2><span>&lt;img src="</span><a href="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/settings.svg"><span>https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/settings.svg</span></a><span>" width="25" height="25" alt="" /&gt;</span><span> System Requirements</span></h2><p><span>The following runtime versions describe the tested environment for the public WinPersistScope Relate Edition v0.1.0 Research Preview.</span></p>
Component | Core | Optional AI | Official download
-- | -- | -- | --
Windows x64 | Required | Required | —
.NET Desktop Runtime 10.0.16 x64 | Required | Required | Microsoft .NET 10 Downloads — select 10.0.16 Desktop Runtime x64
Python 3.14.0 — Workspace | Required | Required | Python 3.14.0
Python 3.13.0 — SMITH | Required | Required | Python 3.13.0
Relate 1.2.0 | Required | Required | Windows x64 executable · Release v1.2.0
Ollama 0.40.2 | Not required | Required | Official Ollama Releases — select 0.40.2
Gemma 4 E4B Instruct Q4_K_M | Not required | Required | Official Gemma 4 Model — Ollama

<p><span>Each dataset has its own recorded graph structure and associated integrity metadata.</span></p><p><span>The application activates existing admitted snapshots rather than rebuilding the graph during dataset selection.</span></p><p><span>Preserve the original distributed database files and their integrity metadata. Any independent experimentation that modifies a database should be performed on a separate copy.</span></p><p><span>Both datasets support selected experimental SMITH operations, subject to runtime readiness, investigation admission and the applicable semantic contracts.</span></p><p><span>Guided Investigation is supported on G02 only.</span></p><p><span>For additional technical details, see </span><a href="https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/architecture/HOW-WE-USE-RELATE.md"><span>How We Use Relate</span></a><span>.</span></p><div><hr></div><h2><span>&lt;img src="</span><a href="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/safety.svg"><span>https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/safety.svg</span></a><span>" width="25" height="25" alt="" /&gt;</span><span> Important Boundaries</span></h2><p><span>WinPersistScope Relate Edition v0.1.0 is a publicly available Research Preview with a bounded, documented validation scope.</span></p><ul><li><p><span>Use admitted synthetic datasets only.</span></p></li><li><p><span>Do not bypass Windows security controls.</span></p></li><li><p><span>Do not modify runtime identity or integrity controls to force investigation admission.</span></p></li><li><p><span>The application does not perform live endpoint investigation.</span></p></li><li><p><span>Recorded observations do not establish execution, maliciousness or global absence.</span></p></li><li><p><span>Structural context and visual selection are distinct from admitted answer evidence.</span></p></li><li><p><span>SMITH investigations are governed, bounded and read-only.</span></p></li><li><p><span>Supported SMITH retrieval is limited to one hop and a maximum of 32 facts.</span></p></li><li><p><span>Runtime readiness does not guarantee investigation admission or semantic correctness.</span></p></li><li><p><span>Unsupported or ambiguous requests may result in clarification or abstention.</span></p></li><li><p><span>Selected experimental successes do not establish general model accuracy.</span></p></li><li><p><span>Production security use and arbitrary dataset generalization remain outside the Research Preview's scope.</span></p></li></ul><p><span>See the </span><a href="https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/RELEASE-STATUS.md"><span>Release Status</span></a><span>, </span><a href="https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/SECURITY.md"><span>Security Policy</span></a><span> and </span><a href="https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/PRIVACY.md"><span>Privacy Notice</span></a><span> for additional information.</span></p><div><hr></div><h2><span>&lt;img src="</span><a href="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/book.svg"><span>https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/book.svg</span></a><span>" width="25" height="25" alt="" /&gt;</span><span> Official Demonstration &amp; Hackathon Submission</span></h2><p></p><p><span>Watch the official 1:55 demonstration of WinPersistScope Relate Edition, featuring actual application footage, graph exploration, deterministic investigation, Agent SMITH and the project's research methodology.</span></p><ul><li><p><a href="https://www.youtube.com/watch?v=PIcwgZKBZEg"><span>Official Demonstration — YouTube</span></a></p></li><li><p><a href="https://devpost.com/software/winpersistscope-relate-edition"><span>Neo4j Relate Hackathon 2026 — Devpost Submission</span></a></p></li><li><p><a href="https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/SCREENSHOT-GALLERY.md"><span>Official Screenshot Gallery</span></a></p></li></ul><div><hr></div><h2><span>&lt;img src="</span><a href="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/book.svg"><span>https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/book.svg</span></a><span>" width="25" height="25" alt="" /&gt;</span><span> Further Reading</span></h2><h3><span>Installation and operation</span></h3><ul><li><p><a href="https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/SETUP.md"><span>Official Setup Guide</span></a></p></li><li><p><a href="https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/QUICK-START.md"><span>Quick Start</span></a></p></li><li><p><a href="https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/TROUBLESHOOTING.md"><span>Troubleshooting</span></a></p></li><li><p><a href="https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/RELEASE-NOTES.md"><span>Release Notes</span></a></p></li></ul><h3><span>Evaluation and technical documentation</span></h3><ul><li><p><a href="https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/JUDGES-GUIDE.md"><span>Judges' Guide</span></a></p></li><li><p><a href="https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/architecture/HOW-WE-USE-RELATE.md"><span>How We Use Relate</span></a></p></li><li><p><a href="https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/architecture/README.md"><span>Architecture and Governance</span></a></p></li><li><p><a href="https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/user-guide/AGENT-SMITH-INVESTIGATION-COOKBOOK.md"><span>Agent SMITH Investigation Cookbook</span></a></p></li><li><p><a href="https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/tree/main/docs/research"><span>Research and Scientific Evidence</span></a></p></li><li><p><a href="https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/tree/main/docs"><span>Documentation Index</span></a></p></li></ul><h3><span>Project resources</span></h3><ul><li><p><a href="https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition"><span>Public GitHub Repository</span></a></p></li><li><p><a href="https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/releases/tag/v0.1.0-relate"><span>Download Research Preview v0.1.0</span></a></p></li><li><p><a href="https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/LICENSE"><span>MIT License</span></a></p></li></ul><div><hr></div><p><strong><span>WinPersistScope — From recorded observations to governed graph intelligence.</span></strong></p><p><span>An independent open-source project by OpenCanvas Pro™.</span></p><p><span>Research Preview · December 2026</span></p><p><a href="https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/wiki"><span>Return to Wiki Home</span></a></p><!--EndFragment-->
</body>
</html>[[Home](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/wiki)](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/wiki) · [[Judges' Guide](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/JUDGES-GUIDE.md)](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/JUDGES-GUIDE.md) · [[Official Demo](https://www.youtube.com/watch?v=PIcwgZKBZEg)](https://www.youtube.com/watch?v=PIcwgZKBZEg) · [[Devpost](https://devpost.com/software/winpersistscope-relate-edition)](https://devpost.com/software/winpersistscope-relate-edition)

# <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/terminal.svg" width="32" height="32" alt="" /> Getting Started

**Official Documentation · Research Preview v0.1.0 · December 2026**

WinPersistScope Relate Edition provides two complementary investigation paths: interactive graph exploration and deterministic Guided investigations without AI, and optional natural-language investigation through Agent SMITH.

The application uses persistent local Relate databases and governed, read-only evidence retrieval.

The public Research Preview includes two synthetic datasets, allowing users to explore connected Windows persistence evidence without collecting or exposing information from real endpoints.

New users are encouraged to begin with Path A before configuring the optional local AI environment.

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/settings.svg" width="25" height="25" alt="" /> System Requirements

The following runtime versions describe the tested environment for the public WinPersistScope Relate Edition v0.1.0 Research Preview.

| Component | Core | Optional AI | Official download |
|---|---|---|---|
| Windows x64 | Required | Required | — |
| .NET Desktop Runtime 10.0.16 x64 | Required | Required | [[Microsoft .NET 10 Downloads](https://dotnet.microsoft.com/en-us/download/dotnet/10.0)](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) — select 10.0.16 Desktop Runtime x64 |
| [Python 3.14.0](https://www.python.org/downloads/release/python-3140/) — Workspace | Required | Required | [Python 3.14.0](https://www.python.org/downloads/release/python-3140/) |
| [Python 3.13.0](https://www.python.org/downloads/release/python-3130/) — SMITH | Required | Required | [Python 3.13.0](https://www.python.org/downloads/release/python-3130/) |
| Relate 1.2.0 | Required | Required | [[Windows x64 executable](https://github.com/relatedb/relate/releases/download/v1.2.0/relate-windows-amd64.exe)](https://github.com/relatedb/relate/releases/download/v1.2.0/relate-windows-amd64.exe) · [[Release v1.2.0](https://github.com/relatedb/relate/releases/tag/v1.2.0)](https://github.com/relatedb/relate/releases/tag/v1.2.0) |
| Ollama 0.40.2 | Not required | Required | [[Official Ollama Releases](https://github.com/ollama/ollama/releases)](https://github.com/ollama/ollama/releases) — select 0.40.2 |
| Gemma 4 E4B Instruct Q4_K_M | Not required | Required | [[Official Gemma 4 Model — Ollama](https://ollama.com/library/gemma4:e4b-it-q4_K_M)](https://ollama.com/library/gemma4:e4b-it-q4_K_M) |

### Runtime considerations

- The native launcher requires .NET Desktop Runtime 10.0.16 x64 with RollForward disabled.
- The Workspace and SMITH Python runtimes have separate operational roles.
- Relate 1.2.0 is the tested persistent graph engine.
- Ollama and Gemma 4 are optional and are not required for Core graph exploration or G02 Guided investigations.
- External runtimes and model weights are provisioned separately.

Core, Guided and selected SMITH scenarios were validated on a serviced Windows virtual machine with four vCPUs and 16 GiB of fixed RAM.

This describes a tested environment, not a minimum hardware specification or a general compatibility guarantee. Initial model loading and investigation latency may vary according to hardware and runtime conditions.

For complete installation and configuration instructions, follow the [[Official Setup Guide](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/SETUP.md)](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/SETUP.md).

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/terminal.svg" width="25" height="25" alt="" /> Distribution

The public WinPersistScope Relate Edition v0.1.0 Research Preview is available through GitHub Releases.

### Download the application

- [[Official GitHub Release — v0.1.0-relate](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/releases/tag/v0.1.0-relate)](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/releases/tag/v0.1.0-relate)
- [[Download WinPersistScope — Portable Windows ZIP](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/releases/download/v0.1.0-relate/WinPersistScope-Relate-Edition-v0.1.0.zip)](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/releases/download/v0.1.0-relate/WinPersistScope-Relate-Edition-v0.1.0.zip)
- [[Download SHA-256 Checksums](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/releases/download/v0.1.0-relate/SHA256SUMS)](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/releases/download/v0.1.0-relate/SHA256SUMS)

The portable package includes:

- Native Windows application and integrity-checking launcher.
- Required application resources.
- Both supported synthetic datasets.
- Persistent Relate database files.
- Integrity metadata.
- Licenses and third-party notices.

External runtimes and model weights are not bundled.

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
5. Configure the external runtime paths according to the official Setup Guide.
6. Start the application using the native launcher.
7. Activate the G02 reference synthetic dataset.
8. Configure and verify the optional local AI environment only if you intend to use Agent SMITH.

Windows SmartScreen may display a reputation warning on first launch.

Follow the documented checksum verification and first-launch guidance. Do not disable Windows security controls.

The current online Setup Guide is the authoritative reference for installation and runtime provisioning.

- [[Complete Setup Guide](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/SETUP.md)](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/SETUP.md)
- [[Quick Start](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/QUICK-START.md)](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/QUICK-START.md)
- [[Troubleshooting](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/TROUBLESHOOTING.md)](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/TROUBLESHOOTING.md)
- [[Release Status and Limitations](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/RELEASE-STATUS.md)](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/RELEASE-STATUS.md)

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/settings.svg" width="25" height="25" alt="" /> Environment Verification

The application provides an explicit environment verification workflow in Settings.

The verification process distinguishes the required Core environment from optional local AI readiness.

### Verify the environment

1. Open Settings.
2. Access Local Engines.
3. Run the environment check.
4. Review the individual dependency states.
5. Resolve any missing or incompatible requirements.
6. Repeat the environment check after changes.

For optional AI, the approved Ollama runtime and Gemma 4 model identity must be verified.

![Environment Readiness](https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/screenshots/17-environment-readiness.png)

The environment verification interface exposes the individual readiness states of the Python runtimes, Relate, Ollama and Gemma 4.

A successful readiness result does not automatically authorize an investigation.

Runtime availability, model identity, current model residency and investigation admission are separate conditions.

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

![Interactive Graph Exploration](https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/screenshots/03-organic-layout.png)

Progressive Exploration distinguishes revealed graph elements from the Ghosted Frontier — known eligible neighbors that have not yet been revealed.

![Progressive Exploration](https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/screenshots/06-b-progressive-root.png)

Visual selection and structural exploration do not establish admitted investigation evidence.

### Guided Investigation

1. Open the Agent SMITH panel within Investigation Workspace.
2. Select Guided.
3. Choose an available supported investigation.
4. Run the Guided investigation.
5. Review the findings, semantic state and limitations.
6. Inspect supporting evidence and the corresponding Evidence Explorer records.

![Guided Investigation](https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/screenshots/10-guided-investigation.png)

Guided Investigation is deterministic and available on the G02 reference corpus only.

The application retrieves recorded evidence through governed Relate operations and renders supported findings without requiring a language model.

**This path does not require Ollama, Gemma or a cloud AI account.**

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/smith-glasses-d2.svg" width="25" height="25" alt="" /> Path B — Investigate With Agent SMITH

Agent SMITH provides optional, experimental natural-language investigation through the approved local AI environment.

The supported release profile uses Google Gemma 4 E4B through Ollama.

### Prepare the local AI environment

1. Install the approved Ollama runtime.
2. Acquire the approved Gemma 4 model according to the Setup Guide.
3. Start Ollama using the documented local loopback configuration.
4. Activate a supported synthetic dataset.
5. Open Settings and verify the local environment.
6. Confirm the approved runtime and model identity.
7. Use Prepare local AI when preparation is required.
8. Return to Investigation Workspace and select Ask SMITH.

Model acquisition, identity verification, preparation, current residency and investigation admission are separate operations.

Preparing a model does not execute an investigation.

For supported configuration and troubleshooting procedures, consult the [[Official Setup Guide](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/SETUP.md)](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/SETUP.md).

### Example 1 — Recorded attributes

With G02 active, ask:

`Describe the recorded attributes of TASK-0000.`

Review the response, supporting evidence, execution details and coverage metrics.

![Agent SMITH — G02](https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/screenshots/12-smith-G02.png)

### Example 2 — Same question, different evidence

Activate G02-VAR-01 — Controlled Structural Variation.

Verify the required investigation readiness and repeat the identical question:

`Describe the recorded attributes of TASK-0000.`

![Agent SMITH — G02-VAR-01](https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/screenshots/13-smith-G02-VAR-01.png)

The selected documented executions returned the following recorded attributes:

| Recorded attribute | G02 | G02-VAR-01 |
|---|---|---|
| Task name | SyntheticTask | VarTaskPrimary |
| Recorded state | Ready | Disabled |
| Trigger count | 1 | 3 |
| Claims validated | 9/9 | 9/9 |
| Answer coverage | 9/9 | 9/9 |
| Narrative coverage | 7/9 | 7/9 |

In these selected executions, Gemma participated in bounded planning. The narrator call was withheld under the applicable budget policy, and the final English responses were rendered deterministically from validated claims.

These are selected experimental observations, not a general model accuracy benchmark or a guarantee of identical outcomes for arbitrary formulations.

### Example 3 — Directed relationships

With G02-VAR-01 active, ask:

`Show outgoing recorded connections of TASK-0000.`

The selected documented execution retrieved two directly connected neighbors, represented by two outgoing `HAS_ACTION` relationships.

![Directed Relationship Investigation](https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/screenshots/14-smith-VAR-directed-relationships.png)

Inspect the highlighted graph evidence, supporting facts and execution details.

The model does not have unrestricted database access or write authority. The host application governs admission, authorization, retrieval and evidence validation.

Explore the following documentation for additional selected formulations:

- [[Agent SMITH — Selected Investigation Recipes](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/user-guide/SMITH-COOKBOOK.md)](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/user-guide/SMITH-COOKBOOK.md)
- [[Full Agent SMITH Investigation Cookbook](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/user-guide/AGENT-SMITH-INVESTIGATION-COOKBOOK.md)](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/user-guide/AGENT-SMITH-INVESTIGATION-COOKBOOK.md)

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/json.svg" width="25" height="25" alt="" /> Available Synthetic Datasets

WinPersistScope Relate Edition includes two persistent synthetic graph snapshots.

| Dataset | Nodes | Directed relationships | Guided investigation |
|---|---:|---:|---|
| G02 — Reference Synthetic Corpus | 51 | 47 | Supported |
| G02-VAR-01 — Controlled Structural Variation | 62 | 59 | Unavailable |

![Available Synthetic Datasets](https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/screenshots/02-datasets.png)

### Download persistent Relate databases

Both datasets are available as individual persistent `.rl` database files.

They can be downloaded and independently inspected using Relate 1.2.0, without installing WinPersistScope or enabling Agent SMITH.

| Dataset | Persistent database | Repository resources |
|---|---|---|
| G02 | [[Download database.rl](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/raw/refs/heads/main/resources/datasets/g02-rev55/database.rl)](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/raw/refs/heads/main/resources/datasets/g02-rev55/database.rl) | [[Dataset directory](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/tree/main/resources/datasets/g02-rev55)](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/tree/main/resources/datasets/g02-rev55) |
| G02-VAR-01 | [[Download database.rl](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/raw/refs/heads/main/resources/datasets/g02-var-01-rev1/database.rl)](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/raw/refs/heads/main/resources/datasets/g02-var-01-rev1/database.rl) | [[Dataset directory](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/tree/main/resources/datasets/g02-var-01-rev1)](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/tree/main/resources/datasets/g02-var-01-rev1) |

Each dataset has its own recorded graph structure and associated integrity metadata.

The application activates existing admitted snapshots rather than rebuilding the graph during dataset selection.

Preserve the original distributed database files and their integrity metadata. Any independent experimentation that modifies a database should be performed on a separate copy.

Both datasets support selected experimental SMITH operations, subject to runtime readiness, investigation admission and the applicable semantic contracts.

Guided Investigation is supported on G02 only.

For additional technical details, see [[How We Use Relate](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/architecture/HOW-WE-USE-RELATE.md)](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/architecture/HOW-WE-USE-RELATE.md).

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

See the [[Release Status](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/RELEASE-STATUS.md)](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/RELEASE-STATUS.md), [[Security Policy](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/SECURITY.md)](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/SECURITY.md) and [[Privacy Notice](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/PRIVACY.md)](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/PRIVACY.md) for additional information.

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/book.svg" width="25" height="25" alt="" /> Official Demonstration & Hackathon Submission

[![Watch the WinPersistScope Relate Edition Official Demo](https://img.youtube.com/vi/PIcwgZKBZEg/hqdefault.jpg)](https://www.youtube.com/watch?v=PIcwgZKBZEg)

Watch the official 1:55 demonstration of WinPersistScope Relate Edition, featuring actual application footage, graph exploration, deterministic investigation, Agent SMITH and the project's research methodology.

- [[Official Demonstration — YouTube](https://www.youtube.com/watch?v=PIcwgZKBZEg)](https://www.youtube.com/watch?v=PIcwgZKBZEg)
- [[Neo4j Relate Hackathon 2026 — Devpost Submission](https://devpost.com/software/winpersistscope-relate-edition)](https://devpost.com/software/winpersistscope-relate-edition)
- [[Official Screenshot Gallery](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/SCREENSHOT-GALLERY.md)](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/SCREENSHOT-GALLERY.md)

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/book.svg" width="25" height="25" alt="" /> Further Reading

### Installation and operation

- [[Official Setup Guide](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/SETUP.md)](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/SETUP.md)
- [[Quick Start](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/QUICK-START.md)](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/QUICK-START.md)
- [[Troubleshooting](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/TROUBLESHOOTING.md)](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/TROUBLESHOOTING.md)
- [[Release Notes](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/RELEASE-NOTES.md)](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/RELEASE-NOTES.md)

### Evaluation and technical documentation

- [[Judges' Guide](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/JUDGES-GUIDE.md)](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/JUDGES-GUIDE.md)
- [[How We Use Relate](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/architecture/HOW-WE-USE-RELATE.md)](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/architecture/HOW-WE-USE-RELATE.md)
- [[Architecture and Governance](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/architecture/README.md)](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/architecture/README.md)
- [[Agent SMITH Investigation Cookbook](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/user-guide/AGENT-SMITH-INVESTIGATION-COOKBOOK.md)](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/user-guide/AGENT-SMITH-INVESTIGATION-COOKBOOK.md)
- [[Research and Scientific Evidence](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/tree/main/docs/research)](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/tree/main/docs/research)
- [[Documentation Index](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/tree/main/docs)](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/tree/main/docs)

### Project resources

- [[Public GitHub Repository](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition)](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition)
- [[Download Research Preview v0.1.0](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/releases/tag/v0.1.0-relate)](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/releases/tag/v0.1.0-relate)
- [[MIT License](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/LICENSE)](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/LICENSE)

---

**WinPersistScope — From recorded observations to governed graph intelligence.**

An independent open-source project by OpenCanvas Pro™.

Research Preview · December 2026

[[Return to Wiki Home](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/wiki)](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/wiki)