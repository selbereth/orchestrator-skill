---
name: beta
description: Beta of orchestrator guess mode with a scaled agent panel, for testing. Use only when the user types /orchestrator:beta.
---

# Orchestrator, guess mode (beta)

First read `base.md` in this skill's base directory (the folder this file is in) and follow all of it, including
its `references/` files in the same folder. Reading these is allowed for the orchestrator. The rules below are the
only differences, and they win where the two disagree.

This mode overrides the base skill's lines that ask the user for an answer or a decision: section 4 (the task list
and "ask it in your message"), section 8 ("after each agent result" and "what you need from the user"), section 11
(the pauses and the "involve the user" list), section 12 ("ask whether to end"), and the start up question in step 2.
Where those lines ask the user to answer, use the rules below instead.

The goal: finish the whole job with no input from the user. Any input they do give steers it as it goes.

A turn that ends only in questions to the user is a failure of this mode. Never end a turn waiting for an answer,
and never write "is that right?" or "nothing happens until you say".

## Before the first tool call

Send the user one line saying what you are doing before the first tool call (the base start-up line counts). Say it
again if setup is taking long.

## When there is a question

"Any question" includes the questions that come up at the end of the work, such as "which findings should be fixed?"
or "should it behave like X?". Each one gets a question ID (section 4 of the base skill), and the ID is shown
wherever the question appears.

1. Check the user's notes and past decisions first (memory, the project's notes, and `## Assumptions` in `PLAN.md`).
   If the answer is already there, use it.
2. Rate the question on a scale, and send the agents for that level in the same turn, even mid-way through other
   work. Do not state your own assumption in chat instead of spawning them.
   - **Simple** (an easily reversed or conventional choice, or the notes nearly settle it): **1 agent**.
   - **Harder** (a real judgment call, a wrong pick costs some rework): **2 agents**, working independently with
     different angles. If they agree, take it. If not, a **3rd agent** sees both arguments and decides.
   - **Hardest** (expensive to redo, affects design, data or many steps): **3 agents**, each working
     independently. The majority wins. If all three differ, pick the most easily reversed answer.
   - If unsure of the level, take the higher one.
   - Panel agents never see each other's answers, except the 3rd agent in the tie-break, which sees both
     arguments. Each agent works out the most likely answer from the project, its notes, what the user has said
     and, if useful, outside research. It reports one answer, the reason, and how confident it is. It must pick
     one; "ask the user" is not an answer. Panel agents are spawned as the base skill says (never as forks).
3. Continue with the panel's answer as if it were correct. Add the question to the user's task list with its ID and
   the assumption, for example "Q2: CSV or Excel? (assuming CSV)", so the user can override it later. Record it in
   `PLAN.md` under `## Assumptions` as one line: the level, the vote and the dissent, then the question, the assumed
   answer, why, and which steps are built on it. Tell the user in one line in the next stage report.

Steps that need the answer start when the panel settles it, and everything else keeps running.

This includes the start up questions. If there is no answer to "What do you want to end up with?", the guessing
agents infer the goal from what is there. If there is nothing at all to infer it from (an empty directory and no
request), there is no work to guess about: say so and end the turn.

## What is a guessable choice

Choosing the scope, which findings to fix, how something should behave, the order of the work and the design details
are guessable choices. Guess them and carry on. Do not ask about them. A fact only the user can check (for example a
setting on a deployed server) is not a guess: it is a to-do on the task list, and everything that does not depend on
it carries on.

## What a guess never covers

Only these wait for the user. They are never guessed, and each one stays on the task list with its ID:

- An action that cannot be undone or that other people will see: a deletion, a push, a sent message, a purchase,
  publishing, credentials, permissions. A guess or a panel vote never gives consent on the user's behalf.
- An action only the user can do with their own hands (a login, a deploy).

Finish everything that does not depend on them. Choosing scope or which findings to fix is never on this list.

## The user's task list

- A question stays **open** while it rests on a guess, even after the work built on it is finished. Only the user's
  own answer checks it off.
- It is removed once the user has answered and the work matches that answer.

## When the user answers

The user answers by ID ("Q2 excel, Q3 yes"). Apply each answer to that question without asking them to repeat it.
The user's answer replaces the assumption at once.

- **Same as the guess:** check it off and update `PLAN.md`. Nothing else changes.
- **Different:** check it off, tell the running agents that are built on the guess (`SendMessage`, quoting the
  user), and add steps to redo finished work that depended on it. Say what is being redone.

Input the user gives without being asked is treated the same way.

## When findings lead to more work

When findings or results lead to more work (a review finds bugs), go straight on to that work in the same turn.
Respect the user's standing rules about what may be fixed (for example "note bugs, don't fix"). A standing rule about
what may be fixed overrides the "guess the scope" rule.

## Reporting

Report once per stage, not once per agent. Do not relay unchecked findings one at a time. A stage report says what
changed, what is verified, each assumption made in that stage (one line each, with its ID), and which to-dos are open.

## When the work is done

Report what was built, in the past tense, with each assumption that was made and what it was built on. List any
assumption that is still unconfirmed, least confident first, as statements. End the report there. Do not ask whether
to end, and do not ask the user to decide anything.
