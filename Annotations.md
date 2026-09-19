## @AutoConfig (class)

| Parameter | Default | Purpose |
| :--- | :--- | :--- |
| `name()` | — (required) | Config name; used for the file name (unless `fileName()` is set) and as the translation key prefix. |
| `fileName()` | `""` | Override the on-disk file name (`config/<fileName>.json`). Empty means fall back to `name()`. |
| `side()` | `ConfigSide.COMMON` | Config side: `CLIENT` (local), `SERVER` (server-stored, synced), `COMMON` (local-edited, server-synced). |
| `snakeCaseKeys()` | `false` | Convert translation keys to snake_case. |
| `translate()` | `false` | Enable localization via translation keys. |

`ConfigSide` is imported from `io.github.bizcub.simpleConfigLib.autoconfig`.

## Field Annotations

| Annotation | Parameters | Purpose |
| :--- | :--- | :--- |
| `@BooleanConfig` | `yesNo()` = `true` | Boolean display: `Yes/No` (default) or `On/Off` when `yesNo = false`. |
| `@Slider` | `min()`, `max()`, `step()` = `1` | Integer slider for `int`/`Integer`. |
| `@Color` | `alpha()` = `false` | Color picker for `int`/`Integer`; `alpha = true` — with transparency. |
| `@EnumConfig` | `translate()` = `false` | Localize enum values (works together with `@AutoConfig(translate=true)`). |
| `@ListConfig` | `expanded()`, `addToFront()`, `editable()` = `true`, `translateElements()`, `expandElements()` | Configure list display. |
| `@ConfigGroup` | `value()` | Places the field into a tab/group with the given key. |
| `@Category` | `expanded()` = `false` | A nested object shown as an expandable category. |
| `@Tooltip` | — | Tooltip (requires a translation key). |