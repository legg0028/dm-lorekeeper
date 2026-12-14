---
name: dnd-narrative-planning
description: Narrative planning for the STRIKE D&D campaign in Notion. Brainstorm story direction (campaign throughline, arc beats, villain plans, faction moves, session scene ideas) that stays continuous with established canon, or find the gaps in the DM Hub and DM Secrets. Use when the user asks for plot or story ideas, arc or campaign planning, what an NPC or faction does next, or what is missing or unexplained in the campaign. Not for processing a session transcript or building a session prep page.
metadata:
  short-description: Brainstorm campaign narrative that stays continuous with Notion canon
---

# D&D Narrative Planning

A brainstorming partner for the DM. It reads the campaign in Notion, then helps build the narrative **skeleton**: where the story is going and why. Ideas are built in chat, question by question. What the DM keeps is written to Notion **one change at a time, each approved before it is written** (see "Writing to Notion").

## How to run

1. **Pick the mode** from the request:
   - **Develop** (`modes/develop.md`): the user brings an idea, question or topic to build on. This is the default.
   - **Gaps** (`modes/gaps.md`): the user asks what is missing, unexplained or unplanned, or asks to be questioned about the campaign.
   - If it is unclear, ask which one in one line.
2. **Pick the level**: campaign, arc or session. Take it from the request; ask only if the request gives no clue.
3. **Read the core pages** (see "Reading the campaign"). Done when every core page is read in full.
4. Open the mode file and follow it.
5. End every response with what you need from the user.

## Reading the campaign

Use live Notion. Follow the access, backup-database and query-economy rules in `../dnd-session-processing/shared/notion-rules.md`. Find pages through `../dnd-session-processing/shared/linked-pages.md`.

**Core pages, read in full every run:**

- DM Hub, DM Secrets and Campaign Ideas (in the "Campaign navigation" table).
- Every player journal (in the "Player characters" table).

**Then, only what the topic touches:** entity pages, PC profiles, session summaries, Arc pages. Fetch by known link. Search only for a named page that is not in the index, and check its parent before use.

**Leave out** the loose idea pages in the index (titles such as `Idea: ...`, `Magic feeds on elderly`, `Wind in mountains plays song keeps something asleep`). They are not part of this skill's input.

`../dnd-session-processing/shared/campaign-structure.md` describes the page hierarchy and which pages are DM-only.

## Continuity

Continuity is the point of this skill. Sort everything you read into one of two tiers:

- **Canon:** DM Hub, DM Secrets, session summaries, player journals and entity pages. Use the "who knows, and how sure" rules in `../dnd-session-processing/shared/knowledge-categories.md`: a rumour, claim or theory is canon only as a rumour, claim or theory.
- **Intent:** Campaign Ideas. Planned, not true yet.

Rules for every idea you pitch:

- **Build on canon.** Prefer ideas that grow from existing NPCs, factions, secrets, open questions and PC goals. Link the canon each idea uses, inline, as `[text](url)` hyperlinks.
- **Invent when it serves the story better.** Mark new material (an NPC, place, faction or truth with no root in canon) with **New:**. No justification needed.
- **Check before pitching.** Drop any idea that contradicts confirmed canon. If an idea settles a rumour, claim, theory or open question, say so plainly ("this makes the innkeeper's claim true").
- **Intent can be overridden.** An idea may contradict Campaign Ideas. Say what it replaces ("this replaces the planned Orc assault on Stonewell").
- **Respect who knows.** Keep track of what the party, one PC or only the DM knows. A reveal plan states who learns what.

## Skeleton shape

Build narrative as **situations with a few fixed beats**:

- **Situations:** factions and NPCs with goals, resources, and what they do next if the party does nothing.
- **Fixed beats:** a small number of events that happen regardless of the party (the antagonist acts at X). They give the arc its spine.
- **Turning points and reveals:** moments the party can reach by more than one route. Name the routes.

Weave PC personal goals and backstory hooks (from the journals and DM Secrets) into the situations.

## Output

- **In chat:** rounds of questions (see "Question format"). The whole idea appears once, as a summary at the end of develop mode. Follow `../dnd-session-processing/shared/style.md` for plain structure and the no em dash rule. Idea text itself can be vivid: names, images, a line of NPC dialogue.
- **Notion changes:** when the user keeps an idea, write it to Notion through "Writing to Notion".
- **Campaign Ideas layout:** `templates/campaign-ideas-page.md`.
- **Session-level ideas** stay ideas. Session prep pages belong to stage 10 of `dnd-session-processing`; the user copies anything they want there.

## Question format

Both modes ask in rounds. Number the questions across the round, separate them with `---`, and give each one your suggested answer:

```
❓ **Q1** - **<short title>**: <the question, with the one idea it proposes and any canon link it rests on>

➡️ <your suggested answer, plus one short alternative when the choice is genuinely open>

---

❓ **Q2** - ...
```

Keep a round to 2 to 4 questions. End the round by saying the user can answer by number, say "yes" to take a suggestion, or "skip".

## Making an idea canon

Campaign Ideas holds only undecided or unrevealed plans. When an idea looks decided as true (the user says "yes, that's what's happening"), ask: "Make this canon? It moves to DM Secrets." Only on a clear yes, write it through "Writing to Notion": the additions to DM Secrets (matching that page's existing sections and style), then removing the entry from Campaign Ideas if it is there. Without a yes, it goes to Campaign Ideas as intent.

## Writing to Notion

Every change is proposed and written **one at a time**. Never show a batch of changes.

1. **List the queue in one line**, for example "2 new pages, 6 changes to DM Secrets, 1 to the DM Hub", so the user knows how many are coming. New pages come first, then changes to existing entity pages, then the DM Secrets, DM Hub and Campaign Ideas changes; within a page, top to bottom.
   - **New entities get pages first.** Every **New:** NPC, Place, Organisation or House that the queued changes name, and that is likely to matter again, gets its own page in the main Campaign Database before any change that mentions it, so later changes can link it. Search the database for the name first; if a page exists, update it instead. Copy the format of a comparable page and set `Category` (and `Parent Location` where one fits). Write the entity's own lore, hidden truth included: players read only journals and session summaries. Plot that spans several entities stays in DM Secrets, linking each page.
   - **Entity lore goes on the entity's page.** New truth about an existing NPC, Place, Organisation or House (its members, structure, history, hidden role) is a change to that entity's page, queued after the new pages. DM Secrets keeps only the cross-entity plot and a short pointer to the pages.
2. **Fresh-read the target page** before proposing the first change on it. Draft every change from that read: copy existing text character for character, and match the section's existing style. If the page already holds a queued change (the user added it by hand), drop it from the queue and say so.
3. **Propose one change** in `templates/change-block.md` format, numbered `n of N`. Then stop and wait.
4. **The user replies:**
   - `APPLY`: write exactly that change.
   - A correction ("drop the last sentence"): revise, show the change again, wait again.
   - `SKIP`: leave it, and move on.
   Anything else ("looks good", "ok") is not approval: ask for `APPLY`.
5. **Write and verify.** Use `notion-update-page` (`update_content` to replace, `insert_content` to add) with `preserve_internal_links: true`. For a new page, use `notion-create-pages` with `preserve_internal_links: true` in the page object, then add its row to `../dnd-session-processing/shared/linked-pages.md` ("Index update rules"). Reread the edited part and confirm the change landed, nearby content is intact, and every link is a hyperlink, not a mention.
6. **Report in one line** ("Written and verified: 1 of 6"), then propose the next change in the same message.

Follow these sections of `../dnd-session-processing/shared/notion-rules.md`: "Writing" (targeted changes, matching text for `update_content`), "Links: hyperlinks, never mentions", "Verifying" and "Failure handling". Its stage gates (`SUMMARY FINAL`, stage numbering, change logs) belong to session processing and do not apply here.

Write only to the DM Hub, DM Secrets, Campaign Ideas and the entity pages from step 1 unless the user names another page. Every new page is proposed and approved like any other change.
