# MangoWM Dotfiles

My personal MangoWM dotfiles! 

This repository contains my current desktop configuration, featuring a Gruvbox-inspired color scheme, custom Mangobar setup, Rofi themes, and a few other customizations.

I'm still relatively new to Linux ricing and MangoWC, so these configurations might not be perfect. There may be mistakes, unnecessary configurations, or things that could be improved. Feel free to suggest improvements!

## Preview

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/b37046a1-3244-4d2d-8f89-3ce6d4d0a288" />

## What's included?

```text
.
├── mango/
│   ├── config.conf
│   ├── mangobar/
│   │   ├── config.jsonc
│   │   └── style.css
│   └── rofi/
│       └── config.rasi
├── Pacman.png
├── pacman-high-res.png
└── README.md
```

## Requirements

These dotfiles are primarily configured for an Arch Linux setup running MangoWC.

### Window Manager & Desktop

- [MangoWC / MangoWM](mangowm.github.io)
- [Mangobar](https://github.com/mangowm/mangobar)

### Applications

- Kitty – Terminal emulator
- Rofi – Application launcher
- Thunar – File manager
- Zen Browser – Web browser
- Spotify – Music
- Flameshot – Screenshots
- Wlogout – Logout menu

### Utilities

- wl-clipboard
- cliphist
- wl-clip-persist
- swaybg
- wlr-randr
- swaync
- dbus

### Fonts & Themes

- JetBrainsMono Nerd Font
- Gruvbox Dark GTK theme
- Gruvbox-inspired Rofi theme

Some applications and utilities may be optional depending on which features you want to use.

## Installation

**1. Install the required applications**

On Arch Linux, you can install the available packages using pacman:

```bash
sudo pacman -S kitty rofi thunar flameshot
wl-clipboard cliphist swaybg wlr-randr
swaync dbus
```

Some dependencies, including MangoWC, Mangobar, Spotify, Zen Browser and wl-clip-persist, may require separate installation depending on your repositories or AUR setup.

**2. Clone the repository**

```bash
git clone https://github.com/SriHariHaran-T/mangowmdotfiles
```

**3. Copy the configuration**

```bash
mkdir -p ~/.config/mango
cp -r mango/* ~/.config/mango/
```

**4. Install the font**

Make sure JetBrainsMono Nerd Font is installed and available on your system.

**5. Configure your paths**

Some configurations contain absolute paths pointing to my own system.

Make sure to update them before using these dotfiles:

- Wallpaper path in `config.conf`.
- Pacman image path in `rofi/config.rasi`.
- Screenshot script path in `config.jsonc`.
- OCR script path in `config.jsonc`.
- Wlogout configuration paths.

Otherwise, some features might not work correctly.

**6. Restart MangoWC**

Once everything is configured, restart your session and enjoy!

## Keybindings

| Shortcut | Action |
|---|---|
| `Super + Space` | Open application launcher |
| `Alt + Enter` | Open Kitty |
| `Super + X` | Open Zen Browser |
| `Super + S` | Open Spotify |
| `Super + T` | Open Thunar |
| `Super + V` | Clipboard history |
| `Super + .` | Emoji picker |
| `Super + R` | Reload configuration |
| `Super + M` | Quit MangoWC |
| `Alt + Q` | Close focused window |
| `Super + Tab` | Workspace overview |
| `Alt + Arrow Keys` | Change window focus |
| `Super + Shift + Arrow Keys` | Move windows |
| `Ctrl + 1-9` | Switch workspaces |
| `Alt + 1-9` | Move window to workspace |
| `Alt + F` | Toggle fullscreen |
| `Alt + A` | Toggle maximized window |
| `Alt + Backslash` | Toggle floating |
| `Alt + Z` | Toggle scratchpad |

There are additional bindings available in `config.conf`.

## A little disclaimer

I'm still a beginner when it comes to Linux ricing and configuring Wayland compositors.

These dotfiles are a work in progress. Some configurations might be messy, some things might not work on your machine, and there are probably better ways to achieve certain things.

I'm learning as I go, so don't expect a perfectly polished rice!

Suggestions, corrections, and improvements are always welcome.

**Thanks for checking out my dotfiles!**

Made with curiosity, caffeine, and probably too much time spent tweaking my desktop.

— Heo
