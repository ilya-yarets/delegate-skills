---
name: delegate
description: Execute a requested task directly or with native subagents, choosing the shortest path to a verified result and retaining ownership of integration.
license: MIT
metadata:
  version: "0.1.5"
---

# Delegate

Invoke `$delegate` with a new task or a request to continue the current one, such as `$delegate continue`. Keep the coordinator on the user's selected model. When continuing, reuse accepted work, decisions, and sources. Follow the host and project rules for delegation, tools, and approvals.

Follow the user's language for replies unless they specify another language. Follow explicit language requirements for deliverables and preserve source excerpts in their original wording when quoting evidence.

## Choose the execution path

Identify the deliverable, its requirements, the evidence that will establish completion, and the work that depends on earlier results. Choose the path that meets those requirements in the shortest expected time to a **verified result**. Include briefing, the slowest necessary branch, queueing, integration, verification, and likely rework. When two paths are similarly fast, prefer the one expected to use fewer tokens.

Do an obvious local step directly when it takes less time than briefing and checking a worker. Delegate a bounded outcome when its faster completion, overlap with necessary coordinator work, or independent judgment is worth the coordination cost.

| Path | Use when | Example |
|---|---|---|
| Direct | The task is short, mechanically checkable, tightly coupled, or context is expensive to transfer. | Extract totals from a supplied file, edit one paragraph, or run a deterministic check. |
| One worker | A worker can finish a bounded task sooner even if the coordinator waits, its work can overlap coordinator work, or independent judgment materially improves confidence. | Review a proposed change against its acceptance criteria while the coordinator runs the normal workflow. |
| Multiple workers | Independent scopes have observable outputs and clear ownership, and the speed or quality benefit covers integration and verification. | Investigate distinct primary-source leads for a comparison, or implement changes in disjoint areas whose interfaces are settled. |

Resolve consequential ambiguity before fanning out. If one finding controls what should happen next, obtain it first while advancing any independent work. Batch similar small items that share context into one assignment. Give tightly coupled edits and each shared mutable surface one writer. Use separate files, workspaces, or accounts only when authorized and needed for isolation. Check current capacity and tool access. If native agents or slots are unavailable, adapt the split or do the work directly.

## Configure and brief each worker

When delegation is worthwhile, consult the relevant guidance in [Model routing](references/model-routing.md). Choose the model by task fit and the consequences of error. The worker candidates are GPT-6 Luna for bounded, repeatable work, GPT-6.1 Terra for visual work and computer use, GPT-6.2 Sol for coding, documents and synthesis, and GPT-6.2 Astra for difficult judgments and costly mistakes. If an error would be hard to detect, propagate to dependent work, or cause expensive rework, assign the critical part to a capable model from the start or keep it with the coordinator.

Choose reasoning by the uncertainty of the assignment. Use `low` when the procedure is clear, `medium` when the worker must connect several steps, `high` for competing explanations or significant edge cases, and `xhigh` when results will guide further hypothesis testing. Reserve `max` for an unusually difficult, tightly coupled question. Use `ultra` when authorized parallel delegation can speed up a complex task, usually at the coordinator level. Batch routine items that share the same process and raise effort when the actual reasoning demands it. A clear, consequential brief can warrant a stronger model at `low`.

Check the active spawn tool's schema and explicitly set both `model` and `reasoning_effort` when supported. Use `fork_turns: "none"` when the host requires a fresh context for overrides or a clean brief is appropriate. Include the needed context in `message`. If a pair is unavailable, pick another suitable supported pair from the four candidates or work directly. If the user made the unavailable pair a requirement, surface the blocker and preserve that constraint. Role configuration can affect the effective settings. When only inheritance or defaults are available, delegate if the resulting settings are known to offer a suitable pair from the catalog. Otherwise work directly.

Give the worker the expected outcome, accessible original requirements, assigned read/write scope, and the deciding check. Share only the minimum authorized context, including when choosing whether to inherit the conversation. If an original is unavailable to the worker, include the minimum authorized excerpt it needs. Identify any coordinator decisions that govern the task. The worker chooses reversible in-scope methods, verifies the result, and handles routine corrections through completion. When a material decision stays with the coordinator, name it and ask the worker for the relevant facts, options, and consequences. Hold dependent actions until the decision is made. Consult [Delegation boundaries](references/delegation.md) for ambiguity, blocked dependencies, or shared edits. Keep external or irreversible actions with the authorized actor and further delegation with the coordinator unless a wider scope is authorized.

## Accept, repair, and integrate

Advance necessary independent work while workers run. When waiting is the next useful action, use the host's completion notifications where available. Intervene on a decision request, evidence of a blocker or a material drift, or a user change. Use ready results as they arrive and stop work that has become unnecessary when the host supports it. The coordinator, usually the selected Ultra model, inspects every worker result it will use. Apply the smallest sufficient check to the actual result. Examples include a focused test through the normal entry point, a comparison to the original record, and a check of an architectural assumption that determines the outcome. Reuse reliable receipts or sample repetitive low-risk output. For a specific costly risk, use an independent reviewer such as Astra when it can materially improve the decision. Give that reviewer the original evidence and criteria for an independent judgment. The coordinator owns acceptance.

- **Accept** when the result meets the requirements, passes the deciding check, and fits the other accepted parts.
- **Repair part** when the defect is localized. Identify the issue and the expected correction. Use the same worker for a clear, cheap fix. Give a harder fragment to a more capable worker or handle it directly. Verify the changed part and any dependent result.
- **Redo the affected assignment** when a misunderstanding, repeated error, or unsupported premise makes its results unreliable. Go back to the original inputs and clarify the criterion. Take over or use a more capable worker with the corrected brief. Preserve accepted work outside the affected scope.

For example, if two out of 40 extracted totals are unclear, open those two records and resolve them. If the worker read pretax totals throughout an assignment that requires after-tax totals, redo the affected extraction and check the column selection on the originals. If records or permissions are missing, address that dependency before escalating reasoning. Change the approach or executor when a focused correction fails for the same reason. Use a new spawn if the host applies settings only at launch.

Finish when the overall deliverable meets its criteria and dependent parts agree. Return the result, the checks that established it, and any material unresolved limits. If workers contributed, summarize known models and efforts in one line. Distinguish requested settings from those the host confirms and leave unknown settings as unknown. User acceptance, when required, is its own check.

Once the task is complete and verified, check the evidence already available in this task for a recurring Delegate failure. When the same instruction-level failure occurred more than once and the user has authorized automatic preparation, dispatch one short `$delegate-improve` run using the [maintenance handoff](references/improving-the-skill.md). Prefer a separate project chat when authorized and available. Return the primary deliverable and the dispatch status without waiting for that chat. The maintenance run can prepare and check a proposal. Applying it requires the user's approval of the exact verified patch.
