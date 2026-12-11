# skills

My agent skills for Claude Code, Codex, Antigravity and other agents that read
`SKILL.md` ([Agent Skills](https://agentskills.io) format).

| Skill | What it does |
|---|---|
| [orca-sdd-flow](skills/orca-sdd-flow/SKILL.md) | Coordinate or resume a multi-task project through [Orca](https://github.com/stablyai/orca) workers (Codex, Antigravity, Claude): research, spec/plan review, Superpowers subagent-driven execution, fix loops, final review, usage-limit handling. |

## Install

### Any agent, via [skills.sh](https://skills.sh)

```sh
npx skills add dessite/skills -g -s orca-sdd-flow   # one skill
npx skills add dessite/skills -g                    # pick interactively
npx skills update                                   # later
```

### Claude Code plugin marketplace

Each skill is a separate plugin with its own version.

```
/plugin marketplace add dessite/skills
/plugin install orca-sdd-flow@dessite-skills
```

Updates: `/plugin marketplace update dessite-skills`.

Use one method per machine. A skill installed both ways loads twice in Claude Code.

## Dependencies

Neither install method pulls these in.

### orca-sdd-flow

- **Orca** ([orca.dev](https://orca.dev)) with the `orca` CLI on `PATH`.
- **Orca skills** `orca-cli` and `orchestration`:
  ```sh
  npx skills add stablyai/orca -g -s orca-cli -s orchestration
  ```
- **Superpowers** ([obra/superpowers](https://github.com/obra/superpowers)):
  - Claude Code: `/plugin install superpowers@claude-plugins-official`
  - other agents: `npx skills add obra/superpowers -g`

## Adding a skill

1. `skills/<name>/SKILL.md` (+ optional `references/`, `scripts/`).
2. Add a plugin entry to `.claude-plugin/marketplace.json`:
   `"source": "./", "strict": false, "skills": ["./skills/<name>"]`.
3. Add a row to the table above.

## Releasing

Bump the skill's `version` in `.claude-plugin/marketplace.json`. Claude Code only
offers an update when the version changes. skills.sh tracks the folder hash, so it
needs no bump.
