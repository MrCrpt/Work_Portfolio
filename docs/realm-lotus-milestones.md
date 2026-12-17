# Profaintane Realm OS + BT Lotus: project history

[← Portfolio home](../README.md) · Status snapshot: December 17, 2026

## Where it started

The project began with two ideas: a desktop environment with clear control over system actions, and a co-pilot that could explain the system without becoming its administrator. The Realm design records describe three rules: deny by default, audit requests, and route privileged actions through one controlled path. Lotus was designed to observe and suggest; the user keeps the controls.

The earliest build milestone documented here is May 2026. Dates refer to recorded project work, not Git commit dates.

| When | Milestone | What changed |
| --- | --- | --- |
| May 2026 | Realm V8 and Armor | The Windows-hosted Armor desktop and the native BIOS/ISO work were treated as separate tracks. The early Armor repair report recorded successful source and packaged launches. |
| August 2026 | Lotus design and browser prototypes | Lotus took shape as a governed assistant. Browser-side experiments explored how to present page context and suggestions without handing the assistant unrestricted control. |
| November 2026 | Focus returned to the platform | Development narrowed back to Realm, Lotus, and their software tools. The game projects were kept separate. |
| December 2026 | Project Desk and desktop recovery | Project Desk v1 supported organizing the workspace. Lotus Desktop 0.5.x restored the local launcher and tested the existing Qwen3 8B model. |
| December 2026 | Hosted 0.6–0.7 and native 3.1a | Realm and Lotus gained a shared launch flow. The hosted build added spoken briefings and system monitoring. The native image booted in an emulator. |
| December 17, 2026 | Hosted 0.8.0–0.8.1 | Realm and Lotus ran together with offline chat, speech tools and reminders. Badge and camera prompts were removed in favor of a conventional sign-in. Voice mode was optional after sign-in, not a form of authentication. The native 3.1b milestone was also reported booting in a virtual machine. |
| December 17, 2026 | Hosted 0.9.0 | The Windows build was reported running with a black, gold and red glass-style UI, Lotus Grom integrated with Core, local Qwen3 8B chat, spoken briefings, reminders, a local model manager and hardware monitoring. |

## Where it stands

**Windows Hosted 0.9.0** is the primary prototype. The build record reports **121 automated tests**, **14 hosted integration checks**, and successful offline AI conversations. These results were reported in the local build handoff; this portfolio does not independently reproduce them.

**Native Realm** is a separate development track. Booting an image in a VM is not proof of a physical-hardware boot, and it does not mean the Windows-hosted Lotus experience runs on native Realm. Neither is marked complete here.

## Next milestones

- [ ] **Repeatable offline demo:** Cold-launch Realm and Lotus, sign in, ask for a spoken system briefing, then ask a follow-up with networking off. Record what works and what still needs hardware testing.
- [ ] **Safer local document work:** Verify that Lotus can read a user-selected file, propose a change, and save only to an approved location, with changes visible to the user.
- [ ] **Canada-first reference library:** Assemble searchable offline reference material and maps, with source, license, version and update notes. Expand coverage after the first collection works offline.
- [ ] **Native hardware bring-up:** Document a physical boot test separately from the Windows demo. Track native AI as its own milestone.

This repo documents progress; it is not a source distribution or download page.
