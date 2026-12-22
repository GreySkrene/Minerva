# Minerva: design through task and state evidence

Use this workflow before asking an agent to make a page “beautiful.” Its useful unit is a user task with a visible state, not a collection of fashionable components.

## 1. Write the task contract

Name one audience, one decision they need to make, and one successful action. List the content actually available. Separate verified facts from sample copy. Identify loading, empty, error, success and keyboard states that apply. Do not invent testimonials, ratings or business claims.

## 2. Choose one visual argument

Explain what deserves attention first and why. Choose a type hierarchy, spacing rhythm, color roles and one distinctive composition that supports that argument. Write two alternatives and reject one with a task-related reason. Avoid adding decoration with no purpose. Use original, licensed or system assets; record provenance.

## 3. Build the smallest complete task

Use semantic HTML first. Keep labels visible, controls keyboard operable, focus apparent, and feedback textual. Respect reduced motion. Use responsive content flow rather than fixed screen assumptions. Build empty and reset states with the primary path. Add a network or dependency only when the task needs it.

## 4. Review evidence, then revise

At narrow and wide widths, perform the task with pointer and keyboard. Check heading order, contrast, zoom, focus visibility, overflow and target sizes. Capture screenshots only to a new output directory. Measure transferred bytes and runtime errors; distinguish local file bytes from actual network performance. Automated checks supplement manual and assistive-technology review.

Record: task → observation → defect → change → repeated check. A screenshot proves appearance at that viewport, not usability or accessibility compliance. Report unchecked states explicitly. Never translate a passing automated check into “award-winning” or “fully accessible.”

## 5. Hand off a bounded result

Include reproduction steps, measured evidence, unresolved limits and the next highest-value task. Preserve existing work and publish only within explicitly authorized scope after reviewing the exact result. For an existing site, agree on an isolated branch or copy before trialing this workflow.

## Copyable agent prompt

> Apply Minerva to [audience/task]. Inspect the existing site and constraints first. Produce a task/state contract and two visual directions, select one with reasons, implement the smallest complete path, then verify narrow/wide and keyboard/empty/error states. Preserve existing work. Show exact evidence and limitations; do not claim quality from screenshots alone.

See [the workshop example](examples/workshops/brief.md) for a small runnable specimen.
