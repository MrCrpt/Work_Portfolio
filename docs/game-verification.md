# Game prototype checks

[Portfolio](../README.md) · [Development timeline](development-timeline.md)

The [production notes](game-production.md) follow the earlier Windows Trilogy, the three Cold Relay prototypes and the artwork checks behind several builds.

## December 24, 2026 · Private Windows game demos

| Project | Automated verification |
| --- | --- |
| [Abyssal Reliquary: Black Tide](games/abyssal-reliquary.md#black-tide--3d-development-update-december-24-2026) | 94 native checks of the packaged resources, opening and physical traversal/save recovery, plus successful release executable startup. |
| [RUN!!! OR FIGHT V14](games/run-or-fight.md) | 730 integrated native assertions across 21 tests; 33 additional release-runtime companion assertions; successful relocated release executable startup. |

Both are private Windows development packages, not public releases. Automated checks establish the tested behaviors, not final graphics quality, every possible game path, or release readiness.

## December 24–25, 2026 · Later package and source checks

| Project | Verified scope |
| --- | --- |
| [Abyssal Reliquary: Black Tide](games/abyssal-reliquary.md) | Updated private Windows launch and 26 native packaged checks; newer Chainhold source: 21 native checks and 177 ground support samples; separate optional quest: 39 native checks twice, including combined source. |
| [RUN!!! OR FIGHT V18](games/run-or-fight.md) | Private Windows launch, 68 installed-file checks, 56 release-runtime companion assertions; native suspended course traversal of 2,401 m and eight jumps. |
| [RUN!!! OR FIGHT V19](games/run-or-fight.md) | Official private Windows startup; 597 targeted release-runtime companion checks, 68/68 installed payload checks. |
| [RUN!!! OR FIGHT V20 source](games/run-or-fight.md) | 60 native career and save-compatibility assertions, plus 23 combined actual chapter checks and 4,659 map/collision assertions for the Chapter 2 expansion. Not in the V19 installed build. |
| [RUN!!! OR FIGHT V21 source](games/run-or-fight.md) | 54 native Chapter 3 checks, 2,520 map/collision checks; 43 persistent timed-record checks across both completed courses and save compatibility. |
| [Abyssal latest installed preview](games/abyssal-reliquary.md) | Official Windows startup, 23 actual packed checks, 1,617 prior sidecars audited and 5/5 installed delta hashes verified. Includes Chainhold interiors and Venom Purge. |
| [Abyssal latest source](games/abyssal-reliquary.md) | Six additional settlement interiors (63 checks, 533 supports); two existing optional routes (57 checks), a new physical investigation (30), earlier quest regression (39), and visually reviewed Broken Ophet refinements (21). |

These counts are separate verification suites on specific builds, not a cumulative percentage of game completion.

## Torrak

On August 9, 2026, the first Windows build passed its self-test and a short runtime check after fixes to compilation and map loading. The August 10 report covers the twelfth milestone. A new content check ran alongside the build and runtime tests. The executable started from the project root and closed normally. The campaign work was still at the foundation stage.

## Operation Cold Relay

The August 10, 2026 Windows report records a passing route test, input mapping check and release package review. Both the development and packaged builds opened and closed successfully. Physical controller testing and later chapters remained open.

## MenaceBox 1.4

The release notes record 21 gameplay profiles, 21 sprite manifests and 90 distinct structure sprites checked. All 21 graphical modules and all 21 classic modules passed. A browser test at 1672 × 941 found no layout overflow or console errors.

## Opium Malice

The [project history](opium-malice-devlog.md) separates the terminal, Godot and Windows graphics results. Each test covers a specific build. The complete dungeon and save-resume walkthrough still needs a recorded playthrough.
