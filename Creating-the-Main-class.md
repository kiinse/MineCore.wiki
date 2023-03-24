For many functions to work, DarkWaterJavaPlugin must be used instead of JavaPlugin inheritance in the main plugin class.

```java
import kiinse.plugins.me.minecore.api.MineCorePlugin ;

public final class TestPlugin extends MineCorePlugin {

    @Override
    public void onStart() throws Exception {
        // Code at startup
    }

    @Override
    public void onStop() throws Exception {
        // Shutdown code
    }

}
```