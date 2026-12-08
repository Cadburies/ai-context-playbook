# The omp AI Context Playbook

> One global process prompt. One factual project contract. One router. Procedures on demand. Enforcement in hooks.

This is the omp-specific version of `../AI_CONTEXT_PLAYBOOK.md`. The original explains the memory model, the bootstrap prompt, and the maintenance prompt. This file explains the split that omp enables and how to apply it per project.

## 1. Why the split

The original playbook put every rule in `AGENTS.md`. That works, but every project pays for the generic rules, and each copy drifts.

omp always loads a system prompt and injects `AGENTS.md` into the main session. Use that:

- `omp-system.md` — process, safety, omp tool mechanics. Identical for every project.
- `AGENTS.md` — product facts, the gate command, hotspots, key paths, exceptions. Different per project.

This is not "two contracts." It is **one owner per rule**:

| Rule kind | Owner |
| --- | --- |
| Must never be skipped, same in every repo | `omp-system.md` |
| A fact about this product or this gate | `AGENTS.md` |
| Where to look next, current work | `.ai_context/INDEX.md` |
| A procedure that only some tasks need | `skills/<name>/SKILL.md` |
| A rule agents keep violating | a hook |

Do not copy a rule across layers. Link to its owner. If a rule appears in two layers, one of them is wrong.

## 2. The layers

| Layer | File | Owns | Loaded |
| --- | --- | --- | --- |
| Global process | `omp-system.md` (deployed as `SYSTEM_TEMPLATE.md`) | session budget, tiers, self-heal, history/backlog, green loop, untrusted text, parallel protocol, git/secrets/generated-file/logging rules, omp tool policy | every request |
| Project contract | `AGENTS.md` | product intent, architecture, hard invariants, gate command, hotspots, key paths, explicit exceptions | every main session; subagents do not inherit it. `CLAUDE.md` is exactly `@AGENTS.md`; `.omp/AGENTS.md` → `../AGENTS.md` (README §2) |
| Router | `.ai_context/INDEX.md` | `NEXT`, Read-Next table, app paragraph, stack, layout, owners | first read of the session |
| Procedures | `skills/<name>/SKILL.md` | task lifecycle, test-first, debugging, verification, review, device evidence, security audit | on demand, when the description matches |
| Enforcement | hooks | generated files, governance edits, secret reads, git sweeps, unverified commits, ending while red | pre-tool / stop |
| Human spec | this file, `../AI_CONTEXT_PLAYBOOK.md` | rationale, bootstrap, migration, budgets | never auto-loaded |

### 2.1 Portability

This setup is omp-first. Claude Code, Cursor, and other harnesses do not load `omp-system.md`. If they must work in the same repo, either use omp for that work, or keep a portable copy of the process rules and point `AGENTS.md` at it. Accept that copy as a second owner. Do not leave the thin `AGENTS.md` as the only contract for a harness that never sees the system prompt.

## 3. What goes where

| Content | Goes to | Notes |
| --- | --- | --- |
| Session budget, tiers, self-heal | `omp-system.md` | Same for every project |
| Green loop, including "docs are part of done" | `omp-system.md` | Project supplies only the gate command, receipt path, evidence, and its doc list |
| Untrusted text | `omp-system.md` | Same for every project |
| Parallel claim protocol | `omp-system.md` | Project supplies hotspots, bad pairs, and the claim label |
| Git, secrets, generated files, logging | `omp-system.md` | Project supplies paths and APIs |
| Product intent, architecture | `AGENTS.md` | Non-derivable facts only |
| Hard invariants | `AGENTS.md` | What must not be reversed |
| Gate command, receipt, evidence, doc list | `AGENTS.md` | One command, plus what the gate cannot cover, plus the human docs every change must keep current |
| Hotspots, bad pairs | `AGENTS.md` | Single-owner paths and unsafe pairs |
| Key paths | `AGENTS.md` | Pointers, not inventories |
| `NEXT`, Read-Next | `.ai_context/INDEX.md` | Keep `NEXT` at six lines or fewer |
| Procedures | `skills/` | Never in the contract |
| Rules that keep failing | hooks | A warning is not a hook |

## 4. Setup recipes

### 4.1 New app

1. Deploy `omp-system.md` once (see §5).
2. Copy `agents.md` to the project root as `AGENTS.md`; fill product, invariants, gate, hotspots, and key paths. Delete unused conditional sections.
3. Create `.ai_context/INDEX.md` (50–80 lines) and `.ai_context/risks.md` (open items only).
4. Add two skills: `task-lifecycle` and `verification-before-completion`. Add `test-first`, `systematic-debugging`, `data-layer-cascade`, `device-evidence`, `security-audit`, `unslop` only when the project needs them.
5. Create one gate script. It runs lint, tests, the build, and the required live checks, and writes a receipt only on full green.
6. Add a pre-tool hook and a stop hook where the harness supports them. If it cannot block stop, say so in `AGENTS.md`; do not call setup done.
7. Acceptance: a new session reads `INDEX` and knows where to go; a red gate blocks; a commit without a fresh receipt is denied; a stop with unverified edits is sent back.

### 4.2 Existing app with a fat contract

1. Measure `AGENTS.md` and each skill.
2. Delete the generic sections now owned by `omp-system.md`: session budget, tiers, self-heal, green-loop boilerplate, untrusted text, parallel protocol, generic git/secrets/generated/log rules, generic log verdicts.
3. Keep the product paragraph, architecture, product invariants, gate command and evidence, hotspots, key paths, and explicit exceptions.
4. Move any remaining procedure to a skill.
5. Set `CLAUDE.md` to exactly `@AGENTS.md` and add `.omp/AGENTS.md` → `../AGENTS.md` (README §2). A prose pointer such as `Follow AGENTS.md.` loads nothing in omp or Claude Code.
6. Run the context probe from README §2 and confirm `AGENTS.md` content is injected.
7. Run one real task through claim → gate → close before rolling to other projects.
8. Target 60–100 lines for a thin contract. Complex projects with many product invariants may stay at 120–150; move warm facts to `.ai_context/` or procedures to skills rather than delete product facts to hit a number.

### 4.3 Research, firmware, or other non-product repo

The global prompt applies, but `.ai_context/` is not required and must not be invented.

- `AGENTS.md`: scope, sources and data, commands, do-not-touch paths, output contract.
- Gate: the existing test/build command, or an explicit line saying `No automated gate; verification is <command or manual check>.`
- No tracker claim protocol unless more than one agent edits the tree.
- No product invariants if there is no product; keep the hard safety and data rules.

### 4.4 Shared tree with multiple agents

- Claim before code with real `Touches` paths and `Depends on`.
- No two claims share a path or a single-owner hotspot.
- Name bad pairs in `AGENTS.md`; name the claim label.
- One commit per issue; stage only the files that issue touched.
- Never `git add -A/-u/.`, force-push, or `reset --hard`.
- If two agents must edit the same tree, use one worktree per issue.
- The coordinator runs the gate once after integration; subagents do not run it.

### 4.5 Mobile or device app

- The gate proves compile, lint, and tests. It does not prove device behavior.
- A visible change needs device evidence on every platform the app ships, tied to the commit.
- A screenshot alone is not proof for state; use the device checklist in the verification skill.
- Simulator-only evidence is not device evidence. Say so when no device is attached.

### 4.6 Backend or service

- Deploy and a health check are part of green when the change ships to a runtime.
- A green local suite with the live check skipped is not green.
- Secrets come from the environment or the secret store; never open credential files.
- The closing rule names whether the agent deploys or a human does.

### 4.7 Hardware or firmware

- Safety limits and hardware roles are hard invariants in `AGENTS.md`.
- A production OTA or a signing-key read is human-gated.
- Shadow mode and bench configuration are explicit project rules.
- The gate includes the compiler/config check; device evidence is separate.

### 4.8 Monorepo

- `INDEX.md` routes by package or app.
- One task loads one package's context and source; do not load sibling packages by default.
- Hotspots are the shared wiring, schema, router, and generated barrels.
- The gate may be per package; name the exact command.

### 4.9 Legacy repo with no gate

- Create a minimal gate if the project is active.
- If you cannot, write the exact verification command in `AGENTS.md` and say what it does not cover.
- Never call a typed "tests pass" green. Paste the command and the result.
- Do not invent `.ai_context/`; add the router only when the repo's context grows past one file.

## 5. Deploy

All omp sessions (current deployment on this machine):

```bash
ln -sfn ~/vs/AI_CONTEXT_PLAYBOOK/omp/omp-system.md ~/.omp/agent/SYSTEM_TEMPLATE.md
```

Per run, or for testing an edit before deploying:

```bash
omp --system-prompt-template ~/vs/AI_CONTEXT_PLAYBOOK/omp/omp-system.md
```

Only some repos (named profile):

```bash
mkdir -p ~/.omp/profiles/<name>/agent
ln -sfn ~/vs/AI_CONTEXT_PLAYBOOK/omp/omp-system.md ~/.omp/profiles/<name>/agent/SYSTEM_TEMPLATE.md
omp --profile <name>
```

Caveats:

- Deploy as `SYSTEM_TEMPLATE.md` or `--system-prompt-template`. `SYSTEM.md` / `--system-prompt` do not compile `{{...}}`.
- A same-scope `SYSTEM.md` beats `SYSTEM_TEMPLATE.md`. A project `.omp/SYSTEM*.md` overrides the user-level file.
- omp reads the template once at launch. Restart after edits.
- `AGENTS.md` is injected for the main session. Task subagents drop it, so their assignment must carry the project facts.
- **A root `CLAUDE.md` shadows root `AGENTS.md`** (one context file per directory depth). Measured on omp 19.4.9: a bare `Follow AGENTS.md.` pointer injects only that line; `@AGENTS.md` is expanded as an import; `.omp/AGENTS.md` → `../AGENTS.md` wins as the native provider and `CLAUDE.md` is not also injected. Every project therefore uses `@AGENTS.md` plus the adapter (README §2).
- `reference/omp-default-system.md` is the bundled prompt this file was derived from. Diff against it after an omp upgrade. The bundled prompt is compressed inside the omp binary, so refresh the reference from the omp source release, not from the executable.

## 6. Audit an existing AGENTS.md

Delete these blocks when they match the global default:

- Session budget, context tiers, self-heal, history/backlog policy.
- The generic green loop; keep only the gate command, receipt, and project evidence.
- Untrusted-text rules.
- The parallel claim protocol; keep only hotspots, bad pairs, and the claim label.
- Generic git, secret, generated-file, and logging rules; keep only project paths and APIs.
- A skill catalog longer than a pointer; the skill description is the trigger.
- A second work-loop section appended after the product contract. Merge its project facts (scripts, close conditions, hotspots, exceptions) into the contract; delete only its generic process.

Keep:

- One product paragraph, architecture decisions, hard invariants.
- The one gate command and what it does not cover, plus the `Docs:` list of human docs every change keeps current.
- Hotspots, bad pairs, claim label.
- Key paths.
- Explicit exceptions where this repo differs from the global default.
- The closing rule if it is not the global default.

Before cutting, find what cites the contract: `rg -n 'AGENTS\.md' --glob '!AGENTS.md' --glob '!**/archive/**'`. Scripts, hooks, skills, and docs often cite sections by name (`§Parallel agents`) or rules by number (`rule 12`). Keep those headings and numbers; shrink a generic numbered rule to a one-line pointer to its owner rather than renumbering. A procedure section that skills cite is moved to a skill only together with every citing file.

Do not edit the `AGENTS.md` of a third-party checkout (a clone of someone else's project); it belongs upstream.

Typical savings when cutting existing contracts were 550–2,500 tokens per session (DeepSeek tokenizer, `omp toks`). Product facts stay; moving a procedure to a skill changes when it loads, not the total. Per-project numbers and next steps live in [`rollout.md`](rollout.md).

## 7. Budgets

| File | Target |
| --- | --- |
| `omp-system.md` | 150–180 lines |
| `AGENTS.md` | 60–100 lines; 120–150 when product invariants are substantial |
| `.ai_context/INDEX.md` | 50–80 lines |
| `.ai_context/risks.md` | 80–120 lines, open items only |
| Each `SKILL.md` | under ~120 lines |
| Session load, typical task | INDEX + 1 warm file + relevant source |

## 8. Anti-patterns

| Anti-pattern | Do instead |
| --- | --- |
| Copying the global rules into every `AGENTS.md` | Link to the system prompt; keep project facts |
| Pasting the playbook into the system prompt | Extract the runtime invariants; leave the bootstrap guide human-facing |
| Deploying `omp-system.md` as `SYSTEM.md` | Use `SYSTEM_TEMPLATE.md` or `--system-prompt-template` |
| A second work-loop section in `AGENTS.md` | Delete it; the system prompt owns the loop |
| Listing every skill in `AGENTS.md` | A one-line pointer; descriptions trigger loading |
| A changelog as working memory | `NEXT` + git + tracker |
| "Tests pass" with no receipt | Paste the gate output |
| An agent editing `AGENTS.md`, skills, or hooks | Human gate |
| Hand-editing generated files | Edit the source or generator |
| `git add -A`, force-push, `reset --hard` | Scoped staging, rebase, one commit per issue |
| A stop-hook warning | A blocking stop hook, or a written limitation |
| Keeping resolved risks | Delete the row |
| A source mirror in `.ai_context/` | A path pointer |

## 9. Maintenance

- Diff `omp-system.md` against `reference/omp-default-system.md` after every omp upgrade. New tool names, template fields, or safety sections may need to be carried over.
- Keep the template live: `{{toolInventory}}`, `{{toolCommandDocs}}`, `{{skills}}`, `{{rules}}`, `{{alwaysApplyRules}}`, `{{internalUrls}}`, and the `subagent` branch. Dropping one silently removes that section.
- Add a rule to the system prompt only when it must hold in every project. Project-specific rules go to `AGENTS.md`; procedures go to skills; repeated violations go to hooks.
- Keep the playbook human-facing. Agents read the system prompt, `AGENTS.md`, `INDEX.md`, and skills, not this file.

## 10. Verification

Validate the template before deploying:

```bash
omp -p "Reply with exactly: TEMPLATE_OK" \
  --system-prompt-template ~/vs/AI_CONTEXT_PLAYBOOK/omp/omp-system.md \
  --no-session --no-extensions --no-skills --no-rules --no-context-files \
  --model deepseek/deepseek-v4-flash --max-time 45 --max-cost 0.05
```

Then check context loading and one real project task:

1. Run the context probe from `README.md` §2 in the project; `AGENTS.md` content must be injected.
2. Confirm the rendered prompt contains the tool inventory, skills, and internal URLs.
3. Confirm the gate fails red and passes green.
4. Confirm a commit without a fresh receipt is denied.
5. Confirm a stop with unverified edits is blocked, or that `AGENTS.md` states the harness limitation.
