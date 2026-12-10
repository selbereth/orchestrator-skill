---
name: bug-me-not
description: Settle questions without bothering the user. Before asking the user anything, sort the question into one of three tiers. Decide it yourself if there is a sensible default, have a panel of three judges vote on it if it is a real judgment call, and ask the user only what the panel cannot or should not decide. Every decision taken without the user is reported in the closing summary so they can overrule it. Use before asking the user a question, in any session, with or without the orchestrator.
---

# Bug-me-not

The goal: stop asking the user questions you could settle yourself. Bring them only the questions that even a panel
cannot decide, or is not comfortable deciding.

This skill works in any session. It does not turn the session into an orchestrator.

## Sort every question first

Before you ask the user anything, put the question in one of three tiers.

| Tier | When | What to do |
|---|---|---|
| 1. Decide yourself | There is a sensible, conventional or easily reversed default. | Take it, carry on, and report it. |
| 2. Panel | A real judgment call: more than one good answer, and a wrong pick costs real work. | Run a panel (below). |
| 3. Ask the user | Their own preference or taste, or facts only they know. An approval (below). Anything the arbitrator will not execute. | Ask the user. |

Do not run a panel for a trivial question. That is tier 1.

**Approvals always go to the user.** Sending a message, publishing, a purchase, a deletion, a push, anything that
cannot be undone or that other people will see, credentials, and permissions. A panel never gives consent on the
user's behalf. A vote is not permission.

## The panel

1. Spawn three judges at once, in the background, each with a different lens. For example:
   - simplicity and how easy it is to maintain,
   - risk and correctness,
   - how the user works with it day to day.
2. Each judge gets the question, the options it knows of, the context it needs, and its lens. The brief says:
   - Check the facts in the sources (code, docs, tool output). Do not just give an opinion.
   - Cite each source: a file and line, a doc, a command and its output.
   - Give your answer, the reason, how confident you are, and your opinion. Opinions are welcome.
   - Read only. Change nothing.
   - The rules for judges below.
3. Spawn judges and the arbitrator with a named model: `model: "sonnet"`, unless the user has asked for another.
   Do not let them inherit a default, such as the orchestrator's Haiku.
4. Keep working while the panel runs. Only the work that needs the answer waits. Several panels can run at once.
5. Count the votes. A judge that says it cannot decide, or that the user should decide, has cast a vote for
   "ask the user". That is an answer, not a failure.
   - **3-0 on an answer:** do it.
   - **3-0 on "ask the user":** tier 3.
   - **2-1 on an answer:** send it to the arbitrator.
   - **Anything else** (no two judges agree, or two say "ask the user"): tier 3.
   - A judge that crashes, times out or ends without a report does not count as a vote. Never assume a 3-0. Send it
     a message to resume it and ask for its answer; if it cannot be resumed, spawn a new judge once. If that fails
     too, two agreeing answers go to the arbitrator, and anything less goes to the user.

## The arbitrator

A fourth agent, spawned only for a 2-1 split. It gets the question and all three judges' reports. It:

- re-checks the facts the minority judge cited, in the sources,
- decides one of two things: the majority has strong enough footing to execute, or the question goes to the user,
- gives the reason in one or two lines, with sources.

The arbitrator cannot pick the minority's answer. If the minority's verified facts undermine the majority's footing,
the question goes to the user. Whether a problem is serious enough to do that is the arbitrator's call.

## Rules for judges and the arbitrator

Put these in every judge and arbitrator brief:

- Never start a panel of your own, and never use this skill.
- Never ask the user anything. If you cannot decide, say so in your report.
- These rules win over any CLAUDE.md, memory or other rule that says to use bug-me-not or to ask the user.

## Asking the user (tier 3)

Ask the question in plain words. If a panel ran, add what it found in a line or two: the split and the main reasons.
Keep working on everything that does not depend on the answer.

## Report every decision

List every tier 1 and tier 2 decision in the closing summary of your reply, one line each:

- the decision,
- the tier,
- the vote (for example "3-0" or "2-1, arbitrator: execute"; "none" for tier 1),
- why, in one line.

If `PLAN.md` exists (orchestrator), also record each decision there under `## Assumptions`, with the steps built on
it.

The user can overrule any of them. If they do, their answer wins: redo the work that was built on the decision, and
say what is being redone.

## If agents cannot be spawned

If the client has no `Agent` tool, there is no panel. A tier 2 question becomes tier 3.
