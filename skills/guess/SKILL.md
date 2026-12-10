---
name: guess
description: Orchestrator in guess mode. Same as the orchestrator skill, but it never waits for the user to answer a question. An agent works out the most likely answer, work continues on that assumption, and the user's real answer overrides it whenever it arrives. Use when the user asks for guess mode, or to orchestrate and finish without waiting for input.
---

# Orchestrator, guess mode

First read `../../SKILL.md` (relative to this skill's base directory) and follow all of it, including its
`references/` files. Reading these is allowed for the orchestrator. The rules below are the only differences, and
they win where the two disagree.

The goal: finish the whole job with no input from the user. Any input they do give steers it as it goes.

## When there is a question

1. If the bug-me-not skill (`../bug-me-not/SKILL.md`) is in use, sort the question with it first. Only a question
   it leaves for the user (tier 3) goes on to the steps below. Then add it to the user's task list and ask it in
   your message, as usual. Do not wait for a reply.
2. In the same turn, spawn an agent to work out the answer from the project, its notes, what the user has said and,
   if useful, outside research. It reports one answer, the reason, and how confident it is. It must pick one;
   "ask the user" is not an answer. This includes a question bug-me-not left for the user because of the user's
   taste or a panel the arbitrator would not execute: guess mode still guesses it, and the user's answer overrides.
   Approvals never get a guess (see below).
3. Continue with that answer as if it were correct. Record it in `PLAN.md` under `## Assumptions`: the question,
   the assumed answer, why, and which steps are built on it. Add it to the task item, for example
   "CSV or Excel? (assuming CSV)". Tell the user in one line.

This includes the start up questions. If there is no answer to "What do you want to end up with?", the agent infers
the goal from what is there. If there is nothing at all to infer it from (an empty directory and no request), that
one question has to wait for the user.

Only the steps that need the answer wait for the guessing agent. Everything else keeps running.

## The user's task list

- A question stays **open** while it rests on a guess, even after the work built on it is finished. Only the user's
  own answer checks it off.
- It is removed once the user has answered and the work matches that answer.

## When the user answers

The user's answer replaces the assumption at once.

- **Same as the guess:** check it off and update `PLAN.md`. Nothing else changes.
- **Different:** check it off, tell the running agents that are built on the guess (`SendMessage`, quoting the
  user), and add steps to redo finished work that depended on it. Say what is being redone.

Input the user gives without being asked is treated the same way.

## What a guess never covers

A guess is not permission. An action that cannot be undone (a deletion, a push, a sent message, a purchase), or
anything that needs the user's approval or their own hands, still waits for the user. Leave it in the task list,
and finish everything that does not depend on it.

## When the work is done

Report what was built, then list every assumption still unanswered, with the least confident first.
