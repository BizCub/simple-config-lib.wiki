The field type determines the widget automatically:

| Field type | Widget |
| :--- | :--- |
| `boolean` / `Boolean` | Toggle button (`@BooleanConfig`) |
| `int`/`Integer` + `@Slider` | Slider |
| `int`/`Integer` + `@Color` | Color picker |
| `enum` | Cycle button to select a value |
| `String` | Text field |
| `String` + `@TextConfig` | Text field with a length limit |
| `String` + `@ItemSelector` | Searchable item or block picker |
| `float`/`Float`, `double`/`Double` + `@DecimalSlider` | Decimal slider with optional percentage display |
| numeric (`long`, `float`, `double`, ...) | Text field with number parsing |
| `Component` | Display only (label text, not saved) |
| `List<...>` | Editable list (`@ListConfig`) |
| nested object + `@Category` | Expandable section inside the current tab |

Use `@ConfigGroup("display")` to put related fields in the same tab. Use `@Category` for a nested object within that tab.

## Lists

Supported list elements: `String`, `Integer`, `Long`, `Float`, `Double`, `Boolean`, `Component`, as well as nested objects. For `List<Integer>` you can combine it with `@Slider` or `@Color`. Lists of components are display-only. For object rows, provide a concrete class with initialized fields and a public no-argument constructor.

- `List<String>` supports `@TextConfig` for text input or `@ItemSelector` for IDs.
- `List<Float>` and `List<Double>` use number fields. Decimal sliders apply to individual floating-point fields.
- `@ListConfig(expanded = true, addToFront = true)` opens the list expanded and puts new entries first.

See [[Annotations]] for examples and [[Editor Controls]] for reordering, resetting and switching input modes.
