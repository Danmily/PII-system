# D5 - Final Report

## Problem Framing and Taxonomy

The project addresses Australian PII detection and redaction. The system identifies spans containing personal or sensitive information, classifies their type, and produces structured redaction output for downstream review or masking.

The taxonomy covers identity, contact details, government identifiers, education records, medical information, employment information, financial information, tracking/monitoring identifiers, and sensitive demographic attributes.

## Dataset Construction

Dataset construction combined labelled PII spans, hard negatives, surface-form rules, context triggers, and validation checks. The project used OPF-format sequence-labelling data and Qwen span-classification examples.

## Architecture and Approach

The final approach is:

1. OPF detects candidate PII spans with high recall.
2. Qwen 3.5 9B hidden states are used by a trained span-head classifier.
3. Policy and post-processing convert model scores into operational decisions.
4. FastAPI wrapper returns stable JSON and deterministic redacted text.

Decision states:

| Decision | Meaning |
|---|---|
| `REDACT` | High confidence, redact automatically |
| `REVIEW` | Likely or risky PII, route to human review |
| `IGNORE` | Confidently non-PII or insufficient evidence |

## Results Summary

OPF test span F1 reached 0.9725. Qwen 9B hard-negative span-head test top-1 accuracy reached 0.9875 and top-3 accuracy reached 0.9998 after calibration.

## Failure Modes

Failure modes include ambiguous numeric strings, context-dependent labels, OCR/transcription errors, overlapping spans, low-frequency labels, and increased human review workload from conservative review routing.

## Limitations and Future Work

Limitations: large artifacts are outside Git, full training reproduction needs archived data/code and GPU resources, the wrapper does not enforce authentication, and the service is not a legal compliance guarantee.

Future work: package a smaller self-contained demo model, add a single-command evaluation fixture, add artifact checksums, deepen per-label error analysis, and add production authentication and audit-safe logging.
