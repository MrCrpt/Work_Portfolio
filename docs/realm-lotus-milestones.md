# Profaintane Realm OS + BT Lotus: project history

[← Portfolio home](../README.md) · Status snapshot: December 19, 2026

## Where it started

The project began with two ideas: a desktop environment with clear control over system actions, and a co-pilot that could explain the system without becoming its administrator. The Realm design records describe three rules: deny by default, audit requests, and route privileged actions through one controlled path. Lotus was designed to observe and suggest; the user keeps the controls.

The earliest build milestone documented here is April 2026. Dates refer to recorded project work, not Git commit dates.

| When | Milestone | What changed |
| --- | --- | --- |
| April 27, 2026 | Realm Core command registry | Core read and wrote files, listed commands and registered a supported operation after a clearance check. New entries could only select behaviour already implemented in Core. |
| May 2026 | Realm V8 and Armor | The Windows-hosted Armor desktop and the native BIOS/ISO work were treated as separate tracks. The early Armor repair report recorded successful source and packaged launches. |
| July 27, 2026 | Lotus 0.2.2 | The wake-recovery build passed 27 tests and a live integration run with a temporary audit trail. A spoken wake phrase still needed confirmation. |
| August 1, 2026 | Lotus Desktop 0.3.0 | Local enrollment, sign-in and audio controls reached the desktop. The build report records 39 passing tests and a generated speech sample transcribed offline. |
| August 12, 2026 | Native Realm 3.0j | The kernel and ISO built from clean sources. The image passed the Multiboot2 check, and the QEMU console returned help text in response to a command. |
| August 2026 | Lotus design and browser prototypes | Lotus took shape as a governed assistant. Browser-side experiments explored how to present page context and suggestions without handing the assistant unrestricted control. |
| November 2026 | Focus returned to the platform | Development narrowed back to Realm, Lotus, and their software tools. The game projects were kept separate. |
| November 25, 2026 | Lotus Observer 0.1.0 | Core and the standalone client both produced read-only briefings. With the local knowledge seed removed, both reported limited capability and performed no action. |
| December 2026 | Project Desk and desktop recovery | Project Desk v1 supported organizing the workspace. Lotus Desktop 0.5.x restored the local launcher and tested the existing Qwen3 8B model. |
| December 2026 | Hosted 0.6–0.7 and native 3.1a | Realm and Lotus gained a shared launch flow. The hosted build added spoken briefings and system monitoring. The native image booted in an emulator. |
| December 17, 2026 | Hosted 0.8.0–0.8.1 | Realm and Lotus ran together with offline chat, speech tools and reminders. Badge and camera prompts were removed in favor of a conventional sign-in. Voice mode was optional after sign-in, not a form of authentication. The native 3.1b milestone was also reported booting in a virtual machine. |
| December 17, 2026 | Hosted 0.9.0 | The Windows build was reported running with a black, gold and red glass-style UI, Lotus Grom integrated with Core, local Qwen3 8B chat, spoken briefings, reminders, a local model manager and hardware monitoring. |
| December 17, 2026 | Hosted 1.0.0 local build | The Field Library opened offline guides, a searchable atlas and an encyclopedia. Code Studio saved and reopened a draft, kept multiple tabs open and cleared the editor on lock. |

## Where it stands

**Windows Hosted 0.9.0** established the desktop baseline. The build record reports **121 automated tests**, **14 hosted integration checks**, and successful offline AI conversations. These results were reported in the local build handoff; this portfolio does not independently reproduce them.

**Hosted 1.0.0** passed 14 integration checks. Testing with a temporary account covered all seven Field Library and Studio tabs. The access tests covered three permission levels, denied writes, code revocation and recovery. The atlas contains 317,487 Canadian place records within a worldwide index of 551,687. The reader also opened a local encyclopedia article. Coverage is suitable for reference, with no street routing or live navigation.

**Earlier package series.** The separate Windows Hosted 1.3.1 package report records 22 IDE views and five shell views passing their rendering checks. Both packaged interfaces opened, responded and closed normally. That version belongs to an earlier packaging series.

**Native Realm** is a separate development track. Booting an image in a VM is not proof of a physical-hardware boot, and it does not mean the Windows-hosted Lotus experience runs on native Realm. Neither is marked complete here.

## Restoring the Windows build · December 17, 2026

A restored working copy reached the Windows sign-in screen and passed **123 automated tests across 18 suites**. All eight shell routes opened, refreshed and returned home. The 14 hosted checks included handling missing knowledge, a broken audit trail and denied operations. The desktop test signed in with a temporary account, retrieved an offline passage, opened multiple drafts and checked the editor after locking. A separate smoke test generated a spoken phrase and ran it through local speech recognition. The local model also generated a short inventory note, and the desktop locked successfully afterward. This used generated audio, not a live microphone and speaker conversation.

## Native glass desktop and QEMU · December 19, 2026

The native 32-bit BIOS image now has a separate desktop review build. It replaces stacked red frames with a graphite glass layout, fits headings inside their panels, and uses the same panel bounds for painting and pointer hit testing. It also reuses emblems from the original illustrated boot and Grom concepts.

**Verified in QEMU 11.2.0:** the image booted to a 1024×768 guest framebuffer. Keyboard editing worked after the desktop handoff. The built-in PageStats tool mounted and ran, the audited read-only FAT32 fixture passed, and the terminal returned help. This is an offline VM test, not a physical-hardware, UEFI, or installer release. Terminal command results in this check were verified through the guest serial console.

**Design direction, not a shipped feature:** a glass workspace whose moving nodes correspond to actual files and registered tools, with BT helping the user navigate through existing audited routes. The native candidate does not run the Windows-hosted BT model or expose the host filesystem.

### Workspace R2: visible diagnostics

![Actual QEMU guest framebuffer showing the R2 desktop, PageStats counters, and terminal result](images/profaintane-workspace-r2-qemu.png)

*Captured from the actual 1024×768 guest in QEMU 11.2.0. The memory figures are one test run’s snapshot, not host measurements.*

- The top authority banner was removed from the desktop. The change was visual only; policy remains visible in Insights and Core protections are unchanged.
- PageStats now displays total, used, and free pages from the last audited status check. QEMU testing verified the card moved from idle to awaiting status, showed the recorded counters, and returned to idle after Stop.
- The terminal now shows the last command's result without retaining its text. The live test verified both success and unknown-command outcomes on screen.
- The native image still boots in legacy BIOS mode. Valid and corrupt read-only FAT32 fixtures were checked in separate emulated boots; physical hardware and BT-assisted file navigation remain unverified or unimplemented.

### Kinetic interfaces: native R4 and Event Horizon

**Native R4 — verified in QEMU 11.2.0.** The orbital tool grid is larger than R3's. In the 1024×768 guest, the motion remained inside the reviewed redraw area while the surrounding text stayed stable. Mouse selection of PageStats and IDE, pause and resume, real PageStats results, terminal outcomes, and the audited read-only FAT32 fixture passed. Selecting a node does not launch an external tool.

![Actual native Profaintane R4 guest framebuffer showing the orbital tool grid](images/profaintane-r4-native-hud.png)

**Event Horizon — Windows-hosted design preview.** This separate Qt visual study combines a faceted neon-pink lotus with orbital navigation and a metadata inspector. Mouse and keyboard selection, filtering, reduced motion, and compact layout passed preview checks. It uses synthetic records. It is not connected to an owner session, does not execute commands, and does not replace the BT launcher.

![Event Horizon Windows-hosted design preview with its faceted lotus and demo inspector](images/event-horizon-hosted-preview.png)

## Next milestones

- [ ] **Repeatable offline demo:** Cold-launch Realm and Lotus, sign in, ask for a spoken system briefing, then ask a follow-up with networking off. Record what works and what still needs hardware testing.
- [ ] **Safer local document work:** Verify that Lotus can read a user-selected file, propose a change, and save only to an approved location, with changes visible to the user.
- [ ] **Offline distribution** — Verify the larger reference downloads and repeat the lookup tests from a restored copy.
- [ ] **Native hardware bring-up:** Document a physical boot test separately from the Windows demo. Track native AI as its own milestone.

This repo documents progress; it is not a source distribution or download page.
