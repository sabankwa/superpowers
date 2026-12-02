---
name: writing-skills
description: Use when creating new skills, editing existing skills, or verifying skills work before deployment
---

# Writing Skills

**Core principle:** Writing skills applies Test-Driven Development to process documentation. If you have not watched an agent fail without the skill, you do not know if the skill teaches the right thing.

**REQUIRED BACKGROUND:** Understand `superpowers:test-driven-development` before authoring discipline skills.

## Runtime Paths & Prose Standards

- **Skills directories:** `~/.claude/skills/` (Claude Code), `~/.gemini/antigravity/skills/` and `~/.gemini/config/plugins/` (Antigravity), plus cross-runtime alias `~/.agents/skills/`. See [antigravity-tools.md](../using-superpowers/references/antigravity-tools.md), [codex-tools.md](../using-superpowers/references/codex-tools.md), and [gemini-tools.md](../using-superpowers/references/gemini-tools.md).
- **Prose standard:** Write agent-facing skill instructions in **ASD-STE100** (active voice, imperative verbs, sentences `<= 20` words, direct vocabulary). Reserve the Anti-Tic standard and `check_tics_jev.py` strictly for client-facing or presentation deliverables (`writing-standards` `AGENTS.md`).

## TDD Mapping & Scope

| TDD Concept | Skill Creation |
| :--- | :--- |
| Test case (`RED`) | Baseline scenario without skill where agent violates rule |
| Production code (`GREEN`) | Minimal `SKILL.md` addressing observed failures |
| Refactor (`REFACTOR`) | Plug new rationalizations and re-verify |

- **Create a skill when:** Technique is non-obvious, reusable across projects, and requires judgment calls.
- **Skip creating a skill when:** Practice is a one-off, project-specific rule (put in `AGENTS.md` / `GEMINI.md`), or enforceable mechanically by script/regex.
- **Directory layout:** Keep self-contained skills inline in `SKILL.md`; split heavy references (`>= 100` lines) or reusable scripts into `references/`.

## Structure & Skill Discovery Optimization (SDO)

Frontmatter allows `name` (letters, numbers, hyphens) and `description` (`<= 1024` chars, `< 500` preferred).

1. **Description = triggers only:** Start with `"Use when..."` in third person listing concrete symptoms, tools, and error terms. **Never summarize the workflow** inside `description`, or agents will follow the summary and skip reading `SKILL.md`.
2. **Verb-first gerund naming:** Prefer active names like `condition-based-waiting` or `creating-skills`.
3. **Token budgets:** `< 150` words for always-loaded workflows, `< 200` words for frequent skills, `< 500` words for standard skills. Link `--help` output and supporting files instead of repeating flags or examples.
4. **Word-count verification:**
```powershell
# PowerShell (Windows primary; POSIX equivalent: wc -w skills/path/SKILL.md)
(Get-Content skills/path/SKILL.md | Measure-Object -Word).Words
```
5. **Cross-referencing without `@`:** Use `**REQUIRED SUB-SKILL:** Use namespace:skill-name`. Never use `@path/SKILL.md`, because `@` syntax force-loads files upfront, adding context noise, latency, and token cost before the task needs them.
6. **Flowcharts & examples:** Use flowcharts only for non-obvious decisions (never for linear steps or tables). Follow [references/graphviz-conventions.dot](references/graphviz-conventions.dot) (and [references/flowcharts.md](references/flowcharts.md)), and render via `node ./render-graphs.js ../some-skill` (works on PowerShell and bash). Provide one complete runnable example in the primary language; consult [references/anthropic-best-practices.md](references/anthropic-best-practices.md) for templates.

## Match the Form to the Failure

Classify the baseline failure before writing guidance; prohibition lists backfire on output-shaping problems:

| Baseline Failure | Right Form | Wrong Form |
| :--- | :--- | :--- |
| Skips rule under pressure | Prohibition + rationalization table + red flags | Soft guidance (`"prefer..."`) |
| Wrong output shape | Positive recipe / ordered contract | Prohibitions (`"don't narrate"`) |
| Omits required element | Required template field/slot | Prose reminder near template |
| Conditional behavior | Observable predicate (`"if brief exists..."`) | Unconditional rule + nuance clause |

- **No nuance clauses or inline exemptions:** Adding `"unless..."` reopens negotiation. Split real exceptions into separate predicate conditions or isolate exempt blocks structurally.

## Bulletproofing Discipline Skills

When writing discipline rules (e.g., TDD, verification gates), **violating the letter of the rules is violating the spirit of the rules.**
- **Close loopholes explicitly:** Name and forbid common workarounds (`"Delete it; don't keep as reference"`).
- **Capture excuses:** Record verbatim rationalizations from baseline runs in an `Excuse | Reality` table and a `Red Flags - STOP` list. See [references/bulletproofing.md](references/bulletproofing.md) and [references/persuasion-principles.md](references/persuasion-principles.md).

## Complexity-Gated Verification (The Iron Law)

```text
NO SKILL BEHAVIOR CHANGE WITHOUT A FAILING BASELINE TEST FIRST
```

Scale verification to change risk on **Gemini 4 Hydrogen** and **Gemini 4 Neon**:

| Tier | Change Scope | Required Verification Gate | Gemini 4 Fit |
| :--- | :--- | :--- | :--- |
| **Tier 0: Deterministic** | Docs, path/link fixes, formatting, or line-trimming with no behavior change | Verify YAML frontmatter (`"Use when..."`, `<= 1024` chars), relative link resolution, word count, and command syntax. Zero subagent loops. | **Hydrogen** (minimal thinking) |
| **Tier 1: Shaping / Technique** | Output-shape contracts, templates, or technique guides | Run **Micro-Test Wording**: `5+` fresh single-shot samples + no-guidance control; inspect every flagged output manually for variance and shape convergence. | **Hydrogen** (fast single-shot samples) |
| **Tier 2: Discipline / High-Stakes** | New discipline skills or rule changes agents rationalize skipping | Run full **RED-GREEN-REFACTOR** pressure scenarios per [references/testing-skills-with-subagents.md](references/testing-skills-with-subagents.md) (`3+` combined pressures, verbatim baseline rationalizations, plug loopholes, re-test). | **Hydrogen** (baseline/pressure runs) + **Neon** (loophole synthesis) |

## Anti-Patterns & Discovery Checklist

- **Avoid:** Narrative session stories, multi-language example dilution, code inside flowcharts, and generic node labels (`step1`, `helper2`).
- **Pre-publish checklist:**
  - [ ] Frontmatter has valid `name` and third-person `"Use when..."` `description` (no workflow summary).
  - [ ] Core file stays within token budget with heavy references (`>= 100L`) linked in `references/`.
  - [ ] Antigravity + Windows PowerShell paths and commands verified alongside POSIX where applicable.
  - [ ] Complexity tier gate (Tier 0 / Tier 1 / Tier 2) passed before committing to your fork.
  - [ ] Discovery flow optimized (see [references/discovery.md](references/discovery.md)): searchable symptoms early -> concise overview -> quick reference table -> linked references.
