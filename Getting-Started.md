## Requirements

- **Fabric:** **Fabric API** is required additionally.
- **Forge / NeoForge:** no additional dependencies required.

See [[Using as a Dependency]] for Gradle setup.

## Your First Config

1. Create a class with a public no-argument constructor and annotate it with `@AutoConfig`.
2. Describe the fields.
3. Register the class via `ConfigHolder.register(...)`.

```java
import io.github.bizcub.simpleConfigLib.autoconfig.ConfigHolder;
import io.github.bizcub.simpleConfigLib.autoconfig.ConfigSide;
import io.github.bizcub.simpleConfigLib.autoconfig.annotation.*;

@AutoConfig(name = "example", side = ConfigSide.CLIENT)
public class ExampleConfig {
    @Slider(min = 30, max = 240, step = 10)
    public int fpsLimit = 120;

    @Color(alpha = true)
    public int overlayColor = 0x80FF0000;
}
```

Register the class during client initialization.

```java
ConfigHolder<ExampleConfig> holder = ConfigHolder.register(ExampleConfig.class);
ExampleConfig config = holder.get();
```

Data is stored in `config/<name>.json`, where `<name>` is the value of `name()` from `@AutoConfig`.

Add `"text.example.title": "Overlay settings"` to `assets/example/lang/en_us.json` for the screen title. See [[Localization]] for translated option names.

## Open the editor

Inside a client screen factory with a `Screen parent` parameter, import `io.github.bizcub.simpleConfigLib.autoconfig.gui.ConfigScreens` and return the generated screen.

```java
return ConfigScreens.open(holder, parent);
```

See [[Opening the Screen]] for loader registration and [[Annotations]] for conditional controls and item pickers.

## Choosing a side

Use `CLIENT` for local visuals, `SERVER` for server-owned rules or `COMMON` for local settings that the server overrides while connected. Omitting `side` selects `COMMON`. Register synchronized classes on both sides from shared code. See [[Networking]].
