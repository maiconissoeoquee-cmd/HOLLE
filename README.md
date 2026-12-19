# HOLLE — Unreal Engine 5 source

This repository contains the HOLLE source project in the `HOLLE/` directory.

## Current state: source foundation v001
- Unreal project descriptor, C++ module/targets and configuration.
- Initial third-person pawn, camera, movement, melee, hitscan, reload and dodge.
- Health, weapon ammunition, inventory/pickup, cybernetic-eye scanner/energy/corruption and mission objectives.
- Primitive Mission 001 blockout builder and a basic enemy.
- Engine-independent C++ gameplay core with portable tests.

## Important limitations
This is **not a finished game**. The Unreal C++ module has not been built by UnrealBuildTool in this environment. The current player/enemy visuals and mission environment are greybox primitives, not final art. The six GLB binaries are absent from the input archive used for this delivery, so they are not integrated. Rigging, animation, mobile action-button UI, save/load, full AI, sound, VFX, cinematics and the full campaign remain incomplete.

No APK is included or requested. The user will package the source project separately.

## Portable core test
From this repository root:
```bash
cmake -S HOLLE -B build
cmake --build build --parallel 2
ctest --test-dir build --output-on-failure
```
This validates only the engine-independent C++ rules, not the Unreal module.
