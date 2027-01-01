# Interactive "Try it" pages (`tabs/<name>.html`)

On the **build123d route**, any self-contained HTML file written to `tabs/<name>.html` beside `model.py` appears automatically as a live tab next to the 3D model on `cad-build serve` (and publishes unchanged via `cad-build tab publish` or the page's *Publish & Share* button).

The part should prove itself in the first ten seconds, in the user's hands.

## The shape of a page people show each other

1. **Open on the problem.** The page loads in a state that already tells the story: two rings green and one orange, a bearing rattling in its pocket, a shelf bent under 10 kg. No intro, no title card, no spinning model.
2. **One big action.** A primary button or a drag on the part itself: *Pull the core*, *Drop the phone in*, *Add 5 kg*. It answers within a second.
3. **A verdict in big words.** A filled banner in red, orange or green: "Jammed", "Fits", "Too weak for 10 kg", with one line of numbers under it.
4. **A knob that flips it.** Name the parameter to move ("Rib thickness, under *Parameters*": a button at the top of the local page, closed until pressed). It rebuilds the real part and the verdict changes. This is what separates it from an animation, so make sure at least one knob crosses the line.
5. **The way out.** The user can print it: the 3MF is in *Export* (*Parts laid out to print* when there are several), and a fit has its `cad-build coupon` piece.

## It should look like a product

The first frame decides whether anyone touches it. Aim for the photograph on the box, not the drawing in the manual.

- **Use the studio**: `forgent.createStudioStage()` gives the light, real materials, a soft shadow on the floor and a 3/4 view from about 30° up. Do not set up lights, a renderer or a render loop by hand.
- **Open on the 3/4 view.** Straight down, side-on and cut open are what a button flies to (`stage.view({ from: "top", on: "latch" })`), then *Reset* flies back. If the story is inside, open with the lid `"clear"`, `"smoked"` or lifted rather than from the top.
- **Finish by what a part is**: the shell `matte`, what fingers touch `satin`, pins and springs `steel` or `brass`, windows `clear` or `smoked`. Two neutrals and one accent, the accent on the part that moves or is pressed (see *Looks like a product* in SKILL.md).
- **Status colours belong to the verdict.** Red, orange and green are for the banner and the spot that jams, not for telling parts apart.
- **The product owns the picture**: one compact panel, a few words, no second card over the model.

Which story:

- **Mechanism**: let them operate it, wrong and right. Offer a *See inside* toggle that shows why.
- **Fit**: the real object at its real size, dropping in, cut open, with a close-up of the gap in mm.
- **Load / print**: weight goes on, the part bends and colours, the print findings sit beside it.
- **Assembly**: build order step by step, only when the order matters.

## Evidence before pixels

1. **Show the built parts, in 3D.** A mechanism, fit or load page moves the
   bodies from `loadThreeBodies()`: hide the cover, clip with a plane, fly
   to a close-up from above if the action is flat. Never redraw the part in SVG or on a 2D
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
  - With a 3D view: `#stage` fills the viewport edge to edge; one `.f3d-panel.f3d-side` floats on the right (include a Reset button); the studio frames the model in the area left free. Include the `@media (max-width: 640px)` rule below so phone layouts stack instead of covering the 3D view.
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
| `createStudioStage(el, { finishes, view, exposure })` | The 3D view, lit and framed: see below |
| `THREE`, `OrbitControls` | Bundled three.js; world is mm, Z-up |
| `await loadThreeBodies()` | `{ [bodyName]: THREE.Group }` — built model meshes in assembled pose |
| `await getModel()` | `{ title, bbox, bodies: [{ name, color, material, purchased, bbox, positions, indices }], joints: [{ id, kind, moveBody, refBody, origin, axis, limits }], params: { [NAME]: { value, min, max, label } }, print?: { errors, warnings, findings } }`. Each of `print.findings` is `{ kind, severity: "error"\|"warn", body, other?, value, limit }` (kinds: bed, floating, wall, overhang, fit, hole, open, stability; mm, overhang in degrees). `print` is **optional**. On `cad-build serve` it is the print check of the build on screen and arrives a moment after the model (`onModelUpdate` fires a second time); online it is there once the user has run the print check. While it is missing, say the check is pending, never that the part prints |
| `params` holds **numbers only** | a switch or dropdown knob is not in it: read what it did from the built mesh (`bodies`) |
| `onModelUpdate(cb)` | Fires when the user changes a `#@` knob or `model.py` rebuilds — re-fetch bodies/model |
| `themeColor(name)` / `onThemeChange(cb)` | Read `"#rrggbb"` theme colors for Three.js materials/grids and react to theme switches |
| `savedState` / `saveState(v)` | Persist user choices across reload/tab switches (JSON <= 8 KiB) |
| `reportError(msg)` | Surface an error (uncaught errors report automatically) |

## The studio stage

`const stage = forgent.createStudioStage("#stage", { finishes: { shell: "matte", lid: "smoked" } })`. It loads the bodies, and follows rebuilds, resizes and the theme by itself.

| Member | What it does |
| --- | --- |
| `onModel(cb)` | `cb(bodies, model)` now and after every rebuild. The bodies are **new groups** each time: read sizes and pose them here, never keep an old one |
| `onFrame(cb)` | `cb(seconds, dt)` before each frame: animate here, no loop of your own |
| `bodies`, `model` | The parts by name, and `getModel()`'s answer. Empty until `await stage.ready` |
| `view(v, { seconds })` | Fly to `"hero"`, `"front"`, `"right"`, `"back"`, `"left"`, `"top"`, or `{ from, azimuth, elevation, on, zoom }`. Degrees: 0 is the front, 90 the right side. `on`: a body's name, an object or several, for a close-up |
| `finish(part, f)` | `"matte"`, `"satin"`, `"rubber"`, `"steel"`, `"aluminum"`, `"brass"`, `"clear"`, `"frosted"`, `"smoked"`, or `{ finish: "satin", color: "#e8552d" }` with any three.js material value. Plastics keep the body's own colour; a body not named follows its `material=` in `model.py` |
| `add(object, f)` | Your own mesh (a phone, a cartridge) on the stage with its shadow; stays through rebuilds |
| `scene`, `camera`, `controls`, `renderer`, `root`, `dispose()` | three.js, when you need it. Cutaway: `clippingPlanes` on a part's material, clipping is on |

A group's origin is the **world origin**, not the part's middle. To turn a part about its own axis, put it in a pivot at `getModel().joints[i].origin` (or the middle of its `bbox`), as the skeleton does.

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
  <button id="go" class="f3d-primary">Turn it</button>
  <button id="inside">See inside</button>
  <button id="reset">Reset</button>
</aside>
<script>
  const F = window.forgent, T = F.THREE;
  const stage = F.createStudioStage("#stage", { finishes: { shell: "matte", dial: "satin", lid: "smoked" } });
  let turn = 0, goal = 0, dial = null;

  stage.onModel((bodies, model) => {
    // the dial turns about its own middle
    const box = model.bodies.find((b) => b.name === "dial").bbox;
    const middle = new T.Vector3(...box.min).add(new T.Vector3(...box.max)).multiplyScalar(0.5);
    dial = new T.Group();
    dial.position.copy(middle);
    bodies.dial.position.copy(middle).negate();
    stage.root.add(dial);
    dial.add(bodies.dial);
    // read what decides the verdict off `model` here: a moved knob comes through this same function
  });
  stage.onFrame((seconds, dt) => {
    turn += (goal - turn) * Math.min(1, dt * 6);
    if (dial) dial.rotation.z = turn;
  });

  const on = (id, act) => document.getElementById(id).addEventListener("click", act);
  on("go", () => { goal += Math.PI / 2; });
  on("inside", () => stage.view({ azimuth: -25, elevation: 50, on: "dial" }));
  on("reset", () => { goal = 0; stage.view("hero"); });
</script>
</body>
</html>
```
