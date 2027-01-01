# Cobra-Monitor: project brief

This brief explains what is being built, why, and what has already been decided, so a Claude
Code session can start without asking the owner to explain it again. Items marked
**Proposed** are Claude's suggestions that the owner hasn't confirmed.

## In short

Cobra-Monitor is a self-hosted website that shows how many tokens the owner's Claude Code
sessions use, and what their agents are doing. The app is called Cobra-Monitor, and the
GitHub repo is Cobra-Claude-Monitor.

**The most important feature is a token usage tracker with actual token counts.** It is not a
display of how much of the plan limit has been used. That is a small extra.

## Why it exists

1. It is a tool the owner will use every day.
2. It is open source (MIT) and free, so others can run it too.
3. It is a portfolio piece. The owner cares less about the code itself and more about showing
   how AI agents and skills were used to build it, so the build log matters as much as the features.

The closest reference is the "Columbia" dashboard, which isn't open source. Use it for ideas only.

## First version

**Tracks:** Claude Code running on the owner's Windows PC, in the desktop app, terminal and VS Code.
Sessions on that PC that are driven through Remote Control should count too, which still needs testing.

**Runs on:** the owner's home Proxmox server, directly in its own virtual machine. It is reached over
the home network, with nothing public.

**Home screen:**

- **Left:** token usage. A large total with the session count, a breakdown by model with each
  one's share and estimated cost, and a line chart of daily tokens over 30 days. Project and
  account are other ways to split it.
- **Right:** agents and what they are doing.
- **Bottom:** a thin bar with plan limits.

**Token details page:** input and output tokens, and what they would have cost in USD at Claude's
API list prices. Cached tokens get their own lines because they are priced differently. These are
estimates, not the subscription bill.

**Efficiency:** leads with what uses the most tokens, ranked by session, model and project.

**Run history:** one record per agent run, with project, session name, model, start and end time,
tokens, steps and result. The app summarizes these automatically without using any tokens.

**Alerts:** an agent needs an answer, an agent is stuck or failed, the limit is running low, or an
agent finished. Each can be switched off. They appear on the dashboard first.

**Accounts:** one today, but it must support several, all belonging to the owner.

## Rules that don't change

- Watch and alert only. The site never controls agents and never switches accounts to get around limits.
- Save numbers, status, current step, and project and session names. Never save prompts, replies,
  code, file contents or Claude logins.
- The dashboard is behind a login. Each PC has its own key that can add data but not read it, and
  that can be replaced.
- The intake accepts only expected data, with size and rate limits, and never runs commands.
- Keep totals forever. Delete detailed steps after 90 days.
- The part that runs on the PC works only while Claude is working or when a task finishes. It is
  not an always-on service.

## Later, or not at all

| Later | Not planned |
| --- | --- |
| Cloud agent tracking (keep the design open to it) | Server or homelab stats |
| Phone notifications through ntfy | Controlling agents from the site |
| A Claude skill that audits the run history on request | AI tools other than Claude |
| A bedroom display mode, if the owner still wants it | Grafana, or a fork of another project |
| A Docker version for other people | |
| Viewing away from home, through the owner's own VPN | |

## Look and feel

Mainly clean and minimal, with some of the feel of a dark control room. The owner is researching
themes and wants design skills used. **Agree on a mockup with the owner before building the dashboard.**

## Technical direction

- **Proposed:** Node.js for everything, SQLite for storage, and a small reporter started by Claude
  Code hooks that reads token counts from Claude Code's own session files.
- `docs/design.md` has the reasons, the alternatives, and what was learned by testing what Claude
  Code records. Read it before writing the reporter, because there is an easy way to count tokens twice.

## Known limits

- Regular Claude chat, Duet and Cowork don't provide token counts. They only show up inside the overall
  plan percentage.
- Claude reports plan limits as percentages, never as a number of tokens left.
- Reading plan limits from the desktop app and VS Code hasn't been tested. Token tracking doesn't
  depend on it.

## Working with the owner

- Claude writes the code and the owner reviews it. Keep changes small and explain them in plain
  language, so the owner can talk through the project in an interview.
- Say what was tested and what wasn't.
- Ask before changing anything in this brief. Small technical choices are Claude's to make, as long
  as they are explained.
- End every session with an entry in `docs/build-log.md`. The owner's planning project reads it there.

## Where things stand (2027-01-01)

No app code exists yet. Next is step 1 in `docs/design.md`: the server, with its database, intake,
keys and a command that prints totals. For anything newer, trust the build log over this section.
