The plugin already has a description, but you can check it in more detail here.<br>
Plugin config file path: ``config/mods/Essentials/config.txt``<br>
Search for the setting you are looking for using the ctrl+f keys.

# Plugin
## update
Default: true<br>
Check for plugin updates every time you start the server.<br>
However, it does not download automatically.
## report
Default: true<br>
In case of an error, it sends error information to the developer's server.<br>
However, the current developer's server does not have an error reporting server, so the feature does not work.
## authType
Default: None<br>
Avaliable: none, password, discord<br>
If set to ``None``, users will be able to play without further authentication.<br>
If set to ``Password``, users must register for an account using the ``/reg`` command to play.<br>
If set to ``Discord``, users must authenticate with Discord to play on the server.<br><br>

It is rare to use anything higher than the normal Password level.<br>
However, in the event of a high modified client threat or if the UUID and IP values given by the client are no longer reliable, both UUID and IP values are ignored and the user is identified only with the password-protected account.<br>
Discord is more secure than Password.<br>
The server barrier to entry can be very high, so be careful.

# Features
## afk
Default: false<br>
If the player doesn't do anything for a certain amount of time, they are automatically kicked.

## afkTime
Default: 300 (5 minute)<br>
Set how many seconds to kick. The unit is 1 second.

## afkServer
Default: empty<br>
If this value is non-empty, players who haven't done anything for a certain amount of time will be moved to the server entered here instead of kicking.

## border
Default: false<br>
When out of the world, the unit is destroyed.<br>
On PvP servers, you can prevent units from attacking by diverting them out of the world.

## chatFormat
Default: %1[orange] >[white] %2<br>
Change chat default format.<br>
%1 is player name, %2 is message.

## spawnLimit
Default: 3000<br>
Built to avoid server load.<br>
Specifies the maximum number of units the server will accept.

## vote
Default: true
Set whether to use the voting function provided by the plug-in.<br>
If set to ``true`` , you can use kick, gameover, wave skip, random event, etc.<br>
If set to ``false`` , the default voting functionality provided by the developer will be used.

## fixedName
Default: true<br>
It is fixed to the name that the player used when he first entered the server.<br>
After that, even when the player changes his name and enters, it will be changed to the name he used when he first entered.<br><br>

This feature is useful for find griefer by changing the nickname or identifying a specific user.

## antiVPN
Default: false<br>
When a player connects to the IP used by the VPN service, the connection is automatically disconnected.

## pvpPeace
Default: false<br>
When the world starts on a PvP server, the attack damage of units and buildings is set to 0% for a certain period of time.

## pvpPeaceTime
Default: 300 (5 minute)<br>
Sets the time to restore attack damage back to normal. The unit is 1 second.

## rollbackTime
Default: 10 (10 minute)<br>
Saves the state to be used in /vote back at each set time.<br>
If the time is too short, the griefing will not be fully recoverable, and if the time is too long, a significant amount of play data may be lost.<br>
I'm recommand set to 10 minute in attack/survival mode.

## message
Default: false<br>
Set whether or not to output messages at regular intervals.<br>
You can use this feature to periodically deliver news and information to players.<br>

## messageTime
Default: 10 (10 minute)<br>
Set the time interval to output messages.<br>
If the time is too short, the chat window may be spammed.

## countAllServers
Default: false<br>
This is a useful feature on lobby servers.<br>
Adds the number of players shown using the ``/warp count`` command to display the current number of players.

## destroyCore
Default: false<br>
When the player team capture the enemy core, to prevent the core from being captured again because the surrounding buildings are not destroyed, all the surrounding buildings are destroyed when the core is captured.

## chatlimit
Default: false<br>
Restrict chatting in languages other than a specific language.

## chatlanguage
Default: ko,en (Korean and English. Plugin developer from South Korea.)<br>
Avaliable languages: en, ja, ko, ru, uk, zh<br>
The plugin size has become too large to include all languages...<br><br>

Set the languages to be allowed.<br>
This plugin uses ISO 3166-1 alpha-2.<br>
Check out the list of languages for country here.<br>
[https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2)

## chatBlacklist
Default: false<br>
Disable certain words.
You can set the languages to be banned in ``chat_blastlist.txt``
Applied one per line.

## chatBlacklistRegex
Default: false<br>
The contents written in ``chat_blacklist.txt`` are used as regular expressions, not simple word matching.

## expDisplay
Default: false<br>
On every player's screen, display players account experience.

## blockIP
Default: false<br>
This feature is supported only in **Linux**, and requires the ``iptables`` command in the system to work.<br>
This feature hides this server from the banned user's list of community servers.

## waveskip
Default: 1<br>
In Survival mode, each wave starts as many times as the set number of waves.

## unbreakableCore
Default: false<br>
Useful for sandbox servers.<br>
Keep set core health to 100% to avoid destroying the core.

## moveEffects
Default: true<br>
Enables/disables effects that appear when players move.<br>
Enabling this feature will have different effects for different player levels, but will affect CPU performance and network traffic.

## pvpSpector
Default: true<br>
When using this feature, the losing team will automatically move to the Derelict team, and will remain in spectator mode until the next match.

# Discord
## botToken
Enter the Bot ID.<br>
You can find it in the Discord Developer Center.

## channelToken
Enter the ID of the specific channel the bot will be used on.<br>
You will need to enable developer mode in your Discord settings to see this.

## discordURL
Enter your discord invite URL.<br>
By entering your Discord URL here, you can use the ``/discord`` command to open the Discord URL from within the game.

## banChannelToken
Enter the ID of the specific channel the bot will be used on.<br>
When a player is banned on the server, the information of the banned player is displayed through the set Discord channel.

# Ban
## shareBanList
Default: false<br>
Share ban list between servers.

## shareBanListType
Default: Server<br>
Avaliable: Server, Client<br>
Set whether to use the current server as the Ban main server or as a client.<br>
Only communication priority is different, and both server and client will have the same ban list.

## shareBanListServer
Default: mindustry.kr (my server)<br>
Set up the main server to share the ban list.

# Security
## votekick
Default: false<br>
Allows players to start voting by pressing the hammer icon in the player list.<br>
This feature has the risk of voting being neutralized by trolling users, Modified clients, or griefers, and there have been cases of abuse by Modified clients.<br>
**If you use this function, you agree that _any disputes between players and server security may be vulnerable_.**

## antiGrief
Default: false<br>
Execute various experimental anti-grief functions.<br>
This includes prohibiting access between the same IP and detecting power supply cutoff, which may cause malfunction or instability.

## minimumName
Default: false<br>
Set the player's minimum nickname length to at least 4 characters.

## blockfooclient
Default: true<br>
Blocking foo's client.
If this value is set to false, various cheats, unfair games, unintentional block place, and unexpected plugin errors cannot be prevented.<br>
If you set this value to false, **you agree that the plugin creator will not have any problems with plugin errors and server operation**.

## allowMobile
Default: true<br>
Allow mobile user access.<br>
Setting this value to false will prevent mobile players from entering the server.<br>

## blockNewUser
Default: false<br>
Blocks new users from entering the server.<br>
This feature is useful for malicious users to bypass bans using custom clients or VPNs.