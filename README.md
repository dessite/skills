# orca-sdd-flow

Agent skill for coordinating or resuming a multi-task software project through
[Orca](https://github.com/stablyai/orca) workers (Codex, Antigravity, Claude):
research, spec or plan review, Superpowers subagent-driven execution, fix loops
and the final review. It also covers what to do when a worker hits its usage limit.

## Requirements

The skill expects these to be installed. Neither install method below pulls
them in for you.

- **Orca** with its `orca` CLI on `PATH`.
- **Orca skills** `orca-cli` and `orchestration`:
  ```sh
  npx skills add stablyai/orca -g -s orca-cli -s orchestration
  ```
- **Superpowers** ([obra/superpowers](https://github.com/obra/superpowers)):
  - Claude Code: `/plugin install superpowers@claude-plugins-official`
  - other agents: `npx skills add obra/superpowers -g`

## Install

### Any agent (Claude Code, Codex, Antigravity, ...) via [skills.sh](https://skills.sh)

```sh
npx skills add dessite/orca-sdd-flow -g
npx skills update orca-sdd-flow    # later
```

### Claude Code plugin

```
/plugin marketplace add dessite/orca-sdd-flow
/plugin install orca-sdd-flow@dessite
```

Updates: `/plugin marketplace update dessite`.

## Layout

```
skills/orca-sdd-flow/SKILL.md        # the skill
skills/orca-sdd-flow/references/     # dispatch/review templates
.claude-plugin/                      # Claude Code plugin + marketplace manifests
```

## Releasing

Bump `version` in `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json`,
then tag `vX.Y.Z`. Claude Code only offers an update when the version changes.
