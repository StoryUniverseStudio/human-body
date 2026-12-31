# Human body

An adjustable body for Blender, from birth to 100: sex, age, height, build, ancestry, face shape, expressions and eyelids that close.

![Three adjusted heads in plain grey, from the front, at an angle and from the side](images/preview.jpg)

- **From birth to 100,** female, male or anything between
- **Body settings:** height, body fat, muscle, ancestry, and the size of each part of the body
- **75 face settings** for the skull, brows, eyes, nose, cheeks, mouth, jaw and ears
- **Expressions:** eyelids that really close, a smile, a frown, worry, raised brows and a jaw that opens
- **Speech:** five lip shapes that mix to make any sound
- **MakeHuman's vertex order is kept,** with a plain [fitting mesh](#fitting-mesh) for clothes and rigs
- **CC0:** free for anything, with no credit needed

## How to use it

Append the **Human body** object from `Human body.blend`, then change the settings in its Geometry Nodes modifier. For a finished head with eyes, skin and hair, use [Human head](https://github.com/StoryUniverseStudio/human-head) instead.

Made and tested in Blender 5.3 with Cycles. Older versions haven't been tested. It's one part of [Human head](https://github.com/StoryUniverseStudio/human-head), which puts them all together.

It's a plain, unclothed body, like a shop dummy. Under 18 the chest is smooth and there's no anatomical detail. The face has had the most work. Below the neck there's no added skin detail.

## Settings

| Setting | What it does | Range |
|---|---|---|
| Sex | 0 is female, 1 is male, by average proportions | 0 to 1 |
| Age | In years. 0.5 is six months | 0 to 100 |
| Eye spacing | Added to the distance between the eyes | -6.8 to 9.2 mm |
| Blink left | On the person's own left | 0 to 1 |
| Blink right |  | 0 to 1 |
| Smile left |  | 0 to 1 |
| Smile right |  | 0 to 1 |
| Lips apart |  | 0 to 1 |
| Jaw open |  | 0 to 1 |
| Brow up left | Raises the whole brow | 0 to 1 |
| Brow up right |  | 0 to 1 |
| Frown | Lowers the brows and draws them together | 0 to 1 |
| Worry | Raises the inner ends of the brows | 0 to 1 |
| Look left | Where the eyes point, so that the lids ride over the cornea. Towards the person's own left | -0.70 to 0.70 radians |
| Look up |  | -0.60 to 0.60 radians |
| Eye diameter | A child's eye is smaller. [Human head](https://github.com/StoryUniverseStudio/human-head) works it out | 14 to 28 mm |
| Cornea width |  | 9 to 14 mm |
| Cornea bulge |  | 0.5 to 2 mm |
| Lid gap | Room for the tear film | 0 to 1 mm |
| Lid thickness |  | 0 to 3 mm |
| Smoothness | 0 keeps the original vertices. At most 2 at Standard and 0 at Background | 0 to 5 |
| Detail | Hero for close-ups, Standard for a few metres away, Background for filling a scene | Hero, Standard, Background |
| Bust only | Leaves out everything below the shoulders, for close-ups |  |
| Fitting helpers | Keeps MakeHuman's hidden helper shapes, for fitting clothes |  |
| Fitting mesh | Gives only the [fitting mesh](#fitting-mesh) | |
| Stature | Short to tall. 0 is the average for the sex. The head grows less than the body | -1 to 1 |
| Body fat | Lean to heavy | -1 to 1 |
| Muscle | Slight to strong | -1 to 1 |
| Proportions | Uneven to classical | -1 to 1 |
| African | Its share of the ancestry, against the other two. All three start even | 0 to 1 |
| Asian |  | 0 to 1 |
| European |  | 0 to 1 |
| Ancestry in the face | 0 keeps the face as it is and changes only the body | 0 to 1 |
| Torso length | Below -1 is for the height people lose with age | -3 to 1 |
| Oval | Face shape, 0 to 1 | 0 to 1 |
| Round | Face shape, 0 to 1 | 0 to 1 |
| Square | Face shape, 0 to 1 | 0 to 1 |
| Rectangular | Face shape, 0 to 1 | 0 to 1 |
| Triangular | Face shape, 0 to 1 | 0 to 1 |
| Inverted triangular | Face shape, 0 to 1 | 0 to 1 |
| Diamond | Face shape, 0 to 1 | 0 to 1 |

**The body, from -1 to 1, where 0 is average:** Shoulder width, Chest, Underbust, Waist, Belly, Hips, Bottom, Bust size, Bust firmness, Bust height, Arm length, Leg length, Upper arm, Forearm, Thigh, Calf, Hand size, Foot size. Bust size and Bust firmness only change women, and the bust settings do nothing under 18.

**The face, from -1 to 1, where 0 is average:** Head width, Head height, Head depth, Fullness, Forehead height, Forehead slope, Temples, Brow height, Brow angle, Brow ridge, Eye width, Eye opening, Outer corner, Inner corner, Lid fold height, Lid fold depth, Lid fold angle, Inner fold, Eye bags, Nose length, Nose width, Nose depth, Bridge width, Middle width, Bridge height, Nose hump, Nose curve, Tip width, Tip height, Nose base, Nostril width, Nostril flare, Nostril angle, Cheekbones, Cheek fullness, Inner cheeks, Cheek height, Laugh lines, Mouth width, Mouth height, Mouth forward, Mouth corners, Upper lip fullness, Lower lip fullness, Upper lip height, Lower lip height, Cupid's bow, Philtrum, Chin height, Chin width, Chin forward, Chin cleft, Jaw width, Jaw length, Underbite, Ear size, Ears out, Ear lobes, Neck width, Neck depth, Uneven brows, Uneven cheeks, Uneven jaw, Uneven mouth, Uneven nose.

**Material slots:** Skin.

## Common people

These are settings, not finished files. Each one is under `presets` in [asset.json](asset.json), so you can set the same numbers yourself, or have a finished shape made. For that you need [Asset format](https://github.com/StoryUniverseStudio/asset-format) in a folder beside this one:

```
blender -b --factory-startup --python-exit-code 1 -P ../asset-format/compile.py -- asset.json --library .. --make "newborn:Hero"
```

Each is a plain grey body with no eyes or teeth. For a whole person, set the same age and sex in [Human head](https://github.com/StoryUniverseStudio/human-head).

| Name | Settings |
|---|---|
| Newborn | Age 0, Eye diameter 17 mm, Cornea width 10 mm |
| One-year-old | Age 1, Eye diameter 20 mm |
| Child aged 5 | Age 5, Eye diameter 22.06 mm |
| Child aged 10 | Age 10, Eye diameter 23.31 mm |
| Teenager | Age 15, Eye diameter 23.95 mm |
| Woman | The starting values |
| Man | Sex 1 |
| Tall man | Sex 1, Stature 0.32411 |
| Short woman | Stature -0.25429 |
| Old woman | Age 80 |
| Old man | Sex 1, Age 80 |

## Fitting mesh

Turn on **Fitting mesh** to get a plain surface for fitting clothes and placing a skeleton. It has MakeHuman's 19,158 points and 18,486 faces, in the same order for every person. It follows age, build and face shape, and ignores expressions and Detail. [hm08-fit-1.json](specification/hm08-fit-1.json) describes it for programs: the point groups, and the points that give both ends of 163 bones.

## Limits

- The average build is MakeHuman's, which is slim compared with many real people.
- Ancestry changes shape only, not colour.
- Past 90, the changes with age are our own estimate. So are children's head size, limb lengths and faces. Their height follows the WHO's medians, [from birth to 5](https://www.who.int/tools/child-growth-standards/standards/length-height-for-age) and [from 5 to 19](https://www.who.int/tools/growth-reference-data-for-5to19-years/indicators/height-for-age).
- A baby stands like everyone else, unless you pose it.
- The chest changes from the smooth shape to the adult one in one step at 18.
- It has no skeleton of its own. [Human rig](https://github.com/StoryUniverseStudio/human-rig) fits it, and [Human figure](https://github.com/StoryUniverseStudio/human-figure) is a whole person that can be posed. No clothes have been fitted to the fitting mesh yet.

## Where it comes from

The newborn is our own shape, made from MakeHuman's baby of about one year. The mesh, the other ages, the builds, the ancestry shapes, the face settings, the expressions and the joint positions come from MakeHuman's CC0 files. These things were changed for realism: the skull is wider and rounder, the eyes are about 5 mm further apart, the lids are fitted to a round eye, the lips meet, and the smile is wider with thinner lips. The skull follows a [small published study](https://pmc.ncbi.nlm.nih.gov/articles/PMC3897424/), and the eye spacing follows [published averages](https://pubmed.ncbi.nlm.nih.gov/23330061/).

No credit is required, but they deserve it:

- [MakeHuman base mesh and targets](https://github.com/makehumancommunity/makehuman), by Data Collection AB, Joel Palmius and Jonas Hauquier, with original work by Manuel Bastioni, released under CC0 in 2020. See [MakeHuman's licence](https://github.com/makehumancommunity/makehuman/blob/master/LICENSE.md).

This isn't made or endorsed by the MakeHuman project.

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and other details are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Textures

None. Nothing here uses any image files.

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** wrote the Python that makes the file, rendered the pictures and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.
- **What isn't from this process:** the MakeHuman work credited above.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.6.2:** the readme points to [Human rig](https://github.com/StoryUniverseStudio/human-rig) and [Human figure](https://github.com/StoryUniverseStudio/human-figure). The Blender file is the same
- **1.6.1:** when a child says "f" or "v", the lower lip now meets the upper teeth all the way round. Nothing else changes
- **1.6.0:** adds common people under `presets`, lists the settings that move something, and says that the body follows the `hm08-fit` specification. The material slot starts with a plain grey instead of empty. The shape and settings are the same. The script that makes it is now in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring)
- **1.5.0:** Age now starts at birth. Also fixes the lining of the mouth, which could show through the skin with the jaw wide open or with strong expressions. Nothing else changes from 2 up
- **1.4.0:** Age now starts at 2, with children's proportions. Nothing changes from 18 up
- **1.3.0:** adds height, build, ancestry and body part settings, and the fitting mesh. Age now runs from 18 to 100. People made with 1.2.0 stay the same
- **1.2.0:** adds five lip shapes for speech: Pucker, Funnel, Wide lips, Press lips and Lower lip in
- **1.1.0:** adds Brow up left, Brow up right, Frown and Worry. The smile is wider and more natural, so the same Smile value looks different. The lip colour area reaches the corners of the mouth
- **1.0.0:** first version
