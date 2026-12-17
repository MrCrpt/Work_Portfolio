# Game production · What survived a rebuild

[Portfolio](../README.md) · [Prototype checks](game-verification.md) · [Timeline](development-timeline.md)

A successful build answers one question. A save restored after a restart, a sprite sheet that matches its animation, and a package that runs after extraction each answer a different one. These are the checks recorded in earlier development and release reports.

## MenaceBox · Three games in the Windows package

The 0.92 archive collected assets. The 0.95 catalogue described 21 entries. The July 13, 2026 review narrowed the scope of Trilogy 1.0.0 to three implemented games, with 18 ideas left in the backlog.

| Game | Checked in the native build |
| --- | --- |
| Dungeon Shopkeeper | Graphics update and draw, save and export |
| MiniCity Console | Graphics update and draw, save and export |
| CardForge | Graphics update and draw, save and export, plus shared JSON output |

The release build reported zero warnings and errors. Four 1280 × 720 rendering checks passed. The package check matched all 24 declared files, extracted the package, read the contents back and repeated the native self-test. The [MenaceBox 1.4 browser results](game-verification.md#menacebox-14) cover a separate set of modules.

## Operation Cold Relay · Testing the same idea in three engines

| Date in 2026 | Build | What changed and how far it got |
| --- | --- | --- |
| July 9 | Raylib | Wreckline Camp gained upkeep events, safehouse projects and three squad operations. Mission state tracked the transition from locked to available, active and complete. |
| July 10 | MonoGame | The Windows shell exercised title, pause, options and credits. Separate checks covered campaign objectives, threat zones and recovery from an earlier save slot. |
| July 10–13 | Raylib | The chapter journal compiled in the Windows debug build. Internal checks covered field audio, industrial tiles, objects and placeholder character art. |
| July 13 | Unreal Engine 5.8 | After earlier crashes, the project loaded its game world and shut down cleanly. Combat and campaign play remained untested in that run. |
| August 9–10 | Raylib and Windows packaging | Survival tests covered fatigue, cold exposure, recovery at camp and a save round trip. The next Windows report records a route test, input mapping, and clean startup and exit from both development and packaged builds. |

A physical controller run and a walkthrough of later chapters are still open.

## Art that passed its import checks

- **MenaceBox portraits.** Seventeen editable timelines produced 136 frames across 17 sheets. Validation compared the opening frame to each portrait and checked frame timing, motion, transparency and sheet dimensions.
- **Shared item catalogue.** Six sizes from 32 to 1,024 pixels produced 3,048 checked images. The 508 catalogue entries comprised 450 named items, 50 generator archetypes and eight world objects. Six exports of one item count as one design.
- **Opium Malice and Cold Relay.** The pixel-art pass checked 76 production images and 17 editable sources. All met the 128-pixel minimum. The checks included the Godot frame count and a 1280 × 720 character and icon render in MonoGame.

These checks establish import and rendering results. They leave gameplay balance and final art approval open.

## Abyssal Reliquary · Keeping new games consistent

The V10.1 checks separated an owner build with 13 add-ons from a player build with none preinstalled. V10.1.2 tested starting inventory in both builds. V10.1.3 retained that fix while changing the viewport and menus. The V10.1.4 launch repair passed its compile check and left manual testing open.

The later [campaign playtest](games/abyssal-reliquary.md) covers the terminal game. The [Opium Malice devlog](opium-malice-devlog.md) tracks its own packaging and save checks separately.
