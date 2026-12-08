# Selection, Copy and Paste

Use the **Select, move, copy** tool (`M`) to move part of a design, duplicate a motif, flip part of a design, or copy stitches between designs.

## Selecting

With the Select tool, drag a rectangle on the chart. A dashed box shows the selection.

![The cardinal's body selected with a dashed box, with the Selection panel in the sidebar](https://raw.githubusercontent.com/MaxNoStar/cross-stitch-studio/main/docs/screenshots/designer-selection.png)

The selection includes:

- Full stitches and partial stitches.
- Backstitch, straight stitches and lazy daisies.
- French knots and beads.

## What you can do with a selection

| Action | How |
|---|---|
| **Move** | Drag from inside the selection to a new place. The move is a single undo step. |
| **Copy** | `Ctrl+C` (`Cmd+C` on a Mac) |
| **Cut** | `Ctrl+X`: copies, then clears the area |
| **Paste** | `Ctrl+V`. A preview follows the mouse, centred on the cursor. Click to place it, or press `Esc` to cancel. |
| **Clear** | `Delete` or `Backspace` removes everything in the selection |
| **Flip** | `F` flips the selection left/right in place, `Shift+F` flips it top/bottom. Each flip is a single undo step. |
| **Deselect** | `Esc`, or start a new selection |

You can paste the same copy many times. Each paste needs another `Ctrl+V`. While a paste is following the mouse, `F` and `Shift+F` flip it before you place it.

## The Selection panel

![The Selection panel: Copy, Cut, Paste, Clear, Flip left/right and Flip top/bottom](https://raw.githubusercontent.com/MaxNoStar/cross-stitch-studio/main/docs/screenshots/selection-panel.png)

When the Select tool is on, a **Selection** panel appears at the bottom of the right-hand sidebar. Its buttons do the same as the keys: **Copy**, **Cut**, **Paste**, **Clear**, **Flip ↔** (left/right) and **Flip ↕** (top/bottom). Use them if you prefer clicking, or on a tablet without a keyboard.

Flipping swaps partial stitches correctly: a `/` half stitch becomes `\`, and a top-left quarter becomes top-right. Backstitch, knots and beads in the area flip with it.

## Copying between designs

The copy stays available while the app is open, so you can copy from one design and paste into another:

1. Open the first design, select the motif and press `Ctrl+C`.
2. Open the second design from [My Designs](My-Designs-and-Backups), or start a new one.
3. Press `Ctrl+V` and click to place it.

If the pasted stitches use threads the second design doesn't have, those threads are added to its thread list automatically.

The copy is kept by the app, not the system clipboard, so you can't paste it into another program. It is lost when you close or reload the page. To keep a motif, save it as its own design.

## Tips

- **To rotate part of a design**, copy it into a new design, use **Canvas → Rotate**, then copy it back. Rotate works on the whole canvas.
- **To repeat a border motif**, draw it once, copy it, and paste it along the edge. Use the rulers, which are numbered every 10 stitches, to line the copies up.
- Mirror modes don't apply to paste. To make a symmetric copy, press `Ctrl+V`, then `F` to flip the paste, and click to place it.
