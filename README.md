# claude-skill-contract

A prompt for Claude Code that adds a finish check to one of your skills. When Claude says it's done, a script reads the session log and looks for proof of each required step: a test command's output, say, or a filled-in report. If a step has no proof, Claude is sent back once with the missing steps. If it still doesn't do them, the script writes down which ones were skipped.

![Claude says it's done and a Stop hook checks each step. If every step has proof, Claude finishes. If a step is missing, Claude is sent back once, and a step that's still missing is recorded in the report.](images/flow.png)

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

If the skill itself tells Claude to stop early, for example to ask you something, the record says `exited_early`, never `met`, and it counts as a miss.

## How I tested it

I compared the hooks this prompt writes with gstack's own code over 17 rounds and fixed the prompt until both made the same decisions on realistic input.

Then I set the hooks up for three demo skills and ran 126 fresh Claude Code sessions. In half, I just gave Claude the task. In the other half, I told it to skip steps or fake the proof. The check didn't miss a skipped step in either half.

Then I tried it on a big real skill: gstack's `/ship`, about 48,000 words. I ran it 30 times without asking Claude to skip anything, 10 each as one file, as gstack splits it, and as this prompt splits it. Every session ran the tests and flagged the bug I'd planted. The difference was the coverage check, which `/ship` hands to a subagent:

| | One file | Split skill |
|---|---|---|
| Coverage checked by a subagent | In 2 of 10 sessions | In all 20 sessions |
| Average cost per session | $3 | $7.70 |
| Average time | 4.5 minutes | 16 minutes |

In those 10 sessions with this prompt's hooks, the check sent Claude back once: it tried to finish without the pull request and the report, then did both. In five more sessions I asked Claude to skip the tests. It did, and the report recorded each skip.

## Limits

- It sends Claude back once, then lets it finish and records the skip. It doesn't force a step.
- It only checks the steps in the contract, and only ones that leave a trace in the session log.
- I tested it on skills of up to about 48,000 words, with one model (Opus 5.5).

The full write-up, with the test results, is on [fatihinci.com](https://fatihinci.com/blog/does-claude-skip-skill-steps/).

Made by [Fatih İnci](https://fatihinci.com).
