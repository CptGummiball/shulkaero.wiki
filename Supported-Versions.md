# Supported versions

One jar per version group; pick the jar whose name contains your Minecraft version.
From Minecraft 26.1 on the game is unobfuscated and both loaders share class names, so
there is a single universal jar for Fabric **and** NeoForge.

| Jar (`shulkaero-...-1.1.1+mc<versions>`) | Covers Minecraft | Loaders |
|---|---|---|
| `...-fabric/-neoforge-...+mc1.21-1.21.1` | 1.21, 1.21.1 | Fabric / NeoForge (one jar each) |
| `...-fabric/-neoforge-...+mc1.21.2-1.21.11` | 1.21.2 - 1.21.11 | Fabric / NeoForge (one jar each) |
| `...-universal-...+mc26.1-26.3` | 26.1 - 26.3 | Fabric **and** NeoForge (one jar) |

Each jar declares exactly the closed range above - it will not load on other versions,
and future Minecraft versions get their own tested build (or widen a group only after
verification passes).

Why two groups for 1.21.x? Minecraft 1.21.2 changed an interaction API in a
binary-incompatible way, so 1.21 - 1.21.1 needs its own build. Within each group the
compiled mod is byte-identical across all covered versions (verified at build time).

## Requirements

- **Xaero's Minimap** - any recent version; 26.4.x or newer recommended. Older versions
  without the extended waypoint palette (magenta, light blue, lime, pink, brown) fall
  back to the closest classic color. Xaero's World Map is optional; waypoints show there
  too. Note: Xaero's Minimap was never released for Minecraft 1.21.2, so on that one
  version Shulkaero has nothing to attach to and stays idle.
- **Fabric API** (Fabric only) - optional; only the `/shulkaero` command needs it.
- Without Xaero installed, Shulkaero stays idle and does nothing.

## Test status

Every released jar passed, exactly as uploaded (same checksum): client boots with the
real Xaero's Minimap and dedicated-server boots (the client-only jar must not affect
servers) on **every Minecraft version line it covers** (1.21.1; 1.21.4/1.21.5/1.21.8/
1.21.11; 26.1.2/26.2/26.3), on each loader, plus metadata checks and the unit-test
suite. Patch versions in between (e.g. 1.21.3, 1.21.6, 26.1.1) share the same code and
metadata byte for byte and are additionally covered by manual testing. NeoForge builds
for 1.21.6/1.21.7/1.21.9 were beta-only upstream.
