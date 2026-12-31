# Weathering

Two live Blender effects that add grime where parts touch. They follow the parts, so moving a strap moves its dirt.

![Grime and stains around an iron strap on an oak board](images/preview.jpg)

## What's inside

Both are Geometry Nodes groups in `Weathering.blend`. Add a Geometry Nodes modifier to your object and choose one.

**Contact grime**, for the surface that gets dirty:

| Setting | What it does |
|---|---|
| Ironwork | The collection of parts that touch this one |
| Up from | An object whose Z axis is "up", so stains run down from the parts |
| Grime reach, Stain length | How far the dirt spreads, in metres |
| Seed | Use a different number for each object |
| Edge dirt | Dirt along the two long edges, for boards. Set it to 0 on anything that isn't a board, or a bent shape can get dirty all over |

It writes three point attributes, from 0 to 1: `grime`, `stain` and `rustrun`.

**Nail rust**, for iron with nails or rivets in it:

| Setting | What it does |
|---|---|
| Nails | The collection that holds the nails |
| Reach | How far the rust spreads, in metres |

It writes `grime`.

## Good to know

- These effects only say **where** the dirt is. The material decides how it looks, so it must read those attributes. [wood-oak](https://github.com/StoryUniverseStudio/wood-oak) and [forged-iron](https://github.com/StoryUniverseStudio/forged-iron) do.
- They work on each point of the mesh, so they need a finely divided surface.
- On something that opens, keep the moving parts in a separate collection. Otherwise the stains will jump when it moves.

## Textures

None are included. The pictures use [wood-oak](https://github.com/StoryUniverseStudio/wood-oak) and [forged-iron](https://github.com/StoryUniverseStudio/forged-iron), which credit the original textures.

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and other details are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** wrote the Blender Python scripts that generate the models and materials, chose the textures, rendered the previews and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.
- **What isn't from this process:** the texture images, which are ambientCG's work, as credited above.

## Versions

- **1.1.2:** `asset.json` now lists every material and its settings. The materials are the same
- **1.1.1:** adds tags and a thumbnail to asset.json. The Blender files are the same
- **1.1.0:** adds the Edge dirt setting. At its default of 1, nothing changes
- **1.0.2:** adds asset.json, which lists the version and what this needs
- **1.0.1:** added notes for AI agents
- **1.0.0:** first version

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).
