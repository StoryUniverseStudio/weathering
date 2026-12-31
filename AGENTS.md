# Weathering: notes for AI agents

Two geometry nodes groups that mark where dirt gathers. They hold no model and no material. `README.md` explains the settings to people. This file covers what you need to use or change them.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Files

`Weathering.blend` holds the node groups `Contact grime` and `Nail rust`. There is no build script, so the `.blend` is the master.

`asset.json` holds: The version. It needs no other repositories. [Format](https://github.com/StoryUniverseStudio/asset-format)

## Use it from Python

```python
import bpy

with bpy.data.libraries.load("Weathering.blend", link=False) as (src, dst):
    dst.node_groups = ["Contact grime", "Nail rust"]
group = dst.node_groups[0]
bpy.ops.mesh.primitive_grid_add(x_subdivisions=200, y_subdivisions=200, size=0.3)
board = bpy.context.object
iron = bpy.data.collections.new("Ironwork")
bpy.context.scene.collection.children.link(iron)
mod = board.modifiers.new("Contact grime", "NODES")
mod.node_group = group
ids = {s.name: s.identifier for s in group.interface.items_tree
       if s.item_type == "SOCKET" and s.in_out == "INPUT"}
for name, value in {"Ironwork": iron, "Up from": board, "Seed": 3.0}.items():
    getattr(mod.properties.inputs, ids[name]).value = value
```

## What to rely on

- **Edge dirt is for boards.** It finds the long edges from the object's size along its own Y axis, so set it to 0 on handles and other shapes.
- **Contact grime** writes `grime`, `stain` and `rustrun`. **Nail rust** writes `grime`. All are point attributes from 0 to 1, and a material has to read them.
- **Put it last,** or at least after anything that changes the shape, because it writes to points.
- **It needs a finely divided surface.** On a mesh with few points, the dirt turns into large blotchy triangles, so turn it off there.
- **Collections:** put moving parts in their own collection, or their stains will jump when they move.

## Change it

Edit the node groups in `Weathering.blend`, then render them on wood-oak and forged-iron to check. Keep the group, setting and attribute names the same, because materials and other scenes depend on them.
