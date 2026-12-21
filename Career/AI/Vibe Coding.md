---

---
**Tags:** #development #AI #development-approach
**Date:** 12-04-2026

"Vibe coding" (Karpathy's term) is defined by the human's posture: loose prompting, accepting output without reading or understanding it, judging correctness by "it ran / it looks right." The main idea of this concept is the _lack of scrutiny_

## What is Vibe Coding
Vibe coding is a software development practice where you describe what you want in plain language and let AI generate, refine, and debug the code for you.

The defining (and most controversial) trait is that vibe coding may involve accepting AI-generated code **without thorough review of the output** — instead of reading the diff line by line, you rely on whether the result *behaves* correctly and use follow-up prompts to steer changes.

**The tradeoff:**
- **Pro:** far more efficient — you move at the speed of a conversation instead of the speed of typing syntax.
- **Con:** real worry about code quality, security, and skill atrophy when you lean on AI too heavily without ever reading what it wrote.

---

## Vibe Coding — Characteristics
- **Expressing what you want in natural language** — the prompt *is* the interface. You never touch syntax directly; the AI handles translating intent into code.
- **Iterate until reaching desired result** — the loop isn't "read the diff, then adjust"; it's "observe the behavior, then re-prompt." The feedback signal is "does this feel/look right," not "do I understand every line."
- **Karpathy, who coined the term, described it as "fully giving into the vibes"** — Andrej Karpathy introduced the term in a February 2025 post, describing a mode of working where you stop reading the code the AI produces and just keep prompting toward the outcome you want.
- **Pitched for tasks like experimental weekend projects** — the term was explicitly scoped to low-stakes, throwaway contexts, not production systems.
- **Rapid prototyping** — good for proving an idea works before investing in a "real" implementation.
- **Experimentation** — trying out an approach without committing to understanding it deeply yet.
- **Demos** — one-off builds meant to show something off, not to be maintained long-term.
- **No reviewing, no understanding** — this is the core risk. You don't build a mental model of the codebase, so you can't reason about it later, debug it confidently, or catch subtle bugs/security issues the AI introduced.
- **Prompt → generate response → iterate** — the literal three-step loop that repeats until the output looks/works right.

## Agentic Coding — Characteristics
This is the more structured, higher-stakes counterpart to vibe coding — AI as a disciplined collaborator rather than a vibes-only code generator.

- **AI works hand in hand with the developer** — not a replacement for judgment, a tool that extends it.
- **Used as a tool** — the developer stays in the driver's seat, directing the AI rather than just accepting whatever it produces.
- **Understand existing codebase** — before changing anything, the agent (or developer) builds context on how the system currently works.
- **Run tests** — changes are validated against an actual test suite, not just visual/behavioral inspection.
- **Implement pattern** — new code follows the conventions already established in the codebase instead of introducing its own style.
- **Update docs** — documentation is kept in sync with the change, not left stale.
- **More involvement** — the developer is actively reviewing, directing, and correcting throughout, not just at the start and end.
- **Understand → plan → execute → test → validate** — the full agentic loop. Each step is deliberate, unlike vibe coding's single prompt-generate-iterate loop.
- **Sub-agents taking focused pieces of bigger tasks** — large tasks get decomposed into smaller, scoped pieces, each handled by a focused agent rather than one agent trying to hold the whole task in its head at once.
- **Focused context matters** — a sub-agent with a narrow, relevant context window produces more reliable results than one agent juggling the entire codebase's context at once.

## Context
Context is the information provided at runtime that the AI bases its answers/actions on.

- **The more powerful the agent, the more control it needs** — mistakes can go a lot further when an agent has more autonomy (e.g. file system access, ability to run commands, touch a database) compared to a vibe-coding session that just outputs a code snippet.
- **Agentic security becomes more important** — concerns shift toward testing, governance, observability, rollback, and guardrails, since an autonomous agent can take actions with real consequences, not just suggest text.
- **Different tasks require different levels of structure and autonomy** — the right amount of context, planning, validation, and autonomy depends entirely on what the task actually requires.
- So:
  - **Vibe coding is fine for:** quick fixes, testing, repetitive tasks like simple variable renames.
  - **An agentic loop is warranted for:** anything touching a database, implementing new features, or large refactors — situations where an unreviewed mistake is expensive to undo.

---

## Summary
Vibe coding and agentic coding sit on opposite ends of a spectrum of **how much you trust and review AI output.** Vibe coding optimizes for speed by skipping review entirely — great for prototypes, demos, and throwaway experiments, risky for anything that needs to be correct, secure, or maintained. Agentic coding optimizes for reliability by keeping a structured loop (understand → plan → execute → test → validate) with the developer staying involved — better suited for production code, database changes, and large refactors. The deciding factor isn't "which is better," it's "**how expensive is it if this goes wrong?**"

## Explain It Like I'm Five
Imagine you're baking a cake with a robot chef.

- **Vibe coding** is telling the robot "make me a chocolate cake" and then just eating whatever comes out — you never look in the oven, you just taste it and say "more sugar next time" if it's not sweet enough. Fast and fun, fine for a cake you're eating alone on a random Tuesday. Risky if you're baking for someone with a nut allergy, because you never checked what actually went in.
- **Agentic coding** is still having the robot chef bake it, but you're reading the recipe it's following, tasting the batter partway through, checking it against what you know makes a cake safe to eat, and double-checking the ingredient list before serving it to guests.

Both let the robot do the work. The difference is whether you ever actually looked at what it did.

## Bonus — For Readers Who Understand Code
A few extra angles worth internalizing once you can actually read a diff:

- **Treat vibe-coded output like a PR from a junior engineer you've never met.** It compiles and "looks" right is not the same bar as "I'd approve this." Unreviewed AI code can hallucinate APIs that don't exist, silently misuse a library, or introduce classic vulnerabilities (SQL injection from string-concatenated queries, missing input validation, secrets hardcoded instead of read from env).
- **A test suite is your cheapest guardrail against vibe-coding risk.** This is exactly where [[(TDD) Test Driven Development|Test-Driven Development]] pairs naturally with agentic coding: if the contract is already pinned down by tests, an AI agent (or you, half-trusting it) has a fast, objective way to tell "did this actually work" instead of relying on vibes.
- **Prompting is spec-writing.** The clearer and more precise your prompt — inputs, edge cases, constraints — the closer the output gets to something you could actually trust without a full read-through. Vague prompts produce code you *have* to review carefully, because the AI had to guess at the gaps.
- **Context window discipline scales directly with blast radius.** A sub-agent scoped to one file and one task is much safer to let run semi-autonomously than one agent with access to your whole repo, your shell, and your database credentials. Narrow the scope before you widen the autonomy.
- **Rollback and observability aren't optional once you're agentic.** If an agent can run commands or touch state (not just emit text), you want version control discipline, logs of what it actually did, and an easy way to revert — the same instincts you'd want for any teammate with write access to production.

## Vibe Coding vs. Agentic Coding — not actually opposite ends of one spectrum
The "Agentic Coding — Characteristics" and "Summary" sections above frame this as a single spectrum of trust/review, which holds as a rule of thumb — but worth being precise about: **agentic** describes *how* work executes (an autonomous observe→act→observe loop using tools, vs. a single prompt-response), while **vibe coding** describes *ungoverned + unreviewed* output regardless of how it was produced. You can vibe code with a single non-agentic prompt (old-school "paste this code, never read it"), and you can run a fully agentic loop with rigorous review and a spec it's checked against (the opposite of vibing). What strips the "agentic" safety net specifically is removing governance and review from the loop — at that point it isn't a new failure mode, it's vibe coding at agent speed, touching more of the codebase per human glance. See [[Agentic Coding]] for the full breakdown.

## Related
[[(TDD) Test Driven Development]]
[[Agentic Coding]]
