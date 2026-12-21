# Abyssal Reliquary: The Fall of Ashen Veil

[← Portfolio](../../README.md#games) · [Spoiler-free field guide](abyssal-field-guide.md) · [3D screenshots & videos](abyssal-showcase.md)

A keyboard-driven dark-fantasy RPG. Build a character, explore 13 realms, then return to town to turn what you found into better gear and skills.

## Current release

**V11.2.5 · Terminal UI 4 · Offline single-player**

The [itch.io listing](https://whyumadbro.itch.io/abyssal-reliquary-the-fall-of-ashen-veil-sp-mmo) has the Windows ZIP for users with access to the restricted page. Extract it and run `PLAY_WINDOWS.cmd` with Python 3.10 or later. This repo does not host the game.

The terminal build is separate from **Black Tide**, the Godot 3D development preview. The [3D showcase](abyssal-showcase.md) collects screenshots, environment studies, and gameplay clips. The preview is not included in this download. Online multiplayer is not part of the terminal release.

## Earlier build checks

The V10.1 test report records a successful return from a declined trade and a passing profession job test. It also confirms that add-ons with duplicate identifiers were counted once. The V10.1.13 release notes document the removal of redundant package folders.

## What changed

| Area | Result |
| --- | --- |
| **Interface** | Compact terminals show status, the current oath, and the local map. Wider terminals have room for more detail. The keyboard guide shows the keys that actually work. |
| **Progression** | Story bosses scale by realm instead of following the player's level. First-time wins open the next realm and award one-time experience. Boss phases no longer compound stat boosts. |
| **Combat and gear** | Armor HP and mana bonuses persist correctly through save/load. Canceled or unavailable actions no longer give the opponent a free turn. |
| **Reliability** | Fixed landmarks stay in place, damaged saves are handled without being overwritten, all 47 bundled DLC definitions load, and event victories generate one claim report each. |

## What was tested

Scripted runs from a fresh character reached a main ending on Easy and Normal, clearing all 13 realm bosses and five main oaths per run. They used earned gear and levels, not admin boosts. In one controlled Normal comparison, the pacing changes cut extra training fights from **907 to 4**; that number describes the test route, not every player's run.

Targeted tests also covered save/reload, compact and wide terminal layouts, and fixed landmarks across 2,500 map seeds. Native Windows launch, the highest difficulties, all alternate endings, and every optional DLC quest are not fully verified.

## Related pages

- [Spoiler-free character options, NPCs, and early missions](abyssal-field-guide.md)
- [Portfolio development timeline](../development-timeline.md)
