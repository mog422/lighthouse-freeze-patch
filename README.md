# driver_lighthouse.dll "freeze universe" patch

`patch_lighthouse.py` detects the build (sha256, then byte patterns at every patch site) and
refuses unknown builds. Supported builds:

| build | sha256 (original) | sha256 (patched, default flags) |
|-------|-------------------|---------------------------------|
| 2026-12-01 | `0315f4027003ccde53c10e8f72871e800af52cc8c42cd27c0fa27a8635730937` | `e64de8080120e0d93ca41d942bdfbf07ab72d7675411ea7d43a119d7b4dc2b6c` |
| 2026-11-20 beta | `e3c870eb8b4e5d347c94305ac75e9abe7a8d4b30924337888e3e71d6fa0092c0` | `a3ee2eb87e90507a9f79d517ae426c53db5728b01b17bfa3de480530a256e68f` |
| 2026-11-14 beta | `8d5c96877dc142b48f40f34ff8ad264e82c3576433df23933be4fc496a682a50` | `fb30ed202a13bd1519d3f65b452dc42db7f374189f55abae1bb184825e0696c8` |
| 2026-11-07 beta | `e6d165e845fb89767c4381e0093d11fe18c395d9af7188d71f5b067505474049` | `4ea2155e93937e00db9c7b68b473f4eb25e49b4c84536460477b06b0cc28fa18` |
| 2026-11-03 beta | `f0a1279fa4e66528ba474fbb71e0bf5857f286e27a815546a6b2c1fb87e6ed70` | `eb801b85f9671151c231493b30e55d7475abdeef9144bfe0b7e70a979d87039a` |
| 2026-10-17 | `21d29dfada45fe76f7e2bfee61a4a3fa788cc95820ef2a0fea55d7a0721be52d` | `864699a0bdd873cca5602a466729e8ad636643a51584c8c90a5f851765895db2` |
| 2026-09-16 | `eb6545c837f9d8bc780499a08e201636a1155bad58ea5206daa02830e85b1e36` | `ab715c8ca489a1af194a17f88868827ddcbc751fadd0b56711d0318068de1425` |
| 2026-09-13 | `5e477db767d07d9071317e2df124acecbee151329a5400d3ecdac5d4eb849c9a` | `de7c773aed0f04115314ca6907ac73e337ff6150eeabcb33ad2da41b4b793f56` |

## Why the lighthouse frame drifts

Driver-side universe (`config/lighthouse/lighthousedb.json`) is mutated at runtime
(VAs below are for the 2026-09-16 and 2026-10-17 builds; add 0x140 for 2026-09-13, add 0x30 for the 2026-11-03 / 2026-11-07 betas, subtract 0x360 for the 2026-11-14 / 2026-11-20 betas and 2026-12-01):

1. **Tilt re-levelling every session.** `CLighthouseDB::UpdateBestTilt` takes the HMD-IMU
   gravity estimate for a base station, blends it into that base's dynamic state
   (`AddTiltObservation` 0x18005de80, log `Updating tilt for %08X`), then on bootstrap calls
   `Universe::SetTilt` (0x1800632a0) which **overwrites** the universe tilt loaded from JSON with
   the recomputed value and rebuilds `world_from_global` (u+0x54). Which base is used depends on
   which one the HMD saw first, so pitch/roll differs slightly per session.
2. **Base pose refinement.** `Universe::ApplyRelationship` (0x18005d0d0) moves the base that is
   farther from the origin whenever both bases already have a pose-to-global
   (log `Moving base %08X %.0fmm and %.1f deg because of relationship with ...`).
   It also pushes the new pose into tracking and re-runs SetTilt if the tilt base moved.

`SaveIfDirty` runs from `RunFrame` every frame and writes lighthousedb.json
(log `Saved LighthouseDB rev %u`), so the drift is persisted.

## Patch sites

Bytes are identical in all builds; only offsets differ.

| id | effect | original | patched | 2026-11-14 / 2026-11-20 beta, 2026-12-01 offset / VA | 2026-11-03 / 2026-11-07 beta offset / VA | 2026-09-16 / 2026-10-17 offset / VA | 2026-09-13 offset / VA |
|----|--------|----------|---------|------------------------|------------------------|------------------------|------------------------|
| P2 | skip the "both bases global" refinement branch; new bases still learn | `f3 0f 10 6e 20` | `e9 95 04 00 00` (`jmp` to epilogue) | 0x5c28a / 0x18005ce8a → 0x18005d324 | 0x5c61a / 0x18005d21a → 0x18005d6b4 | 0x5c5ea / 0x18005d1ea → 0x18005d684 | 0x5c72a / 0x18005d32a → 0x18005d7c4 |
| P3a | SetTilt no longer stores recomputed pitch/roll into universe | `f2 0f 11 46 38` | `90 x5` | 0x623e3 / 0x180062fe3 | 0x62773 / 0x180063373 | 0x62743 / 0x180063343 | 0x62883 / 0x180063483 |
| P3b | SetTilt no longer stores recomputed score | `89 46 40` | `90 x3` | 0x623eb / 0x180062feb | 0x6277b / 0x18006337b | 0x6274b / 0x18006334b | 0x6288b / 0x18006348b |
| P4 (`--no-save`) | `CLighthouseDB::Save` becomes a no-op | `48 89 5c 24 10` | `c3 90 90 90 90` | 0x62b10 / 0x180063710 | 0x62ea0 / 0x180063aa0 | 0x62e70 / 0x180063a70 | 0x62fb0 / 0x180063bb0 |
| P1 (`--no-tiltobs`) | never blend HMD tilt observations into a base | `48 89 5c 24 18` | `c3 90 90 90 90` | 0x5cf20 / 0x18005db20 | 0x5d2b0 / 0x18005deb0 | 0x5d280 / 0x18005de80 | 0x5d3c0 / 0x18005dfc0 |

P3 keeps the "new universe" path intact: if the JSON tilt score is still the default (39.478),
SetTilt falls through to `SetOrigin` and the second, unpatched store initialises the tilt.

## Usage


```
python patch_lighthouse.py "C:\Program Files (x86)\Steam\steamapps\common\SteamVR\drivers\lighthouse\bin\win64\driver_lighthouse.dll"
python patch_lighthouse.py <dll> --no-save        # also freeze lighthousedb.json on disk
python patch_lighthouse.py <dll> --restore        # put the .orig backup back
```

Re-running is idempotent. Steam's integrity check and SteamVR updates restore the stock DLL,
so keep this script around and re-run it after every update.

