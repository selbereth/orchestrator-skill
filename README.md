# Orchestrator skill

A skill for Claude Code that turns the main thread into an orchestrator. That thread stays free to talk to you. It
collects requirements, has an agent plan the work, and hands all of it (code edits, reading, long runs, live tests,
research, docs) to sub-agents it spawns. It steers them with messages and reports back in plain language.

You can interrupt at any time and get an answer straight away, because the main thread is never stuck in a long run.

## Install

**Whole account (claude.ai upload).** Zip this folder, then upload it in claude.ai under **Settings → Capabilities →
Skills**. Claude Code installs signed in with that account pick it up automatically, as
`anthropic-skills:orchestrator`.

**One machine (Claude Code, all projects):**

```bash
git clone https://github.com/selbereth/orchestrator-skill ~/.claude/skills/orchestrator
```

**One project:** clone it into `<project>/.claude/skills/orchestrator` instead.

## Use

- Type `/orchestrator`, or say something like "keep this thread open for me and spawn agents to do the work".
- On start up it reads what is already there, asks you only what is missing, has a planning agent write `PLAN.md` as
  many small steps, and runs the ready ones in parallel.
- Your task list holds only your questions and actions. An item is checked off when you answer, and removed when the
  work that needed the answer is finished.
- Ask "what's outstanding?" at any time for an answer taken from the plan.
- Say "loop", "keep going" or "work through the backlog" to start continuous mode: it works through the plan
  on its own, adds whatever agents find, and runs discovery rounds when the list is empty. It pauses to check in
  when two discovery rounds in a row find nothing new, or when what is left is minor (the long tail).
- Say "stop looping" (or just "stop" while looping) to end the loop but keep the orchestrator.
- Say "stop orchestrating" to end it. Running agents stop at a safe point and you get a summary of what is still open.

## Guess mode

Type `/orchestrator:guess` (plugin install). It works like the orchestrator but never waits for you: an agent guesses
the answer to each question and work continues on that guess. Answer whenever you like and your answer replaces it.
It still waits for you before anything that cannot be undone.

## Bug-me-not

Type `/orchestrator:bug-me-not` (plugin install), or tell Claude to use it before asking you anything. It works in
any session, with or without the orchestrator. Each question is sorted into one of three tiers:

1. **Decide itself** when there is a sensible, conventional or easily undone default.
2. **Panel** for a real judgment call. Three judges with different lenses check the facts and vote. A 3-0 vote is
   carried out. A 2-1 split goes to a fourth agent, the arbitrator, who either carries out the majority's answer or
   passes the question to you.
3. **Ask you** about your own preferences, facts only you know, anything the arbitrator will not carry out, and
   approvals (sending messages, publishing, purchases, deletions, pushes, credentials, permissions, anything that
   cannot be undone or that others will see). A panel never gives consent for you.

Every decision it took without you is listed in the closing summary, so you can overrule it.

## What it does

- Sorts every message into one of these: new work, a correction to running work, a question, a status request, or a
  change of priority. Each kind is handled its own way.
- Spawns every sub-agent on Haiku, to keep the work cheap. When Haiku fails a task once, misreads it, or the task
  needs reasoning across many files, it re-spawns that task on Sonnet and tells you. Two failed attempts mark the
  task blocked.
- Spawns agents in the background and keeps each one's ID, so it stays free to talk and can message them later.
- Writes a self-contained brief for each agent: the goal, paths, rules, deliverable, checks, and a capped report.
- Runs code-only agents in parallel. Runs agents that share one exclusive resource (a game, a device, a database)
  one at a time, with handoffs.
- Delegates the work, but reads files and checks results itself when that is quick.
- Checks what agents claim, once, before passing it on, and keeps "verified live" separate from "compile only".

## Files

| File | Purpose |
|---|---|
| `SKILL.md` | The skill itself: start up, role, message routing, task-list rules, briefs, models, reporting, anti-patterns, continuous mode. |
| `references/agent-prompt-template.md` | Fill-in template for agent briefs. |
| `references/exclusive-resource-protocol.md` | One-owner rules, queueing, handoff messages, deadlock handling. |
| `skills/guess/SKILL.md` | Guess mode: the differences from the orchestrator when it never waits for answers. |
| `skills/bug-me-not/SKILL.md` | Bug-me-not: three tiers for questions, the judge panel, the arbitrator, and reporting. |

## Requirements and limits

- It needs Claude Code, or another client that has the `Agent` and `SendMessage` tools. In a plain claude.ai chat
  the skill loads, but it can't spawn agents.
- It writes `REQUIREMENTS.md` and `PLAN.md` in the working directory. The loop state is kept in `PLAN.md`, so a loop
  survives context compaction.
- If the client has no task tools (TaskCreate, TaskUpdate, TaskList), your task list is kept in `QUESTIONS.md`.
- It is a prompt, not enforcement. In a long session the context can be compacted. If the orchestrator starts doing
  work itself, ask it to re-read the skill.
- Agent results arrive when each agent stops. The orchestrator does not poll them.
- Agents start cold, so the brief is the only context they get.
- Sub-agents run on Haiku (`model: "haiku"` on every spawn) unless you ask for another model, a task is bumped
  to Sonnet as above, or it is the planning agent (Sonnet, or the user's standing model rule). The orchestrator thread keeps the session's model.
- Agents are told to stop and report before anything that cannot be undone (a deletion, a push, a sent message).
- Other standing preferences belong in your memory or CLAUDE.md. The skill checks them before each brief.
