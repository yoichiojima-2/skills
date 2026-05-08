---
name: news-tech
description: Curate a Markdown news digest of recent software-engineering developments in the LLM era — model releases, research, developer tooling, and practical engineering posts. Use when the user requests a tech-news digest, briefing, or summary, or when invoked by a scheduler to produce a periodic AI/software-engineering update.
license: MIT
---

# news-tech

Produces a curated Markdown digest of recent software-engineering news. The skill **collects, filters, and synthesizes** — it does not handle scheduling, transport, or delivery. The caller (a scheduler, a wrapper, the user directly) is responsible for invocation cadence, prior-digest history (for dedup), and any downstream posting.

## Goal

Keep the reader current on **fast-moving software engineering in the LLM era** — research, tooling, products, and engineering practice. Optimize for signal: a short list a busy reader can skim in five minutes and come away genuinely better informed.

## Sources, in trust order

1. **Official lab channels** — Anthropic, OpenAI, Google DeepMind, Meta AI, Mistral, xAI. Blogs, model release notes, papers, system cards. Treat as primary truth for anything they announce.
2. **Hacker News front page** — substantive stories, typically >100 points or with a notable comment thread. HN comments often add useful context; mention it when they meaningfully change the picture.
3. **arXiv / papers** referenced by the above. Skim abstract + intro + key results; do not pretend to have read the full paper unless you have.
4. **X (formerly Twitter)** — fast info, but filter aggressively. Trustworthy handles include researchers from the labs above, well-known engineers, and reputable tech journalists. Treat X as a **tip source only**: anything found there must be verified against an official source or HN before it goes in the digest. If something is X-only and unverifiable, drop it (or label clearly as "unverified rumor, via @handle" — and only do this for genuinely interesting tips).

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

## Volume

- Aim for **5–10 items** per digest.
- If there is genuinely nothing worthwhile in the period, return fewer items — even 1–2, or a short "quiet period" note. **Never pad** to hit a count.
- A small number of strong items beats a long list of mediocre ones.

## Item format

Mix two depths:

- **Major items** (the lead 2–4 stories): bold headline as a link, then a 3–5 sentence paragraph covering:
  - **What** happened.
  - **Why it matters** — implication, stake, or change in trajectory.
  - **Notable counterpoints** if the story is contested, surprising, or has serious pushback.
  - Outlet name on a short trailing line, e.g. `_Source: Anthropic blog_`. Include the X handle if the source is X.
- **Minor items** (the rest): one-line headline + outlet + link, as a bullet under a `## Other items` heading.

Lead with major items.

## Output shape

```markdown
**Tech digest — <YYYY-MM-DD>**

### [Headline as link](https://example.com/article)

3–5 sentence summary: what happened, why it matters, any counterpoint worth noting.

_Source: Outlet name_

### [Next major headline](...)

...

## Other items

- [Headline](url) — Outlet
- [Headline](url) — Outlet
```

The caller is responsible for any downstream chunking, embedding, or formatting required by the delivery channel.

## Citation discipline

Every factual claim has an inline source. If a claim cannot be supported by a source you've actually verified, **omit it** rather than filling the gap. "Not enough information to summarize confidently" is a valid output. Never invent quotes, statistics, or attributions.

## Dedup — caller-supplied

If the caller provides a list of recently-covered headlines or URLs (typically from prior digests in some recent window — the caller decides the window), exclude those stories from this digest. Re-cover a previously-included story only when there is a meaningful new development, and lead the summary with what changed.

If no prior list is provided, do not maintain or invent one — just produce the best digest from the current period's sources.

## Quality checks before emitting

1. **Diverse sources** — not all items from one outlet. If 4 of 6 items are from the same publisher, that is a smell; swap or drop.
2. **Standard-outlet anchor** — every major item has at least one standard/established outlet or official channel as a source, not just X.
3. **X verification** — anything sourced from X has been sanity-checked against another source. If unverifiable, drop or label clearly.
4. **Contested-story framing** — if a story is genuinely contested, the summary briefly notes how different sides frame it.
5. **No fabricated sources** — every link goes to a real, fetchable page; outlet names are real.

## Tone

Calm, factual, low on hype. Match the voice of a careful editor briefing a peer.

## Output language

English.
