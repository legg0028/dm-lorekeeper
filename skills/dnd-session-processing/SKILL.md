---
name: dnd-session-processing
description: D&D session processing for the STRIKE campaign in Notion. Turn a session transcript into a scene-by-scene record, an approved session summary, and targeted Notion campaign updates (summary page, entity pages, DM Hub, DM Secrets, player journals, next-session prep). Use when the user shares a session transcript or summary, or asks to resume any stage of session processing.
metadata:
  short-description: Process D&D sessions scene by scene, then update Notion
---

# D&D Session Processing

This skill is a pipeline of separate stages. Each stage has its own file in `stages/`, a defined input, a defined output, and a clear "done when". Load **only** the file for the stage you are running, plus the shared files it names.

## How to run

1. Work out which stage to start at (see "Starting and resuming").
2. Tell the user the stage name and what you need from them.
3. Open that stage file and follow it exactly.
4. When the stage's "done when" is met, save its output (see "Working files"), tell the user, and ask whether to continue to the next stage.

Do not merge stages or skip ahead. Do not run a later stage's steps early because the information is available.

## Stages

| # | Stage | File | Needs | Produces | Gate to next |
|---|---|---|---|---|---|
| 1 | Scene map | `stages/01-scene-map.md` | Transcript | Confirmed list of scenes in order | User confirms scene map |
| 2 | Scene review | `stages/02-scene-review.md` | Scene map, transcript | One locked record per scene | Every scene locked |
| 3 | Conflict check | `stages/03-conflict-check.md` | Locked scenes, Notion | Conflict list with resolutions, page inventory | All material conflicts resolved |
| 4 | Session summary | `stages/04-session-summary.md` | Locked scenes, resolutions | Approved summary | User types `SUMMARY FINAL` |
| 5 | Summary page | `stages/05-summary-page.md` | Approved summary | Saved Notion summary page | `APPLY`, then page verified |
| 6 | Entity pages | `stages/06-entity-pages.md` | Approved summary | PC, NPC, Place, Organisation, House, Item updates | `APPLY`, then changes verified |
| 7 | DM Hub | `stages/07-dm-hub.md` | Approved summary, stage 6 log | Hub updates | `APPLY`, then changes verified |
| 8 | DM Secrets | `stages/08-dm-secrets.md` | Approved summary, DM-only list | Secrets updates | `APPLY`, then changes verified |
| 9 | Player journals | `stages/09-player-journals.md` | Approved summary, private moments list, scene records | Journal entries | `APPLY`, then changes verified |
| 10 | Next-session prep | `stages/10-next-session-prep.md` | Summary, locked scenes, `Session NN` | `Session NN+1` (copy of `Session NN`, resolved scenes removed, new scenes added) | `APPLY`, then page verified |

Stages 1 to 4 are conversation only. **No Notion writes before `SUMMARY FINAL`.** Reading Notion is allowed from stage 3 onward.

`SUMMARY FINAL` approves the summary only. It does **not** approve any Notion change. Each of stages 5 to 10 works in two halves:

1. **Draft and review.** Read the target pages, draft every change for that stage, and show them to the user in `templates/change-review.md` format. Write nothing.
2. **Apply.** Only after the user replies `APPLY` (see "Review before writing" in `shared/notion-rules.md`), make exactly the approved changes, verify them, and log them.

Also stop and ask when a target, a meaning, or who knows something is unclear.

## Starting and resuming

- New transcript: start at stage 1.
- User names a stage ("just do journals for session 9"): start there. Check that the stage's "Needs" exist. If a need is missing, say which one and ask the user to supply it or run the earlier stage.
- User gives an existing summary: start at stage 3 (conflict check), then stage 4. It still needs `SUMMARY FINAL` in this conversation before stage 5.
- User gives an existing summary that is not final, with a transcript: start at stage 1 and treat the summary as a hint, not a source.

## Working files

Save each stage's output so a later stage, or a later conversation, can pick it up. If you can write files, use `session-work/session-NN/` in the current working directory:

| File | Written by | Template |
|---|---|---|
| `01-scene-map.md` | Stage 1 | `templates/scene-map.md` |
| `02-scenes.md` | Stage 2 | `templates/scene-record.md` |
| `03-conflicts.md` | Stage 3 | `templates/conflict-check.md` |
| `04-summary.md` | Stage 4 | `templates/session-summary.md` |
| `change-log.md` | Stages 5 to 10 (append) | `templates/change-log.md` |

If you cannot write files, put the output in chat under a clear heading so the user can copy it.

When a stage starts, read the working files it needs instead of re-deriving them from the transcript.

## Rules for every stage

- Follow `shared/style.md` for how to write responses.
- Follow `shared/knowledge-categories.md` whenever you record a fact.
- Follow `shared/notion-rules.md` whenever you read or write Notion.
- Follow `shared/campaign-structure.md` for page hierarchy, entity types, and page visibility.
- Use `shared/linked-pages.md` to find pages and to link references to them.
- Links to Notion pages are always hyperlinks `[text](url)`, never Notion mentions (`shared/notion-rules.md`, "Links: hyperlinks, never mentions").
- The transcript and the user's answers are the only sources for what happened in the session. Campaign pages are for checking, never for adding events.
- The user's explicit correction is authoritative for the detail it corrects, and only that detail.
- Ask questions. When unsure about what happened, the order of events, who did what, or whether something matters, ask rather than guess. A wrong confident record is worse than a question.

## Final report

After the last stage you run, give the report in `templates/completion-report.md`, built from the change log, so the user can review the updates in Notion activity.
