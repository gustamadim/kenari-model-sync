---
name: kenari-model-sync
version: 1.0.0
description: Sync the kenari.id model catalog into OpenClaw's custom-kenari-id provider and repair agent model references. 4x daily change feed, weekly full refresh. Replaces unavailable models and moves the global default to a cheaper or free model only when the context window is safe.
---

# Kenari Model Sync 🔄

Sync the kenari.id model catalog into an OpenClaw `custom-kenari-id` provider and keep every agent's model references healthy. The tool is OpenClaw-specific: it writes OpenClaw config and repairs OpenClaw agent refs.

## When to Use

- The configured model list and the live kenari.id catalog disagree
- An agent reports model_not_found / subscribers_only
- Scheduled maintenance: 4x daily change feed, weekly full refresh
- After a plan change or pricing update on kenari.id

## What It Maintains

1. **Provider models** `models.providers.custom-kenari-id.models`
   - Add new plan/free models from live `/api/plans` + `/v1/models`
   - Remove models retired upstream or left the plan
   - Refresh: contextWindow, maxTokens, reasoning, input modalities,
     compat.supportsTools, supportedReasoningEfforts, params.kenari_*, cost.*
   - Cost uses live USD/IDR rate from `/api/public/pricing`
   - Provenance `kenari_plan` = the account's active plan name, or "free"

2. **Agent model refs** `agents.defaults.model` + `agents.entries.<id>.model`
   - Replace unavailable primary/fallback refs with next-best tool-capable model
   - Move **global default only** to cheaper/free when context ≥ current (--force relaxes)
   - Specialist agents keep their role models; only fix broken refs
   - Prune stale `agents.defaults.models` overrides for removed models

## Swapping a retired model id

When the operator reports a model removed upstream and names its replacement:

1. Enumerate every occurrence before editing — walk `~/.openclaw/openclaw.json` and print each JSON path whose string contains the old id: `agents.defaults.model.primary`, `agents.defaults.utilityModel.fallbacks`, every `agents.entries.<id>.model.fallbacks`, plus the catalog entry.
2. Back up the whole config at mode 0600: `cp -p ~/.openclaw/openclaw.json ~/.openclaw/openclaw.json.pre-<model>-$(date +%Y%m%d-%H%M%S)`.
3. Replace the id in every reference path, not only the global default, because specialist fallbacks keep the retired id and fail at call time. Write a temp file in the same directory, `os.replace` it, and leave the stale catalog entry for `changes`/`full` to prune.
4. Prove the swap in three layers, because each catches a different failure. Config: `openclaw config validate`, `curl -sS -o /dev/null -w '%{http_code}' http://127.0.0.1:18789/readyz` returns 200, and `journalctl --user -u openclaw-gateway --since '5 minutes ago' | grep 'hot reload applied'` names the changed paths. Refs: collect every primary/fallback string in `agents` and subtract the live `/v1/models` ids, so a ref left pointing at a pruned id shows as non-empty. Runtime: spawn one collector subagent on a changed agent and confirm the spawn result's `resolvedModel` is the new id and the run returns a reply; validate/readyz alone never show that the model answers.

When the `openclaw` config helper refuses with an inference error during this swap, the default model it routes through is the dead id you are removing; stop retrying it and write the config file directly with a temp file plus `os.replace`, then run the three checks above — the gateway's file watcher applies the change as a hot reload.
5. Repeat on the other host only after the operator approves that host, since a channel agent's primary changes that channel's behaviour.

## Prove a model before assigning it

`/v1/models` lists a model once it is configured, not once its upstream is serving: a model can answer the catalog with 200 and still fail every chat call with `503 {"code":"all_providers_failed"}`. Probe before writing a free model into any agent slot, and re-probe before reporting a model as down.

1. Read the key from `~/.openclaw/kenari-mcp.env` (`KENARI_API_KEY=`). Config stores only a SecretRef (`{"source":"store","id":"KENARI_API_KEY"}`), so a bare `curl` returns 401.
2. POST `https://kenari.id/v1/chat/completions` five times with `{"model":"<id>","messages":[{"role":"user","content":"Answer with exactly: READY"}],"max_tokens":600,"temperature":0}`. Pace the calls sequentially with a ~4s gap: probing several models back to back exhausts the shared 25-RPM free pool and returns `429`, which is your own probe quota, not an outage — retest after a pause before calling that model down. Treat only `503 {"code":"all_providers_failed"}` as an upstream failure. All five failing means unusable now; an intermittent model is unsafe as a primary but usable as a late fallback.
3. Keep `max_tokens` at 600 or more: a reasoning model spends the whole budget thinking and returns `finish_reason:"length"` with empty `content` at small limits, which reads as a dead model.
4. Send one request with a single tool definition and require a non-empty `message.tool_calls`; an agent cannot read files or delegate without tool calling.
5. Weigh the latency median with the success rate — the same trivial prompt can take 2s on one free model and 40s on another.
6. When replacing a retired id across many agents, give each slot a distinct model: pointing six specialist fallbacks at one free model collapses failover onto a single 25-RPM pool (rules 12 and 13).

## Endpoints

| Purpose | Endpoint |
|---|---|
| Live chat catalog | `GET https://kenari.id/v1/models` |
| Change feed (since cursor) | `GET https://kenari.id/v1/models/changes?since=<ts>&limit=200` |
| Plan definitions | `GET https://kenari.id/api/plans` |
| Exchange rate | `GET https://kenari.id/api/public/pricing` → `usd_idr_rate` |

All public; no API key required (key only needed for authenticated endpoints).

## Tool: `kenari-model-sync`

Location: `/home/<user>/.openclaw/workspace/tools/kenari-model-sync` (executable Python 3).

### Subcommands

| Command | Use | Writes |
|---|---|---|
| `changes` | 4× daily incremental (cron 07:00,12:00,17:00,22:00 WIB) | Yes (if changes) |
| `full` | Weekly full refresh (cron Mon 04:00 WIB) | Yes |
| `agents` | Repair agent refs only | Yes |
| `status` | Print coverage summary | No |

### Flags

- `--plan NAME` — **pass it explicitly on every run** (env `KENARI_PLAN`). The
  internal default (`Kreator`) is legacy and **must not be relied on**: an account
  can change plan while the config stays the same. Read the active plan from
  `kenari_quota` (or the dashboard) before syncing, then pass that name. Cron jobs
  must pin the same plan.
- `--dry-run` → validates patches, prints change list, exits 0
- `--json` → machine output
- `--force` → allow context shrink on cheaper moves

### Output Contract (for automations)

- No changes → exactly `NO_REPLY` (silent)
- Changes → `Kenari.id model sync: N change(s) applied` + one line per change
- Error → `ERROR: ...` on stderr, exit 1/2

## Automation Setup

Use `openclaw cron add`. On a gateway with more than one channel configured, `--announce` is rejected unless `--channel` and `--to` are given explicitly.

```bash
# 4x daily change feed
openclaw cron add \
  --name kenari-model-sync-changes \
  --display-name "Kenari.id model changes (4x/day)" \
  --description "4x sehari (07:00, 12:00, 17:00, 22:00 WIB): sinkron model kenari.id plan <PLAN> + gratis via change feed." \
  --cron "0 7,12,17,22 * * *" --tz Asia/Jakarta \
  --session current --tools exec --timeout-seconds 900 \
  --announce --channel whatsapp --to +62XXXXXXXXXX \
  --declaration-key kenari-model-sync-changes \
  --message "/usr/bin/python3 /home/<user>/.openclaw/workspace/tools/kenari-model-sync changes

Relay rules: if output is NO_REPLY reply exactly NO_REPLY; if sync applied reply the change lines verbatim; on error reply 'Kenari.id model sync failed:' plus the error text. No other commands."

# Weekly full refresh (Monday 04:00 WIB)
openclaw cron add \
  --name kenari-model-sync-full \
  --display-name "Kenari.id model full refresh (weekly)" \
  --description "Mingguan Senin 04:00 WIB: refresh total katalog, prune, tambah baru, perbaiki agent." \
  --cron "0 4 * * 1" --tz Asia/Jakarta \
  --session current --tools exec --timeout-seconds 900 \
  --announce --channel whatsapp --to +62XXXXXXXXXX \
  --declaration-key kenari-model-sync-full \
  --message "/usr/bin/python3 /home/<user>/.openclaw/workspace/tools/kenari-model-sync full --force

Relay rules: if output is NO_REPLY reply exactly NO_REPLY; if sync applied reply the change lines verbatim; on error reply 'Kenari.id model sync failed:' plus the error text. No other commands."
```

Verify: `openclaw cron list | grep -i kenari` (schedule, next run, delivery target) and `openclaw cron get <job-id>` (check `delivery.to`).

## Aligning multiple gateways

When the same skill runs on more than one gateway, the script and `SKILL.md` must be byte-identical. Automations are per gateway: copying files does not copy jobs, so create the jobs separately on each host. On a gateway with more than one channel configured, `--announce` requires an explicit `--channel` and `--to`.

Get operator approval before writing to another host. If an OpenClaw update is running there, hold the write until its systemd update unit is gone and the gateway is `active` with `/readyz` returning 200 on two checks 20 seconds apart; monitor read-only meanwhile and report the safe state before writing.

Align by copying the verified source, never by hand-patching the destination: diff the destination against the source first so only intended fixes travel, back up the destination with a timestamp, copy, then compare sha256 on both hosts.

```bash
# From <host>: diff, back up, copy the verified script + skill
ssh <user>@<host> 'cat /home/<user>/.openclaw/workspace/tools/kenari-model-sync' > /tmp/kenari-model-sync.remote
diff -u /tmp/kenari-model-sync.remote /home/<user>/.openclaw/workspace/tools/kenari-model-sync
ssh <user>@<host> "cp -p /home/<user>/.openclaw/workspace/tools/kenari-model-sync /home/<user>/.openclaw/workspace/tools/kenari-model-sync.pre-align-\$(date +%Y%m%d-%H%M%S)"
scp /home/<user>/.openclaw/workspace/tools/kenari-model-sync <user>@<host>:.openclaw/workspace/tools/
ssh <user>@<host> 'chmod +x .openclaw/workspace/tools/kenari-model-sync'
sha256sum /home/<user>/.openclaw/workspace/tools/kenari-model-sync
ssh <user>@<host> 'sha256sum /home/<user>/.openclaw/workspace/tools/kenari-model-sync'
scp -r ~/.openclaw/skills/kenari-model-sync <user>@<host>:.openclaw/skills/

# Bootstrap a fresh gateway: check coverage, review pending diffs, then apply
ssh <user>@<host> '/home/<user>/.openclaw/workspace/tools/kenari-model-sync status'
ssh <user>@<host> '/home/<user>/.openclaw/workspace/tools/kenari-model-sync full --dry-run --plan <PLAN>'  # review the change list first
ssh <user>@<host> '/home/<user>/.openclaw/workspace/tools/kenari-model-sync full --force --plan <PLAN>'   # apply + fix agent refs
```

Verify on both gateways: `status` shows `covered == in_config`, and `cron list | grep -i kenari` shows both jobs with the right schedule and delivery target.

## Runbook

```bash
# Dry-run first (always)
cd /home/<user>/.openclaw/workspace/tools
./kenari-model-sync changes --dry-run

# Apply
./kenari-model-sync changes

# Verify
./kenari-model-sync status --json
```

## Critical Rules Learned

1. **Provenance = the account's plan, not the cheapest tier** — the catalog loop over `/api/plans` records the cheapest plan name. Override it with the account's actual plan (read it from `kenari_quota` or the dashboard), or `kenari_plan` reads wrong.

2. **Cheaper moves only for global default** — the first version collapsed all 10 agents to one free model. Restrict auto-move to `agents.defaults.model.primary`; specialist agents only get unavailable-ref fixes.

3. **Context safety on cheaper moves** — require `candidate.context_length >= current.context_length` unless `--force`. Prevents silently downgrading a writer/researcher context window.

4. **Verification skips optional fields** — free models often have `max_output_tokens: null` in live data but schema defaults to 8192. Verify only fields we explicitly set (non-None in desired).

5. **Exchange rate from live API** — hardcoded 16600 drifted to 17500. Always fetch `/api/public/pricing`.

6. **Removal guard** — refuse >25% removals without `--force`. Prevents mass delete on a bad fetch.

7. **State cursor** — store `last_confirmed_at` from change feed. On first run (no state) do full reconcile.

8. **Backup before patch** — script backs up `models.providers.custom-kenari-id.models` and `agents` to `.openclaw/workspace/tools/kenari-model-sync.backups/` before each apply.

9. **Announce needs explicit channel + target** — `openclaw cron add --announce` is rejected on a gateway with multiple channels (Discord + WhatsApp) unless `--channel <id> --to <E.164>` are given; without a target the job is created but delivery previews a warning.

10. **Bootstrap fresh gateways with dry-run** — on a gateway whose config has few models, `status` shows the gap (`in_config` far below `covered`); review `full --dry-run` output before `full --force` so the mass add is expected, not a surprise.

11. **Filter free models by reasoning level before assignment** — when the operator sets a reasoning default (e.g. medium), shortlist only free models whose `compat.supportedReasoningEfforts` contains it (5 of 23 qualified for medium); map roles onto that shortlist and give every agent two fallback models from the same set so failover keeps the level.

12. **Cap agents per rate-limited model** — assign at most 3 agents to a 25-RPM free model and exactly 1 agent to a 5-RPM model; a single chatty agent can saturate 5 RPM on its own (observed 3× 429 in 3 minutes), so let the two-model fallback chain absorb overflow instead of sharing the tight model.

13. **Pick the balanced model as global default** — the default serves every parallel agent, so prefer the most balanced candidate (multimodal + solid tools + moderate context) over the strongest single-dimension one; cross-check the pick against external evidence before switching.

14. **Free-only research via operator-relayed browser prompts** — when the operator restricts evidence gathering to free paths, run the internal pass with free tools only, then write copy-paste prompts (one per external provider, in the operator's language) for the operator to relay via browser; ingest the returned files and cross-check them against the internal brief before proposing assignments.

## Verification Steps

```bash
# 1. Dry-run passes schema validation
./kenari-model-sync changes --dry-run
# 2. Apply produces expected change count
./kenari-model-sync changes
# 3. Status shows correct coverage
./kenari-model-sync status --json
# 4. No agent has unavailable model
openclaw config get agents --json | jq '.entries[] | .model.primary'
```

## Troubleshooting

| Symptom | Fix |
|---|---|
| `ERROR: verify failed: X.maxTokens` | OpenClaw clamps `maxTokens` to `contextWindow` on write; cap desired maxTokens at live `context_length` in `new_entry`, `apply_entry`, and `capability_diffs` before patching, then re-run the command — the same command must return `NO_REPLY` |
| `AttributeError: 'str' object has no attribute 'get'` in `sync_agents` | Normalize a string `agents.defaults.model` to `{"primary": ref}` and a non-dict `defaults` to `{}` before calling `fix_slot`, and append `agents.defaults.model: normalized ref -> {primary}` to `changes` so the dict form is validated and persists on write |
| All agents moved to same free model | Restrict cheaper move to global default (rule 2) |
| `plan_by_model` shows the cheapest tier, not the account plan | Build the coverage map from the account's plan scope (rule 1) |
| Rate mismatch | Fetch live `usd_idr_rate` from `/api/public/pricing` |
| 4× daily runs NO_REPLY but models stale | Check change feed `since` cursor; force full if needed |

