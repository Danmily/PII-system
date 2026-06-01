# D4 - Evaluation Report

## Methodology and Dataset Description

Evaluation covered OPF span detection, Qwen 9B hard-negative span-head classification, and historical end-to-end wrapper comparisons.

Historical OPF-format data:

| Split | Records | PII spans | Empty-span hard negatives |
|---|---:|---:|---:|
| Train | 81,298 | 109,877 | 64,387 |
| Dev | 10,034 | 13,412 | 7,977 |
| Test | 9,659 | 13,513 | 7,557 |

Validation reported 0 offset mismatches and 0 labels outside the label space.

## Quantitative Results

### OPF Span Detection

| Split | Records | PII spans | Detection precision | Detection recall | Detection F1 | Span precision | Span recall | Span F1 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Dev | 10,034 | 13,412 | 0.9631 | 0.9817 | 0.9724 | 0.9437 | 0.9782 | 0.9606 |
| Test | 9,659 | 13,513 | 0.9745 | 0.9842 | 0.9793 | 0.9675 | 0.9775 | 0.9725 |

### Qwen 9B Hard-Negative Span-Head

| Split | Span examples | Micro F1 | Macro F1 | Weighted F1 | Top-1 acc. | Top-3 acc. | NLL |
|---|---:|---:|---:|---:|---:|---:|---:|
| Train | 113,354 | 0.9864 | 0.9744 | 0.9860 | 0.9864 | 0.9995 | 0.0733 |
| Dev | 13,850 | 0.9863 | 0.9742 | 0.9860 | 0.9863 | 0.9999 | 0.0853 |
| Test | 13,588 | 0.9875 | 0.9755 | 0.9872 | 0.9875 | 0.9998 | 0.0771 |

Selected head result: best epoch 11, best dev NLL 0.084690, temperature 1.004767, test top-1 accuracy 0.987489, test top-3 accuracy 0.999779, test NLL 0.077113.

### Historical End-to-End Wrapper Comparisons

| Route / report | Exact precision | Exact recall | Exact F1 | Overlap precision | Overlap recall | Overlap F1 | Type accuracy on overlap |
|---|---:|---:|---:|---:|---:|---:|---:|
| OPF-only wrapper baseline | 0.7249 | 0.7715 | 0.7475 | 0.8581 | 0.9081 | 0.8824 | - |
| 9B hybrid legacy / causal_lm ablation | 0.7315 | 0.8807 | 0.7992 | 0.8149 | 0.9756 | 0.8880 | 0.9674 |
| 4B calibrated + OPF bias ablation | 0.7395 | 0.8047 | 0.7707 | 0.8713 | 0.9428 | 0.9056 | 0.9584 |

## Robustness and Edge-Case Analysis

Covered edge cases include ambiguous numeric identifiers, PII-like strings in non-PII contexts, context-required categories, overlapping spans, PDF/image text extraction, and low-confidence outputs routed to `REVIEW`.

Known weak areas include ambiguous numeric/contextual fields, incomplete boundaries, OCR/transcription errors, and low-frequency labels.

## Operational Characteristics

The service returns `metadata.latency_ms` in every API response. Latency depends on GPU type, dtype, input length, candidate span count, and whether visual transcription (Qwen-VL) is used.

Measured on AI TOP (GIGABYTE AI TOP Supercomputer):

| Input type | Approx. input length | Measured latency_ms | Notes |
|---|---|---|---|
| Short text (1 sentence) | ~60 chars | TODO | Text-only, no file extraction |
| Medium text (1 paragraph) | ~500 chars | TODO | Text-only |
| PDF (text layer) | ~1000 chars | TODO | `pdftotext` extraction |
| Image / scanned PDF | ~500 chars | TODO | Qwen-VL transcription + detection |

To collect measurements, run sample requests and record `metadata.latency_ms` from the response:

```bash
curl -s -X POST http://127.0.0.1:8090/api/redact \
  -H "Content-Type: application/json" \
  -d '{"text":"Please contact Alice Nguyen at alice.nguyen@example.edu.au."}' \
  | python3 -c "import sys,json; d=json.load(sys.stdin); print('latency_ms:', d['metadata']['latency_ms'])"
```

TODO: Fill in the table with measured values on AI TOP before final submission.

## Confirmation Against Success Criteria

| Success criterion | Status | Evidence |
|---|---|---|
| Detects 80 AU PII types | Met | Label space committed; test top-1 acc 0.9875 |
| Structured JSON output with span offsets | Met | `API.md` schema; response includes `spans[].start/end/type/confidence/decision` |
| Three-way decision: REDACT / REVIEW / IGNORE | Met | Policy layer in `pii-redaction-service/configs/policies/` |
| File upload support (text, PDF, image) | Met | `POST /api/redact-file`; tested in unit tests |
| Privacy-safe: prefer review over silent ignore | Met | `_safety_first_decision` logic in policy layer |
| Lightweight tests pass without large models | Met | `pytest -q pii-redaction-service/tests` |
| Live demo runs on AI TOP | TODO | Pending hardware demo with supervisor |
| Supervisor sign-off | TODO | Pending |

TODO: Update status column after live demo and supervisor review.
