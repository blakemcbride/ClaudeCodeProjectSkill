---
name: load-project
description: Alias for the resume-project skill. Use when the user types "/load-project <name>" or says "load project <name>" or "load the <name> project". The argument is the name of the work or a few words of it.
---

# load-project

This skill is an alias. It has no steps of its own.

Invoke the `resume-project` skill with the same argument the user gave and
follow it exactly, including its fresh-session check and its checks for an
exact match, a loose match and no match. If the Skill tool cannot load it,
read `~/.claude/skills/resume-project/SKILL.md` and follow that.

Do not copy steps from `resume-project` into this file; a second copy
drifts out of agreement with the first.
