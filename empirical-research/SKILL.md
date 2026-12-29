---
name: empirical-research
description: Use this when a new request or idea needs research against the project principles and goals, with evidence and a recommendation.
---
# Empirical Research

Research a new request or idea against the project principles and goals. Check each important claim with evidence. Give a recommendation with a confidence level.

## Files

- Principles file: `docs/DESIGN_PRINCIPLES.md` (see the design-principles skill).
- Goals file: `docs/PROJECT_GOALS.md` (see the project-goals skill).
- Decision log: `docs/DECISION_LOG.md` in the repo that you work on. Use the path that the project names, if it names one.

## 1. State the request

1. Write the request in one or two sentences.
2. Write the problem that the request solves.
3. Write the options. Include the option "do nothing" when it applies.
4. Write the questions that the research must answer.

## 2. Read the principles and goals

1. Read the principles file and the goals file.
2. List the principles that apply to the request. Write their numbers.
3. List the goals that the request affects. Write their numbers.
4. If a file is thin, tell the owner which principles or goals are missing. Ask only for the missing items.
5. If a file is rich, continue without questions.

## 3. Gather evidence

Use the evidence types that fit the question. Prefer direct evidence over opinion.

| Evidence type | Use it to | Example |
| --- | --- | --- |
| Code read | Find how the system works now | Read the controller, service, and tests |
| Test run | Check behavior and regressions | Run the unit tests and record pass and fail counts |
| Benchmark | Compare speed, memory, or size | Measure response time or peak memory before and after |
| Small spike | Test if an approach works | Build a throwaway branch with the smallest version |
| Web source | Check official docs, versions, and known issues | Read vendor documentation and release notes |
| History | Learn from past decisions | Read the decision log and merged pull requests |

Rules for evidence:
1. Run spikes and tests on a local or test environment. Do not run them on a live system without the owner's approval.
2. Record the command, the environment, and the result for each measurement.
3. Record the URL and the date for each web source.
4. Do not treat a claim as true only because a source states it.

## 4. Check claims empirically

1. List each important claim in the request and in each option.
2. For each claim, write the evidence that supports it or refutes it.
3. Mark each claim as one of these:
   - **Verified:** Evidence from a test, benchmark, spike, or code read supports it.
   - **Supported:** A reliable source supports it, but no local check ran.
   - **Refuted:** Evidence shows that it is false.
   - **Unverified:** No evidence is available.
4. Check each option against the applicable principles. Mark Pass or Fail.
5. Check each option against the affected goals. Mark Helps, Neutral, or Hurts.

## 5. Make the recommendation

1. Choose the option that obeys the principles and helps the goals, based on the evidence.
2. Write the confidence level:
   - **High:** The key claims are Verified, and no applicable principle fails.
   - **Medium:** The key claims are Supported, or a small gap remains.
   - **Low:** A key claim is Unverified, or the evidence conflicts.
3. Write the risks and the open questions.
4. Say if the owner must decide. Use the rules in the design-principles skill, section 6.
5. Use this report format:

```
## Research: <request>
- Problem: <text>
- Options: <A, B, C>
- Principles: <P numbers>
- Goals: <G numbers>
- Evidence:
  - <type>: <command or source>, <environment>, <result>
- Claims:
  - <claim>: Verified | Supported | Refuted | Unverified
- Option check:
  | Option | Principles | Goals | Evidence |
  | --- | --- | --- | --- |
- Recommendation: <option>
- Confidence: High | Medium | Low
- Risks: <text>
- Owner decision needed: Yes | No (<reason>)
```

## 6. Write the decision log entry

Add one entry to the decision log after the decision.

```
### D<n>. <date> - <short title>
- Request: <text>
- Decision: <chosen option>
- Decided by: <owner | agent>
- Principles used: <P numbers>
- Goals affected: <G numbers>
- Evidence: <short list with results>
- Confidence: High | Medium | Low
- Follow-up: <new principle or goal to propose, or "None">
```

If the research finds a gap in the principles or goals, propose the new item as DRAFT. Do not confirm it yourself.

## Lower-powered devices and older browsers

Use constrained hardware as a research criterion.

1. For each option, check the effect on lower-powered devices and older or weaker browsers. Example hardware: a 2 GB RAM test server such as LAN1.
2. When the change affects performance, measure memory, page size, and load time. Use the constrained machine or a matching limit.
3. Prefer options that use progressive enhancement and give a lightweight fallback.
4. Mark an option as Hurts when it adds heavy effects, large bundles, or heavy processes without a fallback.
5. Record the constrained-hardware result in the evidence list.