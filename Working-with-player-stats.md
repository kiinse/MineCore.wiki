DarkWaterAPI keeps track of the number of different types of mobs killed by players and records them.
To get a quantity for a specific type:

```java
import kiinse.me.plugins.minecore.api.MineCorePlugin;
import kiinse.me.plugins.minecore.api.files.statistic.Statistic;
import kiinse.me.plugins.minecore.api.files.statistic.StatisticManager;
import org.bukkit.entity.EntityType;
import org.bukkit.entity.Player;

public class TestPlugin extends MineCorePlugin {

    @Override
    public void onStart() throws Exception {
        // Code at startup
    }

    @Override
    public void onStop() throws Exception {
        // Shutdown code
    }

    private int getCreeperKills(Player player) {
        StatisticManager statisticManager = getMineCore().getMineStatistic();
        Statistic playerStats = statisticManager.getPlayerStatistic(player);
        return playerStats.getStatistic(EntityType.CREEPER);
    }
}
```

You can also get all the statistics of the player:

```java
import kiinse.me.plugins.minecore.api.MineCorePlugin;
import kiinse.me.plugins.minecore.api.files.statistic.Statistic;
import kiinse.me.plugins.minecore.api.files.statistic.StatisticManager;
import org.bukkit.entity.EntityType;
import org.bukkit.entity.Player;

import java.util.Map;

public class TestPlugin extends MineCorePlugin {

    @Override
    public void onStart() throws Exception {
        // Code at startup
    }

    @Override
    public void onStop() throws Exception {
        // Shutdown code
    }

    private Map<EntityType, Integer> getPlayerStats(Player player) {
        StatisticManager statisticManager = getMineCore().getMineStatistic();
        Statistic playerStats = statisticManager.getPlayerStatistic(player);
        return playerStats.getAllStatistic();
    }
}
```