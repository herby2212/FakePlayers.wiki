# General
This page list the different config fields and their values.

***

## General
### OnlinePlayers
* The amount of faked players to simulate.
* _default: `8`_

### BalancePlayerCount
* Option to enable/disable the balancing of the player count consisting of real and fake players
* e.g. if the fakePlayerCount is 10 => +2 real players => -2 fake players = 8 fake players & 2 real players
* _default: `false`_

### defaultWorld
* The world the player get faked for.
  * It is recommended to use the default `e.g. Lobby world` of your server.
* _default: `world`_

### ProtocolLib
* Enable/disable the ProtocolLib mode. In this mode FakePlayers can be used alongside the ProtocolLib plugin.
  * The advanced mode for FakePlayers can't be use when this mode is active due to incompability reasons.

### Gamemode
* Sets which gamemode the faked players shall have on your server.
* _default: `CREATIVE`_

***

## AdvancedFakePlayers
This mode, in contrast to the normal mode, also simulates the players in your world with names and skins.

### Enabled
* Enable/disable this mode.
* _default: `true`_

### ReUseUUIDs
* If enabled each fake player will get assigned the same UUID across server restarts. If enabled a new UUID will be generated for a fake player at the sever start.
* This feature can be used for plugins that generate files on a UUID base, so that they don't create new files on server startup.
* _default: `disabled`_

### Skins
* If enabled the player heads in the tablist get the skin according to their name.
* _default: `true`_

### BlockCommandsToFakePlayers
* If enabled commands that are sent to a FakePlayer or containing a FakePlayer will be blocked
  * The command sender will receive no error message e.g. when sending a message to a FakePlayer it looks like he didn't answer
* _default: `true`_

### Names
* A list of names that represent the fake players names.
* The lists size should be equal or higher to the set amount of players to fake ([OnlinePlayers](https://github.com/herby2212/FakePlayers/wiki/Config#onlineplayers)).