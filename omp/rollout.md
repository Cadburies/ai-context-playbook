# Rollout — projects in `~/vs`

Working backlog for moving each project to the omp split. Procedure: [`README.md`](README.md). Delete a row when the project passes README §5; do not keep history here.

## Done everywhere

- **Loading.** Every project with a contract has `CLAUDE.md` = `@AGENTS.md` and `.omp/AGENTS.md` → `../AGENTS.md`. The README §2 probe returns each project's own last `AGENTS.md` line (omp 19.4.9). Poseidon gitignores `.omp/`, so its adapter is local only; clones rely on the import.
- **Slimming.** Generic process removed on 2026-12-08; section names and rule numbers that other files cite were kept (`omp-playbook.md` §6).

## Open

| Project | `AGENTS.md` lines | Remaining |
| --- | ---: | --- |
| SisuMate | 354 → 310 | Move `## How a task works` (§1–§8) into `skills/sisu-task/` together with every file that cites it: `skills/sisu-task`, `skills/schema-change`, `.ai_context/INDEX.md`, `scripts/run_full_suite.sh`. Then README §5 |
| SisuMacDroid | 201 → 157 | README §5 step 4: one real task through the gate |
| SisuPlayer | 195 → 146 | README §5 step 4 |
| SisuAssistant | 218 → 175 | README §5 step 4 |
| Poseidon | 374 → 358 | README §5 step 4. The rest is product scope and a task checklist |
| boating | 389, unchanged | Task brief (§4.3); no generic process to cut. Its links to `../CLAUDE.md`, `../environment.md`, `../rea-skills.md` and `../phone-apk/` point above the repo; `phone-apk/` exists inside it, so the paths likely need `./` — owner to confirm |

Reference implementation: **SisuPrEditor** (140 lines, `.ai_context/`, skills, adapter). SuperBoxS7Max (81 lines) needed no cuts. `rea` is a checkout of `github.com/morluto/rea`; its `AGENTS.md` is upstream's and is not ours to edit.

## Projects without a contract

`AiModels`, `Alt Brackets`, `AltRegESP32-main`, `KiCAD-MCP-Server`, `PCBWay Marine Board v.1.00`, `REA-Prompts` (skills only), `boatchecks-master`, `moviesdocker`, `windy`.

Add an `AGENTS.md` only when agent work starts there: §4.3 for research or hardware repos, §4.9 when there is no gate. Then add the README §2 pointer and adapter. No `.ai_context/` unless the context outgrows one file.

## Never open

- `SisuMate Keys`: credential material. Release scripts use it; agents never read, list, or copy it.
- `_consolidation-backup-20261204`, `delete`: archives, not work.
