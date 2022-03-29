# How do I change the auto-archive duration for auto-threads?
Set the auto-archive duration on the parent channel in Discord's channel settings:

![The auto-arhive duration field in Discord's channel settings](https://user-images.githubusercontent.com/35617441/156955288-ae2281b5-8b22-489a-b5c6-7c9d19082070.png)

Not working? See [below](https://github.com/MarcusOtter/discord-needle/wiki/FAQ#why-is-my-auto-archive-duration-1-week-even-though-it-is-set-to-24-hours).

# Why is my auto-archive duration 1 week even though it is set to 24 hours?
This is a Discord bug where the actual value of the auto-archive duration is not synced with what your client shows.

What you have to do to fix it:
- Set the auto-archive duration to `1 hour`.
- Set the auto-archive duration back to the value you want (`24 hours` for example).

After that, Needle should correctly set the auto-archive duration of your auto-threads.

# What variables are available to use in message configuration?
- `\n` — new line
- `$USER` — the user that invoked the action
- `$CHANNEL` — the channel where the action was invoked
- `$TIME_AGO` — when the action was invoked

# Who can use `/close` and `/title` commands?
*Sidnote: pressing the green "Archive thread" button is the same as invoking the `/close` command*
- Users that sent the message that got auto-threaded
- Users with the `Manage threads` permission
- Users with the `Administrator` permission

Coming soon:
- Thread owners (requires that the bot is given `Manage threads` permission)


# Who can use the `/configure` commands?
- Users with the `Kick members` permission
- Users with the `Administrator` permission

# How does the NEW emoji work?
By default, the "NEW" emoji (🆕) is prepended to a thread's title when it is created. This is an indicator that the thread has not received a reply from anyone yet. As soon as anyone that is not the author writes in the thread, Needle will automatically remove the emoji from the title.

Emojis can be turned off by writing `/configure emojis enabled:False`.
