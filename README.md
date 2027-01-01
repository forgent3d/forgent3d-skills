# forgent3d-skills

**One command gives Claude Code, Cursor, Codex and Gemini CLI a local 3D workbench.**

```bash
npx skills add forgent3d/forgent3d-skills
```

Ask your agent for a part. It opens on `localhost` as a real CAD model with sliders, and often with a page where you can try it: push the cartridge in, turn the pump, seat the bearing.

![A cartridge is pushed into a desk vault and locks, the cam is seen from above as it lets go, a pump's roller gap is dragged from crush risk to likely seal, and the parts are laid out to print](assets/hero.gif)

<sub>Recorded on the local page at normal speed. One wait is cut: the pump's solid takes a few seconds to rebuild.</sub>

No account, no Docker, no Python or CAD install. You need Node.js (tested on 22 and 24) and an agent that can run a command.

## Try one of these

Paste into your agent:

> **A latch you can push.** Design a 3D-printable desk vault for one Nintendo Switch game cartridge, with a push-push latch: push the cartridge in and it locks, push again and it pops out. Use a heart-shaped cam, and let me see the follower arm working through the lid. I want it to be something I am happy to keep on my desk.

> **A pump you can turn.** Design a 3D-printable peristaltic dosing pump for my desk that takes a 6 mm silicone tube. I want to watch the rollers work through a clear top, and to see how much it pumps per turn and whether the rollers seal, leak or crush the tube.

> **A fit you can check.** Design a mount for a 608 skate bearing on an 8 mm rod, with the pocket clearance as a slider. Show the real bearing in it, cut open, and tell me at 0.2 mm and 0.4 mm whether it holds or rattles.

## What you get on the page

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/dosing-pump-dark.png">
  <img alt="A hand-turned dosing pump with its test panel: 2.76 mL per turn, rollers in the seal range" src="assets/dosing-pump-light.png">
</picture>

- **Sliders that rebuild the part.** Move one and the solid is computed again, holes and fillets included. *Save to file* writes the value into the source.
- **Live reload.** Your agent edits the file, the page follows.
- **Pages to try things on.** The agent writes them next to the model. They open on a lit 3/4 view of the built parts and have no network access.
- **Print check.** Thin walls, overhangs and tight fits for a 0.4 mm nozzle, measured on the model.
- **A small fit-test piece.** `coupon` cuts out only the hole you care about, in three sizes, so you print that first.
- **A build guide.** Ask for one and the steps, screws and springs sit in a tab beside the model.
- **Files to print.** STL, 3MF, GLB and OBJ, or every part laid out on the bed in one 3MF. Free, and made on your machine.

Works with OpenSCAD files too: open a `.scad` and its Customizer parameters become sliders. CadQuery 2.8 scripts run as they are.

The vault and the pump are one prompt and one answer each, made in Codex. For the recording we moved the opening camera closer and corrected the guide's colours in dark mode. Both pass the print check and have not been printed yet. The motion is guided, and the pump's figures come from its geometry: springs, friction and sealing still need a bench test.

## Which way up should it print?

![The same desk hook under 10 kg. Printed standing up it splits between layers at 9.4 kg. Printed on its side it gives at 20.8 kg.](assets/fea-orientation-compare.png)

A printed part is weakest between its layers. This hook has one shape and two print directions: standing on its plate, the load pulls the layers of the neck apart at about 9.4 kg; lying on its side, it gives at about 20.8 kg. A stress test that treats the plastic as one solid block scores both the same.

The strength check on Forgent3D online counts layer direction, walls and infill, and compares the ways to print the part. The figures here are a simulation: PLA, 4 walls, 30% infill, a still load, the hook held by its two screws. They use typical material values. The hook has not been printed or load-tested, and drops, repeated loading and weight left on for weeks are not covered.

## On your machine, and online

| On your machine: free, no account | On Forgent3D: with an account |
| --- | --- |
| Exact solids, sliders, live reload | A public link to the model and its pages |
| Pages to try the part, build guides | Exact STEP export |
| Print check, small fit-test piece | Strength check by print direction |
| STL, 3MF, GLB, OBJ, parts laid out to print | |

## Install

| Agent | Command |
| --- | --- |
| Any (skills.sh) | `npx skills add forgent3d/forgent3d-skills` |
| Claude Code | `claude plugin marketplace add forgent3d/forgent3d-skills` then `claude plugin install forgent3d@forgent3d` |
| Codex | `codex plugin marketplace add forgent3d/forgent3d-skills`, or import this repository in the workspace settings |
| Gemini CLI | `gemini extensions install https://github.com/forgent3d/forgent3d-skills` |
| Cursor | search **Forgent3D** in the Cursor Marketplace, or add this repository as a plugin source |

Update with `npx skills update forgent3d`. Any other agent can read `skills/forgent3d/SKILL.md` directly.

## Share it, if you want to

*Publish & Share* on the local page puts the model and its pages in your Forgent3D account and gives you a link. Whoever opens it can try the part, move the sliders and take the print file. That step needs a sign-in, as do exact STEP and the online strength check: your agent shows a link and a code to approve in the browser, or run `npx forgent3d login` yourself. Building, trying, checking and exporting meshes need none.

## Privacy

Building, checking, the local page and mesh export run on your machine. The page answers on the loopback address only. Your model is uploaded when you press *Publish* or ask your agent to run `preview`, and then to your own account. An OpenSCAD `preview` link carries the code inside the link itself and uploads nothing. The sign-in is kept in `~/.config/forgent3d/auth.json`, readable by you only. Sign out and revoke with `npx forgent3d logout`.

## License

This repository, the skill and its prompts, is [MIT](LICENSE).

The tool it runs, [`@forgent3d/cad-build`](https://www.npmjs.com/package/@forgent3d/cad-build), is [FSL-1.1-MIT](https://fsl.software): use it for your own work, paid client work included, and inside your company. What it does not cover is offering it to others as a competing commercial product or service. Each version becomes MIT two years after its release. Bundled third-party components keep their own licenses.
