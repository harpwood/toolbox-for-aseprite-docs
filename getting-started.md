---
title: Getting started
nav_order: 2
---

# Getting started
{: .no_toc }

1. TOC
{:toc}

## Install

1. Download the `.aseprite-extension` file from your itch.io download page.
2. In Aseprite, open **Edit > Preferences > Extensions**, click **Add Extension** and pick the
   file. (Double-clicking the file usually works too.)
3. A new submenu appears: **File > ToolBox**.

Nothing opens on its own the first time. Open the panels as shown below.

### Coming from the loose scripts

If you used the earlier ToolBox **scripts** (the files you put in Aseprite's scripts folder),
remove them after installing the extension, so you do not run two copies of the same panels.
Open the folder with **File > Scripts > Open Scripts Folder** and delete the old ToolBox
files (`Tools.lua`, `Palette.lua`, `My Shortcuts.lua`, `Toolbox Common.lua`), then use
**File > Scripts > Rescan Scripts Folder**.

The first time the extension starts, it moves the scripts' settings into the extension
once, so your items and buttons are kept.

### Coming from ToolBox Lite

<!-- When the ToolBox Lite itch.io page opens, link "ToolBox Lite" again: https://harpwood.itch.io/toolbox-lite-for-aseprite -->
If ToolBox finds settings from ToolBox Lite, it asks whether to import them, just before the first panel opens:

- **Import** replaces your current ToolBox items, buttons and window positions with the
  ones from ToolBox Lite. You are not asked again (unless you use [Reset All](#reset-all)).
- **Skip** keeps ToolBox as it is. You are asked again the next time you start Aseprite.
- Tick **Never ask again** to stop the question for good, whichever button you press (or if
  you just close the window). Reset All does not bring the question back after that.

ToolBox Lite itself is never changed.

## The ToolBox menu

Everything is under **File > ToolBox**:

| Item | What it does |
|---|---|
| **Tools** | Opens or closes the [Tools](tools.md) panel. A tick shows it is open. |
| **Palette** | Opens or closes the [Palette](palette.md) panel. |
| **My Shortcuts** | Opens or closes the [My Shortcuts](my-shortcuts.md) panel. |
| **Invoker** | Opens or closes the [Invoker](invoker.md), a tiny panel with one button per panel. It has its own section in the menu because Show/Hide Panels never hides it. |
| **Show/Hide Panels** | If any of Tools, Palette or My Shortcuts is open: closes them and remembers which were open. Otherwise: opens those again (all three the first time). The Invoker is not affected. |
| **Open Panels at Startup** | When ticked (the default), the panels that were open when you closed Aseprite open again at the next start. |
| **Reset All...** | Puts every ToolBox setting back to its default. Asks first. See [Reset All](#reset-all). |
| **About ToolBox...** | Version and short information. |

## Using ToolBox in Advanced Mode

In Advanced Mode (**View > Advanced Mode**, default shortcut **Ctrl+F**) Aseprite hides its
menus, so the File menu is not there. You have five ways to reach the panels:

1. **Open Panels at Startup.** Leave it ticked: open the panels once, and they come back
   every time you start Aseprite.
2. **Keyboard shortcuts.** Every item of the ToolBox menu is a command, so each one can have
   its own shortcut. Open **Edit > Keyboard Shortcuts** and type **ToolBox** in the search
   box: every ToolBox command is listed (as *File > ToolBox > ...*). Assign a key, then map
   that key to an express key of your tablet in the tablet driver. **Show/Hide Panels** is a
   good first choice. *About ToolBox...* reminds you of this too.
3. **Soft keys.** [My Shortcuts](my-shortcuts.md#toolbox-panels) can have keys that open and
   close the panels (*ToolBox: Tools*, *ToolBox: Palette*, *ToolBox: My Shortcuts*,
   *ToolBox: Show/Hide Panels*). A key that closes My Shortcuts itself can't bring it back:
   for that you still need way 1, 2, 4 or 5.
4. **The Invoker.** Open the [Invoker](invoker.md) once: it stays on screen when the
   panels are hidden, and its three buttons bring them back with a tap.
5. **Leave Advanced Mode.** Press Ctrl+F again. So the pen can leave the mode too, turn on
   the *Advanced Mode* item in [Tools Settings](tools.md#tools-settings) (it shows as **A**
   on the panel), or add *Advanced Mode* from the catalog as a
   [soft key](my-shortcuts.md#from-catalog).

## Panels in general

- Panels are small floating windows. Drag them by the title bar wherever you like.
- **Position and size are remembered**, also after a restart. The same goes for the
  *Tools Settings*, *My Shortcuts Settings* and *Add Shortcut* windows: they open where you
  last left them (centred only the first time).
- A panel always opens **fully inside Aseprite's window**. If Aseprite's window has become
  smaller, the panel is moved inside it, but the place you chose is kept: when the window is
  big again, hide and show the panels (Show/Hide Panels twice, or a panel's button on the
  [Invoker](invoker.md) twice) and they are back where you put them. Only the moves you make yourself are saved.
- Close a panel with its window's close button, its menu item, or Show/Hide Panels.
- Changes in a panel's **Settings** apply and save at once. There is no OK or Cancel: tap
  **Done** when you are finished.
- **Reset to defaults** in a Settings window affects only that panel, and asks first.

## Reset All

**File > ToolBox > Reset All...** asks *Reset all ToolBox settings?*. **Reset** puts the
items, buttons and window positions of all panels back to their defaults; panels that were
open open again with the defaults. **Cancel** changes nothing.

## Update

Install the new `.aseprite-extension` file the same way (Edit > Preferences > Extensions >
Add Extension). Aseprite asks whether to update the installed extension: say yes. The new
version replaces the old one, and your panels, soft keys and positions are kept. Restart
Aseprite afterwards.

## Uninstall or disable

In **Edit > Preferences > Extensions**, select *ToolBox for Aseprite* and disable or
uninstall it. The panels close at once.

{: .warning }
**Uninstall deletes your ToolBox settings** (items, soft keys, positions). Disabling keeps
them. To update, install the new version over the old one instead of uninstalling first.

## Where settings are kept

ToolBox keeps all its settings in Aseprite's own extension preferences, inside the
extension's folder. There is no separate settings file to look after. They survive updates
and are removed when you uninstall.
