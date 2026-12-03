# Improving the skill

Repair the deliverable first. Consider a skill-level issue when a routing, briefing, coordination, or verification rule repeatedly fails, or when one reproducible case demonstrates a general gap. A single task error usually needs a task-specific correction. Separate workflow defects from a transient tool failure or a host capability change. Verify capability changes against the active host before proposing an update.

## Prepare an improvement after a task

Use evidence from the task you just finished. Trigger automatically at most once per primary task when the same instruction-level failure occurred more than once. Reuse a handoff already confirmed for the same issue in this task. Exclude routine corrections, missing inputs or permissions, transient failures, and runs that are themselves evaluating or improving Delegate. Keep archived conversations, transcripts, and memory stores outside this check. A single reproducible general gap can still be raised as a feedback draft or addressed through a manual invocation.

If the user or their project instructions have authorized automatic proposal preparation and the companion is available, begin a short, sanitized brief with an explicit `$delegate-improve` invocation. Include only the authorized target package, the observed failure and how it recurred, the expected result, and a small synthetic or public example sufficient for a replay. Use project-relative paths. Ask the recipient to check the original and one neighboring case, show the diff and verification status, and wait for the user's approval before applying it. The handoff authorizes preparation only.

- **Separate chat.** With an explicit user request for a separate project chat on qualifying failures, use the host's native new-chat tool. In Codex desktop, use `list_projects` to match the saved local project to the current repository root, then call `create_thread` with that project ID and a local environment. Start with the sanitized brief as the initial prompt. Keep the defaults and use a generic title such as “Delegate improvement.” Report the confirmed launch or queued setup with the chat marker required by the host. Return the finished task promptly. The user can review and approve the patch in the maintenance chat.
- **Fallback.** If separate chat creation is unavailable or definitively rejected, use one fresh-context native worker for prepare-only maintenance when it can finish within a short check. Give it the same minimal brief and surface its proposal for approval in the current chat. If a short isolated run is unavailable, return the sanitized brief with the dispatch limitation. If a chat creation outcome is uncertain, report that status and avoid a second dispatch.

Where automatic preparation is outside the authorized scope or the companion is unavailable, use the feedback draft below. No scheduled run is needed for this workflow.

## Capture actionable feedback

When a general gap warrants feedback, offer a concise sanitized draft on request or when the finding is material to the user. Include enough detail for someone else to reproduce and judge the behavior:

- **Title** — the specific failed decision and its effect.
- **Context** — skill revision, relevant host capability and configured settings if known, and the smallest synthetic or public reproduction.
- **Expected and observed** — the violated criterion, the observed result, and its practical impact. Mark unverified causes as hypotheses.
- **Proposed check** — the observable result that would verify a fix. Include a narrow proposed change if the evidence supports it.

Remove credentials, private paths, identifiers, unpublished content, and logs that expose user data. Use a synthetic reproduction when the original cannot be shared. A draft can stay in the reply. Write it to a persistent location or file it only when the user has authorized that action and destination. Leave submission and configuration changes to the authorized actor.

## Maintainer workflow

1. Record the baseline revision and make the smallest candidate change in an authorized development copy. Set success criteria before rerunning cases.
2. Freeze a replay of the failure and a small holdout of adjacent cases. Run baseline and candidate on the same inputs and comparable host settings. Keep first results and actual tool observations. Check the original failure, adjacent regressions, and any meaningful cost or time trade-off. Record gaps in runtime coverage.
3. Promote the candidate after explicit approval of its verified diff and through the maintainer's authorized release process. Preserve the last verified revision and use it for rollback if the candidate fails the criteria or regresses after adoption. The maintenance handoff and scratch proposal confer preparation authority only.
