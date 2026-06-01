# D6 - Code Repository Handover

Principle: the repository must be self-contained enough that a new engineer can clone it, understand the system, install dependencies, place documented artifacts, and reproduce service behavior.

## Repo URL Shared with AI Hub Access

Primary university repository:

```text
https://github.sydney.edu.au/sili0551/CS45-1-Capstone
```

Personal GitHub mirror:

```text
https://github.com/Danmily/PII-system.git
```

TODO: Confirm that the supervisor (chan.jang@sydney.edu.au), tutor, and AI Hub accounts all have at least read access to the primary university repository before the final submission date.

## README Onboarding

Completed in `README.md`, `API.md`, and `docs/handover/REPRODUCTION_GUIDE.md`.

## All Deliverables D1-D5 Stored in Repo

```text
docs/handover/D1_trained_model.md
docs/handover/D2_inference_wrapper.md
docs/handover/D3_reproducible_pipeline.md
docs/handover/D4_evaluation_report.md
docs/handover/D5_final_report.md
```

## Environment Fully Specified

Environment notes are in `docs/handover/REPRODUCTION_GUIDE.md` and `opf-runtime/pyproject.toml`.

TODO: Add exact `pip freeze` or conda export from final AI TOP machine if required.

## All Configs and Parameters Committed

Committed configs include backend, policy, postprocess thresholds/rules, taxonomy surface forms, and OPF/Qwen label spaces.

## Datasets Included or Deterministically Regenerable

Runtime label spaces and policy metadata are committed. Full training/data-prep assets are preserved in `legacy-models-archive`. Large/private datasets are not committed to `main`.

Large artifact storage on AI TOP (authoritative location):

| Artifact | AI TOP path |
|---|---|
| OPF checkpoint | `hybrid-pii-model-runtime/runs/opf_hard_79/` |
| Qwen span-head | `hybrid-pii-model-runtime/runs/qwen9b_hn_spancls_heads/last_linear/head.pt` |
| Qwen 3.5 9B backbone | `/home/admin/model/Qwen3.5-9B-Base` |
| Training datasets | Preserved in `legacy-models-archive` branch; full datasets reside on AI TOP local storage |

TODO: Record exact absolute paths on the AI TOP machine and note whether a backup copy exists elsewhere (e.g. shared drive).

## Evaluation Runnable with a Single Command

Lightweight tests:

```bash
PYTHONPATH=$PWD/pii-redaction-service:$PWD/opf-runtime pytest -q pii-redaction-service/tests
```

TODO: Add final full evaluation command if available.

## Final Submission Commit Tagged

```bash
git tag final-submission
git push origin main --tags
```

Final submission tag: `final-submission` (to be applied after docs and demo slides are committed).

TODO: Record final commit SHA here after tagging:

```text
Commit SHA: TODO
Tag:        final-submission
Date:       TODO
Tagged by:  TODO (team member name)
```

## Secret-Scan Run

Recommended tool: [gitleaks](https://github.com/gitleaks/gitleaks)

```bash
gitleaks detect --source .
```

If gitleaks is not available, use the Python `detect-secrets` alternative:

```bash
pip install detect-secrets
detect-secrets scan > .secrets.baseline
cat .secrets.baseline
```

TODO: Record result before final tag:

```text
Tool:    gitleaks vX.X.X  (or detect-secrets vX.X)
Date:    TODO
Result:  TODO (e.g. "No leaks detected" or list of findings)
Run by:  TODO (team member name)
```

## Reproduction Smoke Test Documented

Smoke test commands are in `REPRODUCTION_GUIDE.md`. The minimum smoke test sequence on AI TOP is:

```bash
# 1. Lightweight unit tests (no large models needed)
PYTHONPATH=$PWD/pii-redaction-service:$PWD/opf-runtime pytest -q pii-redaction-service/tests

# 2. Start service
cd pii-redaction-service && ./scripts/run_server.sh &

# 3. Health check
curl http://127.0.0.1:8090/api/health

# 4. Sample redaction
curl -s -X POST http://127.0.0.1:8090/api/redact \
  -H "Content-Type: application/json" \
  -d '{"text":"Contact John Smith at 0412345678 or john.smith@example.edu.au, TFN 123 456 789."}'
```

TODO: Record final smoke test result on AI TOP:

```text
Date:          TODO
Machine:       GIGABYTE AI TOP
Run by:        TODO
Unit tests:    TODO (e.g. "52 passed in 3.4s")
Health check:  TODO (paste response)
Sample redact: TODO (paste latency_ms)
```
