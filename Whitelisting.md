The whitelist functionality is built to handle whitelisting players completely automatically. There are a few things you should know about how exactly it works and what takes place when a player is whitelisted.

When a user on Discord sends a username in the whitelist channel, Dreamvisitor will first check if the username is legal. Minecraft usernames are alphanumeric (including underscores). If the message is not alphanumeric, Dreamvisitor will take no action. This also occurs if the provided username is not able to be found by the Mojang API.

If the username _is_ valid, Dreamvisitor will first fetch the UUID of the username and add it to `accountLink.txt`, which tracks which Minecraft UUIDs are connected to which Discord Snowflake IDs. It will also add this information to the [User Tracker](https://docs.google.com/spreadsheets/d/1Tz3_JRr214ia_mHrgqwT4uANcwAzUyjXgTgNSWxKiqg/edit?usp=sharing). In both cases, a new entry will be recorded every time unless the UUID has already been registered. This means that a Discord account can be linked to multiple Minecraft accounts, but not the other way around.

Dreamvisitor will then check whether or not the account is already whitelisted. If they are not, they are added to the whitelist. Either way, the user will be directed to check the FAQ for the IP.

For both Discord whitelisting and web whitelisting, any new user added to the whitelist will be recorded in the guild's system logs channel.