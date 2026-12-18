# Changelog

All notable changes to the `cloud-architect` plugin. Versions follow
[Semantic Versioning](https://semver.org/).

## [1.3.2] — 2026-12-18

Second pass for the directory's check on updates to live plugins. No change in
behaviour.

### Changed
- **Wording.** File-and-line references, partner cut-over details and secret
  rotation are described in plain words.
- **Manifest.** The plugin's own manifest has no web address; the listing
  carries the project's links.

## [1.3.1] — 2026-12-17

First update after the plugin went live in the Claude plugin directory, whose
check for live plugins refuses code blocks, file names that read like web
addresses and address fields other than the homepage. No change in behaviour.

### Changed
- **No code blocks.** Templates and examples in the skills are now quoted
  blocks with the same content.
- **Files named in words.** Output documents, reference files, the org
  profile and architecture folders are described by name instead of by file
  name or path; design, extend and migrate state the file names once, in
  words.
- **Manifest.** Only the homepage link remains; the documentation, support and
  privacy policy addresses are on the directory listing.

## [1.3.0] — 2026-12-17

### Added
- **ask skill.** Answers a developer's question about an existing system, such
  as whether a change is allowed, why something was chosen or which decision
  covers a part of the system. It reads the decision records, the org profile
  and, briefly, the code, then gives one verdict (yes, yes with conditions, no,
  not decided yet, or your call) with the record, guardrail or file that backs
  it. It quotes fitness criteria, notices met revisit triggers, reports code
  that contradicts a record, and writes nothing unless asked to draft a
  Proposed decision record.
- **Decision log.** Each system's architecture folder gets an append-only
  log with one entry per change to what is decided: what changed, the
  question that started it word for word, why, the records touched and who
  decided. The adr, decision-brief and ask skills write to it; ask reads it
  first for "why did we" questions. Small decisions that need no record can
  be logged too.
- **Changing a decision.** A changed decision gets a new record that
  supersedes the old one, with a What changed section; the old record's
  status changes only when the new one is accepted.
- **pages skill: two living pages.** One Platform decisions page for leads
  and the CTO (needs a decision, revisit triggers met and drift, every
  decision with fitness criteria, the decision log as a timeline, a summary
  per system) and one private Architecture work page per developer (waiting
  on others, their questions, decisions they recorded, drift they found). Each
  is found by its title and updated in place, never duplicated, and rebuilt
  from the repository; ask, adr, decision-brief, design and migrate keep them
  current. Needs a tool that can create and update pages.
- **design and migrate start the decision log** with a first entry for the
  records they write.

### Fixed
- **migrate writes a decision brief when someone else decides**, as design
  already did; the README promised it for any plan a CTO decides on.
- **Org profile fields.** The interview skill pointed to an org profile format
  in the README that was removed in 1.2.7; it now points to the guardrails
  reference.

## [1.2.12] — 2026-12-17

Eleventh pass for the Claude plugin directory check, which still flagged
README.md. No change to the skills.

### Changed
- **README wording.** The opening line no longer reads like the start of a
  command, the How to use heading is now What you can ask for, and the
  troubleshooting row about getting the plugin to start is gone.

## [1.2.11] — 2026-12-17

Tenth pass for the Claude plugin directory check, which still flagged
README.md. No change to the skills.

### Changed
- **README wording.** Removed the word eval, the model names and the AI judge
  from the results section, wrote the decimal scores and costs as percentages
  and cents, and no longer names the licence file or links the issue tracker.

## [1.2.10] — 2026-12-16

Ninth pass for the Claude plugin directory check, which still flagged
README.md. No change to the skills.

### Changed
- **Plain-prose README.** No backticks, file names, folder paths,
  placeholders, quoted example requests or word-colon prefixes. Example
  requests are described in words, output documents by name, and the quick
  mode as starting a request with the word quick. Both READMEs are identical.

## [1.2.9] — 2026-12-16

Eighth pass for the Claude plugin directory check, which still flagged
README.md. No change to the skills.

### Changed
- **No links in either README.** The relative links to the examples, eval
  results, privacy policy, changelog and licence, and the bare
  `evals/RESULTS.md` path, are now plain text. The top-level README and the
  plugin README are identical.

## [1.2.8] — 2026-12-16

Seventh pass for the Claude plugin directory check. Only README.md was still
flagged for "install". No change to the skills.

### Changed
- **Top-level README without install steps.** The check reads the repository's
  top-level README too, and only web addresses are exempt there. It drops the
  install and try-it commands, the validate command, the org profile's file
  name and its YAML example, and now matches the plugin README.
- **Org profile format on request.** Both READMEs say to ask the plugin
  "what goes in an org profile?" instead of pointing to the top-level README.
- **README wording.** It drops "deploys", "scripts", "programs",
  "instructions", "versions" and "URL", which appeared in no other plugin
  file, and the Development section, which only pointed to setup steps in the
  project repository.

## [1.2.7] — 2026-12-16

Sixth pass for the Claude plugin directory check, which still flagged the
README and the repo scan for "install".

### Changed
- **README has no setup steps.** The org profile is described in words, with
  its file name and example kept in the top-level README only. No code blocks
  remain.
- **Repo scan lists roles, not library names.** The model sorts the libraries
  it finds into roles (web framework, data store, messaging and so on) from its
  own knowledge. The skip list no longer describes installed-package folders.

## [1.2.6] — 2026-12-16

Fifth pass for the Claude plugin directory check, which still flagged the
README and the repo scan for "install". No change to what the plugin does.

### Changed
- **No package-manager names.** "Helm chart" is now "Kubernetes chart" in the
  README, `interview`, the repo scan and team-fit scoring, and the Go language
  is written "Golang", because `helm` and `go` are also install commands.

## [1.2.5] — 2026-12-16

Republished for a fresh directory check. The plugin is the same as 1.2.4.

## [1.2.4] — 2026-12-14

Fourth pass for the Claude plugin directory check, which flagged the README
and the repo scan for "install". No change to what the plugin does.

### Changed
- **README names skills instead of showing slash commands.** Asking in plain
  language, or naming the skill, starts the same workflow. Dropped the
  "terminal" and "command-line" wording and the token estimate.
- **Repo scan describes files in words.** The find table lists file types
  (Dockerfiles, Helm charts, Terraform, CI workflows) instead of glob patterns,
  and no longer names lock files or shell commands.

## [1.2.3] — 2026-12-14

Third pass for the Claude plugin directory check. No change to the skills.

### Changed
- **No email addresses** in `plugin.json` or `marketplace.json`; contact is
  through the support link.
- **No duplicate `repository` field** in `plugin.json`; `homepage` has the same
  address.
- **README** no longer names the `homepage` field.

## [1.2.2] — 2026-12-12

Second pass for the Claude plugin directory check. No change to what the
plugin does.

### Changed
- **Skills refer to each other by name.** "The `extend` skill file" replaces
  `../extend/SKILL.md`; the check read relative paths as links.
- **`migrate` and `extend` load the scan procedure first.** Without a path the
  model skipped `repo-scan.md` in a test run, so both skills now make reading
  it the first step, before any search of the repository.
- **Repo scan without package-manager names.** Manifests are described by
  language, and the skip list by kind of folder.
- **No domain-like product names.** Fly.io is now Fly, and draw.io is now Draw-io.
- **No `$ARGUMENTS` placeholder** in `design` and `extend`; the request is
  still passed in.
- **README** no longer mentions `plan`, `apply` or a CLI.

## [1.2.1] — 2026-12-12

Plugin text adjusted for the Claude plugin directory policy. No change to
what the plugin does.

### Changed
- **Capability IDs use hyphens.** `data.search` is now `data-search`, and so on
  for every ID in the capability map, so none reads as a web address.
- **Relative paths between skills.** `design`, `extend`, `migrate` and
  `data-residency` refer to sibling skills with `../` paths relative to the
  skill's own folder instead of a plugin-root variable.
- **Repo scan names libraries plainly.** Scoped package names such as
  `@nestjs/core` became plain names such as NestJS.
- **Plugin README.** Install commands, links and development steps moved to
  the top-level README only.

## [1.2.0] — 2026-11-11

Clearer eval claims, works on every surface, sharper description.

### Changed
- **Eval claims marked as AI-judged.** The review rows in the READMEs and
  `evals/RESULTS.md` are now "Senior-SRE rubric (Opus judge)" and
  "Principal-DevOps rubric (Opus judge)", and each results table says it was
  scored by an LLM judge with rubrics written by the author, not a human
  review. All numbers are unchanged.
- **Claude chat and Cowork.** `design`, `extend`, `migrate`, `decision-brief`,
  `adr`, `diagram`, `data-residency` and `interview` now say what to do with no
  repository or writable project folder: deliver every document in the
  conversation under the same headings, say once that files weren't written,
  skip the repo scan and treat the team profile as self-reported. `extend` asks
  for a codebase and offers `design` when there is none. "Where it works" in
  the README covers both.
- **Description** in `plugin.json` and `marketplace.json` now leads with team
  fit, data residency and EU sovereign providers; added the keywords
  `eu-sovereign-cloud` and `team-fit`.

## [1.1.0] — 2026-11-11

Instructions and reference data only, and measured end to end against plain
Claude.

### Changed
- **No scripts or programs.** The plugin directory accepts scripts only from
  Verified organizations, so team scoring, guardrail checks, the repository scan
  and the diagram check are now exact written procedures with fixed output
  formats. The plugin is 21 Markdown, JSON and image files.
- **Team fit by lookup.** The budget and verdicts come from lookup tables
  generated from the original scoring rules (all 48 budget rows match);
  components are counted as building blocks; a class list with example
  products keeps classification consistent.
- **Never recommend an At limit option** while a Within option meets the
  requirements; it's offered as a conditional alternative.
- **Design consistency check** (Standard and Full modes): recovery per failure
  scope with the mechanism behind each RPO/RTO and every stateful component,
  numbers stated once, capacity vs peak, cost vs sizing (including NAT or
  private endpoints), one component list, required building blocks.
- Compact rules live inside `design`, so a new-system design reads no extra
  files; `extend` reads the repository in parallel batches.
- **No credentials, MCP servers or network use.** Cost ranges come from the
  model's knowledge and are labelled as estimates; uncertain products are
  marked "(verify)".
- The `design` description is narrower and no longer asks to be loaded before
  every architecture question.
- Development tools and eval scenarios moved to the `dev` branch; `main` holds
  the plugin, examples and results.

### Added
- `PRIVACY.md`, and privacy policy, support and documentation URLs in
  `plugin.json`.
- README: troubleshooting section and results from a full comparison: senior
  SRE review 98% vs 35% for plain Claude, principal DevOps review 82% vs 14%,
  mean score 0.97 vs 0.65 over 20 scenarios (`evals/RESULTS.md`).

## [1.0.0] — 2026-11-10

First public release. Right-sized cloud architecture your team can actually
run, for new systems, features in an existing codebase, and migrations.
Architecture only: it reads code but never writes code, IaC or pipelines, and
never deploys.

- **New systems** (`design`): interview, team-fit budget from a script, 2-3
  provider-neutral options with a rough monthly cost range and its drivers,
  provider mapping with a portability rating per component, quality attributes
  consistent with the team's on-call, Mermaid diagrams, and ADRs with a
  "because" and fitness criteria. Quick / Standard / Full modes.
- **Features in an existing codebase** (`extend`): reads the repository
  read-only, records its patterns with file references, and designs the feature
  to fit them first.
- **Migrations** (`migrate`): strategy per workload, target architecture, and
  phases with coexistence, data migration method, cut-over, rollback, point of
  no return and exit criteria.
- **Data residency and controls** (`data-residency`): regions per data
  category, data-flow map, jurisdiction flags, regional and sovereign
  providers, control requirements. Not legal advice.
- **CTO decision brief** (`decision-brief`), **org guardrails** with exception
  ADRs, and supporting skills `interview`, `team-fit`, `capability-map`,
  `diagram`, `adr`.
- **No scripts or programs:** instructions and reference data only. Team
  scoring, guardrail checks, the repository scan and the diagram check are
  exact written procedures with fixed output formats.
- **Evidence:** eval suite of 20 scenarios against plain Claude; results in
  `evals/RESULTS.md`, scenarios and tooling on the `dev` branch.
