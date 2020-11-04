# Functions (Server-Side)


***
### `Player.GetDataDatabase(Source)`
This function returns information about the player.

#### Arguments
| Argument | Type | Optional | Default Value | Explanation |
|----------|------|----------|---------------|-------------|
| Source | CitizenFX.Core.Player | No | - | Player |

#### Data
| Data | Type | Explanation |
|------|------|-------------|
| Name | dynamic | Player Name |
| DOB | dynamic | Player Date of Birth |
| Sex | dynamic | Player Gender |
| Group | dynamic | Player Group |
| Faction | dynamic | Player Faction |

#### Example
```csharp
public void Example([FromSource] CitizenFX.Core.Player Source)
{
    dynamic PlayerData = Player.GetDataDatabase(Source);
    string PlayerName = PlayerData.Name;
    Console.Debug(PlayerName); //Prints Name of the player
}
```

***
### `Player.AddInventoryItem(Source, Name, Amount)`
This function add an item to player inventory.

#### Arguments
| Argument | Type | Optional | Default Value | Explanation |
|----------|------|----------|---------------|-------------|
| Source | CitizenFX.Core.Player | No | - | Player |
| Name | string | No | - | Item Name |
| Amount | int | No | - | Item Amount |

#### Example
```csharp
public void Example([FromSource] CitizenFX.Core.Player Source)
{
    Player.AddInventoryItem(Source, "Something", 3) //Added item "Something" x3 to Player
}
```
