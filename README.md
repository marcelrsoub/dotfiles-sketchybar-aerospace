# SketchyBar + AeroSpace Configuration

A clean, minimal macOS status bar setup using SketchyBar with AeroSpace window manager integration.

## Features

### Dynamic Islands
- Floating rounded containers with solid backgrounds
- Left island: Apple menu + workspace indicators + active app
- Right island: Calendar, notifications (brew/github), system stats (battery/volume/CPU)
- 8px gap between bar and windows for a polished look

### Workspace Management
- Dynamic workspace visibility (only shows workspaces with apps or currently active)
- Supports numbers (1-9) and letters (A-Z)
- Hover over workspace to see list of apps
- Click on apps to focus them
- Active workspace highlighted in red

### Status Bar Items
- **Calendar**: Written date + time with spacing
- **Brew**: Update notifications
- **GitHub**: Notification bell
- **Battery**: Icon with percentage
- **Volume**: Icon with slider (appears on volume change)
- **CPU**: Percentage display

### Design
- Consistent monospace font: JetBrainsMono Nerd Font Regular 13.0
- Solid backgrounds, no blur or shadows
- Nerd Font icons throughout (no SF Symbols)
- Clean, minimal aesthetic

## Prerequisites

```bash
# Install required tools
brew install sketchybar
brew install --cask aerospace
brew install --cask font-jetbrains-mono-nerd-font
brew install nowplaying-cli
brew install jq
```

## Installation

1. **Backup existing configs** (if any):
```bash
mv ~/.config/sketchybar ~/.config/sketchybar.backup
mv ~/.aerospace.toml ~/.aerospace.toml.backup
```

2. **Clone this repository**:
```bash
git clone https://github.com/YOUR_USERNAME/dotfiles-sketchybar-aerospace.git
cd dotfiles-sketchybar-aerospace
```

3. **Install SketchyBar config**:
```bash
mkdir -p ~/.config
cp -r sketchybar ~/.config/
chmod +x ~/.config/sketchybar/plugins/*.sh
```

4. **Install AeroSpace config**:
```bash
cp aerospace/aerospace.toml ~/.aerospace.toml
```

5. **Compile helper** (for CPU monitoring):
```bash
cd ~/.config/sketchybar/helper
make
```

6. **Start services**:
```bash
brew services start sketchybar
aerospace reload-config
```

## Configuration

### AeroSpace
- Top gap set to 48px (8px offset + 32px bar + 8px gap)
- Workspaces 1-9 and A-Z configured
- Integration with SketchyBar via event triggers

### SketchyBar
- Bar height: 32px
- Y offset: 8px
- Transparent background with solid islands
- Items update via aerospace events

## Keybindings (AeroSpace)

- `Alt + 1-9`: Switch to workspace 1-9
- `Alt + A-Z`: Switch to workspace A-Z
- `Alt + Shift + 1-9/A-Z`: Move window to workspace
- `Alt + H/J/K/L`: Focus window (vim-style)
- See `aerospace/aerospace.toml` for full keybindings

## Customization

### Colors
Edit `~/.config/sketchybar/colors.sh` to change the color scheme.

### Workspaces
Modify the `SPACE_ICONS` array in `~/.config/sketchybar/items/spaces.sh` to add/remove workspaces.

### Bar Items
Add or remove items by editing `~/.config/sketchybar/sketchybarrc`.

## Troubleshooting

**Icons showing as "?"**
- Make sure JetBrainsMono Nerd Font is installed
- Restart SketchyBar: `brew services restart sketchybar`

**Workspaces not updating**
- Check AeroSpace is running: `aerospace list-workspaces`
- Verify events are configured in `~/.aerospace.toml`

**Volume slider not working**
- Unload system volume indicator (done automatically in config)
- Check nowplaying-cli is installed

## Credits

Based on [FelixKratz's dotfiles](https://github.com/FelixKratz/dotfiles) with extensive customizations for AeroSpace integration and dynamic island styling.

## License

MIT
