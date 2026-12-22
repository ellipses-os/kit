# The hub

A hub is one internal site where the team checks the current state of what it works on: each product, client, account or project, with its status, its latest decisions and, if you choose, a few figures. A weekday run keeps it current. `learn/12-publish-or-hold.md` covers how that run decides what to publish. This chapter covers what to put on the hub, what to keep off it, and what went wrong in the original build.

## What it's for

Three jobs:

1. **One answer to the daily questions.** Is it in stock, did the price change, what did we decide, what do we tell a customer. Each answer sits on one page with its source and the date it was checked.
2. **A shared reference for everyone's Claude.** Briefs, agendas and drafts read the hub and stop contradicting each other.
3. **A record of change.** The "What's new" page lists every change the run made, newest first. People who were out for a week read that page and they're caught up.

## What goes on it

- The items the team looks up, one page each, in the order people think about them.
- On each page: status first, then figures (if any), then what's coming, then what to tell a customer, then history.
- Figures only with a source and a data-through date on every line, plus a line of context on what's behind them.
- Guides and playbooks the team uses, as pages inside the hub.

## What stays off it

- Anything on the "never in a shared document" list in `08-privacy-zones.md`: pay, performance, HR, legal matters, separations, one-to-one content, leave reasons, owner money, vendor pricing the readers shouldn't see.
- Customers' personal details (names, emails, order numbers). Customer issues go on the hub in aggregate only.
- Figures the sign-in gate's audience shouldn't see. Everyone the gate lets in sees every page.
- Opinions and debates. The hub records decisions once they're made, with who made them and where.
- Facts with no system behind them. If nothing owns a fact, the run can't check it, and it goes stale.

## The rules that make it work

- **One editor.** One chat changes the hub's structure; the weekday run refreshes its facts. Everyone else sends asks.
- **The source lives in a repository** (or a document with version history), never only on the host.
- **Check everything, every run.** The facts register lists every fact and how to check it. The run never guesses which pages need a look.
- **Show the last check.** A page's date is the last time the run checked it.
- **Held zones stay held.** Customer-facing copy, regulated claims, pricing policy and policy lines go to a branch for a person, however sure the run is.
- **Private before figures.** No figures until the hub passes the checks in `build/HOST_IT_PRIVATELY.md`.

## What broke in the original build

| What happened | What we changed |
|---|---|
| A "current as of" date three weeks old sat at the top of the "What's new" page, and people assumed the whole hub was stale | Pages show the last check, not the first draft |
| Figures on a launch page jumped, and people read it as demand. It was a batch of review units | Every figures card carries a context line on what's behind the numbers |
| The hub was edited from more than one place, and the live version didn't always match the last build | One editor chat; everyone else sends asks; the live version is stamped in the page and checked before each change |
| A drag-and-drop deploy hung halfway and left the live site half-updated | Deploy from the repository only, after the first deploy |
| The host's own branch address served the full home page, figures included, with no sign-in. A redirect script in the page didn't stop it | A host-side check that answers only on your own address and only with the gate's signed token, old deploys deleted, and curl checks, not a browser |
| A weekly refresh that only swapped a few facts let pages drift between runs | A weekday run at full depth, a facts register, and every fact checked every run |
| Links to playbooks and tools opened separate pages, and people lost the menu | Every guide the team uses is a page inside the hub |

## Build it

`build/BUILD_YOUR_HUB.md` builds the first version with you. `tasks/reference-refresh.md` keeps it current. `build/HOST_IT_PRIVATELY.md` puts it online for your company only.
