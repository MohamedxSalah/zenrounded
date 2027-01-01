# GNOME Rounded Menus

Rounded context menus for Zen Browser that use your GNOME accent color.

## Install with Sine
1. Push these files to the root of a public GitHub repo.
2. Open Zen Settings > Sine and enter `YOUR_USERNAME/zen-gnome-menus` in the unpublished mod field.
3. Restart Zen.

## If something looks off
- Square or GTK-looking menus: in `about:config`, set `widget.gtk.native-context-menus` to `false`, then restart.
- Wrong accent: you need GNOME 47 or later. Flatpak installs also need `xdg-desktop-portal-gnome`.

## Settings
- Corner roundness: any size with `px` (default `22px`)
- Soft accent highlight instead of solid
- Compact menu rows
