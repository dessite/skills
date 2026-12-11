# orca-sdd-flow

An agent skill for running a multi-task software project through
[Orca](https://orca.dev) workers (Codex, Antigravity, Claude), using
[Superpowers](https://github.com/obra/superpowers) subagent-driven development.

One agent is the **coordinator**: it talks to you, writes the spec and plan, keeps
the ledger and rules on review findings. It never implements or reviews plan tasks
itself. Orca **workers** do bounded research, implementation and review, each from
a small dispatch file, and write full reports to files.

## When it triggers

- Starting or resuming a multi-task project you want split across Orca workers.
- A worker in such a project hits its usage limit.

## The flow

1. **Research.** Brainstorm with you; open questions go to read-only research workers.
2. **Spec and plan.** The coordinator writes both. You approve the spec (gate 1) and the plan (gate 2).
3. **Execution.** Tasks run one at a time in the shared worktree. Each task gets a new
   implementer and two separate reviewers (spec compliance, code quality), never on the
   implementer's model. Up to 5 fix rounds, the last two on an escalation model.
4. **Final review.** 2–3 models review the whole branch, one fix wave, then the
   coordinator runs the full suite on the final commit.

Models are picked once per project from what each agent's CLI lists, and you confirm
them. Every decision and verification goes into a ledger (`progress.md`), so a
coordinator can resume after a context reset.

## Requirements

Neither install method pulls these in. The skill stops and tells you if one is missing.

- **Orca** ([orca.dev](https://orca.dev)) with the `orca` CLI on `PATH`.
- **Orca skills** `orca-cli` and `orchestration`:
  ```sh
  npx skills add stablyai/orca -g -s orca-cli -s orchestration
  ```
- **Superpowers** ([obra/superpowers](https://github.com/obra/superpowers)):
  - Claude Code: `/plugin install superpowers@claude-plugins-official`
  - other agents: `npx skills add obra/superpowers -g`
- At least one worker agent installed: Codex, Antigravity or Claude Code.

## Install

```sh
npx skills add dessite/skills -g -s orca-sdd-flow
```

or in Claude Code:

```
/plugin marketplace add dessite/skills
/plugin install orca-sdd-flow@dessite-skills
```

Use one method per machine; a skill installed both ways loads twice in Claude Code.

## Usage

Ask the agent to coordinate the project, e.g. *"Use orca-sdd-flow to build X with
Codex and Claude workers."* To resume, point it at the existing spec, plan or ledger.

## Files

- [`SKILL.md`](SKILL.md) — the instructions the coordinator follows.
- [`references/templates.md`](references/templates.md) — dispatch templates for each worker role and agent.
