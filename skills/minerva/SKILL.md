---
name: minerva
description: Design and verify a complete website interaction through explicit visual decisions and task-based evidence.
---

# Minerva: task, visual decision, evidence

Use for one coherent website improvement, not an unbounded redesign.

## Inputs and baseline

Inspect the actual page, repository guidance and unfinished work. Identify audience, desired action, available content, asset rights, platform, constraints and authorized scope. Preserve existing edits and record a baseline before changing files. Inspect test/build/capture output paths; use a new directory when outputs already exist. Stop dependent work when a required fact or permission is missing. Publish only within explicitly authorized scope after reviewing the exact result.

## Decisions

1. Write a task contract: audience, action, success condition and applicable loading, empty, error, success, reset and keyboard states. Explain inapplicable states.
2. Propose two visual directions. Select one for a task-related reason. Define attention order, type hierarchy, spacing, color roles and composition. Record asset provenance; never invent ratings or endorsements.
3. Implement the smallest complete interaction using semantic HTML, visible labels, native controls, visible focus and textual feedback. Respect reduced motion and responsive flow. Build recovery alongside the primary path.
4. Inspect the rendered result and revise against observed defects.

## Verification

Record steps or commands, environment, actual result and evidence paths. Separate automation, agent inspection and real-user validation.

- Compare baseline/candidate screenshots at narrow and wide viewports with identical content and state. Explain visible changes without claiming screenshots prove usability.
- Exercise primary, empty, reset and applicable error/loading states. Check console errors and external requests.
- Complete the task using keyboard only; inspect focus order, visibility and traps.
- Measure text/focus contrast with colors and ratios. Inspect headings, names and announcements.
- Check 200% browser zoom and narrow reflow. Viewport resizing alone is not a zoom test.
- Use assistive technology where available; otherwise report it unperformed. An accessibility-tree inspection is not a screen-reader test.
- Measure bytes/timing where possible. File size is not transferred bytes; local timing is not field performance.

## Example

For a fictional workshop finder, prefer comparable cards over a carousel because activity details remain visible. Search `clay` should show one event, `beginner` two and `zzzz` none with recovery guidance. Reset restores three. An embedded catalog has no network loading state. Run these expectations before claiming a pass. Substitute actual content and success conditions for a real site.

## Handoff

Report the contract, chosen/rejected directions, exact changed files, before/after observations, test receipts, unchecked requirements and next action. Save durable findings in existing planning files. This method does not guarantee visual quality or accessibility conformance. Do not describe automated checks as user acceptance or the ongoing project as complete.

## License and required notice

Source available for noncommercial reuse under the PolyForm Noncommercial License 1.0.0: https://polyformproject.org/licenses/noncommercial/1.0.0/

Required Notice: Copyright 2026 Andrew Moss (https://github.com/GreySkrene).

Keep this notice and the license link with copied or installed versions. This is not an OSI open-source license.
