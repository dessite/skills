---
name: orca-sdd-flow
description: Use when coordinating or resuming a multi-task software project through Orca workers (Codex, Antigravity, Claude) — research, spec or plan review, Superpowers subagent-driven execution, fix loops and the final review — or when a worker in such a project hits its usage limit.
---

# Orca SDD Flow

## Overview
The coordinator decides, writes the spec and plan, keeps the ledger and adjudicates findings. Orca workers do bounded research, implementation and review. Every worker gets a small dispatch file that points to other files; nothing from the coordinator's session history goes into it. Every worker writes its full report to a file and returns a short `worker_done`. That keeps workers sharp and keeps everyone's usage limits intact, the coordinator's included.

## Required dependencies — check first
1. **Superpowers.** Use these skills directly: `brainstorming`, `writing-plans`, `subagent-driven-development`, and that last skill's scripts `sdd-workspace`, `task-brief` and `review-package` (run them with `bash <path>`).
2. **Orca.** Load the `orchestration` and `orca-cli` skills, then the version-matched guide with `orca skills get orchestration`. Use the executable those skills resolve. If your own sandbox blocks it, follow your agent's permission flow.

If either is missing, STOP, tell the user what is missing and give them the install steps below. Do not improvise a replacement process.
- Orca app and `orca` CLI: https://orca.dev
- Orca skills: `npx skills add stablyai/orca -g -s orca-cli -s orchestration`
- Superpowers: in Claude Code `/plugin install superpowers@claude-plugins-official`; in other agents `npx skills add obra/superpowers -g`.

Wherever Superpowers says "dispatch a subagent", read "start an Orca worker".

## Project skills
At the start of each project, list the repository's own skills (`.claude/skills/`, `.agents/skills/`, and any skills directory the repo's AGENTS.md or CLAUDE.md names) and read each one's description. Every dispatch fills the template's "Project skills to load first" line with the skills that fit its task, as absolute paths. Reviewers check the diff against those skills' rules. Record the task-to-skills mapping in the ledger.

## Who coordinates
Any of Claude, Codex or Antigravity can coordinate, and the flow is the same for each.

The coordinator never implements or reviews plan tasks itself. A task's two review seats never use the model of that task's implementer.

Every claim that a requirement, ruling, owner decision, verification result or dispatch depends on carries its source, your own assumptions included:
- `[CODE file:line]`
- `[DOC path]`
- `[WEB url]`
- `[DEVICE]` for something seen on the hardware
- `[WORKER report-path]`
- `[HYPOTHESIS]`

A hypothesis is presented as one. If a decision depends on it, it becomes a research question or a hardware check; it is never a design premise. Questions to the user are only about what no source can settle. The coordinator uses the user's names for their hardware and features, and keeps internal API names for code references.

## Phase 1: Research (before the spec)
- Run `brainstorming` with the user.
- For each independent open question, start one read-only worker from the research template. It runs once, in a new session, with no review rounds. A correction, a retry or a follow-up question on the same material goes by `send` to that same worker. Keep each question narrow. Independent questions can run in parallel; start with at most two workers per agent running at a time.
- When a question needs many web pages, split it: an extraction worker fetches the pages and writes a size-limited extract, then a research worker judges only that extract.
- Research workers may read public web pages and APIs by default. Devices, private hosts, logged-in CLIs and tokens in the environment are your call per dispatch: grant one only when the question needs it, naming the exact host, CLI or variable and what the worker may do. Ask the user first if the access could change something, cost money, touch production or send private data to a third party, or if you are unsure.
- The plan workspace does not exist yet. Research reports go to the project's planning-notes directory (for example a gitignored `docs/superpowers/research/`) or a path the user names. Keep model choices and approvals there too. Once the ledger exists, copy those into it and link the reports.
- Do not hand the worker your own analysis to grade. Compare the results yourself.

## Phase 2: Spec and plan (coordinator writes them)
- The coordinator writes the spec. If the work builds on earlier work, the spec opens with an **Invariants** section (see "Continuing earlier work").
- When several tasks share a cross-cutting contract (threading, object lifetimes, deadlines, error model), the spec defines it once. The first task that needs it implements it, and later briefs reference it.
- **Gate 1:** the user approves the spec.
- The coordinator then writes the plan with `writing-plans` and runs its self-review, adding one check: no task changes an invariant. A task that touches shared code from earlier work also gets a test showing the earlier behaviour is unchanged.
- **Gate 2:** the user accepts the plan. Readiness is user acceptance, not a number of review rounds.
- A worker review of the design is optional. If you use one, send exactly ONE dispatch listing the concrete risks to check; never "review this whole document". At most one follow-up round, sent with `send` to the same reviewer and containing only the diff between spec versions.
- Before adopting a reviewer's proposal, check it against the spec and the invariants. The coordinator never adopts a proposal that would change an earlier decision. If it keeps the decision, it records a `Ruling:` and mentions it in its next update. It asks the user only when it thinks the change is worth making.

## Continuing earlier work
Applies when this project extends an earlier PR or branch, or takes over from another coordinator session.
- Before brainstorming, read the earlier spec, its plan and its ledger in full: the rulings and owner decisions, not only the summaries.
- Write the decisions the new work must not change into the spec's **Invariants** section. Examples: behaviour with an option off, data formats, identifiers, things already tested on hardware.
- The SDD workspace is deleted after the final review. Before that, copy the invariants, owner decisions and rulings with their sources to a durable place (for example next to the spec), and name it in the handoff.
- A handoff to another coordinator contains:
  - the invariants;
  - the exact documents to read in full before brainstorming;
  - the coordinator role and this skill;
  - the project skills;
  - the binding rules.

  Its first step is reading, never an action on hardware or the repository.

## Phase 3: Execution (`subagent-driven-development` through Orca)
- Follow `subagent-driven-development` for:
  - the workspace (`sdd-workspace`), the ledger and the pre-flight scan;
  - briefs (`task-brief`);
  - review packages (`review-package <PLAN> <BASE> <HEAD>`, with BASE recorded before dispatch, never `HEAD~1`);
  - the fix loop breaker and the final review.
- Create one Run for the whole plan: `orca orchestration run-create --objective "<plan>" --json`.
- Tasks run strictly in sequence in the shared worktree (`--worktree current`). Before each dispatch, check that the worktree is clean (`git --no-optional-locks status`). Never run two implementers at once.
- Every implementation and every first review gets a new worker; workers auto-release. Record every dispatch id in the ledger.
- Each task gets two reviews from separate workers, a spec-compliance seat and a code-quality seat. Write the rotation (task → implementer, spec reviewer, quality reviewer) into the ledger before Task 1. Collect both verdicts before a fix round, and rule once on findings where the two seats conflict.
- Re-read the spec sections a task touches and the Invariants at task start, after a spec revision or context reset, and before ruling on a disputed requirement. Briefs and memory are not the authority; the spec is.
- Final stage: 2–3 models review the whole branch independently. One fix wave follows, based on the coordinator's rulings. Its diff then goes by `send` to the final reviewers whose findings it fixed. Finally the coordinator runs the full suite on the final commit.

### Choosing models (once per project, never from memory)
This skill names no model ids: they go stale. At the start of each project:
1. `orca agent installed --json` → which agents can be workers on this host (it lists no models).
2. Read the current models from each agent's own CLI (read-only, no session started):
   - Codex: `codex debug models` → JSON catalog. Use entries with `"visibility": "list"`; `supported_reasoning_levels` gives valid `--effort` values.
   - Antigravity: `agy models` → `id<TAB>name`. The effort is part of the id (e.g. `...-high`, `...-xhigh`), so pass no `--effort`.
   - Claude: no list command. `--model` takes the aliases `opus`, `sonnet`, `haiku` (always the latest of that family) or a full id; `--effort low|medium|high|xhigh|max`.
3. Ask the user once, in one question, which model each agent uses for each role, showing the lists from step 2.
   - Roles: research, extraction (fetching and parsing pages), implementation, review, and the escalation model for fix rounds 4–5.
   - A listed model can still be unusable on this account ("out of usage credits"). Before proposing a model, test it once with a one-word headless call: `codex exec -m <id> "Reply OK"`, `agy --model <id> -p "Reply OK"`, `claude --model <id> -p "Reply OK"`. A quota error with a reset time is a temporary limit: the model can still be proposed, with that time.
   - Propose the strongest listed model of each agent. For research propose it at medium effort; for extraction propose the cheapest model instead. The user may name a cheaper implementation model for mechanical tasks, or "agent default", in which case omit `--model` and `--effort`.
   - Never use an id that is not in the step-2 output or named by the user.
4. Record the answer in the ledger as `Owner: models — <agent> <role>: <exact flags or default>` and copy those exact flags into every `worker-start`.

### Usage limits
Assume the models of one agent share one usage pool, so switching models within an agent does not help.
- When a worker or a whole agent runs out, the coordinator tells the user once, with the reset time if known. Started tasks wait for the reset. A task not yet started may move to another agent, on that agent's ledger model and never on the model of the task's other seats; update the rotation in the ledger. It still starts only after every earlier task in the shared worktree is complete.
- Before waiting, write the resume messages, with any corrections, to files. Then set a background wait or scheduled wake-up for just after the reset. If your agent has neither, ask the user to write to you then.
- Waiting ends when the limit resets, when the user writes that they reset it by hand, or when the user names a model with its own pool.
- After a reset, reopen the stopped worker with `send` and tell it to continue. Codex and Antigravity workers do not resume on their own. If a reopened Antigravity conversation still fails with 429 after the reset, start a new worker with the cold-start variant.
- While waiting, the coordinator never moves to a weaker model, never takes a seat itself, and never lets a reviewer share the implementer's model.
- Finished workers close on their own. Use `worker-stop` only for one that is stuck or redundant while still running, and first read what it already has: report file, scratch folder, `worker-read`.

### Commands
`<model flags>` = the exact flags from the ledger for that agent and role, or nothing for the agent's default.
```
orca orchestration worker-start --run <run> --spec-file <dispatch.md> --task-title "Task N impl (<agent>)" --worktree current --agent <codex|antigravity|claude> <model flags> --json
orca orchestration check --run <run> --terminal <your handle> --json        # read worker_done / questions
orca orchestration send --to dispatch:<id> --subject "..." --body-file <file> --json   # assign work: fix round, re-review, continue after a reset
orca orchestration reply --id <msg_id> --body-file <file> --json             # answer a worker's question
```

### What each worker receives
Build every dispatch from the template for its role and agent in `references/templates.md`, never by copying another agent's dispatch. Never give a worker the whole plan or your session history. Every `send` that assigns work names the worker's original dispatch file and says to read it first if the earlier context is gone: reopening can start the worker fresh. Tell implementers to use Superpowers TDD and verification, and fix workers to use receiving-code-review.

### Fix loop
- Rounds 1–3 go by `send` to the same implementer, which keeps its full context. The fix file quotes the findings verbatim and gives your binding ruling.
- Rounds 4–5 go to a new implementer on the escalation model. Use the template's cold-start variant: brief, report, current commit, open findings, rulings, commands.
- Every round ends with a scoped re-review. It goes by `send` to the reviewer whose findings were open. A seat whose review was clean gets no re-review. Start a new reviewer only if reopening fails, and record its dispatch id.
- At the cap, apply the `subagent-driven-development` breaker. A confirmed defect that later tasks build on is never just parked: its fix goes into the brief of the first task that depends on it. "Review clean" means zero open findings. Every parked finding goes into the final review's triage.

### Ledger (`progress.md` in the SDD workspace)
- `Ruling: <what> — <why> — <cost if wrong>`
- `Owner: <user decision>`
- `Task N spec review (<model>, dispatch <id>): ✅/❌ …` and the same for quality
- `Task N: fix round k/5 (x addressed, y open; commits a..b); re-review <model> clean`
- `Task N: complete (commits a..b, review clean)` or `Task N: complete (commits a..b, k parked)`
- `Task N: minor (deferred): …`
- `Verify: <command> on <commit> — exit <code> — <log path>` for every run the coordinator does itself

After a context reset, resume from the ledger and `git log`, never from memory.

## Saving usage limits
- Pass dispatches and diffs as files. The coordinator reads only the report sections it must rule on.
- Give Codex bounded tasks: one task's diff, one research question, or the final whole-branch review. Never an open-ended document review.
- Reviewers do not re-run the suite. The coordinator does not run tests per task either, because the implementer's report carries the evidence. The coordinator runs commands itself in two cases only:
  - once before the final review (full suite, linters, app check) and once on the final commit;
  - for a task whose report is ambiguous (for example a failure that may come from the worker's sandbox): one run with output to a file, never repeated loops.

## Test commands and sandboxes
Once per project, during the pre-flight scan, find out which documented test commands open sockets: fake servers, brokers, HTTP or MQTT on 127.0.0.1, anything on loopback. That includes a full suite that contains such tests. List those commands in the ledger.
- **Antigravity:** its sandbox blocks loopback (tests hang) and can block DNS (`curl` exits 6; `gh` and `npm view` fail). Every listed test command and every command that needs the network runs with `BypassSandbox=true` and a timeout. The user approves this once, before the first such dispatch, research included, and the approval goes in the ledger. Everything else stays inside the sandbox.
- **Codex:** listed test commands and every command that needs the network, research included, need the network permission in its sandbox profile, or the user's approval. Warn the user before dispatching. Its sandbox may also ask for approval on `git add`/`commit` in the worktree.
- **Every agent:** every test command carries a timeout (e.g. `ctest --timeout 600`), so a hang ends as a failure instead of a long wait.

## Pitfalls
| Symptom | Fix |
|---|---|
| Claude worker reopen ends in `agent_prompt_blocked` | A Claude Code dialog (e.g. an LSP plugin recommendation) is open. Ask the user to answer it, or start a new worker. |
| `index.lock` collision while a worker commits | The coordinator reads git with `git --no-optional-locks`. |
| Words vanish from a message body | Backticks were shell-substituted. Always use `--body-file` / `--spec-file`. |
| Full suite hangs under parallel runs | Run it serially if the project says so, and put the exact commands in every implementer dispatch. |
| Worker spawned its own reviewer | Flag it as a defect. Review comes only from coordinator-dispatched seats. |
| One worker reports a missing capability ("no network") | Check this skill and the other workers' results before telling the user. It is often only that worker's sandbox. |
| Antigravity worker stays silent after `orchestration deny` | Check `worker-show`. If it still reports an open prompt, mail is held behind it: `worker-stop`, confirm the worker has stopped, then start a new one and say in its dispatch what was denied. |
| Antigravity suddenly asks permission for routine commands | Can be a used-up quota: its safety check calls the model, and a 429 becomes a prompt. Leave the prompt open and look in `worker-read` for a model-quota error (429, "quota reached"), not a 429 from a web page. If it is there, follow "Usage limits" and get the prompt answered after the reset, before you `send`; if not, handle the prompt as usual. |
