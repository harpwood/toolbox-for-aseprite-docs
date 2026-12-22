---
title: Palette
nav_order: 4
---

# Palette
{: .no_toc }

A movable palette that follows the sprite and frame you are working on.

1. TOC
{:toc}

## Picking colors

- **Tap a color** to make it the **foreground** color.
- **Right-click a color** to make it the **background** color. With a pen, set the pen's
  side button to *right-click* in your tablet driver (see
  [Working without a keyboard](pen-and-keyboard.md#right-click-with-the-pen)).
- Markers show the current colors: a small triangle in the **top-left** corner marks the
  foreground color, one in the **bottom-right** corner marks the background color. They
  follow color changes made anywhere (Aseprite's palette, the eyedropper, Swap Colors...).
- In an **indexed** sprite, ToolBox sets the color by its palette index.
- If the same color appears more than once in the palette, the marker stays on the entry
  you tapped.

## Editing the palette

You can change the palette right on the panel. Each change is **one undo step** (Ctrl+Z, or
*Undo* on [Tools](tools.md)).

- **Add a missing color.** When the foreground color is not in the palette, a red **!**
  cell appears after the last color; a yellow **!** does the same for the background
  color. Tap it to add that color to the palette (the same as Aseprite's own add-color
  button). There is no **!** when the color is transparent, when the palette is full
  (256 colors) or when no sprite is open.
- **Move a color.** Press on a color and drag it: a bar in the color shows where it will
  go. Let go to drop it there. A short tap still picks the color, the drag starts only
  after the pen has moved a little. In an indexed sprite the pixels keep their colors
  (Aseprite remaps them).
- **Delete a color.** Drag it **outside** the panel and let go.

{: .warning }
In an **indexed** sprite, deleting works like Aseprite's own delete: pixels keep their
index number. The colors after the deleted one move down one place, so the pixels that
used them change color, and pixels of a deleted last color disappear. Use Undo if the
result is not what you wanted.

## Following your work

- The panel always shows the palette of the **active sprite**. Switch tabs and it switches
  with you.
- Sprites with **different palettes per frame** are supported: the panel shows the palette in
  effect for the current frame.
- When the palette changes (colors added, removed or edited), the panel updates by itself.
- With **no sprite open**, the panel shows one empty row and waits for the next sprite.

## Size and scrolling

- **Make the window wider or narrower** and the colors re-flow to fit.
- The **height follows the palette size**, with no row limit, up to the height of
  Aseprite's window. A scrollbar appears only when the palette does not fit.
- If the panel does not fit below the place where you put it, it moves up; it returns to
  your place when a smaller palette fits there again.
- **Scroll** with the mouse wheel, by dragging the scrollbar, or by tapping the scrollbar's
  track (the view jumps to where you tapped).
- **Ctrl + mouse wheel** over the panel makes the color cells bigger or smaller (8 to 32
  pixels; wheel up = bigger). The window keeps its width and fits its height. This needs
  a mouse wheel.
- Position, width and cell size are remembered.

## Settings

The Palette has no Settings window. The only thing to set is the cell size, with
Ctrl + mouse wheel.

## Tip: a new palette from your sprite

To make a palette out of the colors of your drawing, add the soft key
**New Palette from Sprite** to [My Shortcuts](my-shortcuts.md). It opens Aseprite's own
dialog, which works in Advanced Mode too.
