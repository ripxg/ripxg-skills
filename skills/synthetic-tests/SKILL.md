---
name: synthetic-tests
description: Set up and run synthetic health checks for web app APIs as a zero-cost background daemon. Use when: monitoring a deployed API without burning agent tokens on every check, moving from cron-based agent polling to event-driven alerting, or setting up production health monitoring. Covers endpoint check design, state-change alerting, systemd service setup, and OpenClaw cron watchdog pattern. NOT for: E2E browser tests (use playwright), load testing, or local dev environments.
---

# Synthetic Tests Skill

Zero-cost production health monitoring: pure bash daemon, alerts only on state changes, no agent tokens burned at steady state.

## Architecture

```
┌──────────────────────────────────────────┐
│  monitor-daemon.sh  (systemd service)    │
│                                          │
│  loop every N seconds:                   │
│    run endpoint checks (curl, parallel)  │
│    compare against state file            │
│    NEW failures → send alert             │
│    RECOVERY → send recovery alert        │
│    no change → silent                    │
└──────────────────────────────────────────┘
        ↑
┌──────────────────────────────────────────┐
│  OpenClaw watchdog cron (every 30 min)   │
│  systemctl is-active monitor-daemon      │
│  if not active → restart + alert Orion   │
└──────────────────────────────────────────┘
```

## Why not cron-based agents?

A cron job that spawns an agent every 5 minutes runs ~576 agent turns/day. At steady state (all green), every single one does nothing except burn tokens. The daemon approach inverts this: the shell loop is free, and agents only run when something actually needs human attention.

## Step 1: Define your checks

Each check is a curl call with an expected HTTP status and optional minimum result count. Design checks that reflect real user paths:

```bash
check "health"       "$API/health"                    200 0
check "search"       "$API/api/items?q=test&limit=5"  200 1
check "categories"   "$API/api/categories"            200 3
check "detail"       "$API/api/items/known-slug"      200 0
```

**Good check design:**
- Test the actual data path, not just server liveness (`/health` alone misses DB issues)
- Use a minimum result count for list endpoints — `200 OK` with an empty array is a silent failure
- Pick stable test values (known brands, slugs, categories that will always exist)
- Keep checks idempotent and read-only

**Common pitfalls:**
- Checking `baghunter.app` directly from a datacenter IP — Vercel bot protection returns 403 regardless of site health. Check your API directly instead.
- Assuming response shape — `{"data": [...]}` and `[...]` both need handled. Extract count from `data`, `results`, `items`, or the root if it's an array.
- Not testing with real data — `?limit=10` returning 0 results is valid on a new deployment but wrong on production.

## Step 2: Build the daemon

```bash
#!/bin/bash
# monitor-daemon.sh

API_BASE="https://your-api.example.com"
STATE_FILE="/path/to/monitor-state.json"
INTERVAL=300   # 5 minutes
TIMEOUT=12     # curl timeout per check

check_endpoint() {
  local name="$1" url="$2" expected="${3:-200}" min_count="${4:-0}"

  body=$(curl -sf --max-time "$TIMEOUT" -w "\n__STATUS__%{http_code}" "$url" 2>/dev/null \
         || echo "__STATUS__000")
  http_code=$(echo "$body" | grep -o '__STATUS__.*' | sed 's/__STATUS__//')
  body=$(echo "$body" | sed '/^__STATUS__/d')

  if [ "$http_code" != "$expected" ]; then
    echo "$name:HTTP $http_code (expected $expected)"; return
  fi

  if [ "$min_count" -gt 0 ]; then
    count=$(echo "$body" | python3 -c "
import sys, json
try:
    d = json.load(sys.stdin)
    if isinstance(d, list): print(len(d))
    elif isinstance(d, dict):
        for k in ('data','listings','results','items'):
            if k in d and isinstance(d[k], list):
                print(len(d[k])); sys.exit()
        print(len(d))
    else: print(0)
except: print(0)
" 2>/dev/null | tail -1 | tr -d '[:space:]')
    count="${count:-0}"
    if ! [[ "$count" =~ ^[0-9]+$ ]]; then count=0; fi
    if [ "$count" -lt "$min_count" ]; then
      echo "$name:Expected >=$min_count results, got $count"; return
    fi
  fi
}

run_checks() {
  local tmpdir; tmpdir=$(mktemp -d)
  trap "rm -rf $tmpdir" RETURN

  # Run checks in parallel
  (check_endpoint "health"  "$API_BASE/health"         200 0 > "$tmpdir/health") &
  (check_endpoint "search"  "$API_BASE/api/search"     200 1 > "$tmpdir/search") &
  wait

  python3 -c "
import os, json
results = []
for f in os.listdir('$tmpdir'):
    line = open('$tmpdir/' + f).read().strip()
    if line: results.append(line)
print(json.dumps(results))
"
}

get_state() {
  python3 -c "
import json
try: d = json.load(open('$STATE_FILE'))
except: d = {}
print(json.dumps(d.get('failures', [])))
" 2>/dev/null || echo "[]"
}

set_state() {
  python3 -c "
import json
try: d = json.load(open('$STATE_FILE'))
except: d = {}
d['failures'] = json.loads('$1')
d['last_check_utc'] = '$(date -u +%Y-%m-%dT%H:%M:%SZ)'
json.dump(d, open('$STATE_FILE', 'w'))
"
}

send_alert() {
  openclaw message send --channel telegram --target YOUR_ID -m "$1"
}

echo "[$(date -u +%Y-%m-%dT%H:%M:%SZ)] Monitor started"

while true; do
  current=$(run_checks)
  prev=$(get_state)

  current_count=$(echo "$current" | python3 -c "import json,sys; print(len(json.load(sys.stdin)))")
  prev_count=$(echo "$prev" | python3 -c "import json,sys; print(len(json.load(sys.stdin)))")

  if [ "$current_count" -gt 0 ] && [ "$prev_count" -eq 0 ]; then
    list=$(echo "$current" | python3 -c "import json,sys; print('\n'.join('• '+i for i in json.load(sys.stdin)))")
    send_alert "$(printf '🚨 Alert\n\n%s failures:\n%s\n\n%s' "$current_count" "$list" "$(date -u)")"
  elif [ "$current_count" -eq 0 ] && [ "$prev_count" -gt 0 ]; then
    prev_list=$(echo "$prev" | python3 -c "import json,sys; print(', '.join(json.load(sys.stdin)))")
    send_alert "$(printf '✅ Recovered\n\nPreviously failing: %s' "$prev_list")"
  fi

  set_state "$current"
  sleep "$INTERVAL"
done
```

## Step 3: Install as a systemd service

```ini
# /etc/systemd/system/app-monitor.service
[Unit]
Description=App Production Health Monitor
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=ubuntu
ExecStart=/path/to/monitor-daemon.sh
Restart=always
RestartSec=30
Environment=HOME=/home/ubuntu
Environment=PATH=/usr/local/bin:/usr/bin:/bin

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable app-monitor
sudo systemctl start app-monitor
sudo systemctl status app-monitor
```

## Step 4: Add the OpenClaw watchdog cron

```json
{
  "name": "App Monitor Watchdog",
  "schedule": {"kind": "every", "everyMs": 1800000},
  "sessionTarget": "isolated",
  "payload": {
    "kind": "agentTurn",
    "timeoutSeconds": 60,
    "message": "Run: systemctl is-active app-monitor\n\nIf active: reply MONITOR_OK\n\nIf not:\n1. sudo systemctl restart app-monitor\n2. sessions_send to main session: '🚨 Monitor daemon DOWN, attempted restart'\n3. Reply with status"
  },
  "delivery": {"mode": "none"}
}
```

Add via: `openclaw cron add '<json>'`

## Alerting via OpenClaw

```bash
# Send Telegram alert
openclaw message send --channel telegram --target YOUR_TELEGRAM_ID -m "your message"

# Notify main agent session
openclaw sessions send --session agent:main:main --message "alert text"
```

## State file format

```json
{
  "failures": ["deals:Expected >=1 results, got 0"],
  "last_check_utc": "2026-03-29T17:10:51Z"
}
```

Empty `failures` array = all green. Non-empty = currently failing. Alerts fire on transitions, not on every check.

## Debugging

```bash
# Watch live logs
sudo journalctl -u app-monitor -f

# Manual test run
bash /path/to/monitor-daemon.sh

# Check state
cat /path/to/monitor-state.json

# Force a cycle
sudo systemctl restart app-monitor
```

## Pitfalls to avoid

1. **Don't check Vercel/CDN URLs from datacenter IPs** — bot protection returns 403 regardless of real site health. Hit your origin API directly.
2. **Reset state file before restarting** if you've been debugging — stale failures trigger false recovery alerts on first clean run.
3. **min_count must handle varied response shapes** — some APIs return `{"data":[...]}`, others return `[...]` directly. The count extractor needs both cases.
4. **Test your checks before going live** — run `check_endpoint` manually for each endpoint and verify the output before the daemon takes over.
