# RogueRust features

RogueRust is a shared extension: on its own it adds console diagnostics and automatic updates, but no gameplay. The features below are services that RogueRust plugins use, so each plugin doesn't carry its own copy. For what each plugin does in game, see the [plugin catalogue](https://plugins.roguegaming.com.au).

It runs on Oxide and on Carbon, through Carbon's Oxide compatibility. It doesn't need Carbon-specific files.

## Database and saved data

- One SQLite engine shared by all plugins: Rust's own `sqlite3.dll`, with versioned migrations, transactions and batched writes.
- Prepared statements are cached per connection and reused, so repeated writes don't re-parse the same SQL (new in 4.4.69).
- Database work is queued and limited per connection. `roguerust.database` shows active and queued work, failures and timings.
- Plugin data and config files are written atomically: a crash mid-write can't leave half a file. Frequent saves can be grouped into one write, or done off the main thread.
- RogueRust plugins rewrite their config only when it changed. When a plugin updates, your existing settings keep their values and only new settings are added; no `.bak` copy is made (4.4.71).
- A data save is skipped when the file already holds exactly that content, so unchanged data isn't rewritten and flushed to disk on every unload (4.4.74).

## Images

- Image downloads for plugin UIs, at most three at a time, stored in Rust's server image store.
- Each image is stored once, even when several plugins or URLs use the same picture (SHA-256 content check).
- PNG files are validated and stored as they are, not re-encoded. Other formats are converted.
- Icons built into the DLL need no download.
- A URL that keeps failing is paused for five minutes rather than retried on every request.
- Temporary failures (connection error, timeout, rate limit, server error) are retried after 2, 8 and 30 seconds (new in 4.4.69).
- When the server entity that owns the image store changes, stored images are moved over, so the image IDs plugins hold stay valid (new in 4.4.69).
- Images are tracked per plugin; `roguerust.performance` shows how many each plugin has registered and stored, and roughly how much space they use.

## Workshop and skins

- Workshop item and collection details are looked up by ID without a Steam API key. Results are kept in `RogueRust/Assets/RogueAssets.db` and refreshed after seven days.
- Lookups are batched, and a request already in progress is shared, not repeated.
- A shared skin catalogue for all items, searchable by name, Workshop ID or content ID, plus building-grade skins.
- On restart, an unchanged skin catalogue isn't written back to disk (new in 4.4.69).
- Applying a skin to a held item updates what players see straight away.
- Plugins decide who may use which skin. RogueRust only provides the catalogue and applies the skin.

## UI

- Shared UI building blocks for plugin menus: layouts, tables, tiles, search and paging.
- Each menu button runs through a random token that belongs to one player and expires, so other players can't trigger it by typing the console command.
- Only the changed parts of a menu are re-sent, and new elements leave out zero offsets to keep pages small (4.4.74).

## Server and world helpers

- Grid, monument, road, river, rail and terrain lookups, and spatial entity queries.
- Teleport destinations, with a safe-position check and a previous-location record for "back".
- Vehicle catalogue (cars, boats, helicopters, trains, animals and more) for admin menus.
- Power-pole discovery and state for GridPower. The streetlight cache is tied to the map seed, so a wipe to a new seed rebuilds it (4.4.74).

## Permissions

- Default plugin permissions are granted on both Oxide and Carbon, and a grant that fails is tried again at the next load (4.4.84).

- Plugins declare a default level for each permission. The first time a plugin loads, player permissions go to Oxide's `default` group and admin permissions to the `admin` group (4.4.75).
- Each permission is granted once and recorded in `oxide/data/RogueRust/permission_defaults.json`, so a permission you revoke stays revoked. Set `Auto Grant Default Permissions` to `false` there to turn it off.
- Opt-outs and rule bypasses are never granted automatically.

## Windows and Linux

- One `Oxide.Ext.RogueRust.dll` runs on Windows and Linux servers, under Oxide or Carbon (4.4.78).
- OS-specific features (process metrics, SQLite) pick the right implementation at runtime.
- Update signatures are verified the same way on both systems, and every build is tested on both.
- A missing SQLite library is reported at startup and in `roguerust.database` (4.4.79).
- Memory and thread growth warnings compare the lowest readings of an early and a recent hour, so uncollected garbage is not reported as a leak (4.4.80).
- Discord messages cannot ping `@everyone`, `@here` or roles (4.4.80).
- Background data writes retry up to three times when another program briefly holds the file open, so a save is not lost (4.4.81).

## Running safely

- One shared scheduler and workload system, so plugins don't each run their own timers.
- Limited, retrying HTTP requests, with circuit breakers that pause a failing service.
- Load is tracked per plugin, and a plugin using too much is flagged in `roguerust.performance`.
- On shutdown, queued work finishes before the extension unloads.
- Discord webhook delivery with rate-limit handling.

## Updates and diagnostics

- Signed automatic updates from this repository's releases; see [AUTO-UPDATE.md](AUTO-UPDATE.md).
- A performance sample every second, with the last hour kept, read with `roguerust.metrics` (4.4.96).
- Console diagnostics: `roguerust.version`, `status`, `health`, `performance`, `soak`, `database`, `update`; `roguerust.commands` lists the rest. `performance` and `status` also write their full report to `RustDedicated.log` (4.4.73).
- Process working set, private memory and thread count are read from the operating system, because Rust's Mono runtime reports them as 0; a value that can't be read shows as `unavailable` (4.4.76). The thread count walks only RogueRust's own process, about 1 ms (4.4.77).
