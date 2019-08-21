# Generic Commands

|Name|Description|Argument(s)|
|---|---|---|
|`help`|Shows you a list of the commands Nino has or the documentation of a specific command|`command [Optional]`|
|`invite`|Gives you the link of the bot|None|
|`ping`|Shows the latency by milliseconds of the bot|None|
|`settings`|Shows you a list of settings, sets a new variable to a settings, resets a setting key to the default value|`subcommand`, `value`|
|`shardinfo`|Shows information about Nino's shards|None|
|`statistics`|Realtime statistics|None|
|`uptime`|Shows the bot's current uptime|None|

# Moderation Commands

> The core feature of Nino! These are the commands that you will use the most.
>
> The `--reason` or `--r` flag is used to set a reason or you can use the `reason` command to update a reason.
>
> **The following commands have support for the reason flag**: `ban`, `kick`, `mute`, `unmute`, and `unban`

## x!ban <user> [--reason] [--time] [--soft] [--days]

> Bans a user from the current guild.

### Arguments

- user: [User](https://abal.moe/Eris/docs/User) - The user to ban

### Flags

- time: [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - The time string to ban before unbanning automatically
  - **Required**: false
- soft: [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) - Whenever to unban immediately after the ban
  - **Required**: false
- days: [Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) - Amount of days to delete messages from
  - **Required**: false

## x!mute <user> [--reason] [--time]

> Mutes a user for a specific amount or forever

### Arguments

- user: [User](https://abal.moe/Eris/docs/User) - The user to mute

### Flags

- time: [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - The time string to mute before unmuting automatically
  - **Required**: false

## x!kick <user> [--reason]

> Kicks a user from the guild

### Arguments

- user: [User](https://abal.moe/Eris/docs/User) - The user to kick

## x!unban <user> [--reason]

> Unbans a user from the current guild

### Arguments

- user: [User](https://abal.moe/Eris/docs/User) - The user to unban

## x!unmute <user> [--reason]

> Unmutes a user from the current guild

### Arguments

- user: [User](https://abal.moe/Eris/docs/User) - The user to unmute

## x!reason <caseID> <reason>

> Updates a reason for a mod log case

### Arguments

- caseID: [Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) - The case ID to edit
- reason: [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - The reason to replace

## x!prune <amount> [--filter]

> Prunes messages from a channel from a specific filter

### Arguments

- amount: [Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) The number of messages to delete from (range: `2-100`)

### Flags

- filter: [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - The filter to use
  - **Required**: true
  - **Filters**: `bot` | `user` | `new`

## x!warn <user> [--reason] | x!warnings <user> | x!pardon <user>

> Visit the [warnings and punishments](https://github.com/auguwu/Nino/wiki/Warnings-and-Punishments) guide