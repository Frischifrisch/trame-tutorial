# trame v2 Tutorial

**trame** is a Python web framework from Kitware that weaves together open-source components — VTK, ParaView, Vuetify, and more — into interactive scientific visualization apps, all from pure Python. No JavaScript required.

This repository contains the hands-on tutorial material for trame v2, walking you from a bare-minimum server all the way to a full scientific visualization application with an interactive pipeline drawer.

---

## Table of Contents

- [Prerequisites](#prerequisites)
- [Setup](#setup)
- [How to Run](#how-to-run)
- [Tutorial Modules](#tutorial-modules)
- [Data Files](#data-files)
- [Course Materials](#course-materials)
- [Local vs. Remote Rendering](#local-vs-remote-rendering)
- [Resources](#resources)

---

## Prerequisites

| Requirement | Notes |
|---|---|
| Python 3.8+ | A virtual environment is already provided in the repo root |
| trame | Core framework |
| trame-vuetify | Vuetify 2 component bindings |
| trame-vtk | VTK widget bindings |
| vtk | Required for modules `00`–`04` |
| ParaView 5.10+ | Required for module `05` only; replaces the `vtk` package |

---

## Setup

A Python virtual environment is included in the repository root. Activate it before installing packages or running any module.

**Windows:**
```bat
Scripts\activate.bat
```

**macOS / Linux:**
```bash
source Scripts/activate
```

**Install dependencies** (modules 00–04):
```bash
pip install trame trame-vuetify trame-vtk vtk
```

**For module 05 (ParaView)**, use the Python interpreter bundled with your ParaView installation instead of this virtual environment. ParaView 5.10+ ships with trame built in:
```bash
# Example — adjust path to your ParaView installation
/opt/paraview/bin/pvpython 05_paraview/SimpleCone.py
```

---

## How to Run

Every module follows the same pattern:

```bash
# Run the exercise starter file
python <module>/app.py

# Or run the reference solution
python <module>/solution.py
```

Then open your browser at **http://localhost:8080**.

> **Tip:** `app.py` files are intentionally incomplete — they are your starting point for each exercise. The matching `solution_*.py` or `solution.py` files show the finished result.

---

## Tutorial Modules

### `00_setup` — Hello trame

The smallest possible trame application. Introduces the two fundamental building blocks: a **server** and a **layout**.

| File | Purpose |
|---|---|
| `app.py` | `get_server()` + `SinglePageLayout` displaying "Hello trame" |

**Key concepts:** `get_server()`, `client_type="vue2"`, `SinglePageLayout`, `server.start()`

---

### `01_vtk` — VTK Pipeline Integration

Connects a VTK rendering pipeline to a trame UI using **local rendering** (`VtkLocalView`), where geometry is serialized and rendered directly in the browser via WebGL.

| File | Purpose |
|---|---|
| `app_cone.py` | Starter: cone source wired to a `VtkLocalView` |
| `solution_cone.py` | Completed cone viewer |
| `app_flow.py` | Starter: carotid flow dataset exercise |
| `solution_flow.py` | Carotid flow with velocity glyphs, isosurface contours, and bounding-box outline |
| `solution_ray_cast.py` | Volume rendering via `vtkFixedPointVolumeRayCastMapper` (iron protein dataset) |

**Key concepts:** VTK render window setup, `VtkLocalView`, `vtkConeSource`, `vtkGlyph3D`, `vtkContourFilter`, `vtkOutlineFilter`, volume ray casting

---

### `02_layouts` — Vuetify Layout Patterns

Explores the three built-in trame page layouts, all applied to the same VTK cone scene.

| File | Purpose |
|---|---|
| `app_cone.py` | Shared exercise starter |
| `solution_SinglePage.py` | Basic single-page layout |
| `solution_SinglePageWithDrawer.py` | Single-page layout with a collapsible side drawer |
| `solution_FullScreenPage.py` | Full-browser-window layout |

**Key concepts:** `SinglePageLayout`, `SinglePageWithDrawerLayout`, `FullScreenPage`, layout slots (`toolbar`, `drawer`, `content`)

---

### `03_html` — HTML Widgets and Reactive State

Adds interactive Vuetify widgets to the cone viewer and introduces trame's **reactive state system**.

| File | Purpose |
|---|---|
| `app_cone.py` | Starter with a bare cone viewer |
| `solution_buttons.py` | Toolbar buttons wired to Python callbacks via `ctrl` |
| `solution_final.py` | Resolution slider + dark-mode toggle + reset button, using `@state.change` |

**Key concepts:** `state`, `ctrl`, `@state.change` decorator, `VSlider`, `VSwitch`, `VBtn`, `VIcon`, two-way data binding with `v_model`

---

### `04_application` — Full Scientific Visualization App

A complete, production-style viewer that reads an unstructured grid file and exposes a rich interactive UI.

| File | Purpose |
|---|---|
| `app.py` | Starter scaffold with VTK pipeline comments to guide you |
| `solution.py` | Full reference implementation |

**What the solution demonstrates:**
- Reads `disk_out_ref.vtu` (XML unstructured grid) via `vtkXMLUnstructuredGridReader`
- Mesh actor with configurable representation (Points / Wireframe / Surface / Surface with Edges)
- Contour actor with interactive isovalue slider
- Cube axes overlay (`vtkCubeAxesActor`)
- `SinglePageWithDrawerLayout` with a `GitTree` pipeline widget for visibility and selection
- Per-actor color-by array selector and colormap presets (Rainbow, Inverted Rainbow, Greyscale)
- Per-actor opacity slider
- `VtkRemoteLocalView` — switchable between local (WebGL) and remote (server-side image streaming) rendering at runtime

**Key concepts:** `SinglePageWithDrawerLayout`, `trame.GitTree`, `VtkRemoteLocalView`, `configure_serializer`, `LookupTable` presets, multi-actor pipeline management

---

### `05_paraview` — ParaView Integration

Replaces the standalone VTK stack with a running ParaView server. Uses **remote rendering** (`VtkRemoteView`), where frames are rendered server-side and streamed as images to the browser — ideal for large datasets or HPC environments.

| File | Purpose |
|---|---|
| `SimpleCone.py` | Interactive cone with a resolution slider, powered by `paraview.simple` |
| `StateLoader.py` | Load and display an existing ParaView state file (`.pvsm`) via CLI argument |

**Run StateLoader with a `.pvsm` file:**
```bash
pvpython 05_paraview/StateLoader.py --data data/pv-state-diskout.pvsm
```

**Key concepts:** `paraview.web.venv`, `paraview.simple`, `paraview.VtkRemoteView`, `simple.LoadState()`, `on_server_ready` hook

---

## Data Files

All data files live in the `data/` directory and are referenced by relative path from the module scripts.

| File | Format | Used by |
|---|---|---|
| `disk_out_ref.vtu` | VTK XML Unstructured Grid | `04_application`, `05_paraview` (state files) |
| `carotid.vtk` | VTK Legacy Structured Points | `01_vtk` (flow solution) |
| `ironProt.vtk` | VTK Legacy Structured Points | `01_vtk` (ray cast solution) |
| `pv-state.pvsm` | ParaView State | `05_paraview/StateLoader.py` |
| `pv-state-diskout.pvsm` | ParaView State | `05_paraview/StateLoader.py` |

---

## Course Materials

The `course/introduction/` directory contains the full 2-hour introductory course:

| File | Description |
|---|---|
| `Introduction_to_trame.pdf` | Slide deck for the course |
| `trame_intro_ref.pdf` | Quick-reference card to keep handy |
| `exercises.zip` | Exercise code samples |
| `README.md` | Links to the recorded video session |

📹 **[Watch the recorded session on Vimeo](https://vimeo.com/761096621/af2287747f)**

---

## Local vs. Remote Rendering

trame supports two rendering modes. Understanding the tradeoff helps you choose the right one for your use case.

| | Local Rendering (`VtkLocalView`) | Remote Rendering (`VtkRemoteView`) |
|---|---|---|
| **How it works** | VTK geometry is serialized and sent to the browser; WebGL renders it client-side | VTK renders server-side; compressed image frames are streamed to the browser |
| **Best for** | Moderate-sized datasets, interactive manipulation, low-latency feel | Large/complex datasets, HPC clusters, when clients lack GPU |
| **Network cost** | Higher on first load (geometry transfer); lower during interaction | Low on load; higher during interaction (image stream) |
| **GPU required** | On the client (browser) | On the server |
| **trame widget** | `vtk.VtkLocalView` | `vtk.VtkRemoteView` |
| **Switchable at runtime** | — | `vtk.VtkRemoteLocalView` (used in `04_application`) |

---

## Resources

- 📖 [trame Tutorial](https://kitware.github.io/trame/guide/tutorial/)
- 🌐 [trame Website](https://kitware.github.io/trame/)
- 💾 [trame GitHub](https://github.com/Kitware/trame)
- 🔷 [VTK Examples (Python)](https://kitware.github.io/vtk-examples/site/Python/)
- 🟥 [ParaView Documentation](https://docs.paraview.org/)
- 💬 [trame Discussions](https://github.com/Kitware/trame/discussions)

