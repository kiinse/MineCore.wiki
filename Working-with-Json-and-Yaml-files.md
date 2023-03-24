DarkWaterAPI has two classes "JsonFile" and "YamlFile" inherited from "FilesManager", which allow you to more conveniently work with the corresponding files.

## Get json from file example

```java
import kiinse.me.plugins.minecore.api.MineCorePlugin;
import kiinse.me.plugins.minecore.api.exceptions.JsonFileException;
import kiinse.me.plugins.minecore.api.files.filemanager.JsonFile;
import org.json.JSONObject;

public class TestJson {

    private final JsonFile jsonFile;
    private final JSONObject jsonObject;

    public TestJson(MineCorePlugin plugin) throws JsonFileException {
        this.jsonFile = new JsonFile(plugin, File.DATA_JSON);
        this.jsonObject = jsonFile.getJsonFromFile();
    }

    public void save() throws JsonFileException{
        jsonFile.saveJsonToFile(jsonObject);
    }
}
```

## Get yaml from file example

```java
import kiinse.me.plugins.minecore.api.MineCorePlugin;
import kiinse.me.plugins.minecore.api.files.filemanager.YamlFile;

public class TestYaml extends YamlFile {

    public TestYaml(MineCorePlugin plugin) {
        super(plugin, File.DATA_YAML);
    }

    public String getHelloString() {
        return getString(Config.MESSAGE_HELLO);
    }
}
```

In both cases, if the specified file is not in the plugin jar and cannot be copied from it, then a new, empty file will be created in the plugin folder.

## Custom file class

If necessary, you yourself can inherit the abstract class "FilesManager" and make a class to work with any type of files.