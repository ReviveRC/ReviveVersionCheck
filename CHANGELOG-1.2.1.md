# Revive Client 1.2.1 — Minecraft 26.4.1

- Adds a dedicated Minecraft 26.4.1 build using Fabric Loader 0.20.1 and Java 25.
- Updates screen rendering, widget visibility, HUD hooks, and texture registration for the new game APIs.
- Keeps the existing supported Minecraft builds available separately.
- Releases temporary image memory after uploading menu textures.

Tested title-screen startup, opening world creation, joining a newly created world, opening the Revive menu, saving and disconnecting, and reopening the saved world with Sodium 0.9.4 and Fabric API 0.170.1. Online authentication and remote-server connections were not tested in the offline scenario.

## Revive Launcher 1.0.1

- Adds matching default Sodium and Fabric API builds for 26.4.1.
- Prevents the known Enchantments Unbound 4.5.0 build (`lw3i156X`) from launching on Minecraft 26.3. Although advertised as compatible, it references a missing Minecraft class and crashes when a world loads. The launcher now identifies that mod and explains how to disable it.
- Reuses an installed Fabric API when enabling default performance mods.

The packaged Windows launcher passed its startup check. Four compatibility regression checks passed. Existing worlds remain in their original version-specific instances.

