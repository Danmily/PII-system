# D2 - Inference Wrapper

## API Surface and Versioning

The deployable inference wrapper is the FastAPI service in `pii-redaction-service/`.

Primary documentation:

```text
API.md
pii-redaction-service/docs/api.md
pii-redaction-service/schemas/redaction-output-v1.schema.json
```

Current schema version: `redaction-output-v1`.
Current backend model version: `opf-hard-79-qwen9b-hn-spanhead-v1`.

## Input and Output Schema

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/health` | GET | Service status, backend, policy, schema version |
| `/api/examples` | GET | Demo examples |
| `/api/redact` | POST | Redact raw text input |
| `/api/redact-file` | POST | Redact uploaded file input |
| `/` | GET | Browser demo UI |
| `/docs` | GET | FastAPI OpenAPI documentation |

Text request:

```json
{"text":"Please contact Alice Nguyen at alice.nguyen@example.edu.au."}
```

Response includes `redacted_text`, `spans`, `metadata`, `warnings`, and `input_text`. See `API.md` for the full schema.

## Industry-Standard API Documentation

FastAPI OpenAPI docs are available at `http://127.0.0.1:8090/docs`. Written API documentation and JSON schema are committed in the repo.

## Example Usage

```bash
cd pii-redaction-service
./scripts/run_server.sh
curl -X POST http://127.0.0.1:8090/api/redact \
  -H "Content-Type: application/json" \
  -d '{"text":"Please contact Alice Nguyen at alice.nguyen@example.edu.au."}'
```

File upload:

```bash
curl -X POST http://127.0.0.1:8090/api/redact-file \
  -F "file=@/path/to/document.pdf"
```

## Error Handling and Failure Modes

Errors use FastAPI's standard JSON shape:

```json
{"detail":"Error message"}
```

| Status | Cause |
|---:|---|
| 400 | Missing input, empty upload, unsupported file type |
| 413 | Text or file exceeds configured size limits |
| 422 | File could not be read or no readable text was found |
| 500 | Server configuration, dependency, model, or extraction failure |
| 504 | External text extraction command timed out |

Operational risks: missing artifacts, incorrect environment paths, missing image/PDF dependencies, and unsafe logging of raw PII in production.
