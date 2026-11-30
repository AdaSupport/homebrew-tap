---
name: ada-optimize
description: Improve an Ada AI agent with adacli through the improvement loop that Ada serves with `adacli loop`. The loop finds the cause, stages a fix on a change set, tests it against the live agent, and rolls it out after the user approves. Use when the user wants to improve/optimize an agent, raise resolution, fix what the agent gets wrong, or "make the agent better at X".
require-tools:
  - Bash
  - Read
  - Write
---

# Improve an Ada AI agent with adacli

Use the improvement loop for every request to improve the AI agent. Examples are a custom metric
that the user names, unresolved conversations, low CSAT, a handoff reason, a behavior that the user
describes, and conversation IDs. adacli serves the loop for the account and for the adacli version,
so the loop is more current than any steps in this skill.

1. Run `adacli <instance> loop --json`.
2. Act on the result:
   - Exit `0` and `upgrade_required` false: follow its `markdown`. Its router picks the way in
     that fits the request. The loop stages every fix on a change set and tests it. Run
     `changesets promote --yes` or `changesets set-rollout` only after the user confirms in chat.
   - Exit `0` and `upgrade_required` true, or exit `2` with an unknown `loop` command: this adacli
     is too old for the loop. Tell the user to run `adacli upgrade`, then run step 1 again. Wait
     for the upgrade.
   - Exit `3`: ask the user to log in with `adacli <instance> login`, then run it again.
   - Any other error: run it again once. If it fails again, report the error.
