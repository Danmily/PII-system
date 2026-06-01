# D3 - Reproducible Pipeline

## Data Generation and Labelling

The final main branch is the deployable runtime. Historical data generation, labelling, and training assets are preserved on `legacy-models-archive`.

Steps used by the project:

1. Define AU PII taxonomy and label space.
2. Generate or collect examples covering forms, notes, chats, multi-person cases, and hard negatives.
3. Store PII spans with character offsets.
4. Validate span offsets and label membership.
5. Convert examples into OPF sequence-labelling format.
6. Convert candidate spans into Qwen span-classification examples.
7. Build hard-negative examples where PII-like text should not be redacted.

## Training Procedure

1. Train OPF candidate detector for high-recall span extraction.
2. Cache Qwen hidden states for span candidates.
3. Train Qwen span-head with Qwen backbone frozen.
4. Use soft targets where available.
5. Fit temperature calibration.
6. Tune policy thresholds and post-processing logic.
7. Package selected artifacts into the final hybrid runtime.

Archived training workspaces:

```text
legacy-models-archive:pii_training_prep_v3_2/
legacy-models-archive:opf_au_pii/
```

## Evaluation Procedure

Evaluation is split into OPF span detection, Qwen span-head classification, historical end-to-end wrapper comparisons, and runtime smoke tests. Reported metrics are in `README.md` and `D4_evaluation_report.md`.

TODO: Add the final single-command evaluation invocation if the final evaluation dataset is available.

## Environment Specification

Minimum lightweight test environment: Python >= 3.10, pytest, fastapi, pydantic.

Full hybrid inference environment: Python >= 3.10, CUDA-capable GPU, torch, transformers, safetensors, tiktoken, huggingface_hub, numpy, packaging, fastapi, uvicorn, pydantic, and pillow if image upload is tested.

Install OPF package:

```bash
python -m pip install -e opf-runtime
```

## End-to-End Reproduction Instructions

1. Clone the repository.
2. Create and activate a Python environment.
3. Install dependencies.
4. Place ignored model artifacts at configured paths.
5. Export runtime environment variables if paths differ from defaults.
6. Start the service.
7. Call `/api/health`.
8. Run `/api/redact` with a known sample.
9. Run lightweight tests.
10. Record results in `D6_repository_handover.md`.
