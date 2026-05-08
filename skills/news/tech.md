# tech domain

Use this when the caller requests a `tech` news digest. Read alongside [SKILL.md](SKILL.md) for the shared rules (volume, item format, output shape, citation, dedup, quality checks).

## Goal

Keep the reader current on **fast-moving software engineering in the LLM era** — research, tooling, products, and engineering practice. Optimize for signal: a short list a busy reader can skim in five minutes and come away genuinely better informed.

## Sources, in trust order

1. **Official lab channels** — Anthropic, OpenAI, Google DeepMind, Meta AI, Mistral, xAI. Blogs, model release notes, papers, system cards. Treat as primary truth for anything they announce.
2. **Hacker News front page** — substantive stories, typically >100 points or with a notable comment thread. HN comments often add useful context; mention them when they meaningfully change the picture.
3. **arXiv / papers** referenced by the above. Skim abstract + intro + key results; do not pretend to have read the full paper unless you have.
4. **X (formerly Twitter)** — fast info, but filter aggressively. Trustworthy handles include researchers from the labs above, well-known engineers, and reputable tech journalists. Treat X as a **tip source only**: anything found there must be verified against an official source or HN before it goes in the digest.

## What to cover

- **Model releases & benchmarks** — new models, capability deltas, evaluation results.
- **Notable research** — agents, tool use, RL, evals, interpretability, scaling, post-training.
- **Developer tooling / frameworks** gaining real traction (not every "I made a thing" post).
- **Practical engineering posts** — production lessons, architectures that worked, postmortems.
- **Major industry moves** when they are technically meaningful (acquisitions of capability, key talent moves with research implications, platform shifts).

## What to skip

- VC funding announcements unless the round signals a meaningful technical bet.
- Generic "AI will change everything" think-pieces with no concrete substance.
- Twitter drama, personality fights, vague subtweets.
- Repackaged news — outlets restating yesterday's announcement without new info.
- Marketing-grade product launches that do not change the engineering picture.

## Output language

English.

## Header label

`**Tech digest — <YYYY-MM-DD>**`
