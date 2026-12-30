# Human body

An adjustable adult body for Blender: sex, age, face shape, expressions and eyelids that close.

![Three adjusted heads in plain grey, from the front, at an angle and from the side](images/preview.jpg)

- **Adults from 25 to 90,** female, male or anything between
- **75 face settings** for the skull, brows, eyes, nose, cheeks, mouth, jaw and ears
- **Expressions:** eyelids that really close, a smile, a frown, worry, raised brows and a jaw that opens
- **Speech:** five lip shapes that mix to make any sound
- **MakeHuman's vertex order is kept,** so things fitted to its base mesh can still be fitted
- **CC0:** free for anything, with no credit needed

## How to use it

Append the **Human body** object from `Human body.blend`, then change the settings in its Geometry Nodes modifier. For a finished head with eyes, skin and hair, use [Human head](https://github.com/StoryUniverseStudio/human-head) instead.

Made and tested in Blender 5.3 with Cycles. Older versions haven't been tested. It's one part of [Human head](https://github.com/StoryUniverseStudio/human-head), which puts them all together.

It's a plain, unclothed body made for heads and shoulders. The face has had the most work. Below the neck it's MakeHuman's average build, with no added detail.

## Settings

| Setting | What it does | Range |
|---|---|---|
| Sex | 0 is female, 1 is male, by average proportions | 0 to 1 |
| Age | In years | 25 to 90 |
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
| Eye diameter |  | 20 to 28 mm |
| Cornea width |  | 9 to 14 mm |
| Cornea bulge |  | 0.5 to 2 mm |
| Lid gap | Room for the tear film | 0 to 1 mm |
| Lid thickness |  | 0 to 3 mm |
| Smoothness | 0 keeps the original vertices. At most 2 at Standard and 0 at Background | 0 to 5 |
| Detail | Hero for close-ups, Standard for a few metres away, Background for filling a scene | Hero, Standard, Background |
| Bust only | Leaves out everything below the shoulders, for close-ups |  |
| Fitting helpers | Keeps MakeHuman's hidden helper shapes, for fitting clothes |  |
| Oval | Face shape, 0 to 1 | 0 to 1 |
| Round | Face shape, 0 to 1 | 0 to 1 |
| Square | Face shape, 0 to 1 | 0 to 1 |
| Rectangular | Face shape, 0 to 1 | 0 to 1 |
| Triangular | Face shape, 0 to 1 | 0 to 1 |
| Inverted triangular | Face shape, 0 to 1 | 0 to 1 |
| Diamond | Face shape, 0 to 1 | 0 to 1 |

**From -1 to 1, where 0 is average:** Head width, Head height, Head depth, Fullness, Forehead height, Forehead slope, Temples, Brow height, Brow angle, Brow ridge, Eye width, Eye opening, Outer corner, Inner corner, Lid fold height, Lid fold depth, Lid fold angle, Inner fold, Eye bags, Nose length, Nose width, Nose depth, Bridge width, Middle width, Bridge height, Nose hump, Nose curve, Tip width, Tip height, Nose base, Nostril width, Nostril flare, Nostril angle, Cheekbones, Cheek fullness, Inner cheeks, Cheek height, Laugh lines, Mouth width, Mouth height, Mouth forward, Mouth corners, Upper lip fullness, Lower lip fullness, Upper lip height, Lower lip height, Cupid's bow, Philtrum, Chin height, Chin width, Chin forward, Chin cleft, Jaw width, Jaw length, Underbite, Ear size, Ears out, Ear lobes, Neck width, Neck depth, Uneven brows, Uneven cheeks, Uneven jaw, Uneven mouth, Uneven nose.

**Material slots:** Skin.

## Limits

- It covers average ancestry and average build only.
- It has no rig, so it can't be posed yet.

## Where it comes from

The mesh, the ages, the face settings and the expressions come from MakeHuman's CC0 files. These things were changed for realism: the skull is wider and rounder, the eyes are about 5 mm further apart, the lids are fitted to a round eye, the lips meet, and the smile is wider with thinner lips. The skull follows a [small published study](https://pmc.ncbi.nlm.nih.gov/articles/PMC3897424/), and the eye spacing follows [published averages](https://pubmed.ncbi.nlm.nih.gov/23330061/).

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

- **1.2.0:** adds five lip shapes for speech: Pucker, Funnel, Wide lips, Press lips and Lower lip in
- **1.1.0:** adds Brow up left, Brow up right, Frown and Worry. The smile is wider and more natural, so the same Smile value looks different. The lip colour area reaches the corners of the mouth
- **1.0.0:** first version
