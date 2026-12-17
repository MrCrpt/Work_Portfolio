# Developer tools and playable prototypes

[← Portfolio home](../README.md) · [Development timeline](development-timeline.md)

## OpiumMalice Forge Command Center · July 2026

**Why:** A growing game workspace needed a way to find projects, tell development tracks apart, and flag cleanup candidates without moving files automatically.

**What was packaged:** A Windows-first C# desktop prototype with project discovery, inventory, build profiles, validation, backup support and an audit trail. The package report records syntax and configuration checks plus archive integrity validation. It does **not** establish successful Windows compilation or a full desktop test.

**Next proof:** Compile and run it against a sample workspace, review a sorting recommendation, and verify that the source project stays unchanged.

## Abyssal Reliquary · December 2026

**Why:** Keep a playable RPG as a behavioral reference while designing a separate 3D version.

**What ran:** The Python terminal build V11.2.5 was reported launching, creating a character, reaching gameplay, and saving. The repair pass addressed map placement, quest rewards, inventory actions and add-on loading. Its report lists 21 regression groups passed and 2,500 map-generation seeds checked. Those checks do not cover the full campaign.

**Separate 3D track:** Unity 6 and an over-the-shoulder camera were chosen as the direction for the remake. The terminal playtest is not proof of a playable Unity build.

## BT Lotus Project Desk · December 2026

**Why:** Recover a usable development workspace before trying to extend the assistant.

**What was delivered:** A project organization toolkit and a subsequent Lotus Desktop 0.5.x repair pass. The local model test and shared launcher work led into the [Realm + Lotus hosted milestones](realm-lotus-milestones.md).

## AbyssalMaliceEngine Studio

The June 17, 2026 verification recorded seven passing tests, an engine self-test and a desktop smoke run. The tool guides users through building and correcting C++ projects. A July 18 package check covered project metadata, package manifests, safety checks and the release self-test.

## OtoskhaValiumPrada 1.0.1

The July 19, 2026 Windows launch patch added visible startup diagnostics. The packaged workstation opened from its portable folder. The team recorded 44 passing regression tests, 150 checks over ten integration runs, and a walkthrough of all 12 tabs that exited normally.

## Delta4Bravo

The Phase 3 changelog records storage and identity working together under the same access rules. A clean build passed 127 host assertions and all 20 required test categories. The earlier virtual firmware check also passed again, with 21 host checks and 28 firmware checks. These are component and emulator results.


The [phase history](delta4bravo.md) follows those checks through phase 16 and explains why phase 17 remained blocked.

## monarh · July 13, 2026

Nine Windows C++ release targets built and all nine CTest cases passed. A separate review checked the syntax of 29 Python files. The desktop test opened a node editor with seven nodes and six connections. The v0.3 package passed verification and a simulation run. The syntax, interface and simulation checks each covered a different part of the tool.

## Game performance recorder · December 17, 2026

The Windows recorder samples processor load, memory use and NVIDIA sensor readings. A player can mark a slowdown and save the surrounding samples for comparison. A first run saved 63 samples and closed normally. An in-game capture is still needed to test whether a marked slowdown lines up with a resource limit.
