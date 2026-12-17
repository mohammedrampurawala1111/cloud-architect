---
name: adr
description: Write Architecture Decision Records (MADR format) for significant design choices, including options considered, team-fit and lock-in. Use when the user wants to document an architecture decision, record why a cloud, database or platform was chosen, or after the design skill picks an option.
---

# Architecture Decision Records

Write one ADR per **significant, hard-to-reverse** decision. Typical set for a
new system (3-8 total):
- Cloud provider (or self-hosted) choice
- Compute model (functions vs managed containers vs Kubernetes)
- Primary data store(s)
- Sync vs async integration / messaging choice
- Identity & authentication approach
- Monolith vs services split
- Region / availability strategy and DR tier
- **Exception ADRs:** one per component outside the org profile's guardrails
  (see `design` → Phase 4b)

Tooling (IaC, CI/CD, observability products) is the builders' decision; write
an ADR about it only when the architecture depends on it.

Don't write ADRs for trivial or easily reversed choices.

**No repository or project folder (for example Claude chat, Cowork).** If there is
no repository or writable project folder available (for example in Claude chat
or Cowork without a folder), do not try to write files: deliver every document
in the conversation as Markdown sections with the same headings, and say once
that files weren't written. Skip repo scanning and say the team profile is
self-reported.

## Files
- Path: the `adr` folder inside the system's architecture folder (by default a folder named after the system, inside an architecture folder under docs), one Markdown file per record named with its four-digit number and a short kebab-case title (for example 0001-use-managed-containers), numbered
  from `0001`. If an `adr` folder already exists in the repo, continue its
  numbering and match its format instead.
- Also write the ADR index (the README in the `adr` folder) with an index table: number, title, status, date.
- Keep the decision log (a Markdown file named decision-log) next to the `adr` folder (see **Decision log**
  below). If the repo keeps its records somewhere else, put the log next to
  that folder.

## Template

(Shown quoted so it isn't a code block. Write it without the leading quote marks.)

> # NNNN. <Decision title in active voice, for example "Use managed containers for the API">
>
> - **Status:** Proposed | Accepted | Superseded by NNNN
> - **Date:** YYYY-MM-DD
> - **Deciders:** <the decision-maker, for example CTO; filled in when they decide>
>
> ## Context
> What problem, which requirements (link to the requirement summary items), which
> team facts matter. 3-6 sentences.
>
> ## Decision drivers
> - Requirement or constraint 1
> - Team fit (complexity budget N/5, relevant skills)
> - Cost / time-to-market / portability as relevant
>
> ## Options considered
> 1. **Option A** — one line
> 2. **Option B** — one line
> 3. **Option C** — one line
>
> ## Decision
> We chose **Option X** because … (tie back to the drivers).
>
> ## Consequences
> - ✅ Positive …
> - ⚠️ Negative / risks …
> - 🔒 Lock-in: Portable | Adaptable | Locked — what it would take to move.
>
> ## Fitness criteria
> 1-3 conditions anyone can check against the built system to see that it follows
> this decision. Use numbers, names and places ("All data stores are managed
> PostgreSQL 16 in eu-central-1 with point-in-time recovery", "No component
> outside eu-central-1 and eu-west-1 except the CDN"); never "scalable",
> "secure" or "robust". Say what must be true, not which tool checks it.
>
> ## Revisit when
> Concrete triggers: "traffic > 2k RPS sustained", "team gains a platform
> engineer", "multi-region becomes a requirement".

For an **exception ADR**, title it "Exception: <what> outside <guardrail>",
and in Context name the guardrail and the approved alternative; in Decision
drivers say why the alternative doesn't meet the requirement; in Consequences
state what supporting it adds (skills, upgrades, a second tool to run). `Deciders:` is the org
owner from the org profile, or the decision-maker.

## Changing a decision
Never rewrite an earlier record's Context, Decision or Consequences: the
record is what was decided at the time. To change a decision:
1. Write a new record with the next number. Under the status line add
   `- **Supersedes:** NNNN`, and add a section **What changed from NNNN**:
   the old decision in one line, the new one in one line, and the trigger
   (the old record's "Revisit when" item that was met, a new requirement, or
   the question that started it).
2. While the new record is Proposed, the old one stays as it is. When the new
   one is Accepted, change only the old record's status line to
   `Superseded by MMMM` and update the ADR index (the README in the `adr` folder).
3. Add a decision log entry.

## Decision log
the decision log (a Markdown file named decision-log) answers "what changed, when, and why did we do that?" months
later, when nobody remembers the conversation. One entry per change to what is
decided, newest first. Write an entry when you:
- write a new record or an exception record;
- write a record that supersedes another, or mark one Superseded;
- record a status change (Proposed to Accepted or Rejected, through
  `decision-brief`);
- record a small decision the user settles in conversation that needs no
  record (easy to reverse), when the user agrees to log it;
- report code that contradicts a record and the user decides what to do.

Don't log questions that changed nothing.

(Shown quoted so it isn't a code block. Write it without the leading quote marks.)

> # Decision log: <system name>
>
> Newest first. Entries are never edited; a correction is a new entry.
>
> ## YYYY-MM-DD · <what changed, in a few words>
> - **Change:** New record | Superseded | Status change | Exception | Small decision (no record) | Drift
> - **What:** the decision now, in one or two lines.
> - **Asked:** the user's question or request that started it, word for word,
>   in quotes. "Not from a question" if it came from a review or a trigger.
> - **Why:** one or two lines: the requirement, the trigger met, or the reason.
> - **Records:** ADR numbers with their status after this change, or "none".
> - **Decided by:** the person or role the user named; "pending: <role>" while
>   Proposed. Never guess a name.

Rules for the log:
- Append only. Add new entries at the top; never edit or delete old ones.
- Quote the question exactly; don't summarise it into something tidier.
- Names only as the user gave them. No other personal data.
- With no repository or writable folder, give the entry in the conversation
  as Markdown for the user to keep.

After writing records or log entries, rebuild the Platform decisions page if
it exists (the `pages` skill).

## Rules
- Status is **Proposed** until the decision-maker (for example the CTO) has decided and
  the user tells you so; then follow `decision-brief` → "Recording the decision".
  Never mark an ADR Accepted on your own judgement.
- Keep each ADR to about one page.
- Use neutral capability names in the Context and Options, product names in the
  Decision.
