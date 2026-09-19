The settings screen is created with a single call:

```java
Screen screen = ConfigScreens.open(holder, parentScreen);
minecraft.setScreen(screen);
```

## open() overloads

`ConfigScreens` provides several ways to open a screen, so a mod can show  
only its own configs instead of every registered holder:

```java  
// Single config (opens that config's screen directly)  
ConfigScreens.open(holder, parent);  
  
// All registered configs across all mods (hub if more than one)  
ConfigScreens.open(parent);  
  
// Only configs whose name() equals modId or starts with "modId/"  
ConfigScreens.open(modId, parent);  
  
// An explicit set of holders (hub if more than one)  
ConfigScreens.open(parent, holderA, holderB...);  
```  

When more than one holder is passed, a `ConfigHubScreen` listing the configs  
is returned; with exactly one holder its screen is opened directly; with none,  
the `parent` screen is returned unchanged.

## Mod Menu Integration

**Fabric (Mod Menu):**
```java
public class ModMenuIntegration implements ModMenuApi {
    @Override
    public ConfigScreenFactory<?> getModConfigScreenFactory() {
        return parent -> ConfigScreens.open(MyConfig.getHolder(), parent);
    }
}
```

**Forge:**
```java
ModLoadingContext.get().registerExtensionPoint(
    ConfigScreenHandler.ConfigScreenFactory.class,
    () -> new ConfigScreenHandler.ConfigScreenFactory(
        (mc, screen) -> ConfigScreens.open(holder, screen)));
```

**NeoForge:**
```java
ModLoadingContext.get().registerExtensionPoint(
    IConfigScreenFactory.class,
        () -> (container, screen) -> ConfigScreens.open(holder, screen));
```

The screen contains tabs by group (`@ConfigGroup` / `@Category`), Done/Cancel buttons and a reset button (active while Shift is held).