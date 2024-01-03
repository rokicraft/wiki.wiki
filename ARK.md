## ARK Server

現在サーバは停止中です（日時は最終更新日を参照）．

SteamCMDを利用したARKゲームサーバです．
管理者がARKに詳しくないため，参加者の意見を取り入れてサーバ設定/ゲーム設定を適宜変更しています．

ゲームの進行状況等に応じて，新規にワールドを生成しています．
現在のサーバおよびゲームの設定状況は下記のとおりです．

## Server Settings

Docker: https://hub.docker.com/r/hermsi/ark-server/

example `.env`:

```
# Server settings
SESSION_NAME=rokicraft
SERVER_MAP=TheIsland
SERVER_PASSWORD=
ADMIN_PASSWORD=
CONTAINER_NAME=ark-the-island

# Maximum number of players to join your session
MAX_PLAYERS=20
# Whether you want to update the ARK-server upon startup or not
UPDATE_ON_START=true
# Create a backup before gracefully stopping the ARK-server
BACKUP_ON_STOP=false
# Create a backup before updating ARK-server
PRE_UPDATE_BACKUP=true
# Broadcast a warning upon graceful shutdown
WARN_ON_STOP=true
# Port for connections from ARK game client
GAME_CLIENT_PORT=7777
# Raw UDP socket port (always Game client port +1)
UDP_SOCKET_PORT=7778
# RCON management port
RCON_PORT=27020
# Steam's server-list port
SERVER_LIST_PORT=27015
```

Added to docker-compose.yml, `command: --arkopt,-ActiveEvent=none`

https://github.com/Hermsi1337/docker-ark-server/issues/40

## Game Settings

Game.ini should be read-only. `chmod 400 Game.ini`

`[/Script/ShooterGame.ShooterGameMode]` must be written at the top of Game.ini.

### TheIsland

```
[ARGS]
-ActiveEvent=None

[GameUserSettings.ini]
XPMultiplier=20
HarvestAmountMultiplier=4
PlayerCharacterFoodDrainMultiplier=0.25
PlayerCharacterStaminaDrainMultiplier=0.75
TamingSpeedMultiplier=150
DifficultyOffset=1.0
OverrideOfficialDifficulty=5.0
DayTimeSpeedScale=0.25
NightTimeSpeedScale=4.0
serverPVE=True
bDisableStructureDecayPvE=True
DisableDinoDecayPvE=True
DisableWeatherFog=True

[Game.ini]
MatingIntervalMultiplier=0.25
MatingSpeedMultiplier=2.0
EggHatchSpeedMultiplier=30
BabyMatureSpeedMultiplier=10
BabyFoodConsumptionSpeedMultiplier=0.5
BabyCuddleIntervalMultiplier=0.25
BabyImprintAmountMultiplier=2.0
BabyCuddleGracePeriodMultiplier=2.0
BabyCuddleLoseImprintQualitySpeedMultiplier=0.25
bDisableStructurePlacementCollision=True
TamedDinoCharacterFoodDrainMultiplier=0.01
```

### Fjordur

```
[ARGS]
-ActiveEvent=None

[GameUserSettings.ini]
XPMultiplier=20
HarvestAmountMultiplier=4
PlayerCharacterFoodDrainMultiplier=0.25
PlayerCharacterStaminaDrainMultiplier=0.75
TamingSpeedMultiplier=150
DifficultyOffset=1.0
OverrideOfficialDifficulty=5.0
DayTimeSpeedScale=0.25
NightTimeSpeedScale=4.0
serverPVE=True
bDisableStructureDecayPvE=True
DisableDinoDecayPvE=True
DisableWeatherFog=True

[Game.ini]
MatingIntervalMultiplier=0.25
MatingSpeedMultiplier=2.0
EggHatchSpeedMultiplier=30
BabyMatureSpeedMultiplier=10
BabyFoodConsumptionSpeedMultiplier=0.5
BabyCuddleIntervalMultiplier=0.25
BabyImprintAmountMultiplier=2.0
BabyCuddleGracePeriodMultiplier=2.0
BabyCuddleLoseImprintQualitySpeedMultiplier=0.25
bDisableStructurePlacementCollision=True
TamedDinoCharacterFoodDrainMultiplier=0.01
```