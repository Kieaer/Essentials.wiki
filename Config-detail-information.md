The plugin already has a description, but you can check it in more detail here.<br>
Plugin config file path: ``config/mods/Essentials/config.hjson``

⚙️ : Plugin main config<br>
🌏 : Plugin network config<br>
🔨 : Anti-grief config<br>
🧰 : Plugin features config<br>
🔐 : Plugin authorize system config

## ⚙️ version
Plugin config version.<br>
This value is used when the plugin is updated, so changing it other than debug is not recommended.

## ⚙️ language
Plugin main language.<br>
Currently, the languages available in the plugin are English(en-US), Korean(ko-KR), Chinese(zh-CN), and Russian(ru-RU).<br>
ex) ``language: en-US`` or ``language: ko-KR``

## ⚙️ logging
Records all events detected by the plugin to a file.<br>
The path of the file is ``config/mods/Essentials/logs``.

## ⚙️ update
This plugin can automatically update when a newer version of the full release build is available.<br>
If this value is set to ``true``, the server checks for updates every time the server starts and updates them automatically.

## ⚙️ debug
Print errors immediately without saving them to a file. Debug only.

## ⚙️ debugcode
Debug code to run specific code. Debug only.

## ⚙️ crash-report
When an error occurs in the plugin, the information necessary for resolving the error is collected and transmitted to the server of the plugin developer.
The information collected is the plugin version, server version, OS, plugin list, plugin configuration file, and stacktrace.

## ⚙️ prefix
📝 Request by [Remint32](https://github.com/Remint32) [#33](https://github.com/Kieaer/Essentials/issues/33)<br>
![Prefix image](https://i.ibb.co/GT0jN5t/2020-05-09-121204.png)<br>
Change this

## ⚙️ database
This's where the plugin configures the database to use.

### internalDB
Using the plugin embedded database

### DBServer
When the embedded database server is active, allows other servers to connect to this database.<br>
Port is ``9090``

### DBurl
Sets the path of the database to be used by the plugin.<br>
The syntax follows the JDBC API.

## 🌏 server-enable
Activate the server to communicate with servers using this plugin.<br>
The server can check rankings on the website, chat between servers, share ban lists, etc.

## 🌏 server-port
An available port is required to activate the server.

## 🌏 client-enable
To connect to the plugin server, this value must be set to ``true``.<br>
It can't be used together with ``server-enable``.

## 🌏 client-port
Enter the server port.

## 🌏 client-host
Set the plugin server address.<br>
The default value is the plugin developer's server address.

## 🌏 banshare
Set this value to ``true`` to allow ban sharing on the server.

## 🌏 bantrust
When the server is active, allow van sharing only for a specific IP.<br>
wildcard cannot be used.

## 🌏 query
Set this value to ``true`` to allow ranking lookup or rest api functionality from the server to your web browser.

## 🔨 antigrief
Turning on this value activates anti-grief.

## 🔨 antivpn
Block VPN users from trying to connect to the server.

## 🔨 antirush
📝 Request by Sharlotte#0018
Set the feature to protect a certain time when the game starts in PvP.

## 🔨 antirushtime
📝 Request by Sharlotte#0018
Set the protection time.<br>
format: HH:mm:ss (Hour:minute:second)<br>
ex) ``antirushtime: 00:10:00`` -> 10 minute<br>
ex) ``antirushtime: 01:00:30`` -> 1 hour 30 seconds

## 🔨 alert-action
📝 Request by [Remint32](https://github.com/Remint32) [#30](https://github.com/Kieaer/Essentials/issues/30)
It displays all the actions that players do in the chat window.<br>
This's the best way to fight the increasingly intelligent griefers.<br>
The message tells you all about clicking a block and putting or removing an item directly from the building.

## 🔨 realname
Fixed by the nickname that the player first accessed.<br>
Change the nickname to completely stop grief again.

## 🔨 strict-name
Players with nicknames that are difficult to recognize when accessing the server will be kicked out.

## 🔨 scanresource
📝 Request by Sharlotte#0018<br>
It monitors core resources and notifies players in the chat window that are consuming certain resources very quickly.

## 🧰 explimit
Set building limits based on player level.

## 🧰 basexp
This's the initial experience setting.

## 🧰 exponent
This's a multiple of the experience required for the next level.<br>
ex) ``exponent: 1.12`` -> ``basexp`` x ``1.12`` = ``next level-up require exp``

## 🧰 levelupalarm
📝 Request by Sharlotte#0018<br>
Notifies the chat window when the player levels up.

## 🧰 alarm-minimal-level
📝 Request by Sharlotte#0018<br>
Notifies the chat window when the player reaches a certain level.

## 🧰 vote
If set to ``true``, the plugin will use the voting function. If set to ``false``, the vanilla vote will be used.

## 🧰 savetime
✔️ This feature was taken from AutoRollback of 삼종.<br>
Set automatic map save time.<br>
ex) ``antirushtime: 00:10:00`` -> 10 minute<br>
ex) ``antirushtime: 01:00:30`` -> 1 hour 30 seconds

## 🧰 rollback
✔️ This feature was taken from AutoRollback of 삼종.<br>
Set whether to allow rollback.

## 🧰 slotnumber
✔️ This feature was taken from AutoRollback of 삼종.<br>
Set the file slot to be temporarily saved when rollback is activated.

## 🧰 border
![Border](https://user-images.githubusercontent.com/44261958/73459676-9de17d00-43ba-11ea-95c6-2f5368bd049b.gif)<br>
When players go out of the map, it causes the player to die instantly.

## 🧰 spawnlimit
📝 Request by [ZacBytes](https://github.com/ZacBytes) [#23](https://github.com/Kieaer/Essentials/issues/23)
Set the maximum number of units that can be used at once in the ``/spawn`` command.

## 🧰 eventport
Set the port to be used by the event server.<br>
Format: ``minimal port``-``maxinum port``<br>
ex) ``8000-8050`` -> The port of the event server is set within the range of 8000 and 8050.<br>

## 🧰 cupdatei
!# [rainbow](https://i.ibb.co/D1XvkQq/rainbow.gif)
Set the update time for the rainbow nickname.

## 🧰 difficulty
### auto-difficulty
Map difficulty is automatically adjusted based on the number of players.

### easy
Set the number of player to change to the easy difficulty.

### normal
Set the number of player to change to the normal difficulty.

### hard
Set the number of player to change to the hard difficulty.

### insane
Set the number of player to change to the insane difficulty.

## 🧰 translate
![Translate](https://i.ibb.co/XXS4123/2020-05-09-133633.png)

### translate
Activate auto-translate feature.

### translateid
Set the papago translate ID

### translatepw
Set the papago translate PW

## 🔐 loginenable
Activate the authorize feature.

## 🔐 loginmethod
Set the login function method.<br>
Avaliable methods: password, discord

## 🔐 validconnect
Block 2 or more users logging into 1 account.

## 🔐 autologin
If the information stored in the account and the player's information are the same, login automatically.

## 🔐 discord
### token
When ``loginmethod`` is ``discord``, set bot token so that players can register account through discord.

### link
Your discord link will be added to the login prompt.
Players need to know the link to register an account.