---
name: safe-push-deploy
description: Push a finished branch to a main branch that auto-deploys a live site, with checks before and after. Use only after the user explicitly says to push or deploy; covers fast-forward merge, secret and author checks, tests, push, waiting for the deploy and verifying the live site.
example-prompt: push
---

# Safe push and deploy

Only start when the user has approved this push in this conversation. Approval covers this push only.

## Before the push
1. `git fetch`; confirm the branch fast-forwards from `origin/main` (`git merge-base --is-ancestor origin/main <branch>`). Never force-push.
2. List the changed files (`git diff --name-only origin/main..<branch>`). Stop if any secret or private path appears (`.env*` except examples, backups, upload folders, keys).
3. Check every new commit's author and committer email is the approved one (for example a GitHub noreply address).
4. Run the full test suite with its local services up. Do not push on a failure.
5. `git checkout main && git merge --ff-only <branch>`; push only the main branch by name (`git push origin main`), never tags or `--all`.

## After the push
6. Poll the deploy service's status API (status and createdAt only) every 15-20 s until SUCCESS or FAILED; read the token from the secret store without printing it.
7. Verify the live site: key pages return 200, the changed asset or tag is really served (curl and grep), and one real browser check of the changed feature with an empty console.
8. On failure: report the status and the log summary, do not push again blindly.

## Report to the user
Commit range, test count, deploy status, what was verified live, and what was not tested (other browsers, real devices, caches such as link previews).
