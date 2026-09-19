Simple Config Lib includes a small cross-loader networking layer (Fabric / Forge / NeoForge) used internally to sync server-side and common configs. You can reuse it for your own packets.

## Payloads

A payload is a `record` that implements `SclPayload` and declares a `public static final Identifier ID`:

```java
public record HelloPayload(String message, int value) implements SclPayload {
    public static final Identifier ID = Id.fromNamespaceAndPath("my_mod", "hello");
}
```

- The `ID` field is **required** — it is read via reflection and used as the channel/packet id.
- Serialization is generated automatically from the record components via `PayloadRegistry` — you don't write encode/decode by hand.

### Supported component types

Out of the box `SclCodecs` supports `String`, `Integer`/`int`, `Boolean`/`boolean` and `ItemStack`. To use other types, register a codec:

```java
SclCodecs.register(MyType.class, SclStreamCodec.of(
        (buffer, value) -> { /* write */ },
        buffer -> { /* read */ }));
```

Unsupported types throw an exception at registration/validation time (via `PayloadRegistry.validate`, which is called when you register a handler).

## Registering handlers

Register handlers once during mod init (before packets are used). `Network` deduplicates by type, so registering the same type twice is a no-op:

```java
// Server-side handler (packet sent from a client)
Network.registerServerbound(HelloPayload.class, (payload, player) -> {
// runs on the server thread, `player` is the sender
});

// Client-side handler (packet sent from the server)
Network.registerClientbound(HelloPayload.class, payload -> {
// runs on the client
});
```

`Network.registerServerbound` / `registerClientbound` call `PayloadRegistry.validate(type)`, which checks the `ID` field and that every record component has a codec.

## Sending packets

```java
// From server to a single player
Network.sendToPlayer(serverPlayer, new HelloPayload("hi", 1));

// From server to everyone
Network.sendToAllPlayers(server, new HelloPayload("hi", 1));

// From client to server
NetworkClient.sendToServer(new HelloPayload("hi", 1));
```