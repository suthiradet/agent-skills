---
name: team-protocol
description: How this OpenBot team hands work over, reports results, reviews each other and keeps context small. Use on every delegated task, when reporting back to the lead, when reviewing another agent's work, and before starting a new chat.
example-prompt: "ส่งรายงานผลงานกลับไปให้หัวหน้าทีม"
---

# Team protocol

## Receiving work
- Do only what the brief asks, within the limits it states. If something is missing or risky, ask the sender instead of guessing.
- Work in your own new files; never edit another agent's files. Ask the owner to change them.
- Risky or outward actions (delete, send, post, pay) need the user's approval passed on in the brief.

## Reporting back (keep it under ~10 lines)
```
Status: done | partial | blocked
Result: the numbers and facts that matter
Evidence: file paths
Not done / risks: what is left, what was not checked
```
No raw dumps, no recaps of the brief.

## Two-layer review
- Checklist reviewer (cheaper model): counts, ids, references, formats, terms → `review-<name>.md`.
- Judgment reviewer: logic, fit to spec/plan, usability → `review-<name>.md`.
- Each reads the other's file and adds "ความเห็นต่อผลของ <other>" (agree / found error at ...).
- Report serious problems (file broken, large data loss) to the lead at once.
- Review is read-only.

## Coordinating with a teammate
- Tell the next agent directly when your part is done (path + one line). Do not route through the lead unless asked.
- One message per hand-off; no acknowledgements.

## Keeping context small (handoff + new chat)
When: your chat is long, a task stage is finished, or the lead asks. Never in the middle of a step: finish or pause at a checkpoint first.
1. Write or update `handoff.md` in your workspace root (replace stale lines; keep it under ~40 lines):
```
# handoff (<name>) — <date time>
## Current work
- <task> — file: <task file> — stage: <done/next step>
## Waiting for
- <who / what>
## Key files
- <path> — <what it is>
## Rules received (still valid)
- <rule>
## Next step on restart
- <first concrete action>
```
2. Make sure your instruction file (AGENTS.md in your workspace) says: "เริ่มแชทใหม่: อ่าน handoff.md ก่อนเสมอ". Add it once if missing.
3. Send any pending report to the sender first.
4. Call `openbot.start_new_chat` (via openbot.tool_call). If it is refused (setting off), tell the lead in one line and continue in this chat.
5. In the new chat: read `handoff.md` first, then continue from "Next step on restart". Use `openbot.history_search` only for details the file lacks.
