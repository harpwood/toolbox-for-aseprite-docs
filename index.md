---
title: Home
nav_order: 1
---

# ToolBox for Aseprite

Floating panels for drawing in Aseprite **with a pen, without a keyboard**, built around
Aseprite's **Advanced Mode**.
{: .fs-6 .fw-300 }

{: .note }
ToolBox is in **closed beta**. These pages describe version 0.3.1 beta.

## What it is

Advanced Mode (Ctrl+F) hides almost all of Aseprite's interface and leaves you the canvas.
That is great for drawing, but on a screen tablet or a 2-in-1 in tablet mode you lose the
tools, the palette and the menus, and the keyboard is out of reach.

ToolBox gives you three small floating panels that bring back only what you need while you
draw. Each one is a single tap away:

| Panel | What it does |
|---|---|
| [Tools](tools.md) | Aseprite's own tool icons. The active tool is highlighted. You choose which tools are shown. |
| [Palette](palette.md) | The palette of the sprite you are working on. Tap a color for the foreground, right-click for the background. Add, move and delete colors right on the panel. |
| [Invoker](invoker.md) | Optional. Three small buttons that show and hide the panels above, and stay on screen when you hide them. |
| [My Shortcuts](my-shortcuts.md) | Your own **soft keys**: on-screen buttons for actions such as Flip, New Layer, Toggle Grid, brush size and shape, any Aseprite command or another script. |

## Who it is for

- Screen tablets with a pen (Wacom, XP-Pen, Huion and others) connected to a computer.
- 2-in-1 laptops whose keyboard is hard to reach in tablet mode.
- Linux tablets and similar devices.

It works with a mouse too, but every button is made to be tapped with a pen.

## Design: calm, not busy

ToolBox follows one rule: every feature must make a drawing session calmer, not busier.

- **Few things on screen.** Small panels and few items on first use. You add what you need.
- **Native look.** The panels use Aseprite's own icons and theme, so they feel like part of
  Aseprite.
- **Made for Advanced Mode.** The panels open from a keyboard shortcut (which you can map
  to a tablet key) or by themselves when Aseprite starts, so you never need the hidden menus.
- **Remembers everything.** Positions, sizes and your choices are kept between sessions.

## Start here

1. [Install ToolBox and open the panels](getting-started.md)
2. [Work without a keyboard](pen-and-keyboard.md): pen side button, modifier keys, tablet keys
3. Learn each panel: [Tools](tools.md), [Palette](palette.md), [My Shortcuts](my-shortcuts.md),
   [Invoker](invoker.md)
4. Look up a command name in the [Cheat Sheet](cheat-sheet.md)
5. See what is coming next in the [Roadmap](roadmap.md)

## Requirements

- Aseprite v1.3 (ToolBox is developed and tested on **Aseprite v1.3.18**; older versions
  are not tested).
- Windows, macOS or Linux.

## License

ToolBox for Aseprite is a paid extension, licensed per user. See [License](license.md).
