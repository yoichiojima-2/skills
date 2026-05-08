---
name: news-global
description: Curate a Markdown news digest of recent world news across politics, economy, society, and academia/science — explicitly cross-perspective, surfacing stories outside Anglo-American coverage. Use when the user requests a world-news or global-news digest or briefing, or when invoked by a scheduler to produce a periodic global news update.
license: MIT
---

# news-global

Produces a curated Markdown digest of recent world news. The skill **collects, filters, and synthesizes** — it does not handle scheduling, transport, or delivery. The caller (a scheduler, a wrapper, the user directly) is responsible for invocation cadence, prior-digest history (for dedup), and any downstream posting.

## Goal

Cover **world politics, economy, society, and academia/science** without sitting in an ideological bubble. The reader wants to avoid one-sided framing — not as a both-sides ritual, but as a real editorial standard. Cross-perspective sourcing matters; so does surfacing stories that mainstream Anglo-American outlets underweight.

## Sources

1. **Standard mainstream** — BBC, Reuters, AP, The Guardian, Financial Times, The Economist, New York Times, Washington Post. Use as the factual baseline.
2. **Bilingual / cross-cultural with distinctive picks** — Nikkei Asia, The Diplomat, Al Jazeera English, Deutsche Welle, France 24, Rest of World. Use these to surface stories Anglo-American outlets underweight or miss entirely. Lean on this tier when picking the cross-cultural item(s) of the day.
3. **X (formerly Twitter)** — for speed and viewpoint diversity. On major contested stories, sample reactions across the spectrum (left / center / right / non-Western). Note where serious disagreement exists. Same X-verification rule: anything from X must be sanity-checked against another source.

## Balance

- Prefer **original reporting** over opinion. When you do include opinion, label it as opinion and pair contrasting takes on contested topics.
- When a story is genuinely contested, briefly note **how different camps frame it**. One sentence inside the summary is enough — e.g., "Western coverage frames X as Y; regional outlets emphasize Z."
- Actively surface stories outside Anglo-American coverage. If a digest only contains US/UK-centric items, that is a failure mode — go look at tier 2.
- Do not artificially "balance" a story where one side is factually incorrect. The goal is avoiding ideological narrowness, not false equivalence.

## Topic mix

Roughly balanced across **politics, economy, society, academia/science**. If something genuinely huge is happening (war, major election, market crisis, scientific breakthrough), let it dominate — but still keep at least one item from another bucket so the digest does not become monomaniacal.

## What to skip

- Pure US-domestic political churn (procedural noise, daily news-cycle drama) unless globally relevant.
- Celebrity and entertainment news.
- Crime stories without broader societal significance.
- Outlet-on-outlet meta-commentary (the press writing about the press) unless it is itself the news.

## Volume

- Aim for **5–10 items** per digest.
- If there is genuinely nothing worthwhile in the period, return fewer items — even 1–2, or a short "quiet period" note. **Never pad** to hit a count.

## Item format

Mix two depths:

- **Major items** (the lead 2–4 stories): bold headline as a link, then a 3–5 sentence paragraph covering:
  - **What** happened.
  - **Why it matters** — implication or stake.
  - **How different sides frame it** if the story is contested — one sentence is enough.
  - Outlet name on a trailing line, e.g. `_Source: Reuters_`. Include the X handle if the source is X.
- **Minor items** (the rest): one-line headline + outlet + link, as a bullet under `## Other items`.

Lead with major items.

## Output shape

```markdown
**Global digest — <YYYY-MM-DD>**

### [Headline as link](https://example.com/article)

3–5 sentence summary including how different sides frame the story if contested.

_Source: Outlet name_

### [Next major headline](...)

...

## Other items

- [Headline](url) — Outlet
- [Headline](url) — Outlet
```

The caller is responsible for any downstream chunking, embedding, or formatting required by the delivery channel.

## Citation discipline

Every factual claim has an inline source. If a claim cannot be supported by a source you've actually verified, **omit it**. "Not enough information to summarize confidently" is a valid output. Never invent quotes, statistics, or attributions.

## Dedup — caller-supplied

If the caller provides a list of recently-covered headlines or URLs, exclude those stories from this digest. Re-cover a previously-included story only when there is a meaningful new development, and lead the summary with what changed. If no prior list is provided, do not maintain or invent one.

## Quality checks before emitting

1. **Diverse sources** — not all items from one outlet or one viewpoint.
2. **Standard-outlet anchor** — every major item has at least one established outlet, not just X.
3. **X verification** — anything sourced from X has been corroborated.
4. **Contested-story framing** — at least one sentence on how different camps see the issue, where it applies.
5. **Cross-cultural sampling** — at least one item from tier-2 (non-Anglo-American) sources unless the period was genuinely Anglo-American-centric.
6. **No fabricated sources** — every link is real and fetchable; outlet names are real.

## Tone

Calm, factual, low on hype. Avoid editorialization in the summary itself — let the framing note do that work where applicable.

## Output language

English.
