Open **Simple Config Lib** in your mod list and choose its configuration screen. On Fabric, use Mod Menu. These preferences affect SCL editors on your client and are stored in `config/simple_config_lib.json`.

| Setting | JSON field | Default | Effect |
| --- | --- | --- | --- |
| Maximum tooltip width | `tooltipMaxWidth` | 200 | Wrap descriptions at 100–500 GUI pixels, in steps of 10. |
| Accent color | `accentColor` | `#66BBFF` | Highlight drag handles, the dragged entry and the insertion line. The JSON value is an integer. |
| Maximum editor width | `editorMaxWidth` | 420 | Limit setting rows to 320–1000 GUI pixels, in steps of 20. |
| Always show search | `alwaysShowSearch` | Off | Keep search visible without pressing **Ctrl+F**. Escape clears a search before closing the editor. |
| Open sliders as number fields | `slidersAsNumbers` | Off | Start with exact numeric input. Right-click a row to switch modes individually. |

The window width also limits both width settings. If increasing the maximum has no visible effect, try a wider window or a smaller GUI scale.

See [[Editor Controls]] for shortcuts and saving.
