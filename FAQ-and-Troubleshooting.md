# FAQ and Troubleshooting

## General

**Is it free?**
Yes. It is free and open-source under the MIT License, with no ads and no paid features.

**Does it work offline?**
Yes. Download `CrossStitchStudio.html` from [Releases](https://github.com/MaxNoStar/cross-stitch-studio/releases) and open it by double-clicking. It's one file with everything inside, so it doesn't need an internet connection.

**Which browsers work?**
Current Chrome, Edge, Firefox and Safari, on Windows, Mac, Linux, iPad and Android tablets. A computer with a mouse is easiest for drawing. Phones work for browsing and printing, but the screen is small for designing.

**Can I sell what I stitch from the library patterns, or the patterns I make?**
You own the designs you draw. The library patterns are part of this open-source project under the MIT License.

**Is this made by DMC?**
No. DMC is a trademark of DMC, and this project isn't affiliated with or endorsed by DMC. The app uses DMC numbers because they are the most widely available thread colours.

## Designs and saving

**Where are my designs?**
In the browser you made them in, on that device. Look in **My Designs**. The online app and the downloaded file count as different sites, so each has its own designs. To move designs between them, use **Back up all designs** in one and **Restore a backup…** in the other. See [My Designs and Backups](My-Designs-and-Backups).

**My designs disappeared!**
Browser storage was probably cleared. This happens when you clear browsing data, when a private window closes, or when Safari clears sites you haven't visited for several weeks. Restore your latest backup file. To avoid this, back up regularly.

**"Could not save in this browser (storage is full or blocked)".**
Your browser is blocking or out of storage. Use **Export → Design file** to keep your work, then:

- Allow site data for the app.
- Leave private browsing.
- Delete old designs after backing up.

**I opened a design and lost what was on the canvas.**
Opening a design replaces the canvas. If you had saved it, it's in My Designs. If not, it may be in your latest backup as "(unsaved canvas)". In future, click **Save** before opening another design.

**How do I share a design with a friend?**
Use **Export → Design file (.json)** and send them the file. They open it with **My Designs → Open a design file…**. Or send a PDF from **Print pattern**.

## Drawing

**Nothing happens when I click the chart.**
Check:

- That a thread is selected in **Threads in this design**.
- That you're using a drawing tool, not **Move the view** (`H`) or **Select** (`M`).
- That you're not holding `Space`.

**I can't see the symbols.**
Zoom in with `+`. Symbols only appear when the squares are big enough to read. Also check the chart style is **Color + symbols** or **Symbols only**.

**How do I draw a straight diagonal outline?**
Use **Backstitch** (`B`) for outlines along the grid lines. For a smooth diagonal edge on filled areas, use **Three-quarter** stitches.

**How do I change one colour to another everywhere?**
In the thread panel, select the thread and click **Change to…**. Or use **Fill** with `Shift`+click.

**How do I reduce the number of colours?**
Select a thread and use **Merge into…** to fold it into a similar one.

**How do I flip or rotate only part of the design?**
To flip part of it, select the area with the Select tool (`M`) and press `F` (left/right) or `Shift+F` (top/bottom), or use the Flip buttons in the Selection panel. The Canvas menu flips and rotates the whole design. To rotate only part of it, copy it into a new design, rotate it there, and copy it back. See [Selection, Copy and Paste](Selection-Copy-Paste).

## Sizing

**How big will it be when stitched?**
Look at the status bar under the chart, for example `Finished 4.3" × 4.3" on Aida 14 count`. See [Fabrics, Hoops and Sizing](Fabrics-Hoops-and-Sizing).

**It says the design doesn't fit my hoop.**
You can:

- Choose a bigger hoop.
- Choose a finer fabric (a higher count).
- Make the design smaller.
- Centre it on the canvas. The fit is measured from the centre.

**A library pattern looks tiny in my hoop.**
In the pattern window, choose a bigger **Size**, tick **Add a stitched ring around it**, or choose a smaller hoop.

## Photo to Pattern

**The pattern looks blotchy.**
Try:

- More colours.
- A little **Blending**.
- A higher **Width in stitches**.
- Cropping the photo so the subject fills it.

**The pattern has lots of single stitches.**
Tick **Remove lone stitches**, set **Blending** to 0, and use fewer colours.

**The colours look dull.**
Raise **Color boost** and **Contrast**.

## Printing

**The chart pages are too small to read.**
Tick **Larger squares** in the print dialog.

**The actual-size guide is the wrong size.**
Print at 100%. Turn off "Fit to page" or "Shrink to fit" in the print window.

**How do I get a PDF?**
Click **Print pattern**, then **Print…**, and choose **Save as PDF** as the printer.

**How many skeins do I need?**
The thread key lists an estimate for each thread. Buy an extra skein of the main colours for big projects.

## 3D view

**The 3D hoop is blank or says it needs WebGL.**
Turn on hardware acceleration in your browser. See [3D Hoop Preview](3D-Hoop-Preview#if-the-3d-view-is-blank). Everything else works without it.

**The app is slow on my computer.**
Switch the Designer layout to **Chart** to hide the 3D view while you draw.

## Problems and ideas

Please [open an issue](https://github.com/MaxNoStar/cross-stitch-studio/issues). Include:

- Your browser.
- What you did.
- What you expected to happen.
- A design file, if it helps.
