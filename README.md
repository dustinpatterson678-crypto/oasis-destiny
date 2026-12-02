# oasis-destiny: Kingdom Hearts as a native PC program (your own disc required)

A fan project. **This repository holds no game files.** You need a disc image of your own copy of
**Kingdom Hearts (USA, PS2)**. Without it, nothing is built and nothing runs.

## Setup (point and click)
1. Download **[oasis-ps2](https://github.com/dustinpatterson678-crypto/oasis-ps2)** (green **Code** → **Download ZIP**) and extract it.
2. Double-click **Start.cmd**. It downloads its own build tools; nothing is installed on your PC.
3. Choose your Kingdom Hearts disc image, press **Build**, then **Play**.

## Playable
- Boots and plays from the opening; the freeze test is clean in our checks.

## Known bugs
- Occasional short freezes in places.
- Not yet checked on the whole game from start to credits.

## Features we added
| Feature | In this build | Notes |
|---|---|---|
| Long white screen at start fixed | yes | |
| Even frame pacing (high-resolution timer) | yes | |
| NVIDIA Reflex | yes | |
| Scene selector (jump to a world, e.g. Destiny Islands) | not yet | first jump works in tests |
| Options on the title menu, cutscene skip | not yet | planned |
| Ray-traced lighting | not yet | planned |

## Legal
Kingdom Hearts is the property of its owners; this project is not affiliated with them. It contains only original code
(MIT, see oasis-ps2) and needs your own legally made copy of the game.

## Report a bug
Found something we missed? [Report it here](https://github.com/dustinpatterson678-crypto/oasis-destiny/issues/new?template=bug_report.yml). Never attach game files or saves.
