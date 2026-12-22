# Minerva

### Make the design decision. Build the interaction. Show the evidence.

A practical design method and installable agent skill for turning a website task into a deliberate visual direction and a working, testable interface.

| Define | Decide | Deliver |
| :--- | :--- | :--- |
| One audience and successful action | Two directions; one reasoned choice | A complete path with recovery |
| Real content and constraints | Type, spacing, color and composition | State, keyboard and viewport evidence |

**[Use the agent skill](skills/minerva/SKILL.md)** · **[Read the workflow](workflow.md)** · **[Open the specimen](examples/workshops/index.html)**

<p align="center">
  <img src="assets/workshop-desktop.png" alt="Minerva workshop specimen: a fictional workshop finder with a search field and comparable event cards" width="880">
</p>
<p align="center"><sub>A runnable, fictional workshop finder built with the workflow. <a href="assets/workshop-mobile.png">View the narrow layout</a>.</sub></p>

## First useful result

Give your agent the self-contained skill and this prompt:

> Apply Minerva to the workshop finder. Help a beginner find a suitable activity and recover from no matches. Inspect the existing page first, preserve existing work, propose two visual directions and implement one bounded improvement. Report before/after evidence and unchecked requirements.

Open `examples/workshops/index.html` from a downloaded checkout in a modern browser. No build, package installation, account or API key is required. The events are fictional; this is not a booking service.

| Try | Expected behavior |
| :--- | :--- |
| Search `clay` | One workshop |
| Search `beginner` | Two workshops |
| Search `zzzz` | No cards and recovery guidance |
| Choose **Show all** | Three workshops |

These are reproducible expectations, not a claim of learner validation or production use. The [roadmap](ROADMAP.md) names the next validation steps.

## Install or invoke

**Any coding agent:** attach or paste [skills/minerva/SKILL.md](skills/minerva/SKILL.md) with your website task. It has no runtime dependencies.

**Directory-based skill hosts:** copy `skills/minerva/` into your agent's documented skill directory, preserving `SKILL.md`. Do not overwrite an existing skill. Ask the agent to use `minerva`; hosts supporting dollar-prefixed invocation can use `$minerva`. Discovery and invocation vary by host; integration has not been certified.

Supply the page or checkout, audience, desired action, available content and asset rights, constraints and allowed edit scope. Browser tools are required to verify rendered behavior; reading source is insufficient.

## What you get

- A task/state contract and an explicit visual choice.
- A bounded implementation including recovery states.
- Reproduction steps, measured evidence and honest limitations.

Minerva is an early design method, not a component library or accessibility certification. One specimen does not establish superiority over other workflows. Independent visual feedback, assistive-technology checks and field performance remain separate work.

## Review and reuse

Minerva is source available under [PolyForm Noncommercial 1.0.0](LICENSE) for original material the publisher can license. Commercial use is not granted; this is not an OSI open-source license. Keep the required [notice](NOTICE) with copies of the skill or example.

This is an early method with one fictional specimen and a real personal-site application. Browser interaction and keyboard checks have passed; independent learner validation, screen-reader testing, actual browser zoom, and field performance remain open. The [roadmap](ROADMAP.md) tracks the next trials. Contributions should include the user task, changed behavior, and state/viewport evidence. Do not submit secrets, private client content, or assets without permission.
