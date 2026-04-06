# Quick Monitoring & Health Dashboard

## One-Liner Health Check

```bash
echo "Load: $(uptime | awk -F'load averages:' '{print $2}') | Procs: $(ps aux | wc -l | xargs) | RAM Free: $(top -l 1 -n 0 -s 0 2>/dev/null | grep PhysMem | awk '{print $6}') | Swap: $(sysctl -n vm.swapusage | awk '{print $7}') | Disk: $(df -h / | tail -1 | awk '{print $4 " free (" $5 " used)"}')"
```

## Full Dashboard

```bash
dashboard() {
  local cores=$(sysctl -n hw.ncpu)
  local load1=$(uptime | awk -F'load averages:' '{print $2}' | awk '{print $1}' | tr -d ',')
  local procs=$(ps aux | wc -l | xargs)
  local threads=$(top -l 1 -n 0 -s 0 2>/dev/null | grep Processes | awk '{print $6}')
  local mem_info=$(top -l 1 -n 0 -s 0 2>/dev/null | grep PhysMem)
  local mem_used=$(echo "$mem_info" | awk '{print $2}')
  local mem_free=$(echo "$mem_info" | awk '{print $6}')
  local swap=$(sysctl -n vm.swapusage | awk '{print $7}')
  local disk_free=$(df -h / | tail -1 | awk '{print $4}')
  local disk_pct=$(df -h / | tail -1 | awk '{print $5}')
  local battery_pct=$(pmset -g batt 2>/dev/null | grep -o '[0-9]*%' | head -1)
  local thermal=$(pmset -g therm 2>/dev/null | grep -c "No thermal")

  # Severity calculation
  local load_sev="OK"
  if (( $(echo "$load1 > $((cores * 5))" | bc -l 2>/dev/null) )); then
    load_sev="CRITICAL"
  elif (( $(echo "$load1 > $((cores * 2))" | bc -l 2>/dev/null) )); then
    load_sev="WARNING"
  fi

  echo "╔══════════════════════════════════════════╗"
  echo "║          MAC HEALTH DASHBOARD            ║"
  echo "╠══════════════════════════════════════════╣"
  printf "║  Load Average : %-8s [%-8s]       ║\n" "$load1" "$load_sev"
  printf "║  CPU Cores    : %-8s                 ║\n" "$cores"
  printf "║  Processes    : %-8s                 ║\n" "$procs"
  printf "║  Threads      : %-8s                 ║\n" "$threads"
  printf "║  RAM Used     : %-8s                 ║\n" "$mem_used"
  printf "║  RAM Free     : %-8s                 ║\n" "$mem_free"
  printf "║  Swap Used    : %-8s                 ║\n" "$swap"
  printf "║  Disk Free    : %-8s (%s used)      ║\n" "$disk_free" "$disk_pct"
  [ -n "$battery_pct" ] && printf "║  Battery      : %-8s                 ║\n" "$battery_pct"
  printf "║  Thermal      : %-8s                 ║\n" "$([ $thermal -gt 0 ] && echo 'OK' || echo 'THROTTLED')"
  echo "╚══════════════════════════════════════════╝"
}
dashboard
```

## Top Resource Hogs

```bash
resource_hogs() {
  echo "=== TOP 5 CPU ==="
  ps aux -r | awk 'NR>1 && NR<=6 {printf "%5s%%  %5dMB  %s\n", $3, $6/1024, $11}'

  echo ""
  echo "=== TOP 5 MEMORY ==="
  ps aux -m | awk 'NR>1 && NR<=6 {printf "%5dMB  %5s%%  %s\n", $6/1024, $4, $11}'

  echo ""
  echo "=== APPS BY TOTAL MEMORY ==="
  ps aux | awk 'NR>1 {
    n=split($11,a,"/"); name=a[n];
    mem[name]+=$6; count[name]++
  } END {
    for(k in mem) if(mem[k]>50000) printf "%6dMB  (%2d procs)  %s\n", mem[k]/1024, count[k], k
  }' | sort -rn | head -10
}
resource_hogs
```

## Continuous Monitoring (60 seconds)

```bash
monitor_60s() {
  echo "Monitoring for 60 seconds (sampling every 5s)..."
  echo "Time       Load    Procs  RAM-Free  Swap"
  echo "─────────────────────────────────────────"
  for i in $(seq 1 12); do
    local t=$(date +%H:%M:%S)
    local l=$(uptime | awk -F'load averages:' '{print $2}' | awk '{print $1}' | tr -d ',')
    local p=$(ps aux | wc -l | xargs)
    local r=$(top -l 1 -n 0 -s 0 2>/dev/null | grep PhysMem | awk '{print $6}')
    local s=$(sysctl -n vm.swapusage | awk '{print $7}')
    printf "%s  %6s  %5s  %8s  %s\n" "$t" "$l" "$p" "$r" "$s"
    [ $i -lt 12 ] && sleep 5
  done
}
```

## Alerts

```bash
check_alerts() {
  local alerts=0

  # Memory critical
  local free_pct=$(memory_pressure 2>/dev/null | grep "free percentage" | awk '{print $NF}' | tr -d '%')
  if [ -n "$free_pct" ] && [ "$free_pct" -lt 10 ]; then
    echo "CRITICAL: Memory free at ${free_pct}%"
    alerts=$((alerts+1))
  fi

  # Load critical
  local load=$(uptime | awk -F'load averages:' '{print $2}' | awk '{print $1}' | tr -d ',')
  local cores=$(sysctl -n hw.ncpu)
  if (( $(echo "$load > $((cores * 5))" | bc -l 2>/dev/null) )); then
    echo "CRITICAL: Load $load on $cores cores"
    alerts=$((alerts+1))
  fi

  # Disk >90%
  local disk_pct=$(df -h / | tail -1 | awk '{print $5}' | tr -d '%')
  if [ "$disk_pct" -gt 90 ]; then
    echo "WARNING: Disk ${disk_pct}% full"
    alerts=$((alerts+1))
  fi

  # Thermal
  if ! pmset -g therm 2>/dev/null | grep -q "No thermal"; then
    echo "WARNING: Thermal throttling detected"
    alerts=$((alerts+1))
  fi

  # Crash-looping LaunchAgents
  launchctl list 2>/dev/null | awk '$2 != 0 && $2 != "" && $3 !~ /com\.apple/ {
    print "WARNING: Crash-looping agent: " $3 " (exit " $2 ")"
  }'

  [ $alerts -eq 0 ] && echo "All systems healthy."
}
check_alerts
```
