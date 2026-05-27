# mathviz

React/Vite/TypeScript Math-Visualizer — frühes Stadium.

## Ziel

Interaktive Visualisierung mathematischer Konzepte: 2D/3D-Funktionsplots, parametrische Kurven, komplexe Zahlen, Fraktale. Browser-basiert, GPU-beschleunigt wo sinnvoll.

## Stack

- React 18+ + TypeScript + Vite (HMR)
- Optional: Three.js für 3D, p5.js für 2D-Sketches, MathJax/KaTeX für Formel-Rendering

## Setup

```bash
npm install
npm run dev   # http://localhost:5173
npm run build
npm run lint
```

## Roadmap

1. Erstes 2D-Funktionsplot-Modul (canvas-basiert)
2. 3D-Surface-Plot mit Three.js (z = f(x,y))
3. Parametrische Kurven mit Slider-Controls
4. Komplexe Zahlen (Argand-Diagramm + farbcodierter Phasenplot)
5. Mandelbrot/Julia-Renderer (WebGL-Shader)

## Status

Skeleton — Vite-Boilerplate steht, kein eigener Inhalt. Nächste Iteration: erstes Plot-Modul.
