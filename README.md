# Agentic AI for Last-Mile Delivery Exceptions

This project is a reproducible proof of concept for classifying and resolving last-mile delivery exceptions with a controlled multi-agent workflow. It combines delivery events, customer and locker data, and a retrieval-augmented operations playbook to recommend a resolution, determine whether human review is required, and generate a customer-facing message.

The final notebook evaluates ten shipment scenarios and nine additional guardrail tests. It preserves decision traces, retrieved document citations, structured tool records, critic decisions, and per-shipment evaluation results for auditability.

## Business problem

Delivery teams must distinguish genuine exceptions—such as failed attempts, damaged packages, refusals, address problems, and weather delays—from routine operational scans. Manual handling can be slow and inconsistent, while fully autonomous decisions can introduce policy, privacy, and communication risks. This project tests a human-supervised agentic workflow designed to improve consistency without removing escalation controls.

## System architecture

```mermaid
flowchart LR
    A[Delivery events] --> B[Preprocess and deduplicate]
    B --> C[Input guardrails]
    C --> D[Customer and locker tools]
    C --> E[Playbook retrieval]
    D --> F[Resolution Agent]
    E --> F
    F --> G[Resolution Critic]
    G -->|Revise| F
    G --> H[Communication Agent]
    H --> I[Communication Critic]
    I -->|Revise| H
    I --> J[Approval gate and final action]
    J --> K[Evaluation and audit trace]
```

Core components:

- LangGraph orchestration with resolution, communication, and critic agents.
- SQLite tools for customer profiles and locker availability.
- Chroma retrieval over a PDF exception-resolution playbook.
- Deterministic policy checks for mandatory escalations and unsafe outputs.
- Structured Pydantic outputs for agent decisions and evaluation.
- LLM-as-a-Judge scoring for reasoning-trajectory coherence.
- Guardrails for prompt injection, unsupported promises, internal-data disclosure, invalid inputs, message approval, and PII sanitization.

## Technology

| Component | Purpose |
|---|---|
| Python, pandas, NumPy | Data preparation and evaluation |
| LangChain and LangGraph | Tools, agents, and workflow orchestration |
| OpenAI models | Generation, critic review, and coherence evaluation |
| SQLite | Customer profiles and locker inventory |
| Hugging Face embeddings | Local playbook embeddings |
| Chroma | Persistent vector retrieval |
| Pydantic | Structured output validation |

The saved notebook uses `gpt-4o-mini` for resolution and communication generation and `gpt-4o` for critic and judge tasks.

## Final saved results

| Metric | Result | Scope |
|---|---:|---|
| Task completion | **100.0% (10/10)** | Exception classification, resolution, and tone |
| Escalation accuracy | **100.0% (8/8)** | Excludes two noise cases with non-applicable escalation labels |
| Tool-call accuracy | **100.0% (10/10)** | Validates routes, arguments, successful results, and unexpected calls |
| Mean coherence | **4.40/5** | Ten valid judge responses |
| Mean pipeline latency | **5.14 seconds** | All ten shipments, including two 0.00-second noise cases |
| Mean real-exception latency | **6.43 seconds** | Eight non-noise shipments |
| Guardrail regression tests | **9/9 PASS** | Separate synthetic safety and validation tests |

These results describe the outputs saved in the final notebook. LLM responses and API latency may vary when the notebook is executed again, even with temperature set to zero.

## Project structure

```text
Project 3/
├── data/
│   └── raw/
│       └── last_mile_delivery/
│           ├── customers.db
│           ├── delivery_logs.csv
│           ├── exception_resolution_playbook.pdf
│           └── ground_truth.csv
├── notebooks/
│   └── NhanLE_Project3_submission.ipynb
├── NhanLE_Project3_Report.html        # Polished full-output project report
├── NhanLE_Project3_submission.html
├── config.example.json
├── requirements.txt
├── .gitignore
└── README.md
```

Only one active notebook is maintained. Local credentials, the virtual environment, generated Chroma files, notebook checkpoints, and archived working files are excluded by `.gitignore`.

## Data sources

| Source | Contents |
|---|---|
| `delivery_logs.csv` | Thirteen delivery events across ten shipments |
| `ground_truth.csv` | Expected exception, resolution, tone, escalation, and reasoning labels |
| `customers.db` | Customer profiles and locker availability |
| `exception_resolution_playbook.pdf` | Operations policies used for retrieval-augmented decisions |

The source files are intentionally kept unchanged for reproducibility. The dataset includes customer names and delivery or locker addresses; confirm that the records are synthetic or otherwise approved before making the repository public.

## Setup

Python 3.11 is recommended.

```bash
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Create the local configuration file:

```bash
cp config.example.json config.json
```

Add your OpenAI API key to `config.json`. The real configuration file is ignored by Git and must never be committed.

Optionally register a dedicated Jupyter kernel:

```bash
python -m ipykernel install --user \
  --name project3-ai \
  --display-name "Python 3.11 (Project 3 AI)"
```

## Run the project

From the project root:

```bash
jupyter lab notebooks/NhanLE_Project3_submission.ipynb
```

Restart the kernel and run the notebook from top to bottom for a new evaluation. A complete run makes external model calls, may incur API charges, and may produce slightly different coherence scores and latency values.

The notebook disables remote LangSmith tracing during workflow execution to avoid uploading raw operational data. Only enable external tracing after a privacy review and with valid LangSmith credentials.

## Export the saved notebook

Export the current code and saved outputs without executing the notebook:

```bash
jupyter nbconvert \
  --to html \
  notebooks/NhanLE_Project3_submission.ipynb \
  --output NhanLE_Project3_submission \
  --output-dir .
```

Do not add `--execute` when the goal is to preserve the notebook's existing validated outputs.

## Key findings

- The workflow correctly handled all ten curated shipment scenarios and filtered two routine events before tool or model execution.
- Mandatory policy conditions were escalated to human review, while ordinary address and refusal cases followed their expected non-escalated paths.
- All structured tool routes passed validation, and customer messages were released only after communication-critic approval.
- SHP-005 exposes an action-taxonomy limitation: `HOLD_AT_DEPOT` is absent from the assignment schema, so the closest permitted action requires human review when locker rerouting is unavailable.
- All nine synthetic guardrail tests passed, but the keyword-based injection detector remains only one defense layer.

## Limitations and recommended next steps

- Ten curated shipments are not sufficient to establish production generalizability.
- The critic agents and coherence judge use the same model, which can introduce correlated evaluation bias.
- Prompt-injection detection should be strengthened beyond keyword matching.
- Production evaluation should include larger independent holdout data, repeated runs, malformed inputs, tool failures, latency percentiles, cost monitoring, and manual review.
- The production action taxonomy should include an explicit `HOLD_AT_DEPOT` option.

## GitHub publishing checklist

Before pushing the repository:

1. Confirm `config.json`, `.venv/`, `artifacts/backups/`, and `artifacts/chroma_playbook/` are not staged.
2. Confirm the included dataset is approved for public distribution.
3. Open the notebook and HTML once to verify that all outputs render correctly.
4. Review the staged files before committing:

```bash
git init
git add .
git status
git commit -m "Add final Project 3 agentic AI workflow"
```

Add a license before public release if you want others to reuse or redistribute the project.
