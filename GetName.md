```csharp
Player.GetName(Source)
```
> *This function returns the name of a player.*

#### Arguments
| Argument | Type | Optional | Default Value | Explanation |
|----------|------|----------|---------------|-------------|
| Source | CitizenFX.Core.Player | No | - | Player |

#### Example
```csharp
public void Example([FromSource] CitizenFX.Core.Player Source)
{
    string PlayerName = Player.GetName(Source);
    Console.Debug(PlayerName); //Prints player name
}
```