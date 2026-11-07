# Commands

All Palworks commands start with `/palworks` and need **operator permissions** (level 2, the same
as `/gamemode`). They're mainly for debugging and server admins. You don't need them to play.

Commands marked "nearest" act on the closest Pokémon you own.

| Command | What it does |
|---|---|
| `/palworks debug` | Turns worker activity messages in chat on or off for you, such as "Charmander is now a worker". |
| `/palworks inspect worker` | Shows the state of the nearest worker: its suitabilities, current job and so on. |
| `/palworks jobs` | Lists the jobs the mod has found, which are reserved, and the active workers. |
| `/palworks worker inventory` | Prints the nearest worker's inventory and current job in chat. |
| `/palworks worker openinv` | Opens the nearest worker's inventory screen. |
| `/palworks worker clearinv` | Deletes everything in the nearest worker's inventory. **The items are destroyed.** |
| `/palworks worker clear` | Clears every worker's job reservation, which helps when workers get stuck. |
| `/palworks worker enable` | Marks the nearest Pokémon as a worker. |
| `/palworks worker disable` | Marks the nearest Pokémon as not a worker. |

## Verbose logging

For development, start the game with the JVM argument `-Dpalworks.debug=true` to write detailed
worker and job logs to the game log. It's off by default because it's very chatty.
