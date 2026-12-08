**Tags:** #AI
**Date:** 12-04-2026


A MD file that tells claude how to do something once and claude applies that knowledge automatically whenever its relevant


(e.g)
`.claude>skills>pr-review>SKILL.md)`
```
---
name: pr-review
description: Reviews pull requests for code quality. Use when reviewing PRs or checking code changes
---

When reviewing code check for:

## Code Quality
1. readability - variables, functions, and classes should have descriptive names
2. consistent patterns - follow exitsting.......
   
## Other things
blah blah blah
```


agent skills are folders of instructions, scripts, and resources, that agents can discover and use to do things more accurately and efficiently

the desc is how claude decides whether to use the skill. when you ask claude, it will make your request against available descriptions. it reads the requires and compares it all available skill descriptions and activates the ones that match

