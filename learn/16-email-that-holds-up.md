# Email that holds up

Drafting email is where most teams start, and where most of the system's sharp edges are. This chapter collects what the original build learned after the first month of real drafts: how to lock down sending, which route to draft through, what to do about replies, chat and customer batches, and the habits that make a draft read like a person wrote it.

For the day-to-day version, watch [Your inbox, now](https://os.ellipsesapp.ai/videos/your-inbox-now.mp4), four minutes.

## Lock down sending first

The promise is "Claude drafts, people send". Write it into the tools, not only the instructions.

- Outside a few named, fenced exceptions (customer batches below, cleared lists in `15-autopilot.md`), the only send a run or chat makes is the person's own brief, to that person alone. To holds only their address, Cc and Bcc are empty, and the send call never carries a draft ID or a reply ID, because either one turns it into sending a draft or a reply.
- Everything for anyone else is a draft: a new draft, or a reply draft on the thread.
- Block your mail connector's reply and forward tools for everyone in your organization's settings, if your admin console allows it. A reply tool sends.
- A run with no send tool does not save its brief as a self-addressed draft. That draft looks like a send waiting to happen. It logs "email not sent: no send tool" and the next run puts the brief's page link at the top.

Why: in the original build a scheduled run sent a reply to an outside vendor, with a teammate copied and the red receipts block still on top. Another day, runs with no send tool saved their briefs as drafts addressed to their owners.

## Check the body before every write

Before a send or a draft call, check that the body is written out in full in the call: never a file reference, a placeholder or a variable name. It starts with the first line its prompt names, has no template slot left unfilled (such as "{link}"), and contains none of the strings your tools use for file handles. After a send, read the sent copy back. If it arrived empty or wrong, send one corrected copy with "Corrected: " in the subject, and never a third.

Why: one morning a brief went out with a body that was only a file-handle string, and the real one two minutes later.

## Two routes for drafts

### Your mail provider's own connector

It works, with four quirks worth knowing in Gmail at the time of writing:

- A reply draft quotes the whole thread under the new text, pictures included, and rebuilds that quote on every save. Partners can get many copies of their own logo back. When the quoted history carries outside pictures, the red first line adds: "Before sending, as your last step: click X on the {n} pictures at the bottom ({whose})." Any later write brings them back, so the clicks come last.
- Editing a draft drops its attachments. A draft with an attachment is never written by a run or chat; the pending change goes in the brief instead.
- A reply draft is never edited in place; a change makes a fresh reply with the same code, and the old one is retired.
- The connector doesn't add the signature, so it is typed into the body in your house format.

### A connector platform on each person's own account (optional)

The original build added a second route: each person connects their own work mailbox to their own account on a connector platform (it used Composio), as a private connection, never a shared team connection, which would share the mailbox. Their Claude then makes and edits their drafts in live chats through that platform's draft tools. In tests across three mail clients:

- Replies landed in the original conversation with their reply headers intact.
- A reply in a long thread showed none of the picture clutter.
- Edits kept attachments.
- The draft used the person's own mail signature.

Rules for this route:

- Draft, update, get and list tools only. Never the platform's send, reply, forward or delete tools, and never a raw API write.
- A draft is always edited through the route that made it, and its CODE line ends "| via {platform}".
- A reply passes the thread ID and no subject, and a reply draft may be edited in place: Claude reads the full current body and sends it back with only the asked lines changed.
- Pass the thread ID again on every edit. In the original build, an update without it dropped the reply out of its conversation. Check the thread on the re-read.
- After an edit, the re-read must show the same attachment count, or Claude stops and tells the person.
- Everything else in the draft rules still holds: code, red first line, CODE and WRITE lines, the receipts check.
- Scheduled runs stay on the provider's own connector until their prompts are updated and tested.
- Check the platform's current plan limits for each person's volume.

On every route: a reply's subject never changes. Gmail starts a new thread if it does.

## Chat replies are copy blocks

Most chat tools have no draft Claude can fill. So every chat message Claude writes for a person comes as its own copy block, ready to paste, with the recipient or space named above it and a link that opens that conversation. If Claude can't find the conversation, it names it instead of guessing a link. Claude never types into a chat compose box through a browser, because Enter sends. The text follows the same writing and receipts rules as an email, with no red block or code, since the person reads it before pasting.

Briefs that list a chat reply someone owes use the same format, so the reply is one copy and one paste away.

## Handoffs carry their link

When Claude tells someone to paste or take something elsewhere ("paste this into the hub chat", "add this to the task"), the same message gives the destination's name, its link and the exact text as its own copy block, in that order. A note written for another chat starts "Deliver to: {name}, {link}". In the original build, hunting for the right chat cost time and invited pasting into the wrong one.

Two details matter. A link to a Claude chat comes from past-chat search or a list of chat links the person keeps, never from memory; when it can't be found, Claude says "link not found" instead of guessing. And a Claude chat link opens only for its owner, so a teammate gets the document, page or space link instead.

## Customer batches (optional)

Nobody can approve hundreds of single customer emails. If you send one-off notices or a recurring outreach through a helpdesk, allow it as the one named exception to "Claude drafts", and only when all of these hold:

1. It runs in a live chat from the person's company Claude account. Never in a scheduled run or the board app.
2. The list and the template are saved first (the list in a sheet, the template word for word), and the person approves both in that run after seeing the count and at least 5 sample messages.
3. Claude sends 2 first and waits while the person checks them in the helpdesk, then sends the rest in batches of 20 or fewer.
4. Above a size you set, or on sensitive subjects (price, discount, promotion, product claims, anything regulated), the lane's lead also says OK before the first send. Each OK is recorded word for word.
5. Every ticket carries the batch's tag, so replies and results can be counted.

Helpdesk only. Mail, chat and marketing-email tools follow the normal rules.

## House habits

Your own rules breed drafting habits. Each is harmless alone; repeated in every message, they give away that Claude drafted it and put format ahead of content. The original build found these in a month of real messages and had the final writing pass remove them:

1. Open with the fact, the ask or the decision. No "Here's X, so Y" lead-in, and no opener that explains why the message exists when the reader already knows.
2. A reason clause ("so...", "so that...") stays only when the reason changes what the reader does. One per message at most.
3. Section labels and bold name lead-ins only for messages with three or more owners or decisions. Anything shorter is plain paragraphs.
4. No size labels before the content ("Quick one", "Quick update", "The short version"). The first sentence is the short version.
5. No counted lead-ins ("Two notes.", "One thing to watch:"). Say the thing.
6. No bold "Why:" paragraph after an ask. Give the reason in one clause, or leave it out when the reader knows it.
7. "Nothing needed from you" only for someone on the thread who would otherwise wonder.
8. One closing line at most, and never two sign-offs. Stock closers are rare, never the default.
9. Sources in the body only where the reader needs them to find or check something. Every other receipt stays in the red block.
10. "X, not Y" contrasts only when the reader would otherwise assume Y.

Before: "Here's the weekend on-call schedule you asked for at Tuesday's meeting, so everyone knows who covers what." After: "Priya covers this weekend and Sam covers the next."

These change how things are said, never what: every fact, number, name, date, link, quote, ask and owner stays.

## A rollout order for email

1. Lock the send tools and add the body check.
2. Start with drafts on your provider's connector, on one or two people.
3. If replies and attachments get in the way, try the connector-platform route on one person, then offer it to everyone as an option.
4. Add house habits to your rules once you have a few weeks of real drafts to read.
5. Customer batches last, and only if you need them.
