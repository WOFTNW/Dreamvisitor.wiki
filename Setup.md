# Setting up Dreamvisitor
Dreamvisitor requires a few things to be set up before working with full functionality. Dreamvisitor features may be broken or not work at all if not set up properly.

## Discord Bot
Dreamvisitor requires a Discord bot with the following permissions:
- Manage Server
- Read Messages
- Add Reactions
- Manage Roles
- Send Messages

Dreamvisitor also needs the **Message Content Intent** Gateway Intent.

The bot token must be added to `config.yml`:
```yml
bot-token: BOT_TOKEN
```

With the bot active, the channels and roles must now be set. You'll need the following channels:

- A channel for Discord-Minecraft chat linking (game chat)
- A channel for logging (log chat)
- A channel for listening to whitelist requests (whitelist)

You'll also need the following roles _below Dreamvisitor in the hierarchy_:

- A role for users who have not yet been whitelisted (step 3)
- A role for users who have been whitelisted (member)
- A role for each of the 10 Wings of Fire tribes

This can be done manually in `config.yml` or automatically using the `setgamechat`, `setlogchat`, `setwhitelist`, and `setrole` commands. The `setlogchat` command in particular determines Dreamvisitor's default guild (the Discord server the bot operates in). **Dreamvisitor is intended to operate in one Discord server at a time.**

## Google OAuth
Dreamvisitor uses the Google Sheets API to record user information like account IDs. This requires a Google Cloud project. The full steps to create one are [here](https://developers.google.com/sheets/api/quickstart/java), but below is the short version:
- Create a new [Google Cloud](https://console.cloud.google.com) project.
- Enable the [Google Sheets API](https://console.cloud.google.com/flows/enableapi?apiid=sheets.googleapis.com) for that project.
- Set up the [OAuth Consent Screen](https://console.cloud.google.com/apis/credentials/consent), adding your account as a test user.
- Create [OAuth 2.0 Credentials](https://console.cloud.google.com/apis/credentials) for a Desktop Application and download the JSON credentials file

This JSON file should be renamed to `google_secret.json` and placed inside the Dreamvisitor folder. Take the spreadsheet ID from a Sheets link (`https://docs.google.com/spreadsheets/d/1Tz3_JRr214ia_mHrgqwT4uANcwAzUyjXgTgNSWxKiqg/edit#gid=0`) and paste it into `config.yml`:

```yml
userSpreadsheet: 1Tz3_JRr214ia_mHrgqwT4uANcwAzUyjXgTgNSWxKiqg
```

When you start Dreamvisitor for the first time with the Google credentials added, attempting to whitelist a player through Discord will open the OAuth confirmation in a browser. Allow Dreamvisitor to access the account.

**Hooray! Dreamvisitor is now set up!**