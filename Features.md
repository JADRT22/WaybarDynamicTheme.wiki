# ✨ Project Features

### 󱄄 Unified Management Hub
Accessed via `Super+Shift+H`, the Hub is your central control panel. From here you can:
- Change wallpapers.
- Swap between 40+ Waybar layouts.
- Change SWWW transition animations.
- Manually refresh the entire UI.

### 󰕮 Bar Layout Switcher
The project detects all configurations in `~/.config/waybar/configs/`. When you select a layout, the script:
1. Updates the symbolic link at `~/.config/waybar/config`.
2. Re-applies the current wallpaper's colors to the new layout.
3. Gracefully restarts Waybar.

### 🎨 Deep System Synchronization
Colors are not just for Waybar. They are injected into:
- **Hyprland Borders:** Matches the active window border to your wallpaper.
- **GTK 3/4:** Apps like Thunar or Nautilus reload their CSS instantly.
- **Terminals:** Support for Kitty and Ghostty colors.
- **SwayNC:** Themed notification center.
