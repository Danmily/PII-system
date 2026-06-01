# Known Issues and Limitations

## Large Artifacts Not in Git

Large model checkpoints, Qwen backbone files, generated datasets, and training outputs are ignored by `.gitignore`. They must be handed over through approved storage or the AI TOP machine.

TODO: Record final storage location and checksums for each required artifact.

## Full Training Reproduction Is Expensive

The final repo can reproduce the service runtime once artifacts are available. Full training reproduction requires archived branch code, training datasets, Qwen backbone access, and GPU resources.

## Authentication Not Enforced by Wrapper

The API wrapper currently does not enforce authentication in code. If deployed outside a trusted local/demo environment, use an API gateway, reverse proxy, VPN, or identity-aware proxy.

## Ambiguous PII Requires Review

Some PII categories are context-dependent. The policy intentionally routes uncertain cases to `REVIEW`.

## OCR and Image/PDF Inputs Depend on Text Extraction

Scanned PDFs and image uploads depend on visual text transcription quality and local Qwen-VL/image dependencies.

## Metrics From Historical Reports

Final metrics in `README.md` are from historical reports preserved on `legacy-models-archive`. Confirm with the tutor whether a fresh final evaluation run is required.

## Windows vs Linux Commands

The deployment scripts are primarily Linux-style. Windows users may need PowerShell equivalents or WSL.
