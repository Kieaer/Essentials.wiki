This's the latest version of the plugin configuration file. (Formatted)
```json
{
  "settings": {
    "version": 13,
    "language": "en-US",
    "logging": true,
    "update": true,
    "debug": false,
    "debugcode": "none",
    "crash-report": true,
    "prefix": "[green][Essentials] []",
    "database": {
      "internalDB": true,
      "DBServer": false,
      "DBurl": "jdbc:h2:file:./config/mods/Essentials/data/player",
      "old-db-migration": false,
      "old-db-url": "jdbc:sqlite:config/mods/Essentials/data/player.sqlite3",
      "old-db-id": "none",
      "old-db-pw": "none",
      "data-server-url": "none",
      "data-server-id": "none",
      "data-server-pw": "none"
    }
  },
  "network": {
    "server-enable": false,
    "server-port": 25000,
    "client-enable": false,
    "client-port": 25000,
    "client-host": "mindustry.kr",
    "banshare": false,
    "bantrust": [
      "127.0.0.1",
      "localhost"
    ],
    "query": false
  },
  "antigrief": {
    "antigrief": false,
    "antivpn": false,
    "antirush": false,
    "antirushtime": "00:10:00",
    "alert-action": false,
    "realname": false,
    "strict-name": false,
    "scanresource": false
  },
  "features": {
    "explimit": false,
    "basexp": 500,
    "exponent": 1.12,
    "levelupalarm": false,
    "alarm-minimal-level": 20,
    "vote": true,
    "savetime": "00:10:00",
    "rollback": false,
    "slotnumber": 1000,
    "border": false,
    "spawnlimit": 500,
    "eventport": "8000-8050",
    "cupdatei": 1000,
    "difficulty": {
      "auto-difficulty": false,
      "easy": 2,
      "normal": 4,
      "hard": 6,
      "insane": 10
    },
    "translate": {
      "translate": false,
      "translateid": "none",
      "translatepw": "none"
    }
  },
  "auth": {
    "loginenable": false,
    "loginmethod": "password",
    "validconnect": false,
    "autologin": true,
    "discord": {
      "token": "none",
      "link": "none"
    }
  }
}
```