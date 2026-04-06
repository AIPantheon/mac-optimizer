# Mac Optimizer — Claude Code Skill

A comprehensive macOS performance optimization skill for [Claude Code](https://claude.ai/code). Audit, diagnose, clean, tune, and monitor your Mac — all through natural language.

## What It Does

| Capability | Description |
|---|---|
| **System Audit** | Full hardware + software diagnostic with severity ratings |
| **Visual Effects** | Disable all macOS animations for instant responsiveness |
| **Memory Management** | Identify hogs, check integrations before closing, purge inactive |
| **Process Cleanup** | Fix crash-looping LaunchAgents, kill zombies, audit pm2/Docker |
| **Disk Cleanup** | Safe removal of dev caches, git optimization, log rotation |
| **System Tuning** | Spotlight exclusions, DNS, power management, kernel limits |
| **Battery Mode** | One-command switch to maximum battery life |
| **Monitoring** | Real-time health dashboard with alerts |
| **Full Restore** | Every change is reversible |

## Real-World Results

Tested on MacBook Pro M2 Pro 16GB running a multi-agent AI system:

```
                 BEFORE       AFTER
Load Average     84-148   →   8-11    (↓ 90%)
Processes        660      →   588     (↓ 72)
WindowServer     40% CPU  →   12%     (↓ 70%)
```

## Installation

### Option 1: Clone into your project

```bash
# From your project root
git clone https://github.com/AIPantheon/mac-optimizer.git .claude-skills/mac-optimizer

# Or copy just the skill
cp -r mac-optimizer/skills/mac-optimizer /path/to/your/project/skills/
```

### Option 2: Global skill (all projects)

```bash
mkdir -p ~/.claude/skills
cp -r mac-optimizer/skills/mac-optimizer ~/.claude/skills/
```

### Option 3: Use directly

Just tell Claude Code:

```
> optimize my mac
> my mac is slow
> free up memory
> clean my mac
> mac performance mode
```

If the skill files are in your project or `~/.claude/skills/`, Claude Code picks them up automatically.

## Usage

### Full Optimization (recommended first run)

```
> optimize my mac
```

Runs the complete 5-phase cycle: Audit → Identify → Optimize → Validate → Persist

### Quick Commands

| Say this | Gets you |
|---|---|
| `optimize my mac` | Full audit + optimization cycle |
| `mac audit` | Diagnostic only, no changes |
| `mac status` | Quick health dashboard |
| `free memory` / `free ram` | Memory-focused quick fix |
| `clean my mac` | Disk cleanup (caches, logs, git) |
| `mac performance mode` | Disable all visual effects |
| `mac battery mode` | Optimize for battery life |
| `mac restore visuals` | Revert visual effects to defaults |
| `reduce cpu` | Find and address CPU hogs |

### Examples

```
> my mac feels sluggish, can you check what's going on?

> close unnecessary apps but check for integrations first

> I need maximum performance, disable all visual effects

> clean up developer caches and optimize my git repos

> switch to battery mode, I'm unplugged for a while

> show me what's using the most memory right now
```

## What's Inside

```
skills/mac-optimizer/
├── SKILL.md                          # Core skill (workflow + safety rules)
└── references/
    ├── visual-effects.md             # Animation/GPU optimization + restore
    ├── memory-management.md          # RAM analysis + integration checks
    ├── process-cleanup.md            # LaunchAgent audit + crash loop fixes
    ├── disk-cleanup.md               # Safe cache removal + git optimization
    ├── system-tuning.md              # Spotlight, DNS, power, kernel tuning
    ├── battery-mode.md               # Battery optimization + restore
    └── monitoring.md                 # Health dashboard + alerts + monitoring
```

## Safety

The skill follows strict safety rules:

- **Never** deletes user files (Documents, Desktop, Downloads)
- **Never** modifies system files (`/System`, `/Library`)
- **Never** closes apps without checking for API integrations first
- **Never** empties Trash automatically
- **Always** shows estimated impact before each action
- **Always** validates system health after changes
- **Always** provides a way to reverse every change
- **Always** asks before destructive operations

## Compatibility

| macOS | Status |
|---|---|
| macOS 15 (Sequoia) | Fully tested |
| macOS 14 (Sonoma) | Fully compatible |
| macOS 13 (Ventura) | Compatible |
| macOS 12 (Monterey) | Most features work |

| Chip | Status |
|---|---|
| Apple Silicon (M1/M2/M3/M4) | Fully tested |
| Intel | Compatible (some commands differ) |

## How It Works

1. **SKILL.md** defines the workflow, safety rules, and decision logic
2. **References** provide specialized knowledge for each optimization domain
3. Claude Code reads these at runtime and applies them to your specific system
4. Every command runs standard macOS tools (`defaults`, `launchctl`, `ps`, `killall`) — no binaries, no sudo required for most operations

## Contributing

PRs welcome. Key areas:

- Additional optimization techniques
- Support for more development environments (Android Studio, Unity, etc.)
- Benchmarking scripts
- Integration checks for popular tools (Docker, Kubernetes, Xcode, etc.)

## License

MIT

## Credits

Built by [Pantheon AI](https://pantheonai.com.br) — an autonomous AI operating system with 16+ specialized agents.

Created during a real optimization session where we took a MacBook Pro from load average 148 to 8.
