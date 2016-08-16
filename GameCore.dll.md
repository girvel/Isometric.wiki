GameCore.dll includes 3 main folders:

 * **Extensions** - extensions classes, sorted by first argument type
 * **Modules** - folder for all core modules
 * **Structures** - additional generic classes

# Modules

## PlayerModule

 * **Player** - player class. Includes player's resources, buildings, territories, leader (version 1.1 or more).
 * **PlayerData** - data class (singleton), contains common player data.


# More information

## About singletons

Singletons are using to keep common data. They are more functional than static classes; for example, singletons can be serialized, so it's possible to create game editor, which can edit common data.