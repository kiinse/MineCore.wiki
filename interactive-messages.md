## What's this?

Interactive messages are special tags in your message files.

Thanks to these HTML-like tags, you (and the users of your plugin) can set interesting properties in the text of your posts. For example, opening a URL on click, Copying text, etc.

## How to use it?

To use interactive messages, you need to write the following in the message files in the required message:

```html
<CMD=/command::This is a command>Click me</CMD>
- When you click on the text "Click on me" in the chat, the /command command will be executed

<URL=https://gitlab.com/::This is a link>Click me</URL>
- When you click on the text "Click on me" in the chat, you will be prompted to go to the site "https://gitlab.com/"

<COPY=Hello World!::Click to copy>Click me</COPY>
- When you click on the text "Click on me" in the chat, the text "Hello World!" will be copied to the clipboard.

<HOVER=This is hover!>Point at me</HOVER>
- When you hover over the text "Point at me" in the chat, a context menu will be displayed with the text "This is hover!"
```

When using this function, it is not necessary to specify "::Text" for the context menu. If this text is not specified, hover will display what is running.

## Sending interactive messages

To send an interactive message, you must use the MineMessagesUtils class.

```java
MessagesUtils messagesUtils = new MineMessagesUtils(this);
messagesUtils.sendMessageWithPrefix(player, Message.INTERACTIVE_TEST);
```

### "en.json" file in "messages" folder

```json
{
   "prefix": "&b[&6MineCore&b]: ",
   "interactive_test": "<CMD=/command::&6Command Example>&aCommand</CMD>, <URL=https://kiinse.me/::&6Url Example>&aURL</URL>, <HOVER=&6Hover example>&aHover </HOVER>, <COPY=Hello World!::&6Copy Example>&aCopy</COPY>"
}
``` 