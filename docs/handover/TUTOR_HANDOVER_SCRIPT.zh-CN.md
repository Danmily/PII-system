# Tutor Handover Script - Chinese Speaking Notes

Use this as the speaking order for tomorrow. The notes are written in English to avoid encoding issues, but they are phrased so they can be explained in Chinese.

## 1. Opening

Our project is CS45 PII Detection Distillation. The goal is an Australian PII detection and redaction system. The `main` branch is the final deployable route. Older training routes, experiments, and historical reports are preserved in `legacy-models-archive`.

The final route is not one large generative model. It is a hybrid pipeline:

```text
OPF candidate detector + Qwen 3.5 9B span-head + policy/redaction layer
```

OPF provides high-recall candidate spans. Qwen span-head provides semantic type judgement. The policy layer handles thresholds, risk, human review, and final redaction.

## 2. Reproduction Logic

Explain four reproduction levels:

1. Lightweight smoke test: does not load large models. It validates wrapper, schema, policy, demo assets, and unit tests.
2. Inference reproduction: place OPF checkpoint, Qwen backbone, and Qwen span-head, then run `/api/redact`.
3. Evaluation reproduction: use evaluation data and model artifacts to re-run metrics.
4. Training reproduction: switch to `legacy-models-archive` and use historical training code/data.

For tomorrow, the key proof is that levels 1 and 2 are clear: a new engineer can clone the repo, set up the environment, place model artifacts, start the service, and run a smoke test.

## 3. Repository Structure

```text
README.md                         System overview, model structure, metrics, run notes
API.md                            API document
pii-redaction-service/            FastAPI service, demo UI, schema, policy, tests
hybrid-pii-model-runtime/         Qwen span-head runtime, label space, model path config
opf-runtime/                      OPF runtime
docs/handover/                    Reproduction and handover documents
```

## 4. Model Artifact Handover

Large model files are not committed to Git because they are too large. `.gitignore` excludes runs, checkpoints, pt/bin files, and generated datasets.

Artifacts that must be handed over separately:

```text
hybrid-pii-model-runtime/runs/opf_hard_79/
hybrid-pii-model-runtime/runs/qwen9b_hn_spancls_heads/last_linear/head.pt
/home/admin/model/Qwen3.5-9B-Base
```

Ask the tutor whether these should be stored in AI Hub storage, shared drive, or kept on the GIGABYTE AI TOP machine.

## 5. Demo Flow

```bash
cd pii-redaction-service
./scripts/run_server.sh
```

Open:

```text
http://127.0.0.1:8090/
http://127.0.0.1:8090/docs
```

Sample input:

```json
{
  "text": "Please contact Alice Nguyen at alice.nguyen@example.edu.au."
}
```

Show `redacted_text`, `spans`, `metadata.model_version`, `metadata.policy_id`, and `metadata.latency_ms`.

## 6. Questions for Tutor

1. For large model artifacts that cannot be committed to Git, should we use AI Hub storage, shared drive, or hardware-local handover?
2. Does final handover require inference reproduction plus smoke test, or full training reproduction as well?
3. Should the final submission tag be created now or after tutor review?
4. Should the hardware handover checklist be signed and committed after the live demo?

## 7. Closing

The goal is to make the repo the single source of truth. Code, configs, API schema, policy, tests, reproduction guide, and known limitations are in the repository. Large models and datasets are documented through artifact paths and handover storage, so the next engineer can reproduce the system from the repo instead of relying on oral knowledge.
