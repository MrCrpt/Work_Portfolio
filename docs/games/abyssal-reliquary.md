# Abyssal Reliquary: The Fall of Ashen Veil

[← Portfolio](../../README.md#games) · [Spoiler-free field guide](abyssal-field-guide.md) · [3D screenshots & videos](abyssal-showcase.md)

A dark-fantasy RPG about exploring thirteen realms, surviving encounters and shaping a character through choices, relics and progression. The original keyboard-driven terminal game and the newer Godot 3D development build are separate.

## Current terminal release

**V11.2.5 · Terminal UI 4 · Offline single-player**

The [itch.io listing](https://whyumadbro.itch.io/abyssal-reliquary-the-fall-of-ashen-veil-sp-mmo) has the Windows ZIP for users with access to the restricted page. Extract it and run `PLAY_WINDOWS.cmd` with Python 3.10 or later. This repo does not host the game.

The terminal build is separate from **Black Tide**, the Godot 3D development preview. The [3D showcase](abyssal-showcase.md) collects screenshots, environment studies, and gameplay clips. The preview is not included in this download. Online multiplayer is not part of the terminal release.

## Black Tide · 3D development update (December 24, 2026)

**Godot 4.8 · Private playable Windows development demo**

The original full thirteen-realm world remains the foundation. Recent work expanded its connected geography and implemented more of the canonical campaign rather than replacing it with a smaller demo map.

- A verified main campaign path reaches its conclusion through 145 recorded gameplay events and 17 physical gate transitions. Other endings and optional questlines are not fully verified.
- Modernized menus, inventory, atlas and quick-use controls; adaptive common-hostile behavior reacts to observed player movement without altering boss or quest authority.
- New outer routes extend Ophet and northern Venom Ossuary. The latter connects to the original terrain, has its own chart, and preserves a valid mainland return point for Continue and death recovery.
- Three resistance passives gained actual gameplay effects, and an additional Last Lanterns memorial shelter was fitted into the existing world.
- The original world terrain, established routes and personal saves were preserved.

### Windows package verification

The private Windows release executable successfully started. The exact packaged content passed **94 native checks** across resource loading (32), the playable opening and character creation (20), and the Venom route and save/death/Continue flow (42). The latter exercised nearly 598 m each way of physical traversal across the original terrain seam and connector without losing ground contact.

This is a development build, not a public download or a commercially cleared release. Complete realm dressing, all alternative conclusions, remaining optional content, visual performance testing and licensing review are still outstanding. The existing [showcase](abyssal-showcase.md) contains earlier visual studies rather than screenshots of every new feature.

## Latest development pass · December 24–25, 2026

**Installed private Windows preview:** realm-specific weather and mist, the new Anvilscar workshop interiors and a new optional quest with two mutually exclusive choices. The updated package passed 26 additional native packaged checks and a Windows launch check; existing world data and personal saves are preserved.

**Subsequent verified installed preview:**
- Two connected Chainhold interiors, with actual road-to-interior traversal, grounded thresholds, original local materials and collision.
- An additional Venom Ossuary optional quest with ordered physical actions, an earned item, and durable progress. The combined source passed 39 native checks twice, including a 182 m grounded route.
- The nine-file source update was integrated into the original full-world project rather than replacing its map. This updated Windows package now starts successfully and passed 23 targeted packed checks; all 1,617 prior sidecars were audited and the five-file installed update was verified. The earlier package and personal saves were preserved.

**December 25 continuation:** six more walk-in structures have been added to the existing Prismfall, Broken Ophet and Crownfall settlements. All six passed native doorway, floor, collision and road-to-interior checks (63 checks, 533 support samples). Two previously implemented optional quests in Venom Ossuary were physically verified using real ordered interactions and persistence checks (27 and 30). A new Blight Hospice investigation adds three physical clues and a provisional rigged character model, passing 30 native checks. Earlier quest behavior still passed a 39-check regression. Two Broken Ophet structures then received a model-detail pass with individual slate roof tiles, connected roofing and refined trim. Matched Blender Cycles material renders were reviewed, an intersecting-roof draft was rejected, and the corrected models passed 21 additional native checks. The new source is merged; these additions are not yet part of the installed preview.

The full-game direction remains thirteen realms, physically connected gates, distinct settlements and environments, and earned story and character progression. Most optional encounter designs and many side quests still need actual world integration. These are private development milestones, not completion of the entire game.

## Earlier terminal build checks

The V10.1 test report records a successful return from a declined trade and a passing profession job test. It also confirms that add-ons with duplicate identifiers were counted once. The V10.1.13 release notes document the removal of redundant package folders.

## Terminal changes

| Area | Result |
| --- | --- |
| **Interface** | Compact terminals show status, the current oath, and the local map. Wider terminals have room for more detail. The keyboard guide shows the keys that actually work. |
| **Progression** | Story bosses scale by realm instead of following the player's level. First-time wins open the next realm and award one-time experience. Boss phases no longer compound stat boosts. |
| **Combat and gear** | Armor HP and mana bonuses persist correctly through save/load. Canceled or unavailable actions no longer give the opponent a free turn. |
| **Reliability** | Fixed landmarks stay in place, damaged saves are handled without being overwritten, all 47 bundled DLC definitions load, and event victories generate one claim report each. |

## Terminal tests

Scripted runs from a fresh character reached a main ending on Easy and Normal, clearing all 13 realm bosses and five main oaths per run. They used earned gear and levels, not admin boosts. In one controlled Normal comparison, the pacing changes cut extra training fights from **907 to 4**; that number describes the test route, not every player's run.

Targeted tests also covered save/reload, compact and wide terminal layouts, and fixed landmarks across 2,500 map seeds. Native Windows launch, the highest difficulties, all alternate endings, and every optional DLC quest are not fully verified.

## Related pages

- [Spoiler-free character options, NPCs, and early missions](abyssal-field-guide.md)
- [Portfolio development timeline](../development-timeline.md)
