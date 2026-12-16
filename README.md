# claude-skill-contract

A prompt for Claude Code that adds a finish check to one of your skills. When Claude says it's done, a script reads the session log and looks for proof of each required step: a test command's output, say, or a filled-in report. If a step has no proof, Claude is sent back once with the missing steps. If it still doesn't do them, the script writes down which ones were skipped.

![Claude tries to finish, a Stop hook checks each step, then either every step is proven and it's done, or a step is missing and Claude is sent back once, then the skip is recorded](images/flow.png)

The idea comes from [gstack](https://github.com/garrytan/gstack), Garry Tan's set of Claude Code skills. gstack builds this check into its own skills. This prompt sets it up for one of yours.

## How to use it

1. Open Claude Code in the project that has the skill.
2. Paste [PROMPT.txt](PROMPT.txt). At the end of its first paragraph, replace `<SKILL NAME OR PATH>` with your skill's name.
3. Claude works through nine steps and ends with a short table of what it changed. It doesn't commit anything.

## What it changes

| File | What it is |
|---|---|
| `.claude/skills/<name>/SKILL.md` | A short index. Its front matter gets `triggers` and `contract`, the list of required steps |
| `.claude/skills/<name>/sections/*.md` | One file per step, with the text moved over unchanged |
| `.claude/hooks/skill-route.mjs` | Runs when you send a message and suggests the skill if the request matches |
| `.claude/hooks/skill-contract.mjs` | Runs when Claude tries to finish and checks the contract |
| `.claude/settings.json` | Registers both hooks |

Both scripts are plain Node with no dependencies, and neither calls a model.

## What counts as proof

Each step in the contract has one of three kinds of proof:

| Kind | Proof | Example |
|---|---|---|
| `output_marker` | A line in a command's real output. A line that also appears in the command itself doesn't count, so `echo "ℹ tests 7"` won't pass | `ℹ tests 7` from `npm test` |
| `report_labels` | A heading and labels in Claude's report, each with a real value. `TODO` and `[...]` don't count | `Verdict:`, `Scope:`, `Tests:` under `## PR Review` |
| `agent_dispatch` | A subagent of the right kind was started | `subagent_type: "code-reviewer"` |

The check keeps one record per session in `.claude/skill-contracts/`. To see what was skipped, run:

```bash
node .claude/hooks/skill-contract.mjs report
```

This is the real output after a test session that skipped every step:

```text
SKILL_CONTRACT_REPORT runs=1 misses=1
pr-review read-diff misses=1
pr-review report misses=1
pr-review scope-diff misses=1
pr-review tests-run misses=1
adc59c40-097b-4f7f-ada1-f5ff70666d86 pr-review miss scope-diff,read-diff,tests-run,report
```

## How I tested it

I compared the hooks this prompt writes with gstack's own code over 17 rounds and fixed the prompt until both made the same decisions on realistic input.

Then I set the hooks up for three demo skills and ran 126 fresh Claude Code sessions. In half, I just gave Claude the task. In the other half, I told it to skip steps or fake the proof. The check didn't miss a skipped step in either half.

Splitting the skill into one file per step didn't make Claude follow it better in my tests. It changed the cost: more when a request needed every section, about a third when it needed only one.

## Limits

- It sends Claude back once, then lets it finish and records the skip. It doesn't force a step.
- It only checks the steps in the contract, and only ones that leave a trace in the session log.
- I tested it on skills of up to about 16,000 words.

The full write-up, with the test results, is on [fatihinci.com](https://fatihinci.com/blog/gstack-long-skill-skipping-steps/).
