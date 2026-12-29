---
title: Cheat Sheet
nav_order: 8
---

# Cheat Sheet: menu item → command name
{: .no_toc }

In [My Shortcuts](my-shortcuts.md#aseprite-command) you add an Aseprite command by its
**internal name** (for example `TogglePreview`), not by the name you see in the menu
(*View > Preview > Preview*). This page lists every command offered in the *Command* list,
with the menu item where you normally find it.

1. TOC
{:toc}

**How to read it**

- **Menu item**: where the command is in Aseprite's menus (Aseprite v1.3.18, English).
- **Command name**: what to pick in the *Command* list, or type in *Or by name*.
- **Default key**: Aseprite's default keyboard shortcut, if it has one. You may have changed
  it in Edit > Keyboard Shortcuts.
- Commands added by name **run without options**. Where a menu item uses options, it is
  noted.
- Commands your Aseprite version does not know are hidden from the list.

{: .note }
Looking for something like *Flip*, *Rotate*, *Zoom 100%* or a tool? Those are in the
[catalog](my-shortcuts.md#from-catalog) or on the [Tools](tools.md) panel, ready to use.

<!-- Generated from Aseprite v1.3.18 data/gui.xml + data/strings/en.ini and the command list in My Shortcuts.lua -->

## File

| Menu item | Command name | Default key | Note |
|---|---|---|---|
| File > Close | `CloseFile` | `Ctrl+W` (macOS `Cmd+W`) |  |
| File > Close All | `CloseAllFiles` | `Ctrl+Shift+W` (macOS `Cmd+Shift+W`) |  |
| File > Export > Export As... | `SaveFileCopyAs` | `Ctrl+Alt+Shift+S` (macOS `Cmd+Alt+Shift+S`) |  |
| File > Export > Export Sprite Sheet | `ExportSpriteSheet` | `Ctrl+E` (macOS `Cmd+E`) |  |
| File > Export > Export Tileset | `ExportTileset` |  |  |
| File > Export > Repeat Last Export | `RepeatLastExport` | `Ctrl+Shift+X` (macOS `Cmd+Shift+X`) |  |
| File > Import > Import Sprite Sheet | `ImportSpriteSheet` | `Ctrl+I` (macOS `Cmd+I`) |  |
| File > New... | `NewFile` | `Ctrl+N` (macOS `Cmd+N`) | *Paste as New Sprite* uses options and is not the same. |
| File > Open Recent > Clear Recent Files | `ClearRecentFiles` |  |  |
| File > Open... | `OpenFile` | `Ctrl+O` (macOS `Cmd+O`) |  |
| File > Save | `SaveFile` | `Ctrl+S` (macOS `Cmd+S`) |  |
| File > Save As... | `SaveFileAs` | `Ctrl+Shift+S` (macOS `Cmd+Shift+S`) |  |
| File > Scripts > Open Scripts Folder | `OpenScriptFolder` |  |  |

## Edit

| Menu item | Command name | Default key | Note |
|---|---|---|---|
| Edit > Adjustments > Brightness/Contrast... | `BrightnessContrast` |  |  |
| Edit > Adjustments > Color Curve... | `ColorCurve` | `Ctrl+M` |  |
| Edit > Adjustments > Hue/Saturation... | `HueSaturation` | `Ctrl+U` (macOS `Cmd+U`) |  |
| Edit > Copy | `Copy` | `Ctrl+C` (macOS `Cmd+C`) |  |
| Edit > Copy Merged | `CopyMerged` | `Ctrl+Shift+C` (macOS `Cmd+Shift+C`) |  |
| Edit > Cut | `Cut` | `Ctrl+X` (macOS `Cmd+X`) |  |
| Edit > Delete | `Clear` | `Del` |  |
| Edit > Fill | `Fill` | `F` |  |
| Edit > FX > Convolution Matrix... | `ConvolutionMatrix` | `F9` |  |
| Edit > FX > Despeckle (Median Filter)... | `Despeckle` |  |  |
| Edit > FX > Outline | `Outline` | `Shift+O` |  |
| Edit > Insert Text | `PasteText` |  |  |
| Edit > Invert... | `InvertColor` |  |  |
| Edit > Keyboard Shortcuts... | `KeyboardShortcuts` | `Ctrl+Alt+Shift+K` (macOS `Cmd+Alt+Shift+K`) |  |
| Edit > New Brush | `NewBrush` | `Ctrl+B` (macOS `Cmd+B`) |  |
| Edit > New Sprite From Selection | `NewSpriteFromSelection` | `Ctrl+Alt+N` (macOS `Cmd+Alt+N`) |  |
| Edit > Paste | `Paste` | `Ctrl+V` (macOS `Cmd+V`) |  |
| Edit > Preferences... | `Options` | `Ctrl+K` (macOS `Cmd+K`) |  |
| Edit > Redo | `Redo` | `Ctrl+Y` (macOS `Cmd+Y`) |  |
| Edit > Replace Color... | `ReplaceColor` | `Shift+R` |  |
| Edit > Stroke | `Stroke` | `S` |  |
| Edit > Transform | `MaskContent` | `Ctrl+T` (macOS `Cmd+T`) |  |
| Edit > Undo | `Undo` | `Ctrl+Z` (macOS `Cmd+Z`) |  |
| Edit > Undo History | `UndoHistory` |  |  |

## Sprite

| Menu item | Command name | Default key | Note |
|---|---|---|---|
| Sprite > Canvas Size... | `CanvasSize` | `C` |  |
| Sprite > Color Mode > More Options | `ChangePixelFormat` |  | The RGB / Grayscale / Indexed items use options. |
| Sprite > Crop | `CropSprite` |  |  |
| Sprite > Duplicate... | `DuplicateSprite` |  |  |
| Sprite > Properties... | `SpriteProperties` | `Ctrl+P` (macOS `Cmd+P`) |  |
| Sprite > Sprite Size... | `SpriteSize` | `Ctrl+Alt+I` (macOS `Cmd+Alt+I`) |  |
| Sprite > Trim | `AutocropSprite` |  |  |

## Layer

| Menu item | Command name | Default key | Note |
|---|---|---|---|
| Layer > Delete Layer | `RemoveLayer` |  |  |
| Layer > Duplicate | `DuplicateLayer` |  |  |
| Layer > Flatten | `FlattenLayers` |  | *Flatten Visible* uses options and is not the same. |
| Layer > Lock Layers | `LayerLock` |  |  |
| Layer > Merge Down | `MergeDownLayer` |  |  |
| Layer > New... > New Layer | `NewLayer` | `Shift+N` | The other *Layer > New...* items use options and are not the same. For a group, use **New Group** in the My Shortcuts catalog. |
| Layer > Open Group | `OpenGroup` | `Shift+E` |  |
| Layer > Properties... | `LayerProperties` | `Shift+P` |  |
| Layer > Visible | `LayerVisibility` | `Shift+X` |  |

## Frame

| Menu item | Command name | Default key | Note |
|---|---|---|---|
| Frame > Cel Properties... | `CelProperties` |  |  |
| Frame > Delete Frame | `RemoveFrame` | `Alt+C` |  |
| Frame > Jump to > First Frame | `GotoFirstFrame` | `Home` |  |
| Frame > Jump to > First Frame In Tag | `GotoFirstFrameInTag` |  |  |
| Frame > Jump to > Last Frame | `GotoLastFrame` | `End` |  |
| Frame > Jump to > Last Frame In Tag | `GotoLastFrameInTag` |  |  |
| Frame > Jump to > Next Frame | `GotoNextFrame` | `Right` |  |
| Frame > Jump to > Previous Frame | `GotoPreviousFrame` | `Left` |  |
| Frame > New Frame | `NewFrame` | `Alt+N` | *New Empty Frame* and *Duplicate Cel(s)* use options and are not the same. |
| Frame > Playback > Play Animation | `PlayAnimation` | `Enter` |  |
| Frame > Playback > Play Preview Animation | `PlayPreviewAnimation` | `Shift+Enter` |  |
| Frame > Reverse Frames | `ReverseFrames` | `Alt+I` |  |
| Frame > Tags > Delete Tag | `RemoveFrameTag` |  |  |
| Frame > Tags > New Tag | `NewFrameTag` |  |  |
| Frame > Tags > Tag Properties... | `FrameTagProperties` |  |  |

## Select

| Menu item | Command name | Default key | Note |
|---|---|---|---|
| Select > All | `MaskAll` | `Ctrl+A` (macOS `Cmd+A`) |  |
| Select > Color Range | `MaskByColor` |  |  |
| Select > Deselect | `DeselectMask` | `Ctrl+D` (macOS `Cmd+D`) |  |
| Select > Inverse | `InvertMask` | `Ctrl+Shift+I` (macOS `Cmd+Shift+I`) |  |
| Select > Load from MSK file | `LoadMask` |  |  |
| Select > Reselect | `ReselectMask` | `Ctrl+Shift+D` (macOS `Cmd+Shift+D`) |  |
| Select > Save to MSK file | `SaveMask` |  |  |

## View

| Menu item | Command name | Default key | Note |
|---|---|---|---|
| View > Advanced Mode | `AdvancedMode` | `Ctrl+F` |  |
| View > Duplicate View | `DuplicateView` |  |  |
| View > Extras | `ShowExtras` | `Ctrl+H` |  |
| View > Full Screen Preview | `FullscreenPreview` | `F8` |  |
| View > Grid > Grid Settings | `GridSettings` |  |  |
| View > Grid > Selection as Grid | `SelectionAsGrid` |  |  |
| View > Grid > Snap to Grid | `SnapToGrid` | `Shift+S` |  |
| View > Home | `Home` |  |  |
| View > Preview > Preview | `TogglePreview` | `F7` |  |
| View > Set Loop Section | `SetLoopSection` | `F2` |  |
| View > Show > Auto Guides | `ShowAutoGuides` |  |  |
| View > Show > Brush Preview | `ShowBrushPreview` |  |  |
| View > Show > Grid | `ShowGrid` | `Ctrl+'` (macOS `Cmd+'`) |  |
| View > Show > Layer Edges | `ShowLayerEdges` |  |  |
| View > Show > Pixel Grid | `ShowPixelGrid` | `Ctrl+Shift+'` (macOS `Cmd+Shift+'`) |  |
| View > Show > Selection Edges | `ShowSelectionEdges` |  |  |
| View > Show > Slices | `ShowSlices` |  |  |
| View > Show Onion Skin | `ShowOnionSkin` | `F3` |  |
| View > Symmetry Options | `SymmetryMode` |  |  |
| View > Workspace Layout | `ToggleWorkspaceLayout` | `Shift+W` |  |

## Help

| Menu item | Command name | Default key | Note |
|---|---|---|---|
| Help > About | `About` |  |  |

## Other menus (right-click and palette menus)

| Menu item | Command name | Default key | Note |
|---|---|---|---|
| Cel right-click menu > Cel Properties... | `CelProperties` |  |  |
| Cel right-click menu > Delete | `ClearCel` |  |  |
| Cel right-click menu > Link Cels | `LinkCels` |  |  |
| Cel right-click menu > Unlink | `UnlinkCel` |  |  |
| Frame right-click menu > Delete Frame | `RemoveFrame` | `Alt+C` |  |
| Frame right-click menu > New Frame | `NewFrame` | `Alt+N` | *New Empty Frame* and *Duplicate Cel(s)* use options and are not the same. |
| Frame right-click menu > New Tag | `NewFrameTag` |  |  |
| Frame right-click menu > Reverse Frames | `ReverseFrames` | `Alt+I` |  |
| Frame right-click menu > Set Loop Section | `SetLoopSection` | `F2` |  |
| Ink menu > Same in all Tools | `SetSameInk` |  |  |
| Layer right-click menu > Delete Layer | `RemoveLayer` |  |  |
| Layer right-click menu > Duplicate | `DuplicateLayer` |  |  |
| Layer right-click menu > Flatten | `FlattenLayers` |  | *Flatten Visible* uses options and is not the same. |
| Layer right-click menu > Merge Down | `MergeDownLayer` |  |  |
| Layer right-click menu > New... > New Layer | `NewLayer` | `Shift+N` | The other *Layer > New...* items use options and are not the same. For a group, use **New Group** in the My Shortcuts catalog. |
| Layer right-click menu > Properties... | `LayerProperties` | `Shift+P` |  |
| New frame menu > New Frame | `NewFrame` | `Alt+N` | *New Empty Frame* and *Duplicate Cel(s)* use options and are not the same. |
| Palette options menu > Edit Palette | `PaletteEditor` | `A` |  |
| Palette options menu > Load Palette | `LoadPalette` |  | The *Load Default Palette* item uses options. |
| Palette options menu > New Palette from Sprite | `ColorQuantization` |  |  |
| Palette options menu > Palette Size | `PaletteSize` |  |  |
| Palette options menu > Save Palette | `SavePalette` |  | The *Save as Default Palette* items use options. |
| Slice right-click menu > Delete Slice | `RemoveSlice` |  |  |
| Slice right-click menu > Slice Properties... | `SliceProperties` |  |  |
| Tab right-click menu > Close | `CloseFile` | `Ctrl+W` (macOS `Cmd+W`) |  |
| Tab right-click menu > Duplicate View | `DuplicateView` |  |  |
| Tab right-click menu > Open in Folder | `OpenInFolder` |  |  |
| Tab right-click menu > Open with OS | `OpenWithApp` |  |  |
| Tag right-click menu > Delete Tag | `RemoveFrameTag` |  |  |
| Tag right-click menu > Tag Properties... | `FrameTagProperties` |  |  |

## Not in any menu

These commands have no menu item (some have a default key or a button elsewhere).

| What it does | Command name | Default key | Note |
|---|---|---|---|
| Background from Layer | `BackgroundFromLayer` |  |  |
| Cancel Current Operation | `Cancel` |  | Same as the catalog action *Cancel (Esc)*. |
| Change color | `ChangeColor` |  | Needs options; behaviour by name not checked. |
| Developer Console | `DeveloperConsole` |  |  |
| Discard Brush | `DiscardBrush` |  |  |
| Fit on Screen | `FitScreen` | `Ctrl+0` (macOS `Cmd+0`) |  |
| Frame Properties | `FrameProperties` |  | The menu item *Frame > Frame Properties...* uses options; behaviour by name not checked. |
| Go to Next Frame with same tag | `GotoNextFrameWithSameTag` | `.` |  |
| Go to Next Layer | `GotoNextLayer` | `Up` |  |
| Go to Next Tab | `GotoNextTab` | `Ctrl+Tab` |  |
| Go to Previous Frame with same tag | `GotoPreviousFrameWithSameTag` | `,` |  |
| Go to Previous Layer | `GotoPreviousLayer` | `Down` |  |
| Go to Previous Tab | `GotoPreviousTab` | `Ctrl+Shift+Tab` |  |
| Layer from Background | `LayerFromBackground` |  |  |
| Scroll to center of canvas | `ScrollCenter` | `Shift+Z` |  |
| Set cel opacity | `CelOpacity` |  | Needs options; behaviour by name not checked. |
| Set layer opacity | `LayerOpacity` |  | Needs options; behaviour by name not checked. |
| Switch Colors | `SwitchColors` | `X` |  |
| Switch Pixel Perfect Mode | `PixelPerfectMode` |  |  |
| Switch Timeline | `Timeline` |  | *View > Timeline* uses options; by name it switches the timeline (not checked). |
| Tiled mode | `TiledMode` |  | The *View > Tiled Mode* items use options; behaviour by name not checked. |
| Toggle Timeline Thumbnails | `ToggleTimelineThumbnails` | `F6` |  |
