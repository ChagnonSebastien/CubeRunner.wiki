<a name="top"/>
Do **/cr help** in game to get the complete list

## Table of Contents

* [Player Commands](#player)
* [Admin Commands](#admin)

<a name="player"/>
### Player Commands [(top)](#top)

| Command | Description | Permission |
| ------- | ----------- | ---------- |
| **/cr** | Get the plugins's description | - |
| **/cr help [category] [page]** | Get all CubeRunner's commands | - |
| **/cr info** | Gives all the information about a certain arena. The amount of information varies depending on the player's permissions | cuberunner.player.info; cuberunner.admin.info |
| **/cr list** | Opens a GUI with the list of all arenas | cuberunner.player.list |
| **/cr join** | Opens a GUI with the list of all arenas. Click a specific arena to join it | cuberunner.player.play.join |
| **/cr join <arena>** |  Automaticly join the lobby and the game | cuberunner.player.play.join |
| **/cr quit** | Quit your current game |  cuberunner.player.play.quit |
| **/cr stats** | Take a look at all your stats, challenges, and the top 10 players for the different stats | cuberunner.player.stats |
| **/cr start** |  Start the countdown before the game starts | cuberunner.player.play.start |
| **/cr language** | Get the available languages list | cuberunner.player.language |
| **/cr language <language>** | Set your language to the selected language | cuberunner.player.language |

<a name="admin"/>
### Admin Commands [(top)](#top)

| Command | Description | Permission |
| ------- | ----------- | ---------- |
| **/cr new <arena>** | Creates a new arena | cuberunner.admin.edit.new |
| **/cr delete <arena>** | Delete an arena | cuberunner.admin.edit.delete |
| **/cr setlobby <arena>** | Set an arena's lobby | cuberunner.admin.edit.lobby |
| **/cr setstartpoint <arena>** | Set the game's starting point for an arena | cuberunner.admin.edit.startpoint |
| **/cr setzone <arena>** | *Must* first have a cuboid world edit selection for executing this command. Set an arena's zone where the players can move and blocks can spawn | cuberunner.admin.edit.zone |
| **/cr setcolor <arena>** | Set the pillar's block's type for an arena | cuberunner.admin.edit.color |
| **/cr setminplayer <arena> <amount>** | Set the minimum amount of players for an arena | cuberunner.admin.edit.amountplayer.minplayer |
| **/cr setmaxplayer <arena> <amount>** | Set the maximum amount of players for an arena | cuberunner.admin.edit.amountplayer.maxplayer |
| **/cr reload** | Reload the config, the language files and the player data | cuberunner.admin.reload |
