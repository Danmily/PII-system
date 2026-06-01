# D1 - Trained Model

## Model Artefacts and How to Load Them

The final deployable model is a hybrid system:

1. OPF candidate detector for high-recall span detection.
2. Qwen 3.5 9B frozen backbone for span representation.
3. Lightweight Qwen span-level classification head trained on hard-negative examples.
4. Policy and post-processing rules for final `REDACT`, `REVIEW`, or `IGNORE` decisions.

Active backend config:

```text
pii-redaction-service/configs/backends/hybrid-opf-qwen9b-hn.json
```

Expected artifacts:

```text
hybrid-pii-model-runtime/runs/opf_hard_79/
hybrid-pii-model-runtime/runs/qwen9b_hn_spancls_heads/last_linear/head.pt
/home/admin/model/Qwen3.5-9B-Base
```

Set `REDACTION_PII_PROJECT_ROOT` and `REDACTION_QWEN_BACKBONE` if artifacts are stored elsewhere.

## Architecture and Configuration

```text
Input text/file -> text extraction -> OPF span candidates -> Qwen span-head scoring -> policy/post-processing -> JSON spans + redacted text
```

Committed configuration files:

```text
pii-redaction-service/configs/backends/hybrid-opf-qwen9b-hn.json
pii-redaction-service/configs/policies/hybrid-80class-v2-4b.json
pii-redaction-service/configs/postprocess/per_label_thresholds.json
pii-redaction-service/configs/postprocess/postprocess_rule_registry.json
pii-redaction-service/configs/postprocess/taxonomy_surface_forms.csv
hybrid-pii-model-runtime/pii_schema/opf_label_space_79.json
hybrid-pii-model-runtime/pii_schema/training_label_space_80.json
```

## Size and Resource Footprint

All large model artifacts are stored locally on the AI TOP machine at `/home/admin/`.

| Artifact | Location on AI TOP | Approx. disk size | GPU memory (bf16) |
|---|---|---|---|
| OPF checkpoint | `hybrid-pii-model-runtime/runs/opf_hard_79/` | TODO: run `du -sh` | CPU-runnable (small) |
| Qwen span-head | `hybrid-pii-model-runtime/runs/qwen9b_hn_spancls_heads/last_linear/head.pt` | TODO: run `ls -lh` | Negligible (linear head only) |
| Qwen 3.5 9B backbone | `/home/admin/model/Qwen3.5-9B-Base` | ~18 GB (bf16) | ~18–20 GB VRAM |

To measure on the machine, run:

```bash
du -sh hybrid-pii-model-runtime/runs/opf_hard_79/
ls -lh hybrid-pii-model-runtime/runs/qwen9b_hn_spancls_heads/last_linear/head.pt
du -sh /home/admin/model/Qwen3.5-9B-Base
nvidia-smi
```

TODO: Fill in actual measured values before final submission and update this table.

## Training Data Summary

Historical OPF-format data scale:

| Split | Records | PII spans | Empty-span hard negatives |
|---|---:|---:|---:|
| Train | 81,298 | 109,877 | 64,387 |
| Dev | 10,034 | 13,412 | 7,977 |
| Test | 9,659 | 13,513 | 7,557 |

Qwen cached span examples:

| Split | Span examples |
|---|---:|
| Train | 113,354 |
| Dev | 13,850 |
| Test | 13,588 |

## Dataset Preparation Steps

Full data-preparation code and historical reports are preserved in `legacy-models-archive`, especially `pii_training_prep_v3_2/` and `opf_au_pii/`.

High-level steps: define AU PII taxonomy, generate/collect labelled examples, validate offsets and labels, produce OPF sequence-labelling records, produce Qwen span-classification examples, and cache Qwen hidden states.

## Finetuning Steps

High-level steps: train OPF candidate detector, freeze Qwen backbone, train span-head classifier, apply temperature calibration, tune policy thresholds, and package runtime configs.

## Intended Use and Known Limitations

Intended use: detect and redact Australian PII in text, text files, PDFs, and image/scanned-document inputs, with human review for uncertain spans.

Known limitations: not a legal compliance guarantee, ambiguous context-dependent PII may require review, large artifacts are outside Git, OCR/image/PDF quality depends on text extraction, and production use needs security controls.

## Licence

- OPF / Privacy Filter upstream: `openai/privacy-filter` is licensed under MIT. See `opf-runtime/LICENSE`.
- Qwen 3.5 9B Base upstream: released by Alibaba Cloud under the Qwen License Agreement. Commercial and research use permitted subject to its terms. See [Qwen3.5-9B-Base on HuggingFace](https://huggingface.co/Qwen/Qwen3.5-9B-Base).
- Project wrapper, configuration, trained head, policy files, and documentation: this is a University of Sydney Capstone project deliverable. It is intended for internal academic use and client handover only. It is **not publicly licensed** for redistribution or production deployment outside of the agreed project scope. Before any public release, confirm licensing with the supervisor and the university.
