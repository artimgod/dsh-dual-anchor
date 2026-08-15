# Anchored Warmup Replay (opencode + V4 Pro)

A DeepSeek Harness agent preset fusing two community presets:

- [xiaobright/dsh-anchored-standard](https://github.com/xiaobright/dsh-anchored-standard) — Minimal-aligned bootstrap, epoch-aware promotion, resident tool set, instruction-hint, Windows shell adaptation
- [0liveiraaa/myDshPresets](https://github.com/0liveiraaa/myDshPresets) (`warmupbetter-replay`) — replayed first warmup round for OpenCode

## Behavior

1. **Round 1 (warmup replay)** — the session's first request replays a pre-recorded
   Minimal warmup (long COT + reply from `replay.json`) instead of calling the
   real model. The request header carries ONLY the Minimal fixed system prompt
   and Minimal's exact two tools (`bash` + `str_replace_editor`). No provider
   I/O runs (saves one call on OpenCode Go), and the first-request anchor is
   identical on every run. Missing/invalid replay file → the same warmup runs
   through the real model (fail-soft).
2. **Round 2+ (anchored standard)** — the user's real input runs with the
   promoted catalog: the bootstrap pair + `dev_tool_search` / `skill_search` /
   `skill_load` + whatever the model unlocked via `dev_tool_search`. Auto-injected
   context (AGENTS.md digest, skill catalog) is suppressed on request #1 and
   replaced by a one-time instruction-file hint after promotion. After a
   compaction the session returns to the controlled phase (`bootstrapTools` +
   `compactionTools`) until a new promotion signal exists past the boundary.
3. **Windows** — the `bash` tool is Git Bash (`C:\Program Files\Git\bin\bash.exe`,
   configurable via `custom-bash.bashPath`); `pwsh` remains in the promoted
   catalog. On Linux/macOS `bash` is the persistent PTY shell, byte-identical
   to the official Minimal preset.

## Files and sources

| File | Source | Changes |
| --- | --- | --- |
| `agent.cordis.yml` | anchored-standard `preset/agent.cordis.yml` + myDshPresets warmup rows | warmup-replay row added FIRST; warmup `shellTools: [bash]` (bash exists on every platform here) |
| `warmup-replay.mjs` | myDshPresets `warmupbetter-replay/warmup-replay.mjs` | verbatim |
| `replay.json` | myDshPresets `warmupbetter-replay/replay.json` | verbatim |
| `tool-bootstrap.mjs` | anchored-standard | verbatim |
| `compaction-epoch.mjs` | anchored-standard | verbatim |
| `custom-bash.mjs` | anchored-standard | verbatim |
| `instruction-hint.mjs` | anchored-standard | verbatim |
| `dev-tool-search.mjs` | anchored-standard | verbatim |
| `skill-search.mjs` | anchored-standard | verbatim |
| `install-presets.ps1` | myDshPresets `install-presets.ps1` | single preset, name adjusted |

## Install

```powershell
.\install-presets.ps1            # installs into %USERPROFILE%\.dsh\.agent-presets\
.\install-presets.ps1 -Update    # backup + refresh an existing install
```

Restart dsh, create a **new** session, and select
**Anchored Warmup Replay (opencode + V4 Pro)**. Do not switch an active
session from a different preset.

## Verify

Export the session JSONL and inspect the first two `request/header` events:

- the first header's `tools` must be exactly `["bash", "str_replace_editor"]`;
- the first header's messages contain only the warmup user message and the
  minimal persona system prompt (no AGENTS.md digest, no skill catalog);
- the replayed round logs `assistant/chunk` + `assistant/message` normally
  with no provider I/O;
- from request #2 the header carries the resident set (bootstrap pair +
  discovery tools + unlocked names), and the instruction hint appears once.

## Compatibility

Tested by the sources against:

- DeepSeek Harness `0.1.0-rc.5`/`0.1.0-rc.6`, upstream commit `47f9438`
- Node.js 24, Windows native
- DeepSeek V4 Pro (official endpoint) — anchored-standard measured Project2
  V4.1b 98/99
- OpenCode Go (warmupbetter-replay is the recommended OpenCode preset upstream)

DeepSeek Harness is a developer preview and permits breaking changes. Both
source presets snapshot the Standard/Minimal composition; review upstream
changes before using with a newer release. This preset has the same trust
level as shell access — review the files before installation. No network
requests, no telemetry.

## License

MIT. `agent.cordis.yml` is derived from the DeepSeek Harness Standard preset
(via dsh-anchored-standard); the original DeepSeek copyright and MIT notice are
retained in `NOTICE` and `LICENSE.deepseek-harness`. Community contributions
are MIT, Copyright (c) 2026 xiaobright and 0liveiraaa. This is a community
project, not affiliated with or endorsed by DeepSeek.
