# Abyssal Reliquary: The Fall of Ashen Veil

[← Work Portfolio](../../README.md)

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
