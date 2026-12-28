---
status: proposed
date: 2026-12-23
human-oversight: confirmed
oversight-date: 2026-12-23
decision-makers: [Tom Howard]
consulted: [wr-architect:agent, wr-jtbd:agent]
informed: []
reassessment-date: 2027-03-23
---

# Incident and problem records use Local or GitHub tracking

## Context and Problem Statement

Projects can choose where outcome-led planning records live, but the incident
and problem skills currently tie record identity and lifecycle storage to local
files. Teams using GitHub Issues need shared incident and problem records there
without changing when an incident qualifies, how service restoration is verified,
or how root-cause work is tracked.

## Decision Drivers

- Restore service quickly, with a durable evidence trail and a clear handoff.
- Keep one authoritative record for each incident or problem.
- Preserve record history and relationships when a project moves to GitHub.
- Keep private evidence within its authorised audience during migration.

## Considered Options

1. **Choose one tracker for all incidents and problems (chosen).** A project
   that selects GitHub moves its existing records together so there is one
   place to find current records and follow their links.
2. **Keep mandatory local files and mirror them to GitHub.** Matching edits and
   transitions across two writable copies introduces drift and disclosure risk.
3. **Use GitHub for all projects.** This would break existing workflows that
   depend on offline access, local IDs, or an internal record audience.

## Decision Outcome

Chosen option: **Choose one tracker for all incidents and problems**.
Tom confirmed the revised workflow in this Codex chat on 2026-12-23:
“ratified”, following the brief that all records migrate together, links point
to GitHub, and GitHub takes over only after every record and link is verified.
Record an explicit project choice in versioned `.agents/itil.json`, separate
from the planner's configuration. Local projects continue using their existing
files. GitHub tracking uses one verified repository. A GitHub Project is optional.

Choosing GitHub migrates **every incident and problem**, including closed and
parked records. Preserve each record's type, lifecycle state, history and
evidence, then rewrite incident, problem and dependency links among those
records to point to their corresponding GitHub issues. Keep the old local IDs
as historical references and migration keys. After cutover, GitHub issue
references are authoritative, and all active incident and problem relationships
stay inside the chosen tracker. Links to upstream evidence still serve as evidence.

Local remains authoritative during migration. Reconcile each source record to
one GitHub issue so a partial run can resume without creating duplicates.
Verify that every current local record, intervening update, lifecycle state
and internal link is represented in GitHub before switching the project to
GitHub and retiring the Local records from active tracking. Hold exclusive
ownership of tracking writes from the final source snapshot through GitHub
readback and the configuration switch, so an intervening Local write cannot be
lost. Restoration continues during that window and its evidence is captured
privately for reconciliation in the selected tracker.

GitHub records distinguish incidents from problems and record the lifecycle
explicitly. Close an issue only at the terminal Closed state.

In GitHub mode this proposal replaces only the file-location, identifier, and
file-based state encoding clauses of ADR-011 and ADR-031. The Local layout
and its compatibility migration still apply to Local records. Incident
eligibility, severity, restoration evidence, and problem handoff remain
applicable. Problem triage, prioritisation and closure evidence also remain
applicable. Any existing tool that operates only on local files must say so
before acting in GitHub mode. Unattended GitHub backlog processing is outside
the initial scope.

Keep tracker setup and failed record writes off the restoration path. Record
the evidence in the authorised working context and reconcile it when the
selected tracker is available. A GitHub backend selection grants no disclosure
authority. Verify the destination and audience and keep private observations
within their authorised boundary.

## Consequences

Teams can follow an incident and its root-cause work in one tracker. Moving to
GitHub requires a verified migration, after which old local IDs resolve to their
migrated issues. Before retrying an ambiguous create or update, read the tracker
to avoid duplicate records or transitions.

## Confirmation

An operator choosing GitHub can find every former Local incident and problem,
including closed and parked records, in the chosen repository with its history,
correct state and working internal links. The project uses GitHub alone after
cutover. A Local project retains its existing paths and lifecycle.
Qualification exercises interrupted migration, changes made during migration
and unavailable-tracker restoration. Actual production use is still pending.

## Reassessment

Reassess if switching the default causes dual writes, if incident restoration
waits for tracker setup, or if GitHub-backed work needs unattended processing.
