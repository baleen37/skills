---
name: search
description: Answer a question from the work wiki at ~/work-wiki with citations to its pages, and file valuable answers back into it. Use when the user asks what the wiki knows, or asks to look something up in it. Only for work in github.com/croquiscom repositories or in ~/work-wiki itself.
---

# Search the wiki

The wiki is `~/work-wiki/llm_wiki/`, inside the `~/work-wiki` vault and repository: the schema is `llm_wiki/CLAUDE.md`,
and pages live in its category folders.

Run only inside a work repository: `git remote get-url origin` in the current directory must match
`github.com[:/]croquiscom/`, or be the wiki's own repository `github.com[:/]baleen37/work-wiki(\.git)?$`.
Otherwise stop and
tell the user this skill is for croquiscom work, and that personal notes go to `wiki:search`.

## Steps

1. **Open the wiki.** If `~/work-wiki/llm_wiki/index.md` is missing, tell the user to create the wiki with
   `work-wiki:init` and stop. Read `~/work-wiki/llm_wiki/CLAUDE.md`: its conventions override this skill.
2. **Locate pages.** Read `index.md` and pick the candidate pages; grep the wiki folder for terms the index misses. If
   the schema names a search tool (e.g. `qmd`), use it.
3. **Read and follow links.** Read each candidate, following markdown links one hop where they bear on the question,
   including links into `raw/`. Resolve each footnote `[^id]` through the `sources` entry with that `id`. Done when
   every claim in your answer traces to a page you read.
4. **Answer.** Synthesize the answer, citing pages as markdown links. Pick the form that fits: prose, a comparison
   table, a chart, or slides. For each page used, say whether it is `draft` or `deprecated` (follow `superseded_by`),
   stale (`stale_after` has passed), and `human-reviewed` (a `human:` `verified` event not older than `generated.at`)
   or `unverified`. Name gaps the wiki cannot answer and the source that would fill them.
5. **File back.** If the answer is a reusable synthesis (a comparison, an analysis, a new connection), offer to save it
   as a page in the schema's analyses category. When the user agrees, save it in the schema's page format, with
   `sources` and footnotes, add it to `index.md`, and add `* **Query**: <question>` under today's `## YYYY-MM-DD`
   heading at the top of `log.md`.
