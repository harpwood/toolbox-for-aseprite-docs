---
title: Troubleshooting
nav_order: 9
---

# Troubleshooting and questions
{: .no_toc }

1. TOC
{:toc}

## I'm in Advanced Mode and cannot open the panels

The menus are hidden in Advanced Mode. Give *Show/Hide Panels* (or each panel) a
keyboard shortcut in **Edit > Keyboard Shortcuts** (type **ToolBox** in the search box),
ideally on a tablet express key, and keep
**File > ToolBox > Open Panels at Startup** ticked. Or leave Advanced Mode with **Ctrl+F**.
See [Getting started](getting-started.md#using-toolbox-in-advanced-mode).

## A panel is in a strange place or too small

Drag it by its title bar and resize it; the new place and size are remembered. If it was
moved because Aseprite's window got smaller, make the window big again and hide and show
the panel: with **Show/Hide Panels** twice (all panels), or by tapping its button on the
[Invoker](invoker.md) twice (one panel). The panel goes back to the last place you chose. To put every panel
back where it started, use **File > ToolBox > Reset All...** (this also resets your items
and buttons).

## The Tools highlight shows the wrong tool

It catches up within a fraction of a second when the tool is changed outside ToolBox. If it
does not, tap any tool on the panel.

## The Palette does not change when I switch sprites

It should follow the active sprite at once. If it shows the old palette, close and open the
Palette panel and [report it](https://harpwood.itch.io/toolbox-for-aseprite).

## A soft key says "There is no command named ..."

That command does not exist in your Aseprite version. Remove the button in My Shortcuts
Settings, or pick another command. Names are case-sensitive.

## A soft key does nothing

Most actions need an open sprite, and some need a selection. Commands added by name run
without options; some of them do nothing without options.

## I removed a button by mistake

Remove has no undo. Add it again with **Add...**, or use **Reset to defaults** to get the
default buttons back.

## I tapped a soft key and the panels are gone

*ToolBox: My Shortcuts* and *ToolBox: Show/Hide Panels* close the panel they are on. Bring
the panels back with the [Invoker](invoker.md), **File > ToolBox > Show/Hide Panels** or its
keyboard shortcut.

## The ToolBox Lite question keeps coming back

After **Skip**, ToolBox asks again at the next start of Aseprite. Tick **Never ask again**
before you press Skip (or Import) to stop it.

## My settings are gone after reinstalling

Uninstalling the extension deletes its settings. To update, install the new version over
the old one: Aseprite replaces it and keeps your settings.

## Can a soft key hold Shift, Ctrl, Alt or Space?

No. Scripts and extensions cannot press keys. See
[Working without a keyboard](pen-and-keyboard.md#modifier-keys-shift-ctrl-alt-space).

## Can I move the context bar (brush size and so on)?

No. Aseprite does not let extensions move or hide it.

## Reporting a problem

Please include:

- your system (Windows, macOS, Linux and version) and Aseprite version,
- the ToolBox version (**File > ToolBox > About ToolBox...**),
- what you did, what you expected, and what happened,
- any message ToolBox showed. Messages starting with *ToolBox:* appear in Aseprite's
  console window.

Report it in the [comments of the itch.io page](https://harpwood.itch.io/toolbox-for-aseprite).
