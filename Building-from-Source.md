# Building from Source

Cross Stitch Studio is plain JavaScript with no frameworks and no npm dependencies. The build script joins everything into one self-contained HTML file.

## Requirements

- [Node.js](https://nodejs.org) 18 or later.
- Git, to clone the repository.

There is no `npm install` step.

## Build

```bash
git clone https://github.com/MaxNoStar/cross-stitch-studio.git
cd cross-stitch-studio
node build.mjs
```

The output is `CrossStitchStudio.html`, about 1.7 MB. Open it in a browser to test.

`node build.mjs` does three things:

1. **Validates library designs.** It runs `tools/validate-designs.mjs` on every file in `src/library/designs/`, except files starting with `_`. The build stops if a design has a problem. Use `node build.mjs --skip-validate` to skip this while experimenting.
2. **Inlines everything.** `src/styles.css` replaces `<!--INJECT:css-->` in `src/index.html`, and Three.js plus all app scripts, in a fixed order, replace `<!--INJECT:js-->`.
3. **Checks the offline promise.** The build fails if the app code (not Three.js) refers to anything on the network:
   - `src` or `href` attributes pointing to `http(s)://` or `//`.
   - CSS `url()` or `@import` of remote files.
   - `fetch()` or `importScripts()` of `http(s)` URLs.
   - `WebSocket`, `EventSource` or `XMLHttpRequest`.

### Updating GitHub Pages

GitHub Pages serves `index.html` from the repository root. After building, copy the build over it:

```bash
cp CrossStitchStudio.html index.html
```

Commit both files. For a release, attach `CrossStitchStudio.html` to a GitHub Release.

## Project layout

```
build.mjs                   build script
CrossStitchStudio.html      built app (committed)
index.html                  copy of the build for GitHub Pages
src/
  index.html                page shell with INJECT markers
  styles.css                all styles
  app.js                    UI: tabs, library, dialogs, Designer wiring, My Designs, photo and print screens
  core/
    pattern.js              the Pattern model: stitches, lines, knots, palette, skeins, JSON
    render.js               draws charts in all four styles, and thumbnails
    color.js                colour maths (LAB, Delta E)
    symbols.js              the 105 chart symbols
  data/
    dmc.js                  543 DMC threads
    fabrics.js              fabrics, fabric colours, hoops and fit maths
  editor/editor.js          Designer canvas: tools, mirror, selection, undo
  import/photo.js           photo to pattern
  print/print.js            printed pages
  three/hoop3d.js           3D hoop preview (Three.js)
  library/
    registry.js             registerDesign, registerGenerator, seasons, holidays, collections
    generators.js           the 33 scalable patterns
    font.js                 the Small and Large stitch fonts
    designs/*.js            hand-drawn library designs (_example.js is a template)
tools/validate-designs.mjs  library design checker
vendor/three.min.js         Three.js r158 (MIT)
docs/screenshots/           README and wiki images
```

### How the code fits together

- Every file adds to one global object, `window.CS`, for example `CS.Pattern`, `CS.Editor`, `CS.DMC` and `CS.registerDesign`. There are no modules or imports. The build order in `build.mjs` makes sure each file's dependencies load first.
- `app.js` loads last and wires the UI together.
- `window.CSApp` is exposed for debugging in the browser console.

## Developing

Edit files in `src/`, run `node build.mjs`, and reload `CrossStitchStudio.html` in your browser. The build takes about a second.

Data is stored in `localStorage` under these keys:

| Key | Holds |
|---|---|
| `css.prefs` | Hoop, fabric, fabric colour and chart style |
| `css.current` | The autosaved Designer canvas |
| `css.designs` | My Designs |
| `css.lastBackup` | Date of the last backup |

Clear them in your browser's developer tools to test a first run.

Please keep the app **offline and dependency-free**: no CDNs, web fonts, analytics or network calls. The build enforces this.

See also [Adding Library Designs](Adding-Library-Designs).
