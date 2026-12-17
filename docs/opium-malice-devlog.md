# Opium Malice

[← Portfolio home](../README.md) · [Development timeline](development-timeline.md)

**A retro, single-player dungeon RPG built around a town-to-dungeon loop.** It has its own identity and development track, separate from Abyssal Reliquary.

## From design to a Windows prototype

| Period | Milestone | Evidence |
| --- | --- | --- |
| June 2026 | Locked the game's direction: explore the dungeon, build a character, and return to town to recover and prepare. | Design and production notes |
| June 2026 | Defined the first playable: create a character, descend, fight, equip loot, level up, return to town, and resume from a save. Larger progression systems were deferred. | First-playable specification; not a playtest result |
| July 2026 | Built a companion Forge tool to discover and validate game projects without automatically reorganizing the workspace. | Packaged C# prototype; [tooling notes](developer-tools.md) |
| August 2026 | Worked through a Windows C++/Raylib build path and packaged a v0.1.4 toolchain update. The earlier build log reached C++ compilation before failing in Windows resource linking. | Build records and v0.1.4 package record; a post-fix Windows playthrough is not verified |
| August 2026 | Developed a standalone story reference and explored sprite and item-sheet production. Preserving approved silhouettes and layouts took priority over broadly redrawing assets. | Story and art production records; assets are not distributed here |

## What I’d show next

A short Windows demonstration that goes from character creation to the first dungeon encounter, returns to town, then closes and resumes from a save. That would show the loop working end to end, rather than treating a packaged build or a design document as a finished game.
