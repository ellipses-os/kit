# Changing ads safely

Everything else in this kit reads your ad accounts and never writes to them. That's the right default. This chapter is for the day you bring paid media in-house and want named people to change campaigns through Claude: pause, turn on, adjust a budget, block a search term. The original build did that for a small marketing team taking the work back from an agency. The rules below are what it put in place before switching on; at the time of writing its desk app was on Pause only, waiting for the agreed start date.

Skip it until you have a reason. A read-only setup with a person clicking in the ad platform is simpler and safe.

## Who may do what

- **Writers.** A short named list (four people in the original build). Each one's scope is written down: one may make any change the team's paid media spec allows; another may build paused, pause, add negative keywords and exclusions, and turn on within an approved budget, but needs an approver's code to raise spend, move money between campaigns or undo someone else's change.
- **Approvers.** Two people at most. An approval code is tied to one request, one campaign and its planned monthly spend, and it works once. A code for a small raise can't be used for a large one. An approver never approves their own request.
- **The platform's own switch.** If the connector you use for writes has a team setting that limits who can turn writes on, use it, and turn writes on only for the named writers. Everyone else stays read-only.
- **Scheduled runs propose and never write.** A morning check can say "pause this", but a person makes the change.

## The gate before every change

Keep one shared change log (a sheet works). Before every change, in this order:

1. Claim the campaign on the log, then read the log again. If someone else claimed it first, stop.
2. If someone else changed that campaign in the last 24 hours, file a request instead. A pause doesn't wait: any writer may pause any campaign at once, and it's still claimed and logged.
3. For an hour after a change, its writer or an approver may correct it, logged against the same change and never above the approved spend. A correction still goes through the claim, the log, and a preview with a second yes if spend would rise.
4. Read the live value and write a pending row (before, intended after, any approval code) just before the change; complete it with the change ID straight after. A row left pending stays open for the daily check.
5. Put back someone else's change only with that person's OK or an approver's, and log who gave it.

## Money

- A monthly cap per platform, signed off by whoever owns the budget, with a date when it must be set again. A Claude refuses any build or raise that would pass it.
- A spending limit set by hand inside the ad platform as the backstop, in case everything else fails.
- A cap on a single raise (20% in the original build).
- Anything new is built paused.
- A change that starts or raises spend is shown as a preview first and runs only on the person's second yes.
- Never delete, never archive, never touch billing.
- While an agency still runs an account, writers only pause or build paused to test, and the first change to an agency's campaign is cleared with the lead first, who tells the agency.
- If a cap has passed the date it was due to be set again, or can't be read, every start and raise is refused until it's set.

## A record you can check

The change log, plus the platform's own log of changes made through the connector. A daily check compares the accounts with both and lists every write it finds; the end-of-week debrief lists the week's writes. If the check ever finds a change that isn't in the log, the owner moves the switch to Off, and nobody writes again until the cause is found.

## A desk app (optional)

Typing every change into a chat gets old. The original build added a desk app: one page for the writers, with tabs for Today (the daily check's findings), Campaigns, Requests, the change log and an "Ask Claude" box. What made it safe:

- The app makes a change itself, through the writer's own login to the ad connector, at the writer's click. It never fires a scheduled or on-demand task to write. A click the writer confirms counts as their live ask, under the same gate and caps. No scheduled run and no Claude clicks a button for anyone.
- Its "Ask Claude" box reads and proposes only. A suggestion opens the same confirm box, and the writer's click does the rest.
- Practice mode by default, per person: real numbers, but changes stay on that screen and vanish on reload.
- A master switch only the owner can move: Off, Pause only, or Full. Off if the setting is missing or can't be read.
- Identity checked by the writer's own login to the ad connector, on every change and every approval, never by the page's idea of who is signed in.
- The order of a real change: login check, switch, change log, claim, re-read, live value, preview and second yes when spend could rise, pending row, change, done row. A clear failure releases the claim. An unclear answer is never retried, and the claim stays open for a person to check.
- Refused in code, not just in the rules: anything but pausing before the agreed start date, budgets over the cap, someone else's campaign within 24 hours, a raise over the single-raise cap, and anyone not on the writer list.
- Approving by click is its own setting, off until the approvers agree to it. Until then, approvals stay as codes in a chat.
- New campaigns are still built from a request in a chat, where the brief and the checks live.

## What the review caught before go-live

A separate review read the app's code against the rules before the switch moved. It found:

- Approvals trusted the page's idea of who was signed in, while real changes checked the login. Both now check the login.
- Approving didn't check the start date, only the switch. It does now.
- An approval code was checked for platform and market, not for the campaign and amount. A small approval would have passed a large raise.
- Undoing someone else's change after 24 hours needed nobody's OK. It now asks who gave it and logs the answer.
- The page quoted the daily check's findings without the acting-lead line (`13-lanes.md`).
- Adding up open budgets the way the app did showed them far above the new caps, so on day one the app would refuse every turn-on and raise. That was the rule working, but it's better found before launch than during it.

## Going live

1. Rules first: who, the gate, the caps, the switch.
2. The owner moves the switch to Pause only.
3. The first real change is a low-risk one: pausing a campaign that has spent nothing. Tell the lead first, and the agency if one still runs the account.
4. Move to Full only after the agreed start date, when the caps and the open budgets agree.

Rules lines: `configure/COMPANY_RULES.template.md`, section 0.1, "Ad account writes".
