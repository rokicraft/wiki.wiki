## Server Settings

Docker: https://hub.docker.com/r/hermsi/ark-server/

example `.env`:

```
SESSION_NAME=rokicraft
SERVER_MAP=TheIsland
SERVER_PASSWORD=
ADMIN_PASSWORD=
MAX_PLAYERS=20
UPDATE_ON_START=true
BACKUP_ON_STOP=false
PRE_UPDATE_BACKUP=true
WARN_ON_STOP=true
```

Added to docker-compose.yml, `command: --arkopt,-ActiveEvent=none`

https://github.com/Hermsi1337/docker-ark-server/issues/40

## Game Settings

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

[Game.ini]
EggHatchSpeedMultiplier=60.0
```

### Fjordur

COMMING SOON.