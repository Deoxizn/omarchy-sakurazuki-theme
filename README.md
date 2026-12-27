# Sakurazuki

Dark low-contrast theme built around a sakura wallpaper: near-black plum base, muted rose accents, moonlit blue highlights.

Compatible with Hexciri 2.0 (theme.toml support) and Omarchy Quattro. The canonical theme is now one `theme.toml`; the legacy `colors.toml` and `shell.toml` stay beside it so older Hexciri/Omarchy installs and rollbacks keep working.

## Preview

![Sakurazuki preview](preview.png)

## Installation

Hexciri:

```bash
hexciri theme install https://github.com/Deoxizn/omarchy-sakurazuki-theme.git
hexciri-theme-set sakurazuki
```

Omarchy:

```bash
omarchy-theme-install https://github.com/Deoxizn/omarchy-sakurazuki-theme.git
```

For the upstream original:

```bash
omarchy-theme-install https://github.com/ahmed-z0/omarchy-sakurazuki-theme.git
```

## What's Included

| File | Consumer |
|------|----------|
| `theme.toml` | Hexciri/Omarchy theme.toml flow: palette, Hyprland borders, Quickshell surface settings, theme metadata and dark mode |
| `colors.toml` | Legacy palette, kept for older Hexciri/Omarchy and rollback |
| `shell.toml` | Legacy Quickshell surface settings, kept for older Hexciri/Omarchy and rollback |
| `backgrounds/` | Sakura wallpaper, used by the desktop and background switcher |
| `preview.png` / `preview-unlock.png` / `unlock.png` / `preview/` | theme switcher artwork |
| `icons.theme` | icon set name for the GNOME icon flow |

A theme installed from a git repo deliberately cannot ship `*.lua`, a terminal config or `vscode.json` — those name programs that get launched, so Hexciri/Omarchy generates them from the palette instead. They are not in here.

## Theme.toml

`theme.toml` is the single source of truth for new clients:

- `[theme]` sets `name = "Sakurazuki"`, `author`, `description`, and `mode = "dark"`.
- `[colors]` carries the full palette, preserving every key from the legacy `colors.toml` (semantic roles, backgrounds/foregrounds, ANSI `color0`–`color15`, legacy short aliases, named hues and bright variants).
- `[hyprland]` carries the active/inactive border gradients (`rgba(b6849dee) rgba(a1809acc) 45deg` and `rgba(655763aa)`), which unpack back to the legacy `hyprland_active_border`/`hyprland_inactive_border` keys.
- `[shell.*]` carries every Quickshell surface setting that used to live in `shell.toml` (bar, hyprland border tokens, controls, spacing, font, popups, tooltip, notifications, launcher, menu, polkit, lock, image-picker). Keys use `_` where `shell.toml` uses `-`; unpack writes them back out as `shell.toml` settings at apply time.

`backgrounds/sakura.png` stays a normal file beside `theme.toml`. `theme.toml` replaces the generated palette/config files only; wallpapers, previews and `icons.theme` are untouched.

Validate a local checkout with:

```bash
hexciri-theme-validate theme.toml
```

### Mode

Sakurazuki is dark-only. `[theme] mode = "dark"` is the starting mode and the palette has no light section, so:

```bash
hexciri theme mode        # dark
hexciri theme mode light  # refused: Sakurazuki has no light mode
```

There are no `backgrounds/light/` or `backgrounds/dark/` split wallpapers; the single `backgrounds/sakura.png` applies to the dark mode.

### Settings

The handcrafted Quickshell settings moved into `[shell.*]` in `theme.toml`; for example `[shell.bar]` keeps `background = "#14111A"`, `background_alpha = 1.0`, `size_horizontal = 28`, `size_vertical = 30`, and `[shell.menu]` keeps the transparent selected row and border gradient. Applying the theme unpacks them to `unpacked/settings/shell.toml` and merges them over the generated shell config, producing the same values as the legacy `shell.toml`.

### Legacy compatibility and rollback

Both legacy files remain in the repo on purpose:

- Older Hexciri/Omarchy ignores `theme.toml` and applies `colors.toml` + `shell.toml` + `backgrounds/` exactly as before.
- New Hexciri uses `theme.toml` when present and regenerates `colors.toml`/`shell.toml` from it; the generated palette, wallpapers and shell settings match the legacy files.
- To roll back a client, just install the older Hexciri/Omarchy or delete/revert `theme.toml`; the legacy files are still there and valid.

Local legacy rollback was checked by applying this repo through both the current theme.toml pipeline and the pre-theme.toml (legacy) Hexciri tree: both stage the same 58-key palette, byte-identical `backgrounds/sakura.png` and identical `shell.toml` key/value pairs.

## Palette

Near-black plum base, muted rose accents, moonlit blue highlights.

| Role   | Color     |
|--------|-----------|
| bg     | `#14111A` |
| fg     | `#D8D0DC` |
| accent | `#B6849D` |
| muted  | `#6B5E72` |
| red    | `#8D5F74` |
| green  | `#6F7B8F` |
| yellow | `#9A84A2` |
| blue   | `#A87692` |
| magenta| `#947598` |
| cyan   | `#7E95C1` |

`hyprland_active_border` is a rose → moonlit gradient (`rgba(b6849dee) rgba(a1809acc) 45deg`), `hyprland_inactive_border` is a muted plum (`rgba(655763aa)`). The full palette, including ANSI `color0`–`color15`, bright variants and compatibility aliases, lives in `theme.toml` under `[colors]` and is mirrored in legacy `colors.toml`.

## Notes

- `theme.toml` is the canonical source for new clients. Legacy `colors.toml` and `shell.toml` stay in sync as byte-level compatibility mirrors for older clients and rollbacks.
- No `*.lua`, `alacritty.toml`, `foot.ini`, `ghostty.conf`, `kitty.conf`, or `vscode.json` is shipped, per Hexciri/Omarchy installed-theme rules. Hyprland, Neovim and terminal configs are generated at apply time.
- `shell.toml` merged into `[shell.*]`; the old `shell.lock.toml` is unnecessary because `[lock]` lives in the shell settings.
- Hyprland borders are unpacked from `[hyprland]` into the generated `colors.toml` as `hyprland_active_border`/`hyprland_inactive_border` and rendered via the Hyprland template.

## Template

Structure templated from [OldJobobo/omarchy-dune-theme](https://github.com/OldJobobo/omarchy-dune-theme), converted to the #8720 `theme.toml` flow while keeping the strict minimal file list and legacy mirrors.

## Preview

![Preview 1](preview/preview-1.png)
![Preview 2](preview/preview-2.png)
