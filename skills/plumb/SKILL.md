---
name: plumb
description: Put a rule where the agent reads it at the moment it applies, and fix every old line that says otherwise. Use for "/plumb", "I already told you", "you asked again", "make this stick", or the first time you give a rule you want followed every time.
---

# Plumb

An agent forgets a rule when the rule lives somewhere the agent does not read before it acts.
This skill puts the rule in those places and fixes the files that still say the old thing.

## 1. State the rule
Write it as one sentence the agent can follow, and name the moment it applies.
Example: "Use pnpm, not npm, whenever you install or run packages."

## 2. Find every mention
Search memory, instruction files, skills, docs and scripts for the topic:

```bash
grep -rni "npm" AGENTS.md CLAUDE.md README.md docs/ .claude/ .agents/ ~/.claude/ 2>/dev/null
```

List what you found: where the rule already lives, and every line that still says the old thing.

## 3. Fix and wire it in
- Fix each old line so no file teaches the wrong answer.
- Put the rule in the file read at that moment: the repo's `AGENTS.md` or `CLAUDE.md`, or the step of the
  skill that does the task. If the rule already lives somewhere, add a one-line pointer, not a second copy.
- If a script can catch the mistake (a lint, a test, a hook), suggest it. Ask before turning a hook on.

Make the smallest edit in each file.

## 4. Check
Grep each edited file and confirm the new line is there. Then show a short table: file, what changed.
