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
   - For names with no page: a duplicate and alias search, and one comparable page of the same type to copy format from later. Items are the exception: use `templates/item-page.md` (see `shared/campaign-structure.md`).
   List likely new pages in the second table.
2. **Show the inventory.** Split anything your searches did not find into two groups:
   - **Expected missing:** pages a later stage creates anyway, such as `Session NN - summary` for the session just played or `Session NN+1`. Note these in one line. Do not ask about them.
   - **Not found:** named entities with no page, missing format references (for example no Item page to copy), and places or things that appear only as mentions on other pages. List each with the searches you tried.
3. **Pause for references** if the "Not found" list is not empty. Ask the user, in one numbered list, to do one of these for each item:
   - Paste a Notion link or exact page title.
   - Name a page that covers it (for example "the shop is a section on the Market District page").
   - Reply "none" if no page exists.
   Also ask for a format reference for any page type with no comparable page, or "none" to use the closest other type. Never ask this for Items. Wait for the reply. Then fetch only the pages the user gave you, check their parent (`shared/notion-rules.md`, "Access"), and add them to the inventory. If a link fails the parent check, say so and ask again.
   If the "Not found" list is empty, skip this step.
4. **Read** all inventory pages in one pass. Reading needs no approval.
5. **Compare.** Look for:
   - Scene facts that contradict a page (names, identities, status, location, relationships, who knows what).
   - Pages that contradict each other on a fact the scenes touch.
   - Names in the scenes that might be an existing entity under another name.
   Relevant means the session's entities and the pages later stages will edit, including existing journal entries. Do not report old inconsistencies with no link to this session.
   Use pages only to find conflicts. Do not add earlier events to the session record.
6. **Present conflicts** in batches of 3 to 6, most important first. For each, show both versions and ask which is right, or whether this is a new development (the fact changed this session).
7. **Record each resolution.** If a resolution changes a locked scene, update that scene record and say so. Resolutions that correct a campaign page are proposed for review in stage 6 (entity pages) or the stage that owns that page.
8. Save `03-conflicts.md`. Record every link the user gave you, so stage 6 can propose adding it to `shared/linked-pages.md`.

If you find no conflicts, say so in one line, list what you checked, and go straight to stage 4.

## Do not

- Do not write to Notion.
- Do not resolve a conflict by assumption, even if one source seems more likely.
