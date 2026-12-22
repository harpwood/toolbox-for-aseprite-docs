---
title: Working without a keyboard
nav_order: 7
---

# Working without a keyboard
{: .no_toc }

1. TOC
{:toc}

## Right-click with the pen

The [Palette](palette.md) sets the **background** color with a right-click. Most tablet
drivers let you set one of the pen's side buttons to *right-click* (often it already is).
Look for the pen settings in your tablet driver (Wacom, XP-Pen, Huion and others).

## Modifier keys (Shift, Ctrl, Alt, Space)

Some Aseprite features need a key **held down** while you draw: Shift for straight lines,
Ctrl or Alt for some tool tricks, Space to move the view. **Scripts and extensions cannot
press or hold keys**, so ToolBox cannot add soft keys for them. Use one of these instead:

| System | Options |
|---|---|
| **Tablet driver** (all systems) | Set an express key or a pen button to Shift, Ctrl, Alt or Space. This is usually the most comfortable way. |
| **Windows** | *Sticky Keys*: Shift, Ctrl and Alt stay pressed after one tap until the next key. Turn it on in the accessibility settings (keyboard section). The on-screen keyboard also has modifier keys. |
| **macOS** | *Sticky Keys* or the *Accessibility Keyboard* (an on-screen keyboard), both in System Settings > Accessibility. |
| **Linux** | *Sticky Keys* (AccessX), usually in the desktop's accessibility or typing settings, or an on-screen keyboard. |

{: .note }
Where these settings are found depends on your system version and desktop.

## Tablet express keys

Express keys can send keyboard shortcuts. Combine that with Aseprite's
**Edit > Keyboard Shortcuts**:

1. Give a ToolBox menu item a shortcut in Aseprite, for example *Show/Hide Panels*. In
   **Edit > Keyboard Shortcuts**, type **ToolBox** in the search box to find them all (see
   [Getting started](getting-started.md#using-toolbox-in-advanced-mode)).
2. Set an express key to send that shortcut.

A good candidate for an express key: **Show/Hide Panels**.

## The brush size and the context bar

Brush size, ink, opacity and the other tool options are in Aseprite's **context bar** at the
top of the window. It stays visible in Advanced Mode, so you can change them with the pen.
For size and shape you can also add soft keys to My Shortcuts
([Brush and eraser](my-shortcuts.md#brush-and-eraser)).
