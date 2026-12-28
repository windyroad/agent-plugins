---
name: wr-itil:work-problems
description: Drain the ITIL problem backlog in WSJF order using isolated Codex CLI iterations, governed commits, pushes, and releases.
---

# Work Problems in Codex

Continuously work the highest-priority actionable problem until the backlog is drained, the user stops, or a real governance dependency requires human direction. Run each selected problem in one fresh `codex exec` process and consume its structured result before continuing.

## Record tracking

Read the [shared tracking protocol](../manage-incident/references/record-tracking.md) before scanning local files. This workflow supports Local records only. If GitHub is authoritative, report that limitation and stop before acting on local records.

## Preflight

1. If `docs/problems/` is absent, direct the user to `/wr-itil:scaffold-intake` and stop.
2. Run the installed ITIL maintenance commands required by the repository, including layout migration, README reconciliation, catch-up scanning, stale upstream-cache checks, and unresolved-response checks. Resolve them from the plugin's bundled `bin/`; do not use source-repository paths.
3. Resolve the exact checkout with `git rev-parse --show-toplevel`. Preserve unrelated working-tree changes and record the pre-iteration status. Revert only paths proven to have been created by a failed iteration.
4. Check which native persisted Goal controls are callable in the **current session**. CLI protocol support, a tool name in documentation, another thread's Goal, or a stop-only control does not establish get/set capability for this orchestrator. Do not create or modify an unrelated thread to manufacture an anchor.

   **When both Goal get and set controls are callable**, anchor this orchestrator using those controls. These are Goal tool calls, not a slash command:
   - Call `thread/goal/get`. Reuse the active Goal only when it carries the canonical condition below; otherwise call `thread/goal/set` with that condition and active status before entering the loop.
   - Call `thread/goal/get` again at every continue-or-stop decision. Keep the Goal active while any ticket remains dispatchable. A slow process is not a blocker.
   - Call `thread/goal/clear`, when callable, only after the final summary prints a fresh Step 2.4 Gate (0) table showing zero dispatchable tickets followed by `ALL_DONE`, or after the summary records another canonical terminal condition: a Hard-fail halt naming the gate that could not complete, or quota exhaustion. If the completion control is unavailable, retain the actual terminal evidence and report that the Goal remains uncleared; do not claim that clearing succeeded.

   **When Goal get/set controls are unavailable** (including partial or stop-only capability), report the missing capability once and continue the loop with Gate (0)-only completion checks. Do not claim that an unanchored run has a persisted Goal. A missing Goal anchor or completion control is never a reason to halt, ask permission to continue, or restart the runtime. The anchor is defense-in-depth, never a prerequisite. This capability fallback does not turn an actual error from a callable Goal control into success; diagnose such errors truthfully under the normal failure contract.

   **Unconditional completion floor:** anchored and unanchored runs must rescan the open/known-error backlog and print a fresh Step 2.4 Gate (0) classification table before declaring `ALL_DONE`. Every ticket needs a concrete dispatchable or blocked classification; `ALL_DONE` requires zero dispatchable tickets. Missing or cleared Goal state never discharges this floor, and an unavailable anchor alone is not a Hard-fail gate.

   **Canonical Goal condition:**

   ```text
   The /wr-itil:work-problems AFK backlog drain is complete: the final summary printed in the conversation contains a Step 2.4 Gate (0) re-scan table (fresh open/known-error glob) classifying every ticket and showing ZERO dispatchable tickets, followed by the ALL_DONE sentinel — or the session ends with a Hard-fail halt directive naming the gate that could not complete — or the summary reports quota exhaustion.
   ```

## Loop

1. Read the problem index and current ticket files. Select the highest WSJF problem in the highest non-empty actionable tier. Use the documented tie-break rules.
2. Skip tickets whose required JTBD, decision, risk, or story-map oversight is unconfirmed. Record one structured outstanding question for each genuinely user-answerable dependency; do not ask mid-loop.
3. Run the relevance and stop-condition checks. Before declaring `ALL_DONE`, run the repository's unconditional pre-completion gates and rescan the backlog.
4. Dispatch exactly the selected ticket through the isolated Codex command below. Do not select or work a second ticket inside that process.
5. Wait for that same process. Do not cancel, replace, retry, or fan out merely because normal model execution is slow.
6. Classify the exit and stdout JSONL before consuming the final-output file. On success, validate the summary with `wr-itil-verify-iter-summary` and consume it. Malformed telemetry may be paired with an independently validated summary for truthful reporting only; it never authorizes recovery or continuation. On failure, retain the private evidence directory, apply the recovery contract below, and halt.
7. Run inter-iteration verification. If the iteration produced committed shippable work, complete the repository's governed push and release cadence when risk is within appetite. Above-appetite risk is a remediation instruction: reduce scope or split the change; never ask the user to approve risk above appetite.
8. Report only material progress, then rescan and repeat.

## Isolated Codex iteration

Build a self-contained prompt containing the selected ticket ID and title, the exact checkout, applicable confirmed decisions, and these requirements:

- invoke `/wr-itil:manage-problem <number>` and work only that problem;
- preserve unrelated work and use path-scoped staging;
- load and obey the installed governance skills, agents, and hooks;
- run focused tests and required architecture, JTBD, voice, accessibility, and risk checks when their gates apply;
- commit ordinary implementation work without a changeset; after its exact pipeline passes and release preparation is intentional, add one complete cumulative changeset in a separate commit;
- commit completed iteration work, but do not push or release;
- invoke `/wr-retrospective:run-retro` before the final response, commit any retro-owned briefing refresh through its governed path, and continue to the summary even if retro reports a non-blocking failure;
- end with one `ITERATION_SUMMARY` containing ticket, action, outcome, commit state, tests, risks, outstanding questions, remaining work, and notes.

Run the nested process in the outer session's installed Codex environment. Do not replace `CODEX_HOME` or ignore user configuration: the inherited plugin registry and hooks are the governance surface. Export the three AFK guards so pending interactive questions, oversight nudges, and machine-authored correction text do not leak into the isolated turn.

```bash
ITERATION_CHECKOUT="$(git rev-parse --show-toplevel)"
ITERATION_RUN_DIR="$(
  umask 077
  mktemp -d "${TMPDIR:-/tmp}/wr-itil-work-problems.XXXXXX"
)"
ITERATION_JSONL="$ITERATION_RUN_DIR/stdout.jsonl"
ITERATION_STDERR="$ITERATION_RUN_DIR/stderr.log"
ITERATION_FINAL="$ITERATION_RUN_DIR/final.txt"

export WR_SUPPRESS_PENDING_QUESTIONS=1
export WR_SUPPRESS_OVERSIGHT_NUDGE=1
export WR_SUPPRESS_CORRECTION_DETECT=1

codex exec \
  --ephemeral \
  --dangerously-bypass-approvals-and-sandbox \
  --dangerously-bypass-hook-trust \
  --cd "$ITERATION_CHECKOUT" \
  --json \
  --output-last-message "$ITERATION_FINAL" \
  "$ITERATION_PROMPT" \
  >"$ITERATION_JSONL" 2>"$ITERATION_STDERR"
ITERATION_EXIT=$?
```

The three output channels are load-bearing and must stay separate:

- `ITERATION_JSONL` carries stdout progress and error metadata only. Validate every non-empty line independently as JSON before scanning all valid records for `error` and `turn.failed`; never scrape the final agent message from this stream.
- `ITERATION_STDERR` carries diagnostics only. Never parse it as JSONL or print its raw contents, which may contain sensitive material.
- `ITERATION_FINAL` carries the final agent message. Read `ITERATION_SUMMARY` only from this file after the exit and metadata checks pass.

Remove `ITERATION_RUN_DIR` only after an error-free exit, fully valid JSONL, one validated selected-ticket summary, and completed checkout attribution. On any failure, retain the private directory and report its path plus the first malformed line number when applicable; do not print raw artifact contents.

## Error classification and recovery

Classify in this order:

1. A non-zero process exit halts the loop. Use the exit code plus valid JSONL error records and separately retained stderr diagnostics to report `quota exhausted`, `rate limited`, `authentication failed`, `service overloaded`, or `execution failed`; do not call a quota failure merely unavailable.
2. Exit zero with fully valid JSONL containing an `error` or `turn.failed` event also halts before summary parsing. Apply the same message classification. A final-output file does not override an error event.
3. Exit zero with any malformed JSONL line is `telemetry-inconclusive`. Record the first offending line number and independently validate the final-output file. Exactly one valid summary for the selected ticket may be used to report the worker's outcome and commit truthfully, but it does not authorize recovery, push, release, or another iteration because the malformed line may conceal an error event. Retain all three artifacts and halt.
4. Exit zero with fully valid JSONL and no error event permits final-output parsing. The file must contain exactly one valid `ITERATION_SUMMARY` for the selected ticket; otherwise halt as `invalid iteration summary`.

After every exit, record the checkout delta against the pre-iteration status for diagnosis, without mutation. Recovery may begin only after exit zero, error-free JSONL, and exactly one valid `ITERATION_SUMMARY` for the selected ticket. Missing, multiple, or wrong-ticket summaries halt without recovery. Then compare the checkout with the recorded pre-iteration status:

- A clean checkout proceeds normally.
- A coherent commit named by the valid summary proceeds to inter-iteration verification.
- Coherent staged work attributable only to the selected ticket may be recovered only after its focused tests and governance gates pass again in the outer session.
- Ambiguous, unstaged, or unrelated changes hard-block recovery. Report their paths and halt without mutation.
- When a failed iteration created known disposable paths, restore only the explicit verified path list with path-scoped Git commands. Never use a broad reset, clean, checkout, restore, or stash operation.

Never retry a failed or telemetry-inconclusive worker automatically. It may already have changed or committed the checkout; redispatch can duplicate or conflict with coherent work.

## Fix Proposal Rule

A fix proposal is a release row on a story map, never a new file under `docs/rfcs/`. The row has an identity from `wr-itil-next-rfc-id`, at least one story card, and a story whose `problems:` list names the driving problem. When no story map exists, author the complete unconfirmed proposal without asking permission: initial activities, identified release row, cards, and story files. Queue exactly one human decision to ratify the completed map, block dependent implementation until ratification, and continue independent work. A substantive change to an existing map, a new job, or an uncovered architectural choice still requires its existing human gate.

## Questions and Stop Conditions

- Batch outstanding questions at loop end with `request_user_input`, no more than four per call. Brief substance before IDs.
- Continue past skipped tickets when another actionable ticket exists.
- Stop only for an explicit user stop, a fully drained backlog, a governance dependency that blocks every remaining ticket, confirmed quota exhaustion, or an unrecoverable process or repository failure.
- Never describe a delayed process as unavailable, hung, or blocked without an actual error or terminal failure.

## Final Report

Report completed and skipped tickets, commits, tests, push and release outcomes, remaining backlog, and outstanding design questions. Preserve the distinction between committed, pushed, released, and production-verified states.
