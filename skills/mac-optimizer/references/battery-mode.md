# Battery Optimization Mode

## When to Use
When running on battery and need maximum battery life.

## Apply Battery Mode

```bash
echo "=== Applying Battery Optimization Mode ==="

# ── Power Management ──
sudo pmset -b sleep 5 displaysleep 2 disksleep 5 2>/dev/null
sudo pmset -b powernap 0 2>/dev/null
sudo pmset -b lowpowermode 1 2>/dev/null
sudo pmset -b tcpkeepalive 0 2>/dev/null

# ── Reduce Background Activity ──
# Pause Spotlight indexing
sudo mdutil -a -i off 2>/dev/null
echo "Spotlight indexing paused"

# Pause Time Machine
tmutil disable 2>/dev/null
echo "Time Machine paused"

# ── Visual Effects (if not already applied) ──
defaults write NSGlobalDomain NSAutomaticWindowAnimationsEnabled -bool false
defaults write com.apple.dock launchanim -bool false
defaults write com.apple.dock mineffect -string "scale"
defaults write com.apple.Accessibility ReduceMotionEnabled -bool true

# ── Reduce Network Activity ──
# Disable AirDrop
defaults write com.apple.NetworkBrowser DisableAirDrop -bool true 2>/dev/null

# ── Reduce Screen Brightness Programmatically ──
# Note: use keyboard brightness keys for fine control

# ── Kill Battery-Draining Processes ──
killall photoanalysisd 2>/dev/null     # Photo face analysis
killall "Photos Agent" 2>/dev/null      # Photos sync
killall assistantd 2>/dev/null          # Siri
killall sharingd 2>/dev/null            # AirDrop

killall Dock 2>/dev/null
echo "Battery mode active"
```

## Restore from Battery Mode

```bash
echo "=== Restoring from Battery Mode ==="

# Re-enable Spotlight
sudo mdutil -a -i on 2>/dev/null

# Re-enable Time Machine
tmutil enable 2>/dev/null

# Restore power settings
sudo pmset -b sleep 10 displaysleep 5 powernap 1 lowpowermode 0 tcpkeepalive 1 2>/dev/null

# Re-enable AirDrop
defaults delete com.apple.NetworkBrowser DisableAirDrop 2>/dev/null

echo "Normal mode restored"
```

## Battery Drain Diagnostics

```bash
# What's using the most energy
echo "=== Top Energy Consumers ==="
top -l 1 -o power -n 10 -s 0 2>/dev/null | tail -11

# Apps preventing sleep
pmset -g assertions 2>/dev/null | grep -A1 "PreventUserIdleSystemSleep"

# Recent wake reasons
log show --last 1h --predicate 'eventMessage contains "Wake reason"' 2>/dev/null | tail -5

# Battery discharge rate
ioreg -rn AppleSmartBattery 2>/dev/null | grep -E '"InstantAmperage"|"Voltage"|"Temperature"'
```

## Tips
- Dark mode saves battery on OLED displays (MacBook Pro 14"/16" have mini-LED, not OLED — minimal saving)
- Reduce keyboard backlight
- Use Safari over Chrome (significantly better battery life)
- Close unused browser tabs
- Disable Bluetooth if not using wireless peripherals
