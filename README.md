# Matrix Multiplication Widget

An interactive, single-file 2×2 matrix multiplication visualizer for exploring linear composition ($R = M_2 \cdot M_1$) in 2D vector space.

**Live demo:** https://titouandk.github.io/matrix-multiplication-widget/

## Features

- **Three synchronized vector spaces** — inspect the resulting transformation $R = M_2 \cdot M_1$ alongside editable $M_2$ and $M_1$ column vectors.
- **Direct manipulation** — drag vector tips directly on the $M_1$ and $M_2$ canvases, or type values into the matrix entries.
- **Live geometric feedback** — dragging vectors in $M_1$ displays live color-coded coordinates and shows how $M_2$'s basis vectors combine to form each column of $R$.
- **Animated composition** — smooth transitions and step-by-step linear combination visuals when matrix values change.
- **Self-contained** — zero build step and zero runtime dependencies; everything lives in [`index.html`](index.html).

## Local Usage

Clone the repository and open `index.html` in any modern browser:

```bash
git clone https://github.com/titouandk/matrix-multiplication-widget.git
cd matrix-multiplication-widget
open index.html
```

## License

This project is licensed under the [MIT License](LICENSE).
