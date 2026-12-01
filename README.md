# Teardown for Codex

Ask Codex how a machine works and explore it as an offline 3D simulator. Cut away a cylinder wall, watch the valves lift, and read gauges driven by the same model that moves the parts. Leave the controls idle and the simulator gives a guided tour. The same tour can be recorded at 60 fps with a synchronized score.

![Mellis HB-7 robotic bee simulator](docs/bee.gif)

| Telson SC-8 robotic scorpion | Pelagos OC-8 robotic octopus |
|---|---|
| ![Telson SC-8 robotic scorpion](docs/scorpion.gif) | ![Pelagos OC-8 robotic octopus](docs/octopus.gif) |

## Install

In Codex, paste this prompt with the GitHub URL of the copy you want to install.

> Use $skill-installer to install teardown from <REPOSITORY_URL>. The skill is at path `.` and its install name is `teardown`.

Start a new Codex session after installation and invoke `$teardown`.

Use Node.js 20 or newer. Run `npm ci` in the installed skill directory to build offline pages. For stills and video, run `npm run setup` there instead to install both dependencies and Chromium. Install FFmpeg with ffprobe for encoding and review, and Python 3 for the score.

## Use

Ask Codex in plain language or invoke the skill directly:

> Use $teardown to build me a simulator of a 4-stroke motorcycle engine I can take apart.

> How does a mechanical watch keep time? Show me as a simulator.

> Make a teardown of a hydraulic excavator arm and record a 20-second video of it.

To try the kit from a checkout, run `npm ci`, build an example, then open its HTML file in `teardown-out/dist/`:

```
node sims/build.mjs v8-live          # teardown-out/dist/v8-live.html
node sims/build.mjs cessna-live
node sims/build.mjs strandbeest-live
```

## What is inside

| | |
|---|---|
| `SKILL.md` | Modeling workflow, visual design rules, and frame-by-frame review for Codex. |
| `sims/kit/` | Runtime, stage, shader warm-up. |
| `sims/v8-*`, `sims/cessna-*`, `sims/strandbeest-*` | 3 complete machines. `-shared` is the machine, `-live` the page you drive, `-film` the recorded tour. |
| `sims/build.mjs` | Bundles a machine into one HTML file, three.js and fonts inlined. |
| `sims/capture.mjs` | Renders the film frame by frame to a 60 fps mp4, or to review sheets of stills. |
| `sfx/`, `run_sfx.py` | Procedural sound on the film's timeline, mastered to −14 LUFS. |

## Credits

Ported from [elvarofficial/teardown at a91262a](https://github.com/elvarofficial/teardown/tree/a91262ac1109051e014662d42ecb0b7bc1f113b1). The three example machines, rendered previews, kit, and authoring workflow come from that project. The original copyright notices are included in [LICENSE](LICENSE).

The runtime, frame capture, sound engine, and review rules build on [whaleyxbt/claude-motion](https://github.com/whaleyxbt/claude-motion). The recorded Freesound samples are CC0 and were prepared by [Barty-Bart/motion-graphics](https://github.com/Barty-Bart/motion-graphics). See the [sample credits](sfx/samples/SOURCES.md).
