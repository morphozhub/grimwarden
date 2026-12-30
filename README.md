# Reference photo to Three.js

`main.py` exposes `async generate(image, seed, witness) -> str | None` and returns one Three.js module per prompt photo. All model calls and
renders go through the competition witness. The size of the photo selects the route in `writer_for`.

| Photo | Package | Route |
| --- | --- | --- |
| 1328 x 1328 px | `miner404b` | draft, list of weak points, two rounds, two late edits, short passes, pose |
| any other size | `miner404`, then `miner404b/closing.py` | draft, four rewrites, late edits, pose, look back, short passes |

Plans are written down in `versions.py`, limits for credits, calls and previews in `budget.py` and `render_cap`.

## Rules every step follows

- A result replaces the current module only when a check on the front views does not rate it worse.
- A step starts only when its worst case still fits into what is left of the credits, calls and previews.
- Late rounds and passes send numbered line ranges, not whole modules. An edit that breaks the module is dropped.
- A failure in one of the last steps leaves the finished module as it is; a lost connection is reported to the runner, which asks again.

## Pose

Large photos: the tilt follows the camera height read off the photo (`camera.py`, `lean.py`), at most 30 degrees, and the finished module may be
turned about the vertical by up to 45 degrees when that is clearly closer to the photo. Other photos: a low object leans 15, 22 or 30 degrees,
a mid-height one by its outline, and five amounts of lean are compared at the end. Only the rotation in the wrapper changes.

## Last steps on ordinary photos

`closing.py` takes the finished module with everything that was not spent. It compares the late versions of the chain in the same pose and goes
back to one only when none of the four views is rated lower and the mean is clearly higher. After that up to sixteen short passes, written by
two small models, look for the most visible remaining differences. At most one of them is kept.

## Comparer

`picker.py` and `compare.py` hold one small network with 8-bit weights (`miner404/weights`). It reads the photo and four front views and returns a
number for how close the module is; it does not write code. It started from DINOv2, learned to predict image features of GLM-4.6V-Flash and
then the results of duels: published ones of earlier rounds and some run with a local copy of the judge. It runs on the processor, offline.

## Library

`factory.js` of each package is placed in front of every module and gives rounded, turned and swept parts, surface patterns and a pixel font.

Licenses and sources: `NOTICE.md`.
