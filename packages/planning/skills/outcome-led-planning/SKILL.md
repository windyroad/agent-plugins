---
name: outcome-led-planning
description: Use when asked to achieve or deliver an outcome in an existing ticket, such as "achieve the outcome in ticket #123", even without a skill name. Also use for requested outcome-led planning or substantial work needing iterative delivery. Verify each Now increment, replan Now, Next and Later from evidence, and continue to the confirmed outcome. Skip routine single-step tasks.
---

# Outcome-led planning

Keep the confirmed outcome as the reference point; replan the means from evidence.

## Start from a tracked outcome

When asked to achieve the outcome in an existing ticket, follow this workflow through verified outcome completion. Resolve the ticket in the current project or from its link. Read the outcome, current plan revision and assessment, relevant discussion, and ownership before acting. Reuse the recorded confirmation and reviews when they cover the current outcome and executable plan. Apply the confirmation or assessment steps below when that evidence is missing or no longer applies. Honor active ownership and existing handoff rules.

In GitHub, find the current assessed Now among the outcome’s child increments using the GitHub coordination protocol. In Local tracking, read the separate delivery plan. Before starting or resuming, apply [increment admission](references/project-tracking.md#admit-one-increment-to-execution) against actual unfinished delivery; selecting Now alone does not authorize execution. After each verified increment, replan from the remaining gap. When the replacement Now passes review and admission, execute it in the same handoff, verify its result and repeat until the outcome is verified or a concrete blocker prevents progress. Use `contribute` for requests limited to helping with part of the outcome.

## Establish and confirm the SMART objective

State the intended result, observable completion evidence and required constraints. Put proposed technologies, delivery steps, order and tasks in the plan. Preserve mechanisms explicitly required by the user or an applicable decision as constraints. Keep optional or rejected approaches out of the outcome, including notes that say an approach is merely optional.

Read the relevant current evidence, project instructions, decisions, jobs, risk policy, and delivery workflow. Use that context before asking for information the user has already supplied.

Use SMART to make the objective specific, measurable through observable completion evidence, achievable against known constraints, relevant to the user's job, and time-bound using the user's stated deadline or timeframe. Qualitative evidence can establish success. Surface feasibility uncertainty instead of weakening the objective or promising certainty. Never invent numerical targets or dates. Preserve stated timing and prefer relative wording. Any added date must match verified context and its weekday. Never turn a guessed date into a new timing interview. If neither a time bound nor an explicit decision to omit one is established, ask one timing question and wait. If the user declines a time bound, record the exception honestly rather than claiming full SMART compliance.

If outcome information is unclear or missing, interview the user: **ask one focused question, then stop and wait for their answer before asking the next**. Select the next question from their actual answer and remaining uncertainty. Do not bundle questions, answer on their behalf, invent their intent, or resolve ambiguity by selecting a solution. Bounded read-only investigation can establish facts within existing authority.

One question requests **one missing fact**. Do not combine multiple information needs, such as who benefits and what is wrong, into a multipart question. Sharing a topic or using one question mark does not make it one question.

Once confident the outcome is captured correctly, **play back the complete objective, its completion evidence and material constraints, and ask the user to confirm or suggest changes. Wait for their response before creating an executable plan or beginning iteration.** This applies even when the initial request already supplies a clear goal. If they suggest changes, resolve them and replay the revised goal for confirmation. Existing explicit confirmation of that exact playback satisfies this gate; do not ask again solely because the session resumed.

For a fully specified outcome, ask only whether that exact playback is correct or needs changes, then wait. Do not append examples, clarification questions or a menu about formats, interfaces, technologies, beneficiaries or delivery options. Resolve necessary means after confirmation.

Keep the confirmed objective as the reference point throughout delivery. Ordinary replanning changes the means and does not repeat goal confirmation. A substantive change to the desired result, completion evidence or constraints requires renewed user confirmation before dependent planning or execution. Once the user has confirmed the exact outcome and authorised delivery, proceed through planning and the required independent reviews without asking for the same go-ahead again.

## Choose the tracking vehicle

After confirming the SMART outcome, read [project tracking and shared contributions](references/project-tracking.md). Both planning and `contribute` read the same project configuration, defaulting to `.agents/planning.json`. Reuse a saved or explicit choice. When none exists, ask one question: **GitHub Issues or Local?** Wait, save the answer, read it back, and reuse it across sessions. Preserve unrelated configuration and honor explicit changes; do not silently replace malformed or unsupported settings.

Local mode needs no GitHub account or Project. When GitHub is selected, read [the GitHub coordination protocol](references/github-coordination.md) before planning or tracker mutations. Invoke the installed [setup-github-tracking skill](../setup-github-tracking/SKILL.md) when selected setup is missing or incomplete; reuse verified complete setup. Project fields and views apply only to selected or required Projects. In GitHub tracking, account for each affected issue’s owner and acceptance. Track revisions on increments and tasks, including provisional increments and completed tasks. Preserve known values and identify required values still unresolved after inspection. Report a Project operation as pending only after confirming that a Project is selected or required. API availability does not establish selection. If selection is unknown, report it as unresolved and continue issue-side work. Configuration grants no access, messaging or automation authority.

## Build the current plan

Keep one authoritative plan separate from the outcome. In GitHub, the child increment issues together form the plan. Each child carries its own part. Remove or mark superseded any complete plan copied into the Now issue. Keep Now/Next/Later summaries and current-revision headings out of the outcome ticket and its comments. In Local tracking, keep separate Outcome and Delivery plan sections in the existing record. Save continuity in a permitted document location outside runtime configuration directories. Keep updates proportional.

Derive the remaining capability from the confirmed outcome and applicable decisions before selecting a foundation. Before calling a new API or other mechanism a prerequisite, trace the intended consumer's actual path and computation, compare direct reuse of existing capabilities, and establish what required behavior is missing. Where relevant, distinguish a producer's outputs from the direct inputs of the computation the consumer must run. Safe deployment and a rollback floor do not themselves establish necessity or beneficiary value. Keep useful API-only increments when their consumer need and dependency are evidenced; do not defer a contradiction in the proposed contract merely because consumer migration comes later.

Include:

- **Outcome reference:** point to the confirmed result and completion evidence.
- **Now:** one coherent release increment to work on now. Specify its intended result, scope, important assumptions or dependencies, verification, and what counts as delivered. Make it small enough to test, integrate, and learn from safely. A foundation increment is valid when its contribution and limits are explicit.
- **Next:** provisional subsequent release increments, describing their results and major dependencies with less detail. Their sequence and scope can change.
- **Later:** the broad direction beyond Next, at the highest level of uncertainty. Avoid speculative implementation detail and implied commitments.
- **Assessment:** the exact plan revision, five critic findings, conditions and unresolved blockers.

The plan MUST consider bounded tasks within Now and expose useful opportunities for others to contribute. A starting battle plan may describe likely work, dependencies and parallel opportunities without precreating, assigning or reserving all future tasks. In shared work, contributors create/reuse and claim bounded tasks just before work under the selected coordination rules. The increment owner keeps acceptance, sequence and integration clear and resolves overlap; explicit assignments and handoffs remain valid.

Reuse fitting code. Build required real cases fit for purpose: first, second, third; then refactor actual commonality and keep necessary differences. Do not extract a new shared abstraction before the third real implementation. Do not invent cases or abstractions. Call out implicit refactoring/cleanup in every Now increment; finish before final verification/acceptance and carry remaining responsibility through handover. Cleanup does not require extraction or a separate issue.

Do not fill Next or Later with invented features. If evidence does not yet justify further work toward the confirmed outcome, leave those horizons to be determined from verified remaining gaps. Preserve known delivery stages required by the objective.

Use INVEST as a quality check for **Now**: independently deliverable, negotiable means within the confirmed goal, valuable, estimable with uncertainty disclosed, small, and testable. Internal dependencies are acceptable when the whole increment remains coherently and safely deliverable. Do not manufacture precise estimates. Do not introduce story documents just to use INVEST; retain any story and approval requirements the project already imposes. Next and Later stay provisional and need less detail.

Choose the smallest independently useful business result. Name who benefits and the observable improvement, validated decision or capability. Split again if a smaller result has value; shared code does not justify bundling. Technical activity alone is insufficient. Retain required security, integrity, recovery and acceptance. Foundations need explicit value and limits; environment promotion stages are not automatically increments. Deliver the verified minimum and replan before adding work. Apply whenever Now changes; keep remaining delivery plans provisional.

When the outcome includes a workflow, use [use-case slicing](references/planning-details.md#use-case-slicing) to find useful increments. For other outcomes, use the beneficiary's observable improvement or a specific decision the work resolves. Check the proposed sequence against every outcome completion criterion, including obligations beyond the workflow, and place them according to their actual dependencies.

If uncertainty prevents bounded implementation, read [bounded discovery guidance](references/planning-details.md#bounded-discovery) and propose a small discovery increment with value, finite scope, stopping condition, output, verification and grounded qualitative effort. Keep implementation provisional and the final outcome unchanged.

Follow the project's existing delivery/promotion workflow, checks and authority. Do not invent preflights, resource/diff allowlists, gates, scripts or pipelines for hypothetical interference. Inspect test-environment results, repair through that workflow and promote when qualified; investigate actual interference and reassess material risk.

Complete every delivery stage required by the confirmed outcome and project workflow. A commit, green CI, or publication proves only its own stage.

## Assess before executing

Authorized bounded context and sample inspection may inform a proposed plan before these reviews; do not make simple read-only evidence gathering wait on a plan-review ceremony. Stay within existing access and project rules. Executing a formal discovery increment or implementing its findings still requires the reviews below.

Iterate each **initial or materially revised executable plan with five independent critics before dependent execution**: architect, JTBD, risk, cognitive accessibility and planning. Give them the confirmed outcome, exact revision, evidence, scope, assumptions, dependencies and project rules. Read [critic responsibilities](references/planning-details.md#critic-responsibilities) before requesting these reviews.

Task creation, claims and routine status updates within the assessed plan do not require five new reviews or renewed human confirmation.

Use available independent reviewers and identify substitutions. Follow the JTBD recommendation-review prefix where required; that review does not authorize edits. If a substantive critic is unavailable, report the exact missing capability and hold dependent implementation; continue authorized preparation. Do not self-approve, claim a pass or treat ordinary go-ahead as a missing review. Read [reviewer capability guidance](references/planning-details.md#independent-reviewer-capability).

Planner and implementer MUST NOT add speculative risk-reduction tasks, checks, tests, audits, gates or hardening. Do the requested work and required checks; **do not preempt the risk scorer.** The scorer directs additional treatments from the risk policy/register. Speculative work wastes resources, delays value and creates false confidence; remove it.

Resolve substantive findings from all five critics and reduce above-appetite risk under the applicable policy. Reassess affected critics after material changes until the exact plan revision is coherent and within appetite. Record the reviewer identities, assessed revision, verdicts and evidence in the existing issue or plan artifact; no new report or template is required. A completed review with unresolved substantive findings is not a pass. Distinguish forecast controls from controls already verified. Plan assessment does not replace concrete code, commit, push, release, or operational reviews required by the project.

When consuming plan or applied-diff reviews, check the requirement or invariant, its source, the enforcement owner and the evidence before turning a finding into blocking design or verification work. Keep unestablished assumptions as questions or advice. Ask the reviewer to clarify an unsupported blocking verdict before adding dependent work or treating the review as passed. Clarification alone does not reopen the plan review. Resolve demonstrated violations of established boundaries; adopt only the mechanism and verification needed to address them.

Perform reviews within existing authorization and policy. Replanning grants no wider scope, new external effects, persistent goals or automation authority.

## Deliver, verify, learn, replan

Execute the assessed **Now** increment through the applicable delivery workflow. Integrate independently safe changes promptly and preserve other owners' work. Keep unfinished functionality safely dormant where necessary.

At existing work checkpoints, compare what the beneficiary can now do or decide with the remaining acceptance gap. What evidence changed? Activity alone cannot answer that. Reconsider the approach immediately when scope grows substantially, prerequisites spawn more prerequisites, a new subsystem, infrastructure or process appears, a one-off fix becomes permanent machinery, or repeated attempts leave the same gap.

Before solving the next obstacle, ask whether it would still exist with a simpler approach. Trace significant work to the confirmed result, a binding decision or policy, an evidenced risk or constraint, or just the current design. Compare the smallest safe alternative. Keep necessary safeguards and acceptance evidence, even when complex. Drop or replace avoidable work regardless of effort already spent. Preserve recoverable work.

Resume the next concrete action that closes the gap. Judge materiality against the assessed plan, not the size of the discarded draft. Returning to that plan needs no new plan review. If unclear, check the agreed scope before assuming it changed. If the route materially changes the plan, update the affected increment, reassess it and resume. Follow existing confirmation rules for changed outcomes or constraints. This check needs no separate report, approval or size threshold.

Before integrating implementation changes, run the existing `wr-architect:review-design` applied-diff review on the exact patch, with the reviewed design, acceptance criteria and verification. If invoking its installed architect reviewer directly, follow the same scoped request and confirm that the returned verdict covers the current patch. Reuse a review that already covers that artifact and these checks. Resolve avoidable additions and verification that misses the original defect, then recheck the changed patch before integration. Carry the same scoped verdict into increment acceptance. A mechanical receipt failure does not invalidate a completed substantive review under the applicable fail-open policy.

Before tests or deployment, try new integrations locally with real requests within existing authority. Inspect actual behaviour/responses; build from these, not guessed shapes or mocks. Never first experiment in production. Read [integration guidance](references/planning-details.md#new-integrations).

For GitHub delivery, both discussion-reading checks are required during active work:

- **Regular reads:** read at bounded intervals while coding or waiting, including while cadence agreement is pending.
- **Event reads:** also read on joining or resuming and before dependent actions, pushes, scope or ownership changes, and handovers.

Follow the [work checkpoints](references/github-coordination.md#reconcile-tracking-at-work-checkpoints). Reconcile each affected record and selected Project from saved state; read back changes.

At each increment boundary:

1. **Verify:** compare actual results with the increment's acceptance criteria and overall objective. Before declaring completion, obtain the [independent acceptance check](references/planning-details.md#independent-increment-acceptance), then repair and recheck discrepancies.
2. **Learn:** record the material facts that changed understanding: invalidated assumptions, unexpected coupling, failures, useful measurements, and remaining uncertainty. Keep this brief and evidence-based.
3. **Replan:** rewrite Now from the remaining gap to the objective; revise, reorder, split, replace, or drop Next and Later items as evidence warrants. Do not mechanically promote the old Next item or retain work merely because it was planned.
4. **Reassess:** iterate the revised executable plan with the five independent critics above before its dependent work begins.
5. **Continue:** execute the new Now within authorization. Completing an increment is a planning checkpoint, not automatic completion of the user's task.

Replan earlier when evidence invalidates an assumption or makes the current increment unsafe, infeasible, or ineffective. Do not wait for its nominal release to reconsider it. Preserve recoverable work and respect action-specific safety and retry rules.

When verification fails, the increment remains unverified. Diagnose and repair within the assessed scope, or revise and reassess the plan if the evidence changes its scope, assumptions, sequence, or risk. Do not count a failed check as delivery and advance anyway.

## Improvise, overcome, adapt

Treat an obstacle as a prompt to find a workable route toward the confirmed outcome. A missing tool, failed command or recoverable check failure is a problem to diagnose and work through. Inspect the cause, use available equivalents, make bounded reversible repairs and try another practical approach within the assessed scope. Continue useful independent work while a dependency is unavailable. Do not stop or ask the user to resolve routine implementation choices you can handle.

Adapt the means while preserving the confirmed outcome, its completion evidence, constraints and authority. Reassess a materially revised executable plan. Persistence does not justify bypassing reviews, inventing access, weakening acceptance or blindly repeating an external action with an ambiguous result. Call the task blocked only when the remaining progress genuinely needs unavailable capability, authority or an irreducible user action after useful authorized alternatives have been exhausted; report that precise gap and the smallest action that unlocks it.

## Finish or report the exact blocker

Finish when the objective's completion evidence is satisfied. Record the verified result and useful learning; mark remaining speculative work unnecessary or outside the achieved objective. Do not manufacture another increment to keep the loop running.

Recording verified completion is a terminal status update, not another executable plan. Any newly proposed work still needs its own assessed plan.

Before handing back a blocker, finish useful authorized work, including running checks. Preserve work, distinguish completed increments from unfinished outcomes, and report the precise missing result, capability, authority or irreducible user action. Resume from fresh evidence when the blocker clears; do not restart completed effects.

Communicate the objective, consequential plan changes, decisions requiring input, exact blockers, and verified outcomes concisely. Avoid narrating routine commands or every review and wait.
