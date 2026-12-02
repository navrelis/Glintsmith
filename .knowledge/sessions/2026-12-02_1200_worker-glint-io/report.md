# glint-io: Glintsmith 2.2.1, config check off the render thread (TickMender lead #30)

Base: `60ee3b3` (mc/1.21.1). The installed `glintsmith-2.2.0-1.21.1-fabric.jar` has SHA-256 93b7eb6f…146b00, the hash
origin/dev fdceb46 records for CurseForge file 9387135, built in worktree mc-1.21.1 at 60ee3b3. Branch reset to it.

Done (commit `a856d1d`):
- `ConfigManager`: tick() only reads an AtomicBoolean and reloads (load() on the render thread as before). New
  startChecker()/stopChecker(): one daemon thread "Glintsmith config checker", readAttributes every 1000 ms (= 20 ticks).
  Own writes ignored: load/save bump a stamp generation and clear the flag; a check that overlapped one is dropped.
- `GlintsmithClient`: startChecker() in init() (client entry only, so nothing on a dedicated server), stopChecker() in
  onClientStopping (all three loaders forward it).
- `ConfigTest`: 2 tests adapted, 3 new (tickDoesNoFileSystemCall, ownSaveAfterADetectedChangeCancelsThePendingReload,
  checkerThreadFindsAChangeAndStopsCleanly).
- `gradle/shared.properties` 2.2.1; CHANGELOG 2.2.1 entry, 2.2.0 heading dated 2026-10-31 (upload date).
- `cd fabric; ./gradlew --no-daemon build`: exit 0, ConfigTest 44/44, all 47 suites failures="0".
  Jar `fabric/build/libs/glintsmith-2.2.1+1.21.1-fabric.jar`, SHA-256 bb31064da281749315eb77ebe01e2812b85216d2f5c6b1bd12c3405b874912fb.

In-game (NytheriaDevelopment, game.lock taken 12:09, released 12:14):
- Old jar -> `mods_backup/2026-12-02-glintsmith/`, new jar installed as `mods/glintsmith-2.2.1-1.21.1-fabric.jar` (left in).
- `perf_client.py run script --script glint_reload.json --profile owner --label glint_io`: startup ok, script ok clean,
  settings restored and verified. Result `.dev/perf/runtime/client/results/20261202-121128-owner-script-glint_io`.
- Config edited from outside at 12:12:09.66 (#D088FC -> #30FF30); latest.log `[12:12:09] [Render thread/INFO]:
  glintsmith.json changed on disk, reloading.` shots/before.png purple outline + glint on the sword, shots/after.png
  green outline. Config restored byte-identical afterwards.
- spark (all threads, 4 ms, 42 s): Render thread has 0 samples of readAttributes/GetFileAttributes/Files.*; the only
  Glintsmith config frame is ConfigManager.tick > load 4 ms (the reload). readAttributes runs on "Glintsmith config
  checker" (24 ms busy of 42 s). Profile + parse: side-session-notes/…/glint-io/.

Open points:
- GlintTextures' getLastModifiedTime/size (changedOnDisk) is not periodic: it runs only inside onConfigChanged, i.e. at a
  reload or a save, where the reload already reads files on the render thread. Left unchanged.
- Not done here: neoforge/forge builds (only Fabric is released), upload-checklist, tag. This report commit belongs on
  the dev line (mc/1.21.1 keeps no session reports); drop it when merging the fix.
- No background tasks left running.
