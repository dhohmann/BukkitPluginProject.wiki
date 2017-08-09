# Description
This plugin adds some recipes to the server. It also provides features for displaying recipes in inventories.

# Commands

| Command | Description |
| --- | --- |
| /recipelist | This command lists all available recipes on the server. It supports autocomplete. |
| /recipe enable \<recipe\> | This command enables the specified recipe, if it is provided by this plugin. |
| /recipe disable \<recipe\> | This command disables the specified recipe, if it is provided by this plugin. |
| /recipe \<recipe\> | This command displays the recipe in an inventory. |

# Configuration
Inside the configuration files, various changes can be applied to fulfill the desires of the server owner.

## config.yml
This configuration file enables or disables the recipes per default.

| Property | Description |
| --- | --- |
| recipes.nametag | Set this property to `true` to enable the nametag recipe. |
| recipes.netherstar | Set this property to `true` to enable the netherstar recipe. |
| recipes.saddle | Set this property to `true` to enable the saddle recipe. |

## languages/*.yml
All files inside the languages folder will be used for defining the metadata of the recipes.

| Property | Description |
| --- | --- |
| commands | Command related messages |
| commands.noserver | Message saying that the server is not allowed to issue the command. |
| commands.wrongargnumber | Message saying that more arguments are required. |
| commands.statechange.success | Message saying that the recipe change was successful. |
| commands.statechange.failure | Message saying that the recipe change failed. |
| commands.listrecipes.intro | This defines the header used for the list of all available recipes. |
| --- | --- |
| recipes | Recipe related messages |
| recipes.saddle.name | This defines the name of the saddle recipe. |
| recipes.saddle.description | This defines the description of the saddle recipe. |
| recipes.netherstar.name | see recipes.saddle.name |
| recipes.netherstar.description | see recipes.saddle.description |
| recipes.nametag.name | see recipes.saddle.name |
| recipse.nametag.description | see recipes.saddle.description |

