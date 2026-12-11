# Buddhabrot

A WebGL 2 simulator of the **Buddhabrot**. Instead of colouring each point of the Mandelbrot set by its escape time, it traces the **path** of every orbit and accumulates where it passes, like a long-exposure photo of the night sky.

The page also explains, step by step and with two small interactive labs, how the image is built.

**Live:** https://vincentcqd.github.io/buddhabrot/ ([version française](https://vincentcqd.github.io/buddhabrot/fr.html))

- English: `index.html`
- French: `fr.html`

## Features

- Progressive GPU rendering (WebGL 2 transform feedback, floating-point accumulation, log scale)
- Presets: Buddhabrot, Nebulabrot, Anti-Buddhabrot, Julia c = −0.154 − 0.659i, Douady rabbit
- Mandelbrot and Julia modes, with adjustable c for Julia
- Filters: max iterations, minimum orbit length, skip the start or end of orbits, escaping and/or bounded orbits
- White-and-amber or Nebula palettes, exposure, contrast, “Buddha” rotation
- Drag to pan, +/− to zoom

## Run

No dependencies and no build step: open `index.html` in a browser that supports WebGL 2 with `EXT_color_buffer_float`.

```bash
python3 -m http.server 8000
```

Then go to http://localhost:8000.
