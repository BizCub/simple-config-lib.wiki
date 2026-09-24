The library includes client-side utilities that work independently of the Minecraft version.

## Id — identifiers

```java
Identifier id  = Id.withDefaultNamespace("thing");            // minecraft:thing
Identifier id2 = Id.fromNamespaceAndPath("mymod", "thing");   // mymod:thing
Identifier id3 = Id.parse("mymod:thing");                     // full "namespace:path" string
```

## ItemUtil / BlockUtil — registry lookups

Cross-version helpers around `BuiltInRegistries` that hide the `Optional<Holder.Reference>` vs direct lookup differences between versions.

```java
Item item   = ItemUtil.byId(Id.parse("minecraft:diamond"));
Identifier  = ItemUtil.idOf(item);
Identifier  = ItemUtil.idOf(stack);            // ItemStack overload

Block block = BlockUtil.byId(Id.parse("minecraft:stone"));
Identifier  = BlockUtil.idOf(block);
```

Both classes also parse strings:

```java
ItemStack stack = ItemUtil.parse("diamond");        // minecraft namespace assumed
ItemStack stack2 = ItemUtil.parse("mymod:gem*8");   // optional "*count" suffix
Block b = BlockUtil.parse("mymod:machine");
```

- `ItemUtil.parse` supports an optional `*count` suffix and returns `ItemStack.EMPTY` for unknown/empty input.
- `BlockUtil.parse` returns `null` for unknown or empty input (a lookup of a missing id yields `Blocks.AIR`).
- A bare id without a namespace is resolved in the `minecraft` namespace (`Id.withDefaultNamespace`).

## ComponentBuilder — text components

A fluent builder for `Component`: `literal`, `translatable`, `empty`, formatting
(`bold`, `italic`, `underline`, `strikethrough`, `obfuscated`, `color`, `format`),
as well as `clickEvent`, `hoverEvent`, `insertion`.

```java
Component c = ComponentBuilder.literal("Hello")
        .color(ChatFormatting.GOLD)
        .bold()
        .build();
```

## ClickEventBuilder / HoverEventBuilder

```java
ClickEvent click = ClickEventBuilder.create().copyToClipboard("text").build();
HoverEvent hover = HoverEventBuilder.create().showText("tooltip").build();
```

## Keymapper — keybinds with automatic registration

```java
public static final KeyMapping OPEN = Keymapper.register(
        "key.mymod.open",
        InputConstants.KEY_H,
        Keymapper.getCategoryId("misc"));
```

`Keymapper.register(...)` adds the binding to a queue; the library registers it
at the appropriate loader stage (for Forge/NeoForge — via an event, for Fabric — directly).