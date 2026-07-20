# skills — purpose and conventions

Public monorepo of **agent skills** authored in the [SKILL.md](https://agentskills.io/specification) format. Each top-level directory under `skills/` is one self-contained skill (a `SKILL.md` plus optional `references/`, `examples/`, `scripts/`, `assets/`).

The repo is intended to be **harness-agnostic**: skills must be usable from Claude Code, the Anthropic API skills surface, OpenClaw, and any other runtime that loads SKILL.md files. Skills are also intended to be **publicly useful** — others should be able to pick up a skill and run it without knowing anything about the author's personal setup.

## Skill domains in this repo

- **News aggregation** (`skills/news/`): one skill producing curated Markdown news digests, with per-domain reference files for tech, world, and Japan-domestic stories.
- **Consulting frameworks** (`skills/consulting/`): popular analysis frameworks (MECE, SWOT, 3C, Porter's Five Forces, etc.) with per-category reference files.

More domains may be added over time. If a domain ever needs multiple skills, group them by prefix in the directory name; do not nest skills inside subdirectories under `skills/` — the spec assumes a flat layout.

## Hard rules for every skill

1. **Frontmatter stays inside the cross-harness spec.** `name` and `description` are required. `license`, `compatibility`, `metadata`, and `allowed-tools` are optional and recognized by the spec (`allowed-tools` is experimental there but stable in Claude Code, and harnesses that don't use it will simply ignore it). Avoid the strictly Claude Code-only fields — `disable-model-invocation`, `paths`, `argument-hint`, `context: fork`, `agent`, `hooks`, `model`, `effort`, `shell` — because they either leak unexpanded in other harnesses or silently change skill behavior in ways that aren't portable.
2. **Directory name == frontmatter `name`** (kebab-case, lowercase, no leading/trailing or doubled hyphens).
3. **Skills are caller-agnostic.** No mention of Discord, Slack, cron, scheduler timezones, webhook env vars, specific cadences ("twice daily", "07:00 JST"), or any one-person setup. The wrapper that invokes a skill is responsible for scheduling, secret management, transport, and delivery. The skill produces Markdown (or other declared output) and stops.
4. **No skill-local persistent state.** If a skill needs context across runs (e.g., dedup history), the caller injects it as part of the prompt or as a referenced file. Do not write to `~/.local/state/`, `~/.openclaw/`, or anywhere else — those choices belong to the wrapper.
5. **English bodies.** SKILL.md instructions are English so the skill is discoverable and maintainable globally. If a skill produces non-English output, declare it under an `## Output language` heading and include 1–3 short example output blocks in the target language.
6. **Citation discipline for any synthesis skill.** Every factual claim needs a source link. "I don't have enough information" is a valid output. Never invent sources to fill a gap. Borrow the [reduce-hallucinations](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations) guardrails directly into the skill body where applicable.
7. **Description field follows Anthropic's convention.** Third-person, names both *what* the skill does and *when* to use it, with concrete trigger keywords. Match both user-typed triggers and likely scheduler/wrapper trigger strings.

## Adding a new skill

1. `skills/<skill-name>/SKILL.md` with the required frontmatter.
2. Keep the body under ~500 lines / 5k tokens. Push longer material into `references/` (one level deep) and link to it from SKILL.md.
3. Re-read the description as if you were a wrapper or a user. Will it match plausible trigger phrases?
4. Make sure nothing in the skill assumes the author's machine, the author's tooling, or any private convention.
5. Register the skill as a plugin in the Claude Code marketplace:
   - Add `skills/<skill-name>/.claude-plugin/plugin.json` with `name`, `description`, `version`, `author`.
   - Add an entry under `plugins` in `/.claude-plugin/marketplace.json` pointing `source` at `./skills/<skill-name>`.
   These files are Claude-Code-specific and harmless for other harnesses, which simply ignore them.

## Anti-patterns to avoid

- **Shared "base" skills** like `_news-base/SKILL.md`. Not a recognized convention — the underscore-prefix only signals "disabled" in some community tooling, and shipping a SKILL.md you never intend to invoke is confusing. Inline shared rules into each skill, or factor them into a plain Markdown file under `shared/` (no frontmatter) and reference it from each skill.
- **Hard-coded delivery** (webhook posting, Slack messages, email send). Output structured text; let the wrapper transport it.
- **Caller-specific scheduling language** in the skill body. "Twice-daily", "JST", "since the last digest" — all of these belong in the wrapper's prompt, not the skill.
- **Frontmatter fields outside the agentskills.io spec** when cross-harness portability matters (see the hard-rules list above for the allowed set).
- **Secrets, env-var contracts, or filesystem assumptions** embedded in the skill.

## References

- [Agent Skills overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)
- [Skills best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices)
- [agentskills.io specification](https://agentskills.io/specification) — the cross-harness spec this repo conforms to
- [anthropics/skills](https://github.com/anthropics/skills) — official examples; the `internal-comms` skill is the closest analog for content-aggregation work.
