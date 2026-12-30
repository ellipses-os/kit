# Changelog

## 0.8.1 (2026-12-29)

What the original build learned in the five days after 0.8. No new chapters, and nothing to rebuild.

- Alarms that get noticed (`learn/03-daily-rhythm.md`, section 9): when a warning deserves its own email, and the rules that keep it from being ignored. New, and not yet run in the original build.
- Connectors in scheduled tasks (section 9): a task made before a connector was added doesn't have it.
- Data sources (`configure/DATA_SOURCE_MAP.template.md`): name the store or region in every pull, count records by their own ID, note how far behind a tool runs, and check a starting figure two ways.
- Tools with seats (section 1): who may connect a tool whose plan covers named people, and where its findings may go.
- Email through a connector platform (`learn/16-email-that-holds-up.md`, section 7): pass the thread ID on every edit.
- Runs: `tasks/morning-brief.md` can pick out one useful alert from a sender you filter; `tasks/reference-refresh.md` checks that an item's public page is live.
- `learn/10-what-broke.md`: eight new rows. `learn/questions.md`: two new questions (57 and 58).
- The front page, chapter pictures and film links from Dec 24 are now in the download too.
- Dec 30: a new front page and [home page](https://os.ellipsesapp.ai) that start with the problems this solves. The rules and templates didn't change.

### Upgrading from 0.8

1. Added a connector since you set up your scheduled tasks? Open each task that needs it, check that it's listed, and read its next run to confirm it worked.
2. If you draft through a connector platform, add the thread ID line to your rules (section 7).
3. Add "Connectors in scheduled tasks" (9) and, if they fit, "Alarms" (9) and "Tools with seats" (1).
4. Optional: add the alert line to your morning brief prompt, and the live-page check to your refresh.

## 0.8 (2026-12-24)

What the original build added in the three days after 0.7: a faster, more useful Open Loops HQ, one acting lead per readout, links on every handoff, an honest rule for sizing competitors, one standard model for scheduled tasks, meeting-page additions, and an optional way to let named people change ad campaigns through Claude.

- Open Loops HQ, second version (`tasks/open-loops-worker.md`, `build/BUILD_YOUR_DESKTOP.md`, `skills/open-loops-hq/SKILL.md`, `learn/14-the-desktop.md`):
  - Two sweeps. Quick tops up a board whose last full read is under a day old: it carries items and recommendations over, matched by title, reads only what's new with an hour's overlap, and picks up what time alone adds. Full puts the list on the board first, then fills in recommendations, with up to a set number of read-only helpers. Two sweeps can't overwrite each other.
  - Only the sweep's own sources count toward a full read.
  - Questions: an item whose call turns on something only the person knows carries the one question that would settle it, with an Answer it button.
  - Four boxes (optional): the same items sorted into Do now, Schedule, Hand off and Drop or park, by a written rule, with the one item to start with and an off switch.
  - Getting around: jump bar, Back from Claude, Tick off, a button key, and picks kept across sweeps.
- One acting lead per readout (`configure/COMPANY_RULES.template.md` 0.2, `learn/13-lanes.md`, `tasks/morning-brief.md`): a readout's second line names the one person who acts on it, the line travels with it, and everyone else's Claude treats it as reading material. Plus how to make a weekly readout get read.
- Handoffs carry their link (section 7, `learn/16-email-that-holds-up.md`): the destination's name, its link and the exact text, and "link not found" instead of a guess.
- Estimates about other companies (section 1, `configure/DATA_SOURCE_MAP.template.md`): a traffic or revenue estimator shows direction, never size; a platform's own report replaces it where both exist.
- Model and effort (section 9): one standard model for scheduled tasks; move one lower-stakes task first when a new model comes out, and retest old settings.
- Meeting pages (`learn/11-team-rituals.md`, section 12): big news first, bright spots without spin, a sourced thank-you, presenter stand-ins, and the prompt size limit.
- Changing ads safely (`learn/18-changing-ads-safely.md`, section 0.1, optional): writers and approvers, approval codes tied to one campaign and amount, a claim-and-log gate, monthly caps, previews and a second yes for any spend increase, scheduled runs that only propose, a daily check of every write, and an optional desk app with a master switch. Plus what a review caught before launch.
- `learn/10-what-broke.md`: nine new rows. `learn/questions.md`: six new questions (51 to 56).
- Later the same day: a new front page, pictures in chapters 0, 1, 3, 4, 5 and 14, and links to the films. No rule, prompt or template changed, so there is nothing to upgrade.

### Upgrading from 0.7

1. Open Loops HQ app: load the new worker prompt (it adds placeholders `{MAX_FULL_ITEMS}` and `{MAX_HELPERS}`), have your rules editor review it, then build the two sweep buttons, Answer it and, if you want it, the Four boxes tab, from the updated design list in `build/BUILD_YOUR_DESKTOP.md`. Each person clicks Update my worker once. Chat board only: upload the updated skill.
2. Rules: add "One acting lead per readout" and the Readouts folder wording in Routing rule 1 (0.2), "Handoffs carry their link" (7), "Estimates about other companies" (1), the model line and the on-demand worker's two sweeps (9), and, if you use them, Bright spots and Thank-yous (12). Add the readouts lines to each morning brief prompt.
3. Ad writes: only if you want them, and only after reading chapter 18. Everything else stays read-only.

## 0.7 (2026-12-21)

The hub, and how to host internal pages for your company only. Earlier releases had the run that keeps a reference page current, but not the step that builds the page or puts it online privately.

- The hub: `learn/17-the-hub.md` and `build/BUILD_YOUR_HUB.md`. A paste that interviews the owner about what the team looks up every day, then builds one internal site with a page per item (products, clients, accounts or projects), a "What's new" page, an optional figures card with a context line, copy blocks for customer-facing answers, and an `ops/` folder holding a facts register, the runbook, held changes, a changelog and receipts. It fills in `tasks/reference-refresh.md` for the hub and walks the owner through hosting. No figures go on the hub until it passes the outside check.
- Hosting: `build/HOST_IT_PRIVATELY.md`. Three paths (a repository with a host and a sign-in gate, a shared document, or a Claude artifact shared with your organization), step by step for the first, a section on closing the gaps around the gate (the host's own addresses, requests sent straight to the host, old deploys), a host-side check that requires the gate's signed token, and curl checks a browser can't fool. Why: in the original build, the host's main-branch address served the hub's home page, figures included, to anyone who had the address.
- Course tracking: `build/BUILD_YOUR_COURSE.md`, step 4, option c, now describes automatic tracking based on the original build's: a private sheet, a small web-app script reached only through a host function that passes the gate's verified address, results each person saves in their browser from day one, an admin page where managers see their own reports, and manager sign-offs. The tracking question now comes before the build. Lessons can carry an optional video.
- `tasks/reference-refresh.md`: checks every fact in the facts register every run, writes a "What's new" line per published change, and sets each page's "Checked" date even when nothing changed, outside the caps.
- `learn/10-what-broke.md`: four rows on sites and the hub. `learn/questions.md`: four new questions (47 to 50).

### Upgrading from 0.6 or 0.6.1

1. Already host an internal page anywhere? Run the commands in "Checks" (`build/HOST_IT_PRIVATELY.md`) today, before anything else. If any fail, add the host-side check and delete the older deploys.
2. Already run `tasks/reference-refresh.md`? Paste the new SWEEP and PUBLISH sections into your task and bump its version.
3. Want a hub? Run `build/BUILD_YOUR_HUB.md` in a new pinned chat. If you already have a reference page, give the chat its repository and it will build around it.
4. Want automatic course tracking? Host the course with Path A, then run step 4 of `build/BUILD_YOUR_COURSE.md` again and pick option c.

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
