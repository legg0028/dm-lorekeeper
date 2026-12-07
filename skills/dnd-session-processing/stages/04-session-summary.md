# Stage 4 - Session summary

**Goal:** Assemble the whole-session summary from the locked scenes and get explicit approval.

**Needs:** Locked scenes (`02-scenes.md`), conflict resolutions (`03-conflicts.md`).
**Produces:** `04-summary.md` (format: `templates/session-summary.md`), with the DM-only list and private moments list, marked approved.
**Done when:** The user types `SUMMARY FINAL`.

## Steps

1. Build the summary **only** from the locked scene records and the user's resolutions. Add nothing new. If something seems missing, ask; do not fill it in.
2. The summary page is player-visible, so it holds party knowledge only. For a private moment, the summary says only that it happened; the details go in the private moments list.
3. Start with an **Overview** of no more than 5 sentences, above the scenes: where the party went, what mattered most, and where things stand at the end. Write it last, from the finished scene sections. Keep it player-visible.
4. Keep the scene structure. Each scene becomes a short section, in order, with its heading. Major scenes get more space; minor scenes get a line or two.
5. Build the **Open threads** list from the scene records. There are no separate "Key discoveries" or "Character moments and decisions" sections.
   - Each open thread is a top-level point.
   - Nest each discovery (plain sentence, as in the scene records) and each character moment or decision under the thread it bears on. If one bears on two threads, put it under the main one only.
   - Put threads that closed this session under "Resolved this session", with what closed them nested.
   - Put anything that matters but fits no thread under "Not tied to a thread". Keep this short. If it grows long, ask whether a thread is missing.
6. Below the summary, list:
   - **DM-only** (for DM Secrets, stage 8; not saved to the summary page).
   - **Private moments** (for player journals, stage 9; not saved to the summary page), each with the PC and the details.
7. Present everything. Then ask 2 to 4 numbered questions about the whole session, for example:
   - Does the emphasis feel right? Is anything given too much or too little weight?
   - Is there a thread that runs across scenes that should be called out?
   - Is anything in the DM-only list actually known to the players, or the reverse?
8. Revise. Each time the summary or a list changes, show the full revised version.
9. Ask the user to reply `SUMMARY FINAL` to approve. Save `04-summary.md` with the approval noted.

## Approval rules

- Approval is the exact phrase `SUMMARY FINAL`, typed by the user in the current conversation. "Final", "approved", "looks good", and similar words are not approval. Scene locks are not approval.
- `SUMMARY FINAL` approves the summary and both lists together.
- If the message containing `SUMMARY FINAL` also asks for changes, or anything changes later, apply the changes, show the revised version, and wait for `SUMMARY FINAL` again.
- A summary saved in an earlier conversation still needs `SUMMARY FINAL` in the current one.

## Do not

- Do not write to Notion. That starts at stage 5.
