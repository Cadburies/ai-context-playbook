# AGENTS.md — <Project>

<One paragraph: what this is, the primary user outcome, and whether it is one codebase or parts.>

Contract layers: process and safety come from the omp system prompt. This file owns product facts, the gate, hotspots, key paths, and explicit exceptions. `.ai_context/INDEX.md` is the router. `CLAUDE.md` contains exactly `@AGENTS.md`; `.omp/AGENTS.md` is a symlink to this file so omp's native provider loads it.

## Gate

- Command: `<./scripts/gate.sh>`
- Runs: `<lint, tests, build, live checks>`
- Receipt: `<.gate/receipt>`; docs-only: `<exempt | not exempt>`
- Project evidence: `<device/live/deploy checks the gate cannot cover>`
- Docs: `<README.md, INSTALLATION.md, docs/…, the user/developer guides>` stay current with every change (system prompt "Docs are part of done"). `<Checked by: gate step | review | owner>`
- Closing rule: `<agent commits and pushes on green | human commits>`

## Hard invariants

- <A product decision that must not be reversed.>
- <Layering: UI → service → data; who may call what.>
- <Generated files: edit the source or generator; name the generated path.>
- <Data safety: migrations, backups, no destructive operations; the install-base fact.>
- <Security and privacy: secrets, network, telemetry, logging.>

## Hotspots and parallel work

- Claim label: `<agent:name>`; claim before code with real `Touches` paths.
- Single-owner hotspots: `<paths>`.
- Bad pairs: `<task A ∥ task B>`.
- Tree policy: `<shared tree with scoped staging | one worktree per issue>`.

## Key paths

| Need | Open |
| --- | --- |
| Orientation, NEXT | `.ai_context/INDEX.md` |
| Open risks, do-not-touch | `.ai_context/risks.md` (matching row) |
| Gate | `<scripts/gate.sh>` |
| <Task type> | `<path or skill>` |

## Conditional rules

<!-- Keep only the sections that are true; delete the rest. -->

### Install base

- Data-preserving migrations required: `<yes | no>`. <If no: wipe acceptable, and why.>

### LLM features

- Every model-backed feature works with no network and no key; cloud is optional enrichment.

### Data cascade

- A schema, wire, or model-field change lands in the same change: source + migration + generated code + test + context + gate.

### Device evidence

- A user-visible change needs `<platforms>` evidence tied to the commit. A screenshot alone is not proof for state.

### Release

- Runbook: `<path>`. A human approves the run. Never open credential files.

## Project exceptions

- <Only where this repo deliberately differs from the global default. If none, delete this section.>
