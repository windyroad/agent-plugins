---
status: proposed
job-id: restore-service-fast
persona: tech-lead
date-created: 2026-04-16
human-oversight: confirmed
oversight-date: 2026-12-23
---

# JTBD-201: Restore Service Fast with an Audit Trail

## Job Statement

When production breaks, I want an evidence-first workflow that gets service restored quickly and hands the root-cause work to problem management, so I can separate "stop the bleeding" from "stop it happening again" without losing either.

## Desired Outcomes

- Incident lifecycle is explicit: investigating → mitigating → restored → closed
- Incidents and problems remain distinct in one project tracker. Choosing GitHub
  moves all existing records, history and relationships together. Old local IDs
  can be used to find their migrated issues.
- Hypotheses cite evidence (logs, repro, diff, metric) before any mitigation is attempted
- Reversible mitigations (rollback, feature flag, restart) are preferred over forward fixes
- Restoration triggers an explicit handoff to `wr-itil:manage-problem`, linking
  the incident to a new or existing problem in the same tracker.
- Authorised restoration continues during tracker downtime, with evidence captured
  privately and reconciled when tracking resumes.
- Timeline, observations, mitigations, and verification signals are captured as an audit trail

## Persona Constraints

- Needs consistent incident-response standards across teams and client engagements
- Requires auditability of AI-assisted incident work for post-incident review
- Cross-links to developer: workflow stays lightweight — low-severity incidents can skip the full template without breaking the lifecycle

## Current Solutions

Ad-hoc incident response in chat, post-mortems written from memory, root causes lost or merged into problem tickets by hand.

## Oversight

On 2026-12-23 Tom replied “ratified” to the brief for the all-records GitHub
migration, same-tracker links and verified cutover. Existing restoration,
evidence and incident-to-problem handoff outcomes continue to apply.
