# Minecraft

## aradio
Send a message to all operators.
- Usage: `/aradio <message>...`
- Permission: Operator

## autorestart
Schedule the server to restart when no players are online.
- Usage: `/autorestart`
- Permission: Operator

## chatback
Reply to Discord messages. Used internally with `message_id` argument to record which message to reply to. Use without `message_id` to cancel a chatback.
- Usage: `/chatback [message_id]`

## discord
Toggle whether messages from the Discord chat bridge appear in your chat. This can also be adjusted with `/dvset`.
- Usage: `/discord`

## dreamvisitor
### reload
Reload Dreamvisitor's configuration from the file on disk.
- Usage: `/dreamvisitor reload`
- Permission: Operator
### manage
View or modify the Dreamvisitor configuration.
- Usage: `/dreamvisitor manage <key> [value]`
- Permission: Operator

## dvset
Manage your Dreamvisitor settings.
- Usage: `/dvset`
- Permission: `/dreamvisitor.userset`

## hub
Teleport yourself entities to the hub location. If you have an entity on a lead, the entity will teleport with you below the normal hub location.
- Usage: `/hub`
- Permission: `dreamvisitor.hub`
- Usage: `/hub [entities]`
- Permission: `dreamvisitor.hub.select`

## invswap
Swap between two different inventories.
- Usage: `/invswap`
- Permission: `dreamvisitor.invswap`

## itembanlist
Open the item ban list inventory GUI.
- Usage: `/itembanlist`
- Permission: `dreamvisitor.itembanlist`

## moonglobe
Create and remove moon globes.
- Permission: `dreamvisitor.moonglobes`
### remove
Remove moon globes from players.
- Usage: `/moonglobe remove <players>`
### create
Give players moon globes.
- Usage: `/moonglobe create <players> <location> <maxDistance>`

## panic
Kick all non-operators from the server and sets the player limit to 0.
- Usage: `/panic`
- Permission: `dreamvisitor.panic`

## parcel
Manage the mail economy mini-game system.
### cancel
- Usage: `/parcel cancel`
- Permission: `dreamvisitor.mail.play`
### locations
Add, remove, and list locations.
- Permission: `dreamvisitor.mail.play`
  #### add
  Add a delivery location. `name` cannot contain spaces, but underscores will be replaced with spaces when displayed to players. `weight` determines the likelihood of the location being chosen. At 0, it will never be chosen. At 4, it is quite likely to be chosen. `home_tribe` determines only which names will appear on parcels to or from this location.
  - Usage: `/parcel locations add <position> <name> <weight> <home_tribe>`
  #### remove
  Remove a delivery location.
  - Usage: `/parcel locations remove <name>`
  #### list
  List all mail delivery locations.
  - Usage: `/parcel locations list`
### delivery
- Permission: `dreamvisitor.mail.play`
  #### terminal
  Give a player a parcel or allow players to deliver parcels to a location within 10 blocks.
  - Usage: `/parcel delivery terminal <players>`
  #### add
  Create deliveries for players.
  - Usage: `/parcel delivery add <players> <start> <end>`
  #### remove
  Cancel deliveries for players.
  - Usage: `/parcel delivery remove <players>`
  #### list
  List ongoing deliveries.
  - Usage: `/parcel delivery list`

## pausebypass
Allow players to chat even when chat is paused
- Permission: `dreamvisitor.pausechat`
### add
- Usage: `/pausebypass add <players>`
### remove
- Usage: `/pausebypass remove <players>`
### list
- Usage: `/pausebypass list`

## pausechat
Suppresses messages from players and the Discord chat bridge.
- Usage: `/pausechat`
- Permission: `dreamvisitor.pausechat`

## playerlimit
Override the server player limit.
- Usage: `/playerlimit [newLimit]`
- Permission: `dreamvisitor.playerlimit`

## radio
Send a message to all other players who can access the radio.
- Usage: `/radio <message>...`
- Permission: `dreamvisitor.radio`

## sandbox
Manage players' access to Sandbox Mode.
- Usage: `/sandbox <players> [on | off]`
- Permission: `dreamvisitor.sandbox`

## setback
Set a player's last EssentialsX location. If no world is specified, the current world is assumed. If no rotation is specified, none will be applied. If no location is specified, the execution position will be used.
- Usage: `/setback <players> [location] [rotation] [world]`
- Permission: `dreamvisitor.setback`

## sethub
Set the location to teleport to when executing /hub. If no world is specified, the current world is assumed. If no rotation is specified, none will be applied. If no location is specified, the execution block position will be used.
- Usage: `/sethub [location] [rotation] [world]`
- Permission: Operator

## setmotd
Change or reset the server MOTD.
- Usage: `/setmotd [newMotd...]`
- Permission: `dreamvisitor.setmotd`

## softwhitelist
Manage the soft whitelist.
- Permission: `dreamvisitor.softwhitelist`
### add
Add a player to the soft whitelist.
- Usage: `/softwhitelist add <player>`
### remove
Remove a player from the soft whitelist.
- Usage: `/softwhitelist remove <player>`
### list
List all players on the soft whitelist.
- Usage: `/softwhitelist list`
### on
Enable the soft whitelist.
- Usage: `/softwhitelist on`
### off
Disable the soft whitelist.
- Usage: `/softwhitelist off`

## synctime
Sync time across all worlds. All other worlds will match the specified world's time. If no world is specified, the execution location is used to infer the world.
- Usage: `/synctime [world]`
- Permission: `dreamvisitor.synctime`

## tagradio
Send a message to all players with a given tag.
- Usage: `/tagradio <tag> <message>...`
- Permission: `dreamvisitor.tagradio`

## togglepvp
Toggle whether PvP is enabled or disabled.
- Usage: `/togglepvp`
- Permission: `dreamvisitor.togglepvp`

## tribeupdate
Update the roles of a player based on their tribe.
- Usage: `/tribeupdate <players>`
- Permission: `dreamvisitor.tribeupdate`

## unwax
Unwax the sign you are looking at.
- Usage: `/unwax`
- Permission: `dreamvisitor.unwax`

## user
Get details of a player, online or offline.
- Usage: `/user <player>`
- Permission: `dreamvisitor.user`

## velocity
Apply velocity to entities.
- Usage: `/velocity <entities> <vector> [replace]`
- Permission: `dreamvisitor.velocity`

## zoop
Sends a fake leave message to Discord and hides you from the list command.
- Usage: `/zoop`
- Permission: `dreamvisitor.set.zoop`

# Discord

## activity
Set the bot activity.
- Usage: `/activity <type>`
- Default Permission: Administrator

## alts
Manage the alt tracker.
- Default Permission: Administrator
### link
Link two accounts as alts.
- Usage: `/alts link <parent> <child>`
### get
Get the alts of an account.
- Usage: `/alts get <user>`

## balance
Get your current balance.
- Usage: `/balance [member]`

## baltop
Get the balances of the richest members.
- Usage: `/baltop`

## broadcast
Broadcast a message to the Minecraft server.
- Usage: `/broadcast <message>`
- Default Permission: Administrator

## daily
Claim your daily streak allowance.
- Usage: `/daily`

## economy
Manage the Discord economy.
### shop
Manage the shop.
  #### name
  Get or set the name of the shop.
  - Usage: `/economy shop name [new-name]`
### items
Manage items.
  #### list
  List all items.
  - Usage: `/economy items list`
  #### edit
  Edit an  item.
  - Usage: `/economy items edit <id>`
  #### add
  Create a new item.
  - Usage: `/economy items add <name> <description>`
  #### remove
  Permanently remove an item.
  - Usage: `/economy items remove <id>`
### users
Manage users.
  #### balance
  Get or set the balance of a user.
  - Usage: `/economy users balance [new-balance]`
  #### get-items
  Manage the items of a user.
  - Usage: `/economy users get-items <user>`
  #### set-items
  Set the quantity of an item held by a user.
  - Usage: `/economy users set-items <user> <id> <new-quantity>`
  #### daily-streak
  Get or set the daily streak of a user.
  - Usage: `/economy users daily-streak <user> [new-value]`
- Default Permission: Administrator

## ecostats
Get your stats.
- Usage: `/ecostats`

## infractions
Get the infractions of a user.
- Usage: `/infractions <user>`
- Default Permission: Administrator

## inventory
View your inventory.
- Usage: `/inventory`

## link
Link a Discord account to a Minecraft account.
- Usage: `/link <user> <username>`
- Default Permission: Administrator

## list
List online players.
- Usage: `/list`

## msg
Message a player on the Minecraft server.
- Usage: `/msg <username> <message>`

## panic
Kick all players from the server and set the player limit to 0.
- Usage: `/panic`
- Default Permission: Administrator

## resourcepackupdate
Update the resource pack URL and hash to prompt clients to download the pack.
- Usage: `/resourcepackupdate`
- Default Permission: Administrator

## schedulerestart
Schedule a server restart when no players are online.
- Usage: `/schedulerestart`
- Default Permission: Administrator

## seen
See when someone was last on the Minecraft server.
- Usage: `/seen <user>`

## setgamechat
Set the channel that game chat occurs in.
- Usage: `/setgamechat <channel>`
- Default Permission: Administrator

## setlogchat
Set the channel that logs Minecraft activity.
- Usage: `/setlogchat <channel>`
- Default Permission: Administrator

## setrole
Set a role.
- Usage: `/setrole <type> <role>`
- Default Permission: Administrator

## setwhitelist
Set the channel that whitelists players.
- Usage: `/setwhitelist <channel>`
- Default Permission: Administrator

## shop
Access the shop.
- Usage: `/shop`

## toggleweb
Toggle the web whitelist system on or off.
- Usage: `/toggleweb`
- Default Permission: Administrator

## unwhitelist
Remove a user from the whitelist.
- Usage: `/unwhitelist <username> [ban?]`
- Default Permission: Administrator

## user
Get the details of a user.
- Usage: `/user <user>`
- Default Permission: Administrator

## warn
Warn a member.
- Usage: `/warn <member> <value> <silent?> [reason]`
- Default Permission: Administrator

## work
Work for a paycheck!
- Usage: `/work`

## year
Get the current in-universe year.
- Usage: `/year`