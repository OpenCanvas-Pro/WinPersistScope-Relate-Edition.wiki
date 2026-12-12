[Home](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/wiki) · [Architecture & Governance](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/wiki/Architecture-%26-Governance) · [Research & Scientific Evidence](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/wiki/Research-%26-Scientific-Evidence)

# <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/safety.svg" width="32" height="32" alt="" /> Safety, Privacy & Limitations

WinPersistScope Relate Edition is an experimental, local-first research project designed for governed investigation of recorded Windows persistence evidence.

Safety, operational authority, privacy and scientific integrity are treated as explicit architectural concerns.

The Research Preview is not an antivirus, an autonomous remediation system or a substitute for professional incident response.

**Research Preview v0.1.0 · Public release approved December 10, 2026.**

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/mission.svg" width="25" height="25" alt="" /> Responsible Investigation

The application is intended to assist human investigators in exploring and interpreting admitted synthetic evidence.

Its purpose is to support structured investigation rather than automatically determine whether a system or artifact is malicious.

### Intended use

- Interactive exploration of admitted synthetic graphs.
- Inspection of recorded entities and relationships.
- Controlled structural investigation.
- Experimental natural-language investigation.
- Evaluation of evidence-grounded AI responses.
- Research into governed graph-based investigation architectures.

### Outside the demonstrated scope

- Live endpoint monitoring.
- Automated malware classification.
- Autonomous threat remediation.
- Execution of recorded endpoint commands.
- Unrestricted external dataset admission.
- Production incident-response qualification.

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/safety.svg" width="25" height="25" alt="" /> Governed Read-Only Investigation

The application separates semantic interpretation from operational authorization.

The integrated Research Preview uses:

`PRODUCT_GOVERNED_READ_ONLY`

The application host governs the supported investigation operations and controls access to the admitted graph context.

| Operation | Research Preview boundary |
|---|---|
| Inspect recorded graph entities | Supported within admitted context |
| Retrieve recorded relationships | Supported within governed contracts |
| Execute approved investigation queries | Supervised and bounded |
| Execute unrestricted model-generated Cypher | Not authorized |
| Modify graph evidence through SMITH | Not authorized |
| Execute recorded endpoint commands | Not authorized |
| Automatically remediate system artifacts | Outside scope |

Read-only investigation does not imply that application setup, local state, exports or separately authorized dependency management never write to the local filesystem.

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/json.svg" width="25" height="25" alt="" /> Dataset Safety and Admission

The Research Preview operates on two admitted synthetic graph datasets.

| Dataset | Classification |
|---|---|
| G02 | Controlled synthetic reference corpus |
| G02-VAR-01 | Controlled synthetic structural variant |

These datasets support research and demonstration without requiring users to provide real endpoint evidence.

The current application does not claim unrestricted support for external datasets.

External telemetry transfer requires separate qualification of schema compatibility, evidence identity, provenance and admission contracts.

The historical Windows-APT 2025 materialization decision remains NO_GO under the evaluated contracts.

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/evidence.svg" width="25" height="25" alt="" /> Evidence Interpretation

The application distinguishes recorded observations from independently verified facts about the real world.

| Recorded observation | Does not independently establish |
|---|---|
| Registry persistence entry | Execution or malicious intent |
| Scheduled task | Actual task execution |
| Recorded file path | Physical-file identity or authenticity |
| Directed relationship | Real-world causality |
| Conflict indicator | Malware classification |
| Recorded provenance pointer | Independent source authentication |
| No returned relationship | Global absence of relationships |
| No displayed finding | System integrity or absence of threats |

Graph structure, visual highlighting and generated explanations must be interpreted within the scope of the admitted evidence.

A recorded observation is not automatically a security verdict.

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/smith-glasses-d2.svg" width="25" height="25" alt="" /> Agent SMITH Boundaries

Agent SMITH is an optional experimental local AI component.

Its authority remains subordinate to application-controlled investigation contracts.

| Boundary | Current Research Preview |
|---|---|
| Investigation language | English |
| Dataset scope | Admitted synthetic graphs |
| Connection retrieval depth | One hop |
| Retrieved facts | At most 32 |
| Graph access | Governed read-only |
| Arbitrary database queries | Not authorized |
| Graph-write authority | Not authorized |
| Recorded command execution | Not authorized |

SMITH may request clarification or decline unsupported investigations.

A refusal, clarification or technically completed response does not independently establish correct semantic interpretation.

Claims validation, answer coverage and narrative coverage represent distinct evidence obligations, not general model accuracy.

See [Agent SMITH](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/wiki/Agent-SMITH) for the investigation architecture and documented examples.

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/settings.svg" width="25" height="25" alt="" /> Environment and Dependency Safety

The Research Preview separates Core graph exploration from optional local AI.

Dependency installation, environment verification, model identity verification, model preparation and investigation admission are distinct operations.

Users should obtain dependencies through reviewed official sources and follow the applicable installation instructions.

The project does not require users to:

- Disable Windows Defender.
- Disable firewall protections.
- Bypass Windows execution policies.
- Add antivirus exclusions.
- Execute commands recorded in investigation evidence.

Unexpected security warnings or incompatible environments should be investigated rather than bypassed.

### Public distribution and first launch

The public portable Research Preview has undergone bounded Windows distribution validation. Download the [official release](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/releases/tag/v0.1.0-relate), verify the published SHA-256 checksum and follow the [Setup Guide](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/SETUP.md).

Windows SmartScreen may display a first-launch reputation warning. A matching checksum confirms correspondence with the published artifact, not that the software is free from vulnerabilities. Follow the documented [first-launch guidance](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/SETUP.md#windows-smartscreen--first-launch) without disabling security controls. Investigate unexpected warnings before proceeding.

A successful environment check does not grant investigation authority or establish security certification.

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/safety.svg" width="25" height="25" alt="" /> Privacy and Local-First Architecture

WinPersistScope Relate Edition is designed to perform graph investigation locally through Relate and optional model inference through Ollama.

The local-first design reduces the need to transfer investigation evidence to external AI services.

However, local execution is not equivalent to an independent guarantee of zero network activity across the operating system and all third-party dependencies.

| Surface | Privacy consideration |
|---|---|
| Admitted graph datasets | Synthetic investigation evidence |
| Relate | Local graph storage and retrieval |
| Ollama and Gemma | Optional local model inference |
| Application state | Local files may be created or updated |
| Exports and copies | Remain under user control |
| External links | User-initiated navigation |
| Dependency acquisition | Separate user-initiated external activity |
| GitHub | Subject to GitHub's own privacy policies |

### Privacy disclosure and qualification

The [Privacy Notice](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/PRIVACY.md), version 1.1 dated December 10, 2026, documents the published Research Preview. A bounded public distribution disclosure review has been completed; comprehensive independent verification of network behavior, telemetry, storage and retention has not been completed.

Local artifacts may contain user-entered questions, local paths and environment information. Protect them with appropriate operating-system access controls and review exports and diagnostic material before sharing. The intended workflows require neither a cloud AI account nor a cloud AI API key.

### Privacy inquiries

For privacy questions or requests concerning personal information handled by the project, contact [contato@opencanvaspro.com](mailto:contato@opencanvaspro.com) with the subject **WinPersistScope — Privacy Request**. Provide only the information necessary for the inquiry. Correspondence may be processed by the email provider; no fixed retention period is asserted in the notice. Requests concerning independent providers or information held solely on a user's device should be directed to the relevant provider or handled locally.

No LGPD, GDPR or other regulatory compliance certification is claimed.

Read the official [Privacy Notice](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/PRIVACY.md) for the current documented position.

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/findings.svg" width="25" height="25" alt="" /> Sensitive Information

Do not publish or submit sensitive investigation materials through public repositories, Pull Requests, AI services or other public channels.

Examples include:

- Real endpoint investigation reports.
- Credentials, passwords or access tokens.
- Personally identifiable information.
- Private filesystem paths.
- Confidential command arguments.
- Internal organizational information.
- Malware samples.
- Unreviewed logs or execution artifacts.

Use synthetic examples when communicating reproducible application behavior.

Public availability of this repository does not authorize publication of private investigation evidence.

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/troubleshoot.svg" width="25" height="25" alt="" /> Responsible Vulnerability Disclosure

Security vulnerabilities should be reported privately.

Use GitHub private vulnerability reporting if it is enabled for the repository.

Otherwise, contact the project maintainer through GitHub to arrange an appropriate private communication channel.

Do not disclose vulnerability details, sensitive evidence or potentially harmful samples through public Pull Requests or other public surfaces.

A vulnerability report should describe the affected component, observed behavior, relevant environment and a safe synthetic reproduction when possible.

Read the official [Security Policy](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/SECURITY.md).

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/findings.svg" width="25" height="25" alt="" /> Qualification and Scientific Limitations

Research results are evaluated within their original experimental contracts.

The project distinguishes functional observations, offline verification, controlled local execution, historical documentary evidence and unperformed qualification.

| Qualification area | Current boundary |
|---|---|
| Interactive graph exploration | Admitted synthetic scenarios |
| Natural-language investigation | Selected experimental operations |
| Multilingual investigation | Not qualified |
| Arbitrary paraphrase generalization | Not established |
| Real-world dataset transfer | Not established |
| Malware detection effectiveness | Not established |
| Production-scale performance | Not established |
| Comprehensive security assessment | Pending |
| Bounded Windows distribution validation | Completed for documented scenarios |
| Comprehensive distribution qualification | Not established |
| Independent network, storage and retention audit | Not completed |
| Regulatory privacy compliance | Not claimed |

### Bounded release validation

Windows validation covered standard-user launch, dataset admission, deterministic Guided investigation on G02, optional local AI readiness, and selected SMITH investigations on both synthetic datasets. Graph layouts, progressive exploration, evidence inspection and conversation interactions were manually exercised. Original execution receipts were reconciled privately against the published package identity.

An earlier VAR planning timeout remains a documented limitation. A conversation text-click crash was corrected and its focused Windows regression passed. Comprehensive independent security assessment, unrestricted question coverage and universal environment compatibility remain unestablished.

See the [Release Status](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/RELEASE-STATUS.md) for the documented validation scope.

Historical negative results and unresolved qualification conditions remain part of the scientific record.

Missing evidence must not be reconstructed or interpreted as a successful result.

See [Research & Scientific Evidence](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/wiki/Research-%26-Scientific-Evidence) for the documented research populations and their limitations.

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/contribute.svg" width="25" height="25" alt="" /> Licensing and Third-Party Technologies

WinPersistScope Relate Edition is distributed under the MIT License for the project's licensed material. The root license preserves both copyright notices:

```text
Copyright (c) 2026 OpenCanvas Pro
Copyright (c) 2026 Lucindo Tomiosso Junior
```

The consolidated notices preserve attribution and do not assert a transfer of copyright ownership.

Third-party technologies remain subject to their respective licenses, copyright notices and distribution conditions.

| Technology | Role | Documented upstream license |
|---|---|---|
| Relate | Local graph database engine | Apache License 2.0 |
| MSAGL | Graph layout and visualization | MIT |
| Ollama | Optional local inference runtime | MIT |
| Gemma 4 | Optional local language model | Apache License 2.0 |

The project also relies on .NET/WPF, Python and associated runtime packages.

Upstream license labels do not replace artifact-specific redistribution verification.

Complete distribution notices and applicable license texts must accompany the relevant distributed artifacts. The published package includes licenses; this does not establish comprehensive independent verification of all artifact-specific redistribution obligations.

See [Third-Party Notices](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/THIRD-PARTY-NOTICES.md) for technology references and licensing boundaries.

WinPersistScope Relate Edition is an independent OpenCanvas Pro project. Technology integration does not imply sponsorship, endorsement or affiliation.

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/book.svg" width="25" height="25" alt="" /> Repository Governance

This repository is dedicated to the Neo4j Relate Hackathon submission and its associated research milestone.

External code contributions, feature requests, public Issues and Pull Requests are not accepted for this edition.

Community collaboration and ongoing product development are reserved for the separate WinPersistScope Desktop project, subject to its own contribution policy. Repository policy governs acceptance of changes; it does not claim that GitHub technically prevents all external Pull Request creation.

The Relate Edition contribution policy does not restrict the rights granted by the MIT License.

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/book.svg" width="25" height="25" alt="" /> Official Policies and References

The following repository documents remain the primary references for project policies.

- [Security Policy](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/SECURITY.md)
- [Privacy Notice](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/PRIVACY.md)
- [MIT License](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/LICENSE)
- [Third-Party Notices](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/THIRD-PARTY-NOTICES.md)
- [Contribution Policy](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/CONTRIBUTING.md)
- [GitHub General Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement)
- [Release Status](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/RELEASE-STATUS.md)
- [Setup Guide](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/SETUP.md)
- [Troubleshooting](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/TROUBLESHOOTING.md)

---

<p align="center">
  <b>Governed investigation. Explicit boundaries. Responsible research.</b><br>
  <sub>WinPersistScope Relate Edition · OpenCanvas Pro™ · 2026</sub>
</p>

---

[Return to Wiki Home](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/wiki)