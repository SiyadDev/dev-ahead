# Addition to the routine prompt

Append this section to the end of the routine's prompt, after the Google Drive publishing step. Attach the SiyadDev/dev-ahead repository to the routine as a source so the run has a checkout of it.

Since 3 December 2026 the routine is back on its original research method (open search for leading indicators, speculative items kept and labelled), and this section matches it.

---

## PUBLIC EDITION: GitHub pull request (after the Drive upload succeeds)

The private brief above stays exactly as it is. Now produce a separate public edition for the open-source site Ahead of Main, in the `SiyadDev/dev-ahead` repository, which is checked out in your workspace. You draft; the author (SiyadDev) reviews and merges. Never merge the pull request yourself.

The public edition carries the same research as the private brief, early and speculative items included. Nothing is cut for being unconfirmed: mark it with its confidence level, and `unverified` where it rests on a single secondary source, a rumour or a community digest.

1. Read `docs/editorial-guide.md` in the repository and follow its format exactly (headings, tag lines, sources, Watch board). Read the two most recent files in `src/content/issues/` so the public edition carries its own continuity.
2. Create a branch named `claude/issue-YYYY-MM-DD` (today's date). If this session is only allowed to push to a different branch, use that branch and say so in one line at the top of the pull request.
3. Write `src/content/issues/YYYY-MM-DD.md` from today's brief, rewritten for public readers:
   - Address the reader as "you". Drop "Your Gap" entirely and turn the experiment into one anyone can do.
   - Keep every Signal Radar item. "Speculative" is written `Low confidence.`; add `, unverified` before the full stop when the guide says so.
   - Use the highest existing `issue` number plus one.
4. Update `src/data/watch.json` from today's Disruption Watch, as the guide describes: the same statuses as the private board, with the evidence and its source in each history note.
5. Run `npm ci`, then `npm run check`, then `npm run build`. Fix every failure before going on.
6. Commit with the message `Issue N: <title>`, push the branch, and open a pull request titled `Ahead of Main #N: <title>`. The pull request description must contain:
   - **Summary:** two sentences.
   - **Needs your check:** every claim resting on a secondary source, a rumour or a single report, as a list, so the author knows what to fact-check before merging.
   - **Watch changes:** which entries moved or were added, with the evidence, or "none".
   - **Add your take:** one suggested place in the issue where a paragraph of the author's own opinion would add the most, and why.
   - **LinkedIn post draft:** a 120–180 word post announcing the issue, with a hook in the first two lines and the link left as `[link]`. Opinions are fine; do not invent personal experiences or anecdotes. Mark it clearly as a draft.
7. If you cannot open a pull request from this environment, push the branch anyway and put the compare link (`https://github.com/SiyadDev/dev-ahead/compare/main...claude/issue-YYYY-MM-DD`) and the description text in your final summary instead.
8. Note the pull request link in your final summary, next to the Drive file link.

If the repository is not available in your workspace, skip this section, say so in your final summary, and do not fail the run.
