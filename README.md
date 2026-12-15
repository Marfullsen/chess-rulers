# Chess Reach Rulers

An interactive 3D chessboard that teaches how far each chess piece can move, using a physical metaphor: a **ruler** for every piece.

Each ruler is a transparent acrylic template that lies on the board. The piece stands through a hole in the centre of the ruler, and every square it can reach has a hole of its own, so another piece could stand there. Slide the ruler to a new square and the holes show you the piece's range from that spot, including where the ruler hangs off the edge of the board and the range gets cut short.

![Rook ruler](docs/img/rook.png)

Built with [three.js](https://threejs.org/). It is a single HTML file with no build step and no dependencies to install.

## Features

- **Six rulers**: king, queen, rook, bishop, knight and pawn, each with its own shape.
- **Click to move**: tap or click a square inside the ruler's reach and the piece (and its ruler) slides there. Tap a square outside its reach and the square flashes red with a short explanation.
- **Live reach count**: the panel shows how many squares the piece reaches from its current square, for example *Queen on d4: 27 squares in reach*. Move to a corner and watch the number drop.
- **Colour-coded holes**: reachable squares are tinted on the board and ringed on the ruler.
- **Ghost pieces**: translucent copies of the piece stand in every reachable hole. Toggle them off with the *Ghost pieces* button.
- **Orbit camera**: drag to rotate, scroll or pinch to zoom. Works with mouse and touch.
- **Light and dark themes**: follows the system setting.

## The rulers

| Piece  | Ruler shape                         | Holes | Notes |
| ------ | ----------------------------------- | ----- | ----- |
| King   | Eight short arms (4 straight, 4 diagonal) | 8 | One hole per arm, one step from the centre. |
| Queen  | Eight long arms                     | 56    | Rook and bishop rulers combined. |
| Rook   | Four straight arms                  | 28    | Always reaches 14 squares on an empty board. |
| Bishop | Four diagonal arms                  | 28    | Stays on one square colour. |
| Knight | Eight thin bridges ending in tabs   | 8     | The bridges are narrow because the knight jumps over whatever is in between. |
| Pawn   | One forward arm and two diagonal arms | 4   | White pawn only. The two-step hole works only from the second rank. |

The **Holes** column counts every hole on the ruler. How many are usable depends on where the ruler sits: holes that fall off the board are dimmed and not counted.

### Hole colours

| Colour | Meaning |
| ------ | ------- |
| Green  | The piece can move or capture here. |
| Red    | Capture only (the pawn's diagonal holes). The piece can only go here by taking an enemy piece. |
| Amber  | First move only (the pawn's two-step hole, available from the second rank). |

## Controls

| Action | Mouse | Touch |
| ------ | ----- | ----- |
| Move the piece | Click a square | Tap a square |
| Rotate the view | Drag | Drag with one finger |
| Zoom | Scroll wheel | Pinch |
| Choose a piece | Click a button in the bottom panel | Tap a button |
| Show or hide ghost pieces | Click *Ghost pieces* | Tap *Ghost pieces* |

## Run it

Open `index.html` in any modern browser with WebGL. That is all.

The page loads three.js (r128) from cdnjs and the Familjen Grotesk font from Google Fonts, so it needs an internet connection the first time. The font has a system fallback if it can't load.

To serve it locally:

```bash
python3 -m http.server 8000
# then open http://localhost:8000/index.html
```

### Publish with GitHub Pages

1. `index.html` is going to be used as entry point.
2. In the repository, go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select your main branch and the `/ (root)` folder, and save.
4. After a minute the page is live at `https://<your-user>.github.io/<repo-name>/`.

## How it works

Everything lives in the `<script>` block of one file.

| Part | What it does |
| ---- | ------------ |
| `SPEC` | Data for each piece: name, glyph, description and the list of ruler **arms**. This is the only place a ruler's reach is defined. |
| `makePiece(type)` | Builds a piece from lathe-turned profiles plus a few boxes and spheres (crenellations on the rook, a cross on the king, a tilted head for the knight). |
| `buildRuler(spec, proto)` | Turns the arms in `SPEC` into extruded plates with real holes, adds edge lines, coloured rings and one ghost piece per hole. |
| `refresh()` | Recomputes which holes are usable from the current square, tints the board, shows or hides ghosts and updates the reach count. |
| `tap(e)` | Raycasts a click onto the board and either moves the piece or explains why it can't. |

### Describing a ruler

A ruler is a list of arms. Each arm points in a direction `(dx, dy)` and has holes at multiples of that direction:

```js
{ dx: 1, dy: 0, h: [[1,'m'], [2,'m'], [3,'m']] }
```

This arm points one square to the right and has holes one, two and three steps along it. The second value in each pair is the hole type: `'m'` for move or capture, `'c'` for capture only, `'f'` for first move only.

Because hole positions are `k × (dx, dy)`, the same description covers straight arms, diagonal arms and the knight's `(2, 1)` jumps. Arms marked `kn: 1` are drawn as thin bridges with a round tab at the end.

### Adding a ruler

Add an entry to `SPEC`, plus a matching case in `makePiece` (or reuse an existing silhouette). For example, a *wazir* that steps one square along a rank or file:

```js
wazir: { n: 'Wazir', g: 'W', d: 'One step along a rank or file.', arms: ray(D, 1) }
```

`ray(directions, count, type)` is a helper that builds the arms for a set of directions, and `D` and `X` are the straight and diagonal direction sets. A new entry in `SPEC` gets its own button in the panel automatically.

## Ruler dimensions

All sizes are in board squares, where one square is `1.0`. These are the values used in the model, in case you want to turn a ruler into a real object.

| Part | Value |
| ---- | ----- |
| Piece base radius | 0.33 |
| Hole radius | 0.38 |
| Straight arm width | 0.84 |
| Hub (centre disc) radius | 0.62 |
| Hub thickness | 0.12 |
| Arm thickness | 0.08 |
| Knight bridge width | 0.26 |
| Knight tab radius | 0.50 |

For example, on a board with 40 mm squares the holes would be about 30 mm across (0.76 × 40), and the piece bases about 26 mm.

The page doesn't export a mesh. To make files for laser cutting or 3D printing, you could add three.js's `STLExporter` to `buildRuler`, or trace the shapes in a CAD tool using the dimensions above.

## Limitations

- Only one piece is on the board, so nothing blocks a sliding piece and nothing can be captured.
- No check, castling or en passant. This is a tool for learning reach, not a chess engine.
- The pawn ruler is for a white pawn moving up the board.
- The ruler's diagonal arms are drawn slightly thinner than the straight ones to avoid overlapping surfaces on screen. A physical version should use one thickness.

## Browser support

Any current version of Chrome, Edge, Firefox or Safari with WebGL enabled, on desktop or mobile.