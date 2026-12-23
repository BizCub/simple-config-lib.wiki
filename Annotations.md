## @AutoConfig (class)

| Parameter | Default | Purpose |
| :--- | :--- | :--- |
| `name()` | — (required) | Config name; used for the file name (unless `fileName()` is set) and as the translation key prefix. |
| `fileName()` | `""` | Override the on-disk file name (`config/<fileName>.json`). Empty means fall back to `name()`. |
| `side()` | `ConfigSide.COMMON` | Config side: `CLIENT` (local), `SERVER` (server-stored, synced), `COMMON` (local-edited, server-synced). |
| `snakeCaseKeys()` | `false` | Convert field and enum key parts to snake_case. See [[Localization]]. |
| `translate()` | `false` | Enable localization via translation keys. |

Import annotations from `io.github.bizcub.simpleConfigLib.autoconfig.annotation`. `ConfigSide` is imported from `io.github.bizcub.simpleConfigLib.autoconfig`.

## Field Annotations

| Annotation | Parameters | Purpose |
| :--- | :--- | :--- |
| `@BooleanConfig` | `yesNo()` = `true` | Boolean display: `Yes/No` (default) or `On/Off` when `yesNo = false`. |
| `@Slider` | `min()`, `max()`, `step()` = `1` | Integer slider for `int`/`Integer`. |
| `@Color` | `alpha()` = `false` | Color picker for `int`/`Integer`; `alpha = true` — with transparency. |
| `@EnumConfig` | `translate()` = `false` | Localize enum values (works together with `@AutoConfig(translate=true)`). |
| `@ListConfig` | `expanded = false`, `expandElements = true`, `addToFront = false`, `editable = true`, `translateElements = false` | Configure the list, its object rows and insertion order. |
| `@ConfigGroup` | `value()` | Places the field into a tab/group with the given key. |
| `@Category` | `expanded()` = `false` | A nested object shown as an expandable category. |
| `@Tooltip` | — | Tooltip (requires a translation key). |
| `@TextConfig` | `maxLength = 256` | Limit text input. |
| `@ItemSelector` | `blocksOnly = false` | Pick item or block IDs for strings and string lists. |
| `@DecimalSlider` | Required `min`, `max`, `step`, optional `percent = false` | Edit floating-point values. |
| `@DependsOn` | Required `field`, `value = {"true"}`, `invert = false`, `hide = false` | Disable or hide a row based on another field. |
| `@HiddenInGui` | None | Store a field without showing it in the editor. |

## Input examples

Place these fields inside an `@AutoConfig` class.

```java
@TextConfig(maxLength = 32)
public String label = "Home";

@ItemSelector
public String icon = "minecraft:compass";

@ItemSelector(blocksOnly = true)
public java.util.List<String> blocks =
        new java.util.ArrayList<>(java.util.List.of("minecraft:stone"));

@DecimalSlider(min = 0, max = 1, step = 0.05, percent = true)
public double opacity = 0.75;
```

The slider shows 75% and stores `0.75`. Use a positive step. See [[Widgets and Types]] for list support.

## Conditional controls

```java
public boolean enabled = true;

@DependsOn(field = "enabled")
public int radius = 8;

@DependsOn(field = "radius", value = "5..16", hide = true)
public boolean showBoundary = true;

public enum Mode { AUTO, MANUAL, CUSTOM }
public Mode mode = Mode.AUTO;

@DependsOn(field = "mode", value = {"MANUAL", "CUSTOM"})
public String preset = "default";

@DependsOn(field = "enabled", invert = true)
public boolean showDisabledMessage = true;

@HiddenInGui
public int schemaVersion = 1;
```

- `field` names another instance field declared on the same object. Use its Java name even with translated labels.
- Any matching `value` satisfies the condition. `invert` reverses the combined result. Boolean values accept `true` or `false`. Strings and enum constant names match exactly.
- For `int`, `long`, `float` and `double` (including boxed types), use an exact number or an inclusive range such as `5..16`, `..16` or `5..`.
- A failed condition disables the row. Set `hide = true` to remove it from view instead. Each condition reads the source value, even if the source control is disabled.
- An invalid condition is logged and ignored. Check the same condition in your mod logic if it affects gameplay.

`@HiddenInGui` keeps a field in JSON. The editor's full reset skips top-level fields marked with this annotation. A temporarily hidden `@DependsOn` field has no such protection. See [[Configuration Class]] for programmatic resets.
