# Common Handover Items

## Reproducibility Principle

The repository is the single source of truth. Anything only in a personal drive, chat message, local shell history, or someone's memory is not considered handed over.

## Final Demo Slide Deck

The demo slide deck (PDF or PPTX) must be committed to the repository before the final tag.

Expected path:

```text
docs/final_demo_slides.pdf
```

To add and commit:

```bash
git add docs/final_demo_slides.pdf
git commit -m "Add final demo slide deck"
```

TODO: The slides file is currently not yet committed. Add the file to `docs/` and commit before applying the `final-submission` tag.

## Team Contact Details

See `docs/handover/team_contacts.md`.

## Outstanding Bugs and Known Issues

See `docs/handover/known_issues.md`.

## Spec Changes Recorded

Current known project-level change:

- The final `main` branch focuses on the deployable hybrid OPF + Qwen span-head route.
- Older model experiments, training routes, and ablations are preserved in `legacy-models-archive`.

TODO: Add any other major scope/spec changes.
