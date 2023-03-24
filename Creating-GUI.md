MineCore provides tools for creating GUIs.
To do this, you need to create a class that inherits from GUI.

First, let's create some items that will be located in the GUI.

```java
import kiinse.me.plugins.minecore.api.gui.GuiAction;
import kiinse.me.plugins.minecore.api.gui.GuiItem;
import org.bukkit.Material;
import org.bukkit.inventory.ItemStack;
import org.jetbrains.annotations.NotNull;

public class ExitItem implements GuiItem {

    private final int slot;

    public ExitItem(int slot) {
        this.slot = slot; // Slot where the item will be
    }

    @Override
    public int slot() {
        return slot; //Return the slot where the item will be
    }

    @Override
    public @NotNull ItemStack itemStack() {
        return new ItemStack(Material.BARRIER); // Return the item type
    }

    @Override
    public @NotNull String name() {
        return "Exit"; //Return the name of the item
    }

    @Override
    public @NotNull GuiAction action() {
        return (player, type) -> {
            // Running code
        }; // Return the action when the item is clicked
    }
}
```

Now let's create the class itself

```java
import kiinse.me.plugins.minecore.api.MineCorePlugin;
import kiinse.me.plugins.minecore.lib.gui.MineGUI;
import org.jetbrains.annotations.NotNull;

public class TestGUI extends MineGUI {

    protected TestGUI(@NotNull MineCorePlugin plugin) {
        super(plugin);
    }

    @Override
    protected void onInventoryCreate(@NotNull MineCorePlugin mineCorePlugin) {
        setItem(new ExitItem(0)); //Place our item in the first cell
        setItem(new ExitItem(getSize()-2)); //Place our item in the penultimate cell
        setItem(new ExitItem(getSize()-1)); //Place our item in the last cell
    }
}
```

It remains only to call it during some action (For example, in a command):

```java
import kiinse.me.plugins.minecore.api.MineCorePlugin;
import org.bukkit.entity.Player;
import org.jetbrains.annotations.NotNull;

public class TestPlugin extends MineCorePlugin {

    @Override
    public void onStart() throws Exception {
        // Code at startup
    }

    @Override
    public void onStop() throws Exception {
        // Shutdown code
    }

    private void openGui(@NotNull Player player) {
        new TestGUI(this)
                .setLocale(Locale locale) // If necessary, you can set a specific language. The default is the player's language. It can be obtained inside the TestGUI class using the "getPlayerLocale()" method
                .setName("Its a test gui") // Set the name of the inventory. By default - there are random characters, but if necessary, you can set ".setName("")"
                .setRows(3) // Sets the number of lines. You can also use the setSize method instead of setRows
                .open(player); // We open this inventory to the player
    }
}
```

All is ready. A GUI of 27 slots will be opened with the name under the key "testgui_name" in the message files, in which the first slot and the last two will contain our item