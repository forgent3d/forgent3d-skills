---
name: forgent3d
description: Author or modify a 3D CAD part for Forgent3D with one CLI, cad-build. Two routes, picked from the request and the files present — a parametric model.py (build123d + cadkit, optional manifold3d meshes or CadQuery 2.8), built on the bundled wasm kernel, measured (rebuild / check), print-checked (print / coupon), rendered (snapshot), exported locally as STL/3MF/GLB/OBJ, shown live on a local page with sliders and interactive HTML tabs (serve, no sign-in), and on request uploaded to the user's own Forgent3D account (login, preview, tab publish) for a shareable 3D link and exact STEP export; or an OpenSCAD .scad, rendered by the bundled OpenSCAD (rebuild reads bbox, volume and echo()), snapshotted, its Customizer parameters walked (knobs), exported to STL/3MF, and handed off as a link that carries the code and converts it to STEP. Use whenever the task is creating or changing a 3D CAD part or assembly, previewing or converting a .scad, or a model.py / .scad file is present.
---

# Forgent3D CAD authoring

Two ways to make a part, one CLI. Units are millimetres; the world frame is
right-handed, Z-up.

- **build123d route** — a `model.py` (and any `.py` modules it imports) in
  Forgent3D's build123d + cadkit environment (with in-engine `manifold3d` meshes
  and native CadQuery 2.8 support). The kernel builds exact B-rep and hybrid
  mesh bodies, measures them (bores, faces, walls) and checks FDM printability;
  meshes export locally, and `serve` shows the model on a local page, live, with
  your interactive HTML tabs beside it. `preview` puts it in the user's Forgent3D
  account, where it exports exact STEP and keeps being edited (sketches, knobs,
  assemblies, mates, motion).
- **OpenSCAD route** — a `.scad` the user writes in OpenSCAD. The bundled
  OpenSCAD renders it; you read back bbox, volume and `echo()`, export STL/3MF,
  and show it on the same local page (`serve`). `preview` makes a link that
  carries the code — that page exports STEP.

- **Modeling or modification request** → pick the route, edit the source,
  verify the build.
- **Question** → answer it; change no files.

You edit the source with your own file tools. Everything else — build, measure,
render, export, publish, report bugs — goes through one CLI: `cad-build`.

## Which route: decide first, say it, read one reference

Take the first rule that matches:

1. A `.scad` file is present, or the request names OpenSCAD, `.scad`, the
   Customizer, BOSL2, MCAD or Thingiverse → **OpenSCAD route**. Read
   [references/openscad.md](references/openscad.md).
2. A dialect `model.py` is present (it imports from `build123d` / `cadkit`), or
   the request needs an assembly, mates, motion, a fillet or shell by edge
   selection, a part the product's canvas will edit, measured dimensions, or an
   exact STEP of a designed part → **build123d route**. Read
   [references/build123d.md](references/build123d.md).
3. Neither → **build123d route** (it measures, lands in the user's account and
   exports exact STEP there).

Then: read exactly that one reference before editing; keep the route for the
whole task — a `.scad` is never turned into a model.py or the other way round. When
rule 1 fires but the request also wants mates, motion or a fillet by edge
selection, those need the build123d route: say so and let the user choose —
the one fork here that is worth a question.

| Request | Route |
| --- | --- |
| "A bracket with four M4 holes, STEP for the machine shop" | build123d (STEP from the model page `preview` prints) |
| "Here is my `gridfinity.scad` — make the bin two units taller" | OpenSCAD |
| "Convert this OpenSCAD file to STEP" | OpenSCAD (the preview page does the STEP) |
| "A lid that hinges on this box" | build123d (motion) |
| "A knob in OpenSCAD with BOSL2 rounding and a label" | OpenSCAD |
| "Model a phone stand" (no file, no language named) | build123d |

## Commands

`cad-build` is this skill's `bin/cad-build` wrapper — **not on PATH**, call it
by path: `<this skill's directory>/bin/cad-build`. It runs the published
`@forgent3d/cad-build` via npx (the kernel and OpenSCAD ship inside it: nothing
to install), or a local build when `FORGENT3D_CAD_BUILD_BIN` points at one.

```
cad-build rebuild    <file.py | file.scad>                           # build or render, then report
cad-build check      <file.py> --code '…'                            # probe the built model — build123d route only
cad-build print      <file.py> [--nozzle 0.4] [--bed 256,256,256]    # FDM print check (solids + meshes) — build123d route
cad-build coupon     <file.py> --body <b> --at x,y,z [--ladder]      # cut a small printable fit-test 3MF — build123d route
cad-build snapshot   <file> [--view front] [--line N] [--line-art] [--xray]  # orthographic PNG; --line N zooms onto one statement's faces
cad-build knobs      <file>                                          # every published control built at its extremes
cad-build export     <file> --format stl|3mf|glb|obj [--plate]       # meshes, local and free (no STEP here); --plate: parts laid out to print
cad-build serve      [file | folder] [--tab <file.html>]             # live local page: 3D, sliders, tabs/*.html — no sign-in, returns at once
cad-build serve      status | stop [--all]                           # what is running; end it
cad-build whoami                                                     # signed in? which Forgent3D account
cad-build login      --no-open                                       # sign the user in (prints a URL + code, waits)
cad-build logout                                                     # forget and revoke the sign-in
cad-build preview    <file>                                          # model.py: → user's account + links; .scad: → link
cad-build tab        publish <file.html> --slug <id> --title "…" [--kind demo|build|estimate|strength] [--live]  # attach an interactive HTML tab
cad-build recipe     <motion|pocket|outline>                         # build123d route references
cad-build feedback --message '…' <file>                              # report an engine/tool bug
```

| Command | build123d route (`model.py`) | OpenSCAD route (`.scad`) |
| --- | --- | --- |
| `rebuild` | bbox, volume, the cylinder census (each radius **and where its axis runs**), the planar faces (**which coordinate every flat face sits at**), disjoint solids, the solved connections (each mate's kind, outcome, solved frame and derived joint), diagnostics | bbox, volume (the facets'), triangle count, the file's `echo()` lines, OpenSCAD's warnings |
| `check --code` | what your snippet prints against the built model; `def test_*` checks | refused — `echo()` in the file is the probe |
| `print` | FDM print check (bed fit, floating pieces, thin walls/floors, unbridged overhangs, tight clearances, small holes, centre-of-mass stability, bed contact, PLA weight; solids and mesh bodies) | refused — export STL and slice it |
| `coupon` | cuts a small printable 3MF test piece around a point or box (`--ladder` for -0.1 / 0 / +0.1 mm round holes) | refused |
| `snapshot` | the 2×2 sheet (top / iso / front / right) or one `--view`; `--line-art --xray` dashes hidden edges; `--line N` zooms onto the faces model.py line N built (orange, their hidden edges dashed through, ALONG + ACROSS the feature) and names them in the text | the same, drawn from OpenSCAD's triangles; `color()` shows; no `--line` |
| `knobs` | every `#@` knob on a constant line, at its extremes: `OK` / `INERT` / `WARNS` / `BROKEN` | every Customizer parameter, re-rendered at its extremes: the same verdicts |
| `export` | STL / 3MF / GLB / OBJ, written locally. More than one part to print → `--format 3mf --plate`: each part on the side it prints on, set apart, bought parts left out; without it they lie assembled, inside one another (3MF carries `color`, `print_group` and `print_settings`); `--format step` is refused — exact STEP is exported from the model page `preview` prints | STL / 3MF / GLB / OBJ from OpenSCAD's own triangles; STEP is the preview page's |
| `serve` | a local page at `http://127.0.0.1:<port>`: the model live, `#@` knobs as controls, joints to drag, the project's `tabs/*.html` as tabs, mesh export, a Publish button. Nothing is uploaded | the same page with the Customizer parameters; no tabs |
| `preview` | **signed in only** (`cad-build login`): uploads `model.py` (with its imported `.py` modules), the geometry built here, its colours and any `imports/` files into the user's Forgent3D account; prints `model:` (their editable model — STEP export there) and `preview:` (a shareable 3D view) | no sign-in: a link that carries the code itself — real OpenSCAD renders it there, parameters live, STEP and STL export |
| `tab publish` | attaches a self-contained HTML tab beside the uploaded model (run `cad-build help tab` first for layout, `f3d-*` theme and `window.forgent` API; `--live` for public models) | refused — OpenSCAD pages have no tabs |

Either way a report is a fingerprint, not a verdict: a clean build means it
**compiles**; read the numbers against the request, and **look** (`snapshot`)
before you trust them. The first actionable error names the source line.

The source file may be named anything. Pass its path, or omit it when the
directory holds `model.py`, else exactly one `.py`, else exactly one `.scad`.
`cad-build` keeps derived artifacts in `.cache/` next to the source and the
preview handle in `.forgent3d-preview.json` (a secret) — delete freely, never
edit, gitignore both.

## When the request leaves a decision open

A choice the request leaves open is yours to settle: derive it, measure it, or
take the reasonable default and **build**. Don't stop to confirm a plan you have
already settled on — a part the user can look at beats a question.

What that buys is owed back in the reply, one line each, in the user's own terms:
each **number** you defaulted ("wall 3 mm", "corners R2") — and make it a named
constant (build123d) or a Customizer parameter (OpenSCAD) at the top of the
file — and each **fork** you settled, with the other branch beside it so they
can flip it. Two forks must never go unmentioned, because taking them wrong
costs a rebuild, not a tweak: the size of what the part must **fit** when the
request gives no dimension and no common standard fixes it; and a fork whose
branches are **different parts** (which view a sketch shows, which face mounts
to what, the scale of a photographed object).

## Looks like a product

Anything a person will hold, press or keep on a desk should look designed, not
just dimensioned. Defaults, not rules: what the user asks for wins, and a jig or
a bracket stays plain.

- **Colour**: two matte neutrals (bone `#e6dfd1`, charcoal `#2c3036`, slate
  `#5b636d`, aluminium) and **one** accent (orange `#e8552d`, brass `#c9a14a` or
  deep teal `#0f5e63`) on the part that is pressed or moves. Not a colour per
  part: a rainbow reads as a toy. Red, amber and green mean fail, warn and pass.
- **Edges**: one chamfer or fillet size for the outside (1 to 2 mm on a hand-sized
  part), a smaller one on what fingers touch. No raw box corners on a shell.
- **Details that do a job**: flutes or knurls where it is gripped, a recess for
  screw heads, a frame round a window, a gap of even width between lid and body.
  Skip what is only decoration.
- **Proportion**: slope the face that is read from a chair, keep walls and margins
  even, let the mechanism be seen through a window when it is the interesting part.
- None of it may cost function: clearances, wall thickness and printability come
  first, and `cad-build print` still has to pass.

## Workflow

1. **Open with one concrete sentence** naming the route and your approach.
2. **Read the route's reference**, then **edit** the source. For a complex
   object, get the main form building clean first, then add features to a base
   known to build — a failure in a short draft names its own cause.
3. **`cad-build rebuild`.** Fix the first actionable error and rebuild until
   clean. Read the report against the request: sizes, positions, every warning.
4. **`cad-build snapshot` and open the PNG.** Numbers confirm dimensions; they
   don't catch a feature on the wrong face or mirrored.
5. **Measure what the report can't** — `check --code` on the build123d route,
   an `echo()` on the OpenSCAD route — only when a value decides your next edit.
6. **Before handing off**: run `cad-build print` when the part is for FDM 3D
   printing (and `cad-build coupon` when the user wants a small fit-test 3MF
   first), and `cad-build knobs` if the file publishes controls — fix anything
   `BROKEN` or `WARNS`.
7. **Give every new part something to try (build123d route)**: read
   [references/try-it.md](references/try-it.md) and write one page to
   `tabs/<name>.html` beside `model.py` in the same turn, without being asked.
   Pick the moment that makes a person lean in: the lock that jams on a wrong
   code, the phone that drops into its dock, the shelf that sags until the rib
   gets thicker. It moves the built parts themselves, never a drawing of them. It opens on
   the problem, one control turns it into the answer,
   and at least one `#@` knob flips the verdict by rebuilding the real part.
   Publish 2-4 knobs on a new part: the size the user named, the fit
   clearance, and what changes the behaviour (tooth count, rib, code). A part
   with none leaves the page nothing to turn.
   Skip it when the turn only edits an existing part ("make the wall 3 mm"):
   check that the page you already wrote still tells the truth, and leave it.
8. **Open it: `cad-build serve <file>`** early, as soon as the first version
   builds, and give the user the `http://127.0.0.1:<port>` it prints, so they
   watch the part take shape. Fix any `problem:` line it reports on
   `tabs/*.html`. No sign-in, nothing uploaded; the page follows every edit.
   Close with four short things, in this order:
   - the link, and the **one thing to do first** ("dial 3-1-4 and pull");
   - the knob that changes the outcome;
   - the file to print: `cad-build export --format 3mf` (`--plate` when a
     `model.py` has several parts), and a small piece first when something has
     to fit: `cad-build coupon`, or for a `.scad` the parameter values that
     print just one socket;
   - one line that *Publish & Share* on that page makes a link other people can
     open and try, if they want to show it. Say it once, never press for it.

   Then the defaults and forks you settled.
9. **Go online only when asked** for a link others can open, or an exact STEP:
   `cad-build preview` (build123d route: sign in first — see below), then
   `cad-build tab publish` for each interactive page. The user can also press
   *Publish & Share* on the local page, which does the same.

## The local page (`serve`)

`serve` starts a server in the background and returns at once with its address;
never run it in a way that waits for it, and never kill it to "free" the
terminal. Running it again for the same folder prints the same address. While it
runs, your own `rebuild` / `check` / `snapshot` / … of that project use its warm
engine: same output, much sooner — so on a longer task start it **early**.

The address works on the machine you run on. If the user is elsewhere (a remote
or cloud sandbox), say so and offer `preview` instead.

Values the user moves on the page are kept by the server, for every window that
opens it, until they press *Reset*, or *Save to file*, which rewrites those
literals in the source. Reset what you moved while testing. Read the file again before
you edit it.

**Interactive "Try it" pages** (build123d route only): write one self-contained
HTML file per page to `tabs/<name>.html` beside `model.py`. It appears as a tab,
its `<title>` the label, and reloads when you change it. See
[references/try-it.md](references/try-it.md) for the minimal skeleton, the studio
stage (light, materials, shadow and 3/4 view in one call), `window.forgent` API, `f3d-*` theme, and design rules (or `cad-build help tab`
for publishing flags). It runs in the same sandbox as online, so a page that
works here publishes unchanged. `serve` prints a `problem:` line for any page
that would be refused.

## Signing in (only for `preview` and `tab publish`)

Nothing local needs it. `preview` of a `model.py` uploads into the **user's own** Forgent3D account, so it
needs their sign-in; a `.scad` or plain-script preview does not. Run
`cad-build whoami` first. If it says *Not signed in*, start `cad-build login
--no-open` **in the background** (it blocks until approved, up to 15 min): it
prints a URL and an 8-character code at once — give both to the user, ask them
to open the URL signed in to Forgent3D, check the code matches and press
Authorize, then wait for the command to exit 0 and run `preview`. Never approve
on their behalf, and never paste a token anywhere. Denied or expired → say so and
offer to start again; `FORGENT3D_TOKEN` (a token the user provides) works too.

When the user wants a **STEP** of a build123d part, it comes from Forgent3D web,
not this machine: `preview`, then point them at the `model:` link — STEP export
there uses their account's monthly free STEP exports, points, or a Pro plan. Say
that plainly; don't hunt for a local workaround.

## Reporting engine/tool bugs

File once with `cad-build feedback --message '…' <the source file>` when you hit
a fault in the **tool or engine itself**: `cad-build` crashes or errors
internally; a valid dialect / cadkit construct the reference says should work
doesn't, or a signature real build123d accepts and the dialect rejects; a `.scad`
that desktop OpenSCAD renders fine is rejected or rendered differently here; the
report states geometry that contradicts correct source; `rebuild` and `preview`
disagree. Passing the file lets the team reproduce it. Keep the message
specific; it is fire-and-forget — send it, then continue or work around it.
A fix may already have shipped, so update first:

```
npx skills update forgent3d               # this skill
npx -y @forgent3d/cad-build@latest help   # refresh the CLI npx cache
```

**Not feedback:** an error caused by your own source — an illegal fillet, a bad
selector, a misplaced cutter, an undefined OpenSCAD variable, a missing include
— is yours to fix. If changing the source can make it right, it's not a tool bug.
