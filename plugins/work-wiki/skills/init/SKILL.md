---
name: init
description: Create the work wiki as its own Obsidian vault and git repository at ~/work-wiki. Only for work in github.com/croquiscom repositories or in ~/work-wiki itself.
disable-model-invocation: true
---

# Create the LLM wiki

The pattern is Karpathy's LLM Wiki, kept verbatim in [`references/llm-wiki.md`](references/llm-wiki.md). Read it first:
every choice below instantiates it.

The wiki lives in `~/work-wiki/llm_wiki/`. `~/work-wiki` is the user's work Obsidian vault and git repository, separate
from the personal vault and laid out like it (PARA folders plus `llm_wiki/`).

Run only inside a work repository: `git remote get-url origin` in the current directory must match
`github.com[:/]croquiscom/`, or be the wiki's own repository `github.com[:/]baleen37/work-wiki(\.git)?$`.
Otherwise stop and
tell the user this skill is for croquiscom work, and that personal notes go to `wiki:init`.

## Steps

1. **Check.** If `~/work-wiki/llm_wiki/index.md` already exists, stop: the wiki is set up. Otherwise ask the user
   for the wiki's domain (research topic, book, team, personal).
2. **Agree on the schema.** Propose the default schema below, adapted to the domain, and adjust it with the user: page
   categories, frontmatter fields, ingest style (one source at a time with discussion, or batch). Done when the user
   approves it.
3. **Scaffold.** Create:

   ```text
   ~/work-wiki/llm_wiki/
     CLAUDE.md        # the schema: single source of truth for every wiki skill
     index.md         # OKF bundle metadata (okf_version "0.3", title, description) and the page catalog
     log.md           # timeline, newest date first
     raw/             # immutable sources (articles, papers, transcripts, threads)
     raw/assets/      # images that belong to raw sources
   ```

   If `~/work-wiki` is not a repository yet, run `git init` and set `origin` to
   `https://github.com/baleen37/work-wiki.git`. If `~/work-wiki/CLAUDE.md` lacks `llm_wiki/` in its structure list, add
   one entry in its style: the folder is the LLM-maintained wiki, and agents working there follow `llm_wiki/CLAUDE.md`.
   Done when every path above exists and `origin` is set.

4. **Log it.** Start `log.md` with a `## YYYY-MM-DD` heading and `* **Initialization**: <wiki title>`, then tell the
   user the next move: run
   `work-wiki:ingest` with a URL, a file, or pasted text.

## Default schema for `CLAUDE.md`

Write these sections, filled in for the domain:

- **Purpose**: what the wiki tracks and for whom.
- **Ownership**: sources are saved to `raw/` (images to `raw/assets/`) and never edited after saving.
  The agent writes every page under `llm_wiki/`.
- **Page categories**: e.g. `sources/` (one summary per source), `entities/`, `concepts/`, `analyses/` (answers filed
  back from `work-wiki:search`). Each category is a folder inside `llm_wiki/`, created on first use.
- **Format**: the wiki is an [Open Knowledge Format (OKF) v0.3][okf] bundle whose root is `~/work-wiki/llm_wiki`: its
  `index.md` carries the bundle metadata. Where this list and the spec differ, the spec wins.
- **Page format**: YAML frontmatter with `type` (required), `description` (one sentence, reused in `index.md`),
  `resource` (the real thing the page describes: the source file or a URL; omitted for abstract ideas), `tags`,
  `generated: { by: "<tool>/<model>", at: "<UTC date-time>" }` (the last change in meaning), and `sources` (a list of
  `{ id, resource, title }`). `verified: { by: "human:<id>", at }` only when the user confirms a page and gives their
  id. Keys the spec does not define are named `x-wiki-<name>`. Every claim cites its source with a footnote whose label
  is a `sources[].id` (`[^id]`, never `[^1]`); write no number, date, or quote the source does not contain. When
  sources disagree, keep both claims under a `Disputed` note citing each.
- **Links**: standard markdown links in the body, relative to the current file (`[name](../concepts/page.md)`); path
  fields in frontmatter (`resource`, `sources[].resource`, `superseded_by`) start with `/` from the bundle root.
  Percent-encode spaces as `%20` and parentheses as `%28` `%29`. No `[[wikilinks]]`: OKF does not treat them as links.
- **index.md format**: `* [Title](sources/page.md) - description` under a heading per category, the description
  copied from the page's frontmatter. Only the bundle-root `index.md` has frontmatter: `okf_version: "0.3"`, `title`,
  and a one-sentence `description` of the bundle's scope.
- **log.md format**: no frontmatter; `## YYYY-MM-DD` date headings, newest first; each entry is
  `* **<Op>**: <title>` (`Initialization`, `Ingest`, `Query`, `Lint`, `Update`) with the touched pages listed under it,
  so `grep -m3 "^## " log.md` shows recent activity.
- **Workflows**: ingest and query preferences agreed in step 2. The user and agent revise this file as the wiki matures.

[okf]: https://github.com/open-knowledge-format/open-knowledge-format/blob/main/SPEC.md
