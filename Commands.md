## Score
* `/se score <targets> <objective> tick [mod]` - store the number of game ticks into a score, [mod] is optional and is a modulus operation to perform on ticks.
* `/se score <targets> <objective> leveltick [mod]` - store the number of (persistent) level ticks into a score, [mod] is optional and is a modulus operation to perform on ticks.
* `/se score <targets> <objective> random <min> <max>` - store a random value between min (inclusive) and max (exclusive) into a score.
## Data
* `/se data tick [mod]` - returns the gameticks, to be used with other commands, [mod] is optional and is a modulus operation to perform on ticks.
* `/se data leveltick [mod]` - returns the (persistent) level ticks, to be used with other commands, [mod] is optional and is a modulus operation to perform on ticks.
* `/se data random <min> <max>` - returns a random number, to be used with other commands.
## Action
* `/se action <targets> dimteleport <dimension> <pos>` - teleport entities across dimensions.
* `/se action <targets> dimteleportspawn` - teleport all matching target players to their spawnpoint, or worldspawn if none exists.
* `/se action <targets> particle <type> [offset] [delta] [speed] [count] [forced]` - spawns particle(s) by a offset around the target entities.
## Misc
* `/se hud score [visible]` - toggles scoreboard HUD, sets it explicitly when visible flag is supplied