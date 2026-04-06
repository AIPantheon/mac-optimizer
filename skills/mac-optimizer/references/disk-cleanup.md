# Disk Cleanup

## Impact: MEDIUM (frees disk space, speeds up git/build operations)

## Diagnostic

```bash
# Disk usage overview
df -h / | tail -1

# Largest directories in home
du -sh ~/* ~/Library/* 2>/dev/null | sort -rh | head -20
```

## Developer Caches (Safe to Remove)

These caches are rebuilt automatically when needed:

```bash
echo "=== Developer Caches ==="
targets=(
  "$HOME/Library/Caches/go-build"
  "$HOME/Library/Caches/ms-playwright"
  "$HOME/Library/Caches/ms-playwright-go"
  "$HOME/Library/Caches/node-gyp"
  "$HOME/Library/Caches/pnpm"
  "$HOME/Library/Caches/pip"
  "$HOME/Library/Caches/yarn"
  "$HOME/Library/Caches/CocoaPods"
  "$HOME/Library/Caches/typescript"
  "$HOME/Library/Caches/eslint"
  "$HOME/Library/Caches/prettier"
  "$HOME/.npm/_cacache"
  "$HOME/.cache/pip"
  "$HOME/.cache/yarn"
  "$HOME/.cache/pnpm"
  "$HOME/.cargo/registry/cache"
  "$HOME/.gradle/caches"
  "$HOME/.m2/repository"
)

total=0
for t in "${targets[@]}"; do
  if [ -d "$t" ]; then
    size=$(du -sk "$t" 2>/dev/null | cut -f1)
    total=$((total + size))
    printf "%8dMB  %s\n" $((size/1024)) "$t"
  fi
done
printf "\n%8dMB  TOTAL cleanable\n" $((total/1024))
```

To clean:
```bash
for t in "${targets[@]}"; do
  [ -d "$t" ] && rm -rf "$t" && echo "Cleaned: $t"
done
```

## Xcode Cleanup

```bash
# Derived data (often multiple GB)
du -sh ~/Library/Developer/Xcode/DerivedData 2>/dev/null
# rm -rf ~/Library/Developer/Xcode/DerivedData/*

# Archives (old builds)
du -sh ~/Library/Developer/Xcode/Archives 2>/dev/null

# Device support (old iOS/watchOS versions)
du -sh ~/Library/Developer/Xcode/iOS\ DeviceSupport 2>/dev/null
du -sh ~/Library/Developer/Xcode/watchOS\ DeviceSupport 2>/dev/null

# Simulators
xcrun simctl delete unavailable 2>/dev/null
```

## Git Optimization

Large `.git` directories slow down every git operation:

```bash
# Find large git repos
find ~ -name ".git" -maxdepth 5 -type d 2>/dev/null | while read gitdir; do
  repo=$(dirname "$gitdir")
  size=$(du -sk "$gitdir" 2>/dev/null | cut -f1)
  if [ "$size" -gt 100000 ]; then  # >100MB
    printf "%6dMB  %s\n" $((size/1024)) "$repo"
  fi
done

# Optimize a specific repo
optimize_git() {
  local repo="$1"
  echo "Optimizing $repo..."
  cd "$repo" || return

  before=$(du -sk .git | cut -f1)

  # Expire old reflogs
  git reflog expire --expire=now --all 2>/dev/null

  # Aggressive garbage collection
  git gc --aggressive --prune=now 2>/dev/null

  # Remove old remote tracking branches
  git remote prune origin 2>/dev/null

  after=$(du -sk .git | cut -f1)
  saved=$(( (before - after) / 1024 ))
  echo "Saved: ${saved}MB (${before}KB → ${after}KB)"

  cd - >/dev/null
}
```

## Log Cleanup

```bash
# System logs
echo "System logs: $(du -sh /private/var/log/ 2>/dev/null | cut -f1)"

# User logs
echo "User logs: $(du -sh ~/Library/Logs/ 2>/dev/null | cut -f1)"

# ASL (Apple System Log) database
echo "ASL: $(du -sh /private/var/log/asl/ 2>/dev/null | cut -f1)"

# PM2 logs
echo "PM2 logs: $(du -sh ~/.pm2/logs/ 2>/dev/null | cut -f1)"

# Clean old logs (>7 days)
find ~/Library/Logs -name "*.log" -mtime +7 -delete 2>/dev/null
# pm2 flush 2>/dev/null  # Clear all PM2 logs
```

## Docker Cleanup

```bash
if command -v docker &>/dev/null; then
  echo "=== Docker Space ==="
  docker system df 2>/dev/null

  # Remove stopped containers, unused images, build cache
  # docker system prune -af --volumes  # DESTRUCTIVE — ask user first
fi
```

## Homebrew Cleanup

```bash
if command -v brew &>/dev/null; then
  echo "Homebrew cache: $(du -sh $(brew --cache) 2>/dev/null | cut -f1)"

  # Remove old versions and cache
  brew cleanup --prune=7 2>/dev/null
  brew autoremove 2>/dev/null
fi
```

## Trash

```bash
trash_size=$(du -sh ~/.Trash/ 2>/dev/null | cut -f1)
echo "Trash: $trash_size"
# NEVER auto-empty — always inform user and let them decide
```

## node_modules Audit

```bash
# Find all node_modules directories
echo "=== node_modules directories ==="
find ~ -name "node_modules" -maxdepth 6 -type d -prune 2>/dev/null | while read nm; do
  size=$(du -sk "$nm" 2>/dev/null | cut -f1)
  printf "%6dMB  %s\n" $((size/1024)) "$(dirname "$nm")"
done | sort -rn | head -10

# Old/unused projects with node_modules can be cleaned:
# rm -rf /path/to/old-project/node_modules
# They can always be restored with: npm install
```

## Python venv Audit

```bash
# Find virtual environments
echo "=== Python venvs ==="
find ~ -name "pyvenv.cfg" -maxdepth 6 2>/dev/null | while read cfg; do
  venv=$(dirname "$cfg")
  size=$(du -sk "$venv" 2>/dev/null | cut -f1)
  printf "%6dMB  %s\n" $((size/1024)) "$venv"
done | sort -rn | head -10
```

## Safe vs Unsafe Summary

| Target | Safe? | Rebuilds? | Notes |
|---|---|---|---|
| Dev caches (npm, pip, go-build) | YES | Automatic | Zero risk |
| Xcode DerivedData | YES | On next build | May slow first build |
| Git gc | YES | N/A | Only reduces .git size |
| Homebrew cache | YES | Automatic | `brew cleanup` |
| Docker unused images | MOSTLY | Manual pull | Ask user first |
| node_modules | YES | `npm install` | Only for unused projects |
| Browser caches | NO | Breaks sessions | Never touch |
| Application Support | NO | May lose settings | Never touch |
| Trash | ASK USER | Irreversible | Always ask |
