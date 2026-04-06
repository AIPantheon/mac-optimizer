# Visual Effects Optimization

## Impact: HIGH (10-40% CPU reduction on WindowServer)

The single most impactful optimization. macOS visual effects consume significant GPU/CPU through the WindowServer process. Disabling them makes the system feel dramatically faster.

## Full Performance Mode

Apply all at once for maximum impact:

```bash
# ── Window Animations ──
defaults write NSGlobalDomain NSAutomaticWindowAnimationsEnabled -bool false
defaults write NSGlobalDomain NSWindowResizeTime -float 0.001

# ── Scroll Animations ──
defaults write NSGlobalDomain NSScrollAnimationEnabled -bool false
defaults write -g NSScrollViewRubberbanding -bool false

# ── Dock ──
defaults write com.apple.dock launchanim -bool false
defaults write com.apple.dock autohide-delay -float 0
defaults write com.apple.dock autohide-time-modifier -float 0.2
defaults write com.apple.dock magnification -bool false
defaults write com.apple.dock mineffect -string "scale"
defaults write com.apple.dock expose-animation-duration -float 0.1
defaults write com.apple.dock show-recents -bool false
defaults write com.apple.dock tilesize -int 36

# ── Finder ──
defaults write com.apple.finder DisableAllAnimations -bool true

# ── Quick Look ──
defaults write -g QLPanelAnimationDuration -float 0

# ── Spring Loading ──
defaults write NSGlobalDomain com.apple.springing.delay -float 0

# ── Toolbar ──
defaults write -g NSToolbarTitleViewRolloverDelay -float 0

# ── Accessibility / GPU ──
defaults write com.apple.Accessibility ReduceMotionEnabled -bool true
defaults write com.apple.Accessibility EnhancedBackgroundContrastEnabled -bool true
defaults write .GlobalPreferences AppleReduceDesktopTinting -bool true

# ── Font Rendering (saves GPU, looks sharper on Retina) ──
defaults write -g AppleFontSmoothing -int 0

# ── Hot Corners (prevent accidental GPU triggers) ──
defaults write com.apple.dock wvous-tl-corner -int 0
defaults write com.apple.dock wvous-tr-corner -int 0
defaults write com.apple.dock wvous-bl-corner -int 0
defaults write com.apple.dock wvous-br-corner -int 0

# ── Wallpaper (replace animated/dynamic with solid) ──
current_wallpaper=$(defaults read com.apple.wallpaper SystemWallpaperURL 2>/dev/null)
if echo "$current_wallpaper" | grep -qE "\.mov|\.heic|Dynamic"; then
  osascript -e 'tell application "System Events" to tell every desktop to set picture to "/System/Library/Desktop Pictures/Solid Colors/Black.png"'
  killall WallpaperAgent 2>/dev/null
  defaults write com.apple.wallpaper DynamicWallpaperEnabled -bool false 2>/dev/null
  echo "Animated/dynamic wallpaper replaced with solid black"
fi

# ── Widgets (disable background updates) ──
defaults write com.apple.widgets WidgetDiscoveryEnabled -bool false 2>/dev/null

# ── Apply ──
killall Dock 2>/dev/null
killall Finder 2>/dev/null
```

## Restore to Defaults

```bash
# ── Window Animations ──
defaults delete NSGlobalDomain NSAutomaticWindowAnimationsEnabled 2>/dev/null
defaults delete NSGlobalDomain NSWindowResizeTime 2>/dev/null

# ── Scroll ──
defaults delete NSGlobalDomain NSScrollAnimationEnabled 2>/dev/null
defaults delete -g NSScrollViewRubberbanding 2>/dev/null

# ── Dock ──
defaults delete com.apple.dock launchanim 2>/dev/null
defaults delete com.apple.dock autohide-delay 2>/dev/null
defaults delete com.apple.dock autohide-time-modifier 2>/dev/null
defaults delete com.apple.dock magnification 2>/dev/null
defaults delete com.apple.dock mineffect 2>/dev/null
defaults delete com.apple.dock expose-animation-duration 2>/dev/null
defaults delete com.apple.dock show-recents 2>/dev/null
defaults delete com.apple.dock tilesize 2>/dev/null

# ── Finder ──
defaults delete com.apple.finder DisableAllAnimations 2>/dev/null

# ── Quick Look ──
defaults delete -g QLPanelAnimationDuration 2>/dev/null

# ── Accessibility ──
defaults delete com.apple.Accessibility ReduceMotionEnabled 2>/dev/null
defaults delete com.apple.Accessibility EnhancedBackgroundContrastEnabled 2>/dev/null
defaults delete .GlobalPreferences AppleReduceDesktopTinting 2>/dev/null

# ── Font ──
defaults delete -g AppleFontSmoothing 2>/dev/null

# ── Hot Corners ──
defaults delete com.apple.dock wvous-tl-corner 2>/dev/null
defaults delete com.apple.dock wvous-tr-corner 2>/dev/null
defaults delete com.apple.dock wvous-bl-corner 2>/dev/null
defaults delete com.apple.dock wvous-br-corner 2>/dev/null

# ── Apply ──
killall Dock 2>/dev/null
killall Finder 2>/dev/null

echo "All visual settings restored to macOS defaults"
```

## Selective Modes

### Keep Smooth Scrolling Only
Some users find disabling scroll animation jarring:
```bash
# Apply everything EXCEPT scroll animation
defaults write NSGlobalDomain NSScrollAnimationEnabled -bool true
```

### Keep Dock Animations
```bash
defaults delete com.apple.dock launchanim 2>/dev/null
defaults delete com.apple.dock autohide-delay 2>/dev/null
defaults delete com.apple.dock autohide-time-modifier 2>/dev/null
```

## Verification

```bash
echo "=== Visual Effects Status ==="
echo "Window animations: $(defaults read NSGlobalDomain NSAutomaticWindowAnimationsEnabled 2>/dev/null || echo 'default(on)')"
echo "Scroll animations: $(defaults read NSGlobalDomain NSScrollAnimationEnabled 2>/dev/null || echo 'default(on)')"
echo "Dock launch anim:  $(defaults read com.apple.dock launchanim 2>/dev/null || echo 'default(on)')"
echo "Dock effect:        $(defaults read com.apple.dock mineffect 2>/dev/null || echo 'default(genie)')"
echo "Finder animations:  $(defaults read com.apple.finder DisableAllAnimations 2>/dev/null || echo 'default(on)')"
echo "Reduce motion:      $(defaults read com.apple.Accessibility ReduceMotionEnabled 2>/dev/null || echo 'default(off)')"
echo "Font smoothing:     $(defaults read -g AppleFontSmoothing 2>/dev/null || echo 'default(on)')"
echo "Desktop tinting:    $(defaults read .GlobalPreferences AppleReduceDesktopTinting 2>/dev/null || echo 'default(on)')"
```

## Wallpaper Notes

Animated wallpapers (.mov) and dynamic wallpapers (.heic with time-of-day variants) consume constant GPU. Solid colors use zero GPU.

Available solid colors:
```bash
ls /System/Library/Desktop\ Pictures/Solid\ Colors/
```

If user wants a non-solid wallpaper, recommend a static .jpg/.png over dynamic/video.
