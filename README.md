# @trysac/image-annotate-web

[![CI](https://github.com/Trysac/u199-image-annotate-web/actions/workflows/ci.yml/badge.svg)](https://github.com/Trysac/u199-image-annotate-web/actions/workflows/ci.yml)

Browser and Node.js core library for image annotation. Provides bounding boxes, polygons, and point shapes with automatic coordinate clamping, full undo/redo history, spatial hit testing, viewport coordinate transforms, and standard COCO and YOLO export/import formats.

**This package has no user interface and no demo page:** it draws nothing and handles no DOM events. Your canvas or SVG front end turns pointer positions into image coordinates and calls the core:

```javascript
import { createAnnotator, viewToImage } from "@trysac/image-annotate-web";

const view = { zoom: 0.5, panX: 10, panY: 20 };
const annotator = createAnnotator({ width: 800, height: 600, labels: ["dog"] });
const from = viewToImage({ x: 35, y: 45 }, view); // pointerdown position on the canvas
const to = viewToImage({ x: 135, y: 120 }, view); // pointerup position
annotator.add({ kind: "box", x: from.x, y: from.y, w: to.x - from.x, h: to.y - from.y, label: "dog" });
console.log(annotator.shapes());
```

## The Problem

Labelling a few hundred images for a vision model does not justify deploying a heavy labelling platform, yet hand-rolled canvas tools often get coordinate math, undo stacks, and export formats subtly wrong, which silently corrupts training data. This library provides a tested, framework-free annotation engine for any canvas or SVG front end.

## Installation

Not published to npm yet. Build it from a clone, then install it from the local path:

```sh
git clone https://github.com/Trysac/u199-image-annotate-web.git
cd u199-image-annotate-web && npm ci && npm run build
cd ../your-project && npm install ../u199-image-annotate-web
```

Imports keep the package name: `import { ... } from "@trysac/image-annotate-web"`.

## Usage

```typescript
import { createAnnotator, exportCoco } from '@trysac/image-annotate-web';

const ann = createAnnotator({ width: 800, height: 600, labels: ['dog', 'cat'] });
const id = ann.add({ kind: 'box', x: 50, y: 50, w: 200, h: 150, label: 'dog' });
ann.update(id, { x: 60 });
ann.undo();
const coco = exportCoco(ann.doc(), { fileName: 'sample.jpg' });
```

## Public API Summary

- **Entry**: `createAnnotator(opts)` creates a controller. Options: `width`, `height`, `labels`, `maxShapes` (default 10,000), `maxHistory` (default 200).
- **Controller**: `add`, `update`, `remove`, `undo`, `redo`, `hitTest`, `shapes`, `doc`.
- **Transforms**: `viewToImage`, `imageToView`.
- **IO**: `exportCoco`, `exportYolo`, `importCoco`.
- **Errors**: `AnnotateError` with codes: `UNKNOWN_LABEL`, `INVALID_SHAPE`, `LIMIT_EXCEEDED`, `NOT_FOUND`, `INVALID_VIEW`, `INVALID_JSON`, `INPUT_TOO_LARGE`.

## Why not CVAT or Label Studio?

Those are server-based labelling platforms. This is a tiny, embeddable, framework-free TypeScript library that focuses solely on the mathematical core (clamping, transforms, and export) so you can build your own UI without dealing with state corruption.

See [docs/SECURITY.md](docs/SECURITY.md) for vulnerability boundaries.
