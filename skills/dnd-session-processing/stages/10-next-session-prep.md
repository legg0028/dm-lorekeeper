# Stage 10 - Next-session preparation

**Goal:** Make `Session NN+1` by copying `Session NN`, removing the scenes this session resolved, and adding the new scenes that now need to happen.

**Needs:** `04-summary.md` approved, and the locked scenes. `Session NN` (the preparation page for the session just played).
**Produces:** `Session NN+1`, verified. Entries in `change-log.md`.
**Done when:** The user has replied `APPLY` or `SKIP`, and every approved change is applied and verified.

Follow `shared/notion-rules.md` (including "Review before writing" and "Links: hyperlinks, never mentions") and `shared/campaign-structure.md`.

The method has three steps, always in this order:

1. Duplicate `Session NN`.
2. Remove every prep scene that is resolved.
3. Add the new scenes that need to happen.

Do not rewrite the page, change its layout, or reword scenes that are still open. **Never edit `Session NN` itself.**

## Draft (no writes)

1. **Read `Session NN`** (fresh read). List its prep scenes in order, using the page's own headings. Note any child pages (for example `Session NN - summary`), because a duplicate copies them.
2. **Sort each prep scene** against the approved summary and locked scenes:
   - **Resolved:** it played out, or events made it impossible. Remove it.
   - **Open:** not reached, or still relevant. Keep it exactly as it is.
   - **Partly played:** ask the user whether to keep it as is, remove it, or trim it. If they want it trimmed, draft the exact new text.
   Show the list as a table: prep scene, your call, and the session scene that resolved it (or "not reached"). Ask about any you are not sure of. Wait for the user to confirm the list.
3. **Propose new scenes.** From the open threads in the approved summary, list scenes that now need to happen, one line each. Ask the user, in one numbered list:
   - Which to add, and any to add that you missed.
   - Where each one goes on the page (default: after the last open scene).
   Wait for the answer. Then draft each new scene in the same format as the existing scenes on the page (headings, fields, bullet style). Use `templates/session-preparation.md` only for the parts of a scene the page has no example of. Offer options, not a fixed sequence. Do not decide player choices.
4. **Plan the copy:**
   - Location: under the same Arc as `Session NN`. If the session ended an arc, ask which Arc.
   - Title: `Session NN+1`, in the same format as existing session pages.
   - Copied child pages: plan to move each one in the copy to the trash (for example the copied `Session NN - summary`). Never touch the originals under `Session NN`.
   - If `Session NN+1` already exists, stop and ask the user what to do. Do not duplicate over it.

## Review

5. Show the items in `templates/change-review.md` format, in this order:
   - `10.1` Duplicate `Session NN` as `Session NN+1`, with the location.
   - `10.2` Move the copied child pages in `Session NN+1` to the trash, listed by title.
   - `10.3` onward: one item per resolved scene to remove, showing the scene's heading and first line.
   - Then one item per trimmed scene (existing and proposed text), and one item per new scene (full text and where it goes).
   Wait for `APPLY`.

## Apply

6. Duplicate `Session NN` with `notion-duplicate-page`. If it runs as an async task, wait for it to finish. Fetch the new page and check its parent is the planned Arc. Rename it to `Session NN+1`.
7. Move the copied child pages in the new page to the trash. Check by parent that each one is the copy, not the original.
8. Remove the resolved scenes, apply trims, and insert the new scenes, with `notion-update-page` (`update_content` or `insert_content`) and `preserve_internal_links: true`. Edit only the new page.
9. Verify: reread `Session NN+1`. Check that only the approved scenes were removed, the new scenes are in place, open scenes are unchanged, and links are hyperlinks. Reread `Session NN` and check it is unchanged. Log each change.

## Do not

- Never edit `Session NN`.
- Never create `Session NN+1 - summary`.
- Do not remove a scene the user has not confirmed as resolved.
