---
name: search
description: Answer a question from the LLM wiki with citations to its pages, and file valuable answers back into it. Use when the user asks what the wiki knows, or asks to look something up in it.
---

# Search the wiki

The wiki is the `~/work-wiki/` repository: the schema is `CLAUDE.md`, and pages live in `wiki/`.

## Steps

1. **Open the wiki.** If `~/work-wiki/wiki/index.md` is missing, tell the user to create the wiki with
   `wiki:init`. Read `~/work-wiki/CLAUDE.md`: its conventions override this skill.
2. **Locate pages.** Read `index.md` and pick the candidate pages; grep the wiki folder for terms the index misses. If
   the schema names a search tool (e.g. `qmd`), use it.
3. **Read and follow links.** Read each candidate, following `[[wikilinks]]` one hop where they bear on the question,
   including links into `raw/`. Done when every claim in your answer traces to a page you read.
4. **Answer.** Synthesize the answer, citing pages as `[[page]]`. Pick the form that fits: prose, a comparison table, a
   chart, or slides. Name gaps the wiki cannot answer and the source that would fill them.
5. **File back.** If the answer is a reusable synthesis (a comparison, an analysis, a new connection), offer to save it
   as a page in the schema's analyses category. When the user agrees, save it, add it to `index.md`, and append
   `## [YYYY-MM-DD] query | <question>` to `log.md`.
