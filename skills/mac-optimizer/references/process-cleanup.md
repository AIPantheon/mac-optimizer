# Process Cleanup

## Impact: MEDIUM-HIGH (reduces CPU scheduling overhead, fixes crash loops)

## Diagnostic

```bash
# Total process count
echo "Processes: $(ps aux | wc -l | xargs)"

# Zombie processes
echo "Zombies: $(ps aux | awk '$8 ~ /Z/ {count++} END {print count+0}')"

# Processes using >5% CPU
echo "=== High CPU ==="
ps aux -r | awk 'NR>1 && $3 > 5 {printf "PID:%-6s CPU:%5s%% MEM:%5s%% %s\n", $2, $3, $4, $11}' | head -10

# Processes using >1% memory
echo "=== High Memory ==="
ps aux -m | awk 'NR>1 && $4 > 1 {printf "PID:%-6s MEM:%5s%% (%dMB) %s\n", $2, $4, $6/1024, $11}' | head -10
```

## Safe Kills (System Processes That Respawn)

These processes are safe to kill — macOS restarts them automatically, but killing clears accumulated state/memory:

```bash
# QuickLook thumbnail agent (often bloated, respawns on demand)
killall com.apple.quicklook.ThumbnailsAgent 2>/dev/null

# WebKit thumbnail extension (GPU heavy, respawns on demand)
killall WebThumbnailExtension 2>/dev/null

# Spotlight indexer (temporary relief, restarts when needed)
# Only if CPU is high:
# sudo killall mds_stores 2>/dev/null

# Photos face analysis (CPU intensive, restarts later)
killall photoanalysisd 2>/dev/null

# Siri/dictation (if not using voice features)
killall assistantd 2>/dev/null
killall SiriNCService 2>/dev/null

# AirDrop browserd (if not transferring files)
killall sharingd 2>/dev/null
```

## LaunchAgent Audit

```bash
# List ALL user LaunchAgents with status
echo "=== User LaunchAgents ==="
for plist in ~/Library/LaunchAgents/*.plist; do
  [ -f "$plist" ] || continue
  label=$(defaults read "$plist" Label 2>/dev/null)
  keepalive=$(defaults read "$plist" KeepAlive 2>/dev/null)
  runatload=$(defaults read "$plist" RunAtLoad 2>/dev/null)

  # Get runtime status
  info=$(launchctl list "$label" 2>/dev/null)
  pid=$(echo "$info" | grep '"PID"' | awk '{print $NF}' | tr -d ';')
  exit_code=$(echo "$info" | grep 'LastExitStatus' | awk '{print $NF}' | tr -d ';')

  # Determine status
  if [ -n "$pid" ] && [ "$pid" != "0" ]; then
    status="RUNNING (PID $pid)"
  elif [ "$exit_code" = "0" ] || [ -z "$exit_code" ]; then
    status="IDLE (clean)"
  else
    status="FAILED (exit $exit_code)"
  fi

  # Flag crash loops
  if [ "$keepalive" = "1" ] && [ -n "$exit_code" ] && [ "$exit_code" != "0" ]; then
    status="CRASH LOOP (exit $exit_code, KeepAlive=true)"
  fi

  printf "%-45s %s\n" "$label" "$status"
done
```

## Fix Crash-Looping Agents

A crash-looping LaunchAgent with `KeepAlive: true` wastes CPU on every restart cycle:

```bash
# Pattern to fix:
# 1. Identify the crash loop
launchctl list | grep -v "com.apple" | awk '$2 != 0 && $2 != "" {print "CRASH:", $3, "(exit", $2")"}'

# 2. Check error logs
# tail -20 /path/from/StandardErrorPath/in/plist

# 3. Options:
# a) Fix the underlying issue (missing deps, wrong path, permissions)
# b) Disable temporarily:
#    launchctl bootout gui/$(id -u)/LABEL
# c) Remove from LaunchAgents (permanent):
#    mv ~/Library/LaunchAgents/PLIST ~/Library/LaunchAgents/disabled/
```

## PM2 Optimization

```bash
# Check if pm2 is running
if command -v pm2 &>/dev/null; then
  echo "=== PM2 Processes ==="
  pm2 list 2>/dev/null

  # Check memory per process
  pm2 jlist 2>/dev/null | python3 -c "
import json, sys
try:
  data = json.load(sys.stdin)
  for p in data:
    name = p.get('name', '?')
    mem = p.get('monit', {}).get('memory', 0) / 1024 / 1024
    cpu = p.get('monit', {}).get('cpu', 0)
    restarts = p.get('pm2_env', {}).get('restart_time', 0)
    status = p.get('pm2_env', {}).get('status', '?')
    print(f'{name:20s} {mem:6.1f}MB  CPU:{cpu:4.1f}%  restarts:{restarts}  {status}')
except: pass
" 2>/dev/null

  # Clean pm2 logs (can grow large)
  echo "PM2 log size: $(du -sh ~/.pm2/logs/ 2>/dev/null | cut -f1)"
  # pm2 flush  # uncomment to clear logs
fi
```

## Docker Optimization

```bash
# Check if Docker is running and consuming resources
if pgrep -f "Docker" >/dev/null 2>&1; then
  echo "=== Docker ==="
  docker system df 2>/dev/null

  # Docker VM memory
  echo "Docker VM memory:"
  ps aux | grep -i docker | grep -v grep | awk '{sum+=$6} END {printf "%dMB\n", sum/1024}'

  # Clean unused resources
  # docker system prune -f  # removes stopped containers, unused images
fi
```

## Disable Unnecessary macOS Agents

These system agents can be safely disabled if you don't use the feature:

```bash
# Game Center (if not gaming)
launchctl bootout gui/$(id -u)/com.apple.gamed 2>/dev/null

# Diagnostics reporter
launchctl bootout gui/$(id -u)/com.apple.diagnostics_agent 2>/dev/null

# Screen Time agent (if not using Screen Time)
launchctl bootout gui/$(id -u)/com.apple.ScreenTimeAgent 2>/dev/null

# Siri
launchctl bootout gui/$(id -u)/com.apple.Siri.agent 2>/dev/null

# These will re-enable on reboot unless you also:
# Add to /etc/launchd.conf or create override plists
```

**WARNING:** Be conservative with system agents. Only disable what you understand.

## Automatic App Respawn Prevention

Some apps register as Background Items and respawn when killed:

```bash
# List Background Task Management items
sfltool dumpbtm 2>/dev/null | grep -E "Name:|Identifier:" | paste - - | head -20

# To prevent respawn of a specific app:
# 1. System Settings > General > Login Items > toggle off
# 2. Or: sfltool resetbtm (nuclear option — resets ALL)
# 3. Or: disable "Open at Login" within the app's preferences
```
