# RUN!!! OR FIGHT

[← Portfolio](../../README.md#games) · [Prototype checks](../game-verification.md) · [Development timeline](../development-timeline.md)

**V14 · Godot 4.8 · Private Windows development demo · December 24, 2026**

A fast first-person gothic-horror action game, with industrial arenas, short movement challenges, survival encounters and a separate campaign. The focus is responsive movement through connected spaces, not just a collection of isolated test rooms.

## What is playable

- Seven offline mode entries, including Campaign, Endless, Sprint, Time Attack, Boss Rush, Training and Parkour.
- Timed Parkour across a roughly 2.39 km course with 20 ordered checkpoints, plus untimed practice selectable by section.
- Wall runs, glides, hangs and chained wall jumps; physical falls and explicit practice retries return the player to the selected section.
- A local Map Forge with floor, wall and erase rectangle tools, undo/redo, checkpoint protection and an ordered route preview.
- Character selection, equipment, settings, career and an in-game guide. Private hosted multiplayer has a separate lobby; public matchmaking is not available.

## V14 playtest follow-up

| Area | Checked result |
| --- | --- |
| Movement | Six consecutive physical alternating-wall jumps, with no landing required between them. Same-wall repeated input cannot generate extra catches. |
| Level design | A supported 8 × 10 m launch platform, 20 checkpoint platforms, and new decorative details across Parkour, Sprint and Castle. |
| Interface | A roomier three-category starting menu; the original seven modes remain accessible. The Parkour HUD displays actual catch eligibility, remaining wall time and checkpoint direction. |
| Presentation | Twenty fictional viewmodels received a cosmetic detail pass and bounded visual kick/recovery feedback. This does not change hit detection or the underlying game rules. |
| Stability | Fixed an initial actor-contact issue that could send the player away from the spawn area. Two obstructed ramp-side enemy spawn points gained measured vertical clearance. |

## Verification

The V14 integrated project passed **730 assertions across 21 native automated tests**, covering movement, the complete timed course, practice, mode transitions, menus, the map editor and prior features. All 20 cosmetic model files were also imported into Blender and verified editable.

The private Windows release executable started successfully in an isolated relocation test. Its 59-file payload matched the expected checksums. A separate release-runtime companion with matching production content passed **33 additional assertions**, including new menu navigation, practice retry, settings persistence and editor access. This is distinct from a manual visual or performance playthrough.

Personal saves were preserved through the build update.

## Still in development

The campaign has implemented chapter routes, but a complete long-form campaign playthrough and all final art, balance, audio and endings are not established. Public matchmaking, online advanced movement and broader co-op gameplay remain future work. The Windows demo is a private development package and is not distributed from this repository.
