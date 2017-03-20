[**HOME**](https://github.com/dhohmann/BukkitPluginProject/wiki) > [**Plugins**](https://github.com/dhohmann/BukkitPluginProject/wiki/Plugins) > RecipePlugin

# Recipe Plugin

### Description
This plugin adds a few different custom recipes to the server.

### Commands

| Command | Argument | Description | Permission |
| --- |  --- | --- | --- |
| recipe | list | Lists all available custom recipes of this plugin (**not implemented yet**) | *none* |
|  | <name> | Displays the custom recipe specified by the name (**not implemented yet**) | *none* |
| recipe-admin enable | <name>| Enables the specified recipe (**not implemented yet**) | Operator |
| recipe-admin disable | <name> | Disables the specified recipe (**not implemented yet**) | Operator |

### Configuration
Inside the configuration file, various changes can be applied to fulfill the desires of the server owner.

#### Structure

```yml
recipes:
  nametag: enable
  netherstar: enable
  saddle: enable

names:
  nametag: Nametag  
  netherstar: Netherstar
  saddle: Leather Saddle
  
descriptions:
  nametag: Add some personality to the game
  netherstar: Twinkle, twinkle little star
  saddle: Useful for riding a pig
```

##### recipes

This property can be used for toggling the different recipes off/on.

##### names

This property defines the display names for every custom item.

##### descriptions

This property defines descriptions for every custom item. If no description is given, the item meta will not contain any information.


#### Notes

There will be new recipes added including recipes for furnaces.

