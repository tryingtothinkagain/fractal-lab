# Fractal Lab

An interactive, zero-dependency **Chaos Game** studio for exploring polygon fractals with arbitrary, composable corner and sequence rules.

Just open `index.html` in any modern browser — no build step, no bundler, no external CDNs.

## Features

### Composable Rule Engine (`Rules` tab)
Stack any number of rules together (combined with **AND** or **OR**), toggle individual rules live, and watch deadlock detection and effective branching factor update in real time:

- **Window Count (`No K in W`)** — e.g. *can't pick the same corner twice in a row* (`2 in 2`), *can't pick the same corner 2 out of 3 times* (`2 in 3`), *3 in a row* (`3 in 3`), *3 in 5*, or any `K` in `W`.
- **Relative Offset (`CW / CCW / opp`)** — forbid or require circular offsets from `k` picks ago (`0 same`, `+1 CW`, `-1 CCW`, `+2 CW`, `-2 CCW`, `opp`), with one-click chips for **Clockwise (+1)**, **Counter-CW (-1)**, **Adjacent (±1)**, **Same**, and **Opposite**. Corners are numbered clockwise (`0 → 1 → …`) with a directional chevron on edge `0 → 1`.
- **If → Then (Conditional)** — multi-step rules such as *"If the last 2 picks were the same → forbid ±1 CW/CCW"*, *"If last step was +1 CW → forbid -1 CCW"*, *"If same corner run ≥ 2 → …"*, or per-corner triggers.
- **Pattern Ban** — ban or require:
  - **Abstract patterns** (`AA`, `ABA`, `A*A`, `ABAB`) with optional `A ≠ B` distinct binding
  - **Step-delta patterns** (`0, ±1`, `+1, +1; -1, -1`, `+1, -1`)
  - **Literal corner sequences** (`0, 1, 2`, `0, *, 0`)
- **Transition Grid** — clickable $N \times N$ directed adjacency matrix (`previous corner → next corner`) for asymmetric Markov rules.
- **Custom JS Expression** — full arbitrary predicate returning `true` to allow corner `c`, with helpers `c, h, N, step, d(a,b), dist(a,b), count(v,w), distinct(w), runLen()`.

### Geometry, Inspection & Rendering
- **Interactive Polygon Controls (`Corners` tab)** — regular $N$-gons ($N = 3 \dots 12$), optional center & edge midpoint anchors (e.g. Sierpinski Carpet & Vicsek), draggable corner handles right on the canvas, per-corner probability weights & custom jump ratios, exact **Optimal N-flake** contraction ratio button, and step rotation twist.
- **Watch / Step-by-Step Inspection** — switch to **Watch** or click **Step +1** to trace each jump ray, view the live recent-picks tape, and see blocked corners slashed out directly on the canvas. Switch to **Grow** or **Turbo** (up to 500k+ points/sec) for high-resolution fractals.
- **Log-Density Accumulation Renderer** — zoom and pan infinitely (wheel zoom + drag background), switch coloring modes (**Corner Blend**, **Last Corner**, **Density Map**, **Jump Offset**), adjust exposure live, toggle **Dark / Light** theme without losing accumulated points, copy **Share Links** (URL hash state), or export **PNG**.
- **18 Built-in Presets** — including *Square: No Repeat*, *Square: No 2 in 3*, *Square: No Clockwise (+1 CW)*, *Square: No Counter-CW (-1 CCW)*, *Pentagon: 2 Same → No Adj*, *Sierpinski Carpet*, *Golden Pentaflake*, and *Hexaflake*.

## Running Locally

```bash
git clone https://github.com/tryingtothinkagain/fractal-lab.git
cd fractal-lab
```

Open `index.html` directly in your browser (or serve it with `python -m http.server`).

## License

[MIT](LICENSE)
