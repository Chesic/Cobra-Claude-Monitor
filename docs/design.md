# Token tracking: design

Status: the goals come from the owner's requirements. The parts marked *proposed* are
Claude's suggestions and can still change.

## Goal

Show how many tokens Claude Code uses on the owner's PC: actual counts, not a percentage of
the plan limit. The app runs on a home server and must support more than one Claude account.
Cloud agents are out of scope for now, but adding them later should not need a redesign.

## How it fits together (proposed)

```
PC                                          Home server (its own VM)
Claude Code writes transcripts
        |
Claude Code hook starts the reporter  --->  intake (add-only key)
        reads new lines, keeps numbers             |
                                             SQLite database
                                                   |
                                             dashboard (after the mockup, behind a login)
```

- **Reporter:** a small script started by Claude Code hooks. It runs while Claude is working
  or when a task finishes, and nothing stays running in between.
- **Intake:** accepts only known fields, with size and rate limits. Each PC gets its own key,
  which can add data but not read it and can be revoked.
- **Language:** Node.js for the reporter, the server and the site, with SQLite for storage.
  One language to learn and no separate database server to run.

## Approaches considered

| Approach | For | Against |
| --- | --- | --- |
| Hook plus transcript files (proposed) | Includes past sessions, catches up after the server was off, has project and session names | The transcript format isn't documented as stable, so an update could break it |
| Claude Code's OpenTelemetry export | Documented by Anthropic | No past sessions, and anything sent while the server is off may be lost |
| Fork [claude-monitor](https://github.com/AbdulRauf-1/claude-monitor) (MIT) | Already works in a similar way | Built around the share of plan limits across laptops, which isn't the main goal here |

## What Claude Code records

Checked on 2027-01-01 by running Claude Code 2.1.358 on Linux against a fake local API.
**Not yet checked:** Windows, the desktop app, VS Code, and sessions driven through Remote Control.

- Transcripts are in `~/.claude/projects/<project>/<session>.jsonl`. On Windows, `~` is
  `%USERPROFILE%`. `CLAUDE_CONFIG_DIR` can move them.
- Subagents have their own files in `<session>/subagents/agent-<id>.jsonl`. Their lines carry
  the parent `sessionId` and an `agentId`. Missing these files means missing their tokens.
- Token counts are on lines with `"type": "assistant"`, in `message.usage`: `input_tokens`,
  `output_tokens`, `cache_read_input_tokens`, and `cache_creation` split into
  `ephemeral_5m_input_tokens` and `ephemeral_1h_input_tokens`.
- **One response can span several lines that repeat the same usage.** Count each `message.id`
  once, or totals come out too high.
- `usage.speed` and `usage.inference_geo` affect price.
- A name set by the user appears on `"type": "custom-title"` lines.
- A `"type": "cost-state"` line holds Claude Code's own cost total. It matched a calculation
  from the list prices exactly in this test, so it is a good check on ours.
- Other lines hold prompts, replies and tool output. The reporter must never send them.
- Claude Code deletes terminal transcripts after 30 days by default, so history has to be
  copied to the server before then.

Hooks (see the [hooks docs](https://code.claude.com/docs/en/hooks)):

- `Stop`, `SubagentStop`, `SessionStart` and `SessionEnd` all fired in the test.
- The transcript can lag behind the hook, so wait briefly or catch up on the next run.
- `SessionEnd` hooks share a 1.5 second budget, so slow work can't happen there.
- A hook that exits with code 2 on `Stop` keeps Claude running. The reporter must always exit 0.

## Cost

Dollar amounts are what the same tokens would cost at
[Claude's API list prices](https://platform.claude.com/docs/en/about-claude/pricing), not the
subscription bill. Show cached tokens on their own lines, because they are priced differently.
Show "unknown" for a model with no listed price instead of guessing.

## Order of work

1. Server: database, intake, keys, and a command that prints totals.
2. Reporter: read transcripts, send new counts, install and remove its hooks.
3. Check totals against `/usage` in the terminal, the desktop app, VS Code and a Remote
   Control session.
4. Dashboard, once the mockup is agreed: tokens on the left, agents on the right, a thin plan
   limit bar at the bottom, and a details page for input, output and cost.
5. Live agents, run history and dashboard alerts, then phone notifications.
6. Security check before inviting other people to use it.
