# Adding Library Designs

The library has two kinds of patterns:

- **Hand-drawn designs**: a fixed grid of stitches, written as text.
- **Generators**: JavaScript functions that draw a pattern at any size to fill the chosen hoop.

## Hand-drawn designs

Designs live in `src/library/designs/`. Each file holds many `CS.registerDesign({...})` calls, grouped by theme. For example, `christmas.js`, `spring-summer.js` and `music.js`. Add your design to the file that fits best, or create a new `.js` file in that folder. Every `.js` file there is included in the build automatically, except files starting with `_`.

`src/library/designs/_example.js` is a template:

```js
CS.registerDesign({
  id: 'example-heart',
  title: 'Little Heart',
  season: 'holiday',
  tags: ['valentine', 'love', 'small'],
  legend: { R: '321', D: '498', P: '3326' },
  grid: `
    ..RRR...RRR..
    .RPPRR.RRRRR.
    RPPRRRRRRRRRD
    RPRRRRRRRRRRD
    RRRRRRRRRRRRD
    .RRRRRRRRRRD.
    ..RRRRRRRRD..
    ...RRRRRRD...
    ....RRRRD....
    .....RRD.....
    ......D......
  `,
  backstitch: [[0, 0, 2, 0, '310']],
  knots: [[6.5, 5.5, '310']]
});
```

### Fields

| Field | Required | Description |
|---|---|---|
| `id` | yes | Unique id: lowercase letters, numbers and dashes only, e.g. `spring-tulip-pot` |
| `title` | yes | The name shown in the library |
| `season` | yes | `spring`, `summer`, `autumn`, `winter`, `holiday` or `everyday` |
| `tags` | no | Search words, and holiday or collection tags (below) |
| `legend` | yes | Maps each grid character to a DMC number, as a string: `'321'`, `'White'`, `'E3821'` |
| `grid` | yes | Rows of characters, one per stitch. `.` means no stitch. |
| `backstitch` | no | `[x1, y1, x2, y2, 'dmc']` lines |
| `knots` | no | `[x, y, 'dmc']` French knots, or `[x, y, 'dmc', 'bead']` beads |
| `note` | no | A short note shown in the pattern window |

### The grid

- One character per stitch, one line per row.
- `.` is an empty square.
- Every other character must be a key in `legend`, and every key in `legend` must be used.
- Leading indentation and blank lines are ignored, so you can indent the grid in your code.
- All rows must be the same length, and the grid must be 10 to 120 stitches each way.
- Legend keys are single characters other than `.` and space. Letters are case-sensitive, so `o` and `O` are different colours.

### Coordinates for backstitch and knots

Coordinates count from the **top-left corner of the grid**, in stitches.

- `0, 0` is the top-left corner of the first square.
- Whole numbers are the corners of squares. `.5` is the middle of a square edge or of the square itself.
- So `[6.5, 5.5, '310']` puts a knot in the centre of the square in column 7, row 6 (counting from 1).
- Add `'bead'` as a fourth value for a seed bead instead of a knot: `[6.5, 5.5, '310', 'bead']`. `'french'` is also accepted and is the default.
- `[0, 0, 2, 0, '310']` is a backstitch along the top edge of the first two squares.

### Tags

| Tags | Effect |
|---|---|
| `christmas`, `hanukkah`, `newyear`, `valentine`, `stpatrick`, `easter`, `mothersday`, `fathersday`, `july4`, `halloween`, `thanksgiving`, `kwanzaa`, `diwali`, `lunarnewyear`, `diadelosmuertos`, `birthday`, `wedding` | With `season: 'holiday'`, puts the design in that holiday group |
| `music`, `violin` | Music & Violin collection |
| `tulip`, `tulips`, `rose`, `roses` | Tulips & Roses collection |
| `jewelry` | Jewelry collection |
| `wearable` | Jewelry collection, plus pendant and earring size advice in the pattern window |
| anything else | Search words |

### Checking your design

```bash
node tools/validate-designs.mjs src/library/designs/my-file.js
```

It reports problems, such as:

- A duplicate id.
- Uneven rows.
- A character missing from the legend.
- An unknown DMC number.
- An out-of-range backstitch.

With no file arguments, it checks every file in the designs folder, including `_example.js`.

To see your design, add `--png` and a folder:

```bash
node tools/validate-designs.mjs src/library/designs/my-file.js --png previews
```

This writes a PNG of each design at 10 pixels per stitch.

Then run `node build.mjs`, open `CrossStitchStudio.html`, and find your design in the library.

### Limitations

- Library designs support full stitches, backstitch, French knots and beads. The validator doesn't accept partial stitches, straight stitches or lazy daisies in library designs. You can still use them in the Designer and in saved designs.
- Keep designs to a sensible size. Most library designs are 20 to 64 stitches across.

### Tips for drawing a design

- Draw it in the Designer first. Then type the grid, or write a small script that turns an exported design file into a grid.
- Pick DMC numbers in the Designer's thread picker, which shows names and colours.
- Check how it looks in the **Symbols only** chart style. If two colours are hard to tell apart there, they'll be hard to stitch too.

## Generators (scalable patterns)

Generators live in `src/library/generators.js`:

```js
CS.registerGenerator({
  id: 'gen-my-pattern',
  title: 'My Scalable Pattern',
  season: 'winter',
  tags: ['geometric', 'scalable'],
  textOption: { label: 'Center words', default: 'Joy' },  // optional text field
  random: true,                                              // optional "Shuffle the design" button
  generate: (D, opts) => {
    // D: stitches across that fit the chosen hoop (the usable diameter).
    // opts: fabricId, fabricColor, hoop, and also text and seed when used.
    // Return a CS.Pattern, usually D × D.
  }
});
```

Look at the existing generators for helpers that draw rings, place text centred with automatic fallback to smaller letters, and make seeded random numbers. Generators aren't checked by the validator, so test them in the app at several hoop sizes and fabrics.

## Submitting

Open a pull request with your design file. Include a screenshot of the pattern window, and say which season and tags you chose.
