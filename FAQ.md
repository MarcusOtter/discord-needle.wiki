# How do I change the auto-hide duration for auto-threads?
Set the auto-hide duration on the **parent channel** in Discord's channel settings:

![The auto-hide duration field in Discord's channel settings](https://user-images.githubusercontent.com/35617441/188142018-6a9ee987-6dae-4dad-8921-5150baa425d6.png)

# How do message variables work?

Message variables are special keywords that will be replaced by Needle with a value of your choosing (see [available message variables](#what-message-variables-are-available) below). You can use message variables in every configurable Needle text, for example
- In a custom title
- In the reply message
- In the buttons text
- ... and so on

The variable will be replaced with information that is relative to who, where, and when an action was performed. For example, if you close a thread, the `$USER_TAG` variable will be a reference to the user that closed the thread, and the `$CHANNEL_NAME` will be a reference to the channel that the command was sent in (the thread).

# What message variables are available?
Example values are in parentheses.

- **`$CHANNEL_MENTION`** — The channel mention (`#channel-name`)
- **`$CHANNEL_NAME`** — The channel name (`channel-name`)
- **`$DATE_UTC`** — The current date in the UTC time zone (`2022-08-31`)
- **`$THREAD_MENTION`** — The thread mention (`#thread-name`)
- **`$THREAD_NAME`** — The thread name (`thread-name`)
- **`$THREAD_AUTHOR_MENTION`** — The thread author mention (`@user`)
- **`$THREAD_AUTHOR_NICKNAME`** — The thread author's nickname, or username as fallback (`Marcus (LeMorrow)`)
- **`$THREAD_AUTHOR_NAME`** — The thread author's username (`LeMorrow`)
- **`$THREAD_AUTHOR_TAG`** — The thread author's Discord tag (`LeMorrow#5490`)
- **`$TIME_AGO`** — An always up to date timestamp for how long ago the action was performed (`3 minutes ago`)
- **`$USER_MENTION`** — The user mention (`@user`)
- **`$USER_NICKNAME`** — The user's nickname, or username as fallback (`Marcus (LeMorrow)`)
- **`$USER_NAME`** — The user's username (`LeMorrow`)
- **`$USER_TAG`** — The user's Discord tag ( `LeMorrow#5490`)

# Who can use Needle commands?

Needle's permission restrictions are only the defaults. You can configure it by changing the [slash command permissions](https://discord.com/blog/slash-commands-permissions-discord-apps-bots) in your Discord server settings for any given command. Commands that have a button alternative (`/close` and `/title`) are also affected by the permission overrides. If you have the `Administrator` permission you can invoke all commands.

## `/close`, `/title`
- Users that sent the message that got auto-threaded ("thread authors")
- Users with the `Manage threads` permission

## `/auto-thread`, `/factory-reset`, `/setting`
- Users with the `Manage threads` permission
- Users with the `Administrator` permission

## `/help`, `/info`
- Everyone (these commands have invisible output)

# How are the different settings used?


