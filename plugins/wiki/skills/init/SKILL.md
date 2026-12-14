---
name: init
description: Create the LLM wiki at ~/wiki/llm_wiki inside the ~/wiki Obsidian vault.
disable-model-invocation: true
---

# Create the LLM wiki

The pattern is Karpathy's LLM Wiki, kept verbatim in [`references/llm-wiki.md`](references/llm-wiki.md). Read it first:
every choice below instantiates it.

The wiki lives inside the user's existing PARA vault at `~/wiki`. Read `~/wiki/CLAUDE.md` for the vault's rules; the
wiki follows them and leaves every vault file outside `llm_wiki/` untouched, apart from the one-line entry in step 3.

## Steps

1. **Check.** If `~/wiki/llm_wiki/index.md` already exists, stop: the wiki is set up. Otherwise ask the user
   for the wiki's domain (research topic, book, team, personal).
2. **Agree on the schema.** Propose the default schema below, adapted to the domain, and adjust it with the user: page
   categories, frontmatter fields, ingest style (one source at a time with discussion, or batch). Done when the user
   approves it.
3. **Scaffold.** Create:

   ```text
   ~/wiki/llm_wiki/
     CLAUDE.md        # the schema: single source of truth for every wiki skill
     index.md         # OKF bundle metadata (okf_version "0.3", title, description) and the page catalog
     log.md           # timeline, newest date first
     raw/             # immutable external sources (articles, papers, transcripts)
   ```

   If the repository structure list in `~/wiki/CLAUDE.md` lacks `llm_wiki/`, add one entry in its style: the folder is
   the LLM-maintained wiki, and agents working there follow `llm_wiki/CLAUDE.md`. Done when every path above exists and
   the vault lists the folder.

4. **Log it.** Start `log.md` with a `## YYYY-MM-DD` heading and `* **Initialization**: <wiki title>`, then tell the
   user the next move: run
   `wiki:ingest` with a URL, a file, or one of their vault notes.

## Default schema for `CLAUDE.md`

Write these sections, filled in for the domain:

- **Purpose**: what the wiki tracks and for whom.
- **Ownership**: the agent writes only inside `llm_wiki/` and saves images to `~/wiki/Attachments/`. Files in `raw/`
  are never edited after saving. Every other vault note (journal, inbox,
  projects, areas, resources) is a read-only source: cite it with a markdown link, never edit, move, or copy it.
- **Page categories**: e.g. `sources/` (one summary per source), `entities/`, `concepts/`, `analyses/` (answers filed
  back from `wiki:search`). Each category is a folder inside `llm_wiki/`, created on first use.
- **Format**: the wiki is an [Open Knowledge Format (OKF) v0.3][okf] bundle whose root is `llm_wiki/`: its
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
