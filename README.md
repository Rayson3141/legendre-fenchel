# Intercept / springs

An interactive, static, single-page site that makes **Legendre–Fenchel conjugation**
and **Fenchel–Rockafellar duality** visual and tactile. Two linked modes:

- **Mode A — conjugate = intercept.** For a convex `f` and slope `p`, the conjugate
  `f*(p) = sup_x ( p·x − f(x) )` is exactly **minus the vertical intercept** of the
  highest line of slope `p` lying under the graph. Drag the slope (or slide the tangent
  along the curve) and watch `(p, f*(p))` trace the conjugate in the right panel, with the
  Fenchel–Young equality `f(x̄) + f*(p) = p·x̄` shown holding at the contact point.

- **Mode B — duality = maximally separated parallel tangents.** A convex `f` sits on top and a
  concave `g` below (`f ≥ g`). The **primal** is the smallest vertical gap,
  `P = min_x [ f(x) − g(x) ]`; the **dual** is the widest separation of two parallel tangent
  bars, `D = max_p [ g_*(p) − f*(p) ]`, where `f*(p) = sup_x (p·x − f(x))` is the convex
  conjugate and `g_*(p) = inf_x (p·x − g(x))` is the concave conjugate. A coil spring pushes the
  two rigid rods apart; neither can cut through its curve, so they settle as the slope-`p`
  supporting lines (intercepts `−f*(p)` and `−g_*(p)`), and the assembly rotates — by gradient
  ascent on the separation `S(p) = g_*(p) − f*(p)`, with `S'(p) = x̄_g(p) − x̄_f(p)` — to the
  common slope `p*`. **Fenchel's theorem made visible:** at rest the two tangency points and the
  primal minimum-gap line all sit at the same `x*`, and the maximal separation equals the minimal
  gap, `D = P`. Drag the primal line, drive the relaxation with Play/Pause/Reset, or set the slope
  by hand.

Both modes accept **arbitrary convex functions**: presets, a typed formula, or a
draggable convex profile. Conjugates are computed by the **discretised Legendre transform**
`f*(p) = max_i ( p·x_i − f(x_i) )`, which returns the conjugate of the convex envelope, so
kinks, flat pieces, and even non-convex inputs are handled gracefully.

## Tech

Pure static site — React + Vite, hand-drawn Canvas for the plots and an SVG layer for the
springs and force vectors, `requestAnimationFrame` for the relaxation. The only runtime
dependencies are `react` and `react-dom`. The math (parser, Legendre transform, duality)
lives in `src/math/` and has **no UI dependencies**, so it is unit-checked directly in Node.

```
src/
  math/      parser.js  legendre.js  functions.js     ← pure numerics, no DOM
  lib/       plot.js  convex.js  theme.js
  components/ ModeA  ModeB  FunctionPicker  DrawPad  PlotCanvas
  hooks/     useSize.js
verify.mjs   ← node check: conjugates vs analytic, Fenchel–Young, P = D + tangency coincidence
```

## Develop

```bash
npm install
npm run dev        # http://localhost:5173
npm run verify     # runs the math verification suite (18 checks)
npm run build      # outputs static files to dist/
npm run preview    # serve the production build locally
```

## Deploy to GitHub Pages

A project site is served from `https://<user>.github.io/<repo>/`, so assets must use the
base path `/<repo>/`. This is handled two ways:

1. **GitHub Actions (recommended).** `.github/workflows/deploy.yml` is included. In your
   repo: *Settings → Pages → Build and deployment → Source: GitHub Actions*. Push to
   `main`; the workflow runs `npm run verify`, builds with
   `BASE_PATH="/<repo>/"` (derived automatically from the repository name), and publishes
   `dist/`. No manual base-path editing required.

2. **Manual / `gh-pages`.** Build with the base path set, then publish `dist/`:

   ```bash
   BASE_PATH="/<repo>/" npm run build
   npx gh-pages -d dist        # or push dist/ to a gh-pages branch
   ```

   If you prefer the `docs/` approach, build into `docs/` and point Pages at it.

The fallback `base` in `vite.config.js` is `/intercept-fenchel/`; change it to match your
repository name if you are not using the Actions workflow.

## The math, briefly

- **Conjugate.** `f*(p) = sup_x (p·x − f(x))`. The supremum is attained at the contact
  point `x̄` with `p ∈ ∂f(x̄)`; the supporting line `ℓ_p(x) = p·x − f*(p)` meets the
  vertical axis at `−f*(p)`. Fenchel–Young: `f(x) + f*(p) ≥ x·p`, with equality iff
  `p ∈ ∂f(x)`.
- **Kinks vs flats.** At a kink, a whole interval of slopes shares one contact point. On a
  flat piece, one slope supports a whole interval of `x` (a contact *segment* — highlighted).
- **Fenchel duality (1-D, A = I).** Convex `f` on top, concave `g` below, `f ≥ g`. The smallest
  vertical gap `P = min_x (f − g)` equals the widest parallel-tangent separation
  `D = max_p (g_*(p) − f*(p))`. At the optimum the common slope is `p* = f′(x*) = g′(x*)`, the
  two tangency points coincide at `x*`, and `S(p*) = f(x*) − g(x*) = P = D`. The **touching case**
  `P = 0` collapses the two bars onto one line.

## License

MIT.
