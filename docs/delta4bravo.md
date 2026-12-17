# Delta4Bravo · From command checks to recovery tests

[Portfolio](../README.md) · [Developer tools](developer-tools.md) · [Timeline](development-timeline.md)

**Last verified phase — 16.** The first 16 phase reports record successful builds with strict warnings enabled. Phase 17 passed several hosted checks, but the release process stopped when deployment evidence was missing.

## What the tests exercised

Each count comes from one phase report. Later phases can repeat earlier checks, so adding the counts would overstate unique coverage. These tests used host software and simulated adapters. Physical-device results require separate evidence.

| Phase | Host assertions | What the report verified |
| --- | ---: | --- |
| 01 | 66 | Checked the interface contract between components and the freestanding C11 build. |
| 02 | 133 | Rejected malformed messages, duplicate endpoints and disabled endpoints. Rolled back invalid configuration. |
| 03 | 127 | Enforced read-only storage and quotas. Recovered interrupted transactions and denied expired sessions. |
| 04 | 180 | Ordered service startup, detected dependency cycles and limited restart attempts. |
| 05 | 240 | Rejected duplicate devices, mismatched drivers and conflicting claims on exclusive resources. |
| 06 | 192 | Denied unauthorized destinations and enforced limits on connections and buffering. |
| 07 | 294 | Checked manifests, recovered interrupted updates and refused corrupt snapshots. |
| 08 | 247 | Detected corruption and breaks in audit sequence. Protected existing evidence from deletion. |
| 09 | 240 | Checked offline maps and repeatable routes. Kept partial location input from becoming a valid fix. |
| 10 | 242 | Bound grants to their recipient and capped program output. |
| 11 | 278 | Rejected self-approval and attempts to reuse expired or spent approvals. |
| 12 | 242 | Checked repeatable builds, captured emulator results and cancelled timed-out work. |
| 13 | 350 | Required commands to use the adapter interface. Checked unknown commands and the audit information shown to the user. |
| 14 | 235 | Exercised narrow terminals and verified that states remained distinguishable without colour. |
| 15 | 259 | Checked input focus, multiple displays, scaling, high contrast and reduced motion. |
| 16 | 273 | Generated audit incidents, exercised cached data during network failures and checked that telemetry excluded location. |

## Why phase 17 stayed open

Both Windows and WSL recorded 283 passing assertions. The C11 contract, address and undefined-behaviour sanitizers, and leak checks also passed. The virtual firmware test distinguished a signed image from an unsigned one.

The release check still refused to proceed. A physical boot, independent recovery media, revocation distribution and timestamp evidence remained outstanding. A future release record needs to document those outcomes independently of the emulator run.
