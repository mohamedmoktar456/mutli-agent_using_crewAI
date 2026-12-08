<div align="center">

# Northstar · Engineering Studio

### Turn a project brief into a reviewable, runnable starter project.

Four specialized [CrewAI](https://www.crewai.com/) agents plan, build, and check a small application. Follow the work in a [Streamlit](https://streamlit.io/) interface, compare orchestration styles, and review every generated file in its own output folder.

![Python](https://img.shields.io/badge/Python-3.10%E2%80%933.13-3776AB?logo=python&logoColor=white)
![CrewAI](https://img.shields.io/badge/Multi--agent-CrewAI-6B4EFF)
![UI](https://img.shields.io/badge/UI-Streamlit-FF4B4B?logo=streamlit&logoColor=white)
![Generated UI](https://img.shields.io/badge/Generated%20apps-Gradio-F97316)

[Quick start](#-quick-start) · [Screenshots](#-screenshots) · [How it works](#-how-it-works) · [Configuration](#-model-configuration) · [Generated output](#-generated-project-output)

</div>

---

## Contents

- [Screenshots](#-screenshots)
- [What it does](#-what-it-does)
- [How it works](#-how-it-works)
- [Quick start](#-quick-start)
- [Model configuration](#-model-configuration)
- [Using the app](#-using-the-app)
- [Generated project output](#-generated-project-output)
- [Project structure](#-project-structure)
- [Limitations and troubleshooting](#-limitations-and-troubleshooting)
- [Related documentation](#-related-documentation)

## 📸 Screenshots

### Northstar project workspace

The main screen introduces the specialist team and collects the project brief, constraints, and workflow choice.

![Northstar Engineering Studio dashboard](docs/images/northstar-dashboard.png)

### Workflow timing and token usage

Each workflow result shows elapsed time and CrewAI-reported total, input, and output tokens. Compare mode displays a separate result card for each orchestration style.

![Hierarchical and Sequential workflow results with runtime and token metrics](docs/images/workflow-results.png)

## ✨ What it does

Northstar accepts a product idea and produces a small engineering starter project. The Engineering Lead first writes `design.md`, the team's execution contract. Three specialist agents then deliver the backend, Gradio UI, and backend unit tests according to the design.

| Specialist | Responsibility | Deliverable |
|---|---|---|
| **Engineering Lead** | Defines scope, module boundaries, interfaces, assignments, and acceptance criteria | `design.md` |
| **Backend Engineer** | Implements application business logic to the design | `backend.py` |
| **Frontend Engineer** | Builds a Gradio interface using the backend contract | `app.py` |
| **Test Engineer** | Writes standard-library unit tests for backend behavior | `test_backend.py` |

## 🧭 How it works

```mermaid
flowchart LR
    U[Project brief] --> C{Choose workflow}
    C -->|Hierarchical| H[Engineering Lead coordinates]
    C -->|Sequential| S[Tasks run in defined order]
    C -->|Compare both| H
    C -->|Compare both| S
    H --> D1[design.md]
    D1 --> B1[backend.py]
    B1 --> F1[app.py]
    B1 --> T1[test_backend.py]
    S --> D2[Engineering Lead writes design]
    D2 --> B2[Backend Engineer]
    B2 --> F2[Frontend Engineer]
    F2 --> T2[Test Engineer]
    B1 --> O[Mode-labeled output folder]
    F1 --> O
    T1 --> O
    B2 --> O
    F2 --> O
    T2 --> O
```

Choose one of three options in the UI:

- **Hierarchical** — CrewAI's Engineering Lead acts as manager and coordinates the specialist work.
- **Sequential** — tasks execute in their listed order: design, backend, frontend, tests.
- **Compare both** — runs the same brief once in each mode and saves each result separately. It makes two workflow runs' worth of model requests.

The progress panel reports task completion. After a successful run, a result card shows **runtime**, **total tokens**, **input tokens**, and **output tokens** for that structure.

## 🚀 Quick start

### 1. Requirements

- Python 3.10 to 3.13
- An API key for each provider used by the agents in `delivery_team/crew_config/agents.yaml`

### 2. Create an environment and install dependencies

**Windows PowerShell**

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

**macOS / Linux**

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

### 3. Configure API keys

Copy `.env.example` to `.env` and add valid provider keys for the models selected in `agents.yaml`:

```env
GEMINI_API_KEY=your-gemini-api-key
OPENAI_API_KEY=your-openai-api-key
```

Only include keys for providers you use. For Gemini, `GOOGLE_API_KEY` is accepted as an alternative. Keep `.env` private; do not commit or share it.

### 4. Launch Northstar

```bash
streamlit run app.py
```

Streamlit prints a local URL, usually `http://localhost:8501`, to open in your browser.

## 🔑 Model configuration

`delivery_team/crew_config/agents.yaml` is the **single source of truth** for provider and model selection. Each agent's `llm` value uses `provider/model` format. The application matches it to a key in `.env`.

| Provider | YAML value example | Environment key |
|---|---|---|
| Gemini | `gemini/gemini-3.5-flash-lite` | `GEMINI_API_KEY` or `GOOGLE_API_KEY` |
| OpenAI | `openai/gpt-5.4-mini` | `OPENAI_API_KEY` |

For example, assign OpenAI to the lead and Gemini to the engineers by editing the corresponding entries:

```yaml
engineering_lead:
  llm: openai/gpt-5.4-mini
backend_engineer:
  llm: gemini/gemini-3.5-flash-lite
frontend_engineer:
  llm: gemini/gemini-3.5-flash-lite
test_engineer:
  llm: gemini/gemini-3.5-flash-lite
```

`.env` holds credentials, not provider/model overrides. Optional `<AGENT>_API_KEY` variables can supply a distinct key for one role. Availability, billing, and free-tier quotas are controlled by the provider and account; check those limits before running jobs. **Compare both** uses each agent's configured model for both runs.

## 📝 Using the app

1. Enter a project name, product type, and a concise brief describing the users and essential behavior.
2. Add constraints such as framework, timeline, storage choice, and integrations to avoid.
3. Select **Hierarchical**, **Sequential**, or **Compare both**.
4. Click **Generate engineering files** and monitor task progress.
5. Review the runtime and token metrics, then open the displayed output folder.

For a first run, click **Fill a quick example** to prefill a small to-do app brief.

## 📦 Generated project output

Each run gets a unique folder. Compare mode separates its two runs so they are easy to inspect independently:

```text
output/
├── Hierarchical/<run-id>/
│   ├── design.md
│   ├── backend.py
│   ├── app.py
│   ├── test_backend.py
│   ├── README.md
│   ├── requirements.txt
│   └── pyproject.toml
└── Sequential/<run-id>/
    └── same deliverables
```

Run a generated project from inside its output folder:

```bash
python -m pip install -r requirements.txt
python app.py
```

Run its generated backend tests manually:

```bash
python -m unittest -v test_backend.py
```

The generator checks that required deliverables are present and parses Python files for syntax errors. It **does not execute generated source code or run generated tests automatically**. Review files before running them.

Token counts are the usage metrics returned by CrewAI for the selected workflow. They are provider-reported usage, not an independent tokenizer estimate or billing statement. If the provider does not return token usage, the UI may show zero.

## 🗂️ Project structure

```text
app.py                              # Streamlit UI, progress, workflow results
crew.py                             # Compatibility exports
delivery_team/
├── config.py                       # Reads models from YAML and keys from .env
├── team.py                         # Builds agents, tasks, and process modes
└── crew_config/
    ├── agents.yaml                 # Agent roles and LLM models
    └── tasks.yaml                  # Design, implementation, and test instructions
docs/images/
├── northstar-dashboard.png         # Main application screenshot
└── workflow-results.png            # Runtime and token result screenshot
.env.example                        # API-key template
requirements.txt                    # Generator dependencies
output/                             # Generated project folders
```

## 🛠️ Limitations and troubleshooting

<details>
<summary><strong>Missing API key</strong></summary>

Confirm `.env` exists in the repository root and contains a key matching every provider configured in `agents.yaml`. Restart Streamlit after changing environment values.
</details>

<details>
<summary><strong>Quota, rate-limit, or provider error</strong></summary>

Check the provider account's API quota and billing status. Compare mode performs two full workflow runs, so it can use substantially more quota than a single mode.
</details>

<details>
<summary><strong>Sequential mode reports a missing agent</strong></summary>

CrewAI requires each Sequential task to have an assigned agent. The team builder assigns the design task to the Engineering Lead in Sequential mode and assigns implementation/test tasks to their respective specialists.
</details>

<details>
<summary><strong>Generated app does not start</strong></summary>

Open the run folder, review the generated files, install its `requirements.txt`, and check any syntax or runtime message. The generator performs syntax checks only and does not guarantee that generated code is bug-free.
</details>

## 🔗 Related documentation

- [CrewAI documentation](https://docs.crewai.com/)
- [CrewAI hierarchical process](https://docs.crewai.com/en/learn/hierarchical-process)
- [Streamlit documentation](https://docs.streamlit.io/)
- [Gradio documentation](https://www.gradio.app/docs)
- [Gemini API key and setup](https://ai.google.dev/gemini-api/docs/api-key)
- [OpenAI API keys](https://platform.openai.com/api-keys)
- [Python virtual environments](https://docs.python.org/3/library/venv.html)

---

<div align="center">

Built with Streamlit, CrewAI, Gemini / OpenAI, and Gradio.

</div>
