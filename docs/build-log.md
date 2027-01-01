# Build log

How AI agents and skills were used to build Cobra-Monitor. Newest entry first.

Template:

```
## YYYY-MM-DD: short title
- Asked for:
- Agents and skills used:
- Done:
- Decisions and why:
- Went wrong, and the fix:
- Next step:
```

## 2027-01-01: Project brief

- **Asked for:** one document that tells Claude Code what is being built, so the owner doesn't
  have to explain it again.
- **Agents and skills used:** one Claude thread in a claude.ai project, with no extra skills.
- **Done:** wrote `docs/project-brief.md` from the requirements interview, and pointed `CLAUDE.md`
  to it so every session reads it first.
- **Decisions and why:** the brief marks Claude's unconfirmed suggestions as proposed, so they
  aren't mistaken for the owner's decisions.
- **Went wrong, and the fix:** the first handoff covered token tracking but left out most of the
  wider product decisions. The brief fills that gap.
- **Next step:** build step 1 in `docs/design.md`, the server.

## 2027-01-01: Research and handoff

- **Asked for:** start the local token tracker, then hand the coding over to Claude Code
  sessions on the owner's PC.
- **Agents and skills used:** one Claude thread in a claude.ai project. The brainstorming skill
  shaped the design, and the test-driven development skill was started.
- **Done:** read the requirements and the claude-monitor project, ran Claude Code against a fake
  local API to see what it records, and wrote the design and project instructions. No app code
  has been written.
- **Decisions and why:** read transcript files instead of OpenTelemetry (proposed), because they
  include past sessions and survive the server being off.
- **Went wrong, and the fix:** the docs didn't show the exact transcript format. Running a real
  session against a fake API showed it, including the repeated lines that would inflate totals.
- **Next step:** review `docs/design.md`, then build step 1, the server.
