# Functions (Server-Side)


***

### `Player.GetDataDatabase(Source)`
This functions returns information about the player.

#### Arguments
| Argument | Type | Optional | Default Value | Explanation |
|----------|-----------|----------|---------------|-------------|
| Source | CitizenFX.Core.Player | No | - | Player |

#### Data
| Data | Type | Explanation |
|------|------|-------------|
| Name | string | Player Name |
| DOB | string | Player Date of Birth |
| Sex | string | Player Gender |
| Group | string | Player Group |
| Faction | string | Player Faction |

#### Example
```csharp
public void Example([FromSource] CitizenFX.Core.Player Source)
{
    dynamic PlayerData = Player.GetDataDatabase(Source);
    string PlayerName = PlayerData.Name;
    Console.Debug(PlayerName); //Returns Name of the player
}
```

***
