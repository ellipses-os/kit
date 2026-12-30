# The daily rhythm

Five runs make a weekday. Times below are examples; set your own in the company clock (`07-company-clock.md`).

<img src="https://raw.githubusercontent.com/ellipses-os/kit/main/.github/images/hero-still.webp" alt="Example company clock: numbers at 5:30 am, agendas at 6:00, morning brief at 7:00, your board all morning, a midday refresh any time, evening debrief at 4:30 pm." width="100%">

## Numbers (early morning, organizers and owners only)

Yesterday's numbers from every source on the data map, checked before they're written, with a chart against a baseline. A number that fails a check is left blank with the reason. Writes to the owner's storage and, if you want, a copy to the shared folder for people who don't run their own. Sends nothing to anyone else.

## Agendas (before the first meeting, meeting organizers only)

For each of today's meetings the person organizes: one shared agenda and one set of private notes. The shared agenda folds in the "what I'd add" files teammates' runs left in the shared folder, and credits each contributor by name. Two-person meetings never go in the shared folder (see `08-privacy-zones.md`).

## Morning brief (start of the workday, everyone)

Everything since the last debrief: new mail, chat, transcripts, task changes. It reconciles the person's open loops, lists what they owe and what they're owed, links today's agendas, and ends with a coverage line that names every source it read and every source that failed. It goes to the person by email, with a link to a private page version that adds charts.

## Midday refresh (by hand, anytime)

The whole day rebuilt as of that minute. Read only: it records nothing and closes nothing. Useful before a meeting or after a long call.

## Evening debrief (end of the workday, everyone)

Closes loops that have evidence, drafts the messages the person owes (oldest first, a fixed cap per run), drafts nudges for things owed to them that are past due, writes "what I'd add" files for tomorrow's meetings they don't run, and appends new facts to their working notes. On the last workday of the week it carries one list of stale items for the person to keep, close or drop.

## Send check (twice a day)

Runs the receipts gate on every open draft and emails the owner only when something needs a fix or is on hold. See `04-receipts.md`.

## Weekly team update (once a week)

One run that turns the week's task-board movement into a status update for the team meeting. This is the one run that may post for a person, and only for its owner, who edits it before the meeting.

## When something needs its own alarm

A brief is good at telling you about your day. It's a poor place for a warning, because a warning at the bottom of a long email reads like everything else in it. In the original build, the low-stock warning had no message of its own, and an item got close to running out while its status still said "OK".

Give something its own email only when a missed day costs money and someone can still do something about it. Then hold the alarm to these rules:

- **One problem per email.** The subject names the thing, the place and the date it goes wrong. It's never folded into a brief.
- **No date means no.** An order, a delivery or a fix with no confirmed date counts as not coming. That "OK" counted stock that was on order with no ship date.
- **Only something written clears it.** A confirmed ship date, a tracking number, a system that shows it done. "I'm on it" doesn't.
- **It repeats on a schedule you set:** the day it appears, then weekly, then every workday once the last day to act is close.
- **Three emails at most,** worst first, with any others listed in the last one. More than that and people stop opening them.
- **It says so when all is well.** One line a week with how many things it checked and how many it couldn't read, so silence never means the alarm is broken. A partial read never reports "all clear".
- **One alarm for each problem.** Once the new one has run clean for two weeks, take the old warning out of the brief.
- **Review it after a month.** If more than one in four was a false alarm, change the thresholds or turn it off.

Like every run, it emails only its own person. If two people need it, each runs their own copy, and the rules say which one acts.

The original build wrote these rules on Dec 29, 2026 and had not yet run an alarm built on them, so treat the numbers as starting points.

## What every run does, without exception

- First line: append "started" with the time, the rules versions it read and its prompt version to the owner's runs log.
- Last line: append "finished" with coverage and links to its outputs.
- Times come from a clock tool or the date command, never from Claude's own sense of time.
- Email only the owner. Anything for anyone else is a draft.
