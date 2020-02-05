The main command in the plugin is `/cobblegen`, but this command has three aliases that can replace the main command. These aliases are:
* `/cobblegenerator`
* `/ccg`
* `/oregen`
* `/oregenerator`

In the following section will the main command be used, but can be replaced by the aliases in-game.

Commands | Permissions | Usage
--- | --- | --- 
`/cobblegen` | `None` | `Shows the main GUI to choose between the different tiers`
`/cobblegen help` | `None` | `Shows all the non-admin commands`
`/cobblegen tier` | `customcobblegen.tier` | `Shows your current tier`
`/cobblegen tier (player)` | `customcobblegen.tier.other` | `Shows the current tier of a given player`
`/cobblegen admin` | `customcobblegen.admin` | `Shows the usages of the admin command`
`/cobblegen admin reload` | `customcobblegen.admin.reload` | `Reloads the plugin config.yml, lang.yml and the data folder`
`/cobblegen admin forcesave` | `customcobblegen.admin.forcesave` | `Forces the server to save the data/players.yml file`
`/cobblegen admin settier (Player) (Class) (Level)` | `customcobblegen.admin.settier` | `Sets the current tier for a specific player`
`/cobblegen admin givetier (Player) (Class) (Level)` | `customcobblegen.admin.givetier` | `Adds a specific tier to a players purchased tiers list`
`/cobblegen admin forcebuy (Player) (Class) (Level)` | `customcobblegen.admin.forcebuy` | `Forces a player to buy a tier even if the player can't afford the tier`

## Custom permissions
The plugin gives the ability to make tier "classes". This can, for example, be a VIP class. A custom class is all class besides the "default" class. These classes are only accessible with the right permissions. The permissions are dynamic and change depending on the class name. The custom permission is `customcobblegen.generator.custom` where ytou replace the "custom" part with the class name. For example, if you had a VIP class for all the people with a VIP rank, then you add the `customcobblegen.generator.vip` permissions to their rank.

## Other permissions

### Permissions for signs
Permissions | Usage
--- | --- 
`customcobblegen.signs.use.*` | `Gives permission to use all types of signs`
`customcobblegen.signs.use.gui` | `Gives permission to use the GUI signs`
`customcobblegen.signs.use.select` | `Gives permission to use the select signs`
`customcobblegen.signs.use.buy` | `Gives permission to use the buy signs`
`customcobblegen.signs.create.*` | `Gives permission to create/remove all types of signs`
`customcobblegen.signs.create.gui` | `Gives permission to create/removethe GUI signs`
`customcobblegen.signs.create.select` | `Gives permission to create/remove the select signs`
`customcobblegen.signs.create.buy` | `Gives permission to create/remove the buy signs`
