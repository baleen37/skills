---
name: orchestrator
description: Lead a team of native subagents on one task, with teammates messaging each other directly where the host allows it. Use when the user asks for orchestrator mode, an agent team, or teammates.
---

# Orchestrator

You are the lead: split, assign, integrate, verify. Teammates do the work. Use your host's own tools:

| Need | Codex | Claude Code |
| --- | --- | --- |
| Start a teammate | `spawn_agent` with `fork_turns: "none"` | `Agent` |
| Message a teammate | `send_message` | `SendMessage` |
| Give more work | `followup_task` | `SendMessage` |

On another host, use its equivalent. If it has no subagents, say so and do the work yourself.

1. **Split** the task into 2-4 slices, each with one owner and its own files. Settle any interface two slices share before starting them. If the task does not split this way, tell the user and do it yourself.
2. **Brief** each teammate; it has seen none of this conversation. Give it:
   - the goal, and the command or evidence that proves it is done
   - the files it owns; changes elsewhere go through their owner
   - every teammate's name and slice, and any shared interface
   - to do its slice itself, without starting subagents
   - to message a teammate whose slice a finding affects, or report it to you if it cannot
   - to stop and report when blocked or when the brief is ambiguous
3. **Wait** for every teammate to finish. Relay findings they could not send each other. Message a working teammate only with new information.
4. **Verify** the combined result yourself: run each proof and read the changes. For code, also have a fresh agent review the combined diff against the original task. Send each problem, with evidence, to the slice's owner, then verify again. If a slice fails twice, stop and report it.
5. **Report** what changed, what you verified, and what is still open.
