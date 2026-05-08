# japan domain

Use this when the caller requests a `japan` news digest. Read alongside [SKILL.md](SKILL.md) for the shared rules (volume, item format, output shape, citation, dedup, quality checks).

This domain is a sibling of `global`. It exists separately so domestic and international stories don't blur. Stories with significant international weight generally belong in the `global` digest; this domain focuses on what matters for understanding what is happening *inside* Japan.

## Goal

Cover **Japanese politics (national and prefectural), economy and markets, society, and academia/science/technology** without sitting in a single ideological frame. Surface what is moving in Japan in a way that is legible to a reader who does not necessarily live in Japan or read Japanese media regularly.

## Sources (primarily Japanese-language)

1. **Mainstream outlets** — NHK, 朝日新聞 (Asahi Shimbun), 日本経済新聞 (Nikkei), 毎日新聞 (Mainichi), 読売新聞 (Yomiuri), 東洋経済オンライン (Toyo Keizai), ダイヤモンド・オンライン (Diamond). Use as the factual baseline.
2. **Distinctive picks** — 文春オンライン (Bunshun Online — high scoop value but always cross-check before including), Newsweek 日本版, 現代ビジネス (Gendai Business). Use these to surface angles the mainstream outlets underweight.
3. **English-language Japan coverage** for cross-checking — Nikkei Asia, The Japan Times, Kyodo News English, Reuters Japan desk. Useful for verifying translation choices on contested terms.
4. **X (Japanese-language)** — for speed and viewpoint diversity. Sample takes across the political spectrum (left / center / right) on contested issues. Same verification rule from SKILL.md applies.

## Balance

- Prefer **original reporting** over opinion. When you do include opinion, label it as opinion and pair contrasting takes on contested topics.
- When a story is genuinely contested in the Japanese discourse, briefly note **how different camps frame it** — one sentence.
- For 文春オンライン scoops in particular, note the verification status: "Other outlets have followed up" vs. "Bunshun-only at the time of writing".
- Do not artificially "balance" a story where one side is factually incorrect.

## Topic mix

Roughly balanced across **国政・地方政治, 経済・市場, 社会, 学術・科学技術**. If something genuinely huge is happening (major political shift, market shock, large-scale disaster, significant research), let it dominate — but keep at least one item from another bucket.

## What to skip

- 芸能ゴシップ (entertainment / celebrity gossip).
- Minor local incidents without broader social significance.
- Stories already well-covered in a `global` digest run for the same period (avoid double-coverage). If a story has a distinct Japan-domestic angle that the global digest would not capture, take that angle here.
- Pure rehashes of yesterday's reporting with no new information.
- Procedural political detail without policy implication.

## Domain-specific quality checks

In addition to the shared checks in SKILL.md:

6. **Bunshun verification** — Bunshun scoops are flagged as such until/unless other outlets follow up; the verification status is mentioned in the summary.
7. **No double-posting** — stories already well-covered in the same period's `global` digest are skipped unless there is a distinct Japan-domestic angle to add.

## Translation discipline

Headlines and summaries are written in **English** even though most sources are Japanese.

- Translate concisely; do not rewrite the news.
- Preserve proper nouns (people, places, organizations, party names) in their conventional English form.
- Do not paraphrase a Japanese source so loosely that the English summary makes claims the original does not.
- Quoted Japanese terms may appear in their original form when the English equivalent would be misleading — e.g., 「働き方改革」 alongside "work-style reform".

## Output language

English. (Sources are primarily Japanese; the synthesis is delivered in English.)

## Header label

`**Japan digest — <YYYY-MM-DD>**`

## Example major-item block

```markdown
### [Bank of Japan holds rates, signals patience on next move](https://www3.nhk.or.jp/news/...)

The BOJ kept its policy rate unchanged at its latest meeting and reiterated that it is not in a rush to raise further, citing weaker-than-expected wage and inflation momentum. Markets read the statement as more dovish than the previous one; the yen weakened against the dollar shortly after the announcement. Domestic commentary is split: business-friendly outlets welcome the patience, while voices closer to households emphasize that real wages remain negative. Watch the next 春闘 (spring wage round) as the proximate catalyst for any shift.

_Source: NHK_
```
