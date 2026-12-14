---
name: search
description: Answer a question from the work wiki at ~/work-wiki with citations to its pages, and file valuable answers back into it. Use when the user asks what the wiki knows, or asks to look something up in it. Only for work in github.com/croquiscom repositories or in ~/work-wiki itself.
---

# Search the wiki

The wiki is the `~/work-wiki/` repository: the schema is `CLAUDE.md`, and pages live in `wiki/`.

Run only inside a work repository: `git remote get-url origin` in the current directory must match
`github.com[:/]croquiscom/`, or be the wiki's own repository `github.com[:/]baleen37/work-wiki(\.git)?$`.
Otherwise stop and
tell the user this skill is for croquiscom work, and that personal notes go to `wiki:search`.

## Steps

1. **Open the wiki.** If `~/work-wiki/wiki/index.md` is missing, tell the user to create the wiki with
   `work-wiki:init` and stop. Read `~/work-wiki/CLAUDE.md`: its conventions override this skill.
2. **Locate pages.** Read `index.md` and pick the candidate pages; grep the wiki folder for terms the index misses. If
   the schema names a search tool (e.g. `qmd`), use it.
3. **Read and follow links.** Read each candidate, following markdown links one hop where they bear on the question,
   including links into `raw/`. Done when every claim in your answer traces to a page you read.
4. **Answer.** Synthesize the answer, citing pages as markdown links `[page](wiki/concepts/page.md)`. Pick the form that fits: prose, a comparison table, a
   chart, or slides. Name gaps the wiki cannot answer and the source that would fill them.
5. **File back.** If the answer is a reusable synthesis (a comparison, an analysis, a new connection), offer to save it
   as a page in the schema's analyses category. When the user agrees, save it, add it to `index.md`, and append
   `## [YYYY-MM-DD] query | <question>` to `log.md`.
