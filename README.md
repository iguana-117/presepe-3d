# 3D Nativity Scene – Virtual Tour

An interactive 3D virtual tour of a nativity scene (_presepe_), built using **3D Gaussian Splatting (3DGS)** and hosted as a static web application on GitHub Pages.

## Live Demo

Visit the live tour at: `https://<your-username>.github.io/presepe-3d/`

## Controls

- **Rotate:** Left-click and drag (or 1-finger drag on mobile)
- **Zoom:** Mouse wheel (or pinch on mobile)
- **Pan:** Right-click and drag (or 2-finger drag on mobile)
- **Focus on a point:** Double-click on any object to center rotation
- **Guided Tour:** Click the numbered markers to jump to specific scenes and read their descriptions

<!-- ## Running Locally
Because the viewer loads external assets (`.sog` model and `settings.json`), opening `index.html` directly via `file://` will be blocked by browser CORS policies. To test it locally, serve the repository folder with a local HTTP server:

```bash
# Inside the repository root folder
python -m http.server 8000

```

Then open `http://localhost:8000` in your browser. -->

## Project Structure

```text
.
├── index.html          # Main landing page embedding the 3D viewer
├── README.md           # Project documentation

```

<!-- ```text
.
├── index.html          # Main landing page embedding the 3D viewer
├── README.md           # Project documentation
└── viewer/             # Exported SuperSplat Viewer package
    ├── index.html
    ├── index.js
    ├── index.css
    ├── index.sog       # Compressed 3D Gaussian Splatting model
    └── settings.json   # Camera presets and interactive annotations
``` -->

## Software & Workflow

This project was created using an open-source 3D Gaussian Splatting pipeline:

- **[Open Camera](https://opencamera.org.uk/)** – Image capture on Android with locked exposure, ISO, and white balance.
- **[COLMAP](https://colmap.github.io/)** – Structure-from-Motion (SfM) for camera pose estimation and sparse point cloud generation.
- **[Brush](https://github.com/ArthurBrussee/brush)** – 3D Gaussian Splatting training.
- **[SuperSplat Editor & Viewer](https://github.com/playcanvas/supersplat)** – Scene cleaning, leveling, `.sog` compression, interactive annotations (`settings.json`), and open-source web viewer.
- **GitHub Pages** – Free static web hosting.
