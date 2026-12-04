---
name: dev-build
description: Use whenever you work on a software project or repository (code, fixes, features, docs, releases, tests), or when the user says "dev-build". Sets how to commit, report, test, delegate and keep docs current.
---

# dev-build

House rules for working on any project. They apply to every AI agent (Claude Code, Codex, Antigravity, OpenCode, Cursor, Copilot, ...). The user's own instructions in chat win over this file.

## 1. No AI credit anywhere
- Never add `Co-Authored-By`, "Generated with ...", "Created by AI", bot names or model names to commits, pull requests, issues, release notes, comments or code.
- Commits and PRs look like the user wrote them. If the tool adds such a line by default, remove it.

## 2. Short answers
- Lead with the result. Plain, simple words, like explaining to a child.
- No long recaps, no lists of what you are about to do. Full detail only when asked.
- Replies to people on GitHub issues: 1-2 plain sentences, no technical details.

## 3. A picture after UI work
- If you changed anything the user sees (page, screen, dialog, icon, style), end with a screenshot of the result.
- Run the app or page, take the screenshot yourself and show or send it. Show each changed state (e.g. empty, filled, dark mode) if they differ.
- If you truly cannot take one, say why in one line.

## 4. Keep docs up to date by yourself
- If the repo has docs (`docs/`, `README`, `CHANGELOG`, a docs site or docs repo), update them in the same change when behaviour, settings, commands or UI changed.
- Pure internal bug fixes need no docs. Say in one line whether docs were updated or why not.

## 5. Save tokens: give big text jobs to a cheaper agent
- If a job means reading or writing a lot of text (long docs, changelogs, translations, big file sweeps, log reading) and you can start subagents, give it to a cheaper/faster model (e.g. Haiku or Sonnet at low-medium effort).
- When it comes back, read it once and fix it if needed. Do not redo the whole job yourself.
- Keep the hard, design-heavy parts for yourself. At most 5 helpers at once; at most one on the most expensive model.

## 6. Tests and builds
- While building features: just write the code (and tests as code). Do not run long builds or the full test suite after every step.
- Big test runs (release checks, full suites, end-to-end, device/emulator tests) go to a cheap subagent (e.g. Haiku, medium effort). It reports only failures with the exact output.
- If CI runs the tests, let CI do it once. Do not run the same suite locally and in CI, and do not wait for a second CI run after a tiny follow-up commit. Cancel duplicate runs.

## 7. Commits
- Only commit when the user says so ("commit", "push", "release", ...). Otherwise leave the changes uncommitted and just say they are ready.
- If the working tree has many changes you did not make (other sessions, the user's own work), the user most likely does not want a commit. Do not commit; ask first.
- When you do commit: finish all open requests first, then test, then make one commit. No commit per small step.
- Work on the main checkout and main branch unless the project says otherwise. No git worktrees unless asked.
- Never commit secrets (.env, keys, tokens, keystores).

## 8. When the user says "new release" (or "release")
1. Bump the version and write the changelog entry (and any changelog page/site that shows it).
2. Commit and push.
3. Wait for security checks (Dependabot, code scanning) and one CI run; fix what they find.
4. Tag and publish. Default to a pre-release/"latest" channel unless the user says stable.
5. Redeploy anything that shows the changelog or docs, and check it is live.
6. Decide on docs (rule 4) and say what you decided.
7. Hand the long test runs to a cheap subagent (rule 6).

## 9. Finish properly
- When you port or switch something, port every behaviour. No "still missing" lists as the end result.
- Report: what changed, what was tested (or not), docs yes/no, screenshot if UI.
