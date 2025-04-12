# Dreamvisitor Command Scheduler Wiki

## Table of Contents

- [Introduction](#introduction)
- [Getting Started](#getting-started)
- [Schedule Types](#schedule-types)
- [Command Reference](#command-reference)
- [Command Sequences](#command-sequences)
- [Delays Between Commands](#delays-between-commands)
- [Common Use Cases](#common-use-cases)
- [Technical Reference](#technical-reference)
- [Troubleshooting](#troubleshooting)

## Introduction

The Dreamvisitor Command Scheduler is a powerful system for automating server tasks at specific times or intervals. It supports running individual commands or sequences of commands with configurable delays between them.

### Key Features

* Multiple schedule types: Run commands at intervals, daily at specific times, or using cron patterns
* Command sequences: Execute multiple commands in order from a single schedule
* Configurable delays: Add pauses between commands in a sequence
* User-friendly commands: Simple interface for managing schedules

## Getting Started

### Prerequisites

The command scheduler is included in the Dreamvisitor plugin. Make sure you have the appropriate permission:

```
dreamvisitor.schedule
```

## Schedule Types

The scheduler supports three types of scheduling patterns:

### Interval-based Schedules

Runs every X minutes.

#### Example:

```
/schedule interval backup 120 save-all
```

This runs the `save-all` command every 2 hours (120 minutes).

### Daily Schedules

Runs once per day at a specific time.

#### Example:

```
/schedule daily restart 03:00:00 restart
```

This runs the `restart` command every day at 3:00 AM.

### Cron-style Schedules

Uses cron patterns for more advanced scheduling.

#### Example:

```
/schedule cron resource-reset "0 0 * * 0" world reset resource
```
This reloads the resource world at midnight every Sunday.

#### Cron Pattern Format

The pattern follows the standard cron format: minute hour day-of-month month day-of-week

* **minute**: 0-59
* **hour**: 0-23
* **day-of-month**: 1-31
* **month**: 1-12
* **day-of-week**: 0-6 (Sunday to Saturday)

#### Special characters:

* `*`: any value
* `,`: value list separator
* `-`: range of values
* `/`: step values

#### Examples:

* `0 0 * * *`: Every day at midnight
* `0 */2 * * *`: Every 2 hours
* `0 0 * * 1-5`: Every weekday at midnight
* `*/10 * * * *`: Every 10 minutes

## Command Reference

### Creating Schedules

* **Interval Schedules**
  ```
  /schedule interval <name> <minutes> <command>
  ```

* **Daily Schedules**
  ```
  /schedule daily <name> <time> <command>
  ```
  Time format must be HH:MM:SS (24-hour format)

* **Cron Schedules**
  ```
  /schedule cron <name> <pattern> <command>
  ```
  Pattern must follow cron format (see above)

### Managing Schedules

* **List All Schedules**
  ```
  /schedule list
  ```
  Shows all schedules with their next run times

* **Remove a Schedule**
  ```
  /schedule remove <name>
  ```
  Deletes a schedule completely

* **Run a Schedule Immediately**
  ```
  /schedule run <name>
  ```
  Executes a schedule now

### Managing Commands in a Schedule

* **Add a Command**
  ```
  /schedule add-command <name> <command>
  ```
  Adds a new command to an existing schedule

* **Remove a Command**
  ```
  /schedule remove-command <name> <index>
  ```
  Removes a command from a schedule by its index

> Note: Command indexes start at 1 (not 0).

### Managing Delays

* **Add a Delay**
  ```
  /schedule add-delay <name> <index> <seconds>
  ```
  Adds a delay before executing the specified command

* **Remove a Delay**
  ```
  /schedule remove-delay <name> <index>
  ```
  Removes a delay from the specified command

## Command Sequences

You can create sequences of commands that run in order by separating commands with semicolons (`;`).

#### Example:

```
/schedule daily server-restart 04:00:00 broadcast Server restart in 10 minutes!;broadcast Server restart in 1 minute!;broadcast Server restarting NOW!;restart
```

This will:

* Broadcast "Server restart in 10 minutes!"
* Broadcast "Server restart in 1 minute!"
* Broadcast "Server restarting NOW!"
* Restart the server

All at 4:00 AM each day.

You can also add commands to an existing schedule:

```
/schedule add-command server-restart broadcast The server is restarting for daily maintenance
```

## Delays Between Commands

For more precise control, you can add delays between specific commands in a sequence:

```
/schedule add-delay server-restart 1 540
/schedule add-delay server-restart 2 50
/schedule add-delay server-restart 3 10
```

This would modify our example to:

* Broadcast "Server restart in 10 minutes!"
* Wait 540 seconds (9 minutes)
* Broadcast "Server restart in 1 minute!"
* Wait 50 seconds
* Broadcast "Server restarting NOW!"
* Wait 10 seconds
* Restart the server

The delay is applied before the command at the specified index runs. Indexes start at 1 for the first command.

## Common Use Cases

### Resource World Reset

Reset resource worlds automatically every Sunday at midnight:

```
/schedule cron resource-reset "0 0 * * 0" broadcast Resource world will reset in 5 minutes!;world reset resource
```

Add a longer delay:

```
/schedule add-delay resource-reset 2 300
```

### Daily Backups

Create a daily backup schedule:

```
/schedule daily backup 02:00:00 broadcast Starting daily backup...;save-all;backup start
```

### Server Restart

Schedule a restart when the server is quiet:

```
/schedule daily restart 04:00:00 restart
```

## Technical Reference

### Storage Location

All schedules are saved in the `schedules.yml` file in the Dreamvisitor plugin folder.

### Format of `schedules.yml`

The `schedules.yml` file uses a structured format to store all scheduled tasks. Here's the basic structure:

```yaml
schedules:
  schedule-name:
    type: [interval|daily|cron]
    # For interval schedules:
    interval-minutes: 120
    # For daily schedules:
    time: "04:00:00" # HH:MM:SS
    # For cron schedules:
    pattern: "0 0 * * 0" # minute hour day month weekday
    commands:
      - "command1"
      - "command2"
    delays:
      2: 30 # 30 second delay before command at index 2
    last-run: 1234567890 # Unix timestamp
```

Each schedule must have:

- A unique name identifier
- A type (interval, daily, or cron)
- Type-specific configuration (interval-minutes, time, or pattern)
- A list of commands to execute
- Optional delays between specific commands
- A last-run timestamp to track when it last executed

The CommandScheduler loads this configuration at startup and whenever schedules are modified through commands.

## Troubleshooting

### Schedule Not Running

* Check if the schedule has been created with `/schedule list`
* Verify the server has permission to run the commands (check console for permission errors)
* For daily schedules, ensure time format is correct (HH:MM:SS)
* For cron schedules, validate the cron pattern is correct
* Check the server log for any errors related to the CommandScheduler
* Verify the system time on your server is accurate
* Check that `schedules.yml` hasn't been manually edited with invalid syntax

### Commands in Sequence Not Running

* Check if there are syntax errors in any command
* Ensure delays aren't too long
* Verify command permissions
* Look for error messages in the console when the schedule runs
* Make sure commands that require a player don't use @p in a server context
* For commands with selectors, ensure they have the appropriate permissions

### Invalid Cron Pattern

Common cron pattern mistakes:

* Not having exactly 5 parts
* Using values outside the valid ranges (e.g., minutes > 59)
* Incorrect format for ranges or steps
* Missing required fields or using incorrect special characters

Use these valid pattern examples for reference:

* `0 4 * * *` - Every day at 4:00 AM
* `*/15 * * * *` - Every 15 minutes
* `0 0 * * 0` - Every Sunday at midnight
* `0 0,12 * * *` - Every day at midnight and noon
