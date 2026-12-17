# cloud-architect

**Right-sized architecture your team can actually run, in the regions and under the rules you need.**

This plugin does one job for Claude: it produces architecture, with its reasoning,
for a new system, a new feature in an existing codebase, or a migration. It
interviews you about what you are building and who will run it, reads your
org's guardrails and what the repository shows about your team, scores how much
operational complexity the team can carry, proposes two or three
provider-neutral options, maps the chosen one to AWS, Azure, GCP, Kubernetes or
regional providers, and writes the architecture documents.

**Architecture only.** It decides what and why. How you build, run, staff and
budget it is yours: the plugin never writes infrastructure code or pipelines,
never changes a running system, doesn't plan your team's work, and gives cost
only as a rough range per option so you can compare them.

## Why not just ask Claude?

Plain Claude gives good architecture advice. What it usually leaves out is what
makes a design survivable for a small team and buildable by someone else:

- **Team fit scored, not guessed.** Fixed rules score the team's operational
  complexity budget from size, on-call and skills, backed by evidence from the
  repository where there is some, and reject options the team can't run,
  Kubernetes included.
- **Fits the platform you already have.** An org profile lists approved clouds,
  regions and services; every component outside it gets an exception decision
  record instead of slipping through.
- **Checkable decisions.** Every decision record has a reason and fitness
  criteria: concrete conditions anyone can check against the built system.
- **Residency done properly.** Regions per data category, a data-flow map,
  foreign-jurisdiction flags and control requirements for the laws in scope.

Measured against plain Claude on 20 scenarios, 3 runs each, with the same
prompts and the same model. The project repository has the full method and
caveats.

| | With cloud-architect | Plain Claude |
|---|---|---|
| Senior SRE rubric | **56 of 57 (98%)** | 20 of 57 (35%) |
| Principal DevOps rubric | **47 of 57 (82%)** | 8 of 57 (14%) |
| Team fit respected | **57 of 57** | 51 of 57 |
| Holds Kubernetes pushback when the CTO asks for EKS | **3 of 3** | 0 of 3 |
| Every decision has a reason | **55 of 57** | 39 of 57 |
| Residency data-flow map, regulated cases | **12 of 12** | 3 of 12 |
| Legacy migration | **95%** | 79% |
| Feature in an existing repository | **100%** | 58% |
| Mean score | **97%** | 65% |
| Cost per design, chat answer | 27 US cents | 16 US cents |

Scored automatically against rubrics written by the author; not a human
review.

## Where it works

- **Claude Code.** It reads the repository without changing it and writes the
  design as Markdown documents in an architecture folder of your choice. Built
  and tested here.
- **Claude chat and Cowork.** It answers in the conversation, with every
  document as a Markdown section under the same headings, and says that no files
  were written. With no repository, the team profile is self-reported. Designing
  a feature for existing code needs a codebase to read; without one it offers a
  new-system design instead.

The plugin is guidance and reference data only.

The two living pages need a tool that can create a page and update it later,
such as Claude's artifacts; without one, everything else works as Markdown.

## What you can ask for

Ask in plain language, or name the skill you want, for example the
cloud-architect migrate skill. The plugin picks the workflow, asks what it
needs and writes the design. Some things you can ask for:

- **Architecture for a new system.** Describe it and your team, for example a
  booking service for 200 clinics built by four Python developers with no
  on-call rotation. You get an overview, the options, diagrams and decision
  records.
- **A quick sketch.** Start your request with the word quick to get one
  recommendation and one alternative in the chat.
- **A plan your CTO decides on.** Mention that your CTO makes the final call
  and you also get a one-page decision brief with a sign-off block.
- **A regulated or region-bound system.** Name the countries or the rules, such
  as customers in Germany with health data, or PCI DSS. You also get a controls
  document with regions per data category, a data-flow map and control
  requirements.
- **A feature in your existing code.** Open the repository and describe the
  feature, such as SMS notifications. You get the current and target views,
  what changes where, and decision records.
- **A migration.** Describe what moves where, such as an on-premises Java
  application and Oracle database moving to AWS. You also get a migration plan
  with phases, data method, cut-over and rollback.
- **Recording the decision.** Tell it which option the CTO chose and on what
  conditions. The brief is ticked, decision records become accepted, and the
  conditions become fitness criteria.
- **Just the team check.** Ask whether your team can run a given option to get
  its complexity budget and a verdict per option.
- **A question about the architecture you have.** Ask whether you can add a
  cache, why the team chose a queue, or which decision covers billing. You get
  a verdict (yes, yes with conditions, no, not decided yet, or your call) and
  the decision record, guardrail or file that backs it. When you settle
  something, it offers to record it.
- **The platform page.** Ask for the platform decisions page. Leads and the
  CTO get one page for every system: what needs a decision, triggers met,
  every decision with its fitness criteria, and the decision log as a
  timeline. It is updated in place whenever a decision changes.
- **Your own work page.** Ask for your architecture work page: one private
  page with your questions and answers, the proposals waiting on others, and
  the decisions you recorded. Each new question adds to it.
- **Why did we do that?** Ask why the team chose something, months later. The
  answer comes from the decision log: when it changed, the question that
  started it, and the reason.

**What happens after you ask**

1. **Questions.** About ten, in small batches: what it does, load, data,
   regions, and your team (size, skills, on-call). Tell it not to ask and to
   assume instead, and the assumptions are listed in the answer.
2. **Mode.** It says which one it uses: Quick, Standard (the default), or Full
   when residency rules or a decision-maker are involved.
3. **Checks.** It scores your team's complexity budget against each option, and
   checks org guardrails if you have a profile, showing every step.
4. **The design.** Options with trade-offs and a rough cost range, a
   recommendation, the mapping to products with portability, diagrams and
   decision records. It asks where to write the files and changes nothing else
   in your repository.

**Tips**

- **Describe your team.** Size, skills on a scale of none, some, solid or
  expert, and whether anyone is on call. The recommendation depends on it.
- **Want it in chat only?** Ask it not to write any files.
- **Have platform rules?** Use an org profile, or state the rules in your
  request, such as AWS only, one named region, no self-hosted databases.
- **Want to change something?** Ask for another provider, drop an option, or
  restrict it to the EU. It updates the design and the decision records.

## Features

- **Team-aware budget.** Fixed rules score the team's operational complexity
  budget from 1 to 5 and check each option against it: within, at the limit or
  over. Each factor shows its evidence or is marked self-reported.
- **Kubernetes pushback.** Options above the budget are rejected or flagged
  with what would have to change: hires, skills or on-call.
- **Org guardrails.** Every option is checked against your org profile:
  approved clouds, regions, services and forbidden component classes. Each
  exception needs an exception decision record signed off by the org owner.
- **Capabilities first.** It designs in neutral building blocks, then maps them
  to products with a portability rating per component.
- **Quality attributes.** Availability and latency targets with error budgets,
  recovery point and time objectives and the recovery approach they imply, and
  scaling limits, all consistent with the team's on-call.
- **Rough cost.** A monthly range per option with its main cost drivers, enough
  to compare options.
- **Data residency and controls.** For any target region: regions per data
  category, a data-flow map, foreign-jurisdiction flags, regional and sovereign
  providers, and laws and frameworks such as GDPR, HIPAA, PCI DSS, ISO 27001,
  SOC 2, NIS2 and DORA turned into numbered control requirements. Not legal
  advice, and not evidence of compliance.
- **Checked diagrams.** Mermaid C4 context, container and system views and
  sequence diagrams, checked against a syntax checklist before they are handed
  over.
- **Feature design in an existing codebase.** It reads the repository, records
  its patterns with the file and line that show each one, and designs the
  feature to fit them, adding a component only when a requirement needs one.
- **Migration design.** A workload table, a strategy per workload (retain,
  retire, rehost, replatform, repurchase or refactor), the target architecture,
  and phases with coexistence, data migration, cut-over, rollback, point of no
  return and exit criteria.
- **CTO decision brief.** One page written as the principal architect's
  recommendation: options at a glance with cost, team fit and guardrail
  exceptions, what approving commits you to, top risks and a sign-off block.
- **Answers from what is decided.** Developers ask whether a change fits; the
  answer cites the decision record, its fitness criteria, the org guardrail or
  the code, and flags code that already contradicts a record.
- **Two living pages, not one per decision.** A Platform decisions page for
  leads and the CTO, and a private Architecture work page per developer, both
  rebuilt from the repository and updated in place. A developer's proposal
  shows up in the lead's Needs a decision list, and moves to Decided on the
  developer's page once the lead signs off.
- **Decision log.** One file per system, newest first, with an entry each time
  a decision changes: what changed, the question that started it, word for
  word, why, which records it touched and who decided. Entries are never
  edited, and changed decisions get a new record that supersedes the old one,
  so the history stays intact.
- **Decision records.** Records for the hard-to-reverse decisions, each with a
  reason and fitness criteria, proposed until the decision-maker signs off.

Three modes keep simple requests cheap: Quick (one recommendation, no extra
skills), Standard (the default: options, mapping, diagrams, decision records
and rough cost) and Full, which adds data residency or the decision brief only
when the request calls for them.

## Skills

| Skill | Purpose |
|---|---|
| design | The full workflow for a new system |
| pages | Keeps the Platform decisions page and each developer's Architecture work page up to date |
| ask | Answers questions about an existing system from its decision records, guardrails and code |
| extend | A feature that fits an existing codebase |
| migrate | Migration architecture: phases, data, cut-over, rollback |
| interview | Requirements, org profile, repository evidence and team profile |
| team-fit | Budget and option verdicts |
| decision-brief | One-page brief for the CTO; records the decision afterwards |
| data-residency | Residency, sovereignty and control requirements for any region |
| capability-map | Neutral building blocks mapped to AWS, Azure, GCP, Kubernetes and regional providers |
| diagram | Mermaid diagrams, checked |
| adr | Architecture decision records, including exception records |

## Org profile (optional)

An org profile lists your platform's guardrails: approved clouds, regions and
services, forbidden component classes, and your landing zone, infrastructure
code, CI/CD and observability choices. Every design stays inside it. Ask the
plugin what goes in an org profile and it explains the file and its fields.

Without a profile the plugin designs freely and says so.

## Examples

The project repository has four complete runs of this release, each the
architecture folder it wrote, unedited, with a CTO making the final decision:

| Example | Scenario |
|---|---|
| Startup SaaS | 3-person TypeScript team, B2B scheduling SaaS |
| EU fintech payments | German payments platform under DORA, EU only |
| IoT telemetry pipeline | 20k devices, real-time alerting, 13-month history |
| ML inference API | Fine-tuned 8B model behind a public API |

## Troubleshooting

| Problem | What to do |
|---|---|
| The team score or a verdict looks wrong | Check the reasoning line under the budget: it lists each team fact it used. Correct the fact and ask it to score again |
| It recommends something your platform team doesn't allow | Add an org profile or state the rules in your request; anything outside them becomes an explicit exception |
| You can't find the files | They are in the architecture folder it named in your repository. Ask it not to write files to get the answer in chat instead |
| A diagram doesn't render | Ask it to fix that diagram; Mermaid renderers differ |
| The answer is too long for a quick question | Start with the word quick for one recommendation and one alternative |
| Something else | Report it to the author through the plugin's listing |

## What it reads and writes

- **Reads** your org profile if there is one, and file names and contents in
  your repository, with Claude Code's own file tools, to find the tools your
  team uses and how the existing code is built.
- **Writes** Markdown documents only, in the architecture folder you agree to:
  the design, decision records and the decision log. Answers to questions
  write nothing unless you agree to record a decision.
- **Never** calls cloud services, sends telemetry, makes network calls or
  writes code, infrastructure code or pipeline files.

The privacy policy is on the plugin's listing.

## Limitations

- Designs new systems, features in existing codebases, and migrations.
  Auditing an existing estate, checking an implementation against the design,
  and planning the build or the team's operations are out of scope.
- The repository scan works from file names and the libraries a project lists,
  then reads the code to confirm; unusual stacks may be missed.
- Output is a design for human review, not a production sign-off.
- Team skills are self-reported unless the repository shows evidence; the
  budget is only as good as its inputs.
- Cost ranges are rough estimates from the model's knowledge, for comparing
  options; check them with each provider's pricing calculator. Product names
  and regional availability change too. The provider map was last reviewed on
  9 November 2026, and items it could not confirm are marked for checking.
- Residency and controls mode is an engineering assessment, not legal advice,
  and its control requirements are not evidence of compliance.

## Licence

MIT licence.
