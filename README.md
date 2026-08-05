# fabric.TextRise

A custom **Fabric.js** object (`fabric.TextRise`) that renders text flowing along a rising diagonal Bézier curve — with full inline editing, draggable control points, and serialization support.

> Extends `fabric.IText` — no external dependencies beyond Fabric.js itself.

---

## Features

- **Bézier text path** — Characters are placed and rotated along a two-segment cubic Bézier curve
- **Inline editing** — Double-click to edit text directly on the canvas (falls back to flat layout while editing, restores curve on exit)
- **Draggable control points** — Interactive SVG overlay lets you reshape the curve at runtime
- **Flipped mode** — Mirror the text baseline for a downward-arc variant
- **Custom kerning** — Fine-tune letter spacing beyond the font default
- **Full serialization** — `toObject` / `fromObject` round-trip support (compatible with `canvas.loadFromJSON`)
- **Zero dependencies** — Only requires Fabric.js 5.x

---

## Demo

Open `index.html` in a browser (no build step needed):

```
fabricjs-textrise-object/
├── TextRise.js   ← the custom object
└── index.html    ← live demo with controls
```

The demo lets you change the text, fill color, font size, font family, kerning, and flipped state, and toggle an interactive control-point editor directly on the canvas.

---

## Installation

Copy `TextRise.js` into your project and include it **after** Fabric.js:

```html
<script src="fabric.min.js"></script>
<script src="TextRise.js"></script>
```

Or, if using a module bundler that exposes `fabric` globally, require it the same way — the file falls back to `require('fabric').fabric` automatically.

---

## Usage

### Basic

```js
const obj = new fabric.TextRise('RISE EFFECT', {
  left: 400,
  top: 300,
  originX: 'center',
  originY: 'center',
  fill: '#8b0000',
  fontSize: 60,
  fontFamily: 'Arial',
});

canvas.add(obj);
```

### Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `text` | `string` | — | The text string to render |
| `fontSize` | `number` | (fabric default) | Font size in pixels |
| `fontFamily` | `string` | (fabric default) | CSS font family |
| `fontWeight` | `string` | `'normal'` | CSS font weight |
| `fontStyle` | `string` | `'normal'` | CSS font style (`italic`, etc.) |
| `fill` | `string` | `'#000'` | Text fill color |
| `stroke` | `string` | `null` | Text stroke color |
| `strokeWidth` | `number` | `0` | Text stroke width |
| `kerning` | `number` | `0` | Extra spacing (px) between characters |
| `flipped` | `boolean` | `false` | Flip text so baseline faces downward |
| `ctrlPts` | `Array<{x,y}>` | (S-curve) | 7 normalized control points defining the path (see below) |

All standard `fabric.IText` / `fabric.Object` options (opacity, shadow, selectable, etc.) are also accepted.

### Control Points (`ctrlPts`)

The curve is defined by **7 normalized control points** representing two concatenated cubic Bézier segments:

```
[P0, P1, P2, P3, P4, P5, P6]
 └── segment 1 ──┘  └── segment 2 ──┘
```

Coordinates are normalized — `x` is a fraction of the total text width, `y` is a fraction of the font size. This means the curve scales automatically when you change the text or font size.

**Default** (a gentle rising S-curve):

```js
[
  {x:0,   y:1   },
  {x:0.25,y:0.95},
  {x:0.4, y:0.75},
  {x:0.6, y:0.6 },
  {x:0.75,y:0.5 },
  {x:0.8, y:0.45},
  {x:1,   y:0.5 },
]
```

A simpler **straight-line** path can be achieved with just 2 points:

```js
ctrlPts: [{x:0, y:0.5}, {x:1, y:0.5}]
```

### Updating Properties

Use `.set()` normally — the curve is automatically recomputed on any change to text content, font, or curve-specific properties:

```js
obj.set({ text: 'NEW TEXT', fontSize: 80, kerning: 5 });
canvas.renderAll();
```

### Serialization

```js
// Save
const json = canvas.toJSON();

// Restore
fabric.TextRise.fromObject(data, (obj) => {
  canvas.add(obj);
});

// canvas.loadFromJSON will call fromObject automatically
canvas.loadFromJSON(json, canvas.renderAll.bind(canvas));
```

---

## API

### `new fabric.TextRise(text, options)`

Creates a new TextRise object.

### `obj.set(key, value)`

Sets one or more properties. Curve is recomputed automatically when relevant properties change (unless the object is currently in inline-edit mode).

### `fabric.TextRise.fromObject(object, callback)`

Deserializes a plain object (e.g. from `canvas.toJSON()`) back into a `fabric.TextRise` instance.

---

## Browser Compatibility

Works in any modern browser that supports Fabric.js 5.x (Chrome, Firefox, Safari, Edge).

---

## License

MIT — see [LICENSE](./LICENSE).  
Copyright © 2025 Kenneth D'silva (Modracx)
