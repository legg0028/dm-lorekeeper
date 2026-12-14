# Notion rules

These rules apply to every stage that reads or writes Notion. Stage files add rules for their own target pages.

## Access

- Use an available Notion integration. If none is available, say so and ask for access or pasted content. Never claim an edit happened when it did not.
- A backup database holds copies of campaign pages **with the same titles**, so check where a page lives before you use it. Never open or change the backup, not even to compare.
- Every page linked in `shared/linked-pages.md` is a verified main page. The main Campaign Database is the parent database of the pages under "Main Campaign Database pages" there.
- Use a page found by search only when its parent is the main Campaign Database or it sits under `STRIKE - Campaign One`. If it has any other parent, or you cannot tell, leave it alone and ask.

## Query economy

- Fetch pages directly when the link is known (from `shared/linked-pages.md`, the hierarchy, a relation, or the current page).
- When a page is not known, search for its exact title or likely alias, and check its parent before fetching it.
- Avoid broad database queries or full-row scans. They use up the workspace rows limit. Use a database query only for a structured set that fetches and searches cannot give, such as a filtered duplicate check, and limit it to the needed parent, filters, and properties.
- If a search returns too many candidates, narrow it. Do not switch to an unrestricted query.

## Reading

- Read a page in full, including relevant child content, before you change it.
- Stage 3 shows the user a page inventory and reads it in one pass. That read counts as the pre-edit read for stages 5 to 10.
- If the inventory does not fit in context, read it in chunks and keep short notes for each page. The chunks together count as the one-pass read.
- If a later stage needs a page that was not in the inventory, tell the user its title and read it before that stage's first write. Reading needs no approval.
- **Edit from a fresh read:** fetch a page again just before editing it, unless your last read was a verification read after `SUMMARY FINAL`. If the area you plan to edit has changed since your previous read, stop and ask.

## Writing

- No writes to Notion or to `shared/linked-pages.md` before `SUMMARY FINAL`, and after it, none without `APPLY` (see "Review before writing").
- Corrections to campaign pages from stage 3 conflict resolutions are reviewed and applied like any other change.
- Make targeted changes only. Preserve layout, blocks, properties, relations, database schema, views, and child pages. Never replace a whole page or delete content blindly. If the only available tool replaces a whole page, ask first.
- Find the canonical page. Do not create a parallel page to avoid locating it.
- Before creating a page, search for an existing one, including likely aliases.
- Do not add duplicate lore. If the information exists, amend it in place.
- Do not add "Related pages" sections. Link pages inline in the prose, following "Linking rules" in `shared/linked-pages.md`.
- Every link is a hyperlink, never a Notion mention. See "Links: hyperlinks, never mentions" below.
- **Matching text for `update_content`.** `old_str` must match the page exactly, so:
  - Copy `old_str` character for character from the **fresh fetch output**. Never rebuild it from the review table, the draft, or memory. Links, bold tags, apostrophes, and spacing must be exactly as fetched.
  - Use the smallest unique piece of text, inside one bullet or paragraph. To add to the end of a long bullet, anchor on its last sentence only (for example `old_str`: "he can leave messages through a boy outside." and `new_str`: that sentence plus the approved addition). Do not include the leading `- ` or the whole bullet unless you need to.
  - In the review, the "Existing" column shows the text as fetched, so it matches what `old_str` will be.
- Plan all prose and links for one page together. Send the independent replacements for that page in one update call when supported.
- If a target, a meaning, or who knows something is unclear, ask before changing that item. Block only that item and continue with independent ones.
- Respect any narrower instruction, such as limiting work to named pages or asking for a proposal only.

## Links: hyperlinks, never mentions

The user wants ordinary hyperlinks: plain text that is linked. They do **not** want Notion page mentions (the ones that show the page icon before the name). This has gone wrong many times, so check it every time.

- **This overrides the Notion tool's default.** The Notion create and update tools say to use native mentions by default, and plain Markdown links only "when the user requests a plain link". The user requests plain links for every link in this skill. This rule is that request.
- **Always pass `preserve_internal_links: true`.** Without it, Notion turns every `[text](notion URL)` into a mention and replaces the visible text with the page title (for example "Threadstone" became "Deep Thread Mine"). Set it on:
  - every page object in `notion-create-pages` (inside `pages: [{ ..., preserve_internal_links: true }]`), and
  - every `notion-update-page` call that adds or changes text containing a link.
  This was tested in Session 10: the create without it gave mentions; the updates with it kept hyperlinks.
- **If links still come back as mentions after a create,** fix them with `notion-update-page` `update_content` and `preserve_internal_links: true`, replacing each mention with the approved `[text](url)` from the review. This is part of applying the approved item, not a new change.
- **Write every link to a Notion page as a Markdown link:** `[visible text](https://app.notion.com/p/<page id>)`. Example: `[Estarossa](https://app.notion.com/p/33c22957adfb80339e0dcb6733030b21)`.
- **Never write a mention.** Do not use `<mention>`, `<mention-page>`, `<mention-database>`, or any other mention tag. Do not use `@` mentions. Do not paste a bare Notion URL on its own, because Notion turns it into a mention.
- **Do not copy what a fetch shows.** When you read a page, existing links may come back as `<mention-page url="...">Title</mention-page>`. That is how the tool shows some links. It is not the format to write. Convert to `[Title](url)` in every draft and every write.
- **Leave existing mentions alone.** Do not convert mentions that are already on a page unless the user asks. Only the text you add must use hyperlinks.
- **Show the raw link in the review.** In `templates/change-review.md`, write links as `[text](url)` so the user can see they are hyperlinks.
- **Check after writing.** In the verification read, look at every link you added. A fetch shows a mention as `<mention url="...">` or `<mention-page ...>`. If any link came back that way, or its visible text changed, fix it once as above, then read again. If it is still wrong, stop and tell the user which links are affected.

## Review before writing

Every Notion change, and every change to `shared/linked-pages.md`, is shown to the user and approved before it is made.

1. **Draft.** After the fresh read, draft every change the stage needs. Show them in `templates/change-review.md` format, numbered `5.1`, `5.2`, and so on (stage number, then item). Show exact text, not a description of it, and include the links you will add.
2. **Wait.** Ask the user to reply with one of:
   - `APPLY` to apply every item shown.
   - `APPLY 6.1, 6.3` to apply only those items. Treat the rest as rejected.
   - Changes to make, such as "6.2: drop the last sentence". Revise, show the revised items again, and wait again.
   - `SKIP` to make no changes in this stage.
   "Looks good", "ok", and similar replies are not approval. Ask for `APPLY`.
3. **Apply.** Make exactly the approved items, word for word. If you find you need a change that was not shown (for example a fresh read shows the page changed), stop and show that item for review first.
4. **Verify and log** as below. Log rejected and skipped items as skipped, with "user rejected".

Large stages: if a stage has more than about 8 items (often journals or entity pages), show them in batches, one page or one journal at a time, and get `APPLY` for each batch.

Dependent items: if an item depends on an earlier stage's item the user rejected (for example a link to a page that was not created), leave it out of the draft and say why.

## Verifying

- After your last edit to a page in a stage, reread the page or edited blocks once. Confirm every intended change persisted and nearby content is intact.
- Confirm every link you added is a hyperlink, not a mention ("Links: hyperlinks, never mentions").
- Append every change to the change log (`templates/change-log.md`) with its verification status. Never report an unverified change as done.

## Failure handling

- **"No matches found" from `update_content`** means nothing was changed. Fetch the page again, find the approved passage, copy a new `old_str` from the fetched text, and retry once. Do this without asking, as long as the resulting text is exactly what the user approved. If the passage has changed since the review, or the result would differ from what was approved, stop and show the item for review again.
- If any other edit fails or verification shows a difference, stop editing that page, report the problem, and do not retry destructive operations blindly.
- Skip items that depend on the failed target (such as a link to a page that failed to create). Continue with independent items and stages.
- Before retrying a page creation, search for the page. A create that timed out may have succeeded.

## Resuming

- Before writing to a target page, check it for entries from this session. Do not repeat work already applied.
