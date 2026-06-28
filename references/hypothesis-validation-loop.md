# Hypothesis Validation Loop

Use this when the problem needs investigation, not just a static recommendation.

## First Answer

Create a provisional answer early. It is not a final conclusion; it is a target for learning.

```text
Current first answer: [best answer if forced to decide now]
Why it might be true: [2-3 reasons]
What would disprove it: [specific evidence]
Fastest test: [next validation step]
```

## Loop

1. Start with the problem statement and issue tree.
2. Generate 2-4 hypotheses.
3. Prioritize by decision impact and uncertainty.
4. Test the highest-leverage hypothesis first.
5. Keep, revise, or reject the hypothesis.
6. Update the issue tree if the evidence reveals a better structure.
7. Stop when the remaining uncertainty no longer changes the decision.

## Hypothesis Table

```text
| Hypothesis | Why plausible | Confirming evidence | Disconfirming evidence | Fastest test | Status |
| --- | --- | --- | --- | --- | --- |
| H1 |  |  |  |  | keep/revise/reject |
| H2 |  |  |  |  | keep/revise/reject |
```

## Anti-Patterns

- Collecting data before knowing what decision it supports.
- Treating the first plausible explanation as the answer.
- Protecting a favored solution from disconfirming evidence.
- Asking experts only to validate an existing conclusion.
- Continuing research after uncertainty no longer affects the decision.
