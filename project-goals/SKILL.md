---
name: project-goals
description: Use this when you define or review measurable goals for a project or its subsystems, or judge if a change moves a goal forward.
---
# Project Goals

Project goals say how to measure success for the whole project and for each subsystem. Agents use the goals to judge if a change is worth doing and if the work is done.

## Files

- Goals file: `docs/PROJECT_GOALS.md` in the repo that you work on. Use the path that the project names, if it names one.
- Principles file: `docs/DESIGN_PRINCIPLES.md` (see the design-principles skill).
- Decision log: `docs/DECISION_LOG.md` (see the empirical-research skill).

## Goal format

Write each goal as one block:

```
### G<n>. <Short name> (<Project | Subsystem name>)
- Goal: <One sentence that says the outcome.>
- Metric: <The value that you measure.>
- Target: <The value that means success.>
- How to measure: <The command, test, report, or check that gives the metric.>
- Owner: <The person or role that answers for this goal.>
- Status: Confirmed | DRAFT: confirm with <owner>
- Current: <Last measured value and date, or "Not measured".>
```

## 1. Read the goals file

1. Open the goals file in the repo that you work on.
2. If the file does not exist, create it with the template in this skill. Mark it as thin.
3. Read the principles file. Goals must obey the principles.

A file is **thin** when one of these is true:
- It has no project-level goal.
- A subsystem has no goal.
- A goal has no metric, target, measure, or owner.
- More than half of its goals have the status DRAFT.

A file is **rich** when each goal has a metric, a target, a measure, and an owner, and the owner confirmed the goals.

## 2. Define the project goal (while the file is thin)

1. Read the README, the repo rules, and the project plans.
2. Write one to three project-level goals. Each goal says an outcome for the user or the business.
3. Give each goal a metric, a target, a measure, and an owner.
4. Ask the owner to confirm the goals and the targets. Ask only about values that the sources do not give.
5. Mark each guessed target as `DRAFT: confirm with <owner>`.

## 3. Define subsystem goals

1. List the subsystems. Examples: web UI, API, database, authentication, deployment, tests, and migration.
2. Write one to three goals for each subsystem.
3. Make sure that each subsystem goal supports a project goal. Write the project goal number in the subsystem goal.
4. Give each subsystem goal a metric, a target, a measure, and an owner.
5. Use measures that a machine can run when possible. Examples: a test count, a build result, a response time, or a memory value.

Good metrics are counts, times, sizes, pass or fail results, and error rates. Do not use vague metrics such as "good quality" or "fast".

## 4. Review progress

Run a review at each milestone, before a release, or when the owner asks.

1. Measure each goal with its "How to measure" line.
2. Write the value and the date in the Current line.
3. Mark each goal as one of these:
   - **Met:** The value meets the target.
   - **On track:** The value moves toward the target.
   - **At risk:** The value does not move, or it moves away from the target.
   - **Not measured:** No measurement ran.
4. For each At risk goal, find the cause. Propose one action.
5. Write a short review at the end of the goals file:

```
## Review <date>
| Goal | Target | Current | State |
| --- | --- | --- | --- |
| G1 | ... | ... | Met |
```

6. Send each result to the owner when it is ready, if the owner wants results one by one.

## 5. Flag goal conflicts

1. Compare the goals in pairs.
2. A conflict exists when meeting one goal moves another goal away from its target. Example: more logging helps diagnosis but uses more memory.
3. Check each conflict against the rank of the principles.
4. Write each conflict in the goals file:

```
## Conflicts
- G<a> vs G<b>: <Why they conflict.> Proposed resolution: <text>. Decided by: <owner | principle P<n>>.
```

5. Ask the owner to decide a conflict when the principles do not settle it, or when the file is thin.
6. When the file is rich and a principle settles the conflict, apply the principle. Record the result in the decision log.

## 6. Judge a change against the goals

1. Before you start a change, name the goals that the change supports.
2. If the change supports no goal and is not a defect fix, tell the owner before you start.
3. After the change, measure the affected goals again.
4. Record the result in the decision log.

## 7. Update goals

1. Add a new goal at the end of its group. Give it the next number.
2. Set the status to `DRAFT: confirm with <owner>` until the owner confirms it.
3. Do not change a confirmed target without the owner's approval.
4. Keep old goals in the file. Mark a retired goal as Retired, with the date and the reason.

## Lower-powered devices and older browsers

Make performance on constrained hardware a goal.

1. Add at least one goal for lower-powered devices and older or weaker browsers. Example hardware: a 2 GB RAM test server such as LAN1.
2. Use measurable targets. Examples: peak memory use, page load time, page size, and a pass result on the oldest supported browser.
3. Measure on the constrained machine or with a matching limit. Do not measure only on a fast machine.
4. Require progressive enhancement and a lightweight fallback for each heavy feature.
5. Flag a conflict when a goal adds heavy effects or heavy processes that hurt the constrained-hardware goal.