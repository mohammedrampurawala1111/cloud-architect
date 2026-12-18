---
name: migrate
description: Design the migration of an existing system to the cloud or to a new platform - current state (from the codebase when available, read-only), target architecture, strategy per workload, phases with exit criteria, data migration method per store, cut-over and rollback approach with the point of no return, and how old and new coexist. Use when the user wants to move, re-platform, modernise or replace a legacy or on-premises system.
argument-hint: "[the system to migrate]"
---

# Migration architecture

A migration design answers two questions: **where are we going** (the target
architecture) and **how do we get there without stopping the business** (the
path). The path is architecture, not project management: the order of moves,
how data moves, how traffic switches, and how each step can be undone are
design decisions with trade-offs. Leave staffing, dates and task plans to the
user.

**Scope: architecture only, read-only.** If there is code, read it with Read,
Glob and Grep only; never edit it, never run builds, cloud
CLIs or migration tools. No IaC, pipelines or scripts.

**No repository or project folder (for example Claude chat, Cowork).** If there is
no repository or writable project folder available (for example in Claude chat
or Cowork without a folder), do not try to write files: deliver every document
in the conversation as Markdown sections with the same headings, and say once
that files weren't written. Skip repo scanning and say the team profile is
self-reported.

## First step: load the scan procedure
When there is a repository, your first tool call is a Read of the repo-scan reference,
the scan procedure. To find it, start at this skill's base directory, go up one
folder to the plugin's skills, then into `interview` and its `references`
folder. Read it, together with any other plugin file you need, before you Glob,
Grep or Read anything in the user's repository, and follow it for the scan.

## 1. Current state
- **From the codebase** (when the repo is available): scan it following the repo-scan reference (loaded in
  the first step; the other skills named here are also folders next to this
  skill's folder), then read
  the entry points and data access to confirm. Record what you read with
  file-and-line references.
- **From the user** (always): what runs where (servers, VMs, databases with
  engine, version and size), batch jobs and their windows, file transfers and
  partner interfaces, integrations, current availability and the downtime the
  business can accept, licences that constrain choices, the deadline, and the
  team (skills, on-call). Ask in small batches; assume and list what they can't
  answer.

Produce a **workload table**: workload, technology, size, dependencies
(inbound and outbound), how critical, and what's hard to move (licensing,
stateful sessions, hard-coded server locations, shared file systems, tightly coupled batch).

## 2. Strategy per workload
For each workload choose one, with a "because" from the facts above:

| Strategy | Meaning | Typical when |
|---|---|---|
| **Retain** | Leave where it is for now | Not worth moving yet, or blocked |
| **Retire** | Switch it off | Nobody needs it |
| **Rehost** | Same software on cloud VMs | Deadline first, little change capacity |
| **Replatform** | Same code, managed runtime or database | Quick wins with low change, for example a managed database |
| **Repurchase** | Replace with SaaS | Commodity function |
| **Refactor** | Change the code to fit the target architecture | A requirement the current design can't meet |

Prefer the least change that meets the requirements and the deadline. Refactor
belongs after the move unless a requirement forces it earlier; say so when you
defer it.

## 3. Target architecture
Design the end state with the `design` skill's rules: neutral capabilities
first, mapping with portability, team fit, residency, guardrails. Apply the
team-fit scoring rules
once (input format in `design`, step 4) with **the target and every
intermediate state** as separate options, because a team often has to run old
and new side by side, which can exceed its budget even when the target fits.
Paste the team-fit block verbatim.

## 4. The path
Order the moves into **phases** (usually 2-5). For each phase:
- **What moves** and what stays.
- **Coexistence:** how old and new talk to each other meanwhile (hybrid
  network, shared identity, interim integration, which side is the source of
  truth for each data set).
- **Data migration method** for each data store, with its downtime:
  - one-off dump and restore (simple; downtime grows with size),
  - replication or change data capture into the target, then switch (short
    downtime; needs a supported tool for the engine pair),
  - dual write (avoid unless nothing else works: hard to keep consistent).
  Name the engine pair and say what to verify (tool support, data types,
  stored procedures, character sets, size vs the downtime window).
- **Cut-over approach:** big bang, per workload, per tenant or partner, or
  gradual traffic shift; how clients and partners are switched over (name resolution, connection
  settings, and whether partners can keep the same server names and sign-in
  details).
- **Rollback approach:** how to go back if the cut-over fails, how data written
  after the switch gets back to the old side (reverse replication, replay, or
  accept loss), and the **point of no return**: the step after which rollback
  is no longer possible, and what must be true before taking it.
- **Exit criteria:** the measurable conditions to finish the phase (for example "7
  days on the new database with p95 within 10% of the old, zero
  reconciliation differences").

Keep the old system recoverable until the point of no return of each phase.
Never plan a phase whose downtime exceeds what the business accepted without
saying so.

## 5. Risks
The top risks of the path (data loss or drift, partner disruption, performance
regression, licensing, running two systems at once), each with the design
mitigation.

## 6. Deliverables
**Someone else decides?** If a decision-maker other than the user approves the
migration (CTO, board, "my manager decides"), Read the `decision-brief` skill
file (a folder next to this skill's folder) and follow it: the brief covers
the target options and the migration path, and the user doesn't pick.

Write to the system's architecture folder (by default a folder named after the system, inside an architecture folder under docs) (ask if unclear) in one turn, or
give the same content in chat if the user wants no files:

| File | Contents |
|---|---|
| the README | Current state summary, assumptions, workload table, strategy per workload, target summary, recommendation and why, risks |
| the migration plan | The phases (what moves, coexistence, data method, cut-over, rollback, point of no return, exit criteria), the downtime per phase vs what was accepted |
| the options document, the `adr` folder | The target architecture's options, mapping with portability, and ADRs, as in `design` |
| the diagrams document | Current state, each intermediate state, and the target (container views), plus the data migration flow |
| the decision log (a Markdown file named decision-log) | The first entry: kind New record, the records written, the user's request quoted word for word (format in the `adr` skill, "Decision log") |
| the decision brief | Only when someone else decides, from `decision-brief` |

Every document is a Markdown file named after it in lowercase with hyphens: README (capitals), options, diagrams, migration, decision-brief, decision-log and controls. Other skills and the pages look for these names.

Then check every Mermaid block against the self-check in the `diagram` skill
(the `diagram` skill file, "Check before finishing") and fix
anything that fails.

ADRs for a migration include the strategy for each critical workload, the data
migration method for each critical store, and the cut-over approach. Their
**fitness criteria** check the result, for example "Zero row-count and checksum
differences between source and target before the switch", "Partners keep the
same server name and sign-in details for file transfers".

Before finishing, run the consistency check (step 6 of `design` if it is
loaded; otherwise Read the consistency reference in the `design` skill's references folder, section 5)
on the target and on each intermediate state, with a recovery table per state
that runs in production. Then check: every workload has a strategy and a "because"; every
data store has a migration method and its downtime; every phase has a rollback
approach, a point of no return and exit criteria; the team-fit verdict covers
the intermediate states.

**Pages** (when files were written): Read the `pages` skill file and follow
it. Rebuild the Platform decisions page if it exists; when someone else
decides, offer to create it if it doesn't.
