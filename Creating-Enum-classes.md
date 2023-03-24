## Classes

Most of the methods in the classes for working with config, messages and files require keys in the form of Enum classes.  
Therefore, it is desirable to immediately create four Enum classes:

| Enum inherited from                                    | Description                                   |
|--------------------------------------------------------|-----------------------------------------------|
| MessageKeys                                            | This enum will allow you to send messages from your locale files without using String keys.                             |
| FilesKeys                                              | This enum will allow you to work with files in the plugin folder. Also without the need to independently create a File object.   |
| YamlKeys                                               | This enum will allow you to get values ​​from your config file without having to specify the path to the value via String.           |
| PermissionKeys | This enum will allow you to check if a player has permissions without using String values. This enum is only used in the PlayerUtils class.  |

## Why Enums?

Of course, you might be asking, "Why don't you like String? Did it humiliate you?".  
I insist on using Enum instead of specifying String for three main reasons:

1. Beauty. Enum doesn't clutter up the overall look of the code as much as String. It's more pleasing to the eye.

2. Convenience. You need to fill the enum only once with the desired values ​​and then the IDE will tell you what values ​​it contains. You cannot make a mistake in the key.

3. Ease of change. For example, if you change a key in a message file or config file, then you won't need to search through all the files where it was used to replace it. You can simply refactor the desired value in enum in your IDE. The IDE itself will find all its uses and replace them.