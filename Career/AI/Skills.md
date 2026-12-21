**Tags:** #AI
**Date:** 12-04-2026

A **skill** is a markdown file that tells Claude how to do something once — Claude then applies that knowledge automatically whenever it's relevant, without being asked to load it.

Agent skills are folders of instructions, scripts, and resources that agents can discover and use to do things more accurately and efficiently.

Example — `.claude/skills/pr-review/SKILL.md`:
```
---
name: pr-review
description: Reviews pull requests for code quality. Use when reviewing PRs or checking code changes
disable-model-invocation: false
---

When reviewing code check for:

## Code Quality
1. readability - variables, functions, and classes should have descriptive names
2. consistent patterns - follow existing conventions in the codebase

## Other things
blah blah blah
```

`disable-model-invocation: true` is a frontmatter flag used in AI coding-agent skills (originating in Claude Code) that stops the model from automatically triggering a skill on its own, making it manual-only. *By default it is false*
## How Claude picks a skill
The `description` field is what Claude matches against. When you make a request, Claude compares it against every available skill's description and activates the ones that match.

## Where it lives
You can place skills depending on who needs them:

- **Personal skills** go in `~/.claude/skills` (or `C:/Users/username/.claude` on Windows) and follow you across all your projects — e.g. commit message style, documentation format, how you like code explained.
- **Project skills** go in `project-root/.claude/skills` — anyone who clones the repo gets them automatically. This is where team standards live: company brand guidelines, preferred fonts, colors used in web design.

## How this compares to other customization options
- **`CLAUDE.md`** files load at the start of every conversation.
- **Skills** load on demand when they match the request — only the name and description load up front, so they don't fill the context window until actually triggered.
- **Slash commands** require you to type them explicitly; skills don't — Claude applies them when it recognizes the situation.

## Use Cases
Skills work best for specialized knowledge that applies to specific, recurring tasks: code review standards, commit message formats, brand guidelines.

