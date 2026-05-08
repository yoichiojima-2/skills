# skills

A public collection of [agent skills](https://agentskills.io/specification) — instructions packaged in the `SKILL.md` format that any compatible runtime (Claude Code, the Anthropic API skills surface, OpenClaw, and others) can load.

The skills here are designed to be **harness-agnostic** and **caller-agnostic**: nothing in them assumes a specific scheduler, agent runtime, or delivery target. A skill takes inputs, applies its discipline, and emits a structured result. Wrappers handle scheduling, secrets, transport, and delivery.

## Skills in this repo

| Skill | Purpose |
|---|---|
| [`consulting`](skills/consulting/) | 50+ consulting frameworks (MECE, Pyramid Principle, Porter's Five Forces, BCG Matrix, Business Model Canvas, RACI, OKRs, Lean / Six Sigma, NPV/IRR, and many more) for structured problem-solving and strategic analysis. SKILL.md routes per-problem into per-category reference files. |
| [`news`](skills/news/) | Curated Markdown news digest for a specified domain — `tech` (software engineering / LLMs), `global` (world politics, economy, society, academia/science with cross-perspective sourcing), or `japan` (Japan-domestic stories summarized in English from Japanese-language sources). Shared format/quality/dedup rules with per-domain reference files for sources and editorial focus. |

Both skills follow the same shape: one entry-point `SKILL.md` with shared rules and a routing block, plus per-topic reference files in the same directory.

## Repository layout

```
skills/
├── consulting/
│   ├── SKILL.md
│   ├── problem-solving.md
│   ├── strategy.md
│   ├── cases.md
│   ├── design.md
│   ├── projects.md
│   ├── finance.md
│   ├── operations.md
│   └── templates/
└── news/
    ├── SKILL.md
    ├── tech.md
    ├── global.md
    └── japan.md
```

Each skill is a self-contained directory with a `SKILL.md` and supporting reference files one level deep.

## Using these skills

The skills are plain `SKILL.md` files. How you load them depends on the runtime:

### Claude Code (recommended — plugin marketplace)

This repo is a Claude Code plugin marketplace. Install either or both plugins:

```text
/plugin marketplace add yoichiojima-2/skills
/plugin install consulting@skills
/plugin install news@skills
```

Then ask Claude something the skill's `description` matches (e.g., "give me a tech-news digest", "run a SWOT analysis on this", "summarize today's Japan news") and the skill activates automatically.

Alternatively, symlink individual skill directories into `~/.claude/skills/` to install at personal scope without going through the marketplace:

```bash
mkdir -p ~/.claude/skills
ln -s "$(pwd)/skills/news"        ~/.claude/skills/news
ln -s "$(pwd)/skills/consulting"  ~/.claude/skills/consulting
```

### OpenClaw

Symlink the repo's `skills/` directory into OpenClaw's skills location, e.g.:

```bash
ln -s "$(pwd)/skills" ~/.openclaw/skills
```

OpenClaw discovers each subdirectory as an individual skill.

### Anthropic API skills surface / other harnesses

Any runtime that loads `SKILL.md` files from a directory tree should work — these skills only use frontmatter fields that are part of the [cross-harness spec](https://agentskills.io/specification). Mount or upload the skill directories per your harness's conventions.

### Plain prompt (no skill loader)

Skills are just Markdown. You can paste a `SKILL.md` directly into a chat as system instructions, or include the file contents in a prompt template, and the skill's discipline will still apply.

## Calling the news skill

The `news` skill expects the wrapper to specify a **domain** (`tech`, `global`, or `japan`), a **period of interest** (e.g., "since 2026-05-08 07:00"), and, optionally, a list of recently-covered headlines or URLs to dedup against. The skill produces a Markdown digest as output. The wrapper is responsible for:

- Scheduling (cron, Routines, OpenClaw schedules, a manual trigger — anything).
- Persisting prior-digest history if dedup matters across runs (read it, inject it into the prompt, save the new headlines after delivery).
- Delivering the output (Discord, Slack, email, a static site, stdout — whatever).

A minimal scheduler invocation is just: "Run the `news` skill with domain `tech` for the last 12 hours. Here are the headlines we already covered: [...]. Produce a Markdown digest." The skill reads the matching domain reference file and takes it from there.

Three independent runs (one per domain) — typically scheduled separately so they go to different output channels — give you the same coverage as the previous three-skill split.

## Conventions and contribution rules

All conventions are documented in [`CLAUDE.md`](CLAUDE.md). The short version:

- Frontmatter stays within the agentskills.io spec for portability.
- Skills are caller-agnostic — no hardcoded webhooks, no assumed schedulers, no skill-local persistent state.
- English `SKILL.md` bodies, with explicit `## Output language` declarations where output isn't English.
- Citation discipline for any synthesis skill: every claim has a source; "I don't have enough information" beats fabrication.

Pull requests adding new skills, frameworks, or sources are welcome. Please read `CLAUDE.md` before opening one.

## License

[MIT](LICENSE).

## Suggested GitHub topics

`claude-skills`, `agent-skills`, `openclaw-skills`, `news-aggregation`, `consulting-frameworks`
