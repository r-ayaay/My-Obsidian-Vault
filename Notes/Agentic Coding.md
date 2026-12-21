---

---
**Tags:** #AI
**Date:** 12-18-2026

---

"Agentic" describes a loop, not a model. It means a system is operating by repeatedly observing → deciding its own next action → acting (via tools) → observing the result, and continuing that cycle on its own until the goal is met — instead of a human prompting it once per step.

**Agentic engineering** is ==a disciplined software development practice where AI agents plan, write, test, and iterate on scoped tasks while human engineers own the architecture, specs, verification, and final approval==

**Concrete software example**, 

- _Non-agentic (plain LLM call):_ You ask "write a function to validate an email address." It returns code. Done. It never runs it, never checks if it's correct, never knows if you used it.
- _Agentic:_ You ask "fix the bug where email validation rejects valid addresses." The system: reads the relevant file, forms a hypothesis, edits the code, _runs the test suite itself_, sees a test still fails, reads the failure output, revises its edit, reruns tests, sees them pass, stops. Every one of those steps — read, hypothesize, edit, run, observe, revise — happened without you re-prompting in between. That whole chain is "agentic."

## Analogy
- **Non-agentic = a vending machine.** Press a button (prompt), it dispenses one item (response), transaction over. It doesn't know or care what happens after.
- **Agentic = hiring a contractor to renovate a kitchen.** You don't hand them a script of individual steps — you say "renovate the kitchen by Friday." They look at the current state, decide what to do first, do it, check the result, hit a problem, adjust the plan, keep going — without you issuing each instruction. They stop when the kitchen actually matches what you asked for, not after a fixed number of steps.

## "Agentic" in IDEs
When a tool like Cursor, Copilot, or Windsurf has an "Agent mode," that label exists specifically to distinguish it from older autocomplete/chat modes (non-agentic: suggest a completion or answer a question, then stop). Agent mode is the loop made concrete — it reads your files, decides what to edit, makes the edit, runs the build/tests, reads the error output, and edits again, automating the manual copy-paste-error-back-into-chat relay a human used to do by hand.

## Agentic vs. Vibe Coding — two different axes
It's tempting to treat "agentic" and "[[Vibe Coding]]" as opposite ends of one spectrum, but they're actually answering different questions:

- **Agentic vs. non-agentic** = *how* the work executes — an autonomous loop with tools, vs. a single prompt-response.
- **Governed vs. ungoverned** = *what* defines correctness going in — a spec/contract the output gets checked against, vs. nothing.
- **Reviewed vs. vibed** = *how much scrutiny* the output gets coming out — read and understood, vs. accepted because "it ran."

Vibe coding is specifically *ungoverned + unreviewed*. It doesn't require agentic execution — you can vibe code with a single non-agentic prompt just as easily as with a fully autonomous agent. What changes with agentic execution is the blast radius: strip the spec and the review out of an agentic loop and you haven't invented something new, you've just made vibe coding faster and wider in scope, since the agent now touches more of the codebase per human glance. [[(SDD)  Spec Driven Development|Spec-driven development]] is what re-introduces the "governed" half, giving an autonomous loop something concrete to check its own output against instead of just "looks right."

## "The future of software is agentic" — what that actually shifts
It doesn't mean humans stop being involved — it means the human's unit of work moves from *writing instructions* to *exercising judgment*. Previously, your skill was expressed in *how* you wrote the implementation (the function body, the exact line of validation logic). In an agentic workflow, your skill is expressed in defining *what* correct looks like (the goal, constraints, acceptance criteria) and in judging whether what came back actually satisfies that — catching "this runs but it's wrong for our case" or "this edge case isn't handled," things the agent can't know without context outside the code. That's exactly why the spec becomes more important as things get more agentic: it's the artifact through which that higher-level judgment gets exercised, since you're no longer reading every line of implementation to form an opinion.

## Related
[[Vibe Coding]]
[[(SDD)  Spec Driven Development]]