---
name: loopy
description: Improve any piece of work (code, docs, prompts, plans) by repeated independent review until only minor issues remain, then fix the minor ones worth fixing. Each round a fresh reviewer subagent finds problems ranked by severity, the main session decides which to accept, a fixer applies them, and the loop repeats. Use this whenever the user asks to review and improve something repeatedly or "until it's clean", such as "get independent reviews and keep improving until only minor issues come up", "run a review loop", "review until only nits are left", or "keep reviewing and fixing this", in any language, even if they do not name this skill. Not for repeating a task on a time interval.
---

# loopy

Review, fix, repeat until only minor issues are left.

- **Orchestrator** (you): asks for the models, writes the goal, judges findings, checks fixes, decides when to stop.
- **Reviewer**: a fresh subagent every round, so it judges the work as it is, not as the author meant it.
- **Fixer**: applies the findings you accepted. Since you hand it judged, concrete findings, it can be a cheaper model.

## Set up

1. **Models.** First, find the models your subagent tool can run (in Claude Code, the Agent tool's `model` options; elsewhere, the equivalent), show them to the user, and ask, in the user's language, which one reviews and which one fixes (the fixer can also be this session itself). Guide the choice: the reviewer should be the strongest, since what it cannot see stays unfixed; the fixer works from judged, concrete findings, so it can be a step cheaper.
2. **Goal.** Write down in a few sentences what the work is for, including any decisions the user has made. The reviewer judges against this, so keep it the same every round unless the user adds a decision.
3. **Check.** Decide how to confirm a fix broke nothing: tests or a build for code, a careful reread for documents.

## Each round

**Review.** Spawn a new subagent with the reviewer model and no conversation history (in Claude Code, general-purpose, never `fork`; elsewhere, one that starts with an empty context); never reuse an earlier reviewer. If you cannot spawn one, tell the user and stop rather than review the work yourself. Give it only the work, the goal, and this brief, never earlier findings or what you changed:

```
Work: <paths or content>
Goal: <the goal>

Review the work against its goal. Do not look at its history or edit anything; only report.
For each problem give severity (critical / major / minor), location, what is wrong and why, and how to fix it.
Rank most severe first. If there are no critical or major problems, say so plainly: do not invent issues.
```

**Triage.** Reviewers can be wrong, and so can you. For each critical or major finding, look at the spot yourself and re-rate it. Accept what is real and serves the goal. Reject what is wrong, out of scope, or against a user decision, and note why; if a later reviewer raises it again independently, reconsider it once. Ask the user about anything only they can decide. Skim the minor findings and treat any that is really major as major; set the rest aside for the finish.

**Fix.** Hand the accepted findings to the fixer with the goal. Tell it to change only what they require, not to commit, and to report what it changed.

**Check.** Look at the actual diff, not just the fixer's report, and run the check. If something broke, send it back or undo that fix before the next round; never undo by discarding the user's uncommitted work.

## Finish

When a round has no accepted critical or major findings, the loop is done. Otherwise run another round.

Then go through the minor findings still relevant to the final work. Fix the ones worth fixing for the goal, and skip ones that are mere taste or conflict with each other, noting why. Run the check on these fixes, but do not review again: a fresh reviewer always finds new minor issues, so another review would never end.

Report briefly: rounds run, what was fixed, what was rejected or skipped and why.
