# Rollout — projects in `~/vs`

Working backlog for moving each project to the omp split. Procedure: [`README.md`](README.md). Delete a row when the project passes README §5; do not keep history here.

## Done everywhere

- **Loading.** Every project with a contract has `CLAUDE.md` = `@AGENTS.md` and `.omp/AGENTS.md` → `../AGENTS.md`. The README §2 probe returns each project's own last `AGENTS.md` line (omp 19.4.9). Poseidon gitignores `.omp/`, so its adapter is local only; clones rely on the import.
- **Slimming.** Generic process removed on 2026-12-08; section names and rule numbers that other files cite were kept (`omp-playbook.md` §6).

## Open

Every project with a contract: add the `Docs:` line under Gate (README §3) naming its human docs. The "docs are part of done" rule already applies through the system prompt; the line tells agents which files count.

Enforcement survey, 2026-12-08. "Hooks" are git hooks unless marked `claude`: `.claude/settings.json` hooks run under Claude Code; whether omp runs them is unverified.

| Project | Lines | Gate | Git hooks | Secret scan | Remaining |
| --- | ---: | --- | --- | --- | --- |
| SisuMate | 277 | `run_full_suite.sh` | none (claude: `_factory.py` pre-tool + stop) | `scan_release_secrets.sh` (in suite) | README §5 step 4; no git-level guard if a harness skips the claude hooks. Stale comment in `scripts/test20_admob_smoke.sh` cites `CLAUDE.md §7` (now `AGENTS.md §8`); fix with the next `scripts/` change |
| SisuMacDroid | 157 | `gate.sh` | none | none | Add a pre-commit hook (gate receipt + secret scan) — its contract says "no harness hook yet"; then README §5 step 4 |
| SisuPlayer | 146 | `gate.sh` | pre-commit (receipt) | none | Add a secret scan to the gate or hook; README §5 step 4 |
| SisuAssistant | 175 | `verify.sh` | pre-commit, commit-msg, pre-push (+ claude secret hook) | `scan_secrets.sh` | README §5 step 4 |
| Poseidon | 358 | `verify.sh` | pre-commit | `scan_secrets.sh` | README §5 step 4 |
| SisuPrEditor | 140 | `gate.sh` (secret + hidden-unicode scan; enforces `@AGENTS.md` and the adapter) | pre-push (auto-deploy on green) (+ claude) | `secret_scan.py` (in gate) | README §5 step 4 |
| SuperBoxS7Max | 81 | none | not a git repo | none | Device toolkit; no gate needed unless code grows. Not under version control |
| boating | 389 | none | not a git repo | none | Task brief (§4.3). Its links to `../CLAUDE.md`, `../environment.md`, `../rea-skills.md` and `../phone-apk/` point above the repo while `phone-apk/` sits inside it; owner to confirm. Not under version control |

Reference implementation: **SisuPrEditor** (140 lines, `.ai_context/`, skills, adapter). SuperBoxS7Max (81 lines) needed no cuts. `rea` is a checkout of `github.com/morluto/rea`; its `AGENTS.md` is upstream's and is not ours to edit.

## Projects without a contract

`AiModels`, `Alt Brackets`, `AltRegESP32-main`, `KiCAD-MCP-Server`, `PCBWay Marine Board v.1.00`, `REA-Prompts` (skills only), `boatchecks-master`, `moviesdocker`, `windy`.

Add an `AGENTS.md` only when agent work starts there: §4.3 for research or hardware repos, §4.9 when there is no gate. Then add the README §2 pointer and adapter. No `.ai_context/` unless the context outgrows one file.

## Never open

- `SisuMate Keys`: credential material. Release scripts use it; agents never read, list, or copy it.
- `_consolidation-backup-20261204`, `delete`: archives, not work.
