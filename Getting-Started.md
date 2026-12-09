[Home](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/wiki) · [Judges' Guide](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/JUDGES-GUIDE.md)

# <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/terminal.svg" width="32" height="32" alt="" /> Getting Started

WinPersistScope Relate Edition provides two investigation paths: interactive graph exploration without AI and optional natural-language investigation through Agent SMITH.

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/settings.svg" width="25" height="25" alt="" /> System Requirements

The following versions describe the private qualification baseline.

| Component | Core | Optional AI |
|---|---|---|
| Windows x64 | Required | Required |
| .NET Desktop Runtime 10.0.15 | Required | Required |
| Python 3.14.0 — Workspace | Required | Required |
| Python 3.13.0 — SMITH | Required | Required |
| Relate 1.2.0 | Required | Required |
| Ollama 0.40.2 | Not required | Required |
| Gemma 4 E4B Instruct Q4_K_M | Not required | Required |

Final distribution requirements and installation instructions remain subject to qualification.

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/terminal.svg" width="25" height="25" alt="" /> Distribution

> [!IMPORTANT]
> The public application package, installation guide and SHA-256 checksums will be made available after distribution qualification.

Consult the [official repository](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition) for the current publication status.

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/settings.svg" width="25" height="25" alt="" /> Environment Verification

The application provides an explicit environment verification workflow in Settings.

The verification process distinguishes the Core environment from optional local AI readiness.

- Open Settings.
- Select Check local environment.
- Review the individual dependency states.
- Resolve any missing or incompatible requirements.
- Repeat the environment check after changes.

Optional AI is not required for interactive graph exploration.

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/layers.svg" width="25" height="25" alt="" /> Path A — Explore Without AI

1. Activate the G02 synthetic dataset.
2. Open Investigation Workspace.
3. Inspect the admitted graph.
4. Explore the available layouts.
5. Select an eligible node and investigate its recorded connections.
6. Run an available Guided investigation.
7. Inspect the corresponding evidence.

Guided investigation is available for G02.

This path does not require Ollama or Gemma.

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/smith-glasses-d2.svg" width="25" height="25" alt="" /> Path B — Investigate With Agent SMITH

Agent SMITH requires the approved local AI environment.

After the required Ollama and Gemma dependencies have been installed and verified, use Prepare local AI to prepare the validated model.

Model acquisition, identity verification, preparation and investigation admission are separate operations.

An example investigation:

`Describe the recorded attributes of TASK-0000.`

Explore the [Agent SMITH Investigation Cookbook](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/user-guide/AGENT-SMITH-INVESTIGATION-COOKBOOK.md) for additional selected formulations.

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/json.svg" width="25" height="25" alt="" /> Available Synthetic Datasets

| Dataset | Nodes | Directed relationships | Guided investigation |
|---|---:|---:|---|
| G02 | 51 | 47 | Supported |
| G02-VAR-01 | 62 | 59 | Unavailable |

Both datasets support selected experimental SMITH operations, subject to readiness and admission.

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/safety.svg" width="25" height="25" alt="" /> Important Boundaries

- Use admitted synthetic datasets only.
- Do not bypass Windows security controls.
- Recorded evidence does not establish execution or maliciousness.
- SMITH investigations are bounded and read-only.
- Public distribution remains subject to qualification.

---

## <img src="https://raw.githubusercontent.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/main/assets/icons/book.svg" width="25" height="25" alt="" /> Further Reading

- [Judges' Guide](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/JUDGES-GUIDE.md)
- [How We Use Relate](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/architecture/HOW-WE-USE-RELATE.md)
- [Investigation Cookbook](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/blob/main/docs/user-guide/AGENT-SMITH-INVESTIGATION-COOKBOOK.md)
- [Documentation Index](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/tree/main/docs)

---

[Return to Wiki Home](https://github.com/OpenCanvas-Pro/WinPersistScope-Relate-Edition/wiki)