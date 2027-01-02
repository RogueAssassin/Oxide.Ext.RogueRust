## 4.5.0 — NPC director performance

- **NPC squad upkeep is faster.** `RogueNpcDirector`/`RogueNpcService` tick every second for every active squad (up to 200); both are now excluded from build protection's constants and control-flow steps, same as the scheduler that drives them, instead of paying that cost every tick for no real obfuscation benefit.
- No crash, behaviour, or API change. Update from 4.4.99 whenever convenient.

## 4.4.99 — Stricter build protection

- **Fixes a crash on Linux servers**, seen three times on 4.4.96/97: signal 11 while RogueRust sampled its own memory use, mostly during startup.
- **Build protection is now withheld by default from a MonoBehaviour, a plugin (CSPlugin/RustPlugin) and compiler-generated iterator, async or closure code**, instead of applied to everything and excluded one class at a time as a crash is found. Those are the code Unity, Oxide and Carbon call on their own, outside the extension's own call stack, where this crash happens; protection stays on ordinary synchronous code. scripts\Test-ProtectionPolicy.ps1 checks every protected build against this rule, and against a short list of classes (RogueServerMetrics, RogueProcessInfo and five more) that the rule cannot reach by itself and carry their own exclusion instead.
- Update from 4.4.98.

## 4.4.98 — Startup crash fix

- **Fixes 4.4.97.** The released 4.4.97 could make the server exit as it finished starting, over and over. Build protection had been applied to the new sign code; it is now left out of protection like the other built-in plugins. Update from 4.4.97.

## 4.4.97 — Sign pictures

- New chat command `/sign`: `url <link>` for players, `file <name>` and `list` for admins, with an optional side number for two-sided signs. The picture is resized to the sign.
- Permissions, each granted once: `roguerustsigns.url` (default group), `roguerustsigns.file` and `roguerustsigns.any` (admin group). `any` allows changing locked signs and signs in other players' building privilege.
- Players need permission on the sign and must not be building blocked. Links to the server's own machine or network are refused, also after a redirect. Every picture placed is written to the log with who placed it.
- `data/RogueRust/RogueRustSigns/sign_settings.json` sets the size limit (2 MB), distance, the web hosts players may use and logging. Changes need a server restart.
- Carbon: decoding a picture failed with `IndexOutOfRangeException`, for signs and for new images in the image library. Fixed.

## 4.4.96 — Server metrics

- The extension records server FPS, slowest frame, memory, garbage collections, entities, players, sleepers, queue, network traffic and each plugin's hook time, and keeps the last hour.
- New command `roguerust.metrics <after>` returns them as one line of JSON, at most 300 samples a reply, for HighPop's Performance page. It is for the server console, RCON and administrators.

## 4.4.95 — Console commands

- Plugin commands marked for the console now work when typed into F1, the server console or RCON. The game turned them away as unknown before, so only chat and `roguerust.exec` worked. Each command keeps the permission it had.

## 4.4.94 — Moving cores and upper floors

- Structures can put the core in a different enclosed cell each time, without fewer doors on the way in, and flip the floor plan.
- The core can be on any of four storeys, walled in by the rooms around it and reached up locked ladder hatches.
- About half the shotgun traps face a plain wall instead of a doorway, outer walls first and some upstairs, so blowing a way in can meet one.
- No shotgun trap stands in or beside the room of another on the same storey.
- Structures can be up to four storeys. Roof turrets are never higher than the second storey, so they can be shot from the ground.

## 4.4.93 — Scientist loot backpacks

- A newer scientist that dies now drops its loot in a backpack where it fell. It is the same loot its corpse held, so nothing is lost by there being no corpse.

## 4.4.92 — Load and unload lines

- Every RogueRust plugin writes the same line when it is loaded and another when it is unloaded, naming the config, data and language files it has. Plugins no longer write their own.
- **The game's newer scientists leave no corpse.** Killing a heavy one with explosives could disconnect every player nearby with "Bone arrays are different sizes". They now play their death animation and are removed, so they drop no loot.
- `Rogue.Npcs.Kinds` tells a plugin what each NPC in a squad is.

## 4.4.91 — NPC squads

- **New `Rogue.Npcs` service** for squads of the game's newer scientists. A plugin describes a squad once; it appears when a player is near, is put away when nobody is, and strays are sent back to their places. Dormant squads wait to be woken.
- `RefreshNavigation` has the game rebuild its navigation around something just built.
- One server-wide limit (40 by default), spawning spread over several seconds, and a plugin's NPCs removed when it unloads.

## 4.4.90 — Steps to the front door

- **Raid base entrances get foundation steps** wherever the doorstep is more than 0.25 m above the ground. Before, nothing was added: the stair piece the builder looked for is not in the current game, and doorsteps up to 0.9 m were left as a jump.
- `StructureRequest.StepUp` now defaults to 0.25 m and `MaxStairHeight` to 1.5 m.

## 4.4.89 — Ten more layouts, guarded doors

- **Ten new structure layouts** (20 in all): U-shape, Windmill, Wedge, Cloister, S-shape, Four towers, Long hall, Hook, C-shape and Comb. Each works at reach 1-4 and room depth 2-4 with the core enclosed and a way in to every room; at the smallest size some shrink towards a plain square.
- **Turrets are placed with thought.** Half of a structure's turrets are now indoor guards that stand against the wall facing a doorway, out of sight until the door is open. The rest are roof sentries: the first watches the entrance and each next one is as far from the others as it can be, so two never share a roof and the approaches overlap. Before, they went on the outer rooms in a random order and could bunch up.
- **Decoy doors.** `StructureRequest.Decoys` (0-4) adds doors into side rooms that are not on the way to the core; each has a trap facing the door and a box (`StructureTier.Decoy`). They never change the one way in.
- **Tougher doors deeper in.** Doors between the entrance and the core door are `StructureTier.Middle`, built from the new `StructureBuildOptions.MiddleDoor` (empty uses `OuterDoor`).
- **Tests:** 552, including every layout and turret count, sentry spacing, and a speed check (2,000 of the largest plans in a few seconds, under 5 ms each).
- **Paired plugin:** RaidBases 1.6.0 (loot counter, breach-cost refund, new layout weights).

## 4.4.88 — Unload cleanup

- **Queued commands are cancelled when their plugin unloads.** `RogueCommandQueueService.ClearOwner` used to remove only the job records, so a job still waiting in the queue, or the one running, kept executing the unloaded plugin's steps and kept that plugin in memory. It now also takes the owner's jobs out of the pending queue and stops the active one, and the plugin-unload cleanup calls it.
- **Skins registered through the skin catalogue are released when their plugin unloads.** Before, only a plugin's own refresh removed them.
- **Tests:** 381.
- **Paired plugin:** Locker 1.3.1 (the guest list scan asks the team and clan question once per owner and player in each pass).

## 4.4.87 — Structure planner and builder

- **New `Structures` service** (`IRogueStructureService`): `Shapes`, `FindShape`, `Plan(StructureRequest, out problem)` and `Build(plan, StructureBuildOptions)`. Plans come from a pure planner (`RogueStructurePlanner`, `RogueStructureShapes`) with no Unity types; the service measures prefab bounds for item setbacks and reads the trap muzzle direction, then builds a few pieces per tick with entity and completion callbacks and cancellation. Nothing built is written to the save file.
- **Shapes:** Square ring, Cross, Fat cross, L-shape, T-shape, H-shape, Octagon, Diamond, Diagonal, Courtyard at reach 1-4 (3x3 to 9x9), room depth 2-4. The core is enclosed, one door leads in from outside, rooms off the path are sealed, and the core can always be reached from outside.
- **Multi-level and terraced structures.** `StructureRequest.Storeys` (1-3) adds sealed upper storeys over some rooms, never the core, with their own walls, floors, boxes (`UpperBoxes`) and roof turrets. `StructureRequest.Elevation` with `TerraceStep` follows sloping ground: cells are grouped by height into rooms, doors only join rooms at the same height, the walls between rooms at different heights are built from both sides, and the plan is refused (with the reason) when the steps would cut the core off. `StructurePlan.Storeys` and `Terraces` report what was built.
- **Entrances and stairs.** `StructureRequest.Ground` lets the planner measure the drop from each doorstep to the ground outside: the way in goes where the drop is smallest, a `Stairs` piece is added outside it when the drop is more than `StepUp` (0.9 m), and entrances higher than `MaxStairHeight` (3 m) are never used, so a base on a cliff edge is turned away or faces the other way. The stair prefab is found by name in the game manifest; if there is none, only low doorsteps are used.
- **Checks.** `TryVerify` rejects a plan whose floors would have terrain through them or whose items would stand under the ground, and every build counts anything that still ended up below the terrain (`StructureBuild.Buried`) and logs it. The default `TerraceHeight` is 3.5 m.
- **Site finder** (`TryFindSite`, `TrySurvey`, `StructureSiteRequest`, `StructureSite`): picks a place using the world, terrain and topology services and physics (water, roads, rivers, cliffs, monuments, rocks, trees, no-build zones, distance from players and bases) and works out the terraces for sloping ground. Physics is called by name because the SDK does not reference that Unity module.
- **Loot service extended (`Loot`):** the built-in loot tables (levels 1-4 in eleven kinds, Prize and Boom) now ship in the extension. `Fill`, `Roll`, `Stock` and `Give` stock boxes from them with optional replacement tables, a shared blocklist (`Block`, `Unblock`, `IsBlocked`; SAM sites and their rockets start blocked) and per-plan blocklists that accept `*` patterns such as `ammo.rocket.*`. RogueRustSkins is asked for skins when it is loaded. `ChooseWeighted` is unchanged.
- **Paired plugin:** RaidBases 1.5.0.
- **UI item pictures** (`ItemIcon`) no longer write `"skinid":0`. The game client fails to build a picture that carries it and disconnects the player, so, like Oxide's own UI, it is left out unless a skin is set.
- **Tests:** 379.
## 4.4.86 — Street lights on the right map, shared map id

- **The street light cache follows the map version.** It was keyed on size and seed only, so a server keeping one seed across Rust updates reused last month's pole positions on the new map (100 of 102 lights were misplaced on the test server). The key is now `size_seed_vNNN`, read from the game's map file name at run time (`Rust.Protocol.save` is a constant and would be baked in at build time).
- **Lights are checked against real poles.** Every fixture needs a native power-pole access point within 6 m. A cache where fewer than 90% pass is rebuilt from the live scene; a fresh scan with at least half on poles has the strays dropped; a scan where most fail keeps everything and warns, so a wrong assumption cannot switch the lights off. The scene scan also ignores prefab assets that are not in a loaded scene. The result is in `rrgrid.status` as `Audit=` and in the log.
- **New `AuditStreetlights`** (`IRogueGridPowerService`): a dry-run scan that lists lamps with no pole and changes nothing. Paired plugin command: `rrgrid.audit`.
- **New `World.MapId`** (`IRogueWorldService`): size, seed and map version, for keying per-map caches.
- **Superseded reference files are deleted** when a newer version of the same size and seed is saved.
- **Paired plugins:** GridPower 2.1.0 (`rrgrid.audit`) and RandoSpawns 2.1.10 (spawn cache keyed on `MapId`; an older cache is regenerated once).
- **Tests:** 181 (map version, audit decision, superseded files).

## 4.4.85 — Lock service for auto lock and team access

- **New `Locks` service** (`IRogueLockService`): `AreAllies` (same Rust team or clan), `TryPlaceCodeLock`, and `ScheduleClose`/`CancelClose` for doors. One shared one-second job closes every waiting door and stops when none are waiting.
- **Paired plugin:** Locker 1.0.0 (auto lock, auto close, team and clan access, settings panel).
- **Tests:** 165 (adds the delay queue).

## 4.4.84 — Default permissions on Carbon

- **Carbon now grants default plugin permissions.** Carbon's `GrantGroupPermission` returns `bool` where Oxide's returns nothing, so the call failed with `Method not found` and no group received anything. The method is now looked up on the running server.
- **A failed grant is retried** at the next load instead of being recorded as done. On Carbon, the permissions already recorded that way are retried once; any already held by a group are left as they are. A permission you had removed from every group would be granted once more.

## 4.4.83 — Rust protocol 2638 building colours, Windows menu quit

- **References refreshed** from the 18 December Rust build (protocol 2638.291.1).
- **Building skins compile and apply again.** Rust replaced `BuildingBlock.customColour` with `colorId` and now takes a player, not a colour, when changing grade and skin. The building service sets an explicit colour afterwards and has a new `Apply` overload that takes the player whose colour choice to use. BuildingManager 1.2.5 needs this release.
- **Windows tooling:** `Q` in the `RogueRust-Windows.cmd` menu now closes it. It only left the inner `switch`, so the menu redrew.
- **Paired plugin:** BuildingManager 1.2.5, which also restores a block's previous colour on undo.

## 4.4.82 — 9 December Rust build and Oxide.Rust 2.0.8024

- **References refreshed** from the 9 December Rust build (release 131693) and Oxide.Rust 2.0.8024, the latest Oxide release. No code change was needed: the DLL builds against them, all 20 plugins compile with no errors or warnings, and a test server started on the build with every plugin loaded and no plugin errors.
- **Paired plugin:** RandoSpawns 2.1.9 no longer rewrites its spawn cache on every unload when nothing changed.
- **Tests:** 160.

## 4.4.81 — Latest Rust and Oxide, safer data writes

- **References refreshed** from the 4 December Rust build (protocol 2637.291.1) and Oxide.Rust 2.0.7994. No code change was needed for the new build: all 20 plugins compile, the test server starts cleanly and every plugin initialises. Rust removed `ItemCraftTask.cancelled`; CraftingController 2.1.8 no longer uses it.
- **Background data writes retry when the file is briefly locked.** A production server logged `RogueRust could not write data file ... schedule.json (The process cannot access the file because it is being used by another process)` once, when antivirus, a backup job or a panel sync held the file open during `File.Replace`, and that save was lost. Background writes now retry up to 3 more times after 20, 80 and 180 ms. Saves made on the game thread do not retry, so they never sleep. A missing file or folder still fails straight away.
- **Paired plugins:** AdminMenu 2.5.16, CraftingController 2.1.8.
- **Tests:** 160.

## 4.4.80 — Fewer false growth warnings, Discord mention guard

- **Memory and thread growth compare lowest readings.** Rust's collector runs rarely (7 times in 2.5 hours on a test server), so the managed-memory reading rises and falls in a sawtooth and a single reading before a collection looked like growth. `roguerust.performance` now compares the lowest reading of the first and of the most recent hour of settled samples (settled = 10 minutes after `OnServerInitialized`). Warns at +256 MiB or +50 threads, and only once there are two full hours of samples.
- **Discord webhooks carry `allowed_mentions` with nothing allowed,** so `@everyone`, `@here` and role mentions in player names or messages are shown as text and never ping.
- **Paired plugins:** EventDirector 1.4.7 (the Cargo Ship spawn is split over two ticks and timed as `cargo-create` and `cargo-spawn`), FuelStackOptimizer 2.1.9 and HeliCrash 1.0.9.
- **Tests:** 160.

## 4.4.79 — Latest Rust and Oxide, SQLite check

- **References refreshed** from the server after the November 18 Rust hotfix #3 (protocol 2636.290.1) and Oxide.Rust 2.0.7912. The Oxide patch only moved injection points in three game methods (including the projectile attack handler behind `OnPlayerAttack`) and added `CanBeSplashed`; RogueRust and the plugins use none of them. Checked: 155 unit tests, the public API check, and all 20 plugins compiling against the new files.
- **SQLite library check.** RogueRust loads the server's own `sqlite3` library by name. If it can't be loaded, for example on a new Linux install, RogueRust now logs one warning at startup, and `roguerust.database` shows `SQLite library: version X loaded` or the reason it is not available.
- **`roguerust.database` is also written to `RustDedicated.log`,** like `performance` and `status`.
- **Tests:** 155.

## 4.4.78 — Windows and Linux

- **Tested on Windows and Linux.** CI now runs the unit tests on Ubuntu as well as Windows, and a release is only published when both pass. The same `Oxide.Ext.RogueRust.dll` runs on both systems.
- **Portable update signature check.** The updater verified the release manifest with `RSACryptoServiceProvider`, which modern .NET supports only on Windows; the first Linux test run caught it. It now uses `RSA.Create` with the same PKCS#1 v1.5 SHA-256 format the release is signed with. Checked against the real signed 4.4.77 manifest.
- **No false growth warnings after a restart.** The memory and thread growth warnings compared against the sample taken when RogueRust loaded, before Rust had loaded the map, so a normal start reported growth (76 to 152 threads, about 1.4 GiB of heap). They now compare against the first sample taken 10 minutes after `OnServerInitialized`.
- **Tests:** 154.

## 4.4.77 — Thread count without the main-thread hitch

- **Stability samples no longer stall the server.** 4.4.76 counted threads with a Windows snapshot of every thread on the machine. On a host running thousands of threads that took over 100 ms, and the stability sample runs on the main thread every 5 minutes (the first sample after start took 127 ms). RogueRust now walks only its own process's threads, which takes about 1 ms. Memory counters were already cheap and are unchanged.
- **Paired plugin:** CustomPlayerMessages 3.1.9. The first join after a load still took about 23 ms in 3.1.8. The cost was Oxide's chat formatter, which `Server.Broadcast` runs on every message and which builds its tables the first time it is used. The plugin now runs the formatter once while it loads.
- **Tests:** 150 (thread count matches the OS, a read costs under 10 ms).

## 4.4.76 — Real process numbers in the performance report

- **`roguerust.performance` and `roguerust.soak`:** working set, private memory and thread count now show real values. On the Rust server's Mono runtime, .NET's `Process` returns 0 for all three, so RogueRust reads them from the operating system: Windows memory counters and its thread list, or `/proc/self/status` on Linux. A value that still cannot be read shows as `unavailable` instead of `0.0 MiB`.
- **Uptime and durations** show whole seconds (`0:24:02`, or `2d 03:04:05`) instead of `00:24:02.9024148`.
- **Soak GC line:** shows one collection count when gen0, gen1 and gen2 are equal, as `roguerust.performance` has since 4.4.73, because Unity's collector is not generational.
- **Slow scheduler runs:** when the scheduler has slow runs, the report names the scheduled job with the slowest run, with its owner and run counts.
- **Thread warning:** Rust itself runs well over 100 threads, so the fixed 100-thread warning would have fired on every server now that the count is real. It now warns only when the count rises by 50 or more across at least 30 minutes of samples.
- **Paired plugins:** CustomPlayerMessages 3.1.8 (the first join after a load no longer takes about 20 ms), AdminMenu 2.5.15 (vanish audit and help text say "vanish" instead of the old module name).
- **Tests:** 148 (OS process values, `/proc/self/status` parsing, `unavailable` display, duration format).

## 4.4.75 — Default permissions by level

- **Permission levels:** `[RoguePermission]` takes a default level: `[RoguePermission(Default = RoguePermissionLevel.Player)]` or `RoguePermissionLevel.Admin`. Without one it stays `None`, which registers the permission and grants it to nobody, as before.
  - **Player:** granted to Oxide's `default` group (every player) and the `admin` group.
  - **Admin:** granted to the `admin` group.
- **Granted once:** each permission is granted the first time RogueRust registers it, then recorded in `oxide/data/RogueRust/permission_defaults.json` and never granted again. A permission you revoke stays revoked through reloads and updates. A permission you had already granted to any group is left as you set it and only recorded. A group that does not exist is skipped.
- **Off switch:** set `Auto Grant Default Permissions` to `false` in that file. Each plugin load logs the permissions it granted, in one line.
- **Paired plugins:** every plugin with permissions declares its levels and needs 4.4.75. Players get: Furnace Splitter, normal removal, Skins basic skinning (`use`, `items`, `craft`, `inventory`, `container`), Building Manager menu, skins and wallpaper, crate reports, and death notices. Everything administrative goes to the admin group, including `roguerustserverrestarter.use`. Opt-outs and rule bypasses are never granted automatically: the DeathNotes `cantsee`, `suppress` and `seeteamonly`, `customplayermessages.hidden`, `buildingmanager.nocost`, `removaltool.override` and `skins.bypassauth`. AdminMenu 2.5.14 and ServerRestarter 2.1.8 stop re-granting their permissions to the admin group on every load.
- **Tests:** 143 (levels, grant once, existing grants and the switch, the record surviving a restart, missing groups).

## 4.4.74 — Fewer disk flushes and smaller UI payloads

- **Data saves:** a save is skipped when the file already holds exactly that content. Plugins save their data on every unload and most of those saves change nothing, but each one still wrote the file and flushed it to disk on the main thread (FurnaceSplitter's unload took about 300 ms). A file edited or replaced outside RogueRust is still overwritten as before; the check compares a content hash and the file's last-write time.
- **UI:** newly created elements leave out zero offsets, as Oxide's own CUI helper does, which saves about 36 bytes per element (around 13% of a full AdminMenu item page). Updates still send every field. Opening or redrawing a panel no longer serializes every element a second time to fingerprint it; the fingerprints are hashed from the document JSON that was already built.
- **World events:** the spawn and kill hooks look up each entity class's event type once and cache it, instead of running six type tests for every entity spawned or killed on the server.
- **GridPower:** the streetlight cache is tied to the map seed (or the custom map), not only its size. A wipe to a new seed at the same size now rebuilds the cache instead of reusing the previous map's streetlight positions. The first start on 4.4.74 rebuilds the cache once.
- **Paired plugins:** AdminMenu 2.5.13 (vanish rebuilt on Rust's native admin invisibility, with a dashboard toggle, persistence, lock access and turret protection; a favourite toggle updates only its star), GridPower 2.0.9 (ladder input hook only while a ladder is held), RemovalTool 2.0.7 (top-down bulk removal, one summary log line per bulk job).
- **Tests:** 138 (data-save skipping, streetlight cache token, UI payload and fingerprints).

## 4.4.73 — Accurate performance report

- **`roguerust.performance`:** working set, private memory and thread count are read separately, so one value the Rust server's runtime cannot provide no longer zeroes the others. The GC line shows a single collection count, because Unity's collector is not generational (gen0, gen1 and gen2 were always equal).
- **Memory warning:** managed memory is the whole server's heap, which is normally well over 1 GiB, so a fixed 512 MiB threshold warned on every server. The warning now appears only when managed memory grows by 512 MiB or more across at least 30 minutes of samples.
- **Reports in the server log:** `roguerust.performance` and `roguerust.status` also write their report to the server log (`RustDedicated.log`). Rust does not log console replies, and some RCON tools cut long ones short.
- **Paired plugins:** Skins 2.3.9 (security fix for the browser box, retargeting and refresh), DeathNotes 2.5.9 (keeps its own copy of hit data), FurnaceSplitter 2.1.9 (move hook only while an oven is looted).

## 4.4.72 — Lighter on the main thread

- **Console:** `roguerust.performance`, `roguerust.status` and the other multi-line `roguerust.*` commands now show their full report. Rust's console keeps only the last reply a command sets, so only the final line used to appear. Plugin commands run from the console through RogueRust keep every reply line too.
- **UI:** updating an open panel no longer copies the previous element fingerprints twice per update.
- **Hot paths left unobfuscated:** the UI document and service, cooldowns, commands, world events, cache, events and the plugin hook interface skip constant and control-flow obfuscation, which re-decoded string literals on every call. Names were never renamed.
- **GridPower:** a map with no power access points is no longer rescanned on every status or lookup call, and a pole pump that meets destroyed access points rebuilds the index at most once a second.
- **World search:** `FindEntities` with a type filter tests each entity type's name once per search instead of once per entity.
- **Skin catalogue:** Steam item definitions are read with members looked up once per type instead of per definition, which shortens catalogue rebuilds at boot.
- **Paired plugins:** FuelStackOptimizer 2.1.7 (startup churn), Skins 2.3.8 (container hook only while auto skin is in use), ServerRestarter 2.1.7 (countdown jobs stop when done), DeathNotes 2.5.8 (cached victim classification).

## 4.4.71 — Configs updated in place, no .bak files

- **Config (plugins):** `SaveConfigIfChanged` no longer copies the old file to `<Name>.json.v<old version>.bak`. The config is updated in place: settings already in the file keep their values and settings new in the release are added. On a version change the log lists the settings that were added (`Configuration updated from X to Y; your settings were kept, 2 new settings added: …`), and a warning lists any existing setting the plugin changed or removed, for example a value corrected because it was out of range.
- `KeepPreviousConfiguration` no longer writes a backup and is marked obsolete; it is kept so plugins built against 4.4.69 and 4.4.70 still load.
- Existing `.bak` files are left where they are; delete them from `oxide/config` once you no longer need them.
- The change report matches keys without regard to case, as the config loader does, and is worked out before the file is written. "Your settings were kept" appears only when no existing setting changed.
- **Config service:** `RogueConfigurationService.Save` replaces the file without a backup name, so it no longer creates, and then deletes, a `<file>.bak` next to it. An owner's own `.bak` file with that name is no longer removed.
- **Paired plugins:** every plugin that read its config with `JObject.ToObject` now uses the plugin's `Config.Settings` (`ObjectCreationHandling.Replace`), so lists in the file replace the defaults instead of being appended to them. AdminMenu 2.5.12 removes the duplicates earlier versions added.
- **Paired plugin fixes:** ServerInfo 1.1.7 adds only the default commands new since your config's version, so a default entry you deleted stays deleted. ServerRestarter 2.1.6 keeps your restart time and warning lists as written, and an old-format config keeps its game tip delay. FuelStackOptimizer 2.1.6 keeps its lists as written; blanks and repeats are skipped when they are read.
- **Tests:** 129 (config change report, including key case, null values, arrays and the shortened list).

## 4.4.70 — Faster GridPower reloads

- **GridPower:** the native access-point index walks the server's entity list instead of searching every Unity object (`FindObjectsByType`), Measured on the test server (93k entities): both find the same 773 access points, in 3.5 ms instead of 225 ms. `ConfigureNativeGrid` reuses an index less than 30 seconds old instead of forcing a rescan, so a GridPower reload no longer rebuilds it twice (once to restore vanilla on unload, once to apply on load). On the test server, unloading GridPower took 352 ms.
- **Tooling:** `Test-Plugins.ps1` / menu P compile-checks plugins against the server's own references (from 4.4.69's tooling commit).
- **Paired plugin:** RogueRustAdminMenu 2.5.11 writes only pending data on unload.

## 4.4.69 — Faster database writes, sturdier images and workshop, config saves only on change

- **Config (plugins):** `RogueRustPlugin.SaveConfigIfChanged(config, serializedConfig, version)` writes a plugin's config only when its content changes, ignoring formatting and number spelling. When the stored `Version (DO NOT CHANGE)` differs, the previous file is first kept as `<Name>.json.v<old version>.bak`. `KeepPreviousConfiguration` does the same for configs kept by the RogueRust configuration service, and that service no longer rewrites a file whose text is unchanged. Every plugin now uses these, so a normal restart writes no config files.
- **Database:** the SQLite connection reuses prepared statements (up to 64 per connection, reset between uses) instead of preparing every statement again. The RogueRustSkins cache rewrite of 6,698 skins took 97.8 ms with 4.4.68 and 39.6 ms now (median of 7 runs on the server's own `sqlite3.dll`).
- **Skins:** the catalogue keeps a fingerprint of what it last saved, so a restart with an unchanged catalogue skips the manifest and SQLite rewrite entirely. The manifest is written on a background thread. A cache write still queued at shutdown is now finished (up to 5 s) before the connection closes; previously it could be dropped.
- **Workshop:** item lookups no longer call `ItemManager` from the thread-pool threads the Steam requests continue on. Items are mapped through tables built on the main thread at startup.
- **Images:**
  - when the server's CommunityEntity gets a new network ID, stored images are moved to it with `FileStorage.Reassign` instead of being downloaded and stored again;
  - transient download failures (connection errors, timeouts, HTTP 408/429/5xx) are retried after 2, 8 and 30 seconds before the image is failed;
  - a request for an image still on its failure cooldown now gets its callback (with no image) instead of never hearing back, and callers waiting on a download that `Clear` abandoned are answered the same way;
  - a `Clear` during the last frame of a download now also stops that image from being stored.
- **Tests:** 121 unit tests, adding statement-reuse correctness and benchmark tests (they run when the server's `sqlite3.dll` is present) and config-comparison tests.
- Paired plugin updates (separate files): every plugin moves up one patch version and saves its config only when it changes, keeping the previous file on a version change. They require 4.4.69.

## 4.4.68 — RogueRustSkins SQLite cache opens again

- **Fix (skins):** the RogueRustSkins SQLite cache (`RogueRustSkins/SkinServiceCache.db`) was opened while the service kernel was still being built, before the database service had started. Every boot failed with `The RogueRust database service is not running`, so cached skins were never loaded from it. 4.4.67 was the first build to log this; before that it failed silently. The skin catalogue now takes part in the service lifecycle: it opens the cache after the database service starts, rebuilds with the cached skins, and closes the connection on shutdown.
- Paired plugin updates (separate files): every plugin moves up one patch version. Each plugin's internal version (written to its config as `Version (DO NOT CHANGE)`) now matches its published version; the previous releases still wrote the version before it. RogueRustGridPower 2.0.5 and RogueRustRemovalTool 2.0.5 also log their real version at startup (2.0.4 reported 2.0.3).

## 4.4.67 — Embedded icons load again; failures are logged

- Built against the 10 November 2026 Rust build and Oxide.Rust 2.0.7900 (the latest release). This build changes no game APIs or Oxide hooks; every game member the extension uses still resolves.
- **Fix (images):** an embedded icon could fail to load with `FileStorage cache contains a null file`. When FileStorage reads back a slot whose row holds no data, it caches the empty entry, and the next read of that slot fails the game's assertion. ImageLibrary checks the same CRC twice while registering an embedded image, so the second check failed. On 4.4.66 the RogueRustDeathNotes NativeGUI icon and the RogueRustHeliCrash alert icon were affected. ImageLibrary now clears such a slot and stores the image again.
- **Logging:** failures that were previously discarded are now written to the Oxide log:
  - the RogueRustSkins SQLite cache failing to load or save (previously sent to `System.Diagnostics.Trace`, which Oxide does not show);
  - a queued command's completion callback throwing;
  - the scheduler failing to dispatch a due job;
  - stability sampling failing (logged once);
  - the asset store failing to flush on unload.
- Paired plugin updates (separate files): every plugin moves up one patch version after compiling cleanly against this build. RogueRustAdminMenu 2.5.6 and RogueRustEventDirector 1.4.2 compile without warnings; RogueRustRandoSpawns 2.1.4 takes its cache version from one constant.

## 4.4.66 — Rebuilt for the November 2026 Rust update

- Rebuilt for the November 2026 Rust update; FileStorage.Store signature change.
- **Fix (images):** the update replaced `FileStorage.Store(data, type, entity, numID)`, `Get(crc, type, entity, numID)` and `Remove(crc, type, entity)` with slot-addressed calls `(entity, part, ...)`, so every embedded or downloaded image failed with `Method not found` (for example RogueRustHeliCrash `OnServerInitialized`). ImageLibrary now stores each PNG with `StoreByCrc` (slot = CommunityEntity + CRC) and reads and removes it from that slot. Image IDs are still the CRC, so `images.json` is unchanged; images saved under the old layout are detected as missing and stored again on first use.
- **Dictionaries:** `DeathNotesNames` adds `Bird Flock` and `Seagull Group` → `Seagulls`, the two animal types added in this update.
- **Tests:** `GameReferenceTests` resolves every game method and field the extension's IL uses against `References/`, so the next signature change fails the tests instead of the server. 110 unit tests.
- Paired plugin updates (separate files): RogueRustHeliCrash 1.0.4, RogueRustDeathNotes 2.5.4, RogueRustAdminMenu 2.5.5 and RogueRustBlueprintManager 2.1.3.

## 4.4.65 — Halloween DeathNotes names

- **Dictionaries:** `DeathNotesNames` adds `Frankenstein Pet` (the Halloween pet built at a Frankenstein table), `Bandit Guard`, and `Crabs` → `Crab`, so the game's crab class name no longer shows as "Crabs".
- Paired plugin update (separate file): RogueRustDeathNotes 2.5.4 recognises the Frankenstein pet as a killer and victim, with `{owner}`, and stops reporting crabs, jellyfish, bandit guards and other unlisted animals and human NPCs as unknown.

## 4.4.64 — Unreadable config files are kept

- **Config files:** when a config loaded through `LoadConfiguration` cannot be read (for example after a typo), the file is copied to `<name>.json.invalid` before the defaults are written. Previously the defaults replaced it and every setting was lost.
- Paired plugin updates (separate files): every plugin that reads its own config now does the same. RogueRustRemovalTool 2.0.3, RogueRustAdminMenu 2.5.4, RogueRustSkins 2.3.3, RogueRustBuildingManager 1.2.0 and RogueRustEventDirector 1.4.1 also carry fixes from a line-by-line review.

## 4.4.63 — Building service

- **New service `Rogue.Buildings`** (`IRogueBuildingService`): finds the building a player means (the block they are looking at, otherwise their tool cupboard's), checks cupboard authorisation, collects a building's blocks, works out what a grade change costs using the game's own prices, takes that cost all-or-nothing and reports what is missing, gives refunds, and applies grade, skin and colour changes through the game's own call. Plugins queue the per-block work with `Workloads.Batch`.
- **`RogueBuildingGrades`:** grade numbers, display names, parsing of names such as `stone`, `hqm` and `armored`, and cost rounding.
- **Tests:** 105 unit tests, adding grade parsing, stepping and cost rounding.
- Paired plugin updates (separate files): the new RogueRustBuildingManager 1.0.0, RogueRustSkins 2.3.2 (hands structure skinning to it) and RogueRustServerInfo 1.1.2.

## 4.4.62 — Plugin config and data attributes, DeathNotes names, HeliCrash icon

- **Fix (config and data files):** `[JsonProperty]` and `[JsonIgnore]` on plugin classes are now honoured by `LoadConfiguration`/`SaveConfiguration` and `LoadData`/`SaveData`. Oxide compiles plugins against its own merged copy of Json.NET, so the extension never saw those attributes: files were written with member names, a setting typed under its documented name (for example `"Disable Vanilla Spawns": true` in RogueRustEventDirector) was silently discarded on the next load, and ignored members were written out. Existing files still load, because a renamed member also accepts its old member-name key; they are rewritten with the declared names on the next save. Once rewritten, a file is not readable by 4.4.60 or earlier.
- **Config files:** saved lists now replace a class's built-in defaults instead of being appended to them.
- **Icons:** `Icons/RogueRustHeliCrash.png` is embedded for the RogueRustHeliCrash on-screen alert.
- **Dictionaries:** added `DeathNotesNames` (display names for the killers and victims the original Death Notes shipped with: animals, NPCs, traps, turrets, vehicles), `DeathNotesWeaponNames` and `DeathNotesAttachments`.
- **Dictionaries:** `DeathNotesWeapons` gains about 85 prefab aliases: held tools and guns, RPG, MLRS, mortar, cannon and siege projectiles, molotov, bee and flashbang grenades, modular cars, bikes and snowmobiles.
- **Tests:** every embedded dictionary is loaded and checked, and the attribute handling is covered. 82 unit tests.
- Paired plugin updates (separate files): RogueRustDeathNotes 2.5.3, RogueRustEventDirector 1.3.2, RogueRustHeliLeashControl 2.1.3, RogueRustServerInfo 1.1.1, RogueRustFurnaceSplitter 2.1.3, RogueRustHackableCrateTracker 2.1.1, and the new RogueRustHeliCrash 1.0.0. 4.4.61 was a test build and was not released.

## 4.4.60 — Stability release

- **Plugin unload:** each cleanup step (events, network, image callbacks, cache, commands, UI, workloads, scheduler, HTTP, database) is isolated, so a failure in one can no longer leave an unloaded plugin's timers, requests or UI alive in the others.
- **HTTP:** a POST or PATCH is no longer replayed after a timeout or 5xx unless the caller supplies a retry policy, because the server may already have acted on it (for example a webhook message sent twice). 429 responses still retry for every method. A date-form `Retry-After` is capped at five minutes like the seconds form.
- **Database (MySQL and custom providers):** argument errors, a missing provider and unregistered connections are not retried and do not count against the circuit breaker.
- **Events:** removed a race where a subscription added while its event group was being emptied could be lost.
- **Updater:** the "check in progress" flag is always cleared, so one failed check cannot disable later ones.
- **Caches:** expired entries in the image byte cache are swept with the main cache.
- **SDK:** `SaveDataInBackground(key, value)` on `RogueRustPlugin` snapshots on the game thread and writes on a worker thread, for periodic and dirty-flag saves.
- **Tests:** 68 unit tests, adding events, the in-process network bus and HTTP retry decisions.

## 4.4.59 — Shared scheduler timer, indexed entity queries, sliced pathfinding

- **Scheduler:** every job is now driven by one shared timer and a due-time heap instead of one system timer per job. Cancelling or rescheduling no longer allocates or disposes timers. Behaviour is unchanged; ordering, cancellation, repeat counts, rescheduling and 2,000 concurrent jobs are covered by tests.
- **World:** `World.FindNearby(position, radius, typeName, maxResults)` (and `RogueWorldService.FindEntitiesIndexed`) query Rust's own server entity grid, so the cost follows the entities near the position rather than the size of the world. It falls back to the full scan if the grid is unavailable or the candidate buffer overflows. `FindEntities` is unchanged.
- **Pathfinding:** `Pathfinding.FindPathSliced(start, goal, completed, options, nodesPerTick)` runs the same search a slice per tick and reports the result through a callback. `FindPath` is unchanged and now shares the same resumable search.
- **Source:** the minified service files (GridPower, circuit breakers, network, vehicles, compatibility, advanced services, image library) were re-laid out one statement per line by a syntax-preserving tool; their token streams are identical before and after.

## 4.4.58 — Unit tests, image index saves and release hardening

- **Tests:** a unit-test project (`tests/`) covers version comparison, cron parsing, the scheduler (including a repeating job surviving a failure), the cache, cooldowns, circuit breakers, pathfinding, PNG validation, the topology masks and the update-manifest signing format. CI runs it before every build.
- **Performance:** the ImageLibrary index is serialized once, without an intermediate copy, and the debounced save writes the file on a worker thread. The index is flushed at shutdown.
- **Fix:** logging a scheduled-job failure can no longer affect the job itself.
- **Publishing:** re-running the pipeline for a version that is already public keeps that version's binaries and updater pointer and only refreshes notes and the changelog. The update manifest is written without a byte-order mark.
- **Docs:** the README and feature list describe the current release flow.

## 4.4.57 — Signed updates, single version source, fixes and performance

- **Updater:** the release public key is now built into the DLL and a valid manifest signature is required before an update is installed. Unsigned or wrongly signed releases are refused.
- **Versioning:** the version is declared once, in the `VERSION` file. Project metadata, assembly attributes, `RogueRustExtension.InformationalVersion`/`CurrentVersion`, the Windows tooling and both GitHub workflows read it from there; nothing rewrites source files any more.
- **Fix:** `RogueTopologyService` road, river and rail masks now match Rust's `TerrainTopology` values.
- **Fix:** the MySQL provider resolves `MySqlConnector` from `Oxide.MySql.dll`.
- **Fix:** unregistering a database (including on plugin unload) no longer closes a SQLite handle or disposes a gate under a running operation.
- **Fix:** only transient SQLite errors are retried and counted against the circuit breaker.
- **Fix:** plugin unload now removes network subscriptions and pending image callbacks.
- **Fix:** command arguments are validated before the cooldown starts; server console and RCON can run permissioned commands.
- **Fix:** a repeating or cron job that throws keeps its schedule, and job failures are logged.
- **Change:** `RogueRustPlugin` cache and cooldown helpers prefix keys with the plugin name.
- **Performance:** terrain, topology, world-size and entity queries call the game API directly instead of through reflection; pathfinding uses a binary heap; UI callback expiry sweeps are throttled and CUI calls use cached delegates; PNG validation uses a table-driven CRC; expired cache entries are swept every minute.
- **Performance:** `SaveDataDebounced` serializes on the game thread and writes on a worker thread; asset-store database writes are queued instead of blocking the caller; ImageLibrary downloads up to three images at once with one decode per frame.
- **Tooling:** `RogueRust-Windows.cmd` no longer defaults to version 4.4.0, and its Protected build action works again.
- **Publishing:** the public release now contains only the signed protected DLL, its signed manifest and `SHA256SUMS.txt`, and is refused unless the signature verifies. The release page shows only that version's changelog section; the full `CHANGELOG.md` is updated on the public repository for stable releases.

## 4.4.56 — Pole matching fix (testing)

- **Fix:** Rust names each placed map prefab after its full lowercase prefab path (`.../powerline_pole_a.prefab`), so 4.4.55's "name starts with `powerline_pole`" check matched nothing. Poles are now matched anywhere in the path, and the pole model is the prefab file name.
- When no poles are found, the status now reports how many placed prefabs and categories were scanned, the Rust marker count, and up to 8 power-related prefab names seen.

## 4.4.55 — Pole transformers on Rust's roadside poles (testing)

- **Why 4.4.52–4.4.54 fitted nothing:** they looked for `PowergridPowerline` pole entities, which this map does not have. The server log showed 0 pole slots: only 32 map entities exist, and all 164 transformers sit on `PowergridManager` markers.
- **Pole discovery:** poles now come from `World.SpawnedPrefabs`, the world's record of placed map prefabs (`powerline_pole_*`). The list is read once per session, with no scene scan.
- **Mount point:** for each pole model, it is learned from Rust's own `PowerlinePowergridAccessPointSpawn` markers on poles of that model. Rust's transformer prefab is placed at that point on the configured share of the other poles.
  - Marker poles count first.
  - A pole with a transformer within 1.5 m of its mount point is skipped.
  - Pole models with no marker anywhere on the map are left alone.
- The status reports poles found, pole models with a known mount point, Rust markers, poles without a mount point, and the usual fitting counts.

## 4.4.54 — GridPower cleanup, pole discovery diagnostics (testing)

- **Removed legacy grid code:**
  - The stacked-duplicate audit (`AuditNativeAccessPoints`) and the non-vanilla transformer audit/removal (`AuditNonVanillaAccessPoints`, `RogueNativeGridOptions.RemoveNonVanillaAccessPoints` / `RemoveWiredNonVanillaAccessPoints`), with the spawn-point classifier behind them.
  - The obsolete pre-4.4.47 player-pole members (`PlayerPowerPoles`, `PlayerSubstations`, `PlayerReferenceFilePath`, `RefreshPlayerInfrastructure`, `GetPlayerInfrastructureStatus`).
  - The stacked count in the native grid status.
  - GridPower is now only: streetlights, the native grid output policy, and native pole transformers.
- **Native pole transformers:**
  - Pole discovery falls back from the typed scene lookup to Rust's server entity list.
  - The status now reports how many pole entities were found and by which method, how many have no mount slot, and the exact reason when nothing could be fitted. That case is also logged as a warning.
- Pairs with RogueRustGridPower 2.0.0.

## 4.4.53 — ConfuserEx hot-path profile and on-demand hooks (testing)

### ConfuserEx
- Bundled ConfuserEx is 1.6.0 (mkaring), the latest stable release. The tooling check now fails on anything older than 1.6, because 1.4.0 has a known control-flow bug that breaks methods at runtime.
- Hot-path types are excluded from `ctrl flow` and `constants` via `[Obfuscation(Feature = "-ctrl flow;-constants")]`. ConfuserEx's constants runtime re-decodes and allocates a string on every use of a string literal, and control flow adds a dispatch state machine to every call. Excluded types:
  - Profiler, Scheduler and Workloads services
  - Permission service
  - Native power-grid (Harmony prefixes)
  - Spatial index
  - `RogueRustPlugin` base wrappers

  The rest of the DLL keeps both protections. Renaming stays off.
- The protected-assembly check now also requires the Harmony prefix names, `__result` and `RogueDynamicHookAttribute` to survive protection.

### Plugins
- New `[RogueDynamicHook("group")]` for `RogueRustPlugin` hook methods. RogueRust unsubscribes them once the plugin loads. The plugin turns a group on or off with `SetDynamicHooks(group, bool)` / `SetDynamicHooks(bool)` and checks it with `AreDynamicHooksEnabled(group)`. This replaces the hand-written `Subscribe`/`Unsubscribe` bookkeeping in plugins for hooks like `OnPlayerInput` and `OnEntityTakeDamage`.

## 4.4.52 — Transformers on native poles, with density (testing)

- **Fix:** the 4.4.51 legacy audit only recognised `PowergridManager` spawn points and missed the transformer slot on each native pole. Rust's own pole transformers were classed as non-vanilla, and `remove all force` could delete them. Pole slots are now recognised as native placements.
- **Native pole transformers:** Rust's power poles are `PowergridPowerline` entities. Each has its own mount slot (`spawnAccessPointHere`) and prefab (`accessPointPrefab`). On a fresh wipe Rust rolls `ShouldSpawnAccessPoint()` per pole, and about 35% pass.
  - New `ConfigureNativePoleTransformers(enabled, densityPercent, seed, spawnsPerFrame)` fits transformers on exactly that slot, with that prefab, and calls the pole's own `OnAccessPointSpawn`.
  - Density is the share of all native poles that should have a transformer. Rust's own picks count first; the rest follow a stable seed order.
  - A pole that already has a transformer within 1 m of its slot is skipped. Lowering the density never removes any.
  - Spawns are spread across frames (4 per frame by default). They save like Rust's own, so they are not respawned after a restart.
- New `GetNativePoleTransformerStatus()`.
- Pairs with RogueRustGridPower 1.9.9.

## 4.4.51 — Remove transformers RogueRust spawned in older builds (testing)

- Builds up to 4.4.46 spawned extra power-pole transformers (`powergrid_powerline_io.static.prefab`) with saving enabled, so they kept reloading from the server save after 4.4.47 stopped spawning. RogueRust has not spawned access points since 4.4.47, and this release removes the leftovers.
- New `AuditNonVanillaAccessPoints(remove, includeWired, force)`: Rust's PowergridManager only spawns access points at its registered `PowerlinePowergridAccessPointSpawn` map points on a fresh wipe. An access point that is not within 0.5 m of one of those points is classed as non-vanilla and is listed, and removed when asked.
  - Wired ones are kept unless `includeWired`.
  - Removal is refused if Rust's spawn points cannot be read, or if more than half of all access points would be classed as non-vanilla, unless `force`.
- New `RogueNativeGridOptions.RemoveNonVanillaAccessPoints` / `RemoveWiredNonVanillaAccessPoints`: runs that cleanup on the next tick after `ConfigureNativeGrid`.
- Pairs with RogueRustGridPower 1.9.7.

## 4.4.50 — DeathNotes coverage and stable release readiness

- Added combat-type dictionary aliases for shark, travelling-vendor turret, excavator, car shredder, cactus, locomotive, work cart and train; expanded shared entity and weapon labels.
- Aligned `AssemblyInfo.cs`, project metadata, `RogueRustExtension` runtime version and CI release validation with 4.4.50.
- Preserved the 4.4.49 profiler/scheduler allocation improvements and October compatibility changes.
- Updated stable release documentation and protected public-release workflow version identity; stable and testing updater manifests remain separate.

## 4.4.49 — Hot-path allocation cuts for plugins (testing)

- Profiler: `Measure()` no longer builds an `owner/category/operation` key string or allocates a `Stopwatch` on every completed scope. Metrics use a composite struct key and `Stopwatch.GetTimestamp()`. Reported metrics are unchanged.
- Scheduler: zero-delay one-shot jobs (`Delay(TimeSpan.Zero, ...)`, `CoalesceNextTick`, zero-delay `Debounce`) no longer create a `System.Threading.Timer`. They dispatch straight to the existing deferred path (Oxide NextTick or the thread pool), so callbacks stay asynchronous. Repeating and cron jobs keep their timer.
- Paired plugin updates (separate files): AdminMenu 2.5.2, DeathNotes 2.5.1, FuelStackOptimizer 2.1.1, FurnaceSplitter 2.1.1, HeliLeashControl 2.1.1, RandoSpawns 2.1.1, RemovalTool 2.0.2, Skins 2.3.1.

## 4.4.48 — Native grid: power-plant requirement override (testing)

- Added `RogueNativeGridOptions.OverridePowerPlantRequirement`. In `Convars` mode it makes every native access point deliver the configured maximum output (`powergrid.powerlinemaxpoweroutput`) immediately, without power-plant fuses or stages.
- The override reuses the Fixed-mode output patch. It honours `FixedRequiresGridOnline` (follows street-light hours) and `RespectPowergridDisabled`.
- `GetNativeGridStatus` now reports `PowerPlantRequired=YES|NO (override)` and the pinned output.
- Pairs with RogueRustGridPower 1.9.6 ("Override Power Plant Requirement").

## 4.4.47 — GridPower rebuilt on Rust's native power grid (testing)

### Native power grid
- GridPower now works with Rust's own `PowergridIOAccessPoint` entities, which Rust spawns, saves and lets players wire. RogueRust no longer spawns its own transformers.
- New `ConfigureNativeGrid(RogueNativeGridOptions)` output policy:
  - `Vanilla`: no change.
  - `Convars`: sets Rust's `powergrid.powerlinebasepoweroutput` / `powerlinemaxpoweroutput`; output still follows power-plant stages. Original values are restored on `Vanilla` or shutdown.
  - `Fixed`: constant output on every access point via a Harmony override, optionally only while the RogueRust grid is online and respecting `powergrid.enabled`.
- Output changes are re-pushed to access points in frame-budgeted batches (1 ms / 32 per frame by default).
- Access points are indexed with a typed lookup (about 1k objects) instead of an 820k-transform scene scan, which took about 27 s on a 4500 map in 4.4.45.
- New diagnostics: `GetNativeGridStatus`, `InspectNativeAccessPoint` (saving flag, wired slots, energy, max output) and `AuditNativeAccessPoints` (reports stacked access points left by older RogueRust test builds and can remove unwired duplicates only).
- `TryFindNearestPlayerPole` now resolves to the nearest native access point, so ladder placement no longer needs reference JSON.

### Removed
- RogueRust pole discovery, the pole-type catalogue, road review, pole diagnostics files and substation clustering.
- `RogueGridPowerPlayerService`, `RogueGridPowerRecoveryService`, `RogueGridPowerControlledTest`, `RogueGridPowerClimbService` and `RogueGridPowerClimbabilityService`.
- Automatic pole discovery on streetlight refresh (the source of the long startup scan).
- Legacy interface members (`PlayerPowerPoles`, `RefreshPlayerInfrastructure`, `GetPlayerInfrastructureStatus`, `PlayerSubstations`, `PlayerReferenceFilePath`) remain as `[Obsolete]` forwards for one release.

### Unchanged
- Streetlights: discovery, density/seed selection and 4.4.46 streamed spawning.

### Requires in-game verification
- Wired access points keep their wires across a restart.
- `Convars` changes take effect without waiting for a power-plant stage change.
- `Fixed` output powers wired circuits.
- Run the audit once on servers that used earlier RogueRust transformer tests.

## 4.4.46 — Server performance pass: GridPower streaming and hot-path indexing (testing)

### GridPower
- Streetlight spawn/despawn is now streamed across frames (default 1.0 ms / 12 fixtures per frame) and ordered nearest-to-players first, instead of creating or killing every managed light entity in one frame at dusk and dawn. `IRogueGridPowerService.ConfigureStreaming(...)` tunes it; `maxFixturesPerFrame = 0` restores the legacy single-frame behaviour.
- Player-grid population no longer scans every `BaseNetworkable` in the world for each transformer it places. Native power-grid IO positions are indexed once per reconciliation pass.
- The independent-power Harmony prefixes (`GetCurrentEnergy`/`GetHasPower`, which run for every power-grid IO entity on every IO update) now use an O(1) ownership set instead of enumerating every owned transformer.
- Pole discovery uses allocation-free name checks for every scanned transform (power-pole/substation tests no longer lower-case each name). Streetlight exclusion and native IO/access-spawn association use spatial buckets, and road distance plus native proximity are computed once per pole instead of up to two road scans and six native scans per pole.
- Climbability discovery examines only transforms named as pole variants instead of walking ten parents (with a lower-cased copy per hop) for every transform.
- `RemoveAll` is a single pass (was O(n²)). Transformer adoption uses a spatial index. Output refreshes on configure are skipped when the effective output is unchanged.
- `IsStreetlight`/`SetStreetlight` are O(1) lookups.
- Added `TryFindNearestPlayerPole(...)` so plugins can do pole proximity checks without re-reading the reference JSON, and `PendingStreetlightUpdates` plus streaming metrics in `GetStreetlightStatus()`.

### Core
- Console command lookup no longer allocates a lower-cased copy for every console command (`OnServerCommand` hot path).
- `OnEntityKill` skips world-event bookkeeping for entity types that are never tracked.
- `IRogueWorldService.FindEntities` reads component transforms directly instead of using reflection per entity.
- Workshop resolution publishes skins once per Steam batch (`RegisterRange`) instead of rebuilding the whole skin catalogue per item.
- The full skin-catalogue SQLite rewrite runs on the database worker instead of blocking the caller.
- Steam skin-pack indexing at startup writes only new or changed packs in one transaction (previously they were never persisted because indexing ran before the store was ready). The legacy ImageLibrary import is a single transaction.
- Repeating scheduler jobs re-arm their existing timer instead of allocating a new one each run.
- Builds on the 4.4.45 schema-6 / pole-filter-12 discovery and roadside eligibility rules without changing reference formats or classification.
- In-game verification required: dusk/dawn should log the new "applied" line with `MaxFrameMs`; transformer population, adoption after restart and pole counts should match 4.4.45.

## 4.4.43 — Transformer activation and in-game validation (testing)

- Populate schema-6 player pole references from explicitly enabled roadside-priority structural families only when validated within 12 m of a discovered road spline.
- Exclude poles associated with native power-grid IO/access spawn points; preserve vanilla grid infrastructure and do not enable all discovered poles automatically.
- Align the player transformer population manager, single-entity controlled test, and recovery reference validation to schema 6.
- Reject destroyed/non-networked entities after spawn and clean up entities when Spawn throws, rather than marking failed spawns as managed.
- Native transformer persistence, bounded reconciliation, managed IO output refresh and existing electrical wiring behavior are retained.
- In-game verification required: enable the intended family in the map-specific pole-types JSON, refresh infrastructure, confirm candidate counts, test transformer visibility and wiring, restart and check saved entity adoption.
- Protected CI build success does not by itself prove in-game client visibility or power propagation.

## 4.4.15 — October stabilization: scheduler overlap accounting (staged)

- Correct scheduler running-execution accounting: release one reservation rather than resetting the counter when overlapping callbacks are permitted.
- Keep scheduler public interfaces and default behavior unchanged.
- Add targeted concurrent callback and plugin unload tests to the performance audit. Plugin testing sources remain local and are not published to this repository.

## 4.4.14 — October performance audit: ImageLibrary build and clear safety (staged)

- Fix v4.4.13 CS0165 unassigned CRC compile failure.
- Add ImageLibrary clear-generation checks to abort downloads in progress and suppress callbacks/cooldowns from cleared work.
- Preserve all public SDK interfaces; runtime tests are still required for image queue teardown and callback races.

## 4.4.13 — October performance audit phase 5: ImageLibrary lifecycle (staged)

- Read ImageLibrary readiness under the same lock protecting pending work and processing state.
- Persist CommunityEntity rollover invalidation even when an image lookup misses, preventing stale metadata from remaining on disk after a wipe or entity replacement.
- Keep image queue, storage, deduplication and callback contracts unchanged; further in-flight cancellation testing remains required.

## 4.4.12 — October performance audit phase 4: HTTP metric overhead (staged)

- Batch endpoint-metric pruning every 64 records, with a cardinality safety trigger at 320 entries, rather than scanning both metric maps after every request.
- Avoid allocating a stale-host list when host-interval pruning finds no expired entries.
- Preserve request cancellation, per-host concurrency, retry behavior and public interfaces.
- Document HTTP load tests and outstanding ImageLibrary lifecycle work.

## 4.4.11 — October performance audit phase 3: cache lifecycle (staged)

- Prevent stale cache expiration and owner cleanup from deleting concurrently replaced entries using observed-entry conditional removal.
- Add a fast second cache check after a factory finishes to avoid overwriting a concurrent winner in the common case; factories may still execute concurrently and callers requiring exactly-once initialization must synchronize externally.
- Extend audit documentation with cache race regression scenarios and outstanding HTTP/ImageLibrary profiling.
- Preserve all public SDK signatures and keep plugin source local.

## 4.4.10 — October performance audit phase 2 (staged)

- Canonicalize embedded dictionary names before resource access, preventing mixed-case cache misses and redundant resource lookup failures.
- Sanitize NaN player-query radius consistently with entity scans.
- Preserve prefab-based category matches for modded entity subclasses when runtime classification differs; avoid premature category rejection.
- Guard scheduler dispatch against cancellation between timer tick and dispatch.
- Expand audit notes; runtime profiling and plugin-by-plugin validation remain required.

## 4.4.9 — Performance audit phase 1 (staged)

- Reduced categorized world scan work: known runtime types no longer require a second classifier pass or prefab lookup for filtering; unknown types retain prefab fallback.
- Treat NaN scan radii as zero to avoid malformed scans.
- Fixed case-sensitive caller dictionaries being ignored by case-insensitive single-key resolution; normal exact-key lookups remain fast.
- Added an explicit performance audit and test plan with remaining risks and profiling requirements.
- Kept existing SDK signatures, DLL dictionary assets and plugin sources unchanged.

## 4.4.8 — October Rust Gen2 compatibility and allocation cleanup (staged)

- Verified October LivestockAnimal and CritterAnimal inherit BaseNPC2; BaseNPC2 inherits BaseCombatEntity.
- Classify Gen2 livestock and critters before their NPC ancestor; retain legacy and modded fallback behavior.
- Recognize common NPC-derived player runtime names before the BasePlayer fallback.
- Reuse dictionary name validation characters to avoid allocating arrays on every lookup.
- Preserve existing public interfaces and keep plugin source local.

## 4.4.7 — Complete DeathNotes dictionary migration (staged)

- Corrected the original wooden cave spike alias and retained expanded October wildlife/livestock defaults.
- Embedded DeathNotes combat entity classification aliases alongside entity and weapon dictionaries.
- Ensured dictionary resolution validates its named embedded catalogue even if caller overrides contain the key.
- Prepared local-only RogueRustDeathNotes 2.5.0 to use DLL dictionaries exclusively for static entity, weapon and combat-type aliases; saved translations remain user-configurable.
- Synchronized DLL, runtime, CI and release identity to 4.4.7; no plugin source committed.

## 4.4.6 — World scan and dictionary hardening (staged)

- Fixed dictionary resource discovery declaration and replaced linear canonical-name lookup with a cached case-insensitive map.
- Added native categorized world scans that filter during iteration, preventing unrelated entities from consuming the 4096-result limit.
- Preserved existing world interfaces and retained the extension-method fallback for third-party world services.
- Updated DLL identity and CI/release version checks to 4.4.6.

## 4.4.5 — DeathNotes DLL catalogues and discovery optimization (staged)

- Expanded embedded DeathNotes entity defaults to cover original aliases and October wildlife/livestock additions.
- Embedded DeathNotes weapon prefab aliases in the DLL for shared use.
- Cached immutable embedded dictionary discovery to avoid repeated assembly scans and sorting.
- Prepared local-only RogueRustDeathNotes 2.4.0 integration; plugin source is not committed.
- Synchronized DLL source identity and CI/release workflow checks to 4.4.5.

## 4.4.4 — Embedded dictionary discovery (staged)

- Added DLL dictionary enumeration for plugins to discover supported embedded default sets.
- Added safe optional dictionary lookup while retaining strict GetDefaults and all existing merge/resolve APIs.
- No plugin source changes or public release; version identity synchronized across DLL and CI.

## 4.4.3 — Dictionary SDK contract completion (staged)

- Exposed existing per-key layered resolution through the public dictionary service interface.
- Added snapshot merging with server-over-plugin-over-DLL precedence for callers needing an entire dictionary.
- Preserved the existing single-override Merge overload and all plugin source remains local.
- Aligned DLL, assembly, runtime, CI and release workflow identities to 4.4.3.

## 4.4.2 — Layered dictionary resolution (staged)

- Added allocation-free per-key resolution with explicit precedence: server overrides, plugin overrides, embedded DLL defaults.
- Retained existing dictionary APIs and kept plugin source local only.
- Aligned DLL assembly, runtime, CI and release workflow version identity.

## 4.4.1 — October compatibility SDK (staged)

- Added categorized world entity queries and centralized classification.
- Added embedded, read-only dictionary defaults with override-safe merging and SDK service registration.
- Added reference manifest verification in CI.
- DLL and build infrastructure only; no plugin source is uploaded as part of this stage.

# RogueRust Changelog

## 4.4.0

### Global assets and Workshop infrastructure
- Promoted the validated 4.3.x global asset and Workshop development line to the stable 4.4.0 release.
- Added the shared `IRogueAssetStoreService` backed by `RogueRust/Assets/RogueAssets.db` with versioned SQLite migrations for reusable asset, Workshop item, collection and Steam skin-pack metadata.
- Added `IRogueWorkshopService` for keyless known-ID Workshop metadata resolution, seven-day cache freshness, bounded batches, in-flight request deduplication, collection expansion and persistent reuse.
- Workshop records can publish resolved skins into the shared skin catalogue and provide cached preview URLs to RogueRust ImageLibrary.
- Added Steam skin-pack indexing from Rust `UnlockedViaSteamItem` relationships while keeping ownership/entitlement decisions in consuming plugins.

### Skin and building platform
- Added bounded shared skin-catalogue search by name, Workshop ID and content ID so execution plugins no longer need duplicate catalogue indexes.
- Added shared building-skin metadata by grade, including the current Rust Wood, Stone, Metal and Armored building skin families used by RogueRust skin consumers.
- Improved shared skin application so held entities receive the selected skin and an immediate network update alongside the underlying item.
- Kept player-facing commands, permissions, blacklists, targeting, UI, selections and application policy in execution plugins such as RogueRustSkins.

### Release and compatibility
- Removed the Workshop item-tag lookup's compile-time dependency on Rust localization display-name types, restoring compatibility with the established protected Rust/Oxide reference set.
- Aligned project, assembly, runtime, CI and public-release identities to 4.4.0.
- Stable and testing updater channels remain isolated: `update-manifest.json` for stable and `update-manifest-testing.json` for testing.
- Protected release publication updates the public release assets and stable updater pointer used by RogueRust automatic updates.


## 4.3.3

- Added a shared skin-catalogue search API so execution plugins can query the DLL catalogue by skin name, Workshop ID or content ID without maintaining duplicate search indexes.
- Began the contextual skinning development line for RogueRustSkins 2.2.5 while keeping player permissions, targeting, CUI and execution policy in the plugin.
- Preserved the 4.3.2 Workshop/global asset architecture as the authoritative discovery and cache layer.
- Reserved 4.4.0 as the next stable feature line after successful live development testing.

## 4.3.2

- Moved Steam Workshop published-file and collection resolution into the RogueRust DLL through the new shared IRogueWorkshopService.
- Added keyless Workshop metadata resolution, seven-day cache freshness, batched published-file requests, in-flight request deduplication, collection expansion and persistent reuse through RogueAssets.db.
- Workshop metadata now publishes resolved skins into the shared skin catalogue and supplies preview URLs directly to RogueRust ImageLibrary.
- Added normalized Workshop tag-to-Rust-item lookup so plugins no longer need to repeatedly scan every item definition for every imported skin.
- Kept player-facing import commands, permissions, blacklists and execution policy in consuming plugins; the DLL owns discovery/cache infrastructure only.
- Extended the global asset layer with Steam skin-pack membership based on Rust UnlockedViaSteamItem relationships, while leaving ownership/entitlement decisions to the execution plugin.
- Reviewed external skin/building implementations for architectural gaps. Building grades, wallpaper sides/packs, redirects, searchable catalogue metadata, favourites/sets and player execution policy remain separated so future shared metadata can be added without moving gameplay policy into the DLL.

## 4.3.1-testing

### Global asset/workshop cache migration candidate
- Added the shared RogueRust asset store backed by `RogueRust/Assets/RogueAssets.db` with versioned SQLite migrations.
- Added global Workshop item and collection metadata caching for reuse across RogueRust plugins without requiring a Steam Web API key.
- Added compatibility migration of legacy RogueRust ImageLibrary metadata while leaving legacy data intact for safe rollback during testing.
- Added shared `assets` and `workshop-cache` capabilities while preserving existing ImageLibrary and skin APIs.
- Prepared content cache directories for image and Workshop assets so future consumers can share durable data instead of duplicating plugin-specific caches.
- Added first-class Steam skin-pack indexing from Rust `UnlockedViaSteamItem` relationships, persisted in the global asset database with content/workshop membership for reuse by skin consumers.
- Kept entitlement/ownership policy separate from catalogue discovery so pack/DLC metadata can be indexed globally without forcing plugins to expose paid content.
- Kept Workshop discovery keyless and bounded: known IDs and collections can enrich the shared cache without brittle Steam Community HTML scraping.


## 4.3.0

### RRAM administration/UI release
- Promoted the validated 4.2.9 RRAM testing line to the 4.3.0 stable release identity.
- Finalized the shared RogueRust administration UI foundation, appearance/window primitives and reusable component styling used by RogueRustAdminMenu 2.5.0.
- Retains demand-driven RogueUI rendering, selective refresh policy, shared service reuse and the no-dashboard-polling design.
- Preserves non-blocking immediate actions such as rapid Give without rebuilding the administration workspace.
- Keeps Oxide-first operation and Carbon compatibility through the Oxide compatibility surface.
- Carries forward the validated runtime, diagnostics, GridPower, skin, teleport, vehicle, ImageLibrary and performance infrastructure from the 4.2.x line.

## 4.2.9-testing

### RRAM pre-2.5 polish and performance validation
- Advanced the testing line to 4.2.9 for the final optimisation and UI-polish cycle before the 2.5.0 AdminMenu release.
- Retains demand-driven RogueUI rendering, selective refresh policy, shared service reuse and the no-dashboard-polling design.
- Keeps immediate actions non-blocking and avoids workspace rebuilds for rapid actions such as Give.
- Reserved 4.2.9 for compatibility/performance hardening so the next release line can focus on validated shared UI consumers, including the planned SkinBox conversion.


## 4.2.0-testing

### Completion release from the 4.0.0 baseline
- Consolidated the validated v4.0.0 performance/runtime baseline and subsequent 4.1.x development work into the RogueRust 4.2.0 completion candidate.
- Aligned project, assembly, runtime and plugin-manifest source identity to 4.2.0.
- Retained Oxide-first operation and Carbon compatibility through the Oxide compatibility surface without introducing a hard Carbon dependency.
- Preserved established plugin-facing services and compatibility/API baseline protections.

### GridPower / public power-pole backend
- Added the shared GridPower backend developed through the 4.1.x testing cycle for public power-pole discovery and managed grid state.
- Supports the proven power-pole/streetlight workflow used by RogueRustGridPower without requiring each plugin to duplicate world discovery/state infrastructure.
- Retained bounded discovery/state handling and diagnostics suitable for server-side validation.
- Removed the experimental substation/splitter service implementation from the 4.2.0 release line after testing showed the power-pole-only design to be the safer completed scope.
- Preserved the former experimental substation implementation separately on `testing-substation-backup` for future investigation; it is not part of 4.2.0.

### Performance and runtime hardening retained from v4.0.0
- Retained reduced scheduler and workload hot-path allocations without changing scheduling semantics.
- Retained cached stable Rust world reflection metadata and per-runtime-type entity member lookups to reduce repeated world-query reflection overhead.
- Retained reduced network subscription cleanup/snapshot allocations and HTTP diagnostics allocation overhead.
- Retained bounded HTTP host-interval handling and runtime User-Agent synchronization through the release pipeline.
- Retained cached ADO.NET provider resolution and reduced database diagnostics snapshot allocations while preserving SQLite/MySQL concurrency, retry and circuit-breaker behaviour.
- Retained RogueUI lifecycle/metrics optimisations while preserving canonical full-document rendering for structural changes and safe selective leaf updates.
- Retained drain-first shutdown, workload pressure controls, resilience diagnostics and existing security/integrity helpers.

### Shared framework improvements carried into 4.2.0
- Retained the shared skin catalogue/application/cache/session platform introduced before the v4 baseline.
- Retained embedded binary PNG/FileStorage delivery with validation, fingerprinting, deduplication and no runtime external image-host requirement for packaged assets.
- Retained shared teleport, vanish, vehicle catalogue, F1 administration, world-query, database, HTTP, scheduling, profiling and integration service families.
- Continued the shared-service approach so plugins can avoid duplicating expensive scans, timers, persistence loops and infrastructure.

### Build, CI and release safety
- Updated the source release identity to 4.2.0 so the `testing` branch resolves to `4.2.0-testing` and stable promotion resolves to `4.2.0`.
- CI validates that project, assembly and runtime identities agree before building the protected release package.
- CI continues to require current Rust/Oxide reference assemblies and verifies protected release outputs before artifact upload.
- Public publication remains explicitly controlled: testing and normal CI validation do not overwrite the stable updater channel.
- Retained the unified `RogueRust-Windows.cmd` validation/build/pre-stable/template/protected/package/reference/SDK workflow.
- Retained generated SDK/API reference validation and compatibility-first source-contract gating.

### Release test scope
- Validate clean Oxide startup and shutdown/restart lifecycle.
- Validate Carbon loading through its Oxide compatibility surface.
- Validate the RogueRust plugin family against the 4.2.0 DLL.
- Validate GridPower power-pole discovery, managed power state and streetlight behaviour.
- Validate diagnostics/console commands, updater channel isolation and protected CI artifacts.
- Substation/splitter spawning, preview and access-placement behaviour are explicitly outside the 4.2.0 release scope.

## 4.1.26-testing (experimental, superseded by 4.2.0)
- Added non-spawning nearest-substation splitter preview support for GridPower SAFE-TEST validation.
- Real loaded control-hut door/entry hierarchy was mandatory; inferred-door fallback placements remained unresolved.
- Preview path created no entities and used a minimal visualization path.
- Automatic splitter population remained disabled by default and opt-in only.
- This experimental substation line was removed from the 4.2.0 release scope and preserved on `testing-substation-backup`.

## 4.1.25-testing (experimental, superseded by 4.2.0)
- Hardened GridPower substation splitter SAFE-TEST lifecycle and saved splitter-bank adoption.
- Added placement-delta adoption fallback for stale network IDs and tightened control-hut door resolution.
- Automatic substation splitter population remained disabled by default and opt-in only.
- Superseded by the 4.2.0 power-pole-only completion scope.

## 4.0.0-testing

### Performance and runtime hardening
- Advanced the source, assembly and runtime identity to 4.0.0 while preserving the established plugin-facing API baseline.
- Reduced scheduler and workload hot-path allocations without changing scheduling semantics.
- Cached stable Rust world reflection metadata and per-runtime-type entity member lookups to reduce repeated world-query reflection overhead.
- Reduced network subscription cleanup/snapshot allocations and HTTP diagnostics allocation overhead.
- Tightened HTTP host-interval handling and corrected the runtime HTTP User-Agent to RogueRust/4.0.0.
- Cached resolved ADO.NET provider types and reduced database diagnostics snapshot allocations while retaining existing SQLite/MySQL concurrency, retry and circuit-breaker behaviour.
- Reduced RogueUI lifecycle/metrics overhead while preserving canonical full-document rendering for structural changes and safe selective leaf updates.

### Build, validation and release safety
- Added the unified RogueRust Windows launcher with clean, build, validation, pre-stable, template, protected-build, package, reference-update and SDK-reference actions.
- Kept PowerShell execution-policy bypass process-scoped only.
- Corrected API-baseline export exit handling and retained compatibility-first source-contract validation.
- Changed normal testing/main CI pushes to validate and package only; public publishing requires explicit approval.
- Retained isolated stable/testing updater channels and protected release packaging.

### Compatibility
- v4 is an overhaul rather than a rewrite: existing source files and established services remain in place.
- Oxide remains the primary runtime with Carbon supported through its Oxide compatibility surface and no hard Carbon dependency.
- The supplied RogueRust plugin family remains the regression-consumer set for v4 validation.

## 3.3.11-testing
- Added the shared skin catalogue, application, effective-skin cache and bounded skin-session platform.
- Added persistent skin manifest support and late Steam inventory-definition discovery without a compile-time Steamworks dependency.
- Registered skin services through RogueServices/capability discovery while guarding redirect replacement until state-preserving replacement is validated.

## 3.3.8-testing
- Reworked packaged artwork around binary `.png` assembly resources.
- Added PNG chunk/CRC/IEND validation and immediate FileStorage round-trip verification.
- Retained SHA-256 content deduplication, owner namespaces, stale CRC cleanup and persisted metadata.

## 3.3.7-testing
- Added embedded-asset fingerprinting, stale cache invalidation and explicit delivery diagnostics.

## 3.3.6-testing
- Added the dedicated embedded RogueRust icon catalogue and local-only ImageLibrary asset resolver.

## 3.3.5-testing
- Expanded shared vehicle catalogue metadata and continued F1 administration/ImageLibrary hardening.

## 3.3.0-testing
- Began the coordinated administration-platform overhaul with shared vanish state, RogueUI design/font primitives and shared teleport direction.

## 3.0.0
- Consolidated the mature 2.x framework into the stable 3.x platform with diagnostics, lifecycle safety, API compatibility checks and public documentation.

## 2.x development summary
- 2.9.0: bounded stability/soak monitoring.
- 2.8.0: developer platform, capability contracts and API-baseline release gating.
- 2.7.0: resilience/circuit breakers and drain-first shutdown.
- 2.6.0: ImageLibrary reverse indexes, owner namespaces/pressure and warmup.
- 2.5.0: UI/data efficiency and reusable DB command templates.
- 2.4.0: adaptive observability and recent metrics.
- 2.3.0: pressure attribution, HTTP protection and image content dedupe.
- 2.2.0: runtime pressure/lifecycle hardening.
- 2.1.0: performance/public-package consolidation.
