# tier-guard

## Install

```
/plugin install tier-guard --marketplace steven0224-glitch/chan-mods
```

Older CLIs: `claude plugin marketplace add steven0224-glitch/chan-mods` then `claude plugin install tier-guard@chan-mods`.

Checks which model each subagent runs on against a three-tier rule and warns when it doesn't match. I wrote it for my `CLAUDE.md §2`:

| subagent | expected family |
|---|---|
| `deep-reasoner` | opus |
| `default-worker` | sonnet |
| `task-worker` | haiku (effort `medium`, never `low`) |
| built-in `Explore` | not fable/opus; cheap exploration goes to `task-worker` |

What it does:

- Every spawn logs a dim line `type → model`, with `⚠ …` when the tier is wrong.
- Running task-worker on effort `low` shows a toast once per agent.
- Switching model or effort mid-session in the main loop shows the toast `세션 중간 전환 감지: …`. A mid-session switch re-bills the whole prompt-cache prefix, so do it at session start or right after `/compact`. Tracking resets on compact, `/clear`, resume and fork. An effort-only change on Opus/Sonnet 5.5 shows no toast, because effortless switches effort per prompt there and an effort change keeps those models' cache (effortless's measurement). Model switches and Fable effort switches still show one.
- `/tier` lists the session's spawns, warnings and whether enforce is on.

## Config

| option | default | meaning |
|---|---|---|
| `enforce` | `false` | `true`: run `Explore` on haiku (non-fork spawns) and raise a `task-worker` request's effort from `low` to `medium`. `false`: warn only |

```json
"pluginConfigs": { "tier-guard@chan-mods": { "options": { "enforce": true } } }
```

Edit `hooks/rules.ts` to change the expected tiers.
