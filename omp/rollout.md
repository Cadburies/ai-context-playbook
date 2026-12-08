# Rollout — projects in `~/vs`

Working backlog for moving each project to the omp split. Procedure: [`README.md`](README.md). Delete a row when the project passes README §5; do not keep history here.

## Loading: done

Every project below has `CLAUDE.md` = `@AGENTS.md` and `.omp/AGENTS.md` → `../AGENTS.md`. On 2026-12-08 (omp 19.4.9) the README §2 probe returned each project's last `AGENTS.md` line. Exception: Poseidon gitignores `.omp/`, so its adapter is local only and clones rely on the import. The `rea` project has no `CLAUDE.md` and loads `AGENTS.md` natively.

## Slimming: open

| Project | `AGENTS.md` lines | Next steps | Cut estimate (lines / tokens saved) |
| --- | ---: | --- | --- |
| SisuMacDroid | 201 | cut session budget, tiers, green loop (§4.2) | ~198 → 152 / ~620 (measured as MacAndroidFiler) |
| SisuPlayer | 195 | cut session budget, tiers, green loop, untrusted, parallel, logs, closing | 195 → 115 / 862 |
| Poseidon | 374 | delete the appended second contract at line 311+ | 374 → 310 / 1,802 |
| SisuAssistant | 218 | cut session budget, skills list, tiers, self-heal, parallel | 218 → 126 / 2,498 |
| SisuMate | 354 | move `## How a task works` to a skill; cut green loop | 354 → 216 / 2,508 |
| boating | 389 | audit per §6 | not measured |
| SuperBoxS7Max | 81 | firmware recipe §4.7; size already fine | — |
| rea | 137 | research recipe §4.3; no `.ai_context/` | — |

Reference implementation: **SisuPrEditor** (140 lines, `.ai_context/`, skills, adapter). Copy its layout.

## Projects without a contract

`AiModels`, `Alt Brackets`, `AltRegESP32-main`, `KiCAD-MCP-Server`, `PCBWay Marine Board v.1.00`, `REA-Prompts` (skills only), `boatchecks-master`, `moviesdocker`, `windy`.

Add an `AGENTS.md` only when agent work starts there: §4.3 for research or hardware repos, §4.9 when there is no gate. Then add the README §2 pointer and adapter. No `.ai_context/` unless the context outgrows one file.

## Never open

- `SisuMate Keys`: credential material. Release scripts use it; agents never read, list, or copy it.
- `_consolidation-backup-20261204`, `delete`: archives, not work.
