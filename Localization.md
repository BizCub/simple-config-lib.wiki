Localization is enabled via `@AutoConfig(translate = true)`. Without it, field labels are derived from the field names in a human-readable form.

Keys (when `translate = true`):

- Screen title: `text.<name>.title`
- Option: `text.<name>.option.<field>`
- Tooltip (`@Tooltip`): `text.<name>.option.<field>.tooltip`
- Group: `text.<name>.group.<groupId>`
- Enum value (`@EnumConfig(translate=true)`): `text.<name>.enum.<EnumClass>.<VALUE>`
- Field with a parent prefix: `text.<name>.option.<parent>.<field>`
- Object list (`@ListConfig(translateElements = true)`): `text.<name>.option.<listField>.element`

Supply a title key even when automatic option translation is off. Enum translation also requires class-level translation. If the enum overrides `toString()`, SCL uses its result as the translation key.

## Example

For `@AutoConfig(name = "example", translate = true, snakeCaseKeys = true)` and a field named `overlayColor` with `@Tooltip` and `@ConfigGroup("display")`, add these entries to `assets/example/lang/en_us.json`.

```json
{
  "text.example.title": "Overlay settings",
  "text.example.group.display": "Display",
  "text.example.option.overlay_color": "Overlay color",
  "text.example.option.overlay_color.tooltip": "Color used for the overlay background."
}
```

`snakeCaseKeys` converts field names, field prefixes, enum class names and enum constants. The config name and group ID keep their original spelling. JSON field names stay unchanged. See [[Annotations]].
