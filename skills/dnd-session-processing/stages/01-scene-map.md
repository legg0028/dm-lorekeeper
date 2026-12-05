# Stage 1 - Scene map

**Goal:** Agree with the user on the list of scenes, in order, before writing any detail.

**Needs:** The transcript. Optional: session number, date, who was present.
**Produces:** `01-scene-map.md` (format: `templates/scene-map.md`).
**Done when:** The user confirms the scene map.

## What a scene is

A scene is a continuous stretch of play in **one place, with one set of people, around one activity**. Start a new scene when any of these change in a meaningful way:

- The location (they leave the inn, enter the sewers).
- Who is present (the party splits, an NPC joins or leaves).
- A time jump (the next morning, after a long rest).
- The focus (the conversation ends and a fight starts).

Small moves inside one place (walking to the bar) do not start a new scene. A party split creates parallel scenes; number them in the order they were played and mark them as parallel.

## Steps

1. Read the whole transcript before proposing anything.
2. Note basic facts the user may need to confirm:
   - Session number NN and its Arc (see `shared/campaign-structure.md`, "Session pages").
   - Date, players and characters present, and absent characters.
   - Which PC each speaker plays. Work it out from the transcript; ask when unclear.
   - Name fixes: match names to the index in `shared/linked-pages.md` and fix obvious speech-to-text misspellings of listed names. List the fixes in one line. Ask only when two pages could match.
3. Split the transcript into scenes. For each scene record only:
   - Number and short heading.
   - Where.
   - Who was present (PCs and NPCs).
   - When, relative to the previous scene, if known.
   - One-line gist of what happened.
   - Transcript anchor: a timestamp or the first few words of the scene, so the user can find it.
   - Confidence: `clear` or `tentative`, with a reason when tentative.
4. Also list, separately:
   - Out-of-character talk that matters. Out-of-character talk is not a session event, except DM rulings and retcons.
   - Parts of the transcript you could not follow (crosstalk, poor audio, missing chunks).
5. Present the scene map. Do not write scene detail yet.
6. Ask the questions below, in one batch of 3 to 6, choosing the ones that matter for this transcript.
7. Revise the map from the answers. Repeat steps 5 to 7 until the user confirms it.
8. Save `01-scene-map.md`.

## Questions to ask

Pick from these, and add specific ones for this transcript:

- Is the order right? Did anything happen in a different order from how it was played or recorded?
- Are any boundaries wrong? Should any scenes be merged or split?
- Is any scene missing, such as something that happened off-mic, between sessions, or in a side chat?
- Did anything in the transcript not actually happen in the game (retcon, joke, rules rewind)?
- Which scenes matter most for the campaign? Which are minor and need only a line?
- For tentative scenes: where were they, and who was there?

## Do not

- Do not summarise events in detail. One line per scene.
- Do not use campaign pages to fill gaps.
- Do not move on until the user confirms.
