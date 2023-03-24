The main class inheriting from MineCorePlugin has a **sendLog** method.
This method supports colored text that is not displayed (and does not interfere with reading) in the log file.

```java
import kiinse.me.plugins.minecore.api.MineCorePlugin;
import java.util.logging.Level;

public final class TestPlugin extends MineCorePlugin {

    @Override
    public void onStart() throws Exception {
        sendLog("Hello World!");
        // Sending info log, default text color is green. You can specify a color here with &.

        sendLog("&cHello World!");
        // Sending info log, text color is red

        sendLog(Level.CONFIG, "Hello World!");
        // Sending a debug log, the default text color is yellow (Display is enabled in the DarkWaterAPI config file, in the "debug" field). You can specify a color here with &.

        sendLog(Level.WARNING, "Hello World!");
        // Sending warning log, default text color is yellow. You can specify a color here with &.

        sendLog(Level.SEVERE, "Hello World!");
        // Sending Error log, text color does not change
    }

    @Override
    public void onStop() throws Exception {
        // Shutdown code
    }

}
```