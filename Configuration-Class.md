A configuration is an ordinary class annotated with `@AutoConfig`. Requirements:

- **Public no-argument constructor** — used to produce the default values.
- Only non-static, non-`transient` fields are taken into account.

## Registration and Lifecycle

- `ConfigHolder.register(Class)` — registers the class (cached; calling it again returns the same holder) and immediately loads the config from disk.
- `holder.get()` — the current configuration instance.
- `holder.load()` — re-read the file (if missing, a file with default values is created, except for `SERVER` configs on a physical client), then notify `onChange` listeners if the values changed.
- `holder.save()` — write to JSON and invoke `onSave` listeners on success. Returns whether the write succeeded.
- `holder.onSave(Consumer)` — add a listener invoked after a successful write.
- `holder.onChange(Consumer)` — add a listener invoked when the serialized values change.
- `holder.reset()` — reset values to their defaults. This includes hidden fields.
- `holder.snapshot()` — a JSON snapshot of the current state.
- `holder.defaults()` — a fresh instance with the class defaults.
- `holder.getMeta()` / `holder.type()` — the `@AutoConfig` annotation and Java class.
- `holder.id()` — a stable identity for the config (the class name), used for network sync.

```java
ConfigHolder<ExampleConfig> holder =
    ConfigHolder.register(ExampleConfig.class)
                .onSave(cfg -> System.out.println("Saved!"));
```

## Storage

File: `config/<name>.json` by default, or `config/<fileName>.json` if the `fileName()` parameter of `@AutoConfig` is set. Serialized with Gson using pretty-printing. Fields of type `Component` (and lists of `Component`) are **not** stored in JSON — they are meant for display only.

Set `fileName = "example/client"` to use `config/example/client.json` while retaining the original translation prefix. Give independent configs distinct paths even if they share a mod ID.

`@HiddenInGui` fields remain in JSON. SCL attempts to back up unreadable files or files with invalid null values as `.json.bak1`, `.json.bak2` and so on before repair. Loading a `SERVER` config on a physical client skips automatic file creation and repair writes.

## Callbacks

| Listener | When it runs | Typical use |
| --- | --- | --- |
| `onChange(Consumer<T>)` | The serialized state differs from the last notified state. This can happen during client preview, discard, reset, reload, save or sync. | Refresh a preview or rebuild a cache. |
| `onSave(Consumer<T>)` | A successful `save()` or `saveSnapshot(json)`, even when the data is unchanged. | Run work that requires a successful write. |

Registration loads the file before you attach listeners. Initialize any derived data once before subscribing.

Direct assignment doesn't trigger callbacks. After changing fields in code, call `notifyChanges()` to check for changes without writing, or `save()` to persist them. A load or incoming server snapshot does not trigger `onSave`.

## Drafts and persistence

| Method | Effect |
| --- | --- |
| `draft()` | Create an unregistered holder initialized from the current snapshot, with its own listeners. |
| `saveSnapshot(json)` | Parse and write first. Replace live values only on success. Return `false` on failure. |
| `resetVisibleFields()` | Restore defaults while skipping top-level fields marked `@HiddenInGui`. |

For a local change that should take effect only after a successful write, use a draft and commit through the original holder.

```java
ConfigHolder<ExampleConfig> holder = ConfigHolder.register(ExampleConfig.class);
ConfigHolder<ExampleConfig> draft = holder.draft();
draft.get().fpsLimit = 60;
boolean saved = holder.saveSnapshot(draft.snapshot());
```

A draft shares the file path of its source. Calling `draft.save()` writes that file. For server edits, let the generated screen handle permissions and requests as described in [[Networking]].

## Config sides

The config side is set by the `side()` parameter of `@AutoConfig` (type `ConfigSide`, default `COMMON`):

- **`CLIENT`** — stored and edited locally on each client (regular `holder.save()` to the config file).
- **`SERVER`** — stored on the server. Synced to every client on join and after each change, and can only be edited by players with admin permissions or the singleplayer owner. No file is created on a physical client.
- **`COMMON`** — stored and edited locally (like `CLIENT`), but its values are synced to joining players and edits made while connected to a remote server are pushed to the server's config file (like `SERVER`). Editable outside a world/server (main menu, singleplayer, LAN host); read-only on a remote server without admin permissions.

```java
@AutoConfig(name = "my_server_config", side = ConfigSide.SERVER)
public class MyServerConfig {
    public boolean pvp = true;
    public int spawnRadius = 16;
}
```

`ConfigSide` lives in `io.github.bizcub.simpleConfigLib.autoconfig`.

See [[Networking]] for the synchronization flow, permissions and reloading from disk.

### Related `ConfigHolder` methods

- `holder.applySnapshot(json)` — apply a JSON snapshot to the current instance without writing. Returns `false` for invalid data.
- `ConfigHolder.byId(id)` — look up a registered holder by its `id()`.
- `ConfigHolder.registered()` — a list of all registered holders.
- `ConfigHolder.applyServerSnapshot(id, json)` — client-side helper that applies a server snapshot (only if the holder exists and is a `SERVER` or `COMMON` config).
