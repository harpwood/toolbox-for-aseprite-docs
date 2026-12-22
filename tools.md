---
title: Tools
nav_order: 3
---

# Tools
{: .no_toc }

A floating panel with Aseprite's own tool icons. Tap an icon to pick that tool.

1. TOC
{:toc}

## Using the panel

- **Tap a tool** to make it the active tool. The active tool is shown pushed in.
- The highlight follows the active tool **wherever you change it**: on the panel, with a
  soft key in My Shortcuts, from Aseprite's own tool bar or from the keyboard.
- Some items are actions, not tools. They show a short text instead of an icon
  (see [Text items](#text-items)).
- The **≡** button at the bottom opens [Tools Settings](#tools-settings).

### Size and layout

- The first time, the panel opens as a narrow column, **one button per row**.
- **Make the window wider** to get more buttons per row. The buttons re-wrap and the
  **height fits the buttons by itself** shortly after.
- Items are kept in groups (drawing, selection, view, fill...). A thin line separates the
  groups.
- Position and width are remembered.

## Tools Settings

Tap **≡** to open *Tools Settings*. It shows every available item, as it looks on the panel.

- **Tap an item to show or hide it.** Shown items have a button frame, hidden ones are
  faded. The panel updates at once.
- The line under the items tells you what your last tap did (for example *Lasso: shown*).
- **Reset to defaults** brings back the default items. It asks first: *Reset* or *Cancel*.
- **Done** closes the window. Your choice is already saved.
- The window opens where you last left it.

## Available items

Items marked **default** are shown the first time (and after Reset to defaults).

| Group | Item | What it does | Default |
|---|---|---|:-:|
| Draw | Pen | Pencil tool | ✓ |
| | Eraser | Eraser tool | ✓ |
| Selection | Rect Sel | Rectangular Marquee tool | ✓ |
| | Ell Sel | Elliptical Marquee tool | |
| | Lasso | Lasso tool | |
| | Poly Lasso | Polygonal Lasso tool | |
| | Wand | Magic Wand tool | |
| View / Pick | Zoom | Zoom tool | |
| | Zoom + | Zoom in one step | |
| | Zoom - | Zoom out one step | |
| | Move | Move tool | ✓ |
| | Slice | Slice tool | |
| | Eye | Eyedropper tool | ✓ |
| Fill | Bucket | Paint Bucket tool | ✓ |
| | Gradient | Gradient tool | |
| Lines | Line | Line tool | |
| | Curve | Curve tool | |
| Shapes | Rect | Rectangle tool | |
| | Fill Rect | Filled Rectangle tool | |
| | Circle | Ellipse tool | |
| | Fill Circle | Filled Ellipse tool | |
| Freeform | Contour | Contour tool | |
| | Poly | Polygon tool | |
| Effects | Blur | Blur tool | |
| | Jumble | Jumble tool | |
| | Spray | Spray tool | |
| Text | Text | Text tool | |
| Edit | Copy | Copy | |
| | Paste | Paste | |
| | Undo | Undo | ✓ |
| | Redo | Redo | ✓ |
| | Deselect | Deselect | |
| | Clear | Delete the selected pixels (Edit > Delete) | |
| Misc | Hand | Hand tool | ✓ |
| | Fit | Fit the sprite on screen | |
| | Swap Colors | Swap foreground and background colors | |
| | Advanced Mode | Turn Advanced Mode on or off | |

{: .note }
Actions (Copy, Undo, Fit and the others) do nothing when no sprite is open, except *Swap Colors* and
*Advanced Mode*.

## Text items

Items without a native icon show a short text on the panel:

| On the panel | Item |
|:-:|---|
| + | Zoom + |
| - | Zoom - |
| C | Copy |
| P | Paste |
| U | Undo |
| R | Redo |
| D | Deselect |
| Cl | Clear |
| F | Fit |
| S | Swap Colors |
| A | Advanced Mode |

Settings shows a slightly longer name for these (*Z +*, *Desel*, *Adv*...).

## Tips

- Keep the panel short: 7 or 8 items you use all the time. Put rarer actions on
  [My Shortcuts](my-shortcuts.md).
- Brush size, ink and the other tool options stay in Aseprite's context bar at the top,
  which remains visible in Advanced Mode.
