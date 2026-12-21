# Autopilot (optional)

Once the system runs smoothly, the slowest step is often an owner who approves things. Every draft waits for that owner to press Send, and every teammate's question waits for their answer. Autopilot loosens both, inside fences, so the company doesn't sit in a holding pattern when one person is busy.

In the original build this started as a two-week trial approved by all the owners, with a review date set before it began. Start yours the same way.

## Three kinds of an owner's work

Sort what reaches the owner into three kinds:

1. Claude just does it: the prep, the drafts, the lookups. This was already true.
2. Claude decides and the owner clears it in one word: the cleared list, below.
3. Stays with the owner: people, money commitments, relationships, strategy.

## Cleared lists

In a live chat, Claude may send drafts the owner clears by number from a list in that chat. All of these hold:

1. Each item is a coded draft under the normal draft rules, and its last receipts check passed on its current text.
2. The list shows each item on one line: code, recipient, subject, the call made.
3. The owner clears items by number in their own words ("send 1 to 9, hold 4"). Claude sends only the items named, copies those words into the runs log, removes the red block in one logged write, checks that the text is the checked text with only the red block gone, sends the draft itself with the send-draft tool (never reply or forward, so a reply stays in its thread), reads the sent copy back and logs it. Held items stay drafts.
4. Scope is narrow. Never: a message to a co-owner, customers, someone else's outside thread, people, pay or HR, spending that needs more than one owner's yes (`13-lanes.md`), legal or regulatory steps, red alerts, or the first message in a sensitive thread. When unsure, the item stays a normal draft.
5. Live chat only. A scheduled run can build the list but never sends from it. The board app never sends.
6. Pause. Any owner who says "pause autopilot" stops cleared sends the same day. Drafts only, until they agree to resume.
7. Weekly check. The week's last debrief lists every cleared send and every go-ahead, and makes a draft to the other owners carrying that list.

## The go-ahead rule

When a teammate asks the owner for a decision in the task board, with their recommended call and why, and a set number of working hours pass with no answer (for example, 4 working hours on weekdays), they make their call, post "Proceeding with {call}" on the task, and do it.

It covers only a step that can be undone, sits in the asker's own lane and spends nothing that isn't already approved. It never covers an ask with no recommendation, people, pay or HR, customer-facing claims, prices or promotions, legal steps, or anything the rules give to the owners. The owner's briefs list each go-ahead taken, with the link. The owner's Claude never reverses one; it flags it to the owner.

A teammate's Claude may tell its person when an ask of theirs has qualified.

## Before you turn it on

- All the owners agree in writing, with a review date.
- The rules file says exactly what each step covers and what it never covers.
- The send tools are locked down first (`16-email-that-holds-up.md`). Cleared lists are the one place Claude sends a gated draft, so the guard rails around sending have to be in place before it.
- Watch the weekly list. If a cleared send or a go-ahead surprises anyone, narrow the scope before you widen it.
