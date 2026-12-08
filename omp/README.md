# omp — AI context setup for the omp harness

Read this file when the user asks you to set up, migrate, or audit a project's AI context under omp. Per-project status and next steps: [`rollout.md`](rollout.md). Design, recipes, and budgets: [`omp-playbook.md`](omp-playbook.md). The harness-neutral memory model: [`../AI_CONTEXT_PLAYBOOK.md`](../AI_CONTEXT_PLAYBOOK.md).

## The split

**Global process lives in the system prompt. Project facts live in `AGENTS.md`. Routing lives in `.ai_context/INDEX.md`. Procedures live in `skills/`. Enforcement lives in hooks.** Each rule has exactly one owner; never copy a rule across layers.

| File here | Becomes | Loaded |
| --- | --- | --- |
| `omp-system.md` | `~/.omp/agent/SYSTEM_TEMPLATE.md` (symlink), identical for every project | every request, main session and subagents |
| `agents.md` | `<project>/AGENTS.md`, filled per project | main session only; subagents do not inherit it |
| `omp-playbook.md` | nothing; human and setup-agent reference | never auto-loaded |
| `reference/omp-default-system.md` | nothing; the bundled omp prompt the template was derived from | diff after omp upgrades |

| The rule is… | Put it in |
| --- | --- |
| Process, safety, tool use, green loop, session budget, untrusted text, parallel protocol | `omp-system.md` |
| A fact about this product: architecture, invariants, gate command, hotspots, key paths, exceptions | `AGENTS.md` |
| Where to look next, current work (`NEXT`) | `.ai_context/INDEX.md` |
| A procedure only some tasks need | `skills/<name>/SKILL.md` |
| A rule agents keep violating | a hook |

## 1. Deploy the system prompt (once per machine)

```bash
ln -sfn ~/vs/AI_CONTEXT_PLAYBOOK/omp/omp-system.md ~/.omp/agent/SYSTEM_TEMPLATE.md
```

- Use `SYSTEM_TEMPLATE.md` or `--system-prompt-template`. `SYSTEM.md` / `--system-prompt` do not compile `{{...}}` and silently drop skills, tools, and internal URLs.
- A same-scope `SYSTEM.md` beats `SYSTEM_TEMPLATE.md`; a project `.omp/SYSTEM*.md` overrides the user-level file.
- omp reads the template at launch; restart sessions after edits.
- The prompt is generic: in repos without `.ai_context/` it works from `AGENTS.md` and source, and never invents context. A per-profile deploy (`~/.omp/profiles/<name>/agent/SYSTEM_TEMPLATE.md`, `omp --profile <name>`) is only needed if some repos must run on the stock prompt.

## 2. Make every harness load the project contract

Every project with an `AGENTS.md` gets both of these, and nothing else:

```bash
printf '@AGENTS.md\n' > CLAUDE.md
mkdir -p .omp && ln -sfn ../AGENTS.md .omp/AGENTS.md
```

Why, per root layout (omp measured on 19.4.9; Claude Code from [its docs](https://code.claude.com/docs/en/memory.md#agents-md), since a `CLAUDE.md` makes it read `CLAUDE.md` only):

| Root layout | omp injects | Claude Code reads |
| --- | --- | --- |
| `AGENTS.md` only | `AGENTS.md` | `AGENTS.md` (v2.1.277+ only) |
| `CLAUDE.md` = `Follow AGENTS.md.` | **only the pointer line** | **only the pointer line** |
| `CLAUDE.md` = `@AGENTS.md` | `AGENTS.md`, expanded as an import | `AGENTS.md`, via the import |
| `CLAUDE.md` → `AGENTS.md` symlink | `AGENTS.md` | undocumented; breaks on Windows checkouts |
| `.omp/AGENTS.md` → `../AGENTS.md` | `AGENTS.md`, native provider wins; `CLAUDE.md` is not also injected | not applicable |

`@AGENTS.md` alone works in both harnesses; the adapter makes omp independent of what `CLAUDE.md` says. If a repo gitignores `.omp/`, the adapter stays local and clones rely on the import.

Enforce it in the gate, not prose (SisuPrEditor `scripts/gate.sh` is the pattern):

```bash
[ "$(cat CLAUDE.md 2>/dev/null)" = "@AGENTS.md" ] || { echo "CLAUDE.md must be exactly: @AGENTS.md"; fail=1; }
[ "$(readlink .omp/AGENTS.md 2>/dev/null)" = "../AGENTS.md" ] || { echo ".omp/AGENTS.md must link to ../AGENTS.md"; fail=1; }
```

When changing the pointer rule, first `rg -n 'Follow AGENTS\.md'` across scripts and hooks: an older gate that enforces the prose pointer goes red the moment `CLAUDE.md` is fixed.

Verify from the project root without tools. The reply must equal the last non-empty line of `AGENTS.md` (`grep -v '^\s*$' AGENTS.md | tail -1`):

```bash
omp -p 'Do not use tools. Quote verbatim the LAST non-empty line of the project AGENTS.md instructions injected in your context. Output only that line, or NONE.' \
  --no-session --no-extensions --no-skills --no-tools \
  --model deepseek/deepseek-v4-flash --max-time 90 --max-cost 0.05
```

For Claude Code, run the same prompt with `claude -p '<prompt>' --model haiku --tools ""`.

## 3. Fill or slim `AGENTS.md`

- **New project:** copy `agents.md` to `<project>/AGENTS.md`, replace every `<...>`, delete conditional sections that are false.
- **Existing fat contract:** delete what `omp-system.md` already owns (session budget, tiers, self-heal, generic green loop, untrusted text, parallel protocol, generic git/secret/generated/log rules, skill catalogs, any second work-loop section). Keep the product paragraph, architecture, hard invariants, gate command and evidence, hotspots, key paths, and explicit exceptions. Move procedures to skills.
- Target 60–100 lines; 120–150 when product invariants are substantial. Never delete product facts to hit a number.
- Under Gate, add a `Docs:` line naming the project's human docs (READMEs, install/user/developer/ops guides). The system prompt makes keeping them current part of done for every issue; the line tells agents which files that means here.
- `AGENTS.md`, `skills/`, the gate, and hooks are governance: propose the diff, get the user's approval, then write it.

## 4. Add the router, procedures, gate, and hooks (only what the project needs)

- `.ai_context/INDEX.md` (50–80 lines): `NEXT` (≤6 lines), Read-Next table, product paragraph, stack, layout, owners.
- `.ai_context/risks.md`: open cascades and do-not-touch only; delete resolved rows.
- `skills/task-lifecycle/SKILL.md` and `skills/verification-before-completion/SKILL.md`; add others only on need.
- One gate script that runs lint, tests, build, and required live checks and writes a receipt only on full green.
- Hooks for rules that keep failing: generated files, governance edits, secret reads, git sweeps, commits without a receipt, stopping while red. Reusable starting point, copied as-is between repos: SisuMacDroid's `scripts/secret_scan.py` + `scripts/test_secret_scan.py` (secrets, credential files, hidden unicode; `--staged` for hooks), `scripts/source-hash.sh`, and `.githooks/pre-commit` (staged secret scan on every commit; code changes need a fresh green receipt). The gate runs the scan, requires `git config core.hooksPath .githooks`, and writes the receipt only on green.

Research, firmware, and small repos skip `.ai_context/` unless the context outgrows one file. Pick the recipe by project type: [`omp-playbook.md` §4](omp-playbook.md#4-setup-recipes).

## 5. Accept

A project is migrated when all of these hold, with evidence:

1. The §2 probe shows `AGENTS.md` content in the prompt.
2. A fresh session reads `INDEX.md` (when present) and knows where to go.
3. The gate fails red and passes green.
4. One real task goes claim → gate → commit (touched files only) → close.

Then update its row in [`rollout.md`](rollout.md) and move to the next project.

## Never

- Paste the playbook into the system prompt, or global rules into `AGENTS.md`.
- Deploy the template as `SYSTEM.md`.
- Use prose pointers such as `Follow AGENTS.md.` in `CLAUDE.md`: neither omp nor Claude Code loads the contract from them.
- Edit `AGENTS.md`, skills, the gate, or hooks without human approval.
- Open credential or key folders (for example `~/vs/SisuMate Keys`) while surveying projects.
- Claim green from a typed "tests pass" instead of gate output.
