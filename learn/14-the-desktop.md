# The desktop: Open Loops HQ

Up to version 0.5 the system worked like a command line. You read a brief, then typed "approve 3" or "send the draft to Dana" back into a chat. It worked, but things that lived only at the bottom of a brief lost traction, and every yes cost a typed sentence.

<a href="https://os.ellipsesapp.ai/#board"><img src="https://raw.githubusercontent.com/ellipses-os/kit/main/.github/images/board.webp" alt="The board with made-up items: answers picked on five items, one Send, and the results coming back." width="100%"></a>

[Click through an example board](https://os.ellipsesapp.ai/#board), or [watch the film](https://os.ellipsesapp.ai/videos/open-loops-hq.mp4) (two minutes).

Open Loops HQ is the desktop on top of it: one board showing what you owe, what others are waiting on and the calls only you can make, with Claude's recommended next step on each item. You click, the work happens, and nothing new is tracked. The board reads the records the system already keeps.

## What's on the board

Four sections, in this order:

1. Quick wins. A message or small call where the sources already hold the answer. Each carries the recommendation in one line. These lead, because they are the easiest to clear.
2. Others are waiting. A decision or deliverable someone is blocked on, with who is waiting and since when.
3. Needs my head. Work only you can do: people, money, relationships, strategy. Claude does the prep and leads with a recommendation, but the call is yours, and it takes a typed word, not just a click.
4. Parking lot. Ideas and notes to self. Never due and never a task, shown as a count with the list one click away.

Every item has a short ID, one line that stands alone (codes and nicknames spelled out, people named), the recommendation, its source with a read time, and a "What is this?" fold that explains in two to four sentences where the item came from. Items about HR, pay or performance show by title only.

Items that belong to another lane (`13-lanes.md`) don't get a card. They go in a short "With other leads" list at the bottom.

## Where the board comes from

A sweep reads, in this order: the latest brief of the day, the person's open-loops document, their open tasks, coded drafts still in their drafts folder, emails asking them for something unanswered for more than one business day, and chat messages that ask them for something since their last finished debrief. Then it settles each item before listing it: it checks sent mail, the thread, the task and chat since the source's stamp. A settled item never reaches the board. Never list something as open on a brief's word alone; the brief was true when it ran, and people act after it.

## The buttons

Item buttons send nothing on their own. Each one adds a line to a batch, and one Send button sends the whole batch as a single job.

| Button | What it adds to the batch |
|---|---|
| Approve | Do the recommendation as written. Only shown when there is one. |
| Change it | Opens a text box; your words say what to do instead. |
| My call | On Needs my head items; your typed words are the decision. |
| Done already | Claude looks for evidence and closes the loop only if it finds some. |
| Park | Moves the item to the parking lot with today's date. |
| Work on it | On an item with no recommendation yet: Claude does the prep and brings one back. |
| Answer it | On an item where the call turns on something only you know: the board shows the one question, and your answer settles it or shapes the recommendation. |
| Close all (app) | On the "Looks settled" list: closes each item whose evidence the sweep found. |

A batch is worked as one job: one pass to hand out draft codes, one message per person where items share a recipient, one writing cleanup over all the text, and one receipts check over all the ledgers. Then one result per line comes back: "Draft ready #1215-03", "Reply ready to paste", "Closed with evidence", "Parked", or "Held: {why}" with the question that would let it finish.

Each result keeps two things apart: the text you act on (a reply to paste, a recommendation) and notes meant only for you (the weak step, sources, the check result). Copy takes only the first, so a note never ends up in someone's inbox.

The board never sends. Approve on an email makes a coded draft; you still press Send.

## Two ways to run it

### In a chat (start here)

The `open-loops-hq` skill draws the board inline in any chat when you say "Sweep". The easiest habit is one pinned chat named "Sweep / Open Loops HQ". Say "Sweep" there, or press "Sweep again" on the board, whenever you want it refreshed. When the chat gets long or slow, start a fresh one and pin that.

This works on a phone and needs nothing installed. It is also where HR, pay and performance items get worked.

### As an app (once the chat board is routine)

The app is one shared page for the whole company, installed like a desktop app, with each person's board stored in that page's private per-person storage. Pressing Sweep or Send starts an on-demand task in the person's own account, with no schedule. That task does the sweep or the batch in the cloud, with the laptop closed, and writes the board or the results back into the page. The item updates in place. No scrolling through a chat to find your answer.

In the original build a sweep took two to five minutes and a batch about the same; the first full sweep took about ten.

#### Two sweeps

The app offers two sweep buttons.

- **Quick** brings the list up to date. If the last full read is less than a day old, it carries every item over with its recommendation, drops what's settled, and reads only what's new (with an hour's overlap, so mail that landed during the last sweep isn't missed). It also picks up what time alone adds: an ask that just passed a business day, a task that just came due. In the original build a top-up took one and a half to four minutes.
- **Full** reads everything and works out a recommendation for items that lack one, up to a cap. It puts the list on the board first, so you can start working while the recommendations fill in. In the original build it took about ten minutes.

A Quick sweep on a board whose last full read is over a day old reads everything anyway. Two sweeps can't overwrite each other: each checks, right before it writes, whether a newer one has started, and stops if so.

#### Four boxes (optional)

A tab that sorts the same items into the urgent-important matrix: Do now, Schedule, Hand off and Drop or park, with a one-line reason on each and the one item to start with. Urgent means, for example, money, a customer or security at risk today, a legal or security matter, someone blocked on you, or someone else's date within two working days. Your own missed date doesn't count. Urgent work someone else does goes to Hand off, however important. The boxes are worked out fresh on every sweep, because dates move. In the original build the owner used it alone for a day, then turned it on for the team, with an off switch that hides it at once.

What the app relies on, at the time of writing: pages that can keep per-person private data, that can start the viewer's own scheduled task, and that can be installed as a desktop app. These are newer platform features. Check what your plan offers before you build, and keep the chat board as the fallback.

`build/BUILD_YOUR_DESKTOP.md` is the paste that builds the app, and `tasks/open-loops-worker.md` is the worker prompt it installs for each person.

## Privacy

A board belongs to one person. It reads their mail, chats and tasks, so it is never shared and nothing from it goes into a shared folder or tool. On the app, each person's data sits under their own private path, which other viewers can't read. Two honest caveats to tell your team: the page's owner can usually see who opened the page and when, and a private path is an access rule, not encryption, so a later version of the page published by its owner could change it. Test privacy with a second real person before you roll it out (the build paste has that step).

## Getting around a busy board

Once boards passed 25 items, people lost their place. What helped: a top bar that stays in view with a jump button and count for each section; a bottom bar that follows the batch; a "Back from Claude" list that shows only results still needing you; a "Tick off" that clears a result from the count without closing anything; and a button key that explains every button and color. A new sweep keeps your picks and half-typed text, matched by title, and drops an Approve if that item's recommendation changed.

## Why it took two tries

The first version was a page that only copied prompts into a chat. People found it faster to type "Sweep" in a pinned chat, so the page was retired. What they wanted from a page was the part a chat can't do well: click several items, send them together, and see results land on the item, without scrolling. That is what the app version does, and it went to the whole team only after the owner used it alone for a week and one teammate tested it live.
