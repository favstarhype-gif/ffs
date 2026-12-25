---
name: ffs-rang
description: Work inside RANG (ffs), the open design-system Agent Skills repository containing fds, hex, and ttkl. Use when editing design tokens, syncing base skills, adding skills, or running release checks.
license: MIT
---

# RANG (`ffs`)

Guidance for ChatGPT and compatible coding agents working in `favstarhype-gif/ffs` (default branch: `main`).

## Repository map

- `skills/fds/`: Base Forever Design System (`SKILL.md`, `tokens.json`, `components/`, `assets/`, `README.md`, `LICENSE`).
- `skills/hex/`: Sister skill for casting brand forks and checking contrast. `skills/hex/base/` is a generated copy of `skills/fds`.
- `skills/ttkl/`: Third bundled Agent Skill.
- `examples/tara/`: Generated example derived from `examples/tara/decisions.json`.
- `tools/`: `sync-base.sh`, `release.sh`, `new-skill.sh`, `credits.py`, `leakscan.py`, `pack.py`, `set-home.sh`.
- `dist/`: Packed skill archives (`fds.zip`, `hex.zip`, `ttkl.zip`).
- `AGENTS.md`, `docs/ADD-A-SKILL.md`, `docs/TWO-BUILDS.md`: Existing contributor and two-builds rules.

## Commands

```sh
python3 -m unittest discover -s tests     # run standard-library tests
sh tools/sync-base.sh                     # copy FDS into skills/hex/base and rebuild generated files
sh tools/release.sh                       # header checks, tests, leak scan, packing
sh tools/new-skill.sh <name>              # scaffold a new skill from template
python3 tools/credits.py                  # regenerate credits after editing credits.json
```

## Rules and guardrails

1. Read `AGENTS.md` and the target skill's `tokens.json` and `README.md` before changing design values. Never type a colour, font, or size from memory.
2. Never edit `skills/hex/base` by hand. Edit `skills/fds` and run `sh tools/sync-base.sh`.
3. Do not hand-edit generated files (`tokens.css`, `sampler.html`, or generated files under `examples/tara`).
4. Use Python 3 standard library only. Do not add third-party packages.
5. Scripts must never delete a user's files.
6. Every colour mentioned in prose must include its hex code.
7. Mark legal facts as read with a date, or label them as a lead. Never state law from memory.
8. No personal data, client names, or private links. Author credits belong only in `credits.json`.
9. Prose style: short sentences, no long dashes, no emojis, British spelling.

## Output expectations

- Report which skills or tools changed and whether `sync-base.sh` or `release.sh` was run.
- Confirm tests pass and no leak-scan issues or external font links were introduced.
