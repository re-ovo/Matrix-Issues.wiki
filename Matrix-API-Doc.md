# Matrix API
The following shows how to use MatrixAPI

## MatrixAPI
**Before calling the API, you need to obtain an instance of the API class**  
`MatrixAPI api = MatrixAPIProvider.getAPI();`

**Methods in the API:**  
`double getTPS()`: Get the current TPS value of the server  

`int getLatency(Player player)`: Get the player's latency(ping)  

`void setViolations(Player player, HackType hackType, int violations)`: Set the Violation Level of a certain check of the player  

` int getViolations(Player player, HackType hackType)`: Get the Violation Level of a certain check of the player  

`boolean isEnable(HackType hackType)`: Determine whether the check is enabled  

`void setEnable(HackType hackType, boolean enable)`: Set whether a check is enabled  

`boolean isBypass(Player player)`: Check if the player can bypass anti-cheat  

`boolean hasVerbose(Player player)`: Get whether the player can see the verbose message  

`void setVerbose(Player player, boolean enable)`: Set whether the player can see everyone's verbose messages  

`void setVerbose(Player player, boolean enable, Player target)`: Set whether the player can see the verbose message of a certain player  

`void reloadPermissionCache(Player player)`: Reload the permission cache system

`void flag(Player player, HackType hackType, String message, String component, int vlAddd)`: Mark this player using cheating  

`void tempBypass(Player player, HackType hackType, Long milliseconds)`: Allows players to temporarily bypass certain checks  

`void registerClientBlock(Block blockLoc)`: Register the block at this location as a "client block"  


## Events
#### PlayerViolationEvent
Triggered when a player is detected cheating

#### PlayerViolationCommandEvent
Triggered when a punishment command is executed