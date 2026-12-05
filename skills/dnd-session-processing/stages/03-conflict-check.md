# Stage 3 - Conflict check

**Goal:** Check the locked scenes against Notion, and resolve every material conflict before the summary is written.

**Needs:** All scenes locked (`02-scenes.md`). Notion access.
**Produces:** `03-conflicts.md` (format: `templates/conflict-check.md`), including the page inventory.
**Done when:** Every material conflict has a resolution from the user.

This stage is read-only. Follow `shared/notion-rules.md`.

## Steps

1. **Build the page inventory.** From the locked scenes, list every page needed to check facts and to support stages 5 to 10:
   - Session Plan, the session page, and the existing summary page if present.
   - DM Hub and DM Secrets.
   - PC profiles and player journals for characters present or affected.
   - NPC, location, and faction pages for every named entity in the scenes. Use `shared/linked-pages.md` to find them.
   - The prior next-session preparation page.
   - For names with no page: a search for aliases, and one comparable page of the same type to copy format from later.
   Include titles and links. List likely new pages separately.
2. **Show the inventory** to the user, then read all pages in one pass. No approval is needed to read.
3. **Compare.** Look for:
   - Scene facts that contradict a page (names, identities, status, location, relationships, who knows what).
   - Pages that contradict each other on a fact the scenes touch.
   - Names in the scenes that might be an existing entity under another name.
   Use pages only to find conflicts. Do not add earlier events to the session record.
4. **Present conflicts** in batches of 3 to 6, most important first. For each, show both versions and ask which is right, or whether this is a new development (the fact changed this session).
5. **Record each resolution.** If a resolution changes a locked scene, update that scene record and say so.
6. Save `03-conflicts.md`.

If you find no conflicts, say so in one line and list what you checked.

## Do not

- Do not write to Notion.
- Do not resolve a conflict by assumption, even if one source seems more likely.
