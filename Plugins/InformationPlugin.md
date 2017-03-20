[**HOME**](https://github.com/dhohmann/BukkitPluginProject/wiki) > [**Plugins**](https://github.com/dhohmann/BukkitPluginProject/wiki/Plugins) > InformationPlugin

# Information Plugin

### Description
This plugin gives the server owner the possibility to display information for each player.
It makes use of the vanilla scoreboard which is displayed on the right side of the screen. By default, the display area is hidden, it has to be enabled by the client.

### Commands

| Command | Argument | Description | Permission |
| --- |  --- | --- | --- |
| info-toggle | *not available* | Toggles the visibility of the display area | *none* |
| itoggle | *not available* | see: *info-toggle* |  |
| info-reload | *not available* | Reloads the configuration file, the display area will be reset | *none* |
| ireload | *not available* | see: *info-reload* |  |

### Configuration
Inside the configuration file, various changes can be applied to fulfill the desires of the server owner. Some special placeholder are supported and may be extended in the future.

#### Structure

```yml
information:
  start-lines:
  - '******************************************'
  - 'Hints for Information Plugin'
  - '******************************************'
  - ' >> /info-toggle: hide/show info panel'
  - '******************************************'
  enabled: true
  title: Information
  lines:
  - 'Server: %server%'
  - 'Real time: %realtime%'
  - 'World time: %worldtime%'
  - 'Player online: %online_players%'
  - 'Difficulty: %difficulty%'
  - 'Plugins: %plugin_list%'
```

##### startlines

This property defines the lines which are showed to every player on joining the server. Make sure to use a list, even for a single line.

##### enabled

This property defines whether the information plugin should be accessible or not.

##### title

This property defines the header of the scoreboard.

##### lines

This property defines the content of the scoreboard and contains a list of lines. Various placeholders are supported:

* server - Returns the server location
* realtime - Returns the time of the java runtime
* worldtime - Returns the time of the minecraft map
* online_players - Returns the number of players playing on the server
* difficulty - Returns the difficulty (EASY, NORMAL, HARD, PEACEFUL)
* plugin_list - Returns a list of all installed plugins (**experimental**)

The placeholders have to be surrounded by "%", i.e. "%server%".


#### Notes

Some aspects of the plugin may change in the future.

