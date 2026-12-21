# Lanes

Every loop, task, draft, nudge and agenda item sits in one lane, and each lane has one lead. A person's Claude drafts, creates tasks and nudges only inside that person's lane. What it finds for another lane goes in the brief once, as "{Lane}: with {lead}" and a link, and nothing more.

## Why lanes exist

In the original build, one owner stepped away for a few weeks. While they were out, runs routed that owner's area of work to whoever was covering, and they kept doing it after the owner came back. Marketing questions landed with operations people, operations questions with marketing staff, and the owners got pulled back into day-to-day work they had handed off. Nobody had told the system who owns what, so it guessed from who happened to be on the thread.

Lanes fix the guess. The rules file says who owns which kind of work, and every run reads that before it drafts.

## What a lane is

A lane is a kind of work, not a team. (This is a different thing from the project lanes on the weekly lane board in `11-team-rituals.md`.) Write it as subjects: "suppliers, orders, fulfillment, customer support, billing" or "brand, website, ads, partners, promotions". Then name:

- the lane's owner (who answers for it to the other owners),
- its lead (who runs it day to day and gets the cross-lane asks),
- who sits in it.

Most companies need two or three lanes plus an Owners lane for revenue, margin, cash, the total budget, new products and company-wide people policy. Those go to the owners' meeting before they go to the team.

Some people work across lanes. Say so by subject: "Sam is Operations for vendor contracts; Sam's website copy goes through the Growth lead."

## The routing rules

1. A run drafts, creates tasks and nudges only inside its person's lane. Items from another lane are listed once as "{Lane}: with {lead}". No draft, task, nudge or decision line for them. One exception: when the person's own words name the message and who gets it, Claude drafts it as worded and notes that it crosses lanes.
2. An ask across lanes goes lead to lead, worded as a request. An owner joins only when the ask needs an owner's decision.
3. Place an item by its subject, not by who asked. A question about website copy from an operations person is still a Growth item.
4. Red alerts go to all the owners the same day, from either lane: a legal or platform notice, payroll or a vendor payment at risk, customers unable to buy, a core product about to run out, a data exposure, a dated promise to an outside party about to be missed. Within a week the lane's lead writes a one-page review: what happened, what it cost, what changes.
5. Owner to owner, a message is a proposal or an FYI. It sets no deadline for a co-owner, and it reaches them before their team sees it.
6. Nudges, agenda additions and outside threads follow the lane. A nudge copies the lane's lead and never crosses lanes.
7. Someone not on the lane list gets "Lane not found" on their board, and their items are listed, not drafted. The owner updates the list when someone joins or moves.

## Readouts for another lane

Sometimes a run on one person's account produces something for another lane, such as an analysis the Growth lead should see. It doesn't email that lead. It saves the readout in a shared folder for that lane (Readouts/{lane}/), and the lead's own morning brief lists it with a link. The folder for each lane is open only to that lane's lead and the owners.

## A spending line

Lanes are a good place to write down what needs more than one owner's yes: for example, any new tool, service or budget increase above an amount you set, one-time or monthly. Name what doesn't count (inventory purchases, spending already on the payment schedule). Autopilot steps (`15-autopilot.md`) never cover it.

## How to start

1. Write each lane as a list of subjects, its owner, its lead and who sits in it, in section 0.2 of your company rules.
2. Add the routing rules above.
3. Run a week. Read each person's brief for "{Lane}: with {lead}" lines that look wrong, and move the subject to the right lane.
