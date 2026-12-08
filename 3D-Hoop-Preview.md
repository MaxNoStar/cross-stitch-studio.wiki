# 3D Hoop Preview

The 3D preview shows your design stitched on fabric in a wooden embroidery hoop. It appears beside the chart in the Designer and in the library's **In the hoop** view.

![Design in the 3D hoop](https://raw.githubusercontent.com/MaxNoStar/cross-stitch-studio/main/docs/screenshots/hoop-3d.png)

## What it shows

- The hoop at its real size relative to the stitches: inner and outer wooden rings, a brass screw and nut, and a red ribbon loop for hanging.
- Your fabric in the chosen colour and weave. It is pulled tight across the hoop, with loose fabric gathered at the back.
- Every stitch drawn realistically: shaded cross stitches, partial stitches, backstitch, lazy daisies, French knots and beads. Metallic threads have a sheen, and variegated threads change colour.
- A soft shadow on the wall behind.

Change the hoop size, fabric or fabric colour and the preview updates, so it is a quick way to compare cream Aida with blue linen, or a 6" hoop with a 7" one.

## Controls

| Do this | To |
|---|---|
| Drag | Turn the hoop. It keeps turning a little after you let go. |
| Scroll, or pinch on a trackpad or touch screen | Zoom in and out |
| Right-drag or `Shift`+drag | Move the hoop around the view |
| **Reset view** | Go back to the straight-on view |
| **Back** | Turn the hoop around to see the back of the work |
| **Spin** | Turn the hoop slowly on its own |

## The back of the work

**Back** shows the reverse of the fabric. The stitches are mirrored and muted, as they would look from behind, and lines show threads carried between areas of the same colour. It gives you an idea of how tidy the back will be. It isn't an exact stitch-by-stitch plan, because everyone stitches in a different order.

![Back of the work](https://raw.githubusercontent.com/MaxNoStar/cross-stitch-studio/main/docs/screenshots/hoop-back.png)

## Saving a picture

In the Designer, **Export → 3D hoop picture (PNG)** saves the current view as an image, for example to show a friend what the finished piece will look like. Turn and zoom the hoop first to frame it how you like.

## Layouts

Use **Chart + 3D**, **Chart** or **3D** in the Designer top bar to show both, only the chart (more drawing room), or only the hoop. The 3D view updates about a third of a second after each change. While you drag on the chart, it waits until you pause.

## If the 3D view is blank

The 3D preview needs **WebGL**. If your browser has it turned off, you'll see:

> The 3D hoop needs WebGL, which this browser has turned off. Everything else still works.

To turn WebGL back on:

- **Chrome or Edge**: go to Settings → System and turn on "Use graphics acceleration when available", then restart the browser.
- **Firefox**: in `about:config`, make sure `webgl.disabled` is `false`.
- **Safari**: WebGL is always on in current versions. Try updating macOS or iOS.

On very old or low-powered computers the 3D view may be slow. Use the **Chart** layout to hide it while you draw.
