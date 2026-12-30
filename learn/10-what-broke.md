# What broke and what we changed

Every rule in this kit came from a failure. These are the general lessons, without the company details. If you skip a rule, read its row first.

## Rules and versions

| What broke | What changed |
|---|---|
| Several chats each produced a "latest" rules file | One editor, a version on every change, the file in the shared folder is the file |
| A chat found an archived rules copy by a name search and quoted it as current | Archive readable by the owner only; runs find the rules by exact title and check the parent folder |
| The rules file was missing for a few minutes during a swap, and a run started in that gap | Install the new file before archiving the old one |
| Many rules versions in one evening; nobody could tell which runs had picked up which | Every run logs the version it read; a change isn't done until the log shows it |
| The rules file grew until every run spent a long time reading it | Prune regularly; move procedures to their own files |

## Runs and the clock

| What broke | What changed |
|---|---|
| Runs stopped at an approval prompt nobody was there to click | Each scheduled task set to approve automatically; the first run of each one checked by hand |
| A run building a page stopped on a script that read a file from disk, even with automatic approval | Pages built with Claude's file tools; code only for calculations |
| A tool left at "ask" was simply missing from an unattended run | Allow the few tools runs need (email the owner, save a file); leave the rest at "ask" |
| The scheduler fired late, and a backup check built a second brief | "Not yet fired" means wait; backup watchdogs removed |
| A clock change moved one person's debrief out of their workday | Debriefs use each person's own time zone name |
| Run logs carried times ahead of the real clock | Every stamp comes from a clock tool |
| A task created through a different screen ran without a model set | Check every new task's settings after creating it |
| A service outage ended a run in seconds, and the scheduler still showed success | The next run checks for the previous run's finish line and says when it's missing |
| A chat couldn't fire or pause a scheduled task | A person presses Run now and pauses tasks; plan the handover for it |
| Rapid automated searches tripped a site's rate limit | Space requests out, cap them per run, and stop the moment a check appears; never try to get around it |
| A search of a downloaded document found nothing because the text came back encoded | Read documents with a tool that returns plain text; "not found" in undecoded text is no answer |
| The low-stock warning lived inside a daily brief, and an item got close to running out while its status said "OK", because the status counted stock on order with no ship date | A warning that costs money gets its own email, and no date means not coming (`03-daily-rhythm.md`) |
| A scheduled task couldn't use a connector added after the task was created, and turning the task on again didn't add it | Create the task again, check that it lists the connector, turn the old one off, and read the first run to confirm the connector worked |
| An inbox filter that skipped a noisy vendor also skipped its one useful kind of alert | One separate search for that alert's exact subject; the sender stays filtered everywhere else |
| A daily run couldn't save one of its files because it was over the storage connector's upload limit | Split large files before saving, and check the saved sizes |

## Drafts and sending

| What broke | What changed |
|---|---|
| Two chats handed out the same draft code within a minute | Reserve the code in the log, read it back, then create the draft |
| Sent and deleted drafts were reported as still owed and rebuilt | Match drafts by draft ID; read the whole thread; three exits |
| A sent email still carried its receipts block | Receipts always at the very top in red; an evening leak check |
| A draft said "it's on your calendar" before the invite existed | The gate treats "on your calendar" and "posted" as system-state claims that need the system |
| A handoff went to a teammate as an open question | Make the call, show the logic, one chance to redirect |
| The mail connector rewrote links into redirect links on save | Accepted as is; a redirect isn't a fix |
| Editing a draft dropped its attachment | Runs never write to a draft with an attachment |

## The task board

| What broke | What changed |
|---|---|
| A run overwrote task descriptions with its evidence | Evidence goes in comments, never the description |
| Half the tasks a Claude created were messages or waits that a draft already covered | A task only for real work or a decision; messages are tracked by their drafts |
| Two Claudes created the same task for one person a minute apart | Only the owner's own Claude creates the owner's tasks |
| Claude-made due dates turned guesses into overdue counts | A due date is a date a human said, or none |
| New tasks piled into one section of a project | Read the sections and pick the right one |
| A brief listed a task as overdue that was finished days earlier | Overdue lists come from a fresh query of incomplete tasks in the same run |
| A chat tried to complete a task a run had already closed, and doubled the evidence | Read a task's state before touching it |
| Comments saying "draft ready" reached people with no context | No "draft ready" comments; codes stay in the owner's runs log |
| People's pasted setup text still told their runs to make a task for every request | The rules quote each old line and override it; nobody re-pastes |
| Runs were refused when completing tasks, and the block came from a permission check, not the task board | Refused completions go to LOOKS DONE; a rules file can't override a safety check |
| A hold on assigning teammates parked their work on the sender | Turn assignment rules on deliberately, with a one-time handover |
| Proven work stayed open because the proof was worded differently | A run closes its own person's task on any linkable evidence, and lists it |

## Meetings and privacy

| What broke | What changed |
|---|---|
| One-to-one files sat in a folder the whole team could read | Two-person meetings never go in the shared folder |
| Two write-ups of one meeting made the same task twice | Action items come from one verbatim transcript only |
| A notetaker joined late and missed the start | Use the next transcript source for the part it missed, and say so |
| The video platform's new transcript defaults didn't reach recurring meetings created before they were set | Organizers turn transcription on in each recurring series; the rules fix the order of records |
| Unapproved notetaker apps joined meetings from several people's accounts | One short list of approved notetakers |
| Summaries were quoted as if they were what people said | Quotes and tasks come from verbatim transcripts; summaries are named as summaries |
| "Most senior attendee builds the agenda" left two Claudes building | A named stand-in rule, and a check for an existing agenda before building |
| A connector meant for the owner alone went on the whole team's list | Lock owner-zone connectors at the tool level and say so in the rules |

## Receipts

| What broke | What changed |
|---|---|
| Wrong claims reached a person, and none was arithmetic: a deal's terms taken from a message, "pushed live" repeated without checking, a run reporting it posted when it had only drafted, a rule quoted from memory | Receipts with five classes, the instruction rule and a blind gate |
| A disagreement went to the owner before anyone asked the system | Escalation order: ask the system first |
| A checker read an archived rules file and passed a stale rule | The checker follows the same exact-title, parent-folder lookup |
| A figure for a team page was counted twice and the gate caught the difference | Every figure on a shared page goes through the gate, even ones that look obvious |
| A starting figure was too high because the tool listed one review once for every size of the product | Count records by their own ID, and check a starting figure two ways before measuring against it (`configure/DATA_SOURCE_MAP.template.md`) |
| A connector opened on another country's store by default | Every pull names its account, store or region |

## Sites and pages

| What broke | What changed |
|---|---|
| Large sites can exceed what a chat can upload | Keep sites in a repository and deploy from it |
| A reference page went stale between monthly edits | A weekday run publishes proven facts and holds the rest (`12-publish-or-hold.md`) |
| A monthly meeting deck kept showing an old figure and covered numbers nobody acted on | A monthly page built from live data, numbers only as exceptions (`11-team-rituals.md`) |
| A drag-and-drop deploy hung halfway and left a site half-updated | After the first deploy, every change goes through the repository |
| An item was taken off the online store and the hub kept calling it on sale, because the run read only its stock | The run also checks that the item's page is live |
| An old "current as of" date at the top of the hub made people think every page was stale | Pages show the last check, not the first draft (`17-the-hub.md`) |
| A jump in a launch's figures was read as demand; it was a batch of review units | Every figures card carries a line of context |
| The host's own branch address served the hub's home page, figures included, with no sign-in | A host-side check that answers only on your own address and only with the gate's signed token, old deploys deleted, tested with curl (`build/HOST_IT_PRIVATELY.md`) |

## Lanes and autopilot

| What broke | What changed |
|---|---|
| While one owner was away, runs routed his area's work to whoever was covering, and kept doing it after he came back | Lanes: each kind of work has one owner and one lead, and a run drafts only inside its person's lane (`13-lanes.md`) |
| Opening a lane's readouts to more people raised the question of who acts on them | One acting lead per readout, named on its second line; everyone else's Claude treats it as reading material (`13-lanes.md`) |
| A weekly competitor report went to one inbox and most issues were never opened | Lead with one move, verified sources first, a team copy in the lane's Readouts folder, and a standing item on the owners' agenda |
| Every draft and every teammate's question waited on one busy owner | An optional autopilot trial: drafts he clears by number, and a go-ahead after a set number of working hours, both fenced and listed weekly (`15-autopilot.md`) |

## Email

| What broke | What changed |
|---|---|
| A scheduled run sent a reply to an outside vendor, with a teammate copied and the receipts block on top | The only send is a person's own brief to that person; reply and forward are blocked org-wide |
| Runs with no send tool saved their briefs as drafts addressed to their owners | A run with no send tool logs "email not sent" instead of saving a self-addressed draft |
| A brief went out with a body that was only a file-handle string | A body check before every send or draft call, and a read-back after |
| Reply drafts quoted partners' own logos back to them many times over, and the quote came back on every save | A reminder on the red line to remove outside pictures last, and an optional drafting route that doesn't quote them |
| Chat has no drafts Claude can fill, so chat replies were described instead of written | Every chat reply comes as a copy block with a link to the conversation |
| Nobody can approve hundreds of single customer emails, and early batches went out from an account outside the rules | Customer batches through a helpdesk: saved list and template, samples approved, 2 first, then batches of 20, every ticket tagged |
| Drafts carried the same lead-ins, labels and closers in every message, which gave away who drafted them | House habits, removed by the final writing pass |
| Editing a reply through the connector platform dropped it out of its conversation | Pass the thread ID on every edit, and check it on the re-read (`16-email-that-holds-up.md`) |
| People hunted for the right chat to paste a note into, and sometimes picked the wrong one | Handoffs carry the destination's name, link and the exact text; a chat link comes from search, never from memory |

## The desktop

| What broke | What changed |
|---|---|
| Suggestions that lived only at the bottom of a brief lost traction | A sweep that catches them and puts them on one board with a recommendation each (`14-the-desktop.md`) |
| A first HQ page only copied prompts into a chat, and people found typing "Sweep" faster | The page was retired; the chat board became the default |
| A result's Copy button took the private notes along with the reply, so they had to be deleted by hand and could be sent by mistake | Results keep the paste text and the person's notes in separate fields; Copy never takes the notes |
| Approving several items in a chat meant typing and scrolling back for each answer | Buttons add lines to one batch; one Send works the batch; the app shows each result on its item |
| A sweep that worked out every recommendation took about ten minutes, and the board showed nothing until it was done | Two sweeps: Quick tops up a recent board in one and a half to four minutes; Full puts the list on the board first and fills in recommendations after |
| One sweep logged a repository it couldn't reach as a failed source and another didn't, so the same board was a full read once and not the next time | Only the sweep's own sources count toward a full read; anything else an item depends on goes in that item's weak step |
| Items whose call turned on something only the person knew sat with no recommendation and nothing to press | The item carries the one question that would settle it, with an Answer it button |
| Boards past 25 items were hard to move around | A top bar with jump buttons, a Back from Claude list, Tick off, a button key, and picks kept by title across sweeps |

## Ad accounts

| What broke | What changed |
|---|---|
| A review of the ad desk app before launch found approvals trusting the page's idea of who was signed in, an approval code not tied to its campaign or amount, and no OK needed to undo someone's change | Every change and approval checks the writer's own login; a code is tied to one request, campaign and monthly amount; undoing someone's change asks who gave the OK (`18-changing-ads-safely.md`) |
| Open budgets added up far above the new monthly caps, so on day one the app would have refused every turn-on and raise | Reconcile open budgets with the caps before moving the master switch past Pause only |

## Not yet solved in our build

Name these in your own rules if they bite you.

- Long-running chats can still drift from the rules; restart long work in a fresh chat with a handoff note.
- Times written by runs can still run a few minutes ahead of the clock, even when told to read a clock; the gate compares stamps with the real time.
- A promise made in person is invisible until someone logs it.
- Some chat systems don't expose direct messages to Claude; a brief that claims chat coverage should say what it could and couldn't read.
- Members' task prompts lag the current templates; the rules file overrides them, but a quarterly refresh is cleaner.
