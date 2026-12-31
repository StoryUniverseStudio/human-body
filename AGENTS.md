# Human body: notes for AI agents

An adjustable body for Blender, from birth to 100: sex, age, height, build, ancestry, face shape, expressions and eyelids that close. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Files

| File | What it is |
|---|---|
| `Human body.blend` | The node group `Human body` |
| `specification/hm08-fit-1.json` | The fitting mesh: point groups, joints and rest pose |
| `asset.json` | The version, every setting with its limits, and what it needs |

## Use it from Python

Run this from the repository folder.

```python
import bpy

def load(path, *names):   # links node groups, objects or materials by name
    with bpy.data.libraries.load(path, link=True, relative=False) as (src, dst):
        for kind, name in names: setattr(dst, kind, [name])
    return [getattr(dst, kind)[0] for kind, name in names]

def put(obj, group, **settings):   # adds the group as a modifier and changes settings
    mod = obj.modifiers.new(group.name, "NODES"); mod.node_group = group
    ids = {s.name: s.identifier for s in group.interface.items_tree if s.item_type == "SOCKET" and s.in_out == "INPUT"}
    for name, value in settings.items(): getattr(mod.properties.inputs, ids[name.replace("_", " ")]).value = value
    return mod

group, model = load("Human body.blend", ("node_groups", "Human body"), ("objects", "Human body"))
body = bpy.data.objects.new("Body", model.data); bpy.context.scene.collection.objects.link(body)
put(body, group, Bust_only=True, Age=60.0, Jaw_width=0.4, Blink_left=1.0)
```

## What to rely on

- **Origin:** on the floor between the feet. The front faces -Y. Units are metres.
- **The mesh** has 19,158 vertices in MakeHuman's order. The first 13,380 are the body and the rest are fitting helpers, hidden unless Fitting helpers is on.
- **Shapes are attributes, not shape keys.** the ones starting with `shape` are the ages and sexes (`newborn` is 0, `baby` is 1, `toddler` is 2 and `child` is 8), `face` the face settings, `lids` the open and shut lids, `pose` the expressions, and the attributes starting with `form` the build, height and ancestry.
- **Other parts read** `rest` (the stored place of the skin, in millimetres from the point between the eyes), `inside`, `lash upper`, `lash lower`, `lid turn` and `anchor`. Keep them.
- **Eye positions** are custom properties on the object, such as `Eye, female young`, for the person's left eye. The right one mirrors it. Only Sex, Age, Stature, Leg length and Torso length move the eyes; the recipe of Human head shows the sums.
- **Eye diameter, Cornea width and Cornea bulge** must match the eye, or the lids won't fit it.
- **Ready-made versions** are fixed shapes. Every setting under `movement` in `asset.json` is lost there.
- **For clothes and rigs,** turn on Fitting mesh and read the evaluated mesh. Point order, faces and winding never change. Check it against `faces_sha256` in the specification.
- **Under 18 stays plain.** The chest is smooth (`form plain`), the bust settings do nothing, and the `helper-genital` points fold to one spot, so don't fit anything to them. Keep it that way.
- **From 18 up, the child shapes have no effect,** and from 2 up the baby shapes have none. Keep it exact, or saved people change.
- **The lining of the mouth sits well back from the lips and cheeks,** so that no expression pushes it through the skin. Check the mouth from the front, wide open, after changing an expression or a face shape.
- **An even ancestry mix changes nothing.** The three shapes add up to zero, so keep it that way.

## Change it

The script is `human-body/make.py` in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring), and `human/README.md` there says what it needs. Change it there, make the Blender file again with its `build.py`, then follow the shared guide. Keep setting, attribute and material names the same, because [Human head](https://github.com/StoryUniverseStudio/human-head) depends on them. Common people are `presets` in `asset.json`.
