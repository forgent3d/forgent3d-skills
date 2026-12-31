# Interactive "Try it" pages (`tabs/<name>.html`)

On the **build123d route**, any self-contained HTML file written to `tabs/<name>.html` beside `model.py` appears automatically as a live tab next to the 3D model on `cad-build serve` (and publishes unchanged via `cad-build tab publish` or the page's *Publish & Share* button).

Use a Try-it page to show that the part **actually works** — not just that it looks nice.

## When to write one (and what makes it worth opening)

- **Write one by default** when you just designed a new functional part, mechanism, or assembly that has real behavior to test.
- **Skip it** on quick dimension tweaks ("make the wall 3 mm"), bug fixes, trivial static blocks, or the OpenSCAD route (`.scad` has no tabs).
- **Avoid lazy Three.js eye candy**: don't default to a pointless auto-spin or generic exploded-view slider when the part doesn't call for one, and never fake parametric edits with `mesh.scale` (real parameter changes belong to `#@` knobs, which trigger `onModelUpdate`).
- **Pick the one interaction that fits the part**:
  - **Mechanism / action**: let the user operate it and see real pass/fail states — dial a combination lock to unlock/jam, open a hinge to its stop, slide a latch, drive gears.
  - **Fit & clearance**: render the real object the part holds (phone + MagSafe puck, bearing, desk edge, M4 bolt) alongside the built bodies, with a section/xray or clearance view so the user can see it actually seats.
  - **Assembly / build**: step through parts in real build order (highlighting the active piece and fasteners) only when the assembly genuinely has multi-step order.
  - **Print / load tradeoff**: surface real numbers — run `cad-build print` and write its findings into the page, or compute a simple beam/cantilever check (flagging thin walls, overhangs, or deflection under load). On `cad-build serve` the page can also read them live from `getModel().print` (see the API table), so a slider that thickens a thin wall turns the finding green.

Keep the page focused on **one** job and **2–4 controls** — clean, immediate, no wall of marketing copy.

## Page rules (enforced by the sandbox)

- **No network**: inline all CSS and JS, embed images as `data:` URLs. No external `<script src>`, no ES module `import`, no `<iframe>`, no `localStorage`.
- **Match the user's language** for every visible label (pages are not auto-translated).
- **No duplicate title**: the tab bar already shows `<title>`, a preview badge, and reload.
- **Layout**:
  - With a 3D view: `#stage` fills the viewport edge to edge; one `.f3d-panel.f3d-side` floats on the right (include a Reset button); frame the model in the area left free. Include the `@media (max-width: 640px)` rule below so phone layouts stack instead of covering the 3D view.
  - Without a 3D view (calculator, BOM, print checklist): full-width document with modest padding and vertical scroll.
- **Verify**: `cad-build serve` prints a `problem:` line if a page violates sandbox rules; fix it before handing off.

## App theme & `window.forgent` API

Light/dark mode follows the user's switch automatically when you use `f3d-*` classes and variables:

- Styled by default: `body`, `button`, `input`, `select`, `textarea`, `a`; `aria-pressed="true"` highlights active toggle buttons.
- Classes: `f3d-stage` (fullscreen 3D container), `f3d-panel` + `f3d-side` (right floating panel), `f3d-primary` (main action button), `f3d-muted` (secondary text).
- CSS vars: `--f3d-background`, `--f3d-foreground`, `--f3d-card`, `--f3d-muted`, `--f3d-muted-foreground`, `--f3d-border`, `--f3d-input`, `--f3d-ring`, `--f3d-brand`, `--f3d-brand-foreground`, `--f3d-destructive`, `--f3d-radius`.

`window.forgent` is ready before your first `<script>` runs:

| Member | What it gives you |
| --- | --- |
| `THREE`, `OrbitControls` | Bundled three.js; world is mm, Z-up |
| `await loadThreeBodies()` | `{ [bodyName]: THREE.Group }` — built model meshes in assembled pose |
| `await getModel()` | `{ title, bbox, bodies: [{ name, color, material, purchased, bbox, positions, indices }], joints: [{ id, kind, moveBody, refBody, origin, axis, limits }], params: { [NAME]: { value, min, max, label } }, print?: { errors, warnings, findings } }`. `print` is **optional**. On `cad-build serve` it is the print check of the build on screen and arrives a moment after the model (`onModelUpdate` fires a second time); online it is there once the user has run the print check. While it is missing, say the check is pending, never that the part prints |
| `params` holds **numbers only** | a switch or dropdown knob is not in it: read what it did from the built mesh (`bodies`) |
| `onModelUpdate(cb)` | Fires when the user changes a `#@` knob or `model.py` rebuilds — re-fetch bodies/model |
| `themeColor(name)` / `onThemeChange(cb)` | Read `"#rrggbb"` theme colors for Three.js materials/grids and react to theme switches |
| `savedState` / `saveState(v)` | Persist user choices across reload/tab switches (JSON <= 8 KiB) |
| `reportError(msg)` | Surface an error (uncaught errors report automatically) |

## Minimal 3D skeleton

```html
<!doctype html>
<html>
<head>
<meta charset="utf-8">
<title>Try it</title>
<style>
  @media (max-width: 640px) {
    .f3d-stage { bottom: auto; height: 50%; }
    .f3d-side { top: 50%; left: 0; right: 0; bottom: 0; max-height: none; border-width: 1px 0 0; border-radius: 0; }
  }
</style>
</head>
<body>
<div id="stage" class="f3d-stage"></div>
<aside class="f3d-panel f3d-side">
  <!-- 2–4 focused controls + a Reset button -->
</aside>
<script>
(async () => {
  const F = window.forgent, T = F.THREE;
  const stage = document.getElementById("stage");
  const scene = new T.Scene();
  const camera = new T.PerspectiveCamera(40, 1, 0.5, 5000);
  camera.up.set(0, 0, 1);
  const renderer = new T.WebGLRenderer({ antialias: true, alpha: true });
  renderer.setPixelRatio(Math.min(2, devicePixelRatio));
  renderer.domElement.style.cssText = "width:100%;height:100%"; // else a high-density screen shows it at twice the size
  stage.appendChild(renderer.domElement);
  const controls = new F.OrbitControls(camera, renderer.domElement);
  controls.enableDamping = true;

  scene.add(new T.HemisphereLight(0xffffff, 0x9aa8b8, 1.5));
  const key = new T.DirectionalLight(0xffffff, 1.3);
  key.position.set(120, -160, 240);
  scene.add(key);

  const root = new T.Group();
  scene.add(root);

  function resize() {
    const w = Math.max(1, stage.clientWidth), h = Math.max(1, stage.clientHeight);
    renderer.setSize(w, h, false);
    camera.aspect = w / h;
    camera.updateProjectionMatrix();
  }
  new ResizeObserver(resize).observe(stage);
  resize();

  let bodies = {};
  async function reload(fit) {
    const [model, loaded] = await Promise.all([F.getModel(), F.loadThreeBodies()]);
    root.clear();
    bodies = loaded;
    for (const g of Object.values(bodies)) root.add(g);
    if (fit) {
      const box = new T.Box3().setFromObject(root);
      const c = box.getCenter(new T.Vector3());
      const r = Math.max(10, box.getSize(new T.Vector3()).length());
      controls.target.copy(c);
      camera.position.copy(c).add(new T.Vector3(r * 0.9, -r * 1.1, r * 0.8));
      controls.update();
    }
    return model;
  }

  await reload(true);
  F.onModelUpdate(() => reload(false));

  (function loop() {
    requestAnimationFrame(loop);
    controls.update();
    renderer.render(scene, camera);
  })();
})().catch((e) => window.forgent.reportError(String(e)));
</script>
</body>
</html>
```
