# System Tuning

## Impact: MEDIUM (ongoing performance improvements)

## Spotlight Indexing

Spotlight indexes everything by default, including directories that should never be searched:

```bash
# Check Spotlight status
mdutil -s / 2>/dev/null

# Directories to EXCLUDE from indexing:
exclude_dirs=(
  ".git"
  "node_modules"
  ".venv"
  "venv"
  "__pycache__"
  ".cargo"
  ".gradle"
  "DerivedData"
  "build"
  "dist"
  ".next"
  "target"
)

# Add exclusions for project directories
add_spotlight_exclusions() {
  local project_dir="$1"
  for dir in "${exclude_dirs[@]}"; do
    target="$project_dir/$dir"
    if [ -d "$target" ]; then
      mdutil -i off "$target" 2>/dev/null && echo "Excluded: $target"
    fi
  done
}

# Usage: add_spotlight_exclusions ~/my-project
```

You can also add exclusions via System Settings > Siri & Spotlight > Spotlight Privacy.

## DNS Optimization

Faster DNS resolution helps everything:

```bash
# Check current DNS
scutil --dns 2>/dev/null | grep "nameserver" | head -5

# Flush DNS cache
sudo dscacheutil -flushcache 2>/dev/null
sudo killall -HUP mDNSResponder 2>/dev/null
echo "DNS cache flushed"
```

For faster DNS, recommend Cloudflare (1.1.1.1) or Google (8.8.8.8) in System Settings > Network > Wi-Fi > Details > DNS.

## Power Management

```bash
# Current power settings
pmset -g 2>/dev/null | grep -E "sleep|displaysleep|hibernate|standby|powernap|tcpkeepalive"

# Performance mode (plugged in — disable sleep, power nap)
sudo pmset -c sleep 0 displaysleep 15 disksleep 0 powernap 0 2>/dev/null

# Battery mode (optimize for battery life)
sudo pmset -b sleep 5 displaysleep 2 disksleep 5 powernap 0 lowpowermode 1 2>/dev/null

# Check what's preventing sleep
pmset -g assertions 2>/dev/null | grep -E "PreventUserIdleSystemSleep|PreventSystemSleep" | head -5
```

## Network Optimization

```bash
# Disable unused network services
networksetup -listallnetworkservices 2>/dev/null

# If not using Bluetooth PAN, Thunderbolt Bridge, etc:
# sudo networksetup -setnetworkserviceenabled "Bluetooth PAN" off

# Increase TCP buffer sizes for faster transfers
sudo sysctl -w net.inet.tcp.sendspace=262144 2>/dev/null
sudo sysctl -w net.inet.tcp.recvspace=262144 2>/dev/null

# Disable Bonjour advertising (reduces network noise)
# sudo defaults write /Library/Preferences/com.apple.mDNSResponder.plist NoMulticastAdvertisements -bool true
```

## File System

```bash
# Check APFS container health
diskutil apfs list 2>/dev/null | grep -E "Container|Volume|Capacity|Used|Available"

# Disable file access time updates (reduces disk writes)
# Add to /etc/fstab: noatime flag
# Caution: may affect some backup tools

# Check for Time Machine local snapshots consuming space
tmutil listlocalsnapshots / 2>/dev/null
# Delete old snapshots:
# tmutil deletelocalsnapshots YYYY-MM-DD-HHMMSS
```

## Kernel Tuning

```bash
# Increase file descriptor limits (helps Node.js, databases)
echo "Current limits:"
sysctl kern.maxfiles kern.maxfilesperproc 2>/dev/null
ulimit -n

# Increase if needed (especially for dev servers):
sudo sysctl -w kern.maxfiles=524288 2>/dev/null
sudo sysctl -w kern.maxfilesperproc=262144 2>/dev/null
ulimit -n 65536

# Make persistent: add to /etc/sysctl.conf
# kern.maxfiles=524288
# kern.maxfilesperproc=262144
```

## Login Items Audit

```bash
# List login items
osascript -e 'tell application "System Events" to get the name of every login item' 2>/dev/null

# Remove unnecessary login items:
# System Settings > General > Login Items
# Or: osascript -e 'tell application "System Events" to delete login item "AppName"'
```

## Background App Refresh

```bash
# List background items (macOS 13+)
sfltool dumpbtm 2>/dev/null | grep -E "Name:|Identifier:" | paste - -

# Disable unnecessary ones via:
# System Settings > General > Login Items > "Allow in the Background" section
```

## Thermal Management

```bash
# Check for thermal throttling
pmset -g therm 2>/dev/null

# If throttling detected:
# 1. Check ventilation (don't block vents)
# 2. Close CPU-heavy processes
# 3. Use a laptop stand for airflow
# 4. Consider external cooling

# Monitor CPU temperature (requires osx-cpu-temp or similar)
# brew install osx-cpu-temp && osx-cpu-temp
```

## Battery Health (Laptops)

```bash
# Battery health summary
ioreg -rn AppleSmartBattery 2>/dev/null | grep -E '"CycleCount"|"MaxCapacity"|"DesignCapacity"' | while read line; do
  echo "$line" | sed 's/.*"\(.*\)" = \(.*\)/\1: \2/'
done

# Calculate health percentage
max=$(ioreg -rn AppleSmartBattery 2>/dev/null | grep '"AppleRawMaxCapacity"' | awk '{print $NF}')
design=$(ioreg -rn AppleSmartBattery 2>/dev/null | grep '"DesignCapacity"' | awk '{print $NF}')
cycles=$(ioreg -rn AppleSmartBattery 2>/dev/null | grep '"CycleCount"' | awk '{print $NF}')
if [ -n "$max" ] && [ -n "$design" ]; then
  health=$(echo "scale=1; $max * 100 / $design" | bc 2>/dev/null)
  echo "Battery Health: ${health}% (${cycles}/1000 cycles)"
fi

# Enable optimized charging
# System Settings > Battery > Battery Health > Optimized Battery Charging
```

## Maintenance Script

Create a weekly maintenance script:

```bash
cat > ~/mac-maintenance.sh << 'SCRIPT'
#!/bin/bash
# Mac Weekly Maintenance — run manually or via cron
echo "=== Mac Maintenance $(date) ==="

# Clean dev caches
for d in ~/Library/Caches/{go-build,ms-playwright*,node-gyp,pnpm,typescript}; do
  [ -d "$d" ] && rm -rf "$d" && echo "Cleaned: $d"
done

# Homebrew cleanup
brew cleanup --prune=7 2>/dev/null
brew autoremove 2>/dev/null

# Flush DNS
sudo dscacheutil -flushcache 2>/dev/null
sudo killall -HUP mDNSResponder 2>/dev/null

# Clean old logs
find ~/Library/Logs -name "*.log" -mtime +14 -delete 2>/dev/null

# PM2 log rotation
pm2 flush 2>/dev/null

# Git gc on known repos (add your repos here)
# cd ~/my-repo && git gc --auto 2>/dev/null

echo "=== Maintenance complete ==="
SCRIPT
chmod +x ~/mac-maintenance.sh
```
