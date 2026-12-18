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

## August 10, 2026 · Three working builds

The Windows build report records three separate runs. The earlier Raylib linker failure belongs to a different build.

| Build | Verified result |
| --- | --- |
| Terminal 1.0.0 | The Windows release built, passed its self-test and scripted run, and cleared the package checks. A live launch and normal shutdown were recorded. |
| Godot | The main scene loaded, the script self-test passed, and three distinct room views rendered at 1280 × 800. The project also opened and closed in a live test. |
| Windows Forms and GDI | A startup fix corrected the order of window initialization. The development and packaged builds both opened and closed normally. The automated gameplay loop and package checks passed. |

The terminal release notes describe four classes and deterministic generation through floor 10,000. The recorded checks cover a sample of gameplay. Full-depth playtesting remains unverified.

### What the terminal checks caught

The 1.0.0 release matched a 14-file manifest and passed a second check after extraction. Scripted play completed, and the game exited cleanly when redirected input ended. The self-test covered class selection, combat, descent, loading a valid save, rejecting a damaged one and enforcing the floor limit. The boundary test alone cannot establish how many floors a player completed.

[More production checks across the games](game-production.md)

## December 17, 2026 · Terminal release 1.4.0

The single-player terminal edition was released on [itch.io](https://whyumadbro.itch.io/opium-malice-dungeon-of-10000-souls). Three scripted runs each cleared floor 10,000. These runs go beyond the August floor-boundary check, but they are not three manual Windows playthroughs. The Godot and Windows graphics prototypes were separate builds and did not inherit this verification.

**Next evidence:** Record a manual Windows run from town to the dungeon and resume the same save after restarting.

## December 18, 2026 · Storefront and free encounter

[Visit the Opium Malice storefront](https://opium-malice.whyumad.chatgpt.site/) for actual terminal screenshots and a short standalone browser encounter. The encounter is a separate preview, not the full game. Purchases and the Windows download are handled by the existing itch.io listing.
