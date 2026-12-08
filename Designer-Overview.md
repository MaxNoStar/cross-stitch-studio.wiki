# Designer Overview

The Designer is where you draw patterns and change library or photo patterns.

![The Designer](https://raw.githubusercontent.com/MaxNoStar/cross-stitch-studio/main/docs/screenshots/designer.png)

The screen has four parts:

1. **Top bar**: the title, undo and redo, view settings, the Canvas menu, layout, and the Save, Export and Print buttons.
2. **Toolbar** (left): drawing tools, stitch types and mirror modes. See [Drawing Tools](Drawing-Tools).
3. **Chart and 3D view** (middle): the chart, and next to it the [3D hoop](3D-Hoop-Preview).
4. **Side panel** (right): the Words tool settings when that tool is active, **Hoop & fabric**, and **Threads in this design**.

A status bar under the chart shows:

- The grid size.
- The number of stitches.
- The number of threads.
- The finished size, for example `Finished 4.3" × 4.3" on Aida 14 count`.
- While you hover, the column and row under the cursor.

## Top bar

| Control | What it does |
|---|---|
| **Title** | The design's name. It is used on printouts and file names. |
| **↶ / ↷** | Undo (`Ctrl+Z`) and redo (`Ctrl+Y`). The last 100 changes are kept, including size, threads, fabric, hoop and title changes. |
| **Chart style** | Color + symbols, Symbols only (black & white), Color blocks, or Realistic stitches. See below. |
| **Grid** | Shows or hides grid lines. |
| **Hoop outline** | Shows two dashed circles: the hoop edge and the usable area inside the ½" margin. |
| **− ▣ +** | Zoom out, fit to window, zoom in. |
| **Canvas ▾** | The Canvas menu (below). |
| **Chart + 3D / Chart / 3D** | Layout: show both, the chart only, or the 3D hoop only. |
| **Start new** | Clears everything and starts a blank design with the default size and threads. If the canvas has stitches it asks first, and offers **Save, then start new**. |
| **Save** | Saves to [My Designs](My-Designs-and-Backups). Saving again updates the same entry. |
| **Export ▾** | Chart picture, 3D hoop picture, or design file. See [Exporting and Sharing](Exporting-and-Sharing). |
| **Print pattern** | Opens the print dialog. See [Printing Patterns](Printing-Patterns). |

## Chart styles

The chart style is remembered and shared with the library chart view and the photo preview.

| Style | Looks like | Best for |
|---|---|---|
| **Color + symbols** | Coloured squares with a symbol in each | Stitching from the screen; the default |
| **Symbols only (black & white)** | Black symbols on white | Telling similar colours apart; printing without colour |
| **Color blocks** | Plain coloured squares | Seeing the overall picture while drawing |
| **Realistic stitches** | Shaded crosses on woven fabric, with metallic sheen and variegated colour | Previewing how it will really look |

| | |
|---|---|
| ![Color + symbols](https://raw.githubusercontent.com/MaxNoStar/cross-stitch-studio/main/docs/screenshots/mode-colorsymbol.png) | ![Symbols only](https://raw.githubusercontent.com/MaxNoStar/cross-stitch-studio/main/docs/screenshots/mode-symbol.png) |
| ![Color blocks](https://raw.githubusercontent.com/MaxNoStar/cross-stitch-studio/main/docs/screenshots/mode-color.png) | ![Realistic stitches](https://raw.githubusercontent.com/MaxNoStar/cross-stitch-studio/main/docs/screenshots/mode-realistic.png) |

Symbols are only drawn when the squares are big enough to read: about 7 pixels for full stitches, and more for partial and petite stitches. Zoom in if you don't see them.

## The chart

- **Rulers** along the top and left are numbered every 10, 20 or 50 stitches depending on zoom. **Red arrows** mark the centre.
- **Grid lines** appear when you are zoomed in far enough. There is a bold line every 10 stitches and red centre lines.
- **Mirror axes** are drawn as blue dashed lines when a mirror is on.

### Moving around

| Do this | To |
|---|---|
| Scroll | Move up and down, or sideways with a trackpad |
| `Ctrl`+scroll, or `+` / `-` | Zoom in or out at the cursor |
| Hold `Space` and drag, or drag with the middle mouse button | Move the view |
| Use the **Move the view** tool (`H`) | Move the view with a normal drag |
| Click **▣** | Fit the whole design in the window |

## Canvas menu

![Canvas menu](https://raw.githubusercontent.com/MaxNoStar/cross-stitch-studio/main/docs/screenshots/canvas-menu.png)

| Item | What it does |
|---|---|
| **New design…** | Opens the New design dialog (below). |
| **Resize canvas…** | Changes the grid size from 5 to 500 stitches each way. **Keep the design** centred or at the top left. Making it smaller cuts off stitches outside the new edge. |
| **Crop to stitches** | Trims empty rows and columns from every side. |
| **Flip left / right** | Mirrors the whole design horizontally. |
| **Flip top / bottom** | Mirrors the whole design vertically. |
| **Rotate right / Rotate left** | Turns the design a quarter turn. Width and height swap. |
| **Clear all stitches** | Removes every stitch but keeps the size and threads. It asks first, and you can undo it. |

All of these can be undone.

### New design dialog

![New design dialog](https://raw.githubusercontent.com/MaxNoStar/cross-stitch-studio/main/docs/screenshots/new-design-dialog.png)

- **Title** (default "My Design").
- **Hoop**, **Fabric color** and **Fabric**.
- **Size**:
  - **Fill the hoop (S × S stitches)**: a square grid as big as the hoop's usable area.
  - **Exact size**: any width and height from 5 to 500 stitches. The default is 60 × 60.

The new design starts with six threads: DMC 310, 321, 699, 797, 973 and 3865.

## Hoop & fabric panel

Choose the **Hoop**, **Fabric color** and **Fabric** for this design. Under them, a message tells you how the design fits:

- An empty design: *This hoop holds about 70 stitches corner to corner.*
- A design that fits: *The stitched area fits this hoop (57 of 70 stitches corner to corner).*
- A design that is too big: *The stitches reach past the hoop's working area. Choose a bigger hoop or a finer fabric.*

The fit is measured from the centre of the grid to the farthest stitch, so centre your design for the best fit. See [Fabrics, Hoops and Sizing](Fabrics-Hoops-and-Sizing).

## Autosave

The design on the canvas is saved in your browser less than a second after every change, and comes back when you reopen the app. This is separate from **Save**, which adds the design to My Designs. Only one canvas is autosaved, so save designs you want to keep.
