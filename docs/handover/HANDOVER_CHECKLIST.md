# CS45 Handover Checklist Status

Use this file during the final tutor/supervisor review. Mark completed items with `x` only when evidence is committed or recorded.

## D1 - Trained Model

- [x] Model artefacts and how to load them documented
- [x] Architecture and configuration documented
- [ ] Size and resource footprint measured on final hardware — TODO: run `du -sh` and `nvidia-smi` on AI TOP and update `D1_trained_model.md`
- [x] Training data summary documented
- [x] Dataset preparation steps documented at high level
- [x] Finetuning steps documented at high level
- [x] Intended use and known limitations documented
- [x] Licence confirmed — internal university project, not publicly licensed; upstream OPF (MIT) and Qwen (Qwen License) noted in `D1_trained_model.md`

## D2 - Inference Wrapper

- [x] API surface and versioning documented
- [x] Input and output schema documented
- [x] Industry-standard API documentation available through FastAPI/OpenAPI (`/docs`) and `API.md`
- [x] Example usage documented
- [x] Error handling and failure modes documented

## D3 - Reproducible Pipeline

- [x] Data generation and labelling documented at high level
- [x] Training procedure documented at high level
- [x] Evaluation procedure documented
- [x] Environment specification documented
- [x] End-to-end reproduction instructions documented in `REPRODUCTION_GUIDE.md`
- [ ] Final artifact storage locations recorded — TODO: confirm exact absolute paths on AI TOP and update `D6_repository_handover.md`
- [ ] Final evaluation command confirmed — lightweight test command committed; full eval command TODO

## D4 - Evaluation Report

- [x] Methodology and dataset description documented
- [x] Quantitative results documented
- [x] Robustness and edge-case analysis documented
- [ ] Final operational latency measured on AI TOP — TODO: run sample requests and fill in `D4_evaluation_report.md` latency table
- [ ] Success criteria confirmed with tutor/supervisor — table drafted in `D4_evaluation_report.md`; pending supervisor sign-off

## D5 - Final Report

- [x] Problem framing and taxonomy documented
- [x] Dataset construction documented
- [x] Architecture and approach documented
- [x] Results summary documented
- [x] Failure modes documented
- [x] Limitations and future work documented

## D6 - Code Repository

- [ ] Repo URL shared with AI Hub access confirmed — URLs recorded in `D6_repository_handover.md`; TODO: verify supervisor/tutor have access
- [x] README onboarding available
- [x] D1-D5 stored in repo under `docs/handover/`
- [ ] Environment export from final machine committed — TODO: run `pip freeze` or `conda env export` on AI TOP
- [x] Configs and parameters committed
- [ ] Dataset location or regeneration command recorded — TODO: confirm absolute paths on AI TOP
- [x] Evaluation runnable with a single command — `PYTHONPATH=$PWD/pii-redaction-service:$PWD/opf-runtime pytest -q pii-redaction-service/tests`
- [ ] Final submission commit tagged — TODO: run `git tag final-submission && git push origin main --tags` after slides are committed
- [ ] Secret scan run and recorded — TODO: run `gitleaks detect --source .` and record result in `D6_repository_handover.md`
- [ ] Reproduction smoke test result recorded — TODO: run on AI TOP and fill in `D6_repository_handover.md`

## Hardware Handover

- [ ] Hardware returned intact — to be confirmed on handover day
- [ ] Device powers on and runs — to be confirmed on handover day
- [ ] Live demo runs successfully — to be confirmed in front of supervisor
- [ ] Supervisor signed off — to be confirmed

## Common Items

- [ ] Final demo slide deck committed — TODO: add `docs/final_demo_slides.pdf` and commit (file exists, not yet committed)
- [ ] Team contact details completed — partial: names and SIDs committed; TODO: fill in UniKeys and emails in `team_contacts.md`
- [x] Outstanding bugs and known issues listed in `known_issues.md`
- [x] Spec changes recorded at high level in `common_items.md`
