## Messaging files

When the plugin is launched, the "messages" folder from the jar is automatically copied to the plugin folder.  
If "messages" is missing, then an empty folder is created in the plugin directory. (If you don't want this, you can override the start() method in MineCorePlugin, but first look at what it contains.)

The "messages" folder should contain json files named "Language.json". For example: "en.json" and "ru.json". The folder must be in the resources directory. 

File structure in the end:

```txt
.
└── resources
    └── messages
        ├── en.json
        └── ru.json
```

### File "en.json":

```json
{
  "prefix": "&b[&6MineCore&b]: ",
  "message_hello": "Hello player!"
}
```

### File "ru.json":

```json
{
  "prefix": "&b[&6MineCore&b]: ",
  "message_hello": "Привет, игрок!"
}
```

## Sending messages

To send messages you just need to initialize the MineMessagesUtils class:

```java
import kiinse.me.plugins.minecore.api.MineCorePlugin;
import kiinse.me.plugins.minecore.api.files.messages.MessagesUtils;
import kiinse.me.plugins.minecore.lib.files.messages.MineMessagesUtils;
import org.bukkit.entity.Player;

public final class TestPlugin extends MineCorePlugin { // Main class

    @Override
    public void onStart() throws Exception {
        // Code at startup
    }

    @Override
    public void onStop() throws Exception {
        // Shutdown code
    }

    private void sendMessageToPlayer(Player player) {
        MessagesUtils messagesUtils = new MineMessagesUtils(this);
        messagesUtils.sendMessageWithPrefix(player, Message.MESSAGE_HELLO); // We send to player the message "message_hello" from the json file.
        // This text will correspond to the selected localization of the player.
    }
}
```

When specifying a key (In the case of the example - Message, inherited from Messageskeys) - the key is converted to lowercase.  
You can also get text from a file using the **getMessages()** and **getLocales()** methods in MineCore:

```java
import kiinse.me.plugins.minecore.api.MineCorePlugin;
import kiinse.me.plugins.minecore.api.files.locale.PlayerLocales;
import kiinse.me.plugins.minecore.api.files.messages.Messages;
import org.bukkit.entity.Player;

public final class TestPlugin extends MineCorePlugin {

    @Override
    public void onStart() throws Exception {
        // Code at startup
    }

    @Override
    public void onStop() throws Exception {
        // Shutdown code
    }

    private void sendMessageToPlayer(Player player) {
        Messages messages = getMessages();
        // We receive messages

        PlayerLocales locales = getMineCore().getPlayerLocales();
        // We get the players localizations

        player.sendMessage(messages.getStringMessageWithPrefix(locales.getLocale(player), Message.MESSAGE_HELLO));
        // Send a message_hello message from a file according to the player's language
    }

}
```

**Important note:** If, for example, you try to send a message with a key that does not exist, no error will occur. It will just send the name of that key.

## Replacement

The MineMessagesUtils class in some methods supports the replacement of words in the text.
For example, we have in the message files the key "test_message": "Hi, {PLAYER}".
There are two ways to replace "{PLAYER}" in this message:

### First:

Using the "Replace" enum which was inherited from the ReplaceKeys interface

```java
MessagesUtils messagesUtils = new MineMessagesUtils(this);
messagesUtils.sendMessageWithPrefix(player, Message.TEST_MESSAGE, Replace.PLAYER, MinePlayerUtils.getPlayerName(player));
```

### Second:

Using a regular string

```java
MessagesUtils messagesUtils = new MineMessagesUtils(this);
messagesUtils.sendMessageWithPrefix(player, Message.TEST_MESSAGE, "{PLAYER}", MinePlayerUtils.getPlayerName(player));
```

In both cases, the word "{PLAYER}" will be replaced with the player's name.