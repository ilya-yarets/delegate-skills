# Delegate skills for Codex

**`$delegate`** chooses the fastest credible path to a checked result. It works directly or assigns independent parts to available subagents. The coordinator chooses each worker’s model and reasoning effort, integrates their work, and decides what to accept or repair. [Skill instructions](skills/delegate/SKILL.md) · [Model and reasoning guide](skills/delegate/references/model-routing.md)

**`$delegate-improve`** investigates a recurring flaw in Delegate’s instructions. It prepares a narrow patch in a scratch copy, checks the original failure and one neighboring case, then presents the exact patch for approval before it can be applied. [Companion instructions](skills/delegate-improve/SKILL.md)

## Install for one project

Download this repository or clone it. Copy the whole `skills/delegate` folder into the target project’s `.agents/skills/` directory. Copy `skills/delegate-improve` alongside it if you want the maintenance workflow. Open that project in Codex and select the skill by name. This layout keeps instructions, references, and invocation metadata together.

```text
.agents/skills/
├── delegate/
│   ├── SKILL.md
│   ├── LICENSE
│   ├── agents/
│   └── references/
└── delegate-improve/
    ├── SKILL.md
    ├── LICENSE
    └── agents/
```

## Use

```text
$delegate Fix the validator error and verify the change with a focused test.
$delegate Continue the current task and prioritize time to a verified result.
$delegate-improve Reproduce the recurring routing problem in this example and prepare a checked patch for my review.
```

The skill instructions and examples use English. Give tasks in your preferred language, and specify an output language when the deliverable calls for one.

For automatic proposal preparation, put an explicit instruction in your project’s `AGENTS.md`.

> After a completed and verified Delegate task, if the same failure in its instructions occurred more than once, start one prepare-only $delegate-improve run using a sanitized example from that task. Use a fresh chat in this project when supported. Check the original failure and one neighboring case. Wait for my approval of the exact patch before applying it.

Separate chats and per-agent model choices depend on client capabilities and available permissions. The maintenance workflow uses supplied evidence from the current task. Benchmarks and speed claims require measurement on your own workload.

## License

Both skills are distributed under the [MIT License](LICENSE). Each skill folder includes the same notice for standalone use.
