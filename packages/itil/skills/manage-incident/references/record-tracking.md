# Incident and problem tracking

Apply this protocol before any incident or problem record operation. The
calling skill still decides whether the operation is eligible and what evidence,
review, severity, priority, transition and closure criteria apply. This
protocol selects where records are read and written.

## Select one tracker

Read `.agents/itil.json` from the project root as declarative JSON. The version 1
format is `{"version":1,"backend":"local"}` or
`{"version":1,"backend":"github","github":{"repository":"owner/repo"}}`.
Reuse a valid saved choice. Preserve unrelated settings. A saved GitHub choice
applies to both incident and problem work. Never fall back to Local after
a GitHub read, authentication or write failure.

If no setting exists, existing local records establish Local for ordinary work.
For a project with no existing records or choice, ask “Use GitHub Issues or
Local for incidents and problems?” before the first record write. Honour a
direct choice without asking it again. Local needs no GitHub setup. Verify the
GitHub destination, issue support, access and audience before any write. Ask
only for a missing fact required to proceed. Backend choice is not disclosure
authority. Do not replace malformed configuration or unknown versions. An
existing GitHub project cannot switch to Local by changing a setting alone:
retain its current authority and explain that reverse migration is unsupported.

An explicit GitHub choice invokes the complete migration below before saving
the GitHub backend, even when the project has an existing Local preference.
If source inventory is empty, verify this and the destination, then save and
read back the GitHub choice. Do not create split modes or a GitHub Project.

Recording may wait for a choice, outage or cutover. Do not delay independently
authorised restoration. Keep evidence private until it can be reconciled with
the canonical tracker. Never report a record or transition as saved before
reading it back.

## Move all existing records to GitHub

1. Verify the repository, issue access and intended audience. Enumerate every
   actual incident and problem record, across every state and both supported
   local problem layouts. Skip templates, indexes, registries and files that
   are not records. Read record content and authoritative lifecycle state.
   Include related, dependency and incident-to-problem links. Resolve identity,
   state and ambiguous or missing internal targets before cutover. Keep sensitive
   evidence in its authorised store and preserve a safe reference where allowed.
   If a record cannot be migrated with its required evidence intact, stop before
   switching trackers and report that gap privately.
2. Use each original project record ID (kind plus ID) as the migration key. On
   GitHub, look for the matching key among open **and closed** issues in the
   selected repository and check that its provenance resolves to this project.
   Reuse one matching import, create a missing one, and stop on ambiguous
   matches. Record the key in the issue body as `Legacy record:` and preserve it
   after cutover. Reconcile ambiguous tool results by reading GitHub before
   retrying; never create a second issue for a key. Follow required outbound
   reviews for the exact title, body or comment before sending it.
3. Once every issue number is known, translate every internal record relationship
   to the mapped GitHub issue reference, including links found in timelines and
   dependencies. Preserve external evidence links as evidence. Read back bodies,
   types, statuses and destinations. Keep original IDs as lookup aliases, not
   links back to the local tracker. Set GitHub open or closed to match the
   lifecycle rule below and read it back.
4. Until cutover, Local is authoritative. Treat incomplete GitHub imports as
   migration copies and resume by reconciliation. Before final verification take
   and hold exclusive ownership of record writes, including automated writers.
   With writers quiesced, reread the final Local inventory, reconcile changes
   made during import, and verify every current record's content, history, state
   and rewritten link on GitHub. Keep restoration available while holding this
   brief write boundary. If exclusive ownership or complete readback is missing,
   leave Local authoritative. While still holding the boundary, atomically
   replace the configuration with the verified GitHub choice and read it back.
   Retire Local files from active tracking, preserving their history. Redirect
   subsequent writes to GitHub and reconcile any privately captured evidence.

## Operate in the selected tracker

**Local.** Run the calling skill's existing file workflow.

**GitHub.** Use the authenticated GitHub connector or `gh issue` commands
against the verified repository. Always specify the repository and verify the
returned reference. Apply the calling skill's substantive steps using these
substitutions for its file mechanics:

- **Find, list and deduplicate.** Paginate open and closed issues as needed.
  Read issue metadata, bodies and relevant comments. Match `ITIL type: Incident`
  or `ITIL type: Problem` in the body and use the explicit `Status:` field.
  Ignore ordinary project issues. Resolve a migrated ID through its unique
  `Legacy record:` field. Check existing records before creating or linking,
  using the calling skill's duplicate or concern-boundary review. Keep incident
  severity ordering and problem WSJF ordering.
- **Create.** Use an issue title and a Markdown body containing the type,
  status and applicable template fields from the calling skill. Use the
  returned repository-qualified issue number as the identifier. GitHub supplies
  the number, so skip Local ID allocation. Preserve issue evidence and timeline
  sections. Handle an unknown creation result by reconciling the target first.
- **Update and transition.** Read the current issue and preserve unrelated
  changes and prior evidence. Write the reviewed result and read it back.
  Keep restored incidents and parked problems open on GitHub. Close only for
  the skill's Closed state and reopen only when its lifecycle permits it. Check
  the body and native issue state after either action. Reconcile any partial
  transition against the intended status before proceeding.
- **Link and hand off.** Read both target issues and confirm their types and
  repository. Link only to canonical records in this tracker. Preserve multiple
  incident links on a problem, the linked-problem evidence required before
  incident closure, and the difference between a repeat outage and a replay of
  the same handoff. Verify the saved relationship and the intended issue state.
- **Report.** Give the canonical issue link and actual saved outcome. Skip
  Local filenames, README reconciliation, file renames, ticket commits and
  release watchers used only for saving records. Code and release work still
  follows its existing gates. If another workflow requires a prerequisite it
  cannot store or read from GitHub, report the unsupported step before mutation.

GitHub mode currently covers interactive incident and problem record operations.
Local-only automation, indexes and upstream workflows must report unsupported
GitHub tracking before reading retired files as a live queue or mutating them.
