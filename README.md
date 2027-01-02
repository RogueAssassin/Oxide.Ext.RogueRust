# RogueRust 4.5.0

**Shared extension for Rust servers running Oxide or Carbon, on Windows or Linux** · created by RogueAssassin

RogueRust is the extension DLL that the [RogueRust plugins](https://github.com/RogueAssassin/RogueRust-Plugins) are built on. It gives them one shared set of services: UI, images, SQLite storage, Workshop and skin data, HTTP, scheduling, permissions and diagnostics. Each plugin then doesn't run its own copy of the same timers, downloads and database work.

Plugin catalogue and documentation: **[plugins.roguegaming.com.au](https://plugins.roguegaming.com.au)**

## Install

1. Download `Oxide.Ext.RogueRust.dll` from the [latest release](https://github.com/RogueAssassin/Oxide.Ext.RogueRust/releases/latest).
2. Put it in the extensions folder:
   - **Oxide:** `RustDedicated_Data/Managed/`
   - **Carbon:** `carbon/extensions/`
   The same DLL and folders are used on Windows and Linux.
3. Restart the server. Extensions only load at startup.
4. Install the plugins you want from the [plugin repository](https://github.com/RogueAssassin/RogueRust-Plugins). Use the latest RogueRust with the current plugins; each plugin's documentation lists the oldest version it accepts.

To check the download, each release includes `SHA256SUMS.txt` and a signed `RogueRust.manifest.json`.

## What's new in 4.5.0

- **Faster NPC squads.** The NPC director, which ticks every second for every active squad, is no longer slowed down by build protection that gave it no real benefit. No crash or behaviour change.
- Update to 4.5.0. With automatic downloads on, a server fetches it by itself and loads it on the next start; otherwise replace the DLL by hand.

## 4.4.99

- **Fixes a crash on Linux servers**, seen a few times on 4.4.96/97: the server could stop with signal 11 while RogueRust sampled its own memory use, mostly during startup.
- **Build protection is now stricter.** It is withheld by default from anything Unity, Oxide or Carbon can call directly (a MonoBehaviour, a plugin, or generated iterator/async code), instead of applied everywhere and excluded one class at a time as a crash turns up. That is where both this crash and 4.4.97's happened.

## 4.4.98

- **Startup crash fixed.** 4.4.97 could make the server exit as it finished starting, over and over.

## 4.4.97

- **Sign pictures.** Put pictures on signs and frames with `/sign`, from a web link or a file on the server. See [Sign pictures](#sign-pictures).
- **Carbon image fix.** Decoding a picture failed on Carbon with `IndexOutOfRangeException`, both for signs and for new images in the image library.

## 4.4.96

- **Server metrics.** The extension records a performance sample every second and keeps the last hour: FPS, slowest frame, memory, garbage collections, entities, players, network traffic and time in each plugin's hooks. `roguerust.metrics <after>` returns the samples after that number, for a server manager such as HighPop.

## 4.4.95

- **Console commands.** Plugin commands marked for the console work from F1, the server console and RCON, with the same permissions as before.

## 4.4.94

- **Moving cores and upper floors.** Raid base cores can be in a different room each time and up to three floors up.

## 4.4.93 and 4.4.92

- **Scientists.** The game's newer scientists leave no corpse, which could disconnect nearby players; their loot drops in a backpack.
- Every plugin writes the same line when it loads and unloads.

The full history is in [CHANGELOG.md](CHANGELOG.md).

## Windows and Linux

RogueRust runs on Windows and Linux Rust servers, under Oxide or Carbon.

- **One DLL for both.** `Oxide.Ext.RogueRust.dll` is .NET code that the server's Mono runtime runs on either system, so there is no separate Linux download. It goes in the same folder on both.
- **The plugins are the same `.cs` files on both;** Oxide and Carbon compile them on the server.
- **OS features adapt at runtime.** Process memory and thread counts come from Windows' own counters or from `/proc/self/status` on Linux. SQLite loads the server's own `sqlite3` library on each system.
- **Automatic updates** download the same signed DLL and verify it the same way on both systems.
- **Every build runs the test suite on Windows and Linux** before it can be published.
- **Moving a server from Windows to Linux:** copy the `oxide` (or `carbon`) folder, including `data`, `config` and `lang`, then install the DLL. Linux file names are case-sensitive, so keep folder names such as `RogueRust` exactly as they are. After the first start, run `roguerust.database` and `roguerust.performance` to confirm SQLite loads and the process numbers are real values rather than `unavailable`.

## Automatic updates

RogueRust checks this repository's latest release at startup and then every 60 minutes. When there's a newer version, it:

1. checks the release manifest's signature;
2. downloads the DLL and checks its SHA-256;
3. keeps the current DLL as `Oxide.Ext.RogueRust.dll.backup`;
4. installs the new one.

The new version loads on the **next restart**; it is never swapped in while the server is running.

The settings are in `RogueRust.Update.json`, in the Oxide/Carbon config folder. Run `roguerust.update` in the server console to check now. See [AUTO-UPDATE.md](AUTO-UPDATE.md) for details.

## Sign pictures

Look at a sign or picture frame from within 4 metres, then:

| Command | Who (by default) | What it does |
|---|---|---|
| `/sign url <link> [side]` | Players and admins | Puts a picture from a web link on it |
| `/sign file <name> [side]` | Admins | Puts a picture from the server folder on it |
| `/sign list` | Admins | Lists the pictures in the server folder |

- The link must point straight at a `.png` or `.jpg` file of 2 MB or less.
- Server pictures go in `oxide/data/RogueRust/RogueRustSigns` (Carbon: `carbon/data/RogueRust/RogueRustSigns`).
- `[side]` is `2` for the back of a two-sided sign.
- Players need permission on the sign and must not be building blocked. Every picture placed is logged with who placed it.
- Permissions: `roguerustsigns.url`, `roguerustsigns.file` and `roguerustsigns.any` (change locked signs and signs in other players' bases).
- Settings are in `sign_settings.json` in the same folder, including which web hosts players may use. Any public host is allowed until you list some.

## Console commands

All commands are run from the server console (RCON or the server window).

| Command | Shows |
|---|---|
| `roguerust.version` | Installed version |
| `roguerust.status` | Overall status of the extension and its services |
| `roguerust.health` | Operation, slow-operation and failure counts, plus the state of each network circuit |
| `roguerust.performance` | Scheduler, memory, threads, UI and image-library load, broken down by plugin |
| `roguerust.metrics <after>` | The last hour of per-second performance samples, as JSON (for server managers) |
| `roguerust.soak` | Memory, process and queue peaks across the sampled history |
| `roguerust.database` | Database connections, queued work, failures and timings |
| `roguerust.update` | Checks for an update now (server administrators only) |
| `roguerust.commands` | Every command in the installed build |

Use `roguerust.commands` to see the full list; it is always correct for the build you have installed.

## Features

See [FEATURES.md](FEATURES.md) for what RogueRust provides to plugins.

## Support

Report problems with the DLL in [Issues](https://github.com/RogueAssassin/Oxide.Ext.RogueRust/issues). Include:

- the output of `roguerust.version`;
- whether you run Oxide or Carbon;
- the relevant lines from the server log.

For problems with a specific plugin, use the [plugin repository](https://github.com/RogueAssassin/RogueRust-Plugins/issues).

## License

See [LICENSE](LICENSE). All rights reserved by the copyright holder.
