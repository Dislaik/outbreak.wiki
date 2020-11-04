```csharp
Player.AddInventoryItem(Source, Name, Amount)
```
> *This function add an item to player inventory.*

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
    Player.AddInventoryItem(Source, "Something", 3) //Added item "Something" x3 to player
}
```
