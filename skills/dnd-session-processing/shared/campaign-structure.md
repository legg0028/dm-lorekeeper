# Campaign structure

Facts about the STRIKE campaign's Notion layout that several stages need. Stage files hold the rules for their own target pages.

## Session pages

- Session pages follow `STRIKE - Campaign One > Arc XX > Session NN > Session NN - summary`.
- `Session NN` is the **preparation** page for session NN. `Session NN - summary` is its child page.
- NN comes from the transcript or the user. If neither gives it, use the number after the latest session summary. The Arc is the parent of `Session NN`. Show NN and the Arc to the user early (stage 1) so they can correct them.
- Never create a summary page for a session that has not happened. Never create `Session NN+1 - summary`.

## Entity pages

- Entity pages are pages whose `Category` property is NPC, Place, Organisation, House, Item, or PC (the PC profiles).
- New entity pages get their `Category` set to one of NPC, Place, Organisation, House, or Item.
- **There are no Item pages yet.** Do not search for or ask about an Item format reference. Use `templates/item-page.md` for new Item pages until Item pages exist.
- The "Player characters" table in `shared/linked-pages.md` lists every PC profile and player journal.

## Page visibility

- **Player-visible:** session summaries, player journals, and entity pages. Write on them only what the party knows, or, in a journal, what that character knows.
- **DM-only:** the DM Hub, DM Secrets, Campaign Ideas, `Session NN` preparation pages, and Uncategorised pages other than player journals and session summaries. DM-only truth goes in DM Secrets.
- On player-visible pages, link only player-visible pages.

## Campaign Ideas

- `Campaign Ideas` sits under `STRIKE - Campaign One`, next to the DM Hub and DM Secrets. It holds planned direction and undecided ideas. It is intent, not canon.
- It belongs to the `dnd-narrative-planning` skill. Session processing does not read it or write to it.

## General

- Follow the existing hierarchy in the main Campaign Database.
- Put detailed lore on the standalone entry. The Hub summarises and links; it does not duplicate lore.
- Do not invent database names, hierarchy, links, or conventions. Ask if the correct location is unclear.
