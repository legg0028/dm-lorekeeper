# Stage 3 - Conflict check

**Goal:** Check the locked scenes against Notion, and resolve every material conflict before the summary is written.

**Needs:** All scenes locked (`02-scenes.md`). Notion access.
**Produces:** `03-conflicts.md` (format: `templates/conflict-check.md`), including the page inventory (format: `templates/page-inventory.md`).
**Done when:** Every material conflict has a resolution from the user.

This stage is read-only. Follow `shared/notion-rules.md`.

## Steps

1. **Build the page inventory.** You may search Notion and look up titles and links to build it, but do not fetch page content until you have shown it. Include:
   - `Arc XX`, `Session NN`, the existing `Session NN - summary` if present, and `Session NN+1` if present.
   - DM Hub and DM Secrets.
   - Every PC profile and player journal in the "Player characters" table in `shared/linked-pages.md`.
   - NPC, Place, Organisation, House, and Item pages for every named entity in the scenes.
   - For names with no page: a duplicate and alias search, and one comparable page of the same type to copy format from later.
   List likely new pages in the second table.
2. **Show the inventory**, then read all pages in one pass without waiting for a reply. Reading needs no approval.
3. **Compare.** Look for:
   - Scene facts that contradict a page (names, identities, status, location, relationships, who knows what).
   - Pages that contradict each other on a fact the scenes touch.
   - Names in the scenes that might be an existing entity under another name.
   Relevant means the session's entities and the pages later stages will edit, including existing journal entries. Do not report old inconsistencies with no link to this session.
   Use pages only to find conflicts. Do not add earlier events to the session record.
4. **Present conflicts** in batches of 3 to 6, most important first. For each, show both versions and ask which is right, or whether this is a new development (the fact changed this session).
5. **Record each resolution.** If a resolution changes a locked scene, update that scene record and say so. Resolutions that correct a campaign page are proposed for review in stage 6 (entity pages) or the stage that owns that page.
6. Save `03-conflicts.md`.

If you find no conflicts, say so in one line, list what you checked, and go straight to stage 4.

## Do not

- Do not write to Notion.
- Do not resolve a conflict by assumption, even if one source seems more likely.
