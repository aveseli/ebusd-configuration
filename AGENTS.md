# Repository guidelines

## Documentation

- Start at the [Wolf eBUS documentation index](docs/wolf-anlage.md). See the [BWL‑1S register mappings](docs/wolf-bwl-1s.md) and [BM‑2/CWL findings](docs/wolf-bm2-cwl.md) for verified behavior, evidence, and open questions. Do not generalize those findings to other device variants without verification.

## Working rules

- This repository contains versioned eBUS configuration files. Identify the target daemon version, language directory, and device variant before editing. Check whether `latest` points to the affected path; do not copy changes across releases automatically.
- Keep CSV changes focused. Preserve column layout, delimiters, and file encoding. Do not mix formatting or naming cleanup with changes to addresses, message IDs, data types, units, polling, or write access.
- Treat definitions from related devices as references, not proof of compatibility. Document the evidence for new mappings and distinguish confirmed behavior from assumptions. Keep unverified definitions inactive unless explicitly approved.
- Check `git diff --check` and validate affected CSV files with a compatible `ebusd` parser. For behavior changes, compare configuration dumps before and after. Report checks you could not run.
- Prefer offline validation. Do not deploy, reload a live daemon, issue bus requests, or send device commands without explicit approval for that action.
- Do not commit credentials, private logs, raw captures, or deployment-specific details. Keep local changes intact and ask before pushing unless the push has already been authorized.
