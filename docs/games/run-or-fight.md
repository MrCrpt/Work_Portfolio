# RUN!!! OR FIGHT

[← Portfolio](../../README.md#games) · [Prototype checks](../game-verification.md) · [Development timeline](../development-timeline.md)

**V19 private Windows development demo · V20–V21 merged development source · Godot 4.8 · December 25, 2026**

A fast first-person gothic-horror action game, with industrial arenas, short movement challenges, survival encounters and a separate campaign. The focus is responsive movement through connected spaces, not just a collection of isolated test rooms.

## What is playable

- Seven offline mode entries, including Campaign, Endless, Sprint, Time Attack, Boss Rush, Training and Parkour.
- Timed Parkour across a roughly 2.40 km suspended course with 20 ordered checkpoints and eight real gaps, plus untimed practice selectable by section.
- Wall runs, glides, hangs and chained wall jumps; physical falls and explicit practice retries return the player to the selected section.
- A local 3D Map Forge with a perspective viewport, object placement, route preview and editor tools.
- Character selection, equipment, settings, career and an in-game guide. Private hosted multiplayer has a separate lobby; public matchmaking is not available.

## V18 · Connected-world and private Windows update

- Parkour now starts on a floating platform and follows one continuous suspended course. All 20 checkpoints and eight jump gaps were cleared in a native traversal of 2,401 m, with practice fall recovery checked separately.
- Chapter 1 has an additional walk-in maintenance annex; the Endless encounter flow uses clearer, bounded warnings with the existing crowd limits.
- Mode-specific menus and HUDs retain the seven playable modes, including section-by-section practice. The updated private Windows executable started successfully; 68 installed payload files matched the verified manifest. A release-runtime companion passed 56 targeted checks of the Parkour route, Chapter 1 and UI.

## V19 · Verified private Windows update

- A campaign journal shows actual earned progress, locked future chapters, the active objective and valid checkpoint resume.
- The Chapter 11 level has two connected walk-in areas, using local artwork, with real route and gameplay checks. A 246 m native playthrough earned the required interactions and gate access.
- All 16 implemented chapter openings and 50 map-linked evidence markers have narrative presentation; the source passed 458 presentation checks and 83 combined journal and chapter checks.

**V20 source work (December 25):** a career history displays the 20 most recent completed local results and nine earned milestones without awarding or inventing progression. It passed 60 native checks including an actual completed Endless run, three menu resolutions, verified save restoration and backward compatibility with the previous save reader/writer. The source is merged; this is a later change than V19. Chapter 2 also gained two connected service interiors built with local art and physical collision. A fresh native playthrough with the combined source earned the prior chapter handoff and first required Chapter 2 interaction, including a 206 m walk through both rooms (23/23 targeted checks).

V19 has now been exported and installed as the private Windows build. Official Windows startup passed, and a release-runtime companion with matching production payload passed 597 targeted checks across the journal, Chapter 11, narrative presentation, Parkour, Chapter 1 and UI. All 68 installed payload files were verified. V20–V21 changes are development source only. V21 adds another connected level wing in Chapter 3 (54/54 actual chapter checks and 2,520 map checks) and persistent offline personal bests in Time Attack and Parkour. Both real courses were completed during 43 native record checks: 449 m/19 checkpoints and 2,401 m/20 checkpoints/eight jumps respectively. Practice, abandoned runs and duplicate receipts do not award a timed result. All 16 chapter routes are development foundations, not a demonstrated full-length polished campaign. The planned campaign duration is not a measured playtime.

## Earlier V14 playtest follow-up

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

The campaign has implemented chapter routes, but a complete long-form campaign playthrough and all final art, balance, original voiced dialogue and endings are not established. Four owner-provided OST tracks remain part of the private development build. Public matchmaking, online advanced movement and broader co-op gameplay remain future work. The Windows demo is a private development package and is not distributed from this repository.
