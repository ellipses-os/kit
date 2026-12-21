# Changelog

## 0.6.1 (2026-12-21)

- Open Loops HQ results now keep the text to paste apart from notes meant only for the person. The worker prompt (`tasks/open-loops-worker.md`) adds a `notes` field and narrows `detail` to what the person acts on; the app build (`build/BUILD_YOUR_DESKTOP.md`) shows notes in a separate box that Copy never takes, copies only a highlighted part when there is one, and skips auto-refresh while text is highlighted; the chat skill keeps notes outside the copy block. Why: Copy took the private notes along with the reply, so they had to be deleted by hand and could be sent by mistake.
- Upgrading from 0.6: replace your worker prompt with the new text (bump its version, then have everyone press "Update my worker"), and re-upload the `open-loops-hq` skill. Built your app already? Paste the new "Results" line from `build/BUILD_YOUR_DESKTOP.md` into the chat that built it.

## 0.6 (2026-12-21)

The month after 0.5, from the same build: who owns what, a desktop to say yes from, and a harder edge around email.

- Lanes: `learn/13-lanes.md` and a new section 0.2 in `configure/COMPANY_RULES.template.md`. Each kind of work has one owner and one lead; a run drafts, tasks and nudges only inside its person's lane and lists the rest as "{Lane}: with {lead}". Cross-lane asks go lead to lead, red alerts go to every owner the same day, a Readouts folder carries one lane's analysis to another's lead, and an optional spending line says what needs more than one owner's yes.
- The desktop: `learn/14-the-desktop.md`, the `open-loops-hq` skill (`skills/open-loops-hq/`), `build/BUILD_YOUR_DESKTOP.md` and `tasks/open-loops-worker.md`. Say "Sweep" in any chat for a board of quick wins, items others are waiting on, calls only you can make and parked ideas. Buttons add lines to one batch and one Send works it. The app version is one shared page with private per-person storage that starts an on-demand task in each person's own account, with a build paste, gates (including a privacy test with a second person) and the worker prompt.
- Autopilot (optional): `learn/15-autopilot.md`. Drafts an owner clears by number in a live chat, sent with the send-draft tool so replies stay threaded, and a go-ahead after a set number of working hours for reversible asks in the asker's own lane, both fenced, paused by any owner's word, and listed every week. Started as a two-week trial in the original build.
- Email that holds up: `learn/16-email-that-holds-up.md`. Send-tool locks (outside the named live-chat exceptions, the only send is a person's own brief; reply and forward blocked org-wide; no self-addressed brief drafts), a body check before every send or draft, two drafting routes (the mail provider's connector, or an optional connector platform on each person's own account that keeps replies threaded, attachments intact and outside pictures out), chat replies as copy blocks with a link, an optional customer-batch exception through a helpdesk (live chat only), and ten house habits the final pass removes.
- Company rules template: the sections above, plus a write-access line for connectors that can change a system (live chats only), the parked-ideas record, a board-privacy line, and the on-demand worker.
- `learn/10-what-broke.md`: new tables for lanes and autopilot, email, and the desktop. `learn/questions.md`: six new questions (41 to 46). `build/SELF_CHECK.md`: send-tool and lane checks. `build/BUILD_THIS_FOR_YOUR_ORG.md` asks about lanes and send locks in the interview.

### Upgrading from 0.5

You don't need to rebuild. In this order:

1. Lock the send tools and add the body check to your company rules (section 7). Do this first if your team drafts email.
2. Add the house habits to section 10.
3. If you have more than one area of work, write your lanes into section 0.2 and run a week before you judge them.
4. Upload the `open-loops-hq` skill and start a pinned "Sweep / Open Loops HQ" chat.
5. Optional, later: the drafting route through a connector platform, customer batches, the desktop app, autopilot.

Have your rules editor make each change and bump the version, as usual.

## 0.5 (2026-11-17)

- Training: `build/BUILD_YOUR_COURSE.md`, a paste that turns the chapters and your own company rules into a short course (lessons with scenarios, an "explain it like I'm five" fold, a quiz per lesson, a final check, optional tracking), plus what worked in the original build's course. `learn/questions.md` is a starter bank of 40 questions with answers, reasons and sources.
- First week: `build/FIRST_WEEK.md`, a day-by-day checklist for the owner after setup, and what helped adoption.
- House style: `build/MAKE_IT_LOOK_GOOD.md`, how the original build got polished, on-brand pages, briefs and reports from every person's Claude, and a paste that fills your brand file, draws your logo as inline markup, sets roles and builds the brand skill.
- `README.md` and `learn/09-training.md` point to the new files.

## 0.4.1 (2026-11-16)

- Commercial license requests now go to info@ellipsesapp.ai.

## 0.4 (2026-11-15)

- License: the kit is now CC BY-NC-SA 4.0, with an added permission to use it for your own organization's internal work, including at a for-profit company. Selling it, bundling it into a paid product, or charging others to set it up needs a commercial license. The scripts stay MIT, and the writing-cleanup skill stays CC BY-SA 4.0. See `README.md` and `NOTICE`.

## 0.3 (2026-11-15)

- License chosen: CC BY-SA 4.0 for everything except the scripts, MIT for `tools/`. `LICENSE` now holds the full CC BY-SA 4.0 text, `tools/LICENSE` the MIT text, and `README.md` and `NOTICE` say how to credit the kit.
- Name: the kit is now the Ellipses OS kit.

## 0.2 (2026-11-15)

- One loop, one tracker, in full: a new procedure file, `configure/LOOPS.template.md` (append-only open-loops document, line formats, what closes a loop, what a person can say, a one-time backlog cleanup and an end-of-week audit). The company rules, the brief, debrief, agendas and refresh templates and the self-check now read it.
- Old setup text: the company rules can quote and override outdated lines in people's pasted setup, so nobody has to re-paste.
- Team rituals (optional): `learn/11-team-rituals.md`, with `tasks/lane-board.md` (a weekly board of project lanes, blocked first, built from lane status comments), `tasks/monthly-all-hands.md` (a monthly page from live data, numbers only as exceptions, managers write their own sections) and `tasks/pilot-review.md` (measures after each pilot meeting and a final run that applies a decision rule written in advance).
- Publish or hold: `learn/12-publish-or-hold.md` and `tasks/reference-refresh.md`, a weekday run that publishes facts it can prove at the source and holds everything else on a branch for the page's owner.
- Meetings: an approved-notetakers line, and a reminder that platform transcript defaults may not reach older recurring meetings.
- Clock: runs check that the previous run finished, since an outage can end a run with nothing produced while the scheduler shows success; people, not chats, start and pause scheduled tasks.
- `learn/10-what-broke.md`: new rows for the failures above and a "Sites and pages" table.
- `ellipses/`: checked against ellipsesapp.ai again.

## 0.1 (2026-11-15)

First version, for early readers before public release.

- `README.md`: what the kit is, who it's for, what you need, setup time, the Claude features it relies on with links checked Nov 15, 2026, and the "as is" and "not affiliated" lines.
- `learn/`: eleven short chapters, from the parts of the system to the failures behind each rule.
- `configure/`: templates for company rules, personal rules, brand rules, project instructions, organization instructions and the data source map.
- `build/`: the owner's one-paste build, a per-person setup paste, and a self-check paste.
- `tasks/`: prompt templates for numbers, agendas, morning brief, midday refresh, evening debrief, send check and weekly update, each with the same safety limits.
- `skills/`: receipts-gate, a brand skill template, and writing-cleanup (CC BY-SA 4.0, adapted from Wikipedia's "Signs of AI writing").
- `ellipses/`: a short description of the live meeting co-pilot, checked against its public site on Nov 15, 2026, and a link to it.
- `tools/privacy_scan.py`: a scan for emails, phone numbers, long IDs, money amounts and your own list of names, to run before you share your filled-in files.
- `LICENSE`: placeholder until a license is chosen.
