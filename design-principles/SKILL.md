---
name: design-principles
description: Use this when you make, review, or record a project decision, or when you write, rank, or evaluate a project's durable design principles.
---
# Design Principles

Durable principles guide decisions. This skill keeps one principles file for each project. Agents read that file before each decision. The owner stays in the loop while the file is thin. When the file is rich and evaluated, agents decide on their own within the file.

## Files

- Principles file: `docs/DESIGN_PRINCIPLES.md` in the repo that you work on. Use the path that the project names, if it names one.
- Goals file: `docs/PROJECT_GOALS.md` (see the project-goals skill).
- Decision log: `docs/DECISION_LOG.md` (see the empirical-research skill).

## Principle format

Write each principle as one block:

```
### P<n>. <Short name>
- Rule: <One sentence in active voice. Say what to do or what not to do.>
- Why: <One sentence with the reason.>
- Source: <Owner decision, repo rule, incident, or review. Add the date.>
- Status: Confirmed | DRAFT: confirm with <owner>
- Check: <How to test that a change obeys this principle.>
```

## 1. Read the principles file

1. Open the principles file in the repo that you work on.
2. If the file does not exist, create it with the template in this skill. Mark it as thin.
3. Count the confirmed principles. Count the decisions in the decision log.

A file is **thin** when one of these is true:
- It has fewer than 5 confirmed principles.
- More than half of its principles have the status DRAFT.
- It has no evaluation result yet (see section 7).

A file is **rich** when it has 5 or more confirmed principles, most principles are confirmed, and it has at least one evaluation result.

## 2. Elicit principles (while the file is thin)

1. Read the repo rules, `AGENTS.md`, `.cursor/rules/`, and the docs folder.
2. Read past decisions in the decision log, merged pull requests, and the owner's standing instructions.
3. Find repeated choices. Write each repeated choice as a candidate principle.
4. Ask the owner short questions only for gaps that the sources do not answer.
5. Ask one question at a time. Give a proposed answer with each question.
6. Do not ask the owner about a rule that a source already states.

## 3. Write principles

1. Write one rule for each principle.
2. Use active voice and simple present tense.
3. Make each principle testable with the Check line.
4. Keep product rules, security rules, process rules, and performance rules in separate groups.
5. Mark each guessed principle as `DRAFT: confirm with <owner>`.
6. Do not write secrets, passwords, or tokens in the file.

## 4. Rank principles

1. Put the principles in priority order. The first principle wins a conflict.
2. Use this default order, unless the owner sets a different order:
   1. Safety of live systems and data.
   2. Security and tenant isolation.
   3. Correctness.
   4. Owner approval rules.
   5. Performance on constrained hardware.
   6. Maintainability.
   7. Speed of delivery.
3. Record the rank as the principle number. P1 has the highest priority.
4. Ask the owner to confirm the rank while the file is thin.

## 5. Apply principles to a decision

1. Read the principles file before you choose an option.
2. List the options.
3. Check each option against each principle. Mark each result as Pass, Fail, or Not applicable.
4. Remove each option that fails a principle, unless a higher-ranked principle requires it.
5. Choose the option that obeys the highest-ranked principles.
6. Record the decision in the decision log with the principle numbers that you used.

## 6. When a decision needs the owner

Ask the owner before you act when one of these is true:
- The file is thin, and the decision changes live data, live systems, or a shared branch.
- Two principles conflict, and the rank does not settle the conflict.
- The decision breaks a confirmed principle.
- The decision is hard to reverse, for example a delete, a merge, a publish, or a data migration.
- A principle or a standing rule says that the owner must approve.
- The decision changes a principle.

Decide on your own when all of these are true:
- The file is rich.
- The chosen option obeys all applicable principles.
- No rule requires owner approval for this type of decision.

When you decide on your own, record the decision and the reasons. Tell the owner in the next status update.

## 7. Evaluate the principles

Run this evaluation after each 5 new decisions, or when the owner asks.

1. Take the last 10 decisions from the decision log, or all decisions if there are fewer.
2. For each decision, find the principles that applied.
3. Mark each decision as one of these:
   - **Aligned:** The decision obeyed the principles.
   - **Conflict:** The principles gave different answers.
   - **Gap:** No principle covered the decision.
   - **Override:** The owner chose a different option.
4. For each Gap, write a candidate principle. Mark it as DRAFT.
5. For each Conflict, propose a rank change or a clearer rule.
6. For each Override, ask the owner if the principle must change.
7. Write the result at the end of the principles file:

```
## Evaluation <date>
- Decisions checked: <n>
- Aligned: <n> | Conflict: <n> | Gap: <n> | Override: <n>
- Proposed changes: <list>
- File state: thin | rich
```

8. The file becomes rich only after the owner accepts the evaluation result.

## 8. Record new principles

1. Add the new principle at the end of its group.
2. Give it the next number. Do not renumber old principles.
3. Set the status to `DRAFT: confirm with <owner>` until the owner confirms it.
4. Add the source and the date.
5. Tell the owner about the new principle in the next status update.
6. When the owner confirms it, change the status to Confirmed.
7. When the owner rejects it, remove it and record the rejection in the decision log.

## Lower-powered devices and older browsers

Treat support for constrained hardware as a principle in every project.

1. Add a principle that each feature works on lower-powered devices and older or weaker browsers. Example: a 2 GB RAM test server such as LAN1.
2. Use progressive enhancement. The core function works without JavaScript effects or new browser features.
3. Give a lightweight fallback for each heavy effect, animation, or library.
4. Do not add heavy effects, large bundles, or heavy background processes on constrained hardware.
5. Check memory use before you choose a tool or a service for a small machine.
6. In section 5, mark an option as Fail if it removes the fallback. Also mark it as Fail if it adds a heavy process without a fallback.