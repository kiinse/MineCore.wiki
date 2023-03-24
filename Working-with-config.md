## Config file

When the plugin is launched, the "config.yml" file is automatically copied from the jar (from the resources folder) to the plugin folder on the server.  
If "config.yml" is missing, then an empty file is created in the plugin folder. (If you don't want this, you can override the start() method in MineCorePlugin, but first look at what it contains.)

## Get values from config

To work with config = you need to call getConfiguration() in the main class.

```java
import kiinse.me.plugins.minecore.api.MineCorePlugin;
import kiinse.me.plugins.minecore.api.files.filemanager.YamlFile;

public final class TestPlugin extends MineCorePlugin {

    @Override
    public void onStart() throws Exception {
        YamlFile config = getConfiguration(); // Get config
        String text = config.getString(Config.MESSAGE_HELLO); // We take the string "message.hello" from the config.
    }

    @Override
    public void onStop() throws Exception {
        // Code on shutdown
    }

}
```

When specifying a key (In the case of the example - Config inherited from YamlKeys) - the key is converted to lower case, and all underscores are replaced with dots.

## Checking the config version

To check the version, add the line "config.version: (int) version" to the config. For example "config.version: 2".

If, when starting a newer version of the plugin, where the config version is higher than the one that was created earlier by the user, a message about this will be displayed in the console and a new version of the config will be created, and the old file will be renamed to "config.old.yml".

This check also applies to all Yaml files if they are handled through the "kiinse.plugins.api.darkwaterapi.files.filemanager.YamlFile" class.
