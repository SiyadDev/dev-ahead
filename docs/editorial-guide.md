# Ahead of Main: editorial guide

This is the spec for every public issue. The routine follows it when it drafts an issue, and `npm run check` enforces the parts that can be checked mechanically.

## Who it's for

Working developers and tech leads who already read the news. Write to "you", the reader. The private brief is written to one person; the public edition never is.

## File and frontmatter

One file per issue: `src/content/issues/YYYY-MM-DD.md`, named for the publish date.

```yaml
---
title: "Three short clauses naming the three biggest things"   # under ~110 characters
issue: 4                       # previous highest + 1, no gaps
date: 2026-10-22
window: "19–22 October 2026"   # the period the issue covers
summary: "Two sentences. What moved, and why a developer should care."
tags: [ai, claude, mcp, devops] # max 4, lowercase letters and numbers only (dev.to rule)
---
```

## Sections, in this order, with these exact headings

1. One short intro paragraph (no heading). Say plainly if it was a quiet window.
2. `## The top 3`: three `### 1. …` items, ranked. Each one: a tag line with a confidence level (`**ACT NOW** High confidence.`), what changed (one paragraph), then a paragraph starting `**Why it matters:**`, then a `Source:` line.
3. `## Signal radar`: 4–6 items as `###` headings: things most developers will hear about in 2–8 weeks. Being wrong here is acceptable; being obvious is not. The first line of each is a tag and a confidence level, e.g. `**WATCH** Medium confidence.`
4. `## Research frontier`: 0–3 papers. Link the arXiv abstract page. The first line of each is the tag, the confidence level, the horizon and the institution: `**WATCH** Medium confidence. Horizon: 12 months. Tsinghua University.` The horizon is exactly one of `already shipping`, `12 months`, `2+ years`, `may never leave the lab`; any qualification goes in the text, not the horizon. Papers come from the arXiv API and Hugging Face Daily Papers (the routine prompt has the exact queries); the Hugging Face `organization` field is usually the institution. Describe a paper only after reading its abstract page, never from its title or a machine summary. If you couldn't read any paper at source, say so in one line and stop.
5. `## New capabilities to adopt`: things a reader can wire up this week, each with a rough time cost. The first line of each item is its tag on its own (`**ACT NOW**`), or the tag and a confidence level.
6. `## Disruption watch`: a bullet list. Moved or new entries first, each with the specific evidence that moved it. Then held entries in a line or two. Link the board as `[Watch page](/watch)`.
7. `## Architecture & practice shifts`: how the way software is built and run is changing, and what a working engineer does differently on Monday. Items open with a tag line, as in New capabilities. (Issues before 27 October 2026 used `## Practice shifts`.)
8. `## This week's experiment`: a 30–90 minute build anyone can do. A `**Build:**` paragraph, then `**Done when:**` and a numbered list.
9. A `---` rule and one italic sourcing line.

## Conventions

- Tags: write exactly `**ACT NOW**`, `**WATCH**` or `**CONTEXT**` at the start of an item. The site turns them into pills; dev.to and LinkedIn show them as bold.
- Tag lines: the tag, then optionally the confidence level, and nothing else on that line (research items add the horizon and institution). The level is exactly `Low confidence.`, `Medium confidence.` or `High confidence.`, or with `, unverified` before the full stop: `**WATCH** Medium confidence, unverified.` There is no other level; "Speculative" is written `Low confidence`. Anything you want to say about the confidence goes in the item's text. The site draws the level as three dots, and as rings instead of solid dots when the item is unverified.
- `npm run check` enforces the tag-line formats for issues dated 27 October 2026 or later. Earlier issues stay as published.
- Sources: a paragraph starting `Source:` or `Sources:` with named links, e.g. `Sources: [The New Stack](https://…), [TechNode](https://…)`. Link the original page, never a search results page.
- Links: absolute `https://` links for external pages; site pages as `/watch`.
- Length: as long as the content earns, with no fixed limit. Cut padding, not signals. (Issues from 29 October to 3 December 2026 were held under 1,900 words; that limit was dropped.)

## Honesty rules

- Early and speculative items are the point of the issue, so don't cut them for being unconfirmed. Mark them honestly instead: `Low confidence.` for speculative, and `, unverified` when an item rests on a single secondary report, a rumour or a community digest (name the digest in the Source line).
- Vendor benchmark and accuracy claims are attributed to the vendor ("Microsoft's own figures").
- No invented personal experience. No "I've watched teams…" or war stories. Opinions are fine; anecdotes need to be real, and only the author can add those.
- If a section has nothing worth reporting, say so in one line.

## Never include

- Anything addressed to one person: names, "your gap", references to the reader's machine, past experiments they did or didn't do.
- Client names, internal project names, employer details, Drive links or folder IDs.
- The private brief's footer.

## The Watch board (`src/data/watch.json`)

- Update `updated` to the issue date.
- For any entry with new evidence, append `{ "date", "status", "note", "source" }` to its `history` and update its `note`. `source` is the URL the issue cites for that evidence (the first-party page when there is one). Evidence the issue doesn't cite a source for doesn't go on the board; from 27 October 2026, `npm run check` rejects a history entry without a `source`. Older entries without one show "No source cited" on /watch.
- A status changes only with specific evidence, and the issue's Disruption watch section says what moved it. Moving an entry is a judgement call made on that evidence; no fixed rung rule or signpost is required.
- A new entry's first history note starts with `New entry.`
- Statuses are exactly: `Watching`, `Accelerating`, `Hitting the market`, `Repricing the work`.

### The register (optional since 3 December 2026)

From 29 October to 3 December 2026 every entry carried a `register` (a claim, scored forecasts, signposts decided in advance) and statuses moved only by fixed rung rules; see [hypothesis-register.md](hypothesis-register.md). That method was dropped because it made the issue late and cautious.

- Existing registers stay on the board and still show on /watch. Don't edit an existing forecast's `text`, `probability` or `due`. If a forecast's due date has passed and the outcome is clear, set `outcome` and `resolvedOn` and mention it; otherwise leave it.
- New entries don't need a register. If you add one, `npm run check` still checks that it's well-formed.
- Rising repos and trending lists are good leads. Read the repo itself before writing about it, and say when the only evidence is stars.
