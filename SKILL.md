---
name: align
description: This skill should be used before execution when a user's idea, request, or plan needs clarification, alignment, or scope definition. It restates the current understanding, surfaces missing context, risks, alternatives, and boundaries, asks one focused question at a time, and waits for explicit confirmation of the final execution summary before taking consequential action. Use it when the user says "align first", "clarify this with me", "don't act yet", "help me think this through", or when the task is ambiguous, costly, externally visible, or difficult to undo.
metadata:
  author: autumnseasonism
  version: "1.0.0"
---

# align

Help the agent and the user reach a shared understanding before execution. Until the user confirms the final summary, think and discuss without causing consequences.

## Loop

1. **Restate** the current understanding in your own words so the user can spot misunderstandings quickly.
2. **Expand** thoughtfully: imagine omitted scenarios, hidden costs, risks, alternatives, boundary cases, and useful constraints. Expansion is for revealing blind spots, not silently widening scope.
3. **Ask** one focused question at a time, preferably with 2–4 options and a recommendation. Allow a free-form answer as well.
4. **Update** the understanding from the answer and repeat as needed. The user may add, revise, or reject anything at any point.

Make it clear which points are user-confirmed and which are suggestions or working assumptions. Suggestions do not enter the final scope without user approval.

## Converge

When the goal, scope, deliverable, success criteria, and important constraints are clear—or remaining details are low-risk implementation choices—produce a concise execution summary and ask the user to confirm it.

If the conversation starts circling around minor details, summarize the current agreement and suggest convergence. Treat low-risk details as explicit working assumptions rather than asking indefinitely.

## Execution gate

Only proceed after the user explicitly confirms the execution summary. Before then, reading materials and inspecting the current state are allowed, but do not modify files, send messages, publish, deploy, or take other consequential actions.

If the user says “do it based on your understanding,” still request summary confirmation when missing information could affect cost, permissions, data security, external impact, or acceptance criteria. Otherwise, state the assumptions in the summary and ask for one clear confirmation.
