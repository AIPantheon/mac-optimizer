# Memory Management

## Impact: HIGH (can free 1-4GB depending on state)

macOS uses a layered memory system: Active → Inactive → Compressed → Swap. The goal is to reduce pressure so the system stays in Active+Inactive and avoids Swap.

## Diagnostic

```bash
# Quick memory overview
top -l 1 -n 0 -s 0 2>/dev/null | grep -E "PhysMem|VM:"

# Detailed breakdown
vm_stat | head -15

# Swap usage
sysctl vm.swapusage

# Memory pressure (percentage free)
memory_pressure 2>/dev/null | grep "free percentage"

# Per-app memory (top 20)
ps aux -m | awk 'NR<=21 {printf "%-6s %5s%% %5sMB  %s\n", $2, $4, int($6/1024), $11}'
```

## Memory Pressure Levels

| Level | Free % | Swap | Action |
|---|---|---|---|
| Normal | >20% | <100MB | No action needed |
| Warning | 10-20% | 100MB-1GB | Close non-essential apps |
| Critical | <10% | >1GB | Aggressive cleanup needed |

## Quick Relief: Purge Inactive Memory

```bash
# Purge disk cache and inactive memory (safe, temporary effect)
sudo purge 2>/dev/null || echo "Requires sudo access"
```

Note: `purge` frees disk cache temporarily. macOS will rebuild caches as needed. Good for immediate relief, not a permanent fix.

## App Memory Analysis

Before closing apps, understand which are memory hogs:

```bash
# Group by app name, sum memory
ps aux -m | awk 'NR>1 {
  split($11, a, "/");
  name = a[length(a)];
  mem[$11] += $6;
  count[$11]++;
}
END {
  for (k in mem)
    if (mem[k] > 50000)
      printf "%6dMB (%d procs) %s\n", mem[k]/1024, count[k], k
}' | sort -rn | head -15
```

## Integration Check Before Closing Apps

**CRITICAL: Always verify before recommending app closure.**

```bash
# Template: check if APP has integrations
check_app_integration() {
  local app_name="$1"
  local app_lower=$(echo "$app_name" | tr '[:upper:]' '[:lower:]')

  echo "=== Checking $app_name integrations ==="

  # Check .env files for API tokens
  find ~/Desktop ~/Documents -name ".env" -maxdepth 4 2>/dev/null | \
    xargs grep -li "$app_lower" 2>/dev/null

  # Check active network connections
  lsof -i -P 2>/dev/null | grep -i "$app_lower" | head -5

  # Check LaunchAgents
  grep -rli "$app_lower" ~/Library/LaunchAgents/ 2>/dev/null

  # Check MCP configs
  grep -ri "$app_lower" ~/.claude/ 2>/dev/null | head -3
  grep -ri "$app_lower" ~/.openclaw/ 2>/dev/null | head -3
}
```

## Handling Memory-Intensive Helpers

Some apps spawn many helper processes:

```bash
# Find apps with excessive helper processes
ps aux | awk '{print $11}' | sort | uniq -c | sort -rn | head -20

# Common offenders and safe actions:
# - Google Chrome Helper: close unused tabs
# - Slack Helper: restart Slack
# - Electron apps: each runs own V8 — consider which are essential
# - mds_stores: Spotlight indexing (see system-tuning.md)
```

## Compressed Memory

macOS compresses inactive pages before swapping. High compressor usage (>50% of RAM) indicates memory pressure:

```bash
# Check compressor ratio
vm_stat | grep -E "compressor|compressed|decompressed"

# If compressor > 50% of physical RAM → system is under memory pressure
# Solution: reduce number of open apps or add RAM (if possible)
```

## Swap Management

```bash
# Current swap
sysctl vm.swapusage

# Swap file location and size
ls -lh /private/var/vm/swapfile* 2>/dev/null

# If swap is excessive (>2GB) and machine is sluggish:
# 1. Close memory-heavy apps
# 2. Wait for system to decompress/swap in
# 3. Do NOT manually delete swap files — macOS manages them
```

## Memory Leak Detection

```bash
# Find processes with growing memory (sample twice, 30s apart)
echo "Sampling memory... (30s)"
ps aux -m | awk 'NR<=11 {print $2, $6, $11}' > /tmp/mem_sample1.txt
sleep 30
ps aux -m | awk 'NR<=11 {print $2, $6, $11}' > /tmp/mem_sample2.txt

# Compare
echo "=== Memory Growth (30s) ==="
paste /tmp/mem_sample1.txt /tmp/mem_sample2.txt | awk '{
  if ($1 == $4) {
    diff = $5 - $2;
    if (diff > 1000) printf "PID %s: +%dKB (%s)\n", $1, diff, $3
  }
}'
rm -f /tmp/mem_sample1.txt /tmp/mem_sample2.txt
```

## Browser Tab Memory

Browsers are often the #1 memory consumer:

```bash
# Count Chrome/Brave/Safari helper processes (≈ one per tab)
echo "Chrome tabs:  $(pgrep -f 'Google Chrome Helper' | wc -l | xargs)"
echo "Brave tabs:   $(pgrep -f 'Brave Browser Helper' | wc -l | xargs)"
echo "Safari tabs:  $(pgrep -f 'com.apple.WebKit.WebContent' | wc -l | xargs)"
# Each tab typically uses 50-200MB
# Recommend: close unused tabs, use tab suspender extensions
```
