# Photo to Pattern

Photo to Pattern turns a picture into a cross stitch chart using real DMC colours. Your picture stays on your computer: it is never uploaded.

![Photo to Pattern](https://raw.githubusercontent.com/MaxNoStar/cross-stitch-studio/main/docs/screenshots/photo-to-pattern.png)

## Step by step

1. Click **Choose a photo**, or drag a picture onto the drop area. JPG, PNG, GIF, WebP, and any other image type your browser can open will work.
2. The **Original** appears on the left and the **Pattern preview** on the right. The preview has its own chart-style menu.
3. Adjust the settings below. The preview updates a moment after each change.
4. Check the line under the preview, for example *55 × 43 stitches · 2,365 stitches · 20 DMC colors · 3.9" × 3.1" finished*. A warning is added if the pattern is bigger than your hoop.
5. Click **Open in Designer** to edit, save and print it.

**Start over** clears the photo and puts every setting back to its default.

## Settings

| Setting | Range (default) | What it does |
|---|---|---|
| **Title** | (from the file name) | The pattern's name. Dashes and underscores in the file name become spaces. |
| **Hoop** / **Fabric** | | Used to size the pattern and to work out the finished size. The fabric colour comes from your saved settings. |
| **Crop** | Whole picture / Square (center) | **Square** cuts the middle square out of the picture, which suits round hoops. |
| **Width in stitches** | 20–250 (80) | How many stitches across. The height follows the picture's shape, shown as "80 (60 tall)". More stitches give more detail, but a bigger, slower project. |
| **Fit the hoop automatically** | on | Sets the width so the pattern is the largest rectangle that fits in your hoop. This can go above 250 for big hoops on fine fabric. Moving the width slider turns it off. |
| **Number of colors** | 2–60 (16) | How many DMC threads to use. |
| **Brightness** | −40 to 40 (0) | Lightens or darkens the whole picture. |
| **Contrast** | −40 to 60 (0) | Increases or reduces the difference between light and dark. |
| **Color boost** | −50 to 80 (10) | Makes colours more or less vivid. A little boost helps, because the averaging of each stitch tends to dull colours. |
| **Blending (dithering)** | 0–100% (0) | Mixes stitches of nearby colours to suggest shades in between. Good for skies, skin and gradients, but it makes more single stitches. |
| **Remove lone stitches (easier to stitch)** | on | A stitch with no neighbour of the same colour is changed to the colour around it. This removes "confetti" stitches, which are slow to work. |
| **Leave the background unstitched** | off | Finds the most common colour around the edges and leaves the area connected to the edges unstitched, so the fabric shows through. |

Transparent areas of a PNG are always left unstitched.

The **palette strip** under the preview lists each DMC thread used, with its stitch count, most used first.

## How it works

1. **Average.** Each stitch is the average colour of the part of the picture it covers.
2. **Adjust.** Brightness, contrast and colour boost are applied.
3. **Choose colours.** The app finds the main colours of the picture using a method that matches how people see colour differences. Each is matched to the nearest DMC thread, and the most used threads are kept, up to your number of colours.
4. **Dither** (if Blending is above 0). Leftover colour error is spread to neighbouring stitches.
5. **Clean up.** Lone stitches are removed and the background is cleared, if those options are ticked.

Threads are listed from darkest to lightest.

## Tips by picture type

| Picture | Try |
|---|---|
| **Pet or portrait on a plain background** | Square crop, 20–30 colours, Contrast +10, **Leave the background unstitched** on |
| **Landscape or sunset** | Whole picture, 20–30 colours, Blending 30–50% for the sky |
| **Logo, cartoon or clip art** | 4–10 colours, Blending 0, Color boost 0 |
| **Flower close-up** | 16–24 colours, Color boost 20–30 |
| **Dark or hazy photo** | Brightness +10, Contrast +15 to +25 |
| **Black and white photo** | 6–12 colours; the greys are matched to DMC greys |

General advice:

- **Crop first** in a photo editor, so the subject fills the frame. Small details in a big photo get lost.
- **Fewer colours, fewer stitches** make an easier project. 80 stitches wide and 16 colours is a good first project.
- **Zoom in** on the preview to check eyes and faces. They usually need a little hand editing.

## After converting

In the Designer you can:

- Merge similar threads with **Merge into…** in the [thread panel](Threads-and-DMC-Colours).
- Fix eyes and edges with the Stitch and Pick colour tools.
- Add a backstitch outline to make the subject stand out.
- Resize the canvas, or crop to the stitches.

Then **Save** it and **Print pattern**.
