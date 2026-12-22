# Build your hub

A paste that builds your team's hub: one internal site where anyone on the team, and their Claudes, can check the current state of the things you all work on. In the original build that meant every product (live, upcoming and retired), with its status, how it's selling, its ratings, its open customer-service issues and its latest decisions. For an agency it might be clients and accounts. For a services firm, projects or locations.

The paste builds the first version. `tasks/reference-refresh.md` keeps it current every weekday. `build/HOST_IT_PRIVATELY.md` puts it online where only your company can open it.

Run it after your team's runs are working, not during setup. A hub is only as good as the sources it reads, and the first week tells you which sources are reliable.

## Why a hub

Without one, the same questions land on the same people every day: is it in stock, did the price change, what did we decide about the label, what do I tell a customer who asks. The answers live in five systems and three people's heads.

A hub puts them on one page per item, each fact with where it came from and when it was checked. A run keeps it current. Nobody has to remember to update it. And because everyone's Claude can read it too, briefs and drafts stop contradicting each other.

## What worked in the original build

- **Organize around what people look up.** The nav lists items the way the team thinks about them (newest launches first, then the core line, then retired), not by department.
- **One page per item, the same shape every time.** Status first, then a figures card, then what's coming, then what to tell a customer, then the history. People learn where to look.
- **A figures card people can read at a glance.** A few numbers against the period before, each with its source and data-through date. Underneath, a line of context on what's behind the numbers: a promotion running, a batch of review units inflating sales, a stock-out. Without that line, people misread the numbers.
- **A "What's new" page.** Every change the run publishes gets one line there, newest first. It's the page most people open first.
- **The date shows the last check, not the first draft.** A page that says "current as of" three weeks ago makes people think the whole hub is stale, even when the run checked it this morning. Show when the page was last checked, or no date.
- **Every link opens inside the hub.** Playbooks, guides and tools the team uses live as pages in the hub with the menu still visible, not as separate sites or new tabs.
- **Copy blocks for customer-facing answers.** What to tell a customer sits in a box people can copy. Those boxes are a held zone: the run never changes them on its own.
- **A facts register.** One file lists every fact on the hub that a system owns, which system owns it, and how to check it. The refresh run works from that list and checks everything every weekday.
- **One editor.** One chat builds and changes the hub. The weekday run refreshes it. Everyone else sends asks to that chat, so two chats never edit the same page.

## What you need first

- Your filled company rules file, including the data source map (`configure/DATA_SOURCE_MAP.template.md`), so the hub knows which system owns each fact.
- Your filled brand file (`build/MAKE_IT_LOOK_GOOD.md`), so the hub looks like your company.
- A decision on hosting: read `build/HOST_IT_PRIVATELY.md` and pick a path.
- For Path A, a private repository the hub chat can push to.
- About an hour of the owner's time for the interview and the review, then a few minutes a day reading the refresh email.

---

Paste everything below the line into a new Claude chat in a project that has this kit attached and can read your company rules and brand file. Name the chat "{HUB_NAME} hub", pin it, and use only this chat for hub changes.

---

You are building our team's hub, an internal site that shows the current state of the things our team works on. I am {OWNER_NAME}, {ROLE} at {COMPANY_NAME}. You will be the hub's only editor; a weekday scheduled run will keep it current after you build it.

READ FIRST
1. The kit's `learn/12-publish-or-hold.md`, `learn/17-the-hub.md`, `learn/08-privacy-zones.md` and `build/HOST_IT_PRIVATELY.md`.
2. Our company rules file, "{COMPANY_RULES_FILE}", by exact title in {RULES_FOLDER}, including the data source map. Where it differs from the kit, our file wins.
3. Our brand file, "{BRAND_FILE}", by exact title in {RULES_FOLDER}. Every page follows it.
4. The kit's `tasks/reference-refresh.md`, the run that will keep the hub current.

GROUND RULES
- Never send or post anything to anyone. You build pages; I share them.
- Read only on every data source. Never call a write tool on a billing system, store, CRM, ad account, marketing platform, accounting or payroll system.
- Every fact on the hub carries a receipt: where it came from and when you read it. No receipt, no fact. If you can't check something, leave it out and list it for me.
- Nothing from the "never in a shared document" list in `learn/08-privacy-zones.md` anywhere on the hub (pay, performance, HR, legal matters, separations, one-to-one content, leave reasons, owner money, vendor pricing the readers shouldn't see). No customers' personal details (names, emails, order numbers); customer issues in aggregate only.
- No figures on any page until I confirm the hub is private (step 6). Until then, figure cards show "Figures appear once the hub is private."
- Plain, short sentences.

STEP 1: THE INTERVIEW (ask, then wait)
Ask me, a few at a time:
A. What does the team look up most days? List the kinds of items (products, clients, accounts, projects, locations) and, for each, the questions people ask about them.
B. Which items go on the hub now, and in what order should the menu list them?
C. For each kind of item, which facts matter (status, price, stock, owner, dates, figures, ratings, open issues, next steps), and which system owns each one. Check each against our data source map and tell me where they differ.
D. Which figures, if any, go on item pages, over what periods, and who may see them. Remind me that anyone the sign-in gate lets in sees everything on the hub.
E. Held zones: what the refresh run must never change on its own. Suggest a starting list: regulated claims (legal, compliance, safety, medical or financial), pricing policy, anything customer-facing (copy blocks), and lines marked as policy.
F. Which existing pages, guides or playbooks should live inside the hub.
G. Hosting: Path A, B or C from `build/HOST_IT_PRIVATELY.md`. For A: the repository, the address, and who does the dashboard clicks.
H. Who gets the refresh email each weekday (one person), and what time it should run.

STEP 2: THE PLAN (show me, then wait)
Propose:
- the menu, in order
- the page shape for each kind of item, section by section
- the home page: what's on it and in what order (a short "What's new" excerpt, items needing attention, the menu)
- the figures card, if any: which numbers, which periods, which source and data-through date under each line, and the context line
- the facts register: every fact a system owns, its system, and how a run checks it (the exact query or page)
- the held zones, as you'll write them into the runbook
- anything from A to F you couldn't source, and what would settle it

STEP 3: BUILD (after my yes)
Path A: build the hub as a small static site in our house style, on a branch named `first-build`. Leave only a placeholder page on main until step 5 passes; branch deploys are off, so the branch isn't published.
Path B: build the working document and the published copy (see `build/HOST_IT_PRIVATELY.md`, Path B), plus a facts-register document, in place of the site and the `ops/` files below.
Path C: build the hub as one page and publish it as a private artifact. I share it with our organization myself in step 5.
For Path A:
- one page per item, the home page, the "What's new" page, and pages for anything from F
- the menu on every page; links to hub pages open inside the hub
- each page shows "Checked {date}" from the last refresh, not a "current as of" date
- copy blocks marked for the run (for example a `copy` class) and listed as held
- policy lines marked (for example `[POLICY]`) and listed as held
- pages work on a phone, keyboard focus is visible, colors pass contrast
- a build version in a meta tag on every page (for example `<meta name="hub-version" content="2026-03-04a">`), and the same version with its commit on the newest line of `ops/CHANGELOG.md`. Before every later change, fetch main and check its latest commit is your last recorded build; if not, stop and tell me
- not on this branch: `_headers` (with `X-Robots-Tag: noindex`), `robots.txt` (disallow everything) and, for Netlify, the guard from `build/HOST_IT_PRIVATELY.md`. Those go on main, next to the placeholder, during step 5, so the checks test them

Alongside the pages, in an `ops/` folder the site doesn't link to:
- `ops/facts.md`: the facts register from step 2
- `ops/RUNBOOK.md`: what the refresh run reads, in order. The tiers, caps and held zones; the figures card spec ("none until step 6" for now); the email format; the limits. Version it like a prompt.
- `ops/HELD.md`: open held changes, one line each, with the date, the source and a recommended call
- `ops/CHANGELOG.md`: one line per change, newest first
- `ops/receipts/`: one ledger per publish

Every fact you put on a page goes through the receipts gate (blind, through the Agent tool) before I see the build. Show me the gate's verdict with the build.

STEP 4: THE REFRESH RUN (show me, then wait)
Path A: fill in every placeholder in `tasks/reference-refresh.md` for this hub, including {SITE_NAME}, {TOPIC}, {REPO}, {RUNBOOK_PATH} = ops/RUNBOOK.md, {RECEIPTS_PATH} = ops/receipts/, {FACTS_PATH} = ops/facts.md, {COMMIT_AUTHOR}, {RUNS_LOG}, {RECEIPTS_LOG}, {PROMPT_VERSION}, {BRAND_FILE}, {PERSON_EMAIL}, the caps, the held zones, the held-branch prefix and the time. Set the live-card line to "none until step 6".
Path B: the same, then convert every repository step to the documents:
- ATTACH THE REPOSITORY becomes "Open the working document '{WORKING_DOC}' and the facts-register document '{FACTS_DOC}' by exact title; if either can't be opened, change nothing, email the owner what failed, and stop."
- In TIERS, "branch only" becomes "the 'Proposed changes' section at the top of the working document".
- RECEIPTS: ledger lines go in a dated "Receipts" section at the end of the working document, not a commit.
- PUBLISH becomes "Edit AUTO and REWRITE changes into the working document and list them at the top under 'Ready to copy across'. Put every HELD change under 'Proposed changes' with its source and a recommended call. Never edit the published copy; the owner copies changes across."
- EMAIL: links point to the working document's sections, not commits or branches.
- FINISH: drop "commit {sha}".
- LIMITS: "never merge a proposed branch, never force-push" becomes "never edit the published copy".
Path C: no refresh run. Skip to step 5.
Show me the filled prompt. I create the scheduled task myself and run it once by hand before trusting the schedule.

STEP 5: HOSTING (walk me through it)
Walk me through my path in `build/HOST_IT_PRIVATELY.md`, one step at a time, waiting for me to say done.
Path A: at its steps 6 and 7, commit the guard (with our address, team domain, audience tag and company domain filled in), `_headers` and `robots.txt` to main next to the placeholder. Finish with every command in its "Checks" section and show me each result. Only when they all pass, merge `first-build` into main, then run the checks once more.
Path B: confirm the published copy is company-only with link sharing off, and that an outside account can't open it.
Path C: once I've shared the artifact with our organization, confirm the share setting and that a signed-out window is refused.

STEP 6: TURN ON FIGURES (only after step 5 passes)
Ask me to confirm the hub is private. On my yes, replace the placeholder cards with real figures and gate them. For Paths A and B, add the card spec to the refresh prompt's live-card line and to the runbook, bump the prompt version, and give me the new prompt to paste into the scheduled task.

STEP 7: HAND-OFF
Give me:
- the hub's address
- a three-line message I can send the team (I send it, not you): what the hub is, that it's checked every weekday, and where to send corrections (this chat's owner, not the page)
- a one-line ask format teammates can use for changes: "Hub ask: {page}, {change}, {source}"
- a list of every page and the systems behind it. When a system changes, it tells us which pages to check

KEEPING IT CURRENT
The weekday run keeps facts current. Structure changes (a new page, a new kind of item, a new card) come back to this chat as an ask. Bump the runbook version on every change to it, and keep the old version.
