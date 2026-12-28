---
name: wr-itil:report-upstream
description: Report a local problem ticket as a structured issue against an upstream repository, with bidirectional cross-references and SECURITY.md-aware routing for security-classified tickets. Implements the contract in ADR-024, with ADR-033 governing problem-first classifier + default body shape.
allowed-tools: Read, Write, Edit, Bash, Glob, Grep, AskUserQuestion, Skill, Agent
---

# Report Upstream — Cross-Project Problem-Reporting Skill

Report a local `docs/problems/<NNN>` ticket upstream. **Prefer opening a pull request when the upstream accepts pull requests**; fall back to filing an issue otherwise (or a private security advisory when the ticket is security-classified). Discover upstream templates, fall through to a structured default when none exist, route security-classified tickets via the upstream's `SECURITY.md`, and back-write a cross-reference into the local ticket.

This skill implements the contract documented in [ADR-024](../../../docs/decisions/024-cross-project-problem-reporting-contract.proposed.md) (Cross-project problem-reporting contract). All step numbering below maps 1:1 to ADR-024 Decision Outcome.

[ADR-033](../../../docs/decisions/033-report-upstream-classifier-problem-first.proposed.md) (Report-upstream classifier is problem-first) partially supersedes ADR-024 Decision Outcome **Steps 3 and 5 only** — the classifier is problem-first with best-fit backward-compat fallback (per Step 3 below), and the structured default body is problem-shaped (per Step 5 below). ADR-024 Steps 1, 2, 4, 6, 7, 8 and all Consequences / Confirmation clauses remain in force unchanged.

The **ADR-024 amendment of 2026-04-25 (P070)** adds Step 4b (dedup check — own re-run + third-party search across issues and pull requests, followed by inline LLM semantic matching) and Step 5c (kind-aware comment path). AFK comments use the shipped `wr-risk-scorer:external-comms` gate; unresolved above-appetite prose is queued without halting the orchestrator.

## Record tracking

Read the [shared tracking protocol](../manage-incident/references/record-tracking.md) before scanning local files. This workflow supports Local records only. If GitHub is authoritative, report that limitation and stop before acting on local records.

## Invocation

```
/wr-itil:report-upstream <local-problem-id> <upstream-repo-url> [--severity <level>] [--classification <kind>] [--evidence-url <url>]
```

- `<local-problem-id>`: the `NNN` of the local ticket (e.g. `058`).
- `<upstream-repo-url>`: GitHub URL of the upstream repo (e.g. `https://github.com/anthropics/claude-code`).
- `--severity`: optional, overrides the local ticket's severity inference.
- `--classification`: optional, one of `bug`, `feature`, `question`, `security`. Inferred when absent.
- `--evidence-url`: optional, an external link (transcript, screenshot, gist) to include in the report.

## Step-0 deferral (ADR-027)

This skill **does NOT** implement ADR-027's Step-0 auto-delegation pattern. Per ADR-027 Scope, `report-upstream` is held for reassessment with the explicit note: *"narrow workflow; decided at implementation time for that skill"*. Reasons for deferring Step-0 here:

- The skill's main-agent context is the right place to read the local ticket, evaluate the security-path branch, and surface the missing-`SECURITY.md` `AskUserQuestion` to the user. Wrapping the flow in a subagent adds a hop without reducing main-agent context cost (the local ticket and ADR-024 contract still need to be in main-agent context for the user's interactive decisions).
- The interactive `AskUserQuestion` for the missing-SECURITY.md case (Step 6 below) is a per-decision turn the user owns; a subagent would have to bubble it back up anyway.
- The skill's footprint is small (one local doc edit + one or two `gh` API calls per invocation).

**Trigger to revisit**: if a second skill that reads upstream repo content lands (per ADR-024's Reassessment Criteria), reconsider whether the cross-cutting "read upstream" pattern should move into a Step-0-delegated subagent that this skill calls.

## Reciprocal sibling: scaffold-intake (P065 / ADR-036)

This skill files reports against an upstream's intake surface. Its reciprocal — [`/wr-itil:scaffold-intake`](../scaffold-intake/SKILL.md) — scaffolds the intake surface on a downstream project so that downstream can in turn be a target of further `report-upstream` calls. Together they close the ecosystem-level intake-shape discipline P055 partial coverage left open. Adopters who run this skill against a target without an `.github/ISSUE_TEMPLATE/` directory should be encouraged to suggest the target adopt `/wr-itil:scaffold-intake` to gain the full problem-first intake set this skill prefers (per ADR-033 Step 3 classifier).

[ADR-036](../../../../docs/decisions/036-scaffold-downstream-oss-intake.proposed.md) is the design record for the reciprocal-scaffolding side; it establishes the layered triggers (first-run prompt + pre-publish gate + optional CI check) and the marker-suppressed lifecycle.

## Voice-tone gate interaction (ADR-028)

The skill's `gh issue create` (Step 5), `gh pr create` (Step 5b), `gh issue comment` / `gh pr comment` (Step 5c) and `gh api repos/.../security-advisories` (Step 6) calls are **on the gated surface list per [ADR-028](../../../docs/decisions/028-voice-tone-gate-external-comms.proposed.md)** (Voice-tone gate on external communications). Expected behaviour during these tool calls:

1. The voice-tone gate fires `PreToolUse:Bash` with a deny-plus-delegate response.
2. The hook delegates to `wr-voice-tone:agent` to review the drafted body for brand-voice + tone alignment against `docs/VOICE-AND-TONE.md`.
3. Once the agent's marker lands, the same `gh issue create` or `gh api` call retries and proceeds.

The skill should treat this transient deny-plus-delegate as the expected path, not as an error. The voice-tone agent's review covers only the prose body of the upstream report (issue body, advisory body); structural fields (template field IDs, plugin name, version) are not in voice-tone scope.

If `wr-voice-tone:agent` is not installed in the project, the gate is dormant and the skill proceeds without delegation.

**A pull request carries two outbound surfaces; only one of them is gated.** The prose must be reviewed, but the shipped hook extracts only the `--body` value. Before `gh pr create`, explicitly send the **combined title and body** through `wr-risk-scorer:external-comms` and `wr-voice-tone:external-comms`; the hook then enforces the body review on the command itself. The **diff is not gated by anything**. Nothing in this repo scores a diff against an upstream's policy or contribution standards. Read the diff yourself before opening the pull request; that gap is tracked as P497 and is deliberately not closed by this skill.

Two mechanical notes so a re-route is not mistaken for a defect:

- The surface label is part of the gate's marker key. A body first reviewed as an issue and then re-routed to a pull request misses its marker and pays a second full review by both evaluators, even though the prose is byte-identical. Expected, not a bug.
- The gate's surface regex anchors on a command start, a `;`, an `&&` or a `||`. A **piped** invocation (`… | gh pr create`) does not match and the gate silently no-ops. Invoke `gh pr create` in an anchor-matching form.

## Steps

### 1. Read the local problem ticket

Dual-tolerant lookup spans flat layout AND per-state subdir layout (RFC-002 migration window):

```bash
LOCAL_TICKET=$(ls docs/problems/${LOCAL_ID}-*.{open,known-error,verifying,closed}.md docs/problems/*/${LOCAL_ID}-*.md 2>/dev/null | head -1)
[ -n "$LOCAL_TICKET" ] || { echo "Error: local ticket P${LOCAL_ID} not found in docs/problems/"; exit 1; }
```

Extract:
- Title (from H1).
- Status (from frontmatter Status field — Open / Known Error / Verification Pending / Closed).
- Description, Symptoms, Workaround, Impact Assessment, Root Cause Analysis sections.
- Priority and severity classification (look for a `security` label or a `## Security classification` section — see Step 4).

If the ticket is not found, halt with a clear error: `Error: local ticket P<NNN> not found in docs/problems/. Did you mean a different ID?`

### 2. Discover upstream metadata, contribution guidance, and issue templates

```bash
UPSTREAM_OWNER_REPO=$(echo "$UPSTREAM_URL" | sed -E 's|https?://github.com/([^/]+/[^/]+)(/.*)?|\1|')
REPO_JSON=$(gh api "repos/${UPSTREAM_OWNER_REPO}")
TEMPLATES_JSON=$(gh api "repos/${UPSTREAM_OWNER_REPO}/contents/.github/ISSUE_TEMPLATE" 2>/dev/null)
CONTRIBUTING_MD=$(gh api "repos/${UPSTREAM_OWNER_REPO}/contents/CONTRIBUTING.md" --jq '.content' 2>/dev/null | base64 -d)
PR_TEMPLATE_MD=$(gh api "repos/${UPSTREAM_OWNER_REPO}/contents/.github/PULL_REQUEST_TEMPLATE.md" --jq '.content' 2>/dev/null | base64 -d)
```

If the conventional contribution files are absent, also try `.github/CONTRIBUTING.md`, `.github/pull_request_template.md`, and `docs/PULL_REQUEST_TEMPLATE.md`. A 404 for any optional file means absent; cache successful responses for Steps 4c and 5b. A failure fetching `REPO_JSON` is fatal because its `archived`, `disabled`, and `default_branch` fields govern the route and checkout.

Parse the response:
- HTTP 200 with a JSON array → upstream has templates. List the names + types (`.yml` for forms, `.md` for legacy markdown templates).
- HTTP 404 → upstream has no `.github/ISSUE_TEMPLATE/` directory; treat as no-templates (proceed to structured default in Step 5).
- Other HTTP error (rate-limit, network) → halt with a clear error and the response body so the user can retry.

For each `.yml` template found, fetch the file via `gh api repos/<owner>/<repo>/contents/.github/ISSUE_TEMPLATE/<filename>` and parse the `name:` frontmatter field plus the `body:` field-IDs that have `validations.required: true`.

### 3. Classify the local ticket and pick the best-matching template

This step is governed by [ADR-033](../../../docs/decisions/033-report-upstream-classifier-problem-first.proposed.md) (Report-upstream classifier is problem-first), which partially supersedes ADR-024 Decision Outcome Step 3. Classification is **problem-first with best-fit backward-compat fallback** — upstream repos that have adopted the problem-first intake shape (per `@windyroad/itil`) are targeted first; older repos that still ship bug/feature/question templates are served via a fallback.

**Preference order** (first match wins):

1. **`problem` shape (primary)** — any of the tokens `problem`, `issue`, `concern`, `defect`, `gap` appear in the local ticket title or body; or the body contains a scoped-npm package reference (`@scope/name`); or the body contains any of `root cause`, `reproduction`, `workaround`. This is the default for tickets authored via `/wr-itil:manage-problem`.
2. **`bug` shape (backward-compat fallback)** — no primary tokens match, and the prose is defect-like (contains `broken`, `fails`, `error`, `bug`, `regression`, or a specific observed-vs-expected contrast). Produces a bug-shaped body only when the upstream has no `problem-report.yml`.
3. **`feature` shape (backward-compat fallback)** — no primary tokens match, and the prose is proposal-like (contains `would be nice`, `enhancement`, `feature request`, `could we`, `wish`).
4. **`question` shape (backward-compat fallback)** — trailing fallback when the prose is a genuine question (ends in `?`, contains `how do I`, `is there a way`).

The CLI `--classification` argument overrides the heuristic. The security-path check in Step 4 fires **before** this classifier — security-classified tickets bypass the classifier entirely.

**Template-discovery preference order** (extends ADR-024 Step 1; search the upstream `.github/ISSUE_TEMPLATE/` directory in this order, first match wins):

1. `problem-report.yml` — preferred; the Windy-Road problem-first shape.
2. `problem.yml` — alternate naming for problem-shaped templates.
3. `problem-report.md` / `problem.md` — legacy markdown variants of the problem-shaped template.
4. `bug-report.yml` / `bug.yml` / `bug-report.md` / `bug.md` — if primary classifier picked `bug` shape OR no problem template exists and fallback is `bug`.
5. `feature-request.yml` / `feature.yml` / `feature-request.md` — `feature` shape fallback.
6. `question.yml` / `question.md` — `question` shape fallback. If absent, the upstream's `config.yml` likely routes questions elsewhere (Discussions); halt and surface the routing target.
7. Structured default body per Step 5 below — if no template matches.

Log the matched template name (or `structured default`) in the Step 7 back-write. If no template matches the classification, fall through to the structured default in Step 5.

### 4. Security-path routing check

The local ticket is **security-classified** if any of:
- Its title contains `security`, `vulnerability`, `CVE`, `disclosure`, `RCE`, `injection`, `XSS`, or `auth bypass`.
- Its frontmatter `Priority:` line contains a `security` label.
- The ticket body has a `## Security classification` section.
- The CLI `--classification security` argument was passed.

If security-classified, route to Step 6. Otherwise, route to Step 4b (dedup check), then Step 4c (choose the outbound artefact), then Step 5 or Step 5b.

Security classification is checked **first and wins outright**. A security-classified ticket never reaches Step 4c, so it can never be routed to a pull request — the private disclosure path in Step 6 stands exactly as it is.

### 4c. Choose the outbound artefact — pull request or issue (ADR-117)

This step is governed by [ADR-117](../../../docs/decisions/117-prefer-an-upstream-pull-request-over-an-issue.proposed.md) (Prefer an upstream pull request over an issue when the upstream accepts pull requests), which adds this branch alongside ADR-024's confirmed reporting contract and ahead of Step 5.

**Prefer a pull request. File an issue when one of the four fallbacks below applies.**

#### The predicate is "does this upstream accept pull requests"

It is **not** "do we have write access". Fork-and-PR is the ordinary way a third party contributes, and it needs no permission we have to negotiate for. Most adopters of this plugin are consumers of their dependencies, not owners of them — a write-access predicate would make this whole branch a no-op for exactly the case the skill was written for.

Read the signal from the discovery calls Step 2 makes:

- The `repos/<owner>/<repo>` payload's `archived` and `disabled` flags. Either one true → the upstream is not accepting contributions.
- The presence of `CONTRIBUTING.md`, or of a pull-request template fetched in Step 2. Either is positive evidence that pull requests are wanted.
- An explicit statement in `CONTRIBUTING.md` that the project does not accept outside contributions.

**On an absent or ambiguous signal, default to "accepts".** Do not escalate through a probe ladder to prove acceptance — a refuse-unless-proven predicate is the same failure mode ADR-024 already rejected when it declined to refuse upstreams that ship no issue templates. State which signal was read, or say the signal was absent and the default applied. Do not write "upstream likely accepts pull requests".

#### File an issue instead when

1. **The upstream does not accept contributions.** Archived, disabled, or says so.
2. **The fix needs a design decision that is the maintainers' to make.** More than one defensible approach, and picking between them is their call, not ours.
3. **The ticket is security-classified.** Already routed at Step 4 — this fallback records that the routing exists, and it is Step 6's private path that runs, not this one. Nothing here re-asserts the pre-P270 blanket ban.
4. **There is no defensible fix in hand.** A symptom, or even a confident diagnosis, is not a change we can responsibly author in a codebase we do not know.

#### Fallback 4 is decided silently — never ask the reporter

The reporter describes a symptom. That is the whole of their obligation and this decision must not touch it. **Do not raise an `AskUserQuestion` about whether to write a patch.** The skill already carries two interactive gates (Step 4b dedup, Step 6 missing-`SECURITY.md`); a third would push intake past the couple of minutes beyond which a report simply gets abandoned, and it would be asking the reporter to ratify a judgement the agent is there to make.

The preference is a preference. It never converts the reporter into a patch author. The added cost lands on agent time and token budget, not on anyone's attention.

#### Draft the issue body first; the pull request is an upgrade of it

Compose the Step 5 issue body **before** attempting the pull request, always. Then attempt the pull request. If the attempt fails for any reason — fork refused, patch will not apply, upstream tests red, effort budget spent — **file the already-drafted issue** rather than aborting.

Without this, a failed pull-request attempt loses a report that the issue-only path would have filed, which is strictly worse than not having tried.

#### Effort budget

Spend at most **20 minutes of wall-clock and 3 attempts** on getting a working patch. Past that, fall back to fallback 4 and file the drafted issue. The budget is a real number rather than a judgement call because an open-ended "author a fix in an unfamiliar codebase" is how a loop burns a quota and how an idle guard that measures progress in commits kills a session doing legitimate work.

### 4b. Dedup check (P070)

This step is governed by the [ADR-024](../../../docs/decisions/024-cross-project-problem-reporting-contract.proposed.md) 2026-04-25 amendment, which adds dedup checking to the Decision Outcome step list (P070). Two duplication windows close at the same insertion point: own re-run (4b.1) and third-party search (4b.2). Both branches share the same AskUserQuestion surface and AFK risk-gated queue-and-continue behaviour.

> **Serves**: JTBD-004 (cross-repo coordination — dedup is the difference between coordination and spam), JTBD-001 (solo developer "without slowing down" — dedup protects the user from policing upstream duplicates manually), JTBD-006 (AFK persona — risk-gated queue-and-continue avoids duplicate firing), JTBD-101 (clear pattern — pattern ships without a duplication hole).

#### 4b.1. Own re-run check

Detect whether the local ticket already records a previous upstream report. The `## Reported Upstream` section is written by Step 7 (cross-reference back-write) on a successful prior invocation; its presence means the skill has already filed (or commented) for this local ticket.

```bash
LOCAL_URL=$(grep -A5 '^## Reported Upstream' "$LOCAL_TICKET" | grep -oE 'https?://[^ )]+' | head -1)
LOCAL_DISCLOSURE=$(grep -A5 '^## Reported Upstream' "$LOCAL_TICKET" | sed -n 's/^- \*\*Disclosure path\*\*: //p' | head -1)
case "$(printf '%s' "$LOCAL_DISCLOSURE" | tr '[:upper:]' '[:lower:]')" in
  *pull*request*) LOCAL_KIND="pull-request" ;;
  *) LOCAL_KIND="issue" ;;
esac
if [ -n "$LOCAL_URL" ]; then
  echo "Local ticket P${LOCAL_ID} already records an existing upstream ${LOCAL_KIND}: $LOCAL_URL"
  # Branch interactive vs AFK below.
fi
```

**Interactive branch** — use `AskUserQuestion` per ADR-013 Rule 1:

- `header: "Existing upstream report"`
- `multiSelect: false`
- Options:
  1. `Halt — local ticket already records ${LOCAL_URL}` (Recommended) — abort the invocation; the existing report is current.
  2. `Comment on the existing upstream report` — route to Step 5c with the existing URL's number and `${LOCAL_KIND}`; appropriate when new evidence has emerged since the previous report.
  3. `File a new upstream issue anyway (override)` — explicit override after user has reviewed the existing record and judged the second filing warranted (e.g. previous report was closed without resolution and a fresh tracker is needed).

**AFK / non-interactive branch** — apply the external-communications gate in the AFK behaviour summary. Below-appetite prose comments on the existing `${LOCAL_KIND}`; unresolved above-appetite prose is queued and the orchestrator continues.

#### 4b.2. Third-party search

Detect whether a different reporter (or another agent in a parallel session) has already filed a similar issue against the upstream. The Direction decision (2026-04-21) pins a two-stage mechanism: a `gh issue list --search` pre-filter that trims candidates to ~5-10, followed by an **inline LLM semantic match** that judges each candidate's body against the proposed report.

```bash
# Stage 1: gh-search pre-filter on title keywords (cheap, ~500ms-2s).
KEYWORDS=$(extract_3-5_keywords_from "$LOCAL_TICKET_TITLE + $LOCAL_TICKET_DESCRIPTION")
ISSUE_MATCHES=$(gh issue list \
  --repo "$UPSTREAM_OWNER_REPO" \
  --state all \
  --search "$KEYWORDS" \
  --json number,title,state,url \
  --limit 10)

# ADR-117: `gh issue list` does NOT return pull requests. Now that this skill
# opens pull requests, searching issues alone leaves the whole pull-request
# window open — including against pull requests we opened ourselves.
PR_MATCHES=$(gh pr list \
  --repo "$UPSTREAM_OWNER_REPO" \
  --state all \
  --search "$KEYWORDS" \
  --json number,title,state,url \
  --limit 10)

MATCHES=$(jq -cn \
  --argjson issues "$ISSUE_MATCHES" \
  --argjson prs "$PR_MATCHES" \
  '($issues | map(. + {kind: "issue"})) +
   ($prs | map(. + {kind: "pull-request"}))')
```

Carry the artefact kind alongside each candidate. Step 5c needs it to pick between `gh issue comment` and `gh pr comment`, and the user needs it to judge a match — "already fixed in an open pull request" is a different situation from "already reported in an open issue".

For each candidate returned by Stage 1, fetch the full body and run **Stage 2 — inline LLM semantic judgement**:

```bash
# Stage 2: per-candidate body fetch + inline classification.
while IFS=$'\t' read -r kind n; do
  if [ "$kind" = "pull-request" ]; then
    CANDIDATE=$(gh pr view "$n" --repo "$UPSTREAM_OWNER_REPO" --json title,body,state,url)
  else
    CANDIDATE=$(gh issue view "$n" --repo "$UPSTREAM_OWNER_REPO" --json title,body,state,url)
  fi
  # Inline LLM judgement: read {local ticket Description + Symptoms, candidate title + body}
  # and return one of: same-problem | different-problem | uncertain.
  # No subagent dispatch — Direction decision 2026-04-21 pins inline classification
  # for simplicity. Promotion to a `wr-itil:dedup-check` subagent is a future
  # ADR amendment if architect review later flags context-isolation concerns.
done < <(echo "$MATCHES" | jq -r '.[] | [.kind, .number] | @tsv')
```

Notes on inline LLM classification:

- **No subagent dispatch.** The skill's main-agent context already has the local ticket loaded (Step 1) and the candidate body in scope after `gh issue view`. The Direction decision (2026-04-21) pins inline classification to keep the dedup affordable; the gh-search pre-filter trims input to ~5-10 candidates so the inline reads stay bounded.
- **Verdicts**: `same-problem` (route to AskUserQuestion with the matched URL); `different-problem` (skip, continue); `uncertain` (always surface to user — never auto-resolve).
- **Heuristic for "same problem"**: same root cause described, overlapping symptoms, same affected component or scoped npm package. Different reproduction environment alone does NOT downgrade to `different-problem` — environment heterogeneity is normal.

If Stage 2 produces one or more `same-problem` matches, surface them to the user in interactive mode:

- `header: "Existing upstream issue may match"`
- `multiSelect: false`
- Options:
  1. `Comment on #<N> (Recommended) — <title>` — one option per `same-problem` match; routes to Step 5c with that issue number.
  2. `File a new upstream issue anyway (override)` — explicit override; user has reviewed the matches and judged them distinct.
  3. `Cancel` — abort without filing or commenting.

`uncertain` matches surface alongside `same-problem` matches with their verdict labelled, so the user can review. The skill never auto-resolves an `uncertain` verdict.

**AFK / non-interactive branch** — apply the external-communications gate in the AFK behaviour summary, preserving the matched artefact kind. Below-appetite prose comments on the matching issue or pull request; unresolved above-appetite prose is queued and the orchestrator continues.

**Queued Upstream Report save format** (used by both 4b.1 and 4b.2 when risk cannot be reduced within appetite):

```markdown
## Queued Upstream Report

- **Drafted**: <YYYY-MM-DD>
- **Target upstream**: <upstream-repo-url>
- **Queue reason**: dedup match (own re-run | third-party `same-problem`) — external-communications risk remains above appetite
- **Matched URL(s)**: <existing-issue-or-report-URL(s)>
- **Drafted body**:

  <the body that would have been posted as a comment or new report, ready for review>
```

Queue an `outstanding_questions` entry and include the queued report in the progress summary; do not halt the orchestrator.

### 5. Public-issue path

This step is governed by [ADR-033](../../../docs/decisions/033-report-upstream-classifier-problem-first.proposed.md) (Report-upstream classifier is problem-first), which partially supersedes ADR-024 Decision Outcome Step 5. The primary structured default body is **problem-shaped** and mirrors the `/wr-itil:manage-problem` ticket shape; the bug-shaped / feature-shaped / question-shaped bodies are retained as fallback-only templates for the backward-compat branches of the Step 3 classifier.

If the upstream had a matching template (Step 3), fill its required fields from the local ticket. Field-mapping table for the problem-first case (problem-report.yml template):

| Upstream template field (typical) | Local ticket source |
|---|---|
| `plugin` / `package` / `module` | Inferred from upstream repo name or local ticket's "Affected plugin / component" |
| `version` (single-slot version field) | Per ADR-033 amendment 2026-05-03 (P128) — populate with the local plugin version from the consolidated `## Versions` schema below; the full `## Versions` block is ALSO appended to the body's prose so the upstream maintainer has both the template's structured slot AND every version dimension. |
| `claude-code-version` | `claude --version` if the report originates from a Claude Code session |
| `os` | Local ticket's environment notes; or `uname -srm` of the reporting host |
| `description` | Local ticket's `## Description` section |
| `symptoms` | Local ticket's `## Symptoms` section |
| `workaround` | Local ticket's `## Workaround` section (or "None identified yet.") |
| `frequency` | Local ticket's `## Impact Assessment` Frequency line |
| `evidence` | Commit SHAs, test output, transcript excerpts from Investigation Tasks |

#### Versions schema (ADR-033 amendment 2026-05-03, P128)

Every body — matched-template path AND structured-default fallback — MUST include a labelled `## Versions` section carrying the five-field schema below. Missing fields render as `not detected` (normative MUST per ADR-033 amendment); omitting a field entirely is non-compliant because triage cannot distinguish *field omitted because not applicable* from *detection failed*.

```markdown
## Versions

- Local plugin: `@windyroad/<pkg>@<version>` (or "not detected" if reporting against a non-windyroad package)
- Upstream package: `<pkg>@<version>` (or "not detected" if not applicable)
- Claude Code CLI: `<claude --version output>` (or "not detected")
- Node: `<node --version output>` (or "not detected")
- OS: `<uname -srm output or platform detection>` (or "not detected")
```

**Auto-population sources** (best-effort; each source returns "not detected" on failure rather than crashing the skill):

- **Local plugin** — read `package.json` for `@windyroad/*` dependencies; or run `claude plugin list --json` and pick the matching plugin.
- **Upstream package** — `gh api repos/<owner>/<repo>/releases/latest` (GitHub-hosted) or `npm view <pkg> version` (npm-published); fall back to the local ticket's environment notes if neither resolves.
- **Claude Code CLI** — `claude --version`.
- **Node** — `node --version`.
- **OS** — `uname -srm` (POSIX) or platform-equivalent.

Cost note: `gh api` and `npm view` are network calls; cache within a session where reasonable. The five-field schema is fixed so downstream consumers (P129's inbound version-aware classifier, when it lands) parse against a stable surface.

For upstream repos whose matched template is `bug-report.yml` / `feature-request.yml` / `question.yml` (Step 3 backward-compat fallback), the skill fills the corresponding field set: `reproduction` ← `## Symptoms`; `expected` / `actual` ← observed-vs-expected contrast lines under `## Description`; `proposal` (for features) ← `## Description`.

#### Structured default body — problem-shaped (primary, per ADR-033)

Use this body when the Step 3 classifier picked `problem` shape AND the upstream has no `problem-report.yml` / `problem.yml` / `problem-report.md` / `problem.md`:

```markdown
## Description

<one-paragraph synthesis of the local ticket's Description>

## Symptoms

<bullet list from local ticket's Symptoms>

## Workaround

<from local ticket's Workaround section; "None identified yet." if absent>

## Affected plugin / component

<inferred from the local ticket's Impact Assessment or inferred from context>

## Frequency

<from the local ticket's Impact Assessment "Frequency" line>

## Versions

- Local plugin: `@windyroad/<pkg>@<version>` (or "not detected")
- Upstream package: `<pkg>@<version>` (or "not detected")
- Claude Code CLI: <claude --version output> (or "not detected")
- Node: <node --version output> (or "not detected")
- OS: <uname -srm output> (or "not detected")

## Evidence

<commit SHAs, test output, transcript excerpts — drawn from the local ticket's Investigation Tasks>

## Cross-reference

Reported from <downstream-repo-url>/<local-ticket-relative-path>

This issue is tracked locally as P<NNN> in the downstream project's `docs/problems/` directory.
```

The body MUST include the `## Cross-reference` section so Step 7's back-write contract works (the downstream ticket's `## Reported Upstream` section records the upstream URL; the upstream issue body records the downstream reference). The body MUST also include the labelled `## Versions` section per the ADR-033 amendment 2026-05-03 (P128); see the Versions schema block under Step 5's field-mapping table for the five-field contract and "not detected" rendering rule.

#### Structured default body — bug-shaped (fallback-only)

Use this body only when the Step 3 classifier picked `bug` shape as backward-compat fallback (no primary `problem` tokens matched) AND the upstream has no matching template:

```markdown
## Summary

<one-paragraph synthesis of the local ticket's Description>

## Steps to reproduce

<bullet list or numbered steps from local ticket's Symptoms>

## Expected behaviour

<from local ticket>

## Actual behaviour

<from local ticket>

## Versions

- Local plugin: `@windyroad/<pkg>@<version>` (or "not detected")
- Upstream package: `<pkg>@<version>` (or "not detected")
- Claude Code CLI: <claude --version output> (or "not detected")
- Node: <node --version output> (or "not detected")
- OS: <uname -srm output> (or "not detected")

## Cross-reference

Reported from <downstream-repo-url>/<local-ticket-relative-path>

This issue is tracked locally as P<NNN> in the downstream project's `docs/problems/` directory.
```

The bug-shaped fallback also includes the labelled `## Versions` section per the ADR-033 amendment 2026-05-03 (P128) — schema and "not detected" rendering rule are common to both default body shapes.

#### Structured default body — feature-shaped (fallback-only)

Use this body only when the Step 3 classifier picked `feature` shape as backward-compat fallback AND the upstream has no matching template:

```markdown
## Proposal

<one-paragraph synthesis of the local ticket's Description>

## Motivation

<why this matters, from local ticket's Impact Assessment>

## Alternatives considered

<from local ticket's Root Cause Analysis or Candidate fix options>

## Cross-reference

Reported from <downstream-repo-url>/<local-ticket-relative-path>

This issue is tracked locally as P<NNN> in the downstream project's `docs/problems/` directory.
```

#### Structured default body — question-shaped (fallback-only)

Use this body only when the Step 3 classifier picked `question` shape as backward-compat fallback AND the upstream has no matching template (and no `config.yml` re-routing to Discussions):

```markdown
## Question

<the question itself, from the local ticket's title or Description>

## Context

<what prompted the question, from local ticket's Description or Symptoms>

## Cross-reference

Reported from <downstream-repo-url>/<local-ticket-relative-path>

This issue is tracked locally as P<NNN> in the downstream project's `docs/problems/` directory.
```

Retain the completed issue-shaped body separately so a failed pull-request attempt cannot overwrite its fallback:

```bash
ISSUE_BODY="${FILLED_BODY}"
```

Open the issue:

```bash
gh issue create \
  --repo "${UPSTREAM_OWNER_REPO}" \
  --title "${TITLE_PREFIXED_BY_TEMPLATE}" \
  --body "${ISSUE_BODY}"
```

Do **not** pass `--label` on this call (P207). Labels are supplied by the matched template's YAML `labels:` frontmatter and applied by GitHub when the issue form is submitted; passing `--label <name>` for a label that has not been pre-created on the upstream repo causes `gh issue create` to hard-fail with `could not add label: '<name>' not found`. The flag is redundant when the matched template carries `labels:` and a hard-fail surface when it does not. If the upstream has no matched template at all (structured-default body path, Step 3 preference order item 7), omit labels entirely — leave triage to the upstream maintainer's existing routing.

Capture the returned issue URL. The voice-tone gate per ADR-028 may delegate-and-retry; treat this as expected (see "Voice-tone gate interaction" above). Proceed to Step 7 once the issue is created.

### 5b. Pull-request path (ADR-117)

Reached when Step 4c chose a pull request. The Step 5 issue body is already drafted at this point and is held as the fallback.

#### The body defers to the upstream's own template

ADR-033's structured default is a **problem report** — Description, Symptoms, Workaround, Affected plugin, Frequency, Versions, Evidence, Cross-reference. That shape is incoherent on a pull request, where the diff already resolves the symptoms it would recite. ADR-033's classifier and its structured default remain unchanged and in force on the issue branch; only this branch differs.

1. Fetch `.github/PULL_REQUEST_TEMPLATE.md` (also try `.github/pull_request_template.md` and `docs/PULL_REQUEST_TEMPLATE.md`). **If one exists, fill it.** This is the same posture as respecting the upstream's curated issue templates, applied to a second artefact kind.
2. If none exists, use the reduced shape below — rationale plus cross-reference, not a problem report:

```markdown
## What this changes

<one paragraph: the change, in the upstream's own vocabulary>

## Why

<the problem this fixes, stated as the upstream experiences it — not as our
ticket experiences it. Link an existing upstream issue if one covers it.>

## Cross-reference

Reported from <downstream-repo-url>/<local-ticket-relative-path>, where this
is tracked as P<NNN>.
```

Keep it short. A pull request body that recites symptoms the diff already answers reads as noise to a reviewer.

Retain this separately as `PR_BODY`; never overwrite `ISSUE_BODY`.

#### Show the diff before opening it

The external-comms gate forces a turn here to review the prose. Nothing reviews the **patch** — no surface in this repo reads a diff against an upstream's conventions (P497). So make the patch visible at the stop that is already happening, rather than letting it go out unseen:

1. Print the full patch to the session — `git diff` against the upstream's base branch — immediately before `gh pr create`.
2. State in the drafted body which of the upstream's own convention files you read and complied with: `CONTRIBUTING.md`, `.github/PULL_REQUEST_TEMPLATE.md`, a linter config, a CI workflow. Name the file. If you read none, say so.

This adds no `AskUserQuestion` and does not reopen Step 4c's silent determination. It converts an invisible diff into a visible one at a turn the reviewer is already stopped on, which is the cheapest control available until P497 is closed.

#### Build and open it from an isolated upstream checkout

Do not author the upstream patch in the downstream project's working tree. Use a temporary clone, create one branch, apply the smallest defensible patch, run the upstream's documented checks, commit it, and push it to a fork (or directly only when write access is already available).

```bash
UPSTREAM_BASE=$(echo "$REPO_JSON" | jq -r '.default_branch')
UPSTREAM_CHECKOUT=$(mktemp -d)
BRANCH="windyroad/p${LOCAL_ID}-$(printf '%s' "$TITLE" | tr '[:upper:] ' '[:lower:]-' | tr -cd '[:alnum:]-' | cut -c1-40)"

PR_URL=$(
  gh repo clone "$UPSTREAM_OWNER_REPO" "$UPSTREAM_CHECKOUT/repo" -- --filter=blob:none
  cd "$UPSTREAM_CHECKOUT/repo"
  git switch -c "$BRANCH" "origin/$UPSTREAM_BASE"

  # Apply the patch, run the upstream's documented checks, then:
  git add --all
  git commit -m "fix: <upstream-facing summary>"
  gh repo fork "$UPSTREAM_OWNER_REPO" --remote --remote-name fork
  git push --set-upstream fork "$BRANCH"

  GH_USER=$(gh api user --jq .login)
  git diff "origin/$UPSTREAM_BASE...HEAD" >&2
  gh pr create \
    --repo "${UPSTREAM_OWNER_REPO}" \
    --base "${UPSTREAM_BASE}" \
    --head "${GH_USER}:${BRANCH}" \
    --title "${TITLE}" \
    --body "${PR_BODY}"
)
```

The command substitution is a subshell, so Step 7 resumes in the downstream checkout. Immediately before `gh pr create`, explicitly review `${TITLE}` plus `${PR_BODY}` together through both external-communications evaluators. Do not rely on the command hook for the title: it extracts the body only.

Invoke it at a command start or after `;` / `&&` / `||`, never through a pipe, or the external-comms gate does not match the surface and silently skips the review. Do not pass `--label` for the same reason Step 5 does not (P207).

Capture the returned pull-request URL and proceed to Step 7, recording disclosure path `pull request`.

If the attempt fails at any point, file the drafted Step 5 issue instead and record `public issue`. A failed pull request must never cost us the report.

### 5c. Comment path (P070)

Used when Step 4b's dedup check (own re-run or third-party search) finds a match AND the user picks the "comment instead" option. Skips `gh issue create` and posts a cross-reference comment on the existing upstream issue:

**Branch on what the dedup check actually matched (ADR-117).** Step 4b.2 now searches pull requests as well as issues, so the match may be either. `gh issue comment` errors on a pull request:

```bash
# Issue match:
gh issue comment "${EXISTING_NUMBER}" \
  --repo "${UPSTREAM_OWNER_REPO}" \
  --body "${COMMENT_BODY}"

# Pull-request match:
gh pr comment "${EXISTING_NUMBER}" \
  --repo "${UPSTREAM_OWNER_REPO}" \
  --body "${COMMENT_BODY}"
```

The comment body is a condensed cross-reference, not a full report restatement. Required structure:

```markdown
Seeing this from <downstream-repo-url>/<local-ticket-relative-path>.

## Additional context

- **Local ticket**: P<NNN> (<one-line title>)
- **Reproduction**: <if local has a fresh repro path the existing issue lacks; otherwise omit>
- **Environment**: <if differs materially from the existing issue; otherwise omit>
- **Hypothesis**: <if local has a contradictory or extending root-cause hypothesis; otherwise omit>

This issue is tracked locally as P<NNN> in the downstream project's `docs/problems/` directory.
```

Empty subsections are skipped — the comment should add information, not restate what the existing issue already records. If none of the four "additional context" subsections has content, the comment defaults to a one-line acknowledgement: `Seeing this from <downstream-repo-url>/<local-ticket-relative-path>. Tracked locally as P<NNN>.` This is still useful — it tells the upstream maintainer they have a downstream witness — without spamming the thread with redundant content.

The voice-tone gate per ADR-028 also fires on `gh issue comment` (per the canonical hook's regex list at ADR-028 line 61); treat the deny-plus-delegate-and-retry as expected, same as Step 5.

Capture the returned comment URL. The Step 7 back-write records an issue match as `commented-on-existing-issue` and a pull-request match as `commented-on-existing-pull-request`. Proceed to Step 7.

### 6. Security path

Fetch the upstream's `SECURITY.md`:

```bash
SECURITY_MD=$(gh api "repos/${UPSTREAM_OWNER_REPO}/contents/SECURITY.md" --jq '.content' 2>/dev/null | base64 -d)
```

Parse for a disclosure channel:

- **GitHub Security Advisories** (most common — link looks like `github.com/<owner>/<repo>/security/advisories/new` or the body says "use Security Advisories"):
  ```bash
  gh api "repos/${UPSTREAM_OWNER_REPO}/security-advisories" --method POST \
    --input - <<EOF
  {
    "summary": "${TITLE}",
    "description": "${STRUCTURED_BODY}",
    "severity": "${SEVERITY}",
    "vulnerabilities": []
  }
  EOF
  ```
- **`security@` mailbox** (or any `mailto:` link): **halt** and surface the mailbox + drafted report to the user. Do NOT auto-send email — out of scope, no infra. Save the drafted report to `docs/problems/<NNN>-<title>.<status>.md`'s `## Queued Upstream Report` appendage section so the user can copy + send.
- **Other documented channel** (Tidelift, HackerOne, vendor-specific URL): halt and surface the channel + drafted report.

If upstream has **NO `SECURITY.md`** (404):
- **Interactive context**: use `AskUserQuestion` per ADR-013 Rule 1 with options:
  - `(a) Open a private GitHub Security Advisory` — uses `gh api repos/.../security-advisories` against the upstream if it's GitHub-hosted.
  - `(b) Contact the maintainer out-of-band first` — halt, no automated action.
  - `(c) Downgrade the classification (your judgement)` — re-route via the public-issue path in Step 5.
- **AFK / non-interactive context** (per ADR-024 2026-06-04 (P270) amendment — **supersedes the pre-amendment "must never auto-report a security-classified ticket" rule**): score the drafted prose via `wr-risk-scorer:external-comms` (ADR-028). **Per ADR-024 2026-06-04 second-amendment leaf (b) — ratified 2026-06-04**: if upstream has a `SECURITY.md` declaring a channel AND scored below-appetite → file via that channel (Step 6 routing). If upstream has NO `SECURITY.md` but another disclosure channel exists → run the external-comms risk assessment considering impact to (i) our repository, (ii) our reputation, (iii) the party we are reporting to. Below-appetite → proceed (save the report to `## Queued Upstream Report` if the channel is non-automatable like a mailbox — the channel-action stays user-side per the no-infra-for-email constraint) + queue `outstanding_questions` entry naming the channel. Above-appetite → risk-reduce + re-score then queue per the same shape (the risk-reducing-measures vocabulary is **open-ended LLM judgement** per leaf (a) — the `wr-risk-scorer:external-comms` agent's own scoring picks the remedy case-by-case; not a bounded enumeration). Orchestrator continues per P352 queue-and-continue. The pre-amendment "AFK orchestrators must never auto-report" / "Never auto-open a public issue for a security-classified ticket" rules are **superseded** — both are now external-comms-gated per the 2026-06-04 amendment.

**[Legacy phrase retained for traceability — superseded by ADR-024 2026-06-04 amendment]** Never auto-open a public issue for a security-classified ticket — the pre-amendment ban is now subordinated to the external-comms-gated per-classification branching above.

### 7. Cross-reference back-write

After the upstream issue or advisory is created (or drafted-and-saved in the security-path halt cases), append two things to the local ticket:

1. To the existing `## Related` section (or create one if absent):
   ```markdown
   - **Reported upstream**: <upstream-issue-or-advisory-url> (<YYYY-MM-DD>)
   ```

2. A new `## Reported Upstream` section appended after the existing sections (never inserted mid-document — preserve existing structure):
   ```markdown
   ## Reported Upstream

   - **URL**: <upstream-issue-or-advisory-url>
   - **Reported**: <YYYY-MM-DD>
   - **Template used**: <template-name-or-"structured default">
   - **Disclosure path**: <public issue | pull request (Step 5b, ADR-117) | security advisory | drafted-and-saved (mailbox / out-of-band) | commented-on-existing-issue (Step 5c, P070) | commented-on-existing-pull-request (Step 5c, ADR-117)>
   - **Cross-reference confirmed**: <yes/no — true once the upstream issue body contains the local ticket reference>
   ```

The `pull request` and `commented-on-existing-pull-request` values are what `/wr-itil:check-upstream-responses` and `/wr-itil:update-upstream` read to pick `gh pr view` and `gh pr comment` over their issue equivalents. Write them exactly; an absent line is read as `public issue`, which is correct for tickets predating ADR-117 but wrong for a pull request.

### 8. Commit per ADR-014

Follow the ADR-014 ordering:

1. `git add docs/problems/<NNN>-<title>.<status>.md` (and any `## Queued Upstream Report` appendage if security-path halt fired).
2. Score commit/push/release risk via `wr-risk-scorer:pipeline` subagent (or fall back to `/wr-risk-scorer:assess-release` skill per ADR-015).
3. `git commit -m "docs(problems): P<NNN> reported upstream — <one-line summary>"`.

If the cumulative pipeline risk lands above appetite and `AskUserQuestion` is unavailable, apply the [ADR-013 Rule 6](../../../docs/decisions/013-structured-user-interaction-for-governance-decisions.proposed.md) non-interactive fail-safe: skip the commit and report the uncommitted state. Do NOT auto-commit above appetite without the user's call.

## AFK behaviour summary

Six distinct AFK branches; **per the ADR-024 2026-06-04 (P270) amendment, ALL pre-commit branches now route through the `wr-risk-scorer:external-comms` gate** (ADR-028) — below-appetite proceeds, above-appetite risk-reduces then queues. The legacy "halt the orchestrator" semantics for dedup-match and security-path-without-declared-channel are **superseded** by queue-and-continue per P352:

| Branch | AFK behaviour | Authority |
|---|---|---|
| Public-issue path (Step 5) | Score drafted prose via `wr-risk-scorer:external-comms` (ADR-028). Below-appetite → proceed via `gh issue create`. Above-appetite → risk-reduce + re-score; if within → proceed; else → save draft to `## Queued Upstream Report` + queue `outstanding_questions` entry; orchestrator continues. Risk-reducing measures vocabulary is **open-ended LLM judgement** per ADR-024 2026-06-04 second-amendment leaf (a) — `wr-risk-scorer:external-comms` picks the remedy case-by-case. Voice-tone gate per ADR-028 may also delegate-and-retry on the proceed path. | ADR-024 2026-06-04 amendment (P270); ADR-024 2026-06-04 second-amendment (leaf a — open vocabulary); ADR-028 line 126 |
| Dedup match — Step 4b (own re-run OR third-party `same-problem`) | Score the proposed comment body via `wr-risk-scorer:external-comms`. Below-appetite → comment on the matching issue or pull request (Step 5c). Above-appetite → risk-reduce + re-score (open-ended LLM judgement per leaf (a)); if within → proceed; else → save draft to `## Queued Upstream Report` + queue `outstanding_questions` entry; orchestrator continues. | ADR-024 2026-06-04 amendment (P270); ADR-024 2026-04-25 amendment (P070); ADR-024 2026-06-04 second-amendment (leaf a) |
| Security path with declared channel (Step 6, GitHub Advisories — upstream has `SECURITY.md`) | Per ADR-024 2026-06-04 second-amendment leaf (b) — ratified: if upstream has `SECURITY.md` AND below-appetite → **file** via the SECURITY.md-declared channel. Above-appetite → risk-reduce + re-score (open-ended LLM judgement per leaf (a)); if within → proceed; else → save draft + queue; orchestrator continues. | ADR-024 2026-06-04 amendment (P270); ADR-024 2026-06-04 second-amendment (leaf b); ADR-024 Decision Outcome step 6 |
| Security path with `security@` / other / missing-SECURITY.md (Step 6) | Per ADR-024 2026-06-04 second-amendment leaf (b) — ratified: when upstream has NO `SECURITY.md` but another disclosure channel exists, score drafted prose via `wr-risk-scorer:external-comms` considering impact to (i) our repository, (ii) our reputation, (iii) the party we are reporting to. Below-appetite → save drafted report to `## Queued Upstream Report` + queue `outstanding_questions` entry naming the channel the user must follow on return (the no-infra-for-email constraint still holds — the channel-action remains user-side, but the queue surface replaces the loop-stopping halt). Above-appetite → risk-reduce + re-score (open-ended LLM judgement per leaf (a)) then queue per the same shape. Orchestrator continues. The pre-2026-06-04 "AFK orchestrators must never auto-report a security-classified ticket" rule is **superseded** by the external-comms-gated per-classification branching. | ADR-024 2026-06-04 amendment (P270); ADR-024 2026-06-04 second-amendment (leaf b); ADR-024 Consequences lines 116, 123 (superseded) |
| **Pull-request path (Step 5b)** | **Degrade to the issue branch.** No unattended session opens a pull request against a repository we do not own. File the issue per the Public-issue-path row above, and append the drafted pull request (body + the change it would have made) to `## Queued Upstream Report` for the interactive return. **Also surface it in the orchestrator's progress summary** — a returning developer must see "a pull request was drafted and queued" without opening the ticket. The external-comms gate reads prose; it cannot authorise pushing code into a third party's repository under our name, and that is a judgement call an unattended loop does not get to make. | ADR-117 (AFK degrade); JTBD-006 (no unattended judgement calls; visible on return) |
| Above-appetite commit (Step 8) | Skip the commit, report uncommitted state. | ADR-013 Rule 6 |

## References

- [ADR-024](../../../docs/decisions/024-cross-project-problem-reporting-contract.proposed.md) — primary contract this skill implements. Steps 1, 2, 4, 6, 7, 8 and all Consequences remain authoritative; the 2026-04-25 amendment adds Step 4b (dedup) + Step 5c (comment path) for P070.
- [ADR-033](../../../docs/decisions/033-report-upstream-classifier-problem-first.proposed.md) — partially supersedes ADR-024 Decision Outcome Steps 3 + 5; governs the problem-first classifier and problem-shaped structured default body.
- [P070](../../../docs/problems/) — driver ticket for the Step 4b dedup check + Step 5c comment path; carries the 2026-04-21 Direction decision (gh search + inline LLM, no subagent dispatch) and the AFK static-heuristic interim behaviour.
- [ADR-027](../../../docs/decisions/027-governance-skill-auto-delegation.proposed.md) — Step-0 deferral rationale (held for reassessment).
- [ADR-117](../../../docs/decisions/117-prefer-an-upstream-pull-request-over-an-issue.proposed.md) — prefer an upstream pull request over an issue when the upstream accepts pull requests. Adds Step 4c (artefact choice) and Step 5b (pull-request path), extends Step 4b.2's dedup search to pull requests, branches Step 5c's comment call, and widens Step 7's disclosure-path enumeration without editing ADR-024 or ADR-033.
- [P497](../../../docs/problems/open/497-upstream-pull-request-diff-is-unscored.md) — the pull-request **diff** is unscored. The prose is gated; nothing reads the diff against an upstream's policy. Named by ADR-117 and deliberately left open.
- [ADR-028](../../../docs/decisions/028-voice-tone-gate-external-comms.proposed.md) — voice-tone gate on `gh issue create`, `gh pr create`, `gh issue comment`, `gh pr comment` and `gh api .../security-advisories`.
- [ADR-013](../../../docs/decisions/013-structured-user-interaction-for-governance-decisions.proposed.md) — interaction policy; Rule 1 governs Step 6 missing-SECURITY.md `AskUserQuestion`; Rule 6 governs the commit-gate AFK branch.
- [ADR-014](../../../docs/decisions/014-governance-skills-commit-their-own-work.proposed.md) — work → score → commit ordering.
- [ADR-015](../../../docs/decisions/015-on-demand-assessment-skills.proposed.md) — fallback path for `wr-risk-scorer:assess-release`.
- [P055](../../../docs/problems/055-no-standard-problem-reporting-channel.open.md) — upstream problem ticket (Part B).
- **P066** — intake templates in this repo adopted the problem-first shape (must ship before P067 so the skill's preference order matches the reference shape).
- **P067** — driver ticket for the problem-first classifier reform implemented via ADR-033.
- `packages/itil/skills/manage-problem/SKILL.md` — names the optional `## Reported Upstream` section as an allowed appendage to a problem ticket.

$ARGUMENTS
