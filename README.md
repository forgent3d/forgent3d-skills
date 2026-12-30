# forgent3d-skills

Official Forgent3D plugin and [agent skill](https://skills.sh) for parametric 3D CAD authoring and OpenSCAD rendering across **Claude Code**, **Cursor**, **OpenAI Codex**, **Gemini CLI**, **Antigravity**, and other `SKILL.md`-compatible coding agents.

## What it does

- **[forgent3d](skills/forgent3d/)** — author, measure, inspect, and export 3D CAD parts with one CLI (`@forgent3d/cad-build`, bundled Pyodide + OCCT + OpenSCAD wasm — no Python, OpenSCAD, or OCCT install required).
  - **build123d route (`model.py`)**: exact B-rep & hybrid mesh (`manifold3d` / `import_mesh`) build & dimension report (`rebuild`), assertion probes (`check`), FDM printability checks (`print`) & fit-test pieces (`coupon`), orthographic & feature-zoom PNG renders (`snapshot`), parametric range checks (`knobs`), free local mesh export (`STL` / `3MF` / `GLB` / `OBJ`), and OAuth-authenticated upload (`login` + `preview`, plus interactive HTML tabs via `tab publish`) into your own Forgent3D account for interactive 3D preview, browser editing, and exact STEP export. Also runs CadQuery 2.8 natively.
  - **OpenSCAD route (`.scad`)**: native OpenSCAD wasm rendering (`rebuild`), Customizer range checks (`knobs`), orthographic snapshots, local `STL` / `3MF` / `GLB` / `OBJ` export, and zero-upload `/scad#code=...` links for live Customizer sliders and exact B-rep STEP conversion.

## Install

### Universal (`skills.sh` — Claude Code, Cursor, Codex, Gemini CLI, Windsurf, Copilot, …)

```bash
npx skills add forgent3d/forgent3d-skills
```

### Claude Code (Plugin Marketplace)

```bash
claude plugin marketplace add forgent3d/forgent3d-skills
claude plugin install forgent3d@forgent3d
```

### Cursor

Install from the **Cursor Marketplace** (search **Forgent3D**), or add this repository (`https://github.com/forgent3d/forgent3d-skills`) as a plugin source in Cursor settings.

### OpenAI Codex

```bash
codex plugin marketplace add forgent3d/forgent3d-skills
```

Or import `https://github.com/forgent3d/forgent3d-skills` (path `.agents/plugins/marketplace.json`) in Codex workspace settings.

### Gemini CLI

```bash
gemini extensions install https://github.com/forgent3d/forgent3d-skills
```

## Sign in (for `model.py` cloud preview & STEP export)

When your agent runs `preview` on a `model.py` for the first time, it automatically starts OAuth login and gives you a link + 8-character code to approve in your browser. You can also sign in ahead of time from any terminal:

```bash
npx forgent3d login
```

Credentials are stored locally at `~/.config/forgent3d/auth.json` (`0600`) and shared across agents. Sign out and revoke anytime with `npx forgent3d logout`.

## Update

```bash
npx skills list              # what's installed, and where
npx skills update forgent3d
```

Or point any agent directly at `skills/forgent3d/SKILL.md` and run its CLI via `node skills/forgent3d/bin/cad-build <cmd>`.

## Privacy & Network Behavior

- **Local by default**: `rebuild`, `check`, `knobs`, `print`, `coupon`, `snapshot`, and `export` (`stl` / `3mf` / `glb` / `obj`) run 100% locally in WebAssembly — no source code or geometry leaves your machine.
- **Zero-upload `.scad` links**: `preview` on a `.scad` (or standalone script) encodes the source in the URL fragment (`#code=...`); nothing is uploaded to Forgent3D servers.
- **Explicit OAuth for cloud sync**: `preview` and `tab publish` on a `model.py` require signing in via OAuth 2.0 Device Flow (`cad-build login`) and upload exclusively to your own Forgent3D account. Tokens are stored locally (`~/.config/forgent3d/auth.json`, mode `0600`) and can be revoked anytime with `cad-build logout`.

## License

- This skill and plugin manifest repository is licensed under the [MIT License](LICENSE).
- The runtime CLI package it launches ([`@forgent3d/cad-build`](https://www.npmjs.com/package/@forgent3d/cad-build)) is licensed under FSL-1.1-MIT (with third-party notices for OpenSCAD, OCCT, Manifold, and Pyodide included in the package).
