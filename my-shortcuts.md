---
title: My Shortcuts
nav_order: 5
---

# My Shortcuts
{: .no_toc }

A panel of **soft keys**: on-screen buttons that you tap with the pen. Each one runs an
action you choose.

1. TOC
{:toc}

{: .note }
Soft keys are buttons on the screen. They are not keyboard shortcuts, and they cannot hold
down keys such as Shift, Ctrl, Alt or Space. See [Working without a keyboard](pen-and-keyboard.md).

## The panel

- **Tap a button** to run its action.
- The first time, the panel has four buttons, one per row: **Flip H**, **Toggle Grid**,
  **New Layer** and **Preview Window**.
- Buttons can be arranged in **groups** with separators, and each group can have its own
  number of buttons per row (up to 8).
- **Settings** at the bottom opens [My Shortcuts Settings](#my-shortcuts-settings).
- Position is remembered.

A button can run one of three kinds of action:

| Kind | Example | Shown in Settings as |
|---|---|---|
| **Catalog action**: ready-made actions, some with fixed options | Flip H, Rotate 90, Zoom 100% | `Flip H` |
| **Aseprite command**: any command by its name | `ShowPixelGrid` | `Show Pixel Grid  (command)` |
| **Script**: another Lua script | `my-export.lua` | `my-export  (script)` |

## My Shortcuts Settings

Tap **Settings** on the panel. Every change applies to the panel and is saved at once.

**The list.** All buttons and separators, top to bottom, in panel order. Tap a row to
select it. The list scrolls with the wheel or its scrollbar when it is long. The line under
the list tells you what your last action did.

**Selected button**

| Control | What it does |
|---|---|
| **Up** / **Down** | Moves the selected row up or down. |
| **Remove** | Removes the selected row. There is no undo. |
| **Name** + **Rename** | Type a new text and tap Rename. A button needs a text; a separator may have none. |
| **Cols -** / **Cols +** | For a separator only: buttons per row in the group below it (1 to 8). |

**Bottom bar**

| Control | What it does |
|---|---|
| **Reset to defaults** | Brings back the four default buttons. Asks first: *Reset* or *Cancel*. |
| **Add...** | Opens [Add Shortcut](#add-shortcut). |
| **Done** | Closes Settings. Everything is already saved. |

## Add Shortcut

**Add...** opens the *Add Shortcut* window. It has four sections; each has its own **Add**
button, so you can add several things before you tap **Done**. While this window is open,
the other ToolBox windows wait; the panel is rebuilt when you close it. The window opens
where you last left it.

**Add always puts the new row at the end of the list.** Use **Up** / **Down** in Settings
to move it. A separator sets the buttons per row of the buttons *below* it, so to start a
new group, add its separator first, then its buttons.

### From catalog

Pick an action from the list (A to Z). **Label** is filled in with the action's name:
change it to whatever you want the button to say, then tap **Add**. An empty Label uses
the action's name.

| Action | What it does |
|---|---|
| Advanced Mode | Turns Advanced Mode on or off |
| Blur | Picks the Blur tool |
| Cancel (Esc) | Cancels the current operation, like the Esc key |
| Clear | Deletes the selected pixels (Edit > Delete) |
| Contour | Picks the Contour tool |
| Copy | Copy |
| Curve | Picks the Curve tool |
| Cut | Cut |
| Delete Layer | Deletes the active layer |
| Deselect | Deselect |
| Duplicate Layer | Duplicates the active layer |
| Ellipse | Picks the Ellipse tool |
| Elliptical Marquee | Picks the Elliptical Marquee tool |
| Eraser | Picks the Eraser tool |
| Export As | File > Export > Export As... |
| Export Sprite Sheet | Opens Export Sprite Sheet |
| Eyedropper | Picks the Eyedropper tool |
| Filled Ellipse | Picks the Filled Ellipse tool |
| Filled Rect | Picks the Filled Rectangle tool |
| Fit Screen | Fits the sprite on screen |
| Flip H / Flip V | Flips the selection horizontally / vertically (with no selection: the active cel) |
| Gradient | Picks the Gradient tool |
| Hand | Picks the Hand tool |
| Invert Selection | Inverts the selection |
| Jumble | Picks the Jumble tool |
| Lasso | Picks the Lasso tool |
| Line | Picks the Line tool |
| Magic Wand | Picks the Magic Wand tool |
| Marquee | Picks the Rectangular Marquee tool |
| Merge Down | Merges the active layer into the one below |
| Move | Picks the Move tool |
| New | File > New... |
| New Frame | New frame |
| New Group | New layer group (Layer > New... > New Group) |
| New Layer | New layer |
| New Palette from Sprite | Opens Aseprite's dialog to create a palette from the sprite's colors |
| Next Frame / Prev Frame | Goes to the next / previous frame |
| Onion Skin | Turns onion skin on or off |
| Open | File > Open... |
| Paint Bucket | Picks the Paint Bucket tool |
| Paste | Paste |
| Pencil | Picks the Pencil tool |
| Play/Stop | Plays or stops the animation |
| Polygon | Picks the Polygon tool |
| Polygonal Lasso | Picks the Polygonal Lasso tool |
| Preview Window | Shows or hides the preview window |
| Rectangle | Picks the Rectangle tool |
| Redo | Redo |
| Rotate 90 | Rotates the selection 90° (with no selection: the active cel) |
| Save / Save As | Saves the sprite / saves it under a new name |
| Select All | Selects the whole canvas |
| Slice | Picks the Slice tool |
| Snap to Grid | Turns snap to grid on or off |
| Spray | Picks the Spray tool |
| Swap FG/BG Colors | Swaps the foreground and background colors |
| Text | Picks the Text tool |
| Toggle Grid | Shows or hides the grid |
| Undo | Undo |
| Zoom 100% | Sets the zoom to 100% |
| Zoom In / Zoom Out | Zooms in / out one step |
| Zoom Tool | Picks the Zoom tool |

Tools are in the same list by name (*Pencil*, *Eraser*, *Zoom Tool*...): the same tools as
the [Tools](tools.md) panel.

#### Brush and eraser

| Action | What it does |
|---|---|
| Brush Size + / Brush Size - | Makes the brush of the tool you are using one step bigger / smaller |
| Brush Shape (cycle) | Changes the brush shape of the tool you are using: circle, square, line, circle... |
| Brush Shape: Circle / Square / Line | Sets that brush shape for the tool you are using |
| Eraser Size + / Eraser Size - | Makes the **Eraser's** brush bigger / smaller, while you stay on your current tool |
| Eraser Shape (cycle) | Changes the **Eraser's** brush shape, while you stay on your current tool |

The context bar shows the new size and shape at once. The Eraser keys switch to the Eraser
for a moment and back, so the Eraser is ready the way you want when you pick it. A custom
(image) brush goes back to a circle on *Brush Shape (cycle)*.

#### ToolBox panels

| Action | Suggested label | What it does |
|---|---|---|
| ToolBox: Tools | Tools | Opens or closes the Tools panel |
| ToolBox: Palette | Palette | Opens or closes the Palette panel |
| ToolBox: My Shortcuts | My Shortcuts | Opens or closes the My Shortcuts panel |
| ToolBox: Show/Hide Panels | Show/Hide Panels | Same as *File > ToolBox > Show/Hide Panels* |
| ToolBox: Invoker | Invoker | Opens or closes the [Invoker](invoker.md) |

Each works like the menu item with the same name: handy in Advanced Mode, where the menu is
hidden.

{: .note }
*ToolBox: My Shortcuts* and *ToolBox: Show/Hide Panels* also close the panel you tap them
on. To bring the panels back, use the menu item, its keyboard shortcut or a tablet express
key, or the [Invoker](invoker.md) (see
[Getting started](getting-started.md#using-toolbox-in-advanced-mode)).

### Aseprite command

Use this for any Aseprite command that is not in the catalog.

1. Pick a command in the **Command** list. **Label** is filled with a readable name
   (for example `NewLayer` becomes *New Layer*). You can change it.
2. Tap **Add**.

The list shows Aseprite's **internal command names**, not the menu names. For example,
*View > Preview > Preview* is `TogglePreview`. Use the [Cheat Sheet](cheat-sheet.md) to find
the command name of a menu item.

**Or by name:** type a command name that is not in the list. A typed name wins over the
list. Names are case-sensitive (`NewLayer`, not `newlayer`). If Aseprite has no command with
that name, ToolBox tells you and adds nothing.

{: .important }
Commands added this way run **without options**. Commands that need options to do
something useful (zoom to a given level, flip, rotate, change brush size, scroll...) are not
in the list. For some of them the catalog has a ready-made version (Zoom 100%, Flip H,
Rotate 90...).

### Another Lua script

Pick a `.lua` file and tap **Add**. The file dialog starts in Aseprite's scripts folder. The
button gets the file's name; rename it in Settings if you like.

{: .note }
If the scripts folder does not exist yet (for example on a fresh macOS install), create it
first with **File > Scripts > Open Scripts Folder**.

### Separator / group settings

A separator starts a new group of buttons.

- **Title** (optional): shown on the separator line.
- **Buttons per row**: 1 to 8, for the buttons below the separator.

A separator with **no buttons above it** (for example at the very top of the list) draws no
line, unless it has a title. It only sets the buttons per row of the group below. This is
how you set the number of columns of the first group. In the list it is shown as
`[group: 2 per row]`.

## Example: a "Files" group

A group of file commands, two buttons per row, so you can open, save and export without the
hidden File menu:

1. In Settings, tap **Add...**.
2. Under *Separator / group settings*: Title `Files`, Buttons per row `2`, tap **Add**.
3. Under *Aseprite command*, add these one by one (pick the command, tap **Add**):

| Command name | Label (filled in for you) | Menu item |
|---|---|---|
| `NewFile` | New File | File > New... |
| `OpenFile` | Open File | File > Open... |
| `CloseFile` | Close File | File > Close |
| `CloseAllFiles` | Close All Files | File > Close All |
| `SaveFile` | Save File | File > Save |
| `SaveFileAs` | Save File As | File > Save As... |
| `ExportSpriteSheet` | Export Sprite Sheet | File > Export > Export Sprite Sheet |
| `SaveFileCopyAs` | Save File Copy As | File > Export > Export As... |

4. Tap **Done**. Change any label with **Rename**, for example `SaveFileCopyAs` to
   *Export As*.

Six of these are also in the [catalog](#from-catalog), with shorter names: *New*, *Open*,
*Save*, *Save As*, *Export Sprite Sheet* and *Export As*. Use whichever you like; only
*Close File* and *Close All Files* need the command list.

More command names are in the [Cheat Sheet](cheat-sheet.md).

## When a button does not work

- *There is no command named '...'*: the command does not exist in your Aseprite version.
  Remove the button or pick another command.
- *Error in button '...'*: the action, command or script failed. The message shows why.
- Most actions need an open sprite.
