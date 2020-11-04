```csharp
Player.RemoveInventoryItem(Source, Name, Amount)
```
> *This function remove an item from player inventory.*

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
    Player.RemoveInventoryItem(Source, "Something", 3) //Removed item "Something" x3 from player
}
```
