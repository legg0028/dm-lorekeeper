# Notion rules

These rules apply to every stage that reads or writes Notion. Stage files add rules for their own target pages.

## Access

- Use an available Notion integration. If none is available, say so and ask for access or pasted content. Never claim an edit happened when it did not.
- Use only the main Campaign Database. Never open or change the backup Campaign Database, not even to compare. If you cannot tell which is the main one, stop and ask.
- Do not invent database names, hierarchy, links, or conventions. If the correct location is unclear, ask.

## Reading

- Read a page in full, including relevant child content, before you change it.
- Stage 3 shows the user a page inventory and reads it in one pass. That read counts as the pre-edit read for stages 5 to 10.
- If a later stage needs a page that was not in the inventory, tell the user its title and read it before the first write of that stage. Reading needs no approval.
- After a write, reread only the pages you need to verify the change or to run the next stage.

## Writing

- No writes before `SUMMARY FINAL`.
- Make targeted changes only. Preserve layout, blocks, properties, relations, database schema, views, and child pages. Never replace a whole page or delete content blindly.
- Find the canonical page. Do not create a parallel page to avoid locating it.
- Do not add duplicate lore. If the information exists, amend it in place.
- Do not add "Related pages" sections to NPC, location, or faction pages. Link pages inline in the prose instead.
- Link clear, relevant mentions in pages you create or change, using `shared/linked-pages.md`. Do not scan unrelated pages. Do a full linking pass only when the user asks for link work.
- If the target, meaning, or knowledge scope of a change is unclear, ask before making it. Do not broaden the change to cover the doubt.
- If the user asks for review before edits, present changes in `templates/change-review.md` format and wait for approval.

## Verifying

- After each change, reread the changed page or blocks. Confirm the change persisted and nearby content is intact.
- If verification fails, stop changing that page, report the problem, and ask for direction. Do not retry destructive operations blindly.
- Append every change to the change log (`templates/change-log.md`) with its verification status. Never report an unverified change as done.
