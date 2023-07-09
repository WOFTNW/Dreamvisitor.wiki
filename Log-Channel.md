The logging channel can be set with `/setlogchat`. By default, this channel will log everything that the game chat logs in addition to:
- All radios
- Private messages
- Blacklisted items removed
- Chat messages blocked by chat pause

The logging channel can be set to copy the output of the console when this flag is set in `config.yml`:
```yml
log-console: true
```
This will disable normal logging and instead send the output of the console. However, commands cannot be run as the console unless this flag is set in `config.yml`:
```yml
enable-log-console-commands: true
```
If this is true, chat messages in the log channel will be input to the console. Only users with Administrator permission will have their messages passed to the console.