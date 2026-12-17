# Abyssal Reliquary: The Fall of Ashen Veil

[← Work Portfolio](../../README.md) · [Spoiler-free field guide](abyssal-field-guide.md)

A dark-fantasy terminal RPG with a prologue, equipment and quest progression, and 13 realms. The Python terminal build is separate from the planned Unity adaptation.

## December 17, 2026 · Terminal campaign repair

I ran the main campaign from a fresh character to an ending on **Easy and Normal** using scripted gameplay. The runs used earned levels, gear and rewards, without admin boosts. Both cleared **13 of 13 realm bosses and all five main oaths**. Save/reload, all three side oaths and event-boss reporting were also checked; late-game side and event checks used separate QA checkpoints.

| What the playtest found | What changed |
| --- | --- |
| Story bosses scaled so sharply with character level that grinding did not make the campaign reliably winnable. | Story bosses now scale by realm. Defeating one opens the next realm, while existing level-based access still works. |
| Some phase bonuses compounded across phases. | Each phase now applies its modifier to the boss's original stats. |
| The Easy selection fell back to Normal, and invalid keys could trigger default actions. | Easy is respected. Invalid keys in movement, action, quest, combat and save menus no longer trigger unintended actions. |
| One event-boss victory could create duplicate claim reports. | Each victory now creates one report, with a unique filename. |

Earlier repairs still pass: protected map landmarks across 2,500 generated maps, malformed-save handling, quest and movement checks, and loading all 47 bundled DLC definitions.

## What remains

The main story is finishable, but the late-game difficulty spikes still warrant another balance pass. The scripted Normal run needed substantial training. This was not a completionist run: alternate endings, every DLC quest and native Windows launch remain unverified.

This page is a development report. It does not distribute source code, builds, saves or raw logs.

## Release Polish 3 · Player experience pass

The campaign was finishable after Repair 2, but finishing it still meant repeating the same fights for too long. A first victory over a realm boss now grants one-time campaign experience. The reward helps close the gap before the next realm without increasing repeat boss rewards.

| Area | Improvement |
| --- | --- |
| **Pacing** | One-time story boss rewards help keep the campaign moving. A controlled before/after Normal run went from 907 added training fights to 4. Other routes or player choices can differ. |
| **Readability** | The dashboard adapts to terminal width. Smaller windows show vital stats, the current oath, and recent actions without the wide layout. |
| **Character builds** | Equipment links directly to skills and stat points. Gear HP and Mana now carry through rest, combat, and save/load; equipping checks the level requirement. |
| **Combat controls** | A canceled selection, empty potion menu, or unaffordable skill no longer gives the enemy a free turn. |

**Verification:** Four fresh-character campaign runs (one Easy, three Normal) reached a main ending, clearing all 13 realm bosses and five main oaths in each run. Targeted regressions covered terminal widths, wide characters, equipment resource caps, save/reload, and combat menu behavior. Windows launch, higher difficulties, and exhaustive optional content remain separate QA work.

## Terminal UI 4 · Single-player download

The terminal layout now puts the local map beside character status and the active oath on common window widths. Smaller terminals stack the panels. The interface shows health and mana meters, accurate keyboard hints, and earned milestones. Plain output is available with `NO_COLOR`.

The Windows launcher ZIP is available from the [itch.io listing](https://whyumadbro.itch.io/abyssal-reliquary-the-fall-of-ashen-veil-sp-mmo) for people who already have access to that restricted page. It requires Python 3.10 or newer. Both scripted main campaign routes still passed after the interface changes. The download remains **offline single-player**.
