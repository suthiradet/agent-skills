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

## Install

Copy a skill folder into your agent's skills folder, for example:

```bash
cp -R skills/ponytail ~/.claude/skills/
```

## Credits

- `caveman` is based on the idea of [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman), rewritten.

## License

MIT, see [LICENSE](LICENSE).
