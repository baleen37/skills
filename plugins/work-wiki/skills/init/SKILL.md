---
name: init
description: Create the work wiki as its own Obsidian vault and git repository at ~/work-wiki. Only for work in github.com/croquiscom repositories or in ~/work-wiki itself.
disable-model-invocation: true
---

# Create the LLM wiki

The pattern is Karpathy's LLM Wiki, kept verbatim in [`references/llm-wiki.md`](references/llm-wiki.md). Read it first:
every choice below instantiates it.

The wiki is its own Obsidian vault and git repository at `~/work-wiki`, separate from the user's personal vault.

Run only inside a work repository: `git remote get-url origin` in the current directory must match
`github.com[:/]croquiscom/`, or be the wiki's own repository `github.com[:/]baleen37/work-wiki(\.git)?$`.
Otherwise stop and
tell the user this skill is for croquiscom work, and that personal notes go to `wiki:init`.

## Steps

1. **Check.** If `~/work-wiki/wiki/index.md` already exists, stop: the wiki is set up. Otherwise ask the user
   for the wiki's domain (research topic, book, team, personal).
2. **Agree on the schema.** Propose the default schema below, adapted to the domain, and adjust it with the user: page
   categories, frontmatter fields, ingest style (one source at a time with discussion, or batch). Done when the user
   approves it.
3. **Scaffold.** Create:

   ```text
   ~/work-wiki/
     CLAUDE.md        # the schema: single source of truth for every wiki skill
     raw/             # immutable sources (articles, papers, transcripts, threads)
     raw/assets/      # images that belong to raw sources
     wiki/index.md    # catalog: one line per page, grouped by category
     wiki/log.md      # append-only timeline
   ```

   If `~/work-wiki` is not a repository yet, run `git init` and set `origin` to
   `https://github.com/baleen37/work-wiki.git`. Done when every path above exists and `origin` is set.

4. **Log it.** Append `## [YYYY-MM-DD] init | <wiki title>` to `log.md`, then tell the user the next move: run
   `work-wiki:ingest` with a URL, a file, or pasted text.

## Default schema for `CLAUDE.md`

Write these sections, filled in for the domain:

- **Purpose**: what the wiki tracks and for whom.
- **Ownership**: sources are saved to `raw/` (images to `raw/assets/`) and never edited after saving.
  The agent writes every page under `wiki/`.
- **Page categories**: e.g. `sources/` (one summary per source), `entities/`, `concepts/`, `analyses/` (answers filed
  back from `work-wiki:search`). Each category is a folder inside `wiki/`, created on first use.
- **Page format**: YAML frontmatter, OKF-compatible: `type` (required), `resource` (the real thing the page describes: the
  source file path or a URL; empty when none), `sources` (relative paths of source pages), `updated`. Every claim links its source; write no number, date,
  or quote the source does not contain. When sources disagree, keep both claims under a `Disputed` note citing each.
- **Links**: standard markdown links `[name](../concepts/page.md)`, relative to the current file, spaces as `%20` and
  parentheses as `%28` `%29`. No `[[wikilinks]]`, so any agent or tool can follow them without Obsidian.
- **index.md format**: `- [page](sources/page.md) — one-line summary` under a heading per category.
- **log.md format**: entries start `## [YYYY-MM-DD] <op> | <title>` where `<op>` is `init`, `ingest`, or `query`, so
  `grep "^## \[" log.md | tail -5` shows recent activity.
- **Workflows**: ingest and query preferences agreed in step 2. The user and agent revise this file as the wiki matures.
