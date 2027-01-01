# Interactive "Try it" pages (`tabs/<name>.html`)

On the **build123d route**, any self-contained HTML file written to `tabs/<name>.html` beside `model.py` appears automatically as a live tab next to the 3D model on `cad-build serve` (and publishes unchanged via `cad-build tab publish` or the page's *Publish & Share* button).

The part should prove itself in the first ten seconds, in the user's hands.

## The shape of a page people show each other

1. **Open on the problem.** The page loads in a state that already tells the story: two rings green and one orange, a bearing rattling in its pocket, a shelf bent under 10 kg. No intro, no title card, no spinning model.
2. **One big action.** A primary button or a drag on the part itself: *Pull the core*, *Drop the phone in*, *Add 5 kg*. It answers within a second.
3. **A verdict in big words.** A filled banner in red, orange or green: "Jammed", "Fits", "Too weak for 10 kg", with one line of numbers under it.
4. **A knob that flips it.** Name the parameter to move ("Rib thickness, under Parameters"). It rebuilds the real part and the verdict changes. This is what separates it from an animation, so make sure at least one knob crosses the line.
5. **The way out.** The user can print it: the 3MF is in *Export* (*Parts laid out to print* when there are several), and a fit has its `cad-build coupon` piece.

Which story:

- **Mechanism**: let them operate it, wrong and right. Offer a *See inside* toggle that shows why.
- **Fit**: the real object at its real size, dropping in, cut open, with a close-up of the gap in mm.
- **Load / print**: weight goes on, the part bends and colours, the print findings sit beside it.
- **Assembly**: build order step by step, only when the order matters.

## Evidence before pixels

1. **Show the built parts, in 3D.** A mechanism, fit or load page moves the
   bodies from `loadThreeBodies()`: hide the cover, clip with a plane, look
   straight down if the action is flat. Never redraw the part in SVG or on a 2D
   canvas: a drawing looks the same when the part is wrong, and the user asked
   to see theirs. What is not in the model (a phone, a tube, water) is a three.js
   mesh in the same scene, at its real size. A small diagram may sit beside it.
   This holds when another design skill is in use too: take its type and
   colours, keep the real parts.
2. **Prove it in the kernel first.** Sweep the motion with `measure.interference`, measure the seat with `measure.cylinders`, read `cad-build print`. If the check and the page disagree, the page is wrong.
3. **Read the built mesh.** Take a pocket's diameter or a slot's angle from `getModel().bodies`, so a changed knob changes the verdict. A constant copied into the page goes stale.
4. **State the method on the page** in one line: the rule or formula, the material values, what is left out. An estimate is called an estimate.

**Skip it** on edits to a part that has its page already, on fixes, and for a `.scad` (no tabs there). 2-4 controls; everything else is a knob. **Never repeat a knob as a slider on the page**: the page cannot move the real one, so the two disagree and the part is not rebuilt. Point at it by name instead ("Occlusion gap, under Parameters"). A slider on the page is for what you try on the part (another phone, a heavier load), which is also how "won't fit" can ever show.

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
| `await getModel()` | `{ title, bbox, bodies: [{ name, color, material, purchased, bbox, positions, indices }], joints: [{ id, kind, moveBody, refBody, origin, axis, limits }], params: { [NAME]: { value, min, max, label } }, print?: { errors, warnings, findings } }`. Each of `print.findings` is `{ kind, severity: "error"\|"warn", body, other?, value, limit }` (kinds: bed, floating, wall, overhang, fit, hole, open, stability; mm, overhang in degrees). `print` is **optional**. On `cad-build serve` it is the print check of the build on screen and arrives a moment after the model (`onModelUpdate` fires a second time); online it is there once the user has run the print check. While it is missing, say the check is pending, never that the part prints |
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
  <div id="verdict" role="status">…</div>
  <!-- the one big action (class f3d-primary), 1–3 more controls, Reset -->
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
