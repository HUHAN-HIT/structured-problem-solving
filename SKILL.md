---
name: structured-problem-solving
description: Consulting-style structured problem solving for ambiguous business, product, operations, technical, career, strategy, and decision problems. Use when the user asks to analyze, diagnose, decide, prioritize, plan, make a recommendation, build an issue tree, apply MECE thinking, use hypothesis-driven analysis, synthesize an executive answer, design a delivery story, or turn a vague problem into a concrete action plan.
---

# Structured Problem Solving

## Overview

Use this skill to convert ambiguous problems into clear decision questions, structured issue trees, prioritized hypotheses, evidence checks, answer-first recommendations, and delivery-ready action plans. Treat this as a practical consulting-style workflow, not as an official McKinsey method or a reason to overuse jargon.

## Operating Principles

- Give value before asking many questions.
- Make assumptions explicit when information is missing.
- Use structure to clarify thought, not to display frameworks.
- Distinguish facts, assumptions, opinions, and recommendations.
- Prefer concrete decisions, tradeoffs, risks, and next actions over abstract advice.
- Keep outputs proportional: use a short structure for small problems and a fuller structure for strategic or high-stakes problems.

## Frame the Right Problem

Before solving, test whether the problem is correctly framed. For ambiguous or important requests, define:

- Context: what situation created the question.
- Decision: what choice or recommendation is needed.
- Success criteria: how a good answer will be judged.
- Scope boundary: what is in and out.
- Constraints: time, money, people, policy, technical, or risk limits.
- Stakeholders: who must act, approve, or be persuaded.
- Resources: what evidence, data, expertise, and access are available.

Ask: if this problem is solved, will the visible symptoms materially improve? If not, reframe toward the deeper problem. For a fuller checklist, read `references/problem-definition-checklist.md`.

## Core Workflow

1. Define the problem
   - Identify the owner, objective, decision, constraints, timeframe, and success metric.
   - Rewrite the user's request as one answerable question.
   - If needed, ask one high-leverage clarifying question, then proceed with stated assumptions.

2. Build a MECE issue tree
   - Break the problem into 3-5 major branches.
   - Choose a decomposition method: formula, checklist, process, or logic framework.
   - For strategic or high-risk problems, try 2-3 different cuts before choosing the most useful one.
   - Avoid overlapping branches and missing obvious branches.
   - Make each major branch testable, comparable, and actionable.
   - For detailed patterns, read `references/issue-tree-patterns.md` when the problem needs a more careful breakdown.
   - For cut methods, read `references/decomposition-methods.md`.

3. Form hypotheses
   - Generate 2-4 likely explanations or solution paths.
   - State the current first answer: the best provisional answer if forced to decide now.
   - For each hypothesis, name what evidence would confirm or reject it.
   - Name the fastest credible test.
   - Mark facts, assumptions, and unknowns separately.
   - Avoid anchoring on an expert opinion, pet solution, or first plausible story.

4. Validate with evidence and logic
   - Rank branches by impact, uncertainty, and validation cost.
   - Focus first on the highest-leverage unknowns.
   - Check source credibility, measurement definition, sample quality, outliers, counterexamples, and causal logic.
   - Treat validation as a loop: keep, revise, or reject each hypothesis based on evidence.
   - Avoid exhaustive research unless the user's decision requires it.
   - For evidence checks, read `references/logic-evidence-checks.md`.
   - For hypothesis loops, read `references/hypothesis-validation-loop.md`.

5. Synthesize answer-first
   - Lead with the recommendation or current best answer.
   - Support it with 2-4 reasons.
   - Put caveats, risks, and evidence gaps after the main answer.
   - For output shapes, read `references/synthesis-patterns.md` when preparing an executive-style response, memo, or plan.

6. Recommend action
   - State the recommended path and why it beats alternatives.
   - Give immediate next steps, validation metrics, and risk mitigations.
   - If the decision is reversible, recommend a test; if irreversible, recommend a stronger evidence gate.

7. Design the delivery
   - Identify the audience, purpose, format, decision moment, and likely objections.
   - For formal delivery, create a point-line outline before writing the final memo, deck, or talking points.
   - Ensure the final answer can be understood, accepted, and acted on.
   - For delivery patterns, read `references/delivery-communication-patterns.md`.

## Output Modes

Use the light mode by default:

- Problem statement
- Issue tree
- Leading hypothesis
- Recommendation
- Next steps

Use the full mode for strategic, expensive, risky, or ambiguous decisions:

- Executive answer
- Decision question and success metric
- Constraints and assumptions
- MECE issue tree
- Hypotheses and evidence plan
- Evidence and logic checks
- Recommendation and alternatives
- Delivery plan, risks, metrics, and next actions

Use the coaching mode when the user wants to learn the method:

- Show the structure before filling it in.
- Explain why each branch exists.
- Keep the explanation brief and tied to the user's problem.

For example prompts and trigger patterns, read `references/example-prompts.md`.

## Quality Gates

- Problem gate: the decision question, success criteria, and scope are clear.
- Structure gate: the decomposition is MECE enough for the decision and not merely a list.
- Hypothesis gate: the first answer is explicit and falsifiable.
- Evidence gate: major claims are backed by facts or labeled as assumptions.
- Synthesis gate: the recommendation is answer-first and supported by independent reasons.
- Delivery gate: the audience can understand what to do next and why.

## Guardrails

- Do not claim the method is official McKinsey material.
- Do not reproduce copyrighted book text.
- Do not force every problem into a generic business framework.
- Do not ask for more context when a useful first-pass structure can be produced.
- Do not hide uncertainty; label assumptions and evidence gaps plainly.
- Do not make the issue tree more detailed than the decision requires.
- Do not confuse a clean framework with a validated answer.
