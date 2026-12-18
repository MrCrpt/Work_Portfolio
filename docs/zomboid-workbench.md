# Profaintane Zomboid Workbench

**Status:** Private Windows x64 preview · Project Zomboid Build 42 companion

Workbench checks a mod loadout before the game starts, then helps players track down anything missing. It is a separate desktop utility, not an in-game UI replacement, and is not affiliated with The Indie Stone.

## 0.1.2 · Workshop cleanup

- The preview can remove the matching local Workshop folder after an explicit confirmation. It sends players to Steam to unsubscribe; it does not unsubscribe for them.
- The removal path was checked on disposable folders. It has not been verified against a live Steam library. The executable remains a private preview.

## 0.1.1 · Workshop dependency assistance

- The load plan identifies missing Mod IDs and lists each installed mod that requires them, including transitive requirements.
- Open the parent mod's Steam Workshop page to review its Required Items, search the Project Zomboid Workshop by Mod ID, or follow a known Workshop item from a shared profile. Players review and subscribe in Steam; the utility does not subscribe or download on their behalf.
- After Steam finishes, rescan without rebuilding the loadout. A similarly named or unrelated mod does not clear the blocker: the required Mod ID must be present and pass the load-plan checks.
- Profile exports can carry public Workshop item IDs without local folders or raw logs.

## 0.1.0 · First private preview

- Scan local mods and Steam Workshop libraries outside the game. Preview dependency order, duplicates and compatibility warnings before applying defaults with a rollback copy.
- Back up a selected world to a verified ZIP, with the game or server stopped.
- Review a local log summary and migration warnings. Scaffold an original Build 42 Workshop project for manual testing and publication.

## Verification and next steps

Dependency lookup and rescan were exercised in the browser on disposable local fixtures. The Windows x64 executable was built, but native Windows, live Steam subscriptions and a real modded game launch have not been verified. Next: validate with a copied live modpack on Windows. No automatic mod conversion, live save editing, or performance claims.

This page is a development log only. No source, executable, user logs, saves, credentials, or private paths are published here.

[Back to the portfolio](../README.md)
