# OPOSSUM 0.9.0: Interactive 3D View, Optical Optimization, and Stabilized File Format

We are thrilled to announce the release of OPOSSUM 0.9.0! For those new to the project, OPOSSUM stands for Open-Source Optic Simulation System and Unified Modeler.

Version 0.9.0 represents a major leap forward in usability, visual feedback, and automated design capabilities. Building on the laser amplifier and material foundations introduced in 0.8.0, this release brings an interactive **3D View** directly into the GUI, introduces a dedicated **optical system optimization** framework, stabilizes the **`.opm` v1 file format**, and upgrades HTML analysis reports with **interactive graphs**.

Please note that despite these major steps forward, the software is still considered experimental and is currently not recommended for critical production use. However, due to the stabilzed model file format, feel encouraged to test the software for your easier optical setups.

## Interactive 3D View and Split-Pane Workspace

Understanding complex three-dimensional beam paths from a node graph alone can be challenging. OPOSSUM 0.9.0 thus introduces a built-in 3D viewer that renders your placed optical setup in real time:

* **Full Setup & Ray Visualization:** Inspect optical components, the optical axis, and traced rays in 3D. Polychromatic beams are rendered in false colors across the spectrum, and additive ray overlays preserve color fidelity where beams cross.
* **Perspective & Orthographic Views:** Switch seamlessly between perspective projection (with optional 360° HDR environment reflections) and an orthographic CAD-style view featuring a world-anchored grid and rulers.
* **Bidirectional Selection & Split Editor:** Clicking a component in the 3D scene selects it in the node graph and properties sidebar (and vice versa). With the new resizable side-by-side editor panes, you can keep the node graph and 3D view open simultaneously while building your setup.

*[Placeholder: Screenshot of Split-Pane GUI with Node Graph and 3D View]*

## Optical System Optimization (`opossum_optimization`)

OPOSSUM 0.9.0 moves beyond pure forward simulation by introducing an integrated optimization engine:

* **Scoped Optimization & Free Variables:** Select specific parameters—including component distances and local node alignment variables—as free variables with enforced hard lower and upper bounds.
* **Detector Observables & Merit Function:** Define optimization targets directly from detector observables across your optical setup and monitor convergence in real time through live progress updates.
* **Optimization algorithms:** OPOSSUM covers both local (Damped least squares / Levenberg-Marquard, Nelder-Mead) as well as global (simulated annealing) optimization algorithms.
* **Seamless Workflow Integration:** Optimization configurations are persisted directly inside `.opm` documents and integrate cleanly with the GUI's undo/redo stack.

*[Placeholder: Screenshot of the Optimization Dialog / Progress View]*

## Stabilized `.opm` v1 File Format and JSON Schema

With the data model maturing, `.opm` files now carry an explicit **format version 1** specification, backed by automatic **JSON Schema** generation for external validation and tooling.

Under the hood, component geometry and surface physics have been unified:

* **Optic Shapes & Per-Face Coatings:** Port apertures have been replaced by explicit per-component *Optic Shapes* (supporting custom outlines and bores) as well as per-surface coatings and LIDT thresholds—including a new `Separator` coating model for beam splitters.

## New optical node `bored mirror`

* **Bored Mirrors:** OPOSSUM now supports mirrors with straight or tilted bores.

## Improved Analysis Reports and Diagnostics

* **Interactive Plotly Graphs:** Charts in the generated HTML analysis reports are now interactive, allowing you to zoom, pan, and inspect data points directly in your browser.
* **Zernike Wavefront Decomposition & Fluence Diagnostics:** The wavefront monitor now computes Zernike polynomial decompositions. In addition, Voronoi ray-tube fluence maps feature improved boundary handling, caustic warnings, and optional fluence uncertainty estimates.
* **Live Positioning Feedback:** The node editor now highlights where an optical axis stops or misses a component, displays positioning distances directly on connections, and supports back-to-front chain placement.

## Bug Fixes and Performance

Alongside the major subsystems above, version 0.9.0 includes numerous performance improvements (such as cached positioning runs, faster node dragging in large graphs, and $O(n \log k)$ wavelength bundle splitting) and bug fixes across ghost-focus analysis, reference node synchronization, and undo/redo handling.

## By the Numbers

To ensure stability as our codebase continues to scale, here is a look at OPOSSUM's development metrics since the 0.8.x series:

* **Codebase Size:** More than [XXX.XXX] lines of Rust code ([XX.XXX] lines pure code).
* **Test Suite:** More than [X.XXX] unit, integration, and Playwright GUI tests.
* **Development Activity:** >850 commits pushed since version 0.8.1, bringing the total on the main branch to more than [X.XXX] commits.
* **Tickets Resolved:** More than [XX] pull requests merged since version 0.8.1.

## Download

You can download the new version 0.9.0 directly from [GitHub](https://github.com/opossum-labs/opossum/releases/tag/0.9.0)

We look forward to your feedback as we continue to evolve OPOSSUM!
