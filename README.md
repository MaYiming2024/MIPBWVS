# MIPBWVS
MIPBWVS is a desktop application for visualising stationary states of a particle confined by a hard-wall infinite potential. The potential is zero inside a finite domain and infinite outside it, so the wavefunction vanishes on the wall. 
# MIPBWVS · Modular Shape Branches

Version 1.0.0. The public application name is **MIPBWVS** (Modular Infinite
Potential Box Wavefunction Visualizer); older development labels such as
“Infinite Well Lab” and “Orbital Lab” refer to the same code base.

All Python comments, docstrings, GUI strings, plot titles, status messages and
English tooltips are in English. The folder name is retained so it is easy to
find next to the original project.

This version reorganizes the original plotting files (`plot1.py`–`plot6.py`,
`plot_sph*.py`, `plot_circ*.py`) into **one Python module per shape**, managed
by a single, fully English, dark-themed GUI.

## 1. Directory layout

```text
MIPBWVS/
├─ core.py                 # physics: rectangular / circular / spherical wells
├─ theme.py                # dark theme, cards, gradients, buttons, tooltips
├─ palettes.py             # colour schemes (classic, signed, cividis, ...)
├─ gui_main.py             # unified GUI (the only entry point)
├─ selftest.py             # smoke test for every shape and every view
├─ shapes/
│  ├─ __init__.py          # registry: SHAPES = [SquareBox, RectBox, CircBox, SphBox]
│  ├─ base.py              # BoxModule / Param / PlotOption + shared plot helpers
│  ├─ square.py            # square well / cube: 1D, 2D, 3D
│  ├─ rect.py              # rectangular well / box: 1D, 2D, 3D
│  ├─ circ.py              # circular well: 1D radial, 2D disk
│  └─ sph.py               # spherical box: 3D slice, shell, volume
└─ screenshots/            # GUI and view previews
```

**One shape = one file.** The GUI contains no shape-specific physics or
plotting code. It reads the following from each branch:

- `params(dim)` — parameter specification
- `build(dim, values)` — wavefunction, density, energy
- `plot_options(dim)` — view buttons
- `render(data, option, labels=True)` — returns a matplotlib or Plotly figure

## 2. Run

```bash
cd MIPBWVS
python gui_main.py
```

Dependencies: `numpy`, `scipy`, `matplotlib`, `plotly`.

```bash
pip install -r requirements.txt
```

## 3. GUI

- **Left sidebar** — four colored shape cards. The selected card gets a
  colored border and accent; the dimension buttons enable only the supported
  dimensions.
- **Gradient header** — current shape, dimension, energy and `ONE FILE / SHAPE`.
- **Parameter panel** — generated from the current shape/dimension. Two-column
  layout so the spherical box (six parameters) does not make the page too tall.
- **Live preview** — an embedded matplotlib canvas; no pop-up needed.
- **View buttons** — each shape exposes its own list; clicking opens a full
  figure window.
- **Status card** — energy eigenvalue, quantum numbers and current module file.
- **Dark theme** — `#090E1A` background, cards, cyan/pink/orange/violet accents,
  gradient header.

### Labels on/off

The **Show plot labels** checkbox in the render settings controls:

- figure titles
- axis labels and tick labels
- colorbar labels and ticks
- info boxes

The density map, wall outline, surfaces, volumes and Plotly box frames remain
visible. The setting applies to both the embedded preview and full views.

Energy, size and quantum-number readouts are placed **outside the axes**, in
the figure margin below the plot, so they never cover the density map. Wall and
reference lines are solid; there is no dashed-line styling. Matplotlib titles,
axis labels, colorbar labels and footers use LaTeX-style mathtext.

### Hover tooltips

Every shape card, dimension button, plot view card, render entry and the
refresh button has an English tooltip with a short explanation of what it does.

## 4. Colour schemes

The sidebar has a **COLOUR SCHEME** selector. The active scheme is used by the
embedded preview and every full view.

| Scheme | Palette | Notes |
|---|---|---|
| Classic (warm / cool) | white-yellow-orange-red | Warm sequential density; 1D signed curves use warm for positive and cool for negative. |
| Signed (RdBu) | blue-white-red | Diverging: negative blue, zero white, positive red. Density is non-negative, so it occupies the white-to-red half. |
| Cividis | blue-yellow | Recommended for colour-blind-safe presentations and print. |
| Deuteranopia | PuOr | Purple-orange, tuned for green-blind viewers. |
| Protanopia | PuOr | Purple-orange, tuned for red-blind viewers. |
| Tritanopia | PiYG | Pink-green, tuned for blue-blind viewers. |
| Mono | greyscale | Full colour blindness and black-and-white printing. |
| Turbo | high-saturation rainbow | Large-screen projection; maximum colour separation, not colour-blind safe. |

Each scheme has an English hover description in the GUI.

## 5. Views per branch

For every 3D shape, the parameter panel has a **Plane** selector with all three
central cross-sections:

- cube / rectangular box: `x = Lx/2`, `y = Ly/2`, `z = Lz/2`
- spherical box: `x = 0`, `y = 0`, `z = 0`

The slice and shell-slice views follow that selection.

### `square.py`

| Dimension | Views |
|---|---|
| 1D | wavefunction + probability density |
| 2D | heatmap, 3D surface |
| 3D | selectable central x/y/z slice map, slice surface, Plotly volume |

### `rect.py`

| Dimension | Views |
|---|---|
| 1D | wavefunction + probability density |
| 2D | heatmap, 3D surface |
| 3D | selectable x/y/z slice map, slice surface, Plotly volume |

### `circ.py`

| Dimension | Views |
|---|---|
| 1D | `R_nm(r)`, `|R|^2` and `2*pi*r*|R|^2` |
| 2D | disk heatmap, disk surface |

### `sph.py`

| Dimension | Views |
|---|---|
| 3D | central x/y/z slice `|psi|^2`, central shell-density slice, Plotly `|psi|^2` volume, Plotly shell-density volume |

## 6. Adding a new shape

1. Create `shapes/myshape.py` and subclass `BoxModule`.
2. Implement `params`, `build`, `plot_options` and `render`.
3. Import it in `shapes/__init__.py` and append it to `SHAPES`.

The GUI will automatically create the card, parameter form and view buttons;
`gui_main.py` does not need to change.

## 7. Test

```bash
python selftest.py
```

Covered:

- all four registered branches
- every supported dimension
- every view, including matplotlib PNG and Plotly HTML output
- all eight colour schemes

Current result:

```text
all modular tests passed
```

## 8. Relationship to the old directories

- The earlier monolithic folder is unchanged.
- This directory is an independent modular rewrite; the old `plot1.py` etc.
  are no longer needed here.
- The self-gravity/horizon extension is a separate project.

## 9. Preview

![GUI](screenshots/gui.png)
