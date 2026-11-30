# Research Method

How an investigation proceeds from question to conclusion. Applies to Draft, Update, and Durable modes.

## Source angles

An angle is an independent route to the answer: a different source type, community, or vantage point (for example: the spec and its decision record, maintainer issue threads, production postmortems, benchmarks). Two searches against the same kind of source are one angle.

List the planned angles in `topic.md` under `## Source angles` before collecting evidence.

## Stopping rule

- **Start** with 2–3 independent angles.
- **Stop** once 3–4 angles agree. More passes over agreeing sources add cost, not confidence.
- **Continue** when angles conflict: add passes aimed at the conflict until it is explained or clearly irreducible. Record what remains in `topic.md` `## Contradictions` and in the conclusion's strongest-counterevidence section.
- **When findings stay thin**, say so. Do not fill gaps with inference. Record the gap in the conclusion's thin-evidence section and list the follow-ups in `topic.md` `## Open questions` and the conclusion's recheck triggers.

## Per-angle delegation

When the runtime can spawn subagents and the question is broad enough to need several angles, delegate one subagent per angle. Give each its angle, the question and scope from `topic.md`, and ask it to return evidence entries in the `evidence.md` format (see `research-evidence.md`) plus any contradictions it found. For a narrow question or a runtime without subagents, work the angles in turn yourself.

Each angle's brief leaves out the working hypothesis: the cause, answer, or claim the owner suspects, including one the requester stated. Brief the angle with the question and its scope only, so its evidence is not steered toward the guess. A guess in the request is a hypothesis to test, not a finding to confirm.

Never delegate synthesis. Merging the angles, weighing contradictions, and writing `conclusion.md` stay with the agent that owns the topic, because the verdict depends on comparing angles no single subagent saw.

## Reproduced claims

A contested claim (one that angles disagree on, or that rests on a single angle) is marked `reproduced` only when a fresh angle reaches it without being told the claim. A fresh angle is one briefed after the claim surfaced, with no sight of the earlier angles' findings. An angle that was handed the claim to check confirms it at most: record that as support, not as a reproduction. Until a claim is reproduced, keep it in `topic.md` `## Contradictions` and say in the conclusion that it is not reproduced.

Record the result in the claim's `evidence.md` entry: `status: reproduced`, and in `notes`, the angle that reached it and that its brief left the claim out.
