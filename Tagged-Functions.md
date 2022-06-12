These tagged functions are automatically ran when the relevant event matches, these run per player and in context of the player (`@s`, `@p`)

## Build-in Tags
* `scoreext:player_join` - runs on join.
* `scoreext:player_load` - runs on datapack (re)load, guaranteed to be before "player_tick" unlike vanilla's load/tick.
* `scoreext:player_respawn` - runs after player respawn
* `scoreext:player_end_conquered` - runs after player respawn, after the beat game screen (the_end -> overworld)
* `scoreext:player_leave_dim` - runs before a player enters a new dimension.
* `scoreext:player_cancel_leave_dim` - runs when a dimension warp is cancelled, while leaving.
* `scoreext:player_enter_dim` - runs after player enters a new dimension
* `scoreext:player_cancel_enter_dim` - runs when a dimension warp is cancelled, while entering.
* `scoreext:player_tick` - runs every tick

## Definition
To define these in a datapack add a new file in: `YourDataPack\data\scoreext\tags\functions`, for instance: `player_tick.json`
```
{
    "values": [
        "mydata:player_tick"
    ]
}
```
This in turn will look for a function to run, located at the path/filename specified ie: `YourDataPack\data\mydata\functions\player_tick.mcfunction`