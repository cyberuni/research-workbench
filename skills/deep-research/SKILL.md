---
name: deep-research
description: "Use this skill when the user explicitly asks for deep research, thorough investigation, or structured multi-source analysis on a topic — not for quick lookups or casual research requests."
triggers:
  - "deep research"
  - "thorough research"
  - "structured research"
---

# Deep Research Workbench

Use the local repository as the durable research workspace.

Default research root: `.research/`

**Research root resolution order (highest wins):**

1. **Prompt** — if the prompt contains `research root: <path>` or `--root <path>` or ends with `in <path>` (where `<path>` looks like a directory), use that path for this invocation only.
2. **`RESEARCH_ROOT` env var** — shared with the `formulate` skill and its `new-log.sh`.
3. **SKILL.local.md** — a line `research_root: <path>` sets the project-wide default.
4. **Built-in default** — `.research/`

Examples of prompt-level override:
- `deep research on TypeScript decorators, research root: docs/research`
- `deep research on X --root ./team-research`
- `deep research on Y in research/`

## When to use

Use this skill when the user asks for **deep research**, **thorough investigation**, or a **structured multi-source analysis**. Do not trigger for casual "research this" or quick lookup requests — those don't need the full workbench.

Signs the full workbench is warranted:

- durable source tracking rather than ephemeral browsing
- cross-checking across multiple source types
- structured notes that can be reviewed in git
- a conclusion that can later support design, policy, or implementation decisions

## Boundaries

- Research only. Do not implement what the research recommends, and do not write ADRs, governances, or other decision records from it. Surface the verdict and leave the decision to the user.
- The topic workspace is the record. Do not keep findings only in agent memory or conversation; in Draft mode they live in the temp workspace until the user chooses to save them.

## Modes

- **Draft mode** (default): research in a temp folder, present results inline, iterate with user, offer to save when satisfied.
- **Update mode**: load existing research from `<research-root>/`, re-investigate for new info or contradictions, present what changed inline, offer to write changes back.
- **Durable mode**: write directly to `<research-root>/`. Use when the user says to save from the start, or when the research is large enough that it will take multiple sessions to complete.
- **Consumer mode**: read local `conclusion.md` first; if the topic is not found locally, check `_sources/remote-topics.md` and fetch the remote conclusion. Read `topic.md`, `evidence.md`, or `changes.md` only when the conclusion is insufficient, contested, or stale.

### Choosing the mode

Use **Consumer mode** when the user is asking about or referencing existing research (e.g., "what did we find about X?", "summarize the conclusion on Y", "is there prior research on Z?").

Use **Update mode** when the user wants to revisit, refresh, or re-run existing research (e.g., "check for new info on X", "any contradictions since we last looked?", "update the research on Y").

Otherwise, start in **Draft mode** unless any of these are true:
- The user explicitly asks to save or store the research.
- The research scope is broad enough that it will clearly span multiple sessions.

In **Draft mode**:
1. Restate the question and scope as [Restate the question and scope](#restate-the-question-and-scope) says.
2. Use a system temp directory (e.g., `/tmp/research-<topic-slug>/`) for all artifacts.
3. Present the conclusion and open questions inline in the response.
4. Iterate: ask the user if they have feedback, corrections, or want open questions explored further.
5. When the result is good, ask: "Want me to save this research to `<research-root>/<topic-slug>/`?"
6. On confirmation, copy artifacts from temp to `<research-root>/`, add the topic's row to the `## Index` in `<research-root>/README.md`, and commit.

In **Update mode**:
1. Read existing artifacts from `<research-root>/<topic-slug>/`.
2. Restate the recorded question and scope, with any change this update makes, as [Restate the question and scope](#restate-the-question-and-scope) says.
3. Re-investigate: look for new sources, changed information, or claims that now contradict the prior conclusion.
4. Present what is new or changed inline. Highlight contradictions or confidence shifts.
5. Iterate with the user on any open questions.
6. When the result is good, ask: "Want me to write these updates back to `<research-root>/<topic-slug>/`?"
7. On confirmation, update the artifacts in place, append to `changes.md`, update the `## Index` row if the question changed, then commit.

## Storage Model

Use these locations:

- `<research-root>/README.md` for the `## Index` of topics
- `<research-root>/_sources/` for durable source registries and watchlists
- `<research-root>/_sources/remote-topics.md` for a registry of remote research topics available to fetch
- `<skill-dir>/assets/templates/` for reusable topic file templates
- `<research-root>/<topic-slug>/topic.md` for the working investigation record
- `<research-root>/<topic-slug>/conclusion.md` for the current best consumable answer
- `<research-root>/<topic-slug>/evidence.md` for structured claims, contradictions, and confidence
- `<research-root>/<topic-slug>/changes.md` for topic-specific update history

Do not collapse all research into one file.

## Workflow

### Restate the question and scope

Draft, Update, and Durable mode each start here, before any source is collected. Consumer mode collects no sources and skips it.

1. Restate, in a few lines:
   - **Question:** the question the research answers, in your words.
   - **In scope** and **Out of scope:** what the research covers and what it leaves out.
   - **Time window:** the period the evidence must come from, such as "since 2024" or "current releases only".
   - **Source kinds:** the kinds of source it draws on, such as specs, maintainer threads, benchmarks, or postmortems.
   - **Answer:** what the answer will look like, such as a verdict with a comparison table, or a ranked shortlist.
2. With a user to answer, end the reply with the restatement and ask the user to confirm or correct it. Collect nothing until they do. Record the confirmed scope in `topic.md` `## Scope` with `Status: confirmed`.
3. With no user to answer (the run was started headless, or another agent dispatched it), do not wait. Write the restatement into `topic.md` `## Scope` with `Status: assumed`, and go on. An assumed scope is not a settled one: it stays `assumed` until a user confirms it, and then becomes `confirmed`.

Write `topic.md` as soon as the topic workspace exists: the temp folder in Draft mode, the topic directory in Durable and Update mode.

### Draft mode workflow

1. Restate the question and scope, as above.
2. Check `<research-root>/_sources/` for relevant canonical sources.
3. Write artifacts to `/tmp/research-<topic-slug>/`.
4. Present the conclusion inline. List any open questions and contradictions.
5. Ask the user for feedback or whether to dig into open questions.
6. Repeat until the user is satisfied.
7. Ask: "Want me to save this research to `<research-root>/<topic-slug>/`?"
8. On yes: copy artifacts to `<research-root>/`, add the topic's row to the `## Index` in `<research-root>/README.md`, and commit.

### Update mode workflow

1. Read existing artifacts from `<research-root>/<topic-slug>/`.
2. Restate the recorded question and scope, with any change this update makes, as above.
3. Identify the prior conclusion, open questions, and evidence gaps.
4. Re-investigate: search for new sources, changed positions, or claims that now contradict the record.
5. Present a diff-style summary inline: what is confirmed, what is new, what now contradicts prior findings.
6. Ask the user for feedback or whether to explore any new open questions.
7. Repeat until the user is satisfied.
8. Ask: "Want me to write these updates back to `<research-root>/<topic-slug>/`?"
9. On yes: update artifacts in place, append a dated entry to `changes.md`, update the `## Index` row if the question changed, and commit.

### Consumer mode workflow

1. Look for `<research-root>/<topic-slug>/conclusion.md` locally.
2. If found, read it. Read `topic.md`, `evidence.md`, or `changes.md` only if the conclusion is insufficient, contested, or stale.
3. If **not found locally**, check `<research-root>/_sources/remote-topics.md` for a matching topic slug or description.
4. If a remote entry exists, fetch the URL. Check the `## Last updated` field in the fetched conclusion; if present and more than six months old, warn the user before presenting the content. If absent, skip the age check.
5. Present the fetched conclusion. Offer to save it locally: "Want me to save this to `<research-root>/<topic-slug>/conclusion.md`?"
6. On yes: write the file and commit.
7. After presenting any remote conclusion, offer to register it: "Want me to add this to `_sources/remote-topics.md` so it is found automatically next time?"

Local research always takes precedence over remote. A local `conclusion.md` is never replaced by a remote fetch — use Update mode to refresh it explicitly.

### Durable mode workflow

1. Restate the question and scope, as above.
2. Check `<research-root>/_sources/` for relevant canonical sources and note which source angles must be covered.
3. Create a new topic directory with `bash <skill-dir>/scripts/new-topic.sh "<Topic Title>"` or update an existing one.
4. Record evidence in `<research-root>/<topic-slug>/evidence.md` as claims are gathered.
5. Capture contradictions, weak evidence, and open questions explicitly.
6. Write or refresh `<research-root>/<topic-slug>/conclusion.md` when the findings are stable enough to summarize.
7. Append material changes to `<research-root>/<topic-slug>/changes.md`.
8. Add or update the topic's row in the `## Index` table of `<research-root>/README.md` (see `governances/research-layout.md`).

Load shared contracts from the skill directory:

- `governances/research-method.md`
- `governances/research-layout.md`
- `governances/research-conclusion.md`
- `governances/research-evidence.md`
- `governances/research-sources.md`

## Source Rules

- Prefer primary sources when available.
- Prefer practical evidence over theory: incidents, benchmarks, production reports, issue threads, spec decisions, and builder write-ups outrank documentation intros and opinion without data. See `governances/research-evidence.md` for the weighting.
- Use multiple independent source angles for important claims. Start with 2–3, stop when 3–4 agree, keep going while they conflict, and say so when findings stay thin. See `governances/research-method.md`.
- For broad questions, delegate one subagent per angle when the runtime supports it; keep synthesis and `conclusion.md` yourself.
- Leave the working hypothesis out of each angle's brief. Mark a contested claim `reproduced` only when a fresh angle reaches it without being told the claim. See `governances/research-method.md`.
- Distinguish source type: official docs, maintainers, research groups, foundations, code, issue threads, discussions, benchmarks, postmortems.
- Mark uncertain or conflicting claims instead of smoothing them over.

## Topic Workspace Structure

Each topic should live in its own directory under `<research-root>/`:

```text
<research-root>/<topic-slug>/
  topic.md
  conclusion.md
  evidence.md
  changes.md
```

Use this structure for `topic.md`:

```markdown
# <Topic> (Month YYYY)

## Question

<What is being investigated?>

## Scope

Status: <confirmed | assumed>

- **Question:** <The question, restated>
- **In scope:** <What the research covers>
- **Out of scope:** <What it leaves out>
- **Time window:** <The period the evidence must come from>
- **Source kinds:** <The kinds of source it draws on>
- **Answer:** <What the answer will look like>

## Source angles

- <Angle 1>
- <Angle 2>
- <Angle 3>

## Findings

### <Theme>

<Grounded findings with links back to evidence rows and source files.>

## Contradictions

- <Claim conflict or unresolved disagreement>

## Open questions

- <What still needs follow-up?>

## Sources consulted

- <Source label and URL>
```

## Evidence Log Rules

Use `evidence.md` with one section per claim or evidence item.

Each evidence entry should capture:

- claim ID
- date
- status
- confidence
- source label
- source URL
- source type
- notes

If a claim is later overturned or weakened, update the row rather than silently replacing the conclusion elsewhere.

## Conclusion Rules

Each `conclusion.md` should include these sections, in this order:

1. when it was last updated (month and year; update this whenever the verdict changes materially)
2. the question being answered
3. the current verdict
4. **reference material** — any tables, diagrams, quick references, or "when to use" guides that make the verdict immediately actionable. Place here, before confidence and evidence. Omit if there is nothing to show.
5. confidence
6. the strongest supporting evidence
7. the strongest weakening or contradictory evidence
8. what is not supported
9. where evidence is thin
10. what should be checked again later

Reference material comes before confidence and evidence so a reader hits the actionable content first. Confidence and evidence sections are for readers who want to validate or challenge the verdict — not the primary read path.

Treat `conclusion.md` as the main consumption surface. It should be a complete, condensed verdict of the research rather than a teaser that forces the reader into other files.

## Remote Topics

`<research-root>/_sources/remote-topics.md` is a project-local registry of research conclusions published in external repositories. It is the discoverability layer for remote research — add an entry here once, and consumer mode resolves it automatically on every subsequent lookup.

### When to populate

Add a row when you encounter a URL to a remote `conclusion.md` that is relevant to this project — from a marketplace listing, an awesome-list, a team member, or found during research. Consumer mode prompts after fetching a remote conclusion; you can also add rows manually at any time.

### Format

```markdown
# Remote Research Topics

| topic | url | description |
|-------|-----|-------------|
| agent-runtime-landscape | https://raw.githubusercontent.com/org/repo/main/.research/agent-runtime-landscape/conclusion.md | Survey of agent execution runtimes and their tradeoffs. |
```

### Rules

- `topic` must match the directory slug used in `<research-root>/` so consumer mode can resolve it by name.
- `url` must point directly to a `conclusion.md` file (raw, not a rendered page).
- Freshness is read from the `## Last updated` field inside the fetched conclusion — the publisher sets it, not the registry row.
- Pin to a specific git ref or tag in the URL when stability matters more than currency (e.g., `?ref=v2025-Q2`). Use the default branch when you want the latest.
- Local research always wins. If `<research-root>/<topic>/conclusion.md` exists, it is used and the remote entry is ignored.
- To add a remote topic: add a row to `_sources/remote-topics.md` and commit. No other wiring needed.

## Change Log Rules

Each `changes.md` entry should capture:

- date
- what changed
- why it changed
- whether the conclusion changed materially
- which evidence or source triggered the update

## Done when

Before reporting done, check each of these against the result. Report any that fails.

- **C1.** With a user to answer, the first reply restates the question, what is in and out of scope, the time window, the kinds of source, and what the answer will look like, asks the user to confirm or correct it, and reports no findings.
- **C2.** With no user to answer, `topic.md` `## Scope` holds the restated scope with `Status: assumed`.
