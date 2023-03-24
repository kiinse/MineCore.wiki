DarkWaterAPI provides an easier way to create a connection to Postgresql. To do this, you need to make a class that inherits from Postgresql. JOOQ is used to communicate with Postgresql

```java
import kiinse.me.plugins.minecore.api.MineCorePlugin;
import kiinse.me.plugins.minecore.api.databases.Postgresql;
import kiinse.me.plugins.minecore.api.databases.SQLConnectionSettings;
import kiinse.me.plugins.minecore.api.files.filemanager.YamlFile;
import org.jetbrains.annotations.NotNull;
import org.jooq.DSLContext;
import org.postgresql.Driver;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;


public class TestSQL extends Postgresql {

    private final YamlFile config;

    public TestSQL(@NotNull MineCorePlugin plugin) throws SQLException {
        super(plugin);
        this.config = plugin.getConfiguration();
    }

    @Override
    public void createDataBases(@NotNull DSLContext context) {
        context.createTableIfNotExists(Players.PLAYERS)
                .columns(Players.PLAYERS.ID)
                .columns(Players.PLAYERS.UUID)
                .columns(Players.PLAYERS.NAME)
                .columns(Players.PLAYERS.VALUE)
                .primaryKey(Players.PLAYERS.ID)
                .execute();
        // Create the necessary table with fields (ID (master key), UUID, Name, Value)
    }

    @Override
    public @NotNull Connection registerConnection(@NotNull SQLConnectionSettings settings) throws SQLException {
        DriverManager.registerDriver(new Driver()); // Register the org.postgresql.Driver
        return DriverManager.getConnection(getURL(settings) + settings.getDbName(), getProperties(settings));
        // Create a connection
    }

    @Override
    public @NotNull SQLConnectionSettings getSettings(@NotNull MineCorePlugin mineCorePlugin) {
        return new SQLConnectionSettings()
                .setDbName(config.getString(Config.PG_DBNAME))
                .setHost(config.getString(Config.PG_HOST))
                .setLogin(config.getString(Config.PG_LOGIN))
                .setPassword(config.getString(Config.PG_PASSWORD));
        // Specify connection data. In this case, they are taken from the config.
    }
}
```
It remains only to call this class and do something with it.

```java
import kiinse.me.plugins.minecore.api.MineCorePlugin;

public final class TestPlugin extends MineCorePlugin {

    private TestSQL sql;

    @Override
    public void onStart() throws Exception {
        sql = new TestSQL(this);
        sql.getContext(); // And perform some action using JOOQ
    }

    @Override
    public void onStop() throws Exception {
        Connection connection = sql.getConnection();
        if (connection != null && !connection.isClosed()) {
            connection.close();
        }
        // Closing the connection to Postgresql
    }

}
```

