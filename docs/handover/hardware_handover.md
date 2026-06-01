# Hardware Handover - GIGABYTE AI TOP Supercomputer

Project: CS45 PII Detection Distillation
Supervisor: siege, chan.jang@sydney.edu.au

## Checklist

| Item | Status | Evidence / Notes |
|---|---|---|
| Hardware returned intact | TODO | Confirm no damage and all components/cables present |
| Device powers on and runs | TODO | Record date/time and who checked |
| Live demo runs successfully | TODO | One CS45 student demos the service in front of supervisor |
| Supervisor signed off | TODO | Add signature/date or attach signed record |

## Demo Procedure

1. Power on the AI TOP machine.
2. Confirm model artifacts exist at configured paths.
3. Activate the Python/runtime environment.
4. Start the service with `pii-redaction-service/scripts/run_server.sh`.
5. Open `http://127.0.0.1:8090/` or `http://127.0.0.1:8090/docs`.
6. Run the sample text redaction request.
7. Show `redacted_text`, `spans`, `policy_id`, `schema_version`, and `latency_ms`.
8. Record result and supervisor acknowledgement.

## Artifact Locations on Hardware

```text
TODO: OPF checkpoint path:
TODO: Qwen span-head path:
TODO: Qwen backbone path:
TODO: repo checkout path:
TODO: environment path:
```

## Sign-Off

```text
Student demonstrator:
Date:
Supervisor name:
Supervisor signature / approval record:
Notes:
```
