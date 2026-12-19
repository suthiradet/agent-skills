# Agent skills

Skills for AI coding agents (Claude Code, OpenBot and any tool that reads `SKILL.md`). They cut token use and keep work quality up: short answers, small changes, clear handoffs, and reviews backed by evidence.

## Skills

| Skill | What it does | Why it saves tokens or improves work |
|---|---|---|
| [caveman](skills/caveman/SKILL.md) | Terse voice: answer first, no filler, every technical fact kept | Shorter replies in every turn |
| [ponytail](skills/ponytail/SKILL.md) | Say and build only what is needed (levels: lite, full, ultra) | Shorter messages, plans and diffs; no extra features |
| [team-protocol](skills/team-protocol/SKILL.md) | How a team of agents hands work over, reports, reviews and keeps context small | Fewer back-and-forth messages; fresh chats instead of huge contexts |
| [web-animation-evidence](skills/web-animation-evidence/SKILL.md) | Each animation round ships fixed frames, crops, a contact sheet, a clip and frame times | Fewer review rounds; problems are seen, not argued |
| [web-ui-evidence-review](skills/web-ui-evidence-review/SKILL.md) | UI review with measured contrast, fallbacks, forms, scroll A/B and regressions | Findings with proof and severity; no false alarms |
| [safe-push-deploy](skills/safe-push-deploy/SKILL.md) | Push to an auto-deploying main branch with checks before and after | No secret leaks, no broken deploys, verified live result |

### Data checks

| Skill | What it does |
|---|---|
| [deep-data-review](skills/deep-data-review/SKILL.md) | Judgment review of a generated Excel/CSV file against its sources, catching silent errors |
| [source-crosscheck](skills/source-crosscheck/SKILL.md) | Compare a converted dataset with its original files and report mismatches by type |
| [thai-pdf-extract](skills/thai-pdf-extract/SKILL.md) | Extract text and tables from Thai PDFs on macOS without OCR, fixing broken Thai text |

They save tokens by catching bad data once, before anyone builds on it.

### Adapted from obra/superpowers

| Skill | What it does |
|---|---|
| [brainstorming](skills/superpowers/brainstorming/SKILL.md) | Turn an idea into an agreed design before building |
| [writing-plans](skills/superpowers/writing-plans/SKILL.md) | Write a step-by-step plan from a spec before touching code |
| [test-driven-development](skills/superpowers/test-driven-development/SKILL.md) | Write the failing test first, then the code |
| [systematic-debugging](skills/superpowers/systematic-debugging/SKILL.md) | Find the root cause before proposing a fix |
| [requesting-code-review](skills/superpowers/requesting-code-review/SKILL.md) | Ask for a review that checks the work against the requirements |
| [receiving-code-review](skills/superpowers/receiving-code-review/SKILL.md) | Verify review feedback before acting on it |
| [verification-before-completion](skills/superpowers/verification-before-completion/SKILL.md) | Run the checks and read the output before saying "done" |

They save tokens by cutting wrong turns: plan first, fix the real cause, prove it works.

## Install

Copy a skill folder into your agent's skills folder, for example:

```bash
cp -R skills/ponytail ~/.claude/skills/
cp -R skills/superpowers/systematic-debugging ~/.claude/skills/
```

## Credits

- `caveman` is based on the idea of [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman), rewritten.
- `skills/superpowers/` is adapted from [obra/superpowers](https://github.com/obra/superpowers) (MIT, Copyright (c) 2025 Jesse Vincent). Each folder keeps its original LICENSE.

## License

MIT, see [LICENSE](LICENSE). Skills under `skills/superpowers/` keep their own MIT license.
