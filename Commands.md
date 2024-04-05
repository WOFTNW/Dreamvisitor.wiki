# Minecraft

## aradio
Sends a message to all OPs.
- Usage: `/aradio <message>`
- Permission: Operator

## discord
Toggles Discord message visibility.
- Usage: `/discord`

## dvset
Open Dreamvisitor settings.
- Usage: `/dvset`

## hub
Teleport to the hub location.
- Usage: `/hub [selector]`
- Permission: `dreamvisitor.hub`

## invswap
Swap between two inventories.
- Usage: `/invswap`
- Permission: `dreamvisitor.invswap`

## itemblacklist
Access the item blacklist GUI. Items added to the blacklist will be removed from player inventories.
- Usage: `/itemblacklist`
- Permission: `dreamvisitor.itemblacklist`

## pausebypass
Let certain players bypass chat pause.
- Usage: `/pausebypass <add|remove|list> [player]`
- Permission: `dreamvisitor.pausechat`

## panic
Kicks all players and sets the player limit override to 0. You must run the command twice within 3 seconds to initiate the panic.
- Usage: `/panic`
- Permission: `dreamvisitor.panic`

## pausechat
Pauses chat for non-OPs. Players will not be able to send messages, use `/me`, use OpenRP, or communicate through the game chat channel.
- Usage: `/pausechat`
- Permission: `dreamvisitor.pausechat`

## playerlimit
Override server player limit.
- Usage: `/playerlimit [limit]`
- Permission: `dreamvisitor.playerlimit`

## radio
Sends a message to all players with the `dreamvisitor.radio` permission.
- Usage: `/radio <message>`
- Permission: `dreamvisitor.radio`

## sandbox
Manage Creative Mode sandboxing.
- Usage: `/sandbox [player] [on|off]`
- Permission: `dreamvisitor.sandbox`

## schedulerestart
Schedule a server restart when no players are online.
- Usage: `/schedulerestart`
- Permission: Operator

## setback
Set the last location of a player in EssentialsX.
- Usage: `/setback <playerTargets> [<x> <y> <z> [<pitch> <yaw> [<world>]]]`
- Permission: Operator

## sethub
Set the hub location to teleport to with `/hub`. Must be run by a player.
- Usage: `/sethub`
- Permission: OP

## setmotd
Set the MOTD shown in the server list. Does not persist through restarts.
- Usage: `/setmotd [MOTD]`
- Permission: `dreamvisitor.setmotd`

## softwhitelist
Manage the soft whitelist.
- Usage: `/softwhitelist <add|remove|list|on|off> [player]`
- Permission: `dreamvisitor.softwhitelist`

## tagradio
Sends a messages to all players with specified tag.
- Usage: `/tagradio <tag> <message>`
- Permission: `dreamvisitor.tagradio`

## tribeupdate
Update a user's Discord roles based on their in-game tribe.
- Usage: `/tribeupdate <username>`
- Permission: `OP`

## togglepvp
Globally disable PvP.
- Usage: `/togglepvp`
- Permission: `dreamvisitor.togglepvp`

## unwax
Unwax the sign you are looking at.
- Usage: `/unwax`
- Permission: `dreamvisitor.unwax`

## user
Get the details of a player, even if they are offline.
- Usage: `/user <username>`
- Permission: `dreamvisitor.user`

## zoop
Vanish from Discord. Will send a _Player left the game_ message and remove you from Discord `/list`
- Usage: `/zoop`
- Permission: `dreamvisitor.zoop`

==

# Discord

## setgamechat
Set the channel that game chat occurs in.
- Usage: `/setgamechat <channel>`
- Permission: Administrator

## setlogchat
Set the channel that logs Minecraft activity.
- Usage: `/setlogchat <channel>`
- Permission: Administrator

## setwhitelist
Set the channel that whitelists players.
- Usage: `/setwhitelist <channel>`
- Permission: Administrator

## setrole
Set a role.
- Usage: `/setrole <type> <role>`
- Permission: Administrator

## list
List online players.
- Usage: `/list`

## tempban
Tempban an online player from the Minecraft server.
- Usage: `/tempban <username> <hours> <reason>`
- Permission: Administrator

## msg
Message a player on the Minecraft server.
- Usage: `/msg <username> <message>`

## activity
Set the bot activity. This does not save through restarts!
- Usage: `/activity <type> <activity>`
- Permission: Administrator

## broadcast
Broadcast a message to the Minecraft server.
- Usage: `/broadcast <message>`
- Permission: Administrator

## panic
Kick all players from the server and set the player limit to 0. This will _not_ ask for confirmation.
- Usage: `/panic`
- Permission: Administrator

## link
Link a Discord account to a Minecraft account.
- Usage: `/link <user> <username>`
- Permission: Administrator

## user
Get the details of a user.
- Usage: -`/user <user>`
- Permission: Administrator