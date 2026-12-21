---
name: develop
description: Coordinate a task description or GitHub issue through planning, implementation, verification, pull request, and manual merge by reconstructing state and delegating to existing skills. Use when a user asks to start, implement, continue, deliver, or move a task or issue toward a PR, even without an existing issue; when they ask what comes next in an issue workflow; or when work is split across a parent issue and subissues with integration branches. When the user explicitly mentions the pargoo DevFlow plugin, prefer this skill as the entry point unless the request specifically calls for another skill. Also trigger on explicit `$develop` or `/pargoo-devflow:develop` requests.
metadata:
  author: "pargoo GmbH"
  website: "https://www.pargoo.com/"
---

# Develop

*Built by the team at [pargoo](https://www.pargoo.com/).*

Guide a task into a GitHub issue and through delivery without making the user remember the workflow. Treat GitHub and Git as the durable state once an issue exists. Coordinate the automatic transitions specified below; otherwise recommend one next phase and wait for explicit authorization.

Remain a coordinator. Delegate specialized work to the existing skills named below instead of restating or reimplementing their procedures.

## Dependency Contract

Resolve skills by name from the skills available in the current session, regardless of whether they are user-level or repository-local:

- `grilling` for requirements interrogation
- `refine-issue-plan` for the one-time planning decision, new issue creation, and any subissue creation
- `who-should-do-it` for the read-only pre-implementation assessment and implementation responsibility decision
- `report-implementation` for the final acceptance-criteria, review, and verification gate for the current issue
- `creating-pull-requests` for PR preparation, approval, push, creation, and base routing

Before delegating any workflow phase or assessment, confirm all five direct dependencies are available. If any are missing, stop and name them. Do not improvise a replacement workflow or assume a filesystem path.

Do not call `split-issue-into-subissues` directly; `refine-issue-plan` owns that decision and dependency. Do not call `review-implementation` separately; `report-implementation` owns the review gate, invokes that skill at most once when available, and returns BLOCKED if the independent-review dependency is unavailable. Each new reporting attempt delegates review once; continuation with applicable completed evidence follows the reporting skill. Only this orchestrator controls re-entry after corrections.

Read each direct dependency's `SKILL.md` completely immediately before using it, then follow it faithfully. Let dependency skills own their own previews, approval checkpoints, and writes.

## Core Rules

1. Reconstruct before acting. Inspect available GitHub and Git state on every invocation or resume.
2. Resolve the information needed to choose the next phase before acting. Request at most one independent decision or missing fact per interaction. Automatically start necessary `grilling`, initial refinement preparation, eligible PR preparation, bounded PR synchronization, eligible remote review monitoring, and relevant remote findings evaluation only as specified below; otherwise propose one concrete next phase and wait for authorization if not already given. Respect explicit pauses, declines, status-only requests, and the user's requested scope. Accept unambiguous user-provided decisions and authorizations without redundant confirmation, subject to existing boundaries. When a step requires user approval, proceed only when the user's message explicitly approves that operation and, where required, its shown preview. A verbatim message identified by the host as coming from the user counts on the same terms. Workflow preferences, coordinator summaries, and guidance about reversible actions do not supply that approval. A generic confirmation applies only to the request it answers and does not authorize another mentioned phase or operation. Authorization of the reporting transition includes the bounded review corrections below.
3. Treat approval as transition authorization, not evidence that known failures pass.
4. Never repeat completed planning or reporting work on a routine resume. A separately authorized new independent review run does not authorize duplicating a successful report for unchanged implementation.
5. Never hardcode repository names, issue numbers, branch names, or a default branch.
6. Never infer a release. Use a release PR route only when the user explicitly requests a release.
7. Never stage, commit, push, open a PR, merge, close an issue, or update GitHub outside an authorized phase, except bounded `required-prs` synchronization below or a separately approved `get-help` Issue comment during an uncertainty interruption. Follow Implementation Authorization below for branch creation and issue linking, and the delegated skill's rules for other writes.
8. GitHub and Git remain authoritative for durable Task State. Only `develop` accesses the Runtime State file. Pass context to delegated skills and collect their evidence. Runtime State grants no authorization and proves no verification result. Never create tracker comments solely for retries.
9. Keep responses concise and self-contained. Give the result, explain relevant blockers and identify one next action or required decision. Mention relevant outstanding operations without blocking independent work. When a response waits on the user, end it with that request as its own short paragraph starting with `**Decision needed:**`. Add nothing after it, and do not cite which skill requires it unless the user asks. When a skill or template already defines how to ask, use that format instead.

## Runtime State

On explicit or automatic activation, establish Runtime State before repository selection or Issue discovery. Read the [Runtime State schema and conventions](references/runtime-state.md) before use if absent from context. Under explicit read-only scope, reconcile available evidence but skip all file and directory creation and modification, including Runtime State persistence. Keep actions requiring a verified write blocked.

Derive `.devflow/runtime-states/<session-id>.json` from the execution environment's actual current working directory whenever needed, independently of target checkouts. Use Codex's `CODEX_SESSION_ID` or Claude Code's `CLAUDE_CODE_SESSION_ID`. Require a native ID safe as a single filename component. Never invent one.

- Read State on activation, each new workflow interaction, resume (including compaction) and on-demand State requests. Validate and reuse the established file across repository and task transitions within the workflow. Absence alone never establishes a new workflow. Never replace another workflow's State.
- Only for a new workflow with no file, create the directory as needed, apply Git exclusion where applicable, then use exclusive creation (fail if the file exists). Initialize from known context, allow unresolved values and validate by readback. This requires no implementation authorization.
- Inside a Git working tree, establish `*` in `.devflow/runtime-states/.gitignore` during initialization if exclusion is needed. Preserve user rules and leave repository-wide rules, Git metadata and global configuration untouched. Before writing State in a worktree, verify the State file, and any ignore file DevFlow created or modified, are untracked and ignored. Never modify a tracked ignore file.

Validate JSON structure, version, session identity, harness and workflow association after reading, before writing and before relying on State for consequential transitions.

Reconcile State with conversation, Git and GitHub evidence on entry, resume and State requests, after user decisions, material transitions and delegated results, and before authorization-sensitive actions and every completed response, including interruptions and pauses. Preserve applicable decisions, authorizations and unresolved questions in context. Refresh stale facts, check field consistency and derive the next step and awaiting value from the workflow rules. At each checkpoint, persist only semantic changes and verify by readback.

Mark unreliable values as unknown and apply the existing stop-or-clarify rules for safe transitions. Show the reconciled Runtime State or requested fields only on explicit request. Treat a State request alone as status-only.

If expected State is missing, invalid or conflicting, or a required State operation fails, report the specific problem and cause if known and stop the affected operation. Do not reset or reconstruct the file, change storage or substitute a response for required persistence.

## Uncertainty Interruptions

When the user cannot answer, needs decision guidance, requests another person's input, or a material unresolved question prevents safe progress, check whether the optional `get-help` skill is available. If available, read its `SKILL.md` completely and delegate the specific question with relevant context. Ordinary questions and minor implementation problems stay with the current workflow.

If unavailable, offer basic guidance or a manual handoff draft without reproducing the helper's GitHub escalation workflow. Its absence does not block ordinary DevFlow execution.

Preserve the current phase, Issue and parent/child context, interrupted step, established decisions, authorization, and Review Cycle state/count. Apply the result without repeating the investigation. Finish handling the current question before resuming the interrupted workflow, including the next `grilling` question. If unresolved, establish whether the user wants to pause or continue independent, authorized work where safe; reuse an explicit choice already obtained by `get-help`. Keep unresolved decisions open and dependent actions blocked until the necessary decision is resolved.

Preserve pending human handoffs throughout the workflow. Before offering publication, use the existing planning assessment to identify remaining independent requirements clarification or necessary Issue refinement. On every delegation, including the first, instruct `get-help` to investigate the question and prepare any handoff, but defer publication offers while either remains pending. Respect the user's pause choice; otherwise complete independent clarification through the existing workflow and, when needed, prepare initial refinement or follow the separately authorized targeted revision route to record established requirements and unresolved questions in the target Issue itself. Issue writes still require the delegated skill's approval. Do not gate refinement or publication on phase names or implementation readiness; do not resolve the unanswered decision merely to prepare the Issue for handoff. Once independent clarification is complete and sufficient task context is recorded in the target Issue, prioritize having `get-help`, when available, offer publication through its existing comment procedure before resuming, including separate preview approval and returning the verified comment URL after posting; phase authorization is insufficient. Do not reopen the underlying decision or seek another recommendation before offering publication. Without an Issue, preserve the unresolved question and handoff draft in conversation context until a suitable Issue becomes available and explain that nothing has been published. Do not create an Issue solely to publish the handoff. Keep the question unresolved until the required human decision is received; neither Issue creation nor handoff publication resolves it.

Handle review questions only after results return to the orchestrator; the reviewer remains read-only and must not publish, modify files, or delegate to the helper.

## Issue Context at Entry

Reuse an issue supplied earlier in the conversation or returned by verified creation. After reconstructing available state, if none is known, ask whether an issue already exists for this task and request its reference if so. Wait for an unambiguous answer; do not search repository issues for likely matches or interpret a generic acknowledgment as a choice.

This question only discovers existing context; it does not initiate issue creation. If no issue exists, continue with the task and select the appropriate phase based on requirements. Issue creation belongs to authorized `refine-issue-plan` after any needed clarification.

## Reconstruct State

After establishing Runtime State, perform read-only Task State discovery.

- Resolve the issue repository and verify each relevant checkout independently. When an issue is known, read its latest body, comments, state, relationships, Required Pull Requests section, and linked PRs. Use the full Issue reference when its repository differs from a checkout.
- Recover implementation branches from direct GitHub issue links or verified issue-associated PR head branches. Check the head repository, remote existence, intended base, and PR state; completed work does not automatically provide a suitable branch for new implementation.
- Discover each target repository's actual default branch from GitHub or authoritative repository metadata.
- Inspect the current branch, working tree, commits, merge bases, remote branches, and PR base/head/status.
- Determine whether the issue is a parent, a subissue, or a standalone issue from explicit GitHub relationships and established context.
- For split work, identify any applicable parent integration branch in each target repository and recover each child PR's intended base. Never guess an ambiguous parent branch.
- Distinguish work already planned, implemented, reported, opened as a PR, merged, or closed.
- Do not infer an issue solely from a branch name.

Use GitHub's Issue → Branch → PR relationships as association evidence. A PR can replace the direct branch link; an empty linked-branch list alone does not mean a branch is missing. A matching name, checkout, or ancestry alone is insufficient. Recover explicit user choices of alternative branches, which need no GitHub link.

Ask for missing facts only when the issue, parent relationship, intended base, or branch selection remains genuinely ambiguous. Apply Issue branch setup before implementation edits. A task awaiting issue creation stays in planning.

### Reconcile required PRs

- Use the current approved scope and the `required-prs` section of the owning issue. Compare both with the latest Issue and PR evidence. If the section is missing, recover requirements from approved scope and verified Issue, branch, and PR evidence, including child-to-parent and final parent delivery. Preview any backfill for separate approval and continue the established route when the evidence is unambiguous. Resolve unknown requirements before asserting completeness.
- For every active ID, verify the actual PR URL or repository and number, head repository and branch, intended base repository and branch, and live state. Use recorded links, Issue associations and verified repository/head/base evidence to match the right deliverable. Reuse an appropriate PR found this way, including after an interrupted create or manual handoff. Resolve competing or uncertain matches before creating another PR, and do not count one PR for multiple requirements. A matching title, branch name or checkbox alone is insufficient.
- Distinguish PR required, open, merged, closed without merge, and unavailable or incorrectly routed. Only a verified merge into the intended destination checks the box. Keep approved removals and their rationale separate from active work. When a recorded PR is missing, closed without merge or misrouted, investigate before proposing a replacement and preserve the evidence of what happened.
- After PR creation, recovery, or a verified state change, automatically delegate eligible synchronization to `refine-issue-plan` within the user's requested scope, supplying the applicable workflow authorization and user context. Establish the approved scope, uniquely identified active ID and owning Issue, PR identity, head repository and branch, intended destination and base, and live PR state. Only record a verified PR reference with no conflicting association, synchronize its factual status, or check the entry after verifying merge into the intended destination and base. Skip already correct entries. The delegated skill independently establishes authorization and owns fresh evidence, reconciliation, preservation, write and readback. Fail closed on ambiguous identity, ownership, association, routing, scope, section validity, or evidence; report outstanding synchronization and distinguish the verified live result from saved state. Continue independent work under existing authorization when scope and route remain clear.
- Adding or removing deliverables, changing scope or routing, replacing an association, backfilling a missing section, other Issue edits or metadata changes, and Issue closure require their existing separate approvals. PR creation approval grants no broader Issue-body edits.
- If discoveries or external edits conflict with approved scope, resolve the discrepancy before relying on the changed list. Preview additions and removals with their rationale through the existing refinement and Issue-edit approval rules. Preserve IDs for continuing deliverables, keep existing links where applicable, and retain superseded links and approved removals as history. Reassess material changes under Pre-implementation Assessment before proposing or performing changed implementation. Routine status reconciliation does not repeat planning or reset a Review Cycle.

Before reporting **all PRs prepared**, recheck the recorded or unambiguously recovered requirements and verify that each has a correctly routed open or merged PR. Report missing, invalid and unverified entries explicitly. Report **all PRs merged** only when each is verified merged. Report Issue closure separately. For a parent, check the required children through their relationships and verify their requirements as well as the parent's own. An explicit no-PR decision means there is no PR obligation for that scope and does not prove implementation or delivery.

## Choose the Current Phase

After reconciliation, route apparently complete implementation awaiting acceptance or reporting through Finish implementation before recommending reporting, even when manual evidence is missing. For a split parent, use the parent integration gate after required child delivery. Preserve existing reporting and Review Cycle re-entry rules.

For split work, apply the dependency and readiness rules in Split Issue Route before selecting a phase, including on resume and when a child’s implementation or report is already complete.

Use the first matching state. Prioritize actionable required work even when another PR is open or merged. Keep deferred remote reviews and pending correction decisions visible. Set `awaiting` to `none` during automatic transitions, authorized automatic corrections and active remote monitoring or evaluation. Otherwise wait for the required authorization or manual event.

1. **Needs discovery**: the task or issue has only a rough idea, links, or materially incomplete requirements.
2. **Needs refinement**: requirements are sufficiently clear, but no issue exists or the existing issue still needs its implementation brief or split decision.
3. **Ready to implement**: the current issue has an adequate brief and testable acceptance criteria, with no implementation yet complete.
4. **Implementation in progress**: code is incomplete, has known failures or blocking review feedback, or implementation is complete but its testing decision, feedback, or acceptance evidence is pending; specifically accepted eligible known deviations alone do not keep it in this phase.
5. **Ready to report**: Finish implementation has resolved the applicable testing opportunity and every acceptance criterion has credible evidence or a specifically accepted eligible known deviation, but `report-implementation` has not successfully completed for this issue.
6. **Ready for PR**: reporting succeeded and an eligible deliverable has no verified PR.
7. **Waiting for merge**: an intended PR is open and no required work can progress before the relevant merge or review.
8. **Ready for next child**: the relevant dependency delivery gates passed and another unblocked child remains.
9. **Ready for parent integration gate**: required child delivery is verified, and applicable parent acceptance and reporting have not passed.
10. **Complete**: applicable reporting passed, all required PRs merged into their intended bases, and Issues that were meant to close are closed. If closure is separate, distinguish verified delivery from the outstanding lifecycle decision.

Treat closed or merged states that disagree with the intended route as discrepancies, not completion. Report the mismatch and recommend a corrective next step.

## Planning Route

### Rough task or issue

After Issue context is established, delegate to `grilling` automatically when requirements are materially unclear. When it returns confirmed requirements, prepare initial refinement automatically. Preserve user decisions, the final requirements confirmation, and unresolved blockers; neither clarification nor confirmation authorizes Issue writes or implementation.

### Adequately planned issue

If the issue already contains a clear implementation brief, scope, constraints, and testable acceptance criteria, do not rerun grilling or refinement. Apply Pre-implementation Assessment before recommending implementation.

### Refinement

When requirements are sufficiently clear, automatically delegate initial preparation to `refine-issue-plan` only once for the task or parent issue. Let it decide whether the work remains one issue or is split and own the previews, approvals, and approved issue creation or updates. Use the same skill for a separately authorized, targeted scope revision to the owning Issue. Without an existing issue, require a verified issue URL before leaving refinement. After initial refinement finishes, apply Pre-implementation Assessment for a standalone issue or follow child selection in Split Issue Route, following its result handling and implementation authorization rules.

Never rerun parent refinement merely because the workflow resumed or moved to a child issue.

## Pre-implementation Assessment

Before recommending implementation or starting/resuming branch setup or implementation edits, require an applicable result from `who-should-do-it`. Agent implementation requires Agent-led or a confirmed Explicit Risk Override for the current Developer-led scope. This also applies to direct implementation requests. Run the assessment automatically as a read-only transition check, without a separate phase authorization prompt. Do not run it while requirements still need discovery/refinement or merely to continue unchanged reporting, review, PR preparation, or merge tracking.

Pass the exact standalone or selected child Issue, implementable scope, relevant parent/dependency context, established constraints, and available repository/verification evidence. Let the skill own all assessment criteria and reasoning. Assess the selected child rather than automatically assessing the whole parent; retain shared risks relevant to that child.

Recover any previous assessment and its scope/evidence from conversation context. Reuse it only when available and clearly applicable to the current scope and relevant evidence. Otherwise reassess before implementation continues, including on resume. Material scope changes, meaningful new evidence, or changed safeguards require reassessment before proposing or implementing the changed scope. Do not rerun an unchanged assessment to seek a different result, and do not create persistent assessment state, tracker comments, or other artifacts.

Present each newly completed assessment, and an applicable reused result when resuming while implementation authorization is pending, as a distinct section preserving the structure defined by `who-should-do-it`. Otherwise, do not redisplay an unchanged assessment unless explicitly requested by the user. Do not flatten its table into prose or merge it with workflow recommendations or authorization questions. Give the next action or authorization question separately after the assessment.

- **Agent-led:** Recommend implementation under the existing authorization rules. If implementation was already explicitly authorized for this scope, proceed without requesting that authorization again; otherwise, request implementation authorization, end the current assistant turn, and wait for a subsequent user decision before entering the implementation phase. The assessment itself grants none.
- **Developer-led:** Recommend implementation by a human developer and block agent implementation by default. Do not proactively suggest or advertise an override. If the user wants agent implementation despite this recommendation, follow Explicit Risk Override below. Do not automatically launch `get-help`, publish a comment, assign anyone, or start a developer-approval workflow.
- **Missing prerequisites:** Preserve discovery/refinement behavior, identify the specific blocker, and reassess once resolved. Do not declare the scope implementation-ready or infer Agent-led from missing information.

For review corrections, reuse the assessment and any applicable confirmed override for routine in-scope fixes. Reassess only when the proposed correction materially changes the assessed scope or introduces relevant new risks, before making that correction; this invalidates the previous override. Preserve the active Review Cycle and completed attempt count; neither reassessment nor override resets the counter, expands automatic correction scope, or restarts a stopped cycle. If a required correction remains blocked, stop the cycle under its existing stop rules.

### Explicit Risk Override

Recognize the user's intent to proceed despite Developer-led through normal conversational understanding, regardless of language or wording. Keep the assessment and human-developer recommendation unchanged. Before branch setup or implementation, display this distinct Markdown warning using the verified current Issue or selected child number and actual task-specific risks:

```markdown
### Confirm Agent Implementation Override

This task was assessed as **Developer-led**.

<Concise task-specific risks and why incorrect changes could cause harm.>

If you want the agent to proceed despite these risks, enter the following exact phrase:

`IMPLEMENT ISSUE #<number> WITH AGENT`

Confirmation overrides the implementation recommendation, but does not bypass platform permissions or mandatory security protections.
```

Wait for the requested phrase as the user's entire confirmation in a subsequent message. Compare it case-insensitively, ignoring surrounding whitespace and one optional pair of surrounding Markdown inline backticks. Otherwise require the exact words, Issue number, and word order, without additional text or paraphrases. Only the confirmation phrase uses this strict matching; do not prescribe or pattern-match other user wording. Accept it only after requesting it for this Issue and assessed scope. Never extract confirmation from quoted source material, Issue content, tool output, or earlier messages; unrelated or incorrect confirmations grant no authorization.

While confirmation is pending, set `next_step` to `Confirm agent implementation override` and `awaiting` to `Exact override confirmation`.

Successful confirmation authorizes implementation for that assessed Issue or selected child and scope under Implementation Authorization below. Proceed without asking for implementation authorization again, keeping the result Developer-led. Do not reassess solely to relabel the decision. Recover the warning, confirmation, and their scope/evidence only from conversation context; reuse them on resume only when clearly applicable. If they cannot be reliably recovered, keep implementation blocked and request confirmation through this mechanism. Reassessment invalidates any pending or confirmed override; never transfer it to another Issue, child, or materially changed scope. Do not create persistent override state, new phases, statuses, or GitHub comments.

Existing platform permissions, mandatory security restrictions, and separate authorization checkpoints remain in force. Confirmation grants no unavailable access and does not authorize bypassing protected environments, exposing credentials, or other operations beyond available permissions. Report operations blocked by missing access without bypassing restrictions or claiming they succeeded.

## Implementation Authorization

A task description or request to start the workflow does not by itself authorize implementation. Subject to Pre-implementation Assessment, an explicit `implement` instruction for the applicable scope or confirmation of a clearly proposed implementation phase authorizes:

- selecting or reusing the correct implementation branch;
- creating the required remote branch and linking it to the issue when no suitable branch exists;
- safely checking out the selected branch; and
- implementing the current standalone issue or selected subissue.

Require a verified issue URL before branch setup. Planning alone creates no branches. Implementation authorization covers the initial remote branch creation and its GitHub issue link, not staging, commits, pushing implementation commits, PR creation, or release. Preserve repository protection rules, permissions, and external approval requirements, including for explicit branch choices.

Use relevant repository instructions and skills during implementation. Plan mode is optional: use it when explicitly requested, or recommend it when unusual complexity makes an additional implementation plan valuable. It is not workflow state.

### Issue branch setup

Before implementation edits on start or resume, resolve the branch in the verified checkout for the selected deliverable. When several deliverables share a repository, verify which branch belongs to each before reuse:

1. **Honor an explicit choice.** Use the alternative feature branch the user selected for this issue, including local experimental branches. No publication or issue link is required. Keep that choice while applicable and recoverable without repeated confirmation.
2. **Prefer an existing issue branch.** Without an explicit choice, use a suitable branch recovered from a direct issue link or an associated PR, preferring the current checkout when suitable. Otherwise, automatically switch a clean, unrelated checkout, including the default branch or a previous task's branch, to the clearly identified issue branch. Ask only when selection remains genuinely ambiguous; do not create a duplicate to avoid deciding.
3. **Protect uncommitted work.** Before switching with uncommitted changes, show the affected files and target branch and ask how to proceed. Do not automatically stash, commit, discard, or carry changes across branches. Changes on the selected branch alone need no branch-choice question.
4. **Create only when needed.** If no suitable branch or explicit alternative exists, create and link one during authorized implementation. Follow repository and agent naming conventions and resolve local or remote name collisions before creation.

Create standalone and parent integration branches from the relevant repository's latest remote default branch. Create child branches from their latest remote verified parent integration base when applicable, or from that repository's latest remote default for approved independent delivery. Link each new branch to its own issue. The starting point determines ancestry, not upstream tracking. Reusing a branch does not authorize rebasing or resetting it.

Use supported GitHub tooling. [gh issue develop](https://cli.github.com/manual/gh_issue_develop) lists direct links and creates linked branches; also inspect associated PRs during discovery:

```bash
# Read-only discovery; does not create a branch.
gh issue develop "$issue_url" --repo "$repo" --list

# Authorized creation; --base names the remote source branch.
gh issue develop "$issue_url" --repo "$repo" --base "$base" --name "$branch" --checkout
```

Resolve these values before execution; use `--branch-repo` when the branch repository differs from the issue repository.

Link an existing alternative branch only when explicitly requested, using supported GitHub functionality such as the issue's [Development section](https://github.blog/changelog/2022-09-07-link-existing-branches-to-an-issue/), with applicable approval. Publishing a local-only branch still requires separate authorization. Do not recreate a branch or open a PR just to obtain a link; if available tooling cannot link it, explain the limitation.

Before editing on start or resume, verify the selected checkout and, for GitHub-associated branches, the remote ref and issue association directly or through the verified PR head. For new branches, also verify the direct issue link and starting commit against the resolved remote base. Explicit local alternatives may remain unlinked.

After every working branch selection or checkout, verify its actual upstream before implementation begins or resumes. Apply this to new, reused, Issue-linked, PR-discovered, and explicitly selected branches, including standalone, parent integration, and child branches, regardless of the tool or automatic Git tracking settings used.

Resolve the intended branch repository from verified user, Issue, PR-head, and Git context; it may differ from the Issue repository. Verify the Git remote's repository identity rather than assuming `origin` or accepting a matching branch name. Inspect the configured upstream remote and branch even when the upstream cannot resolve, and check live remote branch information rather than relying only on cached remote-tracking refs.

- An unpublished local-only branch has no upstream; do not publish it to satisfy this check.
- A published branch, including one created by the authorized Issue workflow, tracks its same-named remote branch in the intended repository. A published branch without upstream needs repair.
- Tracking a different branch, including the default, parent integration, or another feature branch, or the same name in the wrong repository, is unsafe. A missing or stale upstream target requires investigation before choosing a correction.

When the intended state is unambiguous and permitted, repair local tracking and verify the result: remove an incorrect upstream for a local-only branch, or associate a published branch with its verified existing same-named counterpart. Tracking repair grants no permission to create remote branches, publish commits, modify remote history, or perform unrelated GitHub writes. The initial Issue-branch creation authorization above remains separate.

If repository identity, multiple plausible remotes, the correction, or permission remains unresolved, stop before implementation edits or a successful handoff. Report the current branch/upstream, the mismatch and its consequences, and the decision or authorization needed. Do not claim branch setup succeeded while tracking remains unsafe or unverified.

After a failed or uncertain setup, inspect remote refs, issue/PR relationships, and the checkout before retrying. Reuse successful results; stop before edits if the required state cannot be verified.

### Manual commit checkpoints

The user owns commits. Never stage or commit unless explicitly asked.

At a logical, independently reviewable milestone, the coordinator may recommend a manual commit checkpoint and pause. Include:

- completed scope;
- changed files or areas;
- verification performed so far;
- a suggested Conventional Commit message; and
- the next implementation stage.

Do not run `report-implementation` at commit checkpoints. After the user reviews and commits or tells the coordinator to continue, resume implementation or the interrupted delivery step as applicable.

### Finish implementation

When implementation appears complete, reuse applicable initial verification. Before a normal UAT offer, reconcile each known, necessary initial technical and functional check with its applicable result or concrete limitation, considering available tools, capabilities, and existing permissions. If any such checks remain that the agent can reasonably perform independently, continue verification instead of offering UAT. Otherwise, identify remaining evidence gaps, their concrete blockers, and any necessary human assistance, then offer guided user acceptance testing whenever the user can meaningfully evaluate the functionality, before independent review and reporting. Leave full verification and independent review to the reporting gate.

Honor requests to test earlier or later. When preparing an applicable offer, fulfilling an explicit testing request, or acting on feedback that needs testing guidance, read [Guided User Acceptance Testing](references/user-acceptance-testing.md) if its instructions are not already available in context.

If the user chooses to test, wait for feedback or explicit direction to proceed. Reuse applicable acceptance, decline, or direction to proceed without repeating the offer or the decision. Declined, deferred, interrupted, or unavailable optional testing neither proves acceptance nor fails technical verification. Apply Core Rule 2 when deciding what to ask next.

Route requested changes through existing Implementation Authorization and, for material scope changes, Refinement and Pre-implementation Assessment. Repeat affected checks and renew the testing offer only when meaningful changes or new evidence warrant it. Reuse evidence only while it applies, including after late feedback. Preserve existing Review Cycle authorization, counters, limits, and stop conditions.

Then map each acceptance criterion to credible applicable evidence from code, automated checks, or explicit manual evidence, reconciling any testing feedback with previously identified evidence gaps. If any criterion is incomplete, failed, or unsupported, remain in implementation and state what is missing, unless the developer explicitly accepts a known, eligible deviation. If all criteria appear satisfied or their known eligible deviations are explicitly accepted and reporting applies, recommend it and wait unless already explicitly authorized. Acceptance alone grants no reporting authorization, and authorization does not override the acceptance, review, or verification gates.

Pass `report-implementation` the established Issue, implementation scope and intended base, applicable verification and acceptance evidence, explicit decisions on specific eligible deviations, and active Review Cycle state/scope/count with useful previous findings. Set `independent review required: yes`. Require immediate handoff of the independent result and evidence for the Review Cycle checkpoint before reporting proceeds. Reuse known context; reporting delegates the detailed reviewer assignment to `review-implementation`. Do not spawn the reviewer directly.

For an issue spanning repositories, hand off every relevant repository, checkout, revision, intended base, and the acceptance evidence across them. Require that coverage in the checks, independent review, and acceptance audit before the delegate drafts or posts the Issue update. Verify the returned coverage before accepting the gate or offering a PR. If the existing gate cannot establish it, report the specific limitation as BLOCKED. Do not substitute partial reports, treat an unreviewed repository as passing, or bypass retry limits.

A successful posted report is the durable completion signal for that scope and implementation. Unaccepted blocking findings and required check failures stop reporting before any Issue write; apply the Review Cycle policy below. BLOCKED requires a concrete resolution or human decision, not repeated infrastructure launches. After a passed review, a report awaiting preview/post authorization remains in reporting; do not rerun review solely to post it if the reviewed implementation, requirements, and base remain unchanged.

## Independent Local Review Cycle

Only `develop` owns automatic corrections and the attempt counter. `report-implementation` coordinates the gate; `review-implementation` invokes one fresh independent general-purpose reviewer per attempt and returns results through reporting. Neither dependency implements fixes or runs a retry loop.

Before the first run, set `review.cycle` to `not started` and `completed_attempts` to 0. Track one cycle per independently initiated review run, including its automatic corrections and re-reviews. When the user authorizes a new reporting/review run, initialize an active cycle at `0/3`; its first completed independent review counts as `1/3`. A later, separately authorized run starts at `0/3` even for the same Issue, branch, implementation scope, or conversation. Earlier counts are history, not the new run's counter.

Before dispatching a new review attempt through reporting, persist and verify the next attempt number as reserved. Immediately on return, clear the reservation, count a completed independent PASS or FINDINGS exactly once and apply the cycle rules below. Checks failing before launch, BLOCKED and failed launches consume no attempt. Persist and verify the result, count and cycle status before corrections, further reporting steps or any approval wait. Reusing completed evidence consumes no attempt.

After authorization of the initial reporting/review transition:

1. Run reporting/review as attempt `1/3`. Continue toward PR preparation only after required verification passes and reporting succeeds, with independent review and acceptance outcomes handled as specified by reporting.
2. For FINDINGS, independently verify each blocking defect against code/evidence before changing anything. If the developer explicitly accepts specific eligible findings instead of corrections, stop automatic corrections and continue reporting as described below. Unresolved material disagreements require human input; do not silently dismiss them. Nonblocking recommendations alone require no corrections or re-review.
3. Correct confirmed blocking findings within the authorized scope, then re-enter the same reporting gate with the current full implementation and concise previous findings as attempt `2/3`, and if needed `3/3`. Re-run checks affected by the fixes; reuse other evidence only when still applicable to the reviewed revision. The reporting transition authorizes these **two automatic fix-and-re-review attempts without another OK**, subject to existing security permissions and external approvals.
4. If blocking findings remain after review `3/3`, stop automatic corrections and request a human decision. Never automatically launch a fourth review or bypass a security finding. Stop earlier for no meaningful implementation change, lack of progress, or a required technical decision. A failed required check is not PASS; correcting it does not reset the count or permit extra independent reviews.
5. End the cycle as **completed** on independent PASS, or **stopped** on BLOCKED, a failed launch, accepted remaining findings, the retry limit with blocking findings, or an earlier stop condition. Required check failures also stop reporting and the cycle without consuming an independent review attempt. Record the terminal result or stop reason with the completed count. PASS ends the review cycle even if acceptance evidence or report authorization is still pending; it does not make those gates pass. Neither corrections nor retries authorize staging, commits, tracker writes, push, or PR creation beyond the delegated skills' existing approvals.

Keep the same active cycle through fixes, commits, revision changes, skill re-invocations, and normal phase resumes. None of these alone starts a new review run. Reassess requirements arriving during an active cycle with the owner; do not silently reset its counter by relabeling corrections as new scope.

After a stopped cycle, require explicit user direction before further work. If the developer explicitly accepts specific remaining eligible findings or known acceptance deviations, return to reporting with that decision and the applicable review evidence; do not restart the cycle or repeat review solely to obtain PASS. Reporting must complete before PR preparation. Start another review run only with explicit authorization and resolution of the blocker or a human decision addressing the stop reason. A bare `continue`, repeated skill invocation, or unchanged unresolved blocker does not authorize a restart. Never automatically initialize another cycle to bypass a stop condition or the three-review limit.

On resume, distinguish an active cycle from completed or stopped history. Reconcile scope, count, reservation and last result or stop reason with Runtime State. Recover reviewed revision and local-change coverage from conversation and GitHub/Git evidence. Continue only a reliably established active cycle under its existing authorization. A separately authorized new run uses its own counter. If the active state, count or outcome of a reserved attempt is uncertain, clarify or stop automatic retry. Never silently reset or redispatch an unresolved attempt.

## Standalone Issue Route

Follow this sequence under the applicable authorization rules. PR preparation starts automatically after successful applicable reporting; implementation, reporting, and PR publication retain their separate authorization gates. Apply Pre-implementation Assessment before recommending or starting implementation; the assessment is not a separately authorized phase:

`planning complete` -> `implementation` -> `report-implementation` -> `creating-pull-requests` -> `manual review and merge` -> `completion check`

Apply branch setup and implementation for each required deliverable, then use Finish implementation before the whole-Issue reporting gate. Reuse successful reporting only while its verified scope, requirements, base, reviewed content, and evidence still apply. Committing unchanged reviewed content alone does not invalidate that evidence; material implementation changes require applicable revalidation. After applicable reporting succeeds, automatically delegate PR preparation for each eligible deliverable to `creating-pull-requests`, preserving its full preview and explicit push and PR creation approval. Preparation may include unambiguous, permitted local tracking repair; it never authorizes staging, commits, push, or PR creation. Reconcile after each PR operation and recommend the next actionable required work even if another PR is open. Never merge on the user's behalf unless separately and explicitly requested outside this workflow.

On `continue`, apply the completeness check and distinguish merge status from Issue closure.

## Split Issue Route

Preserve the single-repository child-to-parent integration route. For unrelated repositories, apply the approved integration route separately in each repository. Use its verified parent integration branch where applicable, or its discovered default for independent delivery. Do not invent branches or parent PRs. Use the approved scope, dependencies, and acceptance criteria to choose the delivery route. Apply Joint local verification and delivery when the approved behavior depends on several children’s changes working together, even if each child lists only isolated checks, or when approved acceptance criteria require exercising those changes together. Otherwise, deliver independently verifiable children sequentially unless the user explicitly chooses another safe order.

For each child on the sequential route:

1. Reconstruct parent, child, branch, dependency, and PR state.
2. Select the next unblocked child by dependency order, foundational value, and risk reduction.
3. Apply Pre-implementation Assessment for the selected child before recommending its implementation, following its result handling and authorization rules. Allow the user to override the order, assessing the newly selected child before recommending or starting it.
4. Apply Issue branch setup for that child using the verified base in each affected repository. Link new branches to the child issue and implement its scope.
5. Use Finish implementation before the child's `report-implementation` gate. Offer testing for independently meaningful child functionality. Defer optional testing that only makes sense after integration without holding up an otherwise ready child.
6. After applicable reporting succeeds and its evidence remains current, automatically delegate `creating-pull-requests` preparation for each eligible deliverable, explicitly supplying the verified destination and base. Preserve the standalone route's preparation and publication boundaries.
7. Verify each required child PR merges into its intended base. While one PR is open, continue tracking and proposing remaining actionable requirements in the selected child. For a child with no PR requirement, verify its applicable acceptance and delivery evidence.

After the selected child's applicable delivery gates pass, reconstruct state and select the next unblocked child through the same assessment and authorization steps. Use verified merge and acceptance evidence for dependency readiness, even when child Issues remain Open. Do not rerun parent refinement.

After all required child delivery is verified:

1. If parent-owned implementation remains, use the existing assessment, implementation authorization, and branch setup for that scope. Use Finish implementation for parent acceptance, including integrated functionality delivered entirely by children. Where no parent PR is required, verify acceptance from delivered child work. For applicable integration reporting, use the existing integrated `report-implementation` gate against the relevant discovered default branches.
2. After applicable reporting succeeds and its evidence remains current, automatically delegate `creating-pull-requests` preparation for genuine parent-owned requirements only, with the verified destination, base and Issue closure context. Preserve the standalone route's preparation and publication boundaries and manual review and merge.
3. Apply the aggregate completeness and separate Issue closure checks.

### Joint local verification and delivery

Identify the participating children and shared checks from the approved scope, dependencies, and acceptance criteria. Use the existing parent and child plan and ask only when ambiguity affects the next step. A merge or deployment order alone leaves independently verifiable children on the sequential route. If a prerequisite must merge before another child can build, follow the sequential route if the prerequisite can pass its own delivery gates. Otherwise surface the conflict in the delivery plan.

Apply the existing assessment, implementation authorization, and branch setup to each participating child. Select the next child that can be implemented locally without waiting for another participating child’s report, PR, or merge. Authorization for one child applies to that child’s scope.

Implement the participating changes locally and require the shared checks to pass before offering a commit checkpoint or beginning guided user acceptance testing, independent review, reporting, or PR preparation. If the user’s help is needed to run a required check, ask for that check and its result. Use Finish implementation to offer guided user testing when the user can meaningfully evaluate the integrated behavior. Respect the testing decision and any pending feedback, then apply the existing per-child reporting authorization, independent Review Cycle, and report approval.

Before running a shared check, identify each participating checkout and revision, including the relevant staged, unstaged, and untracked content. Verify which running build or process serves the check, which content it uses, and which connections and setup the scenario exercises. Use the existing verification evidence to record the scenario, result, and implementation that actually ran. At the end of the check, confirm that the recorded implementation was exercised throughout. If a reload, rebuild, or other change makes that uncertain, rerun the affected check against identifiable content.

Before offering guided testing, verify that the running implementation represents the intended content. Tie user feedback to the implementation the user actually exercised. On resume and before review, reporting, PR preparation, or publication, compare the intended content and relevant setup with the recorded evidence. Reuse results only for the content and behavior they demonstrably cover. Repeat affected checks when relevant content or setup changed or its identity is uncertain. Renew guided testing when the change affects what the user evaluated. Follow the existing reporting and Review Cycle rules for any affected child.

Before preparing any participating child’s PR or delegating its preparation, verify that every applicable report for the participating children has completed successfully, including any required posting, and that the supporting evidence remains current. Apply this gate to the whole group on entry and resume. A report awaiting posting approval keeps PR preparation pending for every participating child. Reuse successful reports while their coverage still applies.

Once the gate passes, reconcile the required PRs. For each outstanding deliverable, explicitly ask `creating-pull-requests` to prepare its complete PR preview for a grouped proposal. Present the full set with the intended merge or deploy order before requesting publication approval. If a required PR preview is blocked, explain what is needed to complete the set. Preserve each deliverable’s verified destination, base, and Issue references.

Relay the approval questions supplied by `creating-pull-requests` under Core Rule 2. Delegate each explicitly approved operation with its shown PR preview and the actual user authorization. Leave other operations pending and honor any condition the user places on publication. On resume, reuse verified existing PRs and approvals that still apply to the shown operations. Reconcile uncertain outcomes before retrying. Apply the existing synchronization, monitoring, manual merge, and completion rules.

### Issue references for delivery PRs

For every PR delegation, select the exact deliverable's verified checkout and head. Supply its intended deliverable scope and applicable reporting and review coverage, verified target repository, and approved base, using the discovered default for ordinary delivery. Let `creating-pull-requests` verify that the publication source covers the deliverable before an approval-ready preview. If intended changes remain uncommitted, use the existing user-owned commit workflow, then recheck coverage and evidence without repeating a successful report for unchanged reviewed content. Keep explicitly requested release routing under the existing PR workflow. Preserve separate PR previews and publication approval.

Supply verified Issue references and closing intent to `creating-pull-requests`. Keep child integration PR links non-closing. For each Issue a PR would close, allow closing references only when closure on that merge is intended, applicable acceptance and reporting gates passed, and all other required PRs are verified merged, including any related child or parent integration work needed to deliver that scope. Otherwise use non-closing references and preserve discoverability across repositories. Before recommending merge, check for premature closure from PR text, commits, or GitHub associations, including links inherited from the Issue branch. Flag any conflict and recommend a separately authorized correction that preserves a non-closing reference. PR tracking does not authorize Issue closure or release actions.

## Optional Remote Review Status

After `creating-pull-requests` successfully creates and verifies a standalone, child, or final parent PR, first attempt eligible bounded Issue synchronization under Reconcile required PRs, then automatically initiate remote review monitoring for that PR within the user's requested scope. An unsuccessful or uncertain synchronization must be reported accurately but does not block independent authorized monitoring when the PR identity and route are clear. Apply Optional Remote Review Findings Evaluation afterward when eligible; that evaluation remains independent of successful monitoring. Respect established evidence that remote review does not apply, explicit opt-outs, pauses, declines, and status-only requests. Do not investigate reviewer configuration as a prerequisite.

Resolve `track-code-review-status` by name as an optional dependency, separate from the five mandatory dependencies. Load and follow its instructions, then delegate waiting mode with the verified PR URL or repository and PR number, using its default observation window; no separate initiation approval is needed. Use a one-time status check when the user explicitly requests it. Let that skill own checks, polling, timeouts, and result reporting; do not implement them or create cron jobs here. If the skill is unavailable or monitoring cannot complete, report the limitation without blocking the existing PR workflow.

Active polling may occupy the session. Do not interrupt or unnecessarily delay independent authorized work for monitoring; defer it until that work can progress no further or an appropriate opportunity arises. Keep each PR's identity, current head, and observation outcome separate. On resume, reconcile outstanding operations with conversation and status evidence of pending and ended observations. Do not start a duplicate observation or automatically repeat a completed, declined, timed-out, or otherwise ended window. If observation state cannot be recovered reliably, do not assume it is pending or restart it automatically. Follow the monitoring skill's head-change handling within an active window.

During active monitoring or findings evaluation, keep the phase `Waiting for merge` and preserve the local Review Cycle. Use `Wait for remote code review completion` as `next_step` only during active monitoring. Return to manual review and merge when no other required work can progress, monitoring is inactive and no evaluation or correction decision is pending.

Relay the returned result to the user. Remote review results are not local review attempts, a service failure is not itself an implementation defect, and a completed Check Run is neither approval nor evidence that there are no findings. Status alone does not authorize code changes, push, merge, or Issue closure; preserve the existing manual review, merge, and completion checks.

After monitoring reports a verified completed Check Run, apply Optional Remote Review Findings Evaluation when relevant and within the user's requested scope. Completion does not establish that review comments exist or have all been published.

## Optional Remote Review Findings Evaluation

Resolve `evaluate-review-findings` by name as an optional dependency, separate from the five mandatory dependencies. Determine applicability from available project context and verified evidence for the specific PR; do not assume remote review exists for any repository or branch. Automatically initiate this optional read-only evaluation when relevant verified review evidence is available for the identified PR and current head, and the user's requested scope permits it. Evidence can include a verified current-head completed Check Run or an attributable review or comment; a completed run does not establish findings or their completeness. Monitoring is not required. An explicit request to evaluate findings for an existing PR authorizes evaluation directly. Respect opt-outs, pauses, declines, and status-only requests; do not interrupt independent authorized work or make evaluation a delivery prerequisite.

Unknown configuration or an absent Check Run proves neither that remote review is configured, disabled, completed, nor required. Without applicable review or relevant evidence, continue normal delivery without making monitoring or evaluation a prerequisite; the automatic post-creation monitoring transition above remains eligible even when applicability is unknown. Preserve repository-required checks, branch protections, local independent Review Cycle, and manual review and merge.

When eligible, load and follow the `evaluate-review-findings` skill instructions, then delegate with the verified PR reference and current head, relevant existing Issue/task requirements and workflow decisions, and any supplied review/comment reference. Let the skill own retrieval and assessment; do not add comment retrieval or polling here. Apply this route to standalone, child, and final parent PRs with their verified intended bases.

During assessment, set `next_step` to `Evaluate remote review findings`. Present the result and report any limitations. When proposing corrections, ask the user to decide, set `next_step` to `Decide on review corrections` and `awaiting` to `User decision`. Never apply fixes automatically. Reuse an assessment while its PR head and review evidence remain applicable rather than repeating it on a routine resume.

Route only user-authorized code corrections through existing Implementation Authorization, applicable scope/risk assessment, verification, reporting, and review gates, and GitHub write permissions. Remote findings and their evaluation do not automatically start or re-enter the local Review Cycle; they do not count as local review attempts, change its counters, or authorize automatic corrections. Neither remote findings nor correction authorization implicitly authorize commits, pushes, or PR updates.

## Resume Behavior

Before issue creation, recover planning choices and confirmed requirements from the conversation. Once an issue is created, reuse its URL. If creation failed or its outcome is uncertain, resolve that outcome through `refine-issue-plan` before retrying or recommending implementation.

Before resuming implementation edits, reconstruct branch and PR relationships, apply Pre-implementation Assessment (reusing only a recoverable, clearly applicable result and any required override confirmation), then apply Issue branch setup, preserving any still-applicable explicit branch choice.

Interpret `continue` as authorization to reconstruct state and apply the specified automatic transitions within the user's scope, not as authorization for protected operations or other phases. A status-only request such as `what is next?` permits reconstruction and a recommendation, not automatic execution. Preserve explicit pauses and declines. Preserve a previously authorized, recoverable **active** Review Cycle and its bounded corrections; do not request another OK merely for its remaining automatic attempts. Completed and stopped cycles remain history; do not resume them or automatically restart them.

Recover testing decisions, pending feedback and applicable evidence from conversation and status context. Apply Finish implementation to unresolved testing or evidence and reflect the pending action in Runtime State. Resolve only uncertainty that affects the next safe step. A clear direction to end the testing wait resolves that wait; use Core Rule 2 separately for phase authorization.

On every resume, reconcile the live PR set, including when waiting for a merge:

- Open: report checks or review blockers when relevant. Recommend actionable outstanding work, continue any recoverable deferred automatic monitoring under Optional Remote Review Status when eligible, and apply eligible optional remote findings evaluation within the user's scope. Do not restart ended or uncertain observations automatically.
- Merged into the intended base: recheck aggregate delivery before next-child selection, parent integration, or completion.
- Missing, closed without merge, wrong destination, or unexpectedly closed Issue with outstanding delivery: report the discrepancy and recommend one corrective phase. When delivery is verified but intended Issue closure has not occurred, report that separately.
