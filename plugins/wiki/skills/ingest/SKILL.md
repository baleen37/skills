---
name: ingest
description: Ingest a source into the personal LLM wiki at ~/wiki/llm_wiki — summarize it, then integrate it into entity, concept, index, and log pages. Use when the user adds an article, paper, transcript, or one of their own notes to the wiki.
---

# Ingest a source

The wiki is `~/wiki/llm_wiki/`; external sources live in its `raw/` folder.

## Steps

1. **Open the wiki.** If `~/wiki/llm_wiki/index.md` is missing, tell the user to create the wiki with
   `wiki:init`. Read `~/wiki/llm_wiki/CLAUDE.md`: its conventions override this skill.
2. **Place the source.** An external source (a URL, pasted text, a file outside the vault) is saved as markdown into
   `llm_wiki/raw/`, images into `~/wiki/Attachments/`. A note already in the vault stays where it is, untouched.
   Done when the source has a vault path.
3. **Read and discuss.** Read the source in full (text first, then any referenced images). Share the key takeaways with
   the user and ask what to emphasize, unless the schema sets batch ingest.
4. **Write the source page.** Create the summary page in the schema's sources category. Its frontmatter: `type`,
   a one-sentence `description`, `resource` set to the source file as a bundle-root path (`/raw/<file>.md`) or
   its URL, `generated: { by: "<tool>/<model>", at: "<now, UTC>" }` with your own actor (for example
   `claude-code/claude-opus-5-5`), and a `sources` entry for the source file.
5. **Integrate.** Read `index.md` to find every existing page the source bears on. For each: update the facts, add
   cross-links both ways, and mark where the new source contradicts an existing claim (keep both, cite both). Add a
   `sources` entry `{ id, resource, title }` for the source page and cite each claim it supports with a footnote
   `[^id]`. Set `generated` only on pages whose meaning changed. Never add `verified`; keep existing `verified`
   history, unknown keys, and text a person wrote. Create pages for new entities or concepts the source makes central.
   Done when every page the source touches is accounted for — typically 5–15 pages.
6. **Record.** Add new pages to `index.md` as `* [Title](path) - description`, copying each page's `description`.
   In `log.md`, under today's `## YYYY-MM-DD` heading (create it at the top if missing), add
   `* **Ingest**: <source title>` above that day's earlier entries, with the touched pages listed under it. Report
   that list to the user.
7. **Validate.** If the `okf-generate` skill is installed, run its `scripts/validate.py ~/wiki/llm_wiki` and fix
   every error. `W120` on `raw/` files and on docs such as `CLAUDE.md` is expected. Otherwise check by hand: no
   frontmatter in `log.md` or in an `index.md` below the root, date headings in `YYYY-MM-DD` form, and every footnote
   label matching a `sources[].id`.
