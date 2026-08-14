# Opening the Screen  
  
The settings screen is created with a single call:  
  
```java  
Screen screen = holder.createScreen(parentScreen);  
minecraft.setScreen(screen);  
```  
  
## Mod Menu Integration  
  
**Fabric (Mod Menu):**  
```java  
public class ModMenuIntegration implements ModMenuApi {  
    @Override  
    public ConfigScreenFactory<?> getModConfigScreenFactory() {  
        return MyConfig.getHolder()::createScreen;  
    }  
}  
```  
  
**Forge:**  
```java  
ModLoadingContext.get().registerExtensionPoint(  
    ConfigScreenHandler.ConfigScreenFactory.class,  
    () -> new ConfigScreenHandler.ConfigScreenFactory(  
        (mc, screen) -> holder.createScreen(screen)));  
```  
  
**NeoForge:**  
```java  
ModLoadingContext.get().registerExtensionPoint(  
    IConfigScreenFactory.class,  
    () -> (container, screen) -> holder.createScreen(screen));  
```  
  
The screen contains tabs by group (`@ConfigGroup` / `@Category`), Done/Cancel buttons and a reset button (active while Shift is held).