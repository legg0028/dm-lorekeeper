---
name: dnd-narrative-planning
description: Narrative planning for the STRIKE D&D campaign in Notion. Brainstorm story direction (campaign throughline, arc beats, villain plans, faction moves, session scene ideas) that stays continuous with established canon, or find the gaps in the DM Hub and DM Secrets. Use when the user asks for plot or story ideas, arc or campaign planning, what an NPC or faction does next, or what is missing or unexplained in the campaign. Not for processing a session transcript or building a session prep page.
metadata:
  short-description: Brainstorm campaign narrative that stays continuous with Notion canon
---

# D&D Narrative Planning

A brainstorming partner for the DM. It reads the campaign in Notion, then helps build the narrative **skeleton**: where the story is going and why. Ideas are built in chat, question by question. The DM pastes what they keep into Notion. **This skill never writes to Notion.**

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
- **Paste-in blocks:** when the user keeps an idea, give it in `templates/paste-block.md` format so they can paste it into Notion.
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

Campaign Ideas holds only undecided or unrevealed plans. When an idea looks decided as true (the user says "yes, that's what's happening"), ask: "Make this canon? It moves to DM Secrets." Only on a clear yes, give two paste-in blocks: the text to add to DM Secrets (matching that page's existing sections and style), and the entry to remove from Campaign Ideas. Without a yes, the idea stays intent.
