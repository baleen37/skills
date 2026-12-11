---
name: ingest
description: Ingest a source into the work wiki at ~/work-wiki — summarize it, then integrate it into entity, concept, index, and log pages. Use when the user adds an article, paper, transcript, or one of their own notes to the wiki. Only for work in github.com/croquiscom repositories or in ~/work-wiki itself.
---

# Ingest a source

The wiki is the `~/work-wiki/` repository: the schema is `CLAUDE.md`, sources live in `raw/`, and pages live in `wiki/`.

Run only inside a work repository: `git remote get-url origin` in the current directory must match
`github.com[:/]croquiscom/`, or be the wiki's own repository `github.com[:/]baleen37/work-wiki(\.git)?$`.
Otherwise stop and
tell the user this skill is for croquiscom work, and that personal notes go to `wiki:ingest`.

## Steps

1. **Open the wiki.** If `~/work-wiki/wiki/index.md` is missing, tell the user to create the wiki with
   `work-wiki:init` and stop. Read `~/work-wiki/CLAUDE.md`: its conventions override this skill.
2. **Place the source.** A source (a URL, pasted text, a file outside the wiki) is saved as markdown into
   `~/work-wiki/raw/`, images into `~/work-wiki/raw/assets/`. A file already in `raw/` stays where it is, untouched.
   Done when the source has a path in `raw/`.
3. **Read and discuss.** Read the source in full (text first, then any referenced images). Share the key takeaways with
   the user and ask what to emphasize, unless the schema sets batch ingest.
4. **Write the source page.** Create the summary page in the schema's sources category, linking the source note.
5. **Integrate.** Read `index.md` to find every existing page the source bears on. For each: update the facts, add
   cross-links both ways, and mark where the new source contradicts an existing claim (keep both, cite both). Create
   pages for new entities or concepts the source makes central. Done when every page the source touches is accounted
   for — typically 5–15 pages.
6. **Record.** Add new pages to `index.md`; append `## [YYYY-MM-DD] ingest | <source title>` to `log.md` with the list
   of pages touched. Report that list to the user.
