# Cobra-Monitor: instructions for Claude Code

Read these before planning or writing code:

1. `docs/project-brief.md`: what is being built, why, and what is already decided
2. `docs/design.md`: how token tracking should work
3. The newest entry in `docs/build-log.md`: where the last session stopped

## How we work

- Claude builds and the owner reviews. Keep each change small, and explain it in plain
  language that the owner could repeat in an interview.
- Work on a branch and open a pull request. Don't push to `main`.
- Write a failing test before the code it covers.
- One session changes a given part of the code at a time.
- Don't design the dashboard until the owner has agreed on a mockup.

## Rules that must hold

- Never store or send prompts, replies, code, file contents, full folder paths, email
  addresses or Claude logins. Numbers, model, project folder name and session name are fine.
- The app watches and alerts. It never controls agents or switches Claude accounts.
- Nothing is reachable from the public internet in the first version.
- Never commit keys, databases, real transcripts, home network details or personal details.

## At the end of every session

Add an entry to the top of `docs/build-log.md`, using the template there, and commit it
with the work. It is both the handoff to the next session and the portfolio record of how
the app was built, so include mistakes and how they were fixed.
