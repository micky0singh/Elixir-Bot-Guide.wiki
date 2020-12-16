This is a summary of all of Elixir's commands. Arguments surrounded by `<>` are required, and arguments surrounded by `[]` are optional. Do not include `<>` nor `[]` when running commands!

# **📜 General**
### ``++ping``
Ping the bot...

### ``++8`` 
Ask 8 ball a question.

### ``++choose <choice1> <choice2>``
Choose between two options.


###  `` ++flip [@user] ``
Flip a coin... or a user.

### ``++roll`` 
Roll a random number.

### ``++rps <your_choice>``
Play Rock Paper Scissors.

### ``++serverinfo``
Show server information.

### ``++stopwatch`` 
Start or stop the stopwatch.

### ``++urban <word>``
Search the Urban Dictionary.

# **📜 Audio**
### ``++audioset <subcommand>``
Music configuration options. just type `++help audioset` to get all the sub commands.

### ``++autoplay``
Starts auto play.

### ``++bump <index>``
Bump a track number to the top of the queue.

### ``++bumpplay [play_now=False] <query>``
Force play a URL or search for a track.

### ``++disconnect``
Disconnect from the voice channel.

### ``++eq``
Equalizer management.

### ``++now``
Now playing.

### ``++pause`` 
Pause or resume a playing track.

### ``++percent``
Queue percentage.

### ``++play <song name or url>``
Play a URL or search for a track.

### ``++prev ``
Skip to the start of the previously played track.

### ``++queue`` 
List the songs in the queue.

### ``++remove <song name or url>``
Remove a specific track number from the queue.

### ``++repeat``
Toggle repeat.

### ``++search <song name>``
Pick a track with a search.

### ``++seek <seconds>``
Seek ahead or behind on a track by seconds or a to a specific time.

### ``++shuffle``
Toggle shuffle.

### ``++sing ``
Make Elixir sing one of his songs.

### ``++skip [skip_to_track]``
Skip to the next track, or to a given track number.

### ``++stop ``
Stop playback and clear the queue.

### ``++summon ``
Summon the bot to a voice channel.

### ``++volume [vol]``
Set the volume, 1% - 150%.

# **📜AdvancedLock**
### ``++lock [seconds=0]``
Lock `@​everyone` from sending messages.

### ``++lockserver [confirmation=False]``
Lock `@everyone` from sending messages in the entire server.

### ``++setlock <subcommand>``
Various Lock settings. use `++help setlock` for subcommand

### ``++unlock``
Unlock the channel for `@​everyone`.

### ``++unlockserver``
Unlock the entire server for `@​everyone`

# **📜 Admin**
### ``++addrole <rolename> [user]``
Add a role to a user.

### ``++announceset <subcommand>``
Change how announcements are sent in this guild. use `++help announceset` to get subcommands.

### ``++editrole <subcommand>``
Edit role settings. use `++help editrole` to get subcommands.

### ``++removerole <rolename> [user]``
Remove a role from a user.

### ``++selfrole <subcommand>``
Apply selfroles. use `++help selfrole` to get subcommands.

### ``++selfroleset <subcommand>``
Manage selfroles.use `++help selfroleset` to get subcommands.

# **📜AniSearch**
### ``++anime <entered_title>``
Searches for anime using Anilist

### ``++character <entered_title>``
Searches for characters using Anilist

### ``++manga <entered_title>``
Searches for manga using Anilist

### ``++user <entered_title>``
Searches users using Anilist

# **📜Application**
### ``++accept <target>``
Accept a staff applicant.`<target>` can be a mention or an ID.

### ``++apply``
Apply to be a staff member.

### ``++applysetup``
Go through the initial setup process.

### ``++deny``
Deny a staff applicant.

# **📜AltDentifier**
### ``++altcheck [member]``
Check a user on AltDentifier.

### ``++altset <subcommand>``
AltDentifier Settings. use `++help altcheck` to get subcommands.

# **📜Alias**
### ``++alias <subcommand>``
Manage command aliases. use `++help alias` to get subcommands.

# **📜Cleanup**
### ``++cleanup <subcommand>``
Base command for deleting messages. use `++help cleanup` to get subcommands.

# **📜Core**
### ``++autoimmune <subcommand>``
Server settings for immunity from automated actions. use `++help autoimmune` to get subcommands.

### ``++contact``
Sends a message to the owner.

### ``++embedset <subcommand>``
Commands for toggling embeds on or off. use `++help embedset`

### ``++ignore <subcommand>``
Add servers or channels to the ignore list. use `++help ignore` to get subcommands.

### ``++localallowlist <subcommand>``
Server specific allowlist management commands. use `++help localallowlist` to get subcommands.

### ``++localblocklist <subcommand>``
Server specific blocklist management commands. use `++help localblocklist` to get subcommands.

### ``++set <subcommand>``
Changes Elixir's settings. use `++help set` yo get subcommands.

### ``++unignore <sucommand>``
Remove servers or channels from the ignore list. use `++help unignore` to get subcommands.

### ``++uptime ``
Shows Elixir's uptime.

# **📜CustomCommands**

### ``++customcom <subcommand>``
Base command for Custom Commands management. use `++help customcom` for subcommands.

# **📜Defender**
### ``++alert``
Alert the staff members

### ``++defender <subcomamnd>``
Defender commands reserved to staff. use `++help defender` for subcommands.

### ``++dset <subcommand>``
Defender system settings. use `++help dset` for subcommands.

### ``++silence <rank>``
Enables server wide message autodeletion for the specified rank (and below)

### ``++vaporize [members...]``
Gets rid of bad actors in a quick and silent way

### ``++voteout <user>``
Initiates a vote to expel a user from the server

# **📜ImgWelcome**
### ``++imgwelcome <subcommand>``
Configuration options for the welcome image.
You must have server administrator perms or the bot's Admin or Mod role to use imgwelcome commands. use `++help imgwelcome` to get subcommands.

# **📜Downloader**
### ``++findcog <command name>``
Find which cog a command comes from.

# **📜Dungeon**
### `` ++banish <user>``
Strip a user of their roles, apply the dungeon role, and blacklist them.
If the blacklist toggle is off, the user will not be blacklisted from the bot.

### ``++dungeon <subcommand>``
Main dungeon commands. use `++help dungeon` to get all subcommands.

# **📜Filter**
### ``++filter <subcommand>``
Add or remove words from server filter. use `++help filter` to get all subcommands.

### ``++filterset <subcommand>``
Manage filter settings. use `++help filterset` to get all subcommands

# **📜Image**
### ``++gif [keywords...]``
Retrieve the first search result from Giphy.

### ``++gifr [keywords...]``
Retrieve a random GIF from a Giphy search.

# **📜Leveler**
### ``++levelerset <subcommand>``
Configuration commands. use `++help levelerset` to get subcommands.

### ``++profile [user]``
Show your leveler progress. Default to yourself.

### ``++profileset <subcommand>``
Change settings of your profile. use `++help profileset` to get subcommands.

### ``++register``
Allow you to start earning experience !

### ``++toplevel``
Show the server leaderboard !

# **📜LoveCalculator**
### ``++lovecalculator <lover> <loved>``
Calculate the love percentage!

### ``++messageslog <subcommand>``
Manage message logging. use `++help messageslog` to get subcommand.

# **📜LoveCalculator**
### ``++ban <user> [days] [reason]``
Ban a user from this server and optionally delete days of messages. A user ID should be provided if the user is not a member of this server.If days is not a number, it's treated as the first word of the reason.

### ``++kick <user> [reason]``
Kick a user.If a reason is specified, it will be the reason that shows up in the audit log.

### ``++massban [user_ids]... [days] [reason]``
Mass bans user(s) from the server. User IDs need to be provided in order to ban using this command.

### ``++modset <subcommand>``
Manage server administration settings. use `++help modset` to get subcommands.

### ``++names <user>``
Show previous names and nicknames of a user.

### ``++rename <user> [nickname]``
Change a user's nickname. Leaving the nickname empty will remove it.

### ``++slowmode [interval=0:00:00]``
Changes channel's slowmode setting. Interval can be anything from 0 seconds to 6 hours. Use without parameters to disable.

### ``++softban <user> [reason]``
Kick a user and delete 1 day's worth of their messages.

### ``++tempban <user> [duration] [days] [reason]``
Temporarily ban a user from this server.

### ``++unban <user_id> [reason]``
Unban a user from this server.
```
Requires specifying the target user's ID. To find this, you may either:
1. Copy it from the mod log case (if one was created), or
2. enable developer mode, go to Bans in this server's settings, right-
click the user and select 'Copy ID'.
```

### ``++userinfo [user]``
Show information about a user.
This includes fields for status, discord join date, server, join date, voice state and previous names/nicknames.

### ``++voiceban <user> [reason]``
Ban a user from speaking and listening in the server's voice channels.

### ``++voicekick <member> [reason]``
Kick a member from a voice channel.

### ``++voiceunban <user> [reason]``
Unban a user from speaking and listening in the server's voice channels.

# **📜ModLog**
### ``++case <number>``
Show the specified case.

### ``++casesfor <member>``
Display cases for the specified member.

### ``++modlogset <subcommand>``
Manage modlog settings. use `++help modlogset` to get subcommands.

### ``++reason [case] <reason>``
Specify a reason for a modlog case. Please note that you can only edit cases you are the owner of unless you are a mod, admin or server owner.

# **📜ModRoles**
### ``++assignrole <role> <member>``
Assign a role to a member.
**NOTE: The role is case sensitive!**

### ``++modroles <subcommand>``
Settings for assignable roles. use `++help modroles` to get subcommands.

### ``++unassignrole <role> <member>``
Unassign a role from a member.
**NOTE: The role is case sensitive!**

# **📜Mutes**
### ``++activemutes``
Displays active mutes on this server.

### ``++mute <users...> [time_and_reason]``
Mute users. <users...> is a space separated list of usernames, ID's, or mentions. ++[time_and_reason] is the time to mute for and reason. Time is any valid time length such as 30 minutes or 2 days. If nothing is provided the mute will use the set default time or indefinite if not set.

### ``++mutechannel <users...> [time_and_reason]``
Mute a user in the current text channel. <users...> is a space separated list of usernames, ID's, or mentions. [time_and_reason] is the time to mute for and reason. Time is any valid time length such as 30 minutes or 2 days. If nothing is provided the mute will use the set default time or indefinite if not set.

### ``++muteset <subcommand>``
Mute settings. use `++help muteset` to get subcommands

### ``++unmute <users...> [reason]``
Unmute users. <users...> is a space separated list of usernames, ID's, or mentions. [reason] is the reason for the unmute.

### ``++unmutechannel <users...> [reason]``
Unmute a user in this channel. <users...> is a space separated list of usernames, ID's, or mentions. [reason] is the reason for the unmute.

### ``++voicemute <users...> [reason]``
Mute a user in their current voice channel.<users...> is a space separated list of usernames, ID's, or mentions. [time_and_reason] is the time to mute for and reason. Time is any valid time length such as 30 minutes or 2 days. If nothing is provided the mute will use the set default time or indefinite if not set.

### ``++voiceunmute <users...> [reason]``
Unmute a user in their current voice channel. <users...> is a space separated list of usernames, ID's, or mentions. [reason] is the reason for the unmute.

# **📜NickNamer**
### ``++cnick <user> <nickname> [reason]``
Forcibly change a user's nickname.

### ``++freezenick <user> <nickname> [reason=Nickname frozen.]``
Freeze a users nickname.

### ``++nick <user> [reason]``
Forcibly change a user's nickname to a predefined string.

### ``++nickpurge [are_you_sure]``
Remove all nicknames in the server.

### ``++nickset <subcommand>``
Nicknamer settings. use `++help nickset` Nicknamer settings

### ``++tempnick <user> <duration> <nickname> [reason=User has been temporarily renamed.]``
Temporarily rename a user.
**IMPORTANT: For better performance, temporary nicknames are checked in a 10 minute intervall.**

### ``++unfreezenick <user>``
Unfreeze a user's nickname.

# **📜NitroRole**

### ``++nitrorole <subcommand>``
Settings for NitroRole cog. use `++help nitrorole` to get subcommands.

# **📜OnlineStats**
### ``++onlineinfo [member]``
Show what devices a member is using.

### ``++onlinestatus``
Print how many people are using each type of device.

# **📜Permissions**
### ``++permissions <subcommand>``
Command permission management tools. Use `++help permissions` to get subcommands.

# **📜PfpImgen**
### ``++banner [member]``
Banner

### ``++bonk [member]``
Bonk! Go to horny jail.

### ``++istop [member] <text>``
Tell someone to stop blabbering away

### ``++neko [member]``
Make a neko avatar...

### ``++nickel [member] <text>``
If I had a nickel for everytime someone ran this command..
I'd probably have a lot.

### ``++shutup [member] <text>``
Will you shutup, man

### ``++simp [member]``
You are now a simp.

# **📜Prefix**
### ``++prefix <subcommand>``
Prefix management. use `++help prefix` to get subcommands.

# **📜RemindMe**
### ``++forgetme``
Remove all of your upcoming reminders.

### ``++reminder <subcommand>``
Manage your reminders. use `++help reminder` to get subcommands.

### ``++remindme [time_and_optional_text]``
Create a reminder with optional reminder text.
Either of the following formats are allowed:
++remindme [in] <time> [to] [reminder_text]
++remindme [to] [reminder_text] [in] <time>

### ``++remindmeset <subcommand>``
Manage RemindMe settings. use `++help remindmeset` to get subcommands.

# **📜Reports**
### ``++report [_report]``
Send a report.
Use without arguments for interactive reporting, or do
++report <text> to use it non-interactively.

### ``++reportset <subcommand>``
Manage Reports. use `++help reportset` to get subcommands.

# **📜Seen**
### ``++seen <author>``
Shows last time a user was seen in chat.

# **📜ServerStats**
### ``++avatar [members]``
Display a users avatar in chat

### ``++botstats``
Display stats about the bot

### ``++channeledit <subcommands>`` 
Modify channel options. use `++help channeledit` to get subcommands.

### ``++channelstats [channel]``
Gets total messages in a specific channel as well as the user who
has posted the most in that channel

### ``++emoji <emoji>``
Post a large size emojis in chat

### ``++getreactions <message>``
Gets a list of all reactions from specified message and displays the user ID,
Username, and Discriminator and the emoji name.

### ``++guildedit <subcommnd>``
Edit various guild settings. use `++help guildedit` to get subcommands.

### ``++pruneroles <subcommand>``
Perform various actions on users who haven't spoken in x days
**Note: This will only check if a user has talked in the past x days whereas**
**discords built in Prune checks online status**
use `++help pruneroles` to get subcommands.

### ``++topic [channel] [topic]``
Sets a specified channels topic
channel is optional and if not supplied will use the current channel
**Note: The maximum number of characters is 1024**

# **📜Sticky**
### ``++sticky <content>``
Sticky a message to this channel. use `++help sticky` to get subcommands.

### ``++unsticky [force=False]``
Remove the sticky message from this channel.
Deleting the sticky message will also unsticky it.

# **📜Trivia**
### ``++trivia [categories...]``
Start trivia session on the specified category.
You may list multiple categories, in which case the trivia will involve
questions from all of them. 
use `++help trivia` to get subcommands.

### ``++triviaset <subcommand>``
Manage Trivia settings. use `++help triviaset` to get subcommands.

# **📜Warnings**
### ``++actionlist ``
List all configured automated actions for Warnings.

### ``++mywarnings ``
List warnings for yourself.

### ``++reasonlist``
List all configured reasons for Warnings.

### ``++unwarn <user> <warn_id> [reason]``
Remove a warning from a user.

### ``++warn <user> [points=1] <reason>``
Warn the user for the specified reason.
```
<points> number of points the warning should be for. If no number is supplied
1 point will be given. Pre-set warnings disregard this.
<reason> can be a registered reason if it exists or a custom one
is created by default.
```

### ``++warnaction <subcommand>``
Manage automated actions for Warnings.
Actions are essentially command macros. Any command can be run
when the action is initially triggered, and/or when the action
is lifted.

Actions must be given a name and a points threshold. When a
user is warned enough so that their points go over this
threshold, the action will be executed.

use `++help warnaction` for subcommands.

### ``++warnings <user>``
List the warnings for the specified user.

### ``++warningset <subcommand>``
Manage settings for Warnings.use `++help warningset` for subcommands.

### ``++warnreason <subcommand>``
Manage warning reasons. use `++help warnreason` for subcommands.

# **📜Werewolf**
### ``++buildgame``
Create game codes to run custom games.
Pick the roles or randomized roles you want to include in a game

### ``++ww <subcommand>``
Base command for this cog. Check help for the commands list. use `++help ww` for subcommands.

### ``++wwset <subcommand>``
Base command to adjust settings. Check help for command list. use `++help wwswt` for subcommands.
