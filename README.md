# Marietta Office: interactive 3D point cloud

## [Open the interactive 3D viewer](https://pranti-debnath.github.io/marietta-office-pointcloud/)

[![Preview of the point cloud](docs/preview.png)](https://pranti-debnath.github.io/marietta-office-pointcloud/)

Runs in any modern web browser. Nothing to install.

- **Drag (left mouse):** rotate
- **Drag (right mouse):** move
- **Scroll:** zoom
- **Double-click:** jump to a spot
- **Menu button (top left):** measuring tools, clipping, colours

## Data

- Source file: `Marietta_Office_0_03_.las` (not stored here; it is over GitHub's 100 MB file limit)
- Points: 10,145,985, all kept, with colour and intensity

## How it was made

The LAS file was converted with [PotreeConverter](https://github.com/potree/PotreeConverter):

```
PotreeConverter Marietta_Office_0_03_.las -o output --encoding BROTLI --generate-page index
```

The page uses the [Potree](https://github.com/potree/potree) viewer. One local change was made in
`docs/libs/potree/workers/2.0/DecoderWorker_brotli.js` so that empty data blocks no longer stop loading.
