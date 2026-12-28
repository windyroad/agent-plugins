---
status: proposed
date: 2026-12-28
human-oversight: unconfirmed
decision-makers: [Tom Howard]
reassessment-date: 2027-03-28
---

# Claude behavioural evaluations are opt-in in CI

## Context and Problem Statement

The paid Claude Code subscription is no longer available for CI. Its evaluation
job fails before running any checks. The maintainer directed CI to skip Claude
evaluations. Quality and documentation checks remain part of every delivery.

## Decision Drivers

- Routine CI must work without a paid Claude subscription.
- Skipped coverage must remain visible.
- Preserve the existing evaluation suite and its failure handling.

## Considered Options

1. Default to skipping the Claude job and require explicit repository opt-in.
2. Retain the mandatory job and require a paid subscription before any release.

## Decision Outcome

Chosen option: **Default to skipping the Claude job and require explicit repository opt-in**.
Run the job only when the GitHub Actions repository variable
`RUN_CLAUDE_EVALS` is `true`. An absent or false value skips the job.
This replaces the mandatory Claude CI cadence in ADR-075. It leaves the
suite, its assertions and enabled-job failure handling intact.

## Consequences

CI reports Claude coverage as skipped without opt-in. A maintainer can
opt in again with an authorised subscription. Other jobs retain their
own success and failure results.

## Confirmation

Observe a default GitHub Actions run where the Claude job is skipped and
Quality Gates and Documentation website run normally. Verify continued
coverage after any later opt-in.

## Reassessment

Review this opt-in if funded CI access becomes available again.
