# Stage 10 - Next-session preparation

**Goal:** Make `Session NN+1` by copying `Session NN`, removing the scenes this session resolved, and adding the new scenes that now need to happen.

**Needs:** `04-summary.md` approved, and the locked scenes. `Session NN` (the preparation page for the session just played). PC journals and profiles, to find links between leads.
**Produces:** `Session NN+1`, verified. Entries in `change-log.md`.
**Done when:** The user has replied `APPLY` or `SKIP`, and every approved change is applied and verified.

Follow `shared/notion-rules.md` (including "Review before writing" and "Links: hyperlinks, never mentions") and `shared/campaign-structure.md`.

The method has three steps, always in this order:

1. Duplicate `Session NN`.
2. Remove every prep scene that is resolved.
3. Add the new scenes that need to happen.

Do not rewrite the page, change its layout, or reword scenes that are still open. **Never edit `Session NN` itself.**

## Page layout

Prep pages look like this, in this order:

1. **Session aim:** a few bullets on where the session starts. Facts only.
2. **Party Goals:** a heading. Under it, one subheading per topic the whole party is pursuing or facing together (for example "Caravan escort to Stonewell", "House Sorek and the undead creature").
3. **Individual Player Goals:** a heading. Under it, one subheading per topic tied to one character's own goals. There are no per-character subheadings: the topic heading names the character (for example "Sawney's note to Xalvyn", "Lia and the Stellar Seed", "Saerith's planned visit to Garrick").

Each topic is a subheading with facts as bullets underneath. DM-only bullets start with "DM-only:".

Sorting rules:

- A topic that serves one character's goal goes under Individual Player Goals, even if the party was there when it came up. Its heading starts with or names that character.
- A topic that touches several characters but serves no single one goes under Party Goals.
- A single bullet about one character's goal inside a party topic (for example Willem asking his Orc contact about Crubak's father, inside the caravan topic) belongs in that character's own topic. Propose moving it there, or making a new topic for that character.
- Never put the same topic or fact in both sections. If something could fit either, pick one and say why in the draft; ask if unsure.
- If a kept topic or bullet on the copied page sits in the wrong section, propose moving it in the review.
- Update "Session aim" to where the next session starts. Keep it to facts.

## Draft (no writes)

1. **Read `Session NN`** (fresh read). List its prep scenes in order, using the page's own headings. Note any child pages (for example `Session NN - summary`), because a duplicate copies them.
2. **Sort each prep scene** against the approved summary and locked scenes:
   - **Resolved:** it played out, or events made it impossible. Remove it.
   - **Open:** not reached, or still relevant. Keep it exactly as it is.
   - **Partly played:** ask whether to keep it as is, remove it, or trim it.
3. **Find new scenes and group them.**
   - List the open threads in the approved summary that no kept scene already covers.
   - Read the PC journal and profile of each character a thread touches. Look for links between leads: the same NPC, item, memory, place, or personal goal.
   - **Combine leads that serve the same character goal or thread into one scene.** For example, a book, a memory about that book, and an NPC who could trace the blood on it are one scene, not three. Give the scene a heading that names the shared goal.
   - For each proposed scene, say in one line which leads it combines and why they belong together.
   - Assign each scene to Party Goals or Individual Player Goals (see "Page layout"). For Individual Player Goals, name the character in the heading.
4. **Ask once.** Show one message with:
   - The table of existing prep scenes: heading, section (Party Goals or Individual Player Goals), your call (resolved / open / partly played), and the session scene that resolved it, or "not reached".
   - The proposed new scenes, one line each, with what they combine and the section they go in.
   - One numbered list of questions covering everything: anything you are unsure of in the table, how to handle partly played scenes, which new scenes to add, any you missed, anything to combine or split, and where each one goes (default: at the end of its section).
   Do not ask about carried-forward scenes and new scenes in separate rounds. Do not ask again about anything the user has already answered. Ask a follow-up only if an answer is unclear or adds something new.
5. **Draft** after the user answers. Write trims as exact new text. Write each new scene in the same format as the existing scenes on the page (headings, fields, bullet style). Use `templates/session-preparation.md` only for the parts of a scene the page has no example of. Write facts only (see below).
6. **Plan the copy:**
   - Location: under the same Arc as `Session NN`. If the session ended an arc, ask which Arc.
   - Title: `Session NN+1`, in the same format as existing session pages.
   - Copied child pages: plan to move each one in the copy to the trash (for example the copied `Session NN - summary`). Never touch the originals under `Session NN`.
   - If `Session NN+1` already exists, stop and ask the user what to do. Do not duplicate over it.

## Review

7. Show the items in `templates/change-review.md` format, in this order:
   - `10.1` Duplicate `Session NN` as `Session NN+1`, with the location.
   - `10.2` Move the copied child pages in `Session NN+1` to the trash, listed by title.
   - `10.3` onward: one item per resolved scene to remove, showing the scene's heading and first line.
   - Then one item per trimmed scene (existing and proposed text), and one item per new scene (full text and where it goes).
   Wait for `APPLY`.

## Apply

8. Duplicate `Session NN` with `notion-duplicate-page`. If it runs as an async task, wait for it to finish. Fetch the new page and check its parent is the planned Arc. Rename it to `Session NN+1`.
9. Move the copied child pages in the new page to the trash. Check by parent that each one is the copy, not the original.
10. Remove the resolved scenes, apply trims, and insert the new scenes, with `notion-update-page` (`update_content` or `insert_content`) and `preserve_internal_links: true`. Edit only the new page.
11. Verify: reread `Session NN+1`. Check that only the approved scenes were removed, the new scenes are in place, open scenes are unchanged, and links are hyperlinks. Reread `Session NN` and check it is unchanged. Log each change.

## Facts only

Prep pages hold facts, not advice. This applies to new scenes, trims, and anything else this stage writes.

- **Write:** what happened, who said or wants what, where things and people are, what the party knows, what is unknown, and DM-only truths.
- **Do not write** instructions or reminders to the DM, such as "If they return or investigate, let them choose their approach", "Don't assume they can enter", "Keep his claims attributed to him", "Don't decide the result in advance", or "ask what they hope to learn".
- **State uncertainty as a fact,** not as advice: "Nobody is known to be pursuing them" or "Whether Ilyra can trace the blood is unknown".
- **No prep checklist.** Do not add a checklist, to-do list, or task list (for example "Preparation checklist" or `- [ ]` items). If the copied page already has one, propose removing it in the review.
- Before showing the review, reread every new line. Delete or rewrite any line that tells the DM what to do.

## Do not

- Never edit `Session NN`.
- Never create `Session NN+1 - summary`.
- Do not remove a scene the user has not confirmed as resolved.
- Do not add a prep checklist or to-do list.
