# @windyroad/planning

## 0.7.9

### Patch Changes

- 1b00b8f: Planning now checks whether extra work helps deliver the agreed result. It drops unnecessary steps and continues while preserving required safeguards.

## 0.7.8

### Patch Changes

- fcb8945: Keep delivery plans and their history on child increments when creating or updating outcomes, comments and replans. Preserve confirmed results, evidence and required constraints while keeping operational next actions on increments and tasks.

## 0.7.7

### Patch Changes

- f9efb6b: Keep one increment in execution through required release and acceptance. Check actual unfinished delivery before owners or contributors start another increment, while preserving useful parallel tasks within the current increment and assessed replacements with explicit acceptance transfers.

## 0.7.6

### Patch Changes

- 2a26d2a: Check the consumer's computation and required inputs before accepting an API
  as a migration prerequisite. Distinguish representation changes from changes
  to projection loading, and independently challenge unsupported foundation work.
  Preserve documented downstream compositions and useful API-only increments.

## 0.7.5

### Patch Changes

- f26ab41: Keep GitHub outcome tickets focused on the intended result, constraints, and evidence of completion. Use GitHub child issues to plan each delivery increment. A new thread can find the current increment from the outcome ticket and update the child issues when the plan changes.

## 0.7.4

### Patch Changes

- 49bcfc1: Resume a confirmed outcome from a one-line ticket request and replan after each verified increment. Explain the benefits of feasible smaller workflow paths before choosing the next increment.

## 0.7.3

### Patch Changes

- da21e9b: Use workflow paths to find the smallest useful planning increment. Ask the planning reviewer to compare feasible slices and verify that the plan covers the full outcome.

## 0.7.2

### Patch Changes

- 2b6d0dc: Make GitHub planning tickets easier to scan. Put the result and next action first, state blockers once, and preserve required tracking evidence without repeating information GitHub already shows.

## 0.7.1

### Patch Changes

- 90e198d: Architecture reviews now identify the requirement, its source, and who enforces it before treating a design or test finding as blocking. Planning asks for clarification when that basis is missing and continues to require fixes for demonstrated violations.

## 0.7.0

### Minor Changes

- fd5319d: Use the existing architecture reviews to catch avoidable design complexity and tests that would pass with the original defect present. Planning requests the review for the exact implementation diff before integration and reuses its verdict at acceptance when the diff is unchanged.

## 0.6.1

### Patch Changes

- 49f3228: Support independent general reviewers with the complete installed reviewer instructions when named reviewers are unavailable in Codex. Preserve named dispatch, read-only review scope, required verdict formats and existing completion checks.

## 0.6.0

### Minor Changes

- 209d6f5: Requires increment cleanup and real local integration trials; directs additional risk treatments to the risk scorer.

## 0.5.0

### Minor Changes

- a463228: Adds an independently callable GitHub tracking setup skill with saved Increments hierarchy.

## 0.4.0

### Minor Changes

- 479079c: Remember each project's GitHub Issues or Local tracking choice across sessions and both skills. Add contribute to the standalone planning plugin. Assess initial and materially revised plans with five independent critics, and claim bounded contributions just in time. Keep Projects optional and leave necessary risk treatments to the risk scorer.

### Patch Changes

- 99c4b26: Fixed selected GitHub Project setup and ticket updates at delivery checkpoints, with verified saved fields, preserved ownership, and handoffs that retain recorded acceptance criteria.

## 0.3.0

### Minor Changes

- cedf163: Keep optional GitHub coordination current during active work, verify actual Project fields, and retire obsolete tasks without losing acceptance evidence.

### Patch Changes

- a27e1a7: Clarify goal playback, local tracking, required reviews and bounded discovery. Choose the smallest independently useful Now increment while preserving essential safeguards and the complete outcome.

## 0.2.0

### Minor Changes

- a7e0f6b: Offer optional GitHub Issues tracking for confirmed outcomes, reviewed increments
  and agent contribution tasks. Load a bundled coordination protocol for ownership,
  shared increment discussions, dependency handoffs and outcome-owner replanning,
  while preserving conversation/local planning and the ITIL compatibility command.

## 0.1.0

### Minor Changes

- b350fd2: Add outcome-led planning as the independently installable `@windyroad/planning`
  plugin for Claude Code and Codex. Keep existing ITIL planning commands working
  through a synchronized compatibility skill, and preserve personal skills during
  installation, updates and removal. Update package selection and documentation
  for the standalone workflow.

  Clarify that each interview turn requests one missing fact and that Next and
  Later stay undefined until evidence justifies further work toward the outcome.
