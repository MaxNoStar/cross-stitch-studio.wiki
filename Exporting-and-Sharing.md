# Exporting and Sharing

The **Export ▾** menu in the Designer saves your design in three ways. To make a PDF, use [Print pattern](Printing-Patterns) and choose **Save as PDF**.

![Export menu](https://raw.githubusercontent.com/MaxNoStar/cross-stitch-studio/main/docs/screenshots/export-menu.png)

| Export | File name | What it is |
|---|---|---|
| **Chart picture (PNG)** | `Title chart.png` | A picture of the whole chart |
| **3D hoop picture (PNG)** | `Title in hoop.png` | The current 3D hoop view |
| **Design file (.json)** | `Title.json` | The full design, which can be opened and edited in Cross Stitch Studio |

Characters that aren't allowed in file names are removed from the title.

## Chart picture

- The whole chart is saved as one image, about 2400 pixels on the long side. Each stitch is 4 to 24 pixels.
- It uses colour with symbols when the squares are big enough (10 pixels or more). Otherwise it uses plain colour blocks.
- The grid and the centre lines are always included.

Use it to post your design online, to send a preview, or to look at on a phone. For stitching from, a printed or PDF pattern is better, because it has a thread key and page numbers.

## 3D hoop picture

This saves exactly what the 3D view shows, so turn and zoom the hoop first. If the 3D view isn't available in your browser, the app says so.

## Design file

A design file contains everything about the design:

- Title and size.
- Fabric, fabric colour and hoop.
- Threads, with strands and blends.
- Every stitch, line and knot.

It is a small text file in JSON format.

**To share a design**, send someone the `.json` file. They open Cross Stitch Studio, go to **My Designs**, and click **Open a design file…**. The design is added to their My Designs and opened in the Designer.

**To keep a copy of one design**, export the design file. To keep all your designs, use **Back up all designs** in [My Designs](My-Designs-and-Backups).

You can also download a design file from My Designs with the **File** button on any saved design.

### File format (for the curious)

```js
{
  "app": "CrossStitchStudio",
  "v": 1,
  "title": "Cardinal on a Snowy Branch",
  "width": 46, "height": 34,
  "fabricId": "aida14", "fabricColor": "white", "hoop": 6,
  "source": "winter-cardinal",
  "palette": [{ "dmc": "666", "blend": null, "strands": 2, "bsStrands": 1 }, ...],
  "full": [0, 17, 3, 1, 0, 45, ...],
  "parts": [[cellIndex, slot1, slot2, ...], ...],
  "lines": [{ "x1": 26.5, "y1": 40, "x2": 28, "y2": 39.5, "c": 11, "type": "back" }, ...],
  "knots": [...]
}
```

- `source` is the library pattern id, `"photo"`, or `null`.
- `full` holds the full stitches row by row, run-length encoded as pairs of `colour, count`.
- `parts` holds partial stitches.
- `lines` holds backstitch, `straight` and `daisy` lines. Coordinates are in stitches from the top left, and can be halves.
- `knots` holds French knots and beads.

Colours are numbered from 1 in `palette` order, and `0` means no stitch.
