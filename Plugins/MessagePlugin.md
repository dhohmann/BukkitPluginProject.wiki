[**HOME**](https://github.com/dhohmann/BukkitPluginProject/wiki) > [**Plugins**](https://github.com/dhohmann/BukkitPluginProject/wiki/Plugins) > MessagePlugin


# Message Plugin

### Description

This plugin provides simple formatting for event messages or prefixes. Additionally it enables automatic messages after a certain period of time.

### Commands

No commands are available.

### Configuration
Inside the configuration file, various changes can be applied to fulfill the desires of the server owner.

#### Structure

```yml
messages:
  playerjoin: '%player% joins the server'
  playerleave: '%player% leaves the server'
  playerkick: '%player% was kicked from the server (%reason%)'
  playerdeath: '%player% was killed by %killer%'
chat-prefix:
  player: '%player% >> %message%'
  server: 'Server >>'
automessages:
  enabled: true
  repeat-minutes: 10
  list:
    -[AutoMessage] Welcome to the server
    -[AutoMessage] Welcome to the server
    -[AutoMessage] Welcome to the server
```

##### messages

This property provides custom message for specific events. Some placeholders are supported.

* player - Returns the name of the player causing the event
* killer - Returns the name of the killer.

##### chat-prefix

This property defines the prefixes that are used for customising the chat look and feel.

##### automessages

This property defines the behaviour of the automatic messages. If enable is set to false, no messages will be send to players. The next message that will be displayed is randomly chosen from the list of specified texts.

#### Notes

Color codes are supported.