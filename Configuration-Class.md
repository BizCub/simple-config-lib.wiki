A configuration is an ordinary class annotated with `@AutoConfig`. Requirements:

- **Public no-argument constructor** — used to produce the default values.
- Only non-static, non-`transient` fields are taken into account.

## Registration and Lifecycle

- `ConfigHolder.register(Class)` — registers the class (cached; calling it again returns the same holder) and immediately loads the config from disk.
- `holder.get()` — the current configuration instance.
- `holder.load()` — re-read the file (if missing, a file with default values is created, except for `SERVER` configs on a physical client), then run the update listeners.
- `holder.save()` — write to JSON and invoke `onSave` listeners.
- `holder.reset()` — reset values to their defaults.
- `holder.onSave(Consumer)` — add a listener invoked after the config is saved, loaded, reloaded, or synced from the server.
- `holder.snapshot()` — a JSON snapshot of the current state.
- `holder.id()` — a stable identity for the config (the class name), used for network sync.

```java
ConfigHolder<ExampleConfig> holder =
    ConfigHolder.register(ExampleConfig.class)
                .onSave(cfg -> System.out.println("Saved!"));
```

## Storage

File: `config/<name>.json` by default, or `config/<fileName>.json` if the `fileName()` parameter of `@AutoConfig` is set. Serialized with Gson using pretty-printing. Fields of type `Component` (and lists of `Component`) are **not** stored in JSON — they are meant for display only.

## Config sides

The config side is set by the `side()` parameter of `@AutoConfig` (type `ConfigSide`, default `COMMON`):

- **`CLIENT`** — stored and edited locally on each client (regular `holder.save()` to the config file).
- **`SERVER`** — stored on the server. Synced to every client on join and after each change, and can only be edited by players with admin permissions. No file is created on a physical client.
- **`COMMON`** — stored and edited locally (like `CLIENT`), but its values are synced to joining players and edits made while connected to a remote server are pushed to the server's config file (like `SERVER`). Editable outside a world/server (main menu, singleplayer, LAN host); read-only on a remote server without admin permissions.

```java
@AutoConfig(name = "my_server_config", side = ConfigSide.SERVER)
public class MyServerConfig {
    public boolean pvp = true;
    public int spawnRadius = 16;
}
```

`ConfigSide` lives in `io.github.bizcub.simpleConfigLib.autoconfig`.

### Synchronization flow

- On player join, the server sends a `ConfigSyncPayload` for every registered `SERVER` and `COMMON` config (`onPlayerJoin`).
- When an admin presses **Done** on a `SERVER` config screen — or on a `COMMON` config screen while connected to a remote server — the client sends a `ConfigApplyPayload` to the server.
- The server checks permissions (`COMMANDS_ADMIN` / permission level 2), applies the snapshot, saves it, and broadcasts a `ConfigSyncPayload` to all players.
- Clients apply the incoming snapshot via `ConfigHolder.applyServerSnapshot(id, json)` (only for `SERVER` and `COMMON` configs).

Network sync is keyed by `holder.id()` (the class name), not by `name()`, so several configs may share the same `name()` without breaking sync.

### Reloading from disk

Admins can reload server-side configs at runtime with the `/simpleconfig reload` command (requires permission level 2 / `COMMANDS_ADMIN`). It re-reads every registered `SERVER` and `COMMON` config from disk, runs their `onSave` listeners, and broadcasts the updated state to all connected players. This is useful after editing the JSON files on the server manually.

### Related `ConfigHolder` methods

- `holder.applySnapshot(json)` — apply a JSON snapshot to the current instance.
- `ConfigHolder.byId(id)` — look up a registered holder by its `id()`.
- `ConfigHolder.registered()` — a list of all registered holders.
- `ConfigHolder.applyServerSnapshot(id, json)` — client-side helper that applies a server snapshot (only if the holder exists and is a `SERVER` or `COMMON` config).