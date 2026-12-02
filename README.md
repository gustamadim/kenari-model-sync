# kenari-model-sync

Keep the `custom-kenari-id` provider in OpenClaw aligned with the live
[kenari.id](https://kenari.id) catalog: add models that entered the plan, remove
models that left it, refresh capability and price fields, and repair agent model
references.

## Files

| File | Purpose |
|---|---|
| `kenari-model-sync` | Main tool (Python 3, no third-party deps) |
| `kenari-full-refresh` | Wrapper for a full refresh that **requires** an explicit plan |
| `SKILL.md` | Operator/agent instructions, including the rules learned from failures |

## Plan is not optional

An account's plan can change without the config changing. The tool's internal
default (`Kreator`) is legacy and must not be relied on. Check the active plan
first (MCP tool `kenari_quota`, or the kenari dashboard), then pass it:

```bash
KENARI_PLAN=Indie ./kenari-full-refresh --dry-run
KENARI_PLAN=Indie ./kenari-full-refresh
```

`kenari-full-refresh` refuses to run without `KENARI_PLAN`. Direct runs of
`kenari-model-sync` should also pass `--plan <name>` every time.

## Usage

```bash
# Incremental, 4x daily from the change feed (writes only on real changes)
./kenari-model-sync changes --plan Indie

# Full reconcile (weekly), with removals and agent-ref repair
./kenari-model-sync full --force --plan Indie

# Coverage summary, no writes
./kenari-model-sync status --plan Indie --json

# Validate without writing
./kenari-model-sync full --plan Indie --dry-run
```

Flags: `--plan NAME`, `--dry-run`, `--json`, `--force`.

Output contract for automations: no changes → `NO_REPLY`; changes →
`Kenari.id model sync: N change(s) applied` plus one line per change; error →
`ERROR: ...` on stderr with a non-zero exit.

## Safety rules encoded in the tool

- **Never prune combo/router aliases** (`NEVER_PRUNE`, e.g. `kenari-free`). They
  never appear in `GET /v1/models` because they are not concrete upstream
  models; absence is normal, not retirement.
- **Refuse more than 25% removals** without `--force` (protects against a bad
  fetch deleting the catalog).
- **Cheaper moves only for the global default**, and only when the candidate
  context window is not smaller (`--force` relaxes).
- **Validate before writing**: schema check via `openclaw config patch --dry-run`.
- **Backups** are written next to the config before each mutation.

## Endpoints

| Purpose | Endpoint |
|---|---|
| Live catalog | `GET https://kenari.id/v1/models` |
| Change feed | `GET https://kenari.id/v1/models/changes?since=<ts>&limit=200` |
| Plans | `GET https://kenari.id/api/plans` |
| USD/IDR rate | `GET https://kenari.id/api/public/pricing` |

All public. The API key is read from `KENARI_API_KEY` or
`~/.openclaw/kenari-mcp.env`; neither is part of this repository.

## Cron examples

```bash
openclaw cron add --name kenari-model-sync-changes \
  --cron "0 7,12,17,22 * * *" --tz Asia/Jakarta \
  --session current --tools exec --timeout-seconds 900 \
  --message '/usr/bin/python3 /home/<user>/.openclaw/workspace/tools/kenari-model-sync changes --plan Indie'
```

Use `--plan Indie` (or whatever `kenari_quota` reports) in every job.

## License

Private operator tooling. No warranty.
