# Skills

Agent skills I use every day with Claude Code, Codex and other coding agents. Each one fixes one failure I kept hitting.

## Install

```bash
npx skills@latest add ravsau/skills
```

Or copy a skill folder from `skills/` into your agent's skills folder (for Claude Code, `~/.claude/skills/`).

## Skills

| Skill | Use it when |
|---|---|
| [`/plumb`](skills/plumb/SKILL.md) | Your agent asks something you already told it, or you give a rule you want followed every time |

## /plumb

**The problem.** You tell your agent "we use pnpm, not npm" and it says "Got it, saved." Three weeks later it runs `npm install`. The note was saved, but not in a file the agent reads before it acts, and your README still says `npm install`.

**The fix.** Run `/plumb I told you to use pnpm, not npm`. It finds every file that mentions the rule, fixes the old lines that still say the wrong thing, and adds one line where the agent looks first. Run it the first time you give a rule and the agent gets it right from the start.

## License

MIT
