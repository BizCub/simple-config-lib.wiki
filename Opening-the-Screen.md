The settings screen is created with a single call:  
  
```java  
Screen screen = AutoConfigScreen.create(holder, parentScreen);  
minecraft.setScreen(screen);
```  
  
## Mod Menu Integration  
  
**Fabric (Mod Menu):**  
```java  
public class ModMenuIntegration implements ModMenuApi {
    @Override
    public ConfigScreenFactory<?> getModConfigScreenFactory() {
        return parent -> AutoConfigScreen.create(MyConfig.getHolder(), parent);
    }
}
```
  
**Forge:**
```java
ModLoadingContext.get().registerExtensionPoint(
    ConfigScreenHandler.ConfigScreenFactory.class,
    () -> new ConfigScreenHandler.ConfigScreenFactory(
        (mc, screen) -> AutoConfigScreen.create(holder, screen)));
```

**NeoForge:**
```java
ModLoadingContext.get().registerExtensionPoint(
    IConfigScreenFactory.class,
    () -> (container, screen) -> AutoConfigScreen.create(holder, screen));
```

The screen contains tabs by group (`@ConfigGroup` / `@Category`), Done/Cancel buttons and a reset button (active while Shift is held).