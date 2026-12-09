# Launchpad Linux

The macOS Launchpad for a Wayland desktop: a full-screen overlay over your blurred desktop with every app as a big
icon and its name, sorted A to Z, in pages. Built for [Umbriel](https://github.com/noctalia-dev/umbriel) and
[Noctalia](https://github.com/noctalia-dev/noctalia) (wlr-layer-shell, live compositor blur, the shell's colours),
but it only needs a compositor with layer-shell.

- **Keyboard first**: arrows, Enter, Esc, Page Up / Down; **type the first letters of an app to jump to it**.
  The mouse pointer hides the moment you use the keyboard, and hovering only selects after the mouse really moves,
  so a resting pointer never highlights the wrong icon.
- **Mouse**: click an app, click the background to close, the wheel turns a page; a two-finger swipe drags the pages along with your fingers and settles on the nearest one. Three / four finger swipes and dragging the empty background sideways turn the pages as well (a four finger swipe needs a compositor that hands the gesture to the overlay).
- **Touchscreen**: tap an app to open it, tap the background to close; slide one finger sideways (starting anywhere, on an icon too) to turn the pages, like a phone's home screen; press and hold an icon to pick it up and rearrange. Two or more fingers (a four finger swipe) move the pages too and never open anything. `LP_DEBUG=1` prints what touches and swipes did.
- **Rearrange like Launchpad**: press an icon and drag it (mouse, or a three finger drag; a long press picks it up too); drop on an icon's edge to put it there, on its
  middle to make a **folder** (rename it by clicking its name); hold at the screen edge to turn the page.
- **Settings** (gear, or Ctrl+,): hide apps or whole folders from Launchpad, sort A to Z again.
- **Background app with a tray icon**: starts at login, `launchpad-toggle` opens / closes it in milliseconds.
- **Theme**: colours from the active Noctalia palette, font from GTK; falls back to Catppuccin Mocha.

## Install

Needs `python-gobject`, `gtk4`, `gtk4-layer-shell` (Arch: `sudo pacman -S python-gobject gtk4 gtk4-layer-shell`).

    ./install.sh        # command, icon, launcher entry, user service (starts now and at login)

Bind `launchpad-toggle` to a key. For the blurred background add a layer rule to Umbriel's config:

    [[layer_rule]]
    match.namespace = "^launchpad-linux$"
    blur = true
    blur_ignore_alpha = 0.1
    blur_optimized = false

Without it the background is just a dark tint.

## Files

| | |
|---|---|
| `launchpad-linux` | the app (GTK4 + layer-shell + a StatusNotifierItem tray icon written on the session bus) |
| `layout.py` | the layout: hidden apps, order, folders; saved in `~/.config/launchpad-linux/layout.json` |
| `launchpad-toggle` | open / close it through D-Bus (what a keyboard shortcut should run) |
| `test_layout.py` | tests for `layout.py` (`python3 test_layout.py`) |

`launchpad-linux --help` lists the command line (`--background`, `--settings`, `--quit`, `--list`).
