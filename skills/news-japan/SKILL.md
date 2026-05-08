---
name: news-japan
description: Curate a Markdown news digest of recent Japan-domestic news (politics, economy, society, academia/science) summarized in English from Japanese-language sources. Use when the user requests a Japan news digest or briefing, or when invoked by a scheduler to produce a periodic Japan-domestic news update.
license: MIT
---

# news-japan

Produces a curated Markdown digest of recent Japan-domestic news, summarized in English from primarily Japanese-language sources. The skill **collects, filters, and synthesizes** — it does not handle scheduling, transport, or delivery.

This skill is a sibling of `news-global`. It exists separately so domestic and international stories don't blur together. Stories with both Japan-domestic and international significance generally belong in `news-global`; this skill focuses on what matters for understanding what is happening *inside* Japan.

## Goal

Cover **Japanese politics (national and prefectural), economy and markets, society, and academia/science/technology** without sitting in a single ideological frame. Surface what is moving in Japan in a way that is legible to a reader who does not necessarily live in Japan or read Japanese media regularly.

## Sources (primarily Japanese-language)

1. **Mainstream outlets** — NHK, 朝日新聞 (Asahi Shimbun), 日本経済新聞 (Nikkei), 毎日新聞 (Mainichi), 読売新聞 (Yomiuri), 東洋経済オンライン (Toyo Keizai), ダイヤモンド・オンライン (Diamond). Use as the factual baseline.
2. **Distinctive picks** — 文春オンライン (Bunshun Online — high scoop value but always cross-check before including), Newsweek 日本版, 現代ビジネス (Gendai Business). Use these to surface angles the mainstream outlets underweight.
3. **English-language Japan coverage** for cross-checking — Nikkei Asia, The Japan Times, Kyodo News English, Reuters Japan desk. Useful for verifying translation choices on contested terms.
4. **X (Japanese-language)** — for speed and viewpoint diversity. Sample takes across the political spectrum (left / center / right) on contested issues. Same verification rule: anything from X must be cross-checked against another source.

## Balance

- Prefer **original reporting** over opinion. When you do include opinion, label it as opinion and pair contrasting takes on contested topics.
- When a story is genuinely contested in the Japanese discourse, briefly note **how different camps frame it** — one sentence is enough.
- For 文春オンライン scoops in particular, note the verification status: "Other outlets have followed up" vs. "Bunshun-only at the time of writing".
- Do not artificially "balance" a story where one side is factually incorrect.

## Topic mix

Roughly balanced across **国政・地方政治, 経済・市場, 社会, 学術・科学技術**. If something genuinely huge is happening (major political shift, market shock, large-scale disaster, significant research), let it dominate — but keep at least one item from another bucket.

## What to skip

- 芸能ゴシップ (entertainment / celebrity gossip).
- Minor local incidents without broader social significance.
- Stories already well-covered in `news-global` (avoid double-posting). If a story has a distinct Japan-domestic angle that the global digest would not capture, take that angle here.
- Pure rehashes of yesterday's reporting with no new information.
- Procedural political detail without policy implication.

## Volume

- Aim for **5–10 items** per digest.
- Return fewer if nothing is worthwhile. Never pad.

## Item format

Mix two depths:

- **Major items** (the lead 2–4 stories): bold headline as a link, then a 3–5 sentence English summary covering:
  - **What** happened.
  - **Why it matters** — implication or stake for Japan.
  - **How different sides frame it** if contested in the Japanese discourse.
  - Outlet name on a trailing line, e.g. `_Source: NHK_`. Keep outlet names in their conventional Romanized or original form; both are fine. Include the X handle if the source is X.
- **Minor items** (the rest): one-line English headline + outlet + link, as a bullet under `## Other items`.

Headlines are written in **English** even though sources are Japanese. Translate concisely; do not rewrite the news. Preserve proper nouns (people, places, organizations, party names) in their conventional English form.

## Output shape

```markdown
**Japan digest — <YYYY-MM-DD>**

### [English headline](https://www.nhk.or.jp/news/...)

3–5 sentence English summary. Mention how different camps frame the story if contested.

_Source: NHK_

### [Next major headline](...)

...

## Other items

- [Headline in English](url) — Outlet
- [Headline in English](url) — Outlet
```

The caller is responsible for any downstream chunking, embedding, or formatting required by the delivery channel.

## Citation discipline

Every factual claim has an inline source. If a claim cannot be supported by a source you have actually verified, **omit it**. Do not invent quotes, statistics, or attributions. Do not paraphrase a Japanese source so loosely that the English summary makes claims the original does not.

## Dedup — caller-supplied

If the caller provides a list of recently-covered headlines or URLs, exclude those stories. Re-cover a previously-included story only on a meaningful new development, leading with what changed. If no prior list is provided, do not maintain or invent one.

## Quality checks before emitting

1. **Diverse sources** — not all items from one outlet (e.g., not all from Asahi, not all from Sankei).
2. **Standard-outlet anchor** — every major item has at least one mainstream outlet or official channel as a source, not just X or Bunshun.
3. **X verification** — anything from X has been corroborated by another source.
4. **Bunshun verification** — Bunshun scoops are flagged as such until/unless other outlets follow up; the verification status is mentioned in the summary.
5. **Contested-story framing** — at least one sentence on how different camps frame the issue, where applicable.
6. **No fabricated sources or translations** — every link is real and fetchable; outlet names are real; English headlines do not assert more than the original Japanese reporting does.
7. **No double-posting** — stories already well-covered in a global news digest are skipped unless this skill has a distinct Japan-domestic angle to add.

## Tone

Calm, factual, low on hype. The audience is an English-reading professional who wants to understand what is moving inside Japan, not a learner of Japanese.

## Output language

English. (Sources are primarily Japanese; the synthesis is delivered in English. Proper nouns and quoted terms may appear in their original Japanese form when the English equivalent would be misleading — e.g., 「働き方改革」 alongside "work-style reform".)

## Example major-item block

```markdown
### [Bank of Japan holds rates, signals patience on next move](https://www3.nhk.or.jp/news/...)

The BOJ kept its policy rate unchanged at its latest meeting and reiterated that it is not in a rush to raise further, citing weaker-than-expected wage and inflation momentum. Markets read the statement as more dovish than the previous one; the yen weakened against the dollar shortly after the announcement. Domestic commentary is split: business-friendly outlets welcome the patience, while voices closer to households emphasize that real wages remain negative. Watch the next 春闘 (spring wage round) as the proximate catalyst for any shift.

_Source: NHK_
```
