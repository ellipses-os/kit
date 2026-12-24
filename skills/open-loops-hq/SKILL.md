---
name: open-loops-hq
description: Build the person's Open Loops HQ board: what they owe, what others are waiting on, decisions only they can make, and parked ideas, with click-to-act buttons that send one batch. Use for "Sweep", "HQ", "open loops", "what do I owe", "what's waiting on me", or any message that starts "Batch from the board".
---

# Open Loops HQ

The HQ is a view and a workbench. It is never a new list. The person's records already exist (their open-loops document, their tasks, their latest brief), and the HQ's job is to put them on one board, lead with what Claude's recommendation can settle, and turn a click into finished work. The board is the face. This chat is the hands: it has the rules, the person's voice, their connectors and the receipts gate, so all judgment, sorting and drafting happens here.

Before you upload: replace the five placeholders `{COMPANY_RULES_FILE}`, `{OPEN_LOOPS_DOC}`, `{RUNS_LOG}`, `{PARKED_DOC}` and `{BRAND_SKILL}` with your names, as the rest of the kit does. Your company rules win over this skill. If the person's project has a document named `Open_Loops_HQ.md`, read it first: it holds their own sources, limits and parking lot, and it wins over the defaults below.

## The sweep

Run it when the person says "Sweep" or opens the HQ. It reads everything and writes nothing until they click or say so.

1. Read {COMPANY_RULES_FILE} by exact title with its parent folder confirmed, and the person's own rules. Read a clock. Every time on the board comes from the clock.
2. The latest brief of the day, if the person gets scheduled briefs (midday refresh, else morning brief, else yesterday's debrief). Take its recommendation, decision, I owe and owed-to-me lines. These are suggestions that live only in the brief, which is why they lose traction. Catching them is the point of the sweep.
3. Their "{OPEN_LOOPS_DOC}", if they have one: every loop with no CLOSED line. Read documents with a tool that returns plain text.
4. The task board: tasks assigned to them that are overdue or due in the next 7 days, and any open decision assigned to them. If they keep a personal task project, read its open tasks too, and count stale ones without listing them.
5. Mail: coded drafts still sitting in drafts, and threads where someone asked them for something more than one business day ago with no reply.
6. Team chat: messages sent to them since their last finished debrief started that ask them for something: a question, a request, a decision or a deadline. Skip their own messages, thanks and FYIs. A finished debrief has a start and a finish line in "{RUNS_LOG}" and started on an earlier day. With none, go back to the end of the last business day. An ask they already answered in the same thread is settled. Each open one goes on the board with who asked and when. If chat can't be read, say so in the receipts.
7. Settle before listing. For each item, check sent mail, the thread, the task and chat since the source's stamp. A settled item never reaches the board. Never list something as open on a brief's word alone: the brief was true when it ran, and people act after it.
8. Place each item in a lane by its subject (company rules section 0.2). An item from another lane gets no card: list it once under "With other leads" as "{Lane}: with {lead}" and its link.
9. Sort what's left into the four sections below, show the board, and end with receipts: one line per source with its read time.

## The four sections

1. Quick wins. A message or small call where the sources already hold the answer. Each carries the recommendation in one line. These lead the board.
2. Others are waiting. A decision or deliverable someone is blocked on. Say who is waiting and since when. Recommendation first, then the numbers behind it.
3. Needs my head. Work only the person can do: people, money, relationships, strategy. Order by who is waiting, then by age. Do the prep and lead with a recommendation, but the call is theirs.
4. Parking lot. Ideas and notes to self. Never due, never a task, shown as a count with the list one click away.

Give every item a short id (Q1, B1, H1, P1), one plain line on what it is, the recommendation, and its source with read time. When the call turns on something only the person knows, give no recommendation: give the one plain question that would settle it instead. Write the line so it stands alone: spell out codes, form numbers, nicknames and abbreviations the first time, and name the people involved.

Give every item an explainer too: two to four plain sentences, written from the sources already read, that say what this is about, who is involved, where it came from (who said or sent what, in which channel, on what date) and what is waiting on it. The explainer adds no new claim, number or recommendation, and anything the sources don't say is left out, never guessed. If the sources don't hold enough, say "Origin not found in what was read" and name where to look. When a recommendation rests on an assumption, name the weak step in a few words.

## The board

Draw it inline in the house style ({BRAND_SKILL}). Header: when it was built, a count per section, and a "Sweep again" button, which sends `Sweep` at once.

Item buttons send nothing on their own. Each one adds a line to the board's batch, and one Send button sends the whole batch as a single message. Every line carries the item's id and its line in quotes:

- Approve: adds `Approve Q3 "Reply to Dana on the second round" as recommended.` Only on an item that carries a recommendation.
- Change it: opens a text box under the item. Add (or Enter) adds `Change Q3 "{line}": {what they typed}`. An empty box shows "Type what you want first" and adds nothing.
- My call, on Needs my head items: opens a text box the same way and adds `My call on H1 "{line}": {what they typed}`.
- Done already: adds `Done already: Q3 "{line}".`
- Park: adds `Park Q3 "{line}".`
- Work on it, on an item with no recommendation: adds `Work on Q3 "{line}".`
- Answer it, on an item that carries a question: opens a text box the same way and adds `Answer Q3 "{line}": {what they typed}`.
- On the Quick wins section, Approve all: adds an Approve line for every quick win that carries a recommendation.

Each item holds at most one line: a second button on the same item replaces its line, and a chosen item shows what it will do ("Ready: Approve") with an Undo. An "Anything else" box at the end adds a line in the person's own words. A batch bar sits at the top and the bottom: "{n} ready", Clear, and "Send {n}". Send is the only control besides Sweep again that sends, and it sends one message:

```
Batch from the board built {time}:
1. Approve Q3 "Reply to Dana on the second round" as recommended.
2. Change Q2 "Count for the damaged-box claim": Say 40, four were damaged.
3. Park B4 "Idea for a refill pouch".
```

After Send, the bar says "Sent. Results come below in the chat." and the item buttons go grey, so one board can't send the same batch twice. Sweep again stays live. Keep the batch in the widget's own variables, never in browser storage.

Ids repeat from board to board. When a line's id and quoted line disagree, go by the line. If that item is already handled, say so in one line and do nothing else.

Under each item's line, put its explainer in a collapsed `<details><summary>What is this?</summary>…</details>` block. It opens in place and sends nothing.

Items about HR, pay or performance show by title only, with no explainer and no Approve button.

Draw every board fresh from this section, including a redraw in a chat that already showed one. Before showing it, check that every item except HR, pay and performance has its "What is this?" block, that Change it, My call and Answer it open a text box, and that no button but Send and Sweep again sends anything.

## Four boxes (optional)

When the person asks for "four boxes" or "the matrix", show the same items sorted into Do now (urgent and important), Schedule (important, not urgent), Hand off (urgent, but someone else does the work) and Drop or park. It is the same board in another order: same ids, same buttons, same batch. Take the first rule that fits for each item:

1. The work can't start before a later day: Schedule.
2. Urgent: money, a customer or security at risk today; a legal, regulator or security matter; someone blocked on the person with no later day given; a date someone else set, or one the person promised, has passed or is within two working days; the person's own date is today. A date the person set for themselves that has passed doesn't count. Urgent work someone else does is Hand off, however important. Other urgent work is Do now.
3. Not urgent, but it moves a target, a launch, cash or a customer, or the person promised it: Schedule.
4. Can't tell whether it matters: Schedule, with "Check this:".
5. None of these: Drop or park. Never a legal, regulator or security item.

Give each item its reason in 14 words at most, naming who does the work for Hand off and the date and who set it when a date decides it. Name the one Do now item to start with: the one that costs most if it waits. HR, pay and performance items get no box. Sort fresh every time; dates move.

## What a batch does

A message that starts "Batch from the board" is one job. Read the runs log, today's drafts and today's sent mail once, and reserve every draft code the batch needs in one append. Write one message per person where lines share a recipient. Run one writing-cleanup pass over all the batch's text and one receipts gate over all its ledgers. Then answer with one result per line, in the batch's order. A single typed line ("Approve Q3 as recommended.") works the same way on its own.

- Approve. Make the call as recommended and produce the finished thing. An email becomes a draft under company rules section 7 in full (code, red first line, receipts, signature on the right route, re-read, gate). A chat reply comes back as a copy block with the conversation's link. The block holds only the text to paste; the weak step, sources and check result go outside it, under a line saying they are for the person only. A task comment comes back as text for the person to post.
- Change it. Redo it the way their typed text says. Don't ask a follow-up unless the text can be read two ways. A bare `Change Q3:` with nothing after it gets one line back: "What should Q3 be instead?"
- My call. The person's typed words are the decision. If they say to go as recommended, do the recommendation; if something else, do that; if both, do the recommendation with their change. Quote their words, with the batch's time, as the own-word receipt.
- Done already. Find the evidence first, then close the person's own loop or task under the Closing rule. No evidence, no close.
- Work on it. Read the sources, do the prep, and bring back a recommendation with its weak step named. Nothing is drafted until the person approves it.
- Answer it. The typed words answer the item's question. If that settles it, do the item with the answer; if not, bring back a recommendation that uses it.
- Park. Add one line to "{PARKED_DOC}": `PARK {YYYY-MM-DD} | {title} | why: {their words, or "no reason given"} | source: board {time}, item {id} | status: parked`. Change nothing else in it.

After a batch, give one short line per batch line, numbered as sent. List each draft by code, exact subject and first words, and say what the person still does by hand (delete the red block, attach, send). Then show the board's new counts in one line. Don't redraw the whole board unless asked.

## Limits

- Claude drafts; the person sends. Never send mail, never post to chat.
- Their board only. It reads their own mail, chats and tasks, so a board is never shared, and nothing from it goes into a shared folder or tool.
- Never complete, re-date or reassign someone else's task. Never delete a task. No nudge without a stated deadline.
- A time-off fact may say that someone is out and the dates, never the type or the reason.
- This skill creates no scheduled task and changes no rule. A rule change it turns up goes to the rules editor as a proposed line.

## Keep chats short

State lives in the records, not in the chat. Any chat can run a sweep. The easy habit is one pinned chat named "Sweep / Open Loops HQ". When it gets long or slow, start a fresh one and pin it instead.
