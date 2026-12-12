# After image

**像素與動態視覺處理儀器 · Pixel and motion visual instrument**

A single-file, browser-based visual processing tool. Drop in an image or video, or use your camera, and re-render it in real time as ASCII, dither, mosaic, line art, and more.

**Live demo:** https://benson-lee-cpu.github.io/Afterimage/

<!-- TODO: add a screenshot or short GIF of the live demo here -->

## Features

- Sources: upload, drag-and-drop, or paste PNG, JPEG, WebP, GIF, SVG, MP4, and WebM files; live camera; built-in dynamic flow-field and 3D clownfish demos
- Effects: ASCII character rendering, dither (error diffusion, Riemersma, ordered matrix, clustered dot, and more), circle packing, geometric sampling, line and path patterns, mosaic, and the original frame
- Presets, from standard full colour and retro CRT to halftone, Riso, Game Boy, thermal, and contour styles
- Signal, shape, and tracking panels: control which pixel values drive each effect, choose and rotate shapes, and track bright regions across frames with markers, trails, and node connections
- Post-processing: bloom, RGB chromatic aberration, scanlines, CRT phosphor grille, film grain, and vignette
- Split-view comparison against the original, playback speed control, and frame stepping

## Export

- Save the current frame as PNG or SVG, or copy the ASCII rendering as plain text
- Export video as MP4, rendered frame by frame offline with WebCodecs VideoEncoder and mp4-muxer in BT.709 / sRGB, or record in real time as WebM
- Download the tool itself as a standalone HTML file

## Run locally

Open `index.html` in any modern browser. There is no build step and no external dependency; the whole tool is contained in that one file.

All processing runs locally in your browser. Your files are never uploaded to a server.

## Deployment

The live demo is served from this repository with GitHub Pages.
