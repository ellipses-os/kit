# Build your desktop (Open Loops HQ app)

The chat board (`skills/open-loops-hq/`) is the desktop in its simplest form. This paste builds the app version: one shared page for the whole company, installed like a desktop app, where each person's board lives in that page's private per-person storage and a click starts a background task in their own account. Read `learn/14-the-desktop.md` first.

## Before you start

- Run the chat board yourself for at least a week. The app changes where the board lives, not what it does, so the board itself should already feel right.
- Check what your plan's pages (artifacts) can do. The app needs a page that can: keep per-person private data, start the viewer's own on-demand scheduled task, and be installed as a desktop app. If any of these is missing, stay on the chat board.
- Write down your names for the records it uses: the runs log, open-loops doc, receipts log and parked doc.
- Plan for one owner of the page. Nobody else gets Edit.

## What gets built

| Piece | What it is |
|---|---|
| The page | One shared page. Each person's board, status, batches and settings sit under their own private path. |
| "Set up my board" | A button that creates one on-demand task in the person's own account, named "Open Loops HQ app worker (runs on demand)", with no schedule, and saves its id. |
| The worker | That task. Its prompt is `tasks/open-loops-worker.md`, filled in, held in the page. |
| Sweep and Send | Two sweep buttons, Quick and Full, and a Send button. Each fires the person's task with a job message; the task writes the board or the results back to the page. |
| Four boxes | An optional tab that sorts the same items into Do now, Schedule, Hand off and Drop or park. |
| "Update my worker" | Applies a new prompt version, after your rules editor has reviewed it. |
| Demo mode | `?demo=1` shows made-up items and touches no connector or store. Screenshots for guides come from here. |

## The paste

Open a new chat in your main Claude project, attach this kit, and paste:

```
Build our Open Loops HQ app: one shared page for the whole company, as described in learn/14-the-desktop.md and build/BUILD_YOUR_DESKTOP.md in the attached kit. Read those, skills/open-loops-hq/SKILL.md, tasks/open-loops-worker.md and our company rules ({COMPANY_RULES_FILE}, exact title) first.

Before writing code, read what our pages can do (the platform's capability descriptions for data storage, per-user identity, calling scheduled-task tools, dictation and desktop install) and tell me in plain words: whether a per-person private path exists, whether the page's owner can read it, whether it is an access rule or encryption, and the lowest share level at which a teammate can write their own path. If something the design needs is missing, stop and tell me.

Design:
- One page, me as the only owner. Each person's data under their private path: board, status, batch documents, settings (their worker task's id and prompt version).
- First open: read their settings; with none, look for their task by exact name; with none, show "Set up my board". That button creates the task with no schedule, saves its id, reads it back, and fixes the model and approval setting to what our rules say, or shows the one step the person does by hand.
- Two sweep buttons. Quick fires "job: sweep", "kind: quick", a run id and "home: {their private path}": it tops up a board whose last full read is under 24 hours old, and reads everything otherwise. Full fires "kind: full": it puts the list on the board first, then fills in recommendations, and the page shows them arriving. A card may say "Claude is working out a recommendation" only while that sweep is really running; a "working" status that hasn't changed in 20 minutes is treated as stale, so no card stays stuck. Send writes the batch document first, then fires "job: batch". The page shows status steps as the worker writes them and draws results on each item.
- Board: the four sections and buttons from the skill (including Work on it), a "Looks settled" list with Close all, "With other leads" as a short list, held items show what they need, dictation on the text boxes, a Guide link in the header.
- Questions: an item with an "ask" shows the question and an "Answer it" button, which adds the answer to the batch as a "change" line carrying the question in its "ask" field.
- Getting around: a top bar that stays in view, with a jump button and count for each section and for "Back from Claude"; a bottom bar that follows the batch (picks ready, Send, Claude working, See what's back). "Back from Claude" lists only results that still need the person; the rest fold into Finished. "Tick off" clears a result from the count and writes only to the page's own HOME/ui document. A "Button key" explains every button and color, and each button has a hover tip.
- A new sweep keeps the person's picks and half-typed text, matched by item title. An Approve is dropped if that item's recommendation changed.
- "Go with it" and "Tell Claude what to do" on a result add a free line to the next batch, with what came back quoted as context.
- Four boxes (optional): a tab that sorts the same items into Do now (urgent and important), Schedule (important, not urgent), Hand off (urgent, someone else does the work) and Drop or park. The page sends "boxes: yes" with each sweep, and the worker sorts by the rule in tasks/open-loops-worker.md. A board no sweep has sorted yet opens on the usual list. An off switch in a document only I can write hides the tab for everyone but me at once.
- An allow list of user ids in a document only I can write: stage "owner" (me only), then "testers", then "everyone". The page creates a task for nobody outside the current stage.
- Results: "detail" shows in a paste box with a Copy button; "notes" shows in a separate box marked "For you only. Not copied, don't paste." Copy never takes the notes. If part of the paste box is highlighted, Copy takes only that part. The page's auto-refresh skips a redraw while text is highlighted, so a selection isn't lost.
- Demo mode at ?demo=1. Values from mail, chats and the store are drawn as text, never as markup. The page never deletes a task and declares only the tools it uses.
- The worker prompt is tasks/open-loops-worker.md with our names filled in. Write the filled prompt to a project doc for our rules editor to review. Don't create or edit any task from this chat.

Gates, in order. Stop at any that fails and tell me.
1. Headless tests with the platform stubbed: first open, setup, a Quick sweep on a fresh board and on one over 24 hours old, a Full sweep landing while the person is using the list, the board drawing, every button, typing and picks kept through a redraw, Answer it, a batch written and fired, results in place, a held item staying put, Four boxes on and off, demo mode, six screen widths. Zero console errors.
2. My own proof: I press Full, then, after it has finished, Quick, then send one batch with an email quick win, one Park and one My call. The Full passes only if the runs log's "list on the board" time comes before its finish time. The Quick passes if it kept the Full's recommendations. Check each from the records: the draft exists with its code, red first line and receipts, and its CODE line is in my runs log; one PARK line was added; the decide result quotes my words.
3. Privacy with one second person I name. I share the page with them only. They open it, set up and sweep. Check from my account that their path can't be read, and that their page shows only their board. Note how long their sweep ran and ask how their usage moved.
4. The rules editor has reviewed the worker prompt.
5. I say "release". I share the page with the company.

At release, write a release note: the link, the setup steps with the exact button names, what gate 3 proved about privacy in plain words, timings, known limits and the demo link. Then a one-page guide for the team from demo mode, and a short email draft to the team with the guide link. Claude drafts; I send.
```

## Rules lines to add

The 0.8 company rules template already carries these. If you're upgrading from an earlier version, have your rules editor add them, in its own words:

- Section 9: the on-demand worker as a named kind of scheduled task. One per person, created by the page's Set up button, no schedule, runs on your standard scheduled-task model, start and finish lines in the person's runs log. Its two sweeps, Quick and Full, write nothing to the person's records apart from those lines. It never sends, and no send exception applies to it. Its prompt changes only through "Update my worker" after review.
- Section 4: the parked doc as a named record beside the open-loops doc, owned by the person, never shared.
- Section 10: a person's board is theirs alone: never shared, never written into shared tools, HR, pay and performance items by title only.

## What to tell the team

- What the board saves them, in one line. Lead with that.
- Setup is four clicks: open the link, Set up, Install, Sweep.
- It never sends. Approve on an email makes a draft; they still press Send.
- HR, pay and performance items go to a chat.
- The privacy line as the release note states it, and that the page's owner can see who opened the page.
- Sweeps run in the cloud with the laptop closed and take a few minutes.
- On a phone, or if anything breaks, say "Sweep" in a chat.
