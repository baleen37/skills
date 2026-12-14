---
name: search
description: Answer a question from the personal LLM wiki at ~/wiki/llm_wiki with citations to its pages, and file valuable answers back into it. Use when the user asks what the wiki knows, or asks to look something up in it.
---

# Search the wiki

The wiki is `~/wiki/llm_wiki/`.

## Steps

1. **Open the wiki.** If `~/wiki/llm_wiki/index.md` is missing, tell the user to create the wiki with
   `wiki:init`. Read `~/wiki/llm_wiki/CLAUDE.md`: its conventions override this skill.
2. **Locate pages.** Read `index.md` and pick the candidate pages; grep the wiki folder for terms the index misses. If
   the schema names a search tool (e.g. `qmd`), use it.
3. **Read and follow links.** Read each candidate, following markdown links one hop where they bear on the question,
   including links into the rest of the vault. Resolve each footnote `[^id]` through the `sources` entry with that
   `id`. Done when every claim in your answer traces to a page you read.
4. **Answer.** Synthesize the answer, citing pages as markdown links. Pick the form that fits: prose, a comparison
   table, a chart, or slides. For each page used, say whether it is `draft` or `deprecated` (follow `superseded_by`),
   stale (`stale_after` has passed), and `human-reviewed` (a `human:` `verified` event not older than `generated.at`)
   or `unverified`. Name gaps the wiki cannot answer and the source that would fill them.
5. **File back.** If the answer is a reusable synthesis (a comparison, an analysis, a new connection), offer to save it
   as a page in the schema's analyses category. When the user agrees, save it in the schema's page format, with
   `sources` and footnotes, add it to `index.md`, and add `* **Query**: <question>` under today's `## YYYY-MM-DD`
   heading at the top of `log.md`.
