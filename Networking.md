# Configuration synchronization

SCL synchronizes registered configurations.

## Which side owns a setting?

| `ConfigSide` | Outside a world | In a world |
| --- | --- | --- |
| `CLIENT` | Editable locally | Stays local. Changes can preview immediately. |
| `SERVER` | Read-only in the client editor | Server-owned. The integrated server owner or an authorized admin can save. |
| `COMMON` (default) | Editable locally | Server values apply while connected. The host or an authorized admin can save. |

Register `SERVER` and `COMMON` configurations in shared initialization on both sides. Matching uses `holder.id()`, the fully qualified class name. Keep class names and data layouts consistent between client and server. The annotation's `name` controls the default file path and translation prefix.

```java
@AutoConfig(name = "example/server", side = ConfigSide.SERVER)
public class ServerRules {
    public boolean allowTrading = true;
}
```

Register with `ConfigHolder.register(ServerRules.class)`. Keep client-only imports out of this class.

## Join, edit and disconnect

1. On player join, the server sends a `ConfigSyncPayload` for every registered `SERVER` and `COMMON` config (`onPlayerJoin`). `ConfigHolder.applyServerSnapshot(id, json)` applies matching synchronized holders in memory.
2. The editor works on a draft. Clicking **Done** in a world sends the proposed snapshot and a request ID.
3. The server checks `COMMANDS_ADMIN` or singleplayer ownership, looks up the holder, rejects client-only configs and calls `saveSnapshot`.
4. On success the server broadcasts the new snapshot. The requester receives a result tied to the request ID. A failed save leaves the draft available for retry.
5. Discarding a draft keeps any newer server state. On disconnect SCL reloads `SERVER` and `COMMON` holders from local storage or defaults.

GUI visibility rules such as `@DependsOn` and `@HiddenInGui` do not provide access control. Synchronized snapshots include hidden persistent fields and are sent to connected players.

## Reloading from disk

Admins can reload server-side configs at runtime with the `/simpleconfig reload` command (requires `COMMANDS_ADMIN`). It re-reads every registered `SERVER` and `COMMON` config from disk, notifies `onChange` listeners when values change, and broadcasts the updated state to all connected players. This is useful after editing the JSON files on the server manually. Reloading does not call `onSave`.

A direct `holder.save()` writes to disk. It does not by itself broadcast a packet. See [[Configuration Class]] for callback and persistence details.
