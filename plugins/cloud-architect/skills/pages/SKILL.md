---
name: pages
description: Keep two living architecture pages up to date instead of making a page per decision - one Platform decisions page for leads and the CTO covering every system's decisions, sign-offs, decision log and open items, and one private Architecture work page per developer covering their questions, proposals and recorded decisions. Use when the user asks for the platform page, the decisions page, a page for the CTO or lead, their own work page, or to refresh either; other skills of this plugin also use it after they change decision records or the decision log.
argument-hint: "[platform | my work | refresh]"
---

# Living architecture pages

Two pages, each kept up to date in place. Never a new page per question or
decision.

| Page | Title | For | Built from |
|---|---|---|---|
| Platform decisions | `Platform decisions: <repository name>` | Leads and the CTO; the lead shares it | The repository's architecture files, every system |
| Architecture work | `Architecture work: <repository name>` | One developer, private to them | Their own history on the page, plus the repository |

The Markdown files in the repository are the source of truth. A page is a view
of them: if a page is lost or wrong, rebuild it from the repository. Never
write a fact on a page that isn't in the repository or, for the developer
page, in the conversation.

Read the repository with Read, Glob and Grep only, and never run anything. The
only thing you publish is the page.

## When pages can be made
Only where a tool is available that can create a page **and** find and update
one that already exists. If there is none, say once that the pages need such a
tool, and carry on without them; never write page files into the repository
instead. Follow the environment's own rules for pages (format, size, what may
load) over anything here.

## Find the page, never duplicate it
1. Look for an existing page of the user's with the exact title, using the
   page tool's own list or search action. Pages are not files: never search
   the repository for them.
2. If one exists, update that page in place: read it first, then publish the
   new version of it. If there are several, update the most recent and say so.
3. Create a page only if none exists **and** the user asked for it or agreed
   when it was offered. Offer each page at most once per conversation.
4. Pages start private. You can't share them: tell the user that the lead
   shares the Platform decisions page with whoever needs it.

## When to update
- **Platform decisions:** after any change to decision records, the decision
  log or a decision brief (`adr`, `ask`, `decision-brief`, `design`,
  `migrate`), if the page exists. Offer to create it when `design` or
  `migrate` runs in Full mode with a decision-maker, or when the user asks.
- **Architecture work:** after each `ask` answer, if the developer's page
  exists. Offer to create it once, the first time a developer asks a question
  in a conversation.
- Say in one line what changed on the page. Don't update a page when nothing
  on it would change.

## Platform decisions page
Read, in one batch: every architecture folder (one per system), every decision
record index and the records it lists, every decision log, every decision
brief, and the org profile if there is one. The page shows, in this order:

1. **Needs a decision**: Proposed records, exception records waiting for the
   org owner, decision briefs with no box ticked, and Proposed records that a
   developer's question started (from the decision log). Each item: system,
   record number and title, what is being decided, waiting since (date),
   who decides.
2. **Revisit triggers met and drift**: records whose "Revisit when" trigger the
   decision log or a conversation says was met, and Drift entries from the
   logs.
3. **All decisions**: per system, every record with status, date and its
   fitness criteria; superseded records shown with what replaced them. A
   search box over titles, decisions and fitness criteria.
4. **Timeline**: every decision log entry, newest first, across systems, with
   the question that started it.
5. **Per system**: the recommendation, team budget, rough cost and top risks
   from its README, and its container diagram drawn on the page.

Rebuild the whole page from the files every time; don't patch parts of it.

## Architecture work page
For one developer. Keep their history in one data block inside the page (a
list of entries) so it can be carried over: when updating, read the existing
page, take that list, add the new entry at the top, keep the newest 200, and
rebuild the page. Each entry: date, the question word for word, the verdict,
the records, guardrails or files cited, and what was recorded (record number,
log entry, or nothing).

The page shows:
1. **Waiting on others**: this developer's proposals (records their questions
   started) that are still Proposed, with who decides. Read each one's current
   status from the repository, and move it to **Decided** when it is Accepted
   or Rejected.
2. **My questions**: the history, newest first, searchable.
3. **Decisions I recorded**: records and log entries from this developer's
   questions.
4. **Drift I found**.

No secrets, passwords, keys, customer data or other people's personal data on
either page. Names only as the user gave them.

## Look
Readable on a phone and beside a chat, light and dark themes, and everything
visible at load. A search box on long lists. Status shown as words (Proposed,
Accepted, Superseded, Rejected), not colour alone. Mark the page as built from
the repository, with the date it was rebuilt.
