# CS45 Reproduction Guide

Project: CS45 PII Detection Distillation
Supervisor: siege, chan.jang@sydney.edu.au
Primary repository: https://github.sydney.edu.au/sili0551/CS45-1-Capstone
Personal mirror: https://github.com/Danmily/PII-system.git

## Purpose

This guide explains how a new engineer or tutor can reproduce the deployable CS45 solution from the repository. The repository is the single source of truth for code, configuration, API schema, policy files, tests, and handover documentation.

The current main branch is the deployable hybrid route:

```text
OPF candidate detector + Qwen 3.5 9B hard-negative span-head + risk/redaction policy
```

## Repository Layout

```text
README.md                         High-level model and system overview
API.md                            Customer-facing HTTP API documentation
pii-redaction-service/            FastAPI service, demo UI, API schema, policy, tests
hybrid-pii-model-runtime/         Qwen span-head runtime, label spaces, runtime support
opf-runtime/                      Local OPF runtime package and evaluation utilities
docs/handover/                    Final handover and reproduction documentation
```

The `legacy-models-archive` branch preserves older training routes, ablations, and historical reports. The `main` branch is intentionally focused on the final deployable service.

## Reproduction Levels

| Level | Purpose | Requires large model artifacts | Expected result |
|---|---|---:|---|
| Lightweight smoke test | Validate service code, schemas, policy, and demo assets | No | Unit tests pass |
| Inference reproduction | Run the hybrid service end to end on sample text | Yes | `/api/redact` returns spans and redacted text |
| Full evaluation reproduction | Re-run stored evaluation procedure | Yes, plus evaluation data | Metrics comparable to reported results |
| Training reproduction | Re-run data prep and finetuning from archived branch | Yes, plus training data and GPU resources | Recreated model artifacts |

For tutor handover, the minimum complete demonstration is: clone -> environment -> model artifact placement -> service start -> sample request -> tests/evaluation evidence -> known limitations.

## Environment Setup

Recommended environment:

- Python 3.10 or newer.
- CUDA-capable GPU for full hybrid inference.
- PyTorch, Transformers, FastAPI, Uvicorn, Pydantic, pytest.
- OPF runtime dependencies from `opf-runtime/pyproject.toml`: `huggingface_hub`, `numpy`, `packaging`, `torch`, `safetensors`, `tiktoken`.

Example setup:

```bash
cd CS45-1-Capstone
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -e opf-runtime
python -m pip install fastapi uvicorn pydantic pytest transformers torch pillow
```

Windows PowerShell activation:

```powershell
.\.venv\Scripts\Activate.ps1
```

## Required Model Artifacts

Large artifacts are intentionally not committed to Git. The active backend config is:

```text
pii-redaction-service/configs/backends/hybrid-opf-qwen9b-hn.json
```

Expected artifacts:

| Artifact | Expected path | Notes |
|---|---|---|
| OPF checkpoint | `hybrid-pii-model-runtime/runs/opf_hard_79/` | Large model checkpoint, ignored by Git |
| Qwen span-head | `hybrid-pii-model-runtime/runs/qwen9b_hn_spancls_heads/last_linear/head.pt` | Lightweight trained head, ignored by Git due `*.pt` rule |
| Qwen backbone | `/home/admin/model/Qwen3.5-9B-Base` or `REDACTION_QWEN_BACKBONE` | Original Qwen model, not produced by this repo |
| OPF label space | `hybrid-pii-model-runtime/pii_schema/opf_label_space_79.json` | Committed |
| Qwen label space | `hybrid-pii-model-runtime/pii_schema/training_label_space_80.json` | Committed |

TODO: Record final storage location for OPF checkpoint, Qwen span-head, Qwen backbone, and confirm whether AI Hub storage, shared drive, or hardware-local storage is authoritative.

## Configure Runtime Paths

Linux or AI TOP example:

```bash
export REDACTION_PII_PROJECT_ROOT=/home/admin/ZYX/hybrid-pii-model-runtime
export REDACTION_QWEN_BACKBONE=/home/admin/model/Qwen3.5-9B-Base
export WRAPPER_BACKEND_CONFIG=/home/admin/ZYX/pii-redaction-service/configs/backends/hybrid-opf-qwen9b-hn.json
export WRAPPER_POLICY_CONFIG=/home/admin/ZYX/pii-redaction-service/configs/policies/hybrid-80class-v2-4b.json
```

## Run the Service

```bash
cd pii-redaction-service
./scripts/run_server.sh
```

Open:

```text
http://127.0.0.1:8090/
http://127.0.0.1:8090/docs
```

Health check:

```bash
curl http://127.0.0.1:8090/api/health
```

Expected health response includes `status`, backend name, `policy_id`, and `schema_version`.

## Text Inference Smoke Test

```bash
curl -X POST http://127.0.0.1:8090/api/redact \
  -H "Content-Type: application/json" \
  -d '{"text":"Please contact Alice Nguyen at alice.nguyen@example.edu.au."}'
```

Expected behavior:

- Response contains `redacted_text`.
- Response contains `spans`.
- Likely labels include `PERSON` and `EMAIL` or `EMAIL_ADDRESS`, depending on active mapping.
- Metadata includes `model_version`, `schema_version`, `policy_id`, `backend_name`, and `latency_ms`.

## File Upload Smoke Test

```bash
curl -X POST http://127.0.0.1:8090/api/redact-file \
  -F "file=@/path/to/sample.txt"
```

Supported file inputs include text files, images, and PDFs. PDFs with a text layer are read directly. Scanned PDFs and images use Qwen visual text transcription before the same PII pipeline.

## Lightweight Test Command

These tests do not require loading the full large models:

```bash
PYTHONPATH=$PWD/pii-redaction-service:$PWD/opf-runtime pytest -q pii-redaction-service/tests
```

PowerShell:

```powershell
$env:PYTHONPATH = "$PWD\pii-redaction-service;$PWD\opf-runtime"
pytest -q pii-redaction-service\tests
```

TODO: Add date, command, machine, result, and any skipped tests before final submission.

## Evaluation Reproduction

Reported metrics are summarised in `README.md`. Historical training/evaluation code and older reports are preserved on `legacy-models-archive`.

```bash
git fetch origin
git switch legacy-models-archive
```

Key archived areas:

```text
pii_training_prep_v3_2/       Full backend training and data preparation workspace
opf_au_pii/                   Standalone OPF training/evaluation route
Qwen3.5_9b_base_Distill/      Earlier Qwen 9B route and reports
redaction-wrapper/            Previous service name before final rename
```

TODO: Confirm with tutor whether full training reproduction is required. Add exact evaluation command and dataset location if available.

## Secret Scan and Final Tag

Before final submission:

```bash
git status --short
gitleaks detect --source .
git tag final-submission
git push origin main --tags
```

## Known Reproduction Limitations

- Large model artifacts are ignored by Git and must be transferred separately.
- The public or personal GitHub mirror should not contain private data, secrets, or restricted model files.
- Full training reproduction requires archived branch code, original/prepared datasets, and GPU resources.
- Exact latency depends on GPU, dtype, model placement, input length, and visual transcription.
- OCR/image/PDF support requires extra dependencies and local model configuration.
