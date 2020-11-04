```csharp
Player.CanCarryItem(Source, Name, Amount)
```
> *This function returns a boolean checking whether or not the player can carry an item.*

#### Arguments
| Argument | Type | Optional | Default Value | Explanation |
|----------|------|----------|---------------|-------------|
| Source | CitizenFX.Core.Player | No | - | Player |
| Name | string | No | - | Item Name |
| Amount | int| No | - | Item Amount |

#### Example
```csharp
public void Example([FromSource] CitizenFX.Core.Player Source)
{
    if (Player.CanCarryItem(Source, "something", 2)) //Check if player can carry item "something" x2
    {
        Player.AddItem(Source, "something", 2); //Added item to player inventory
    }
    else
    {
        Player.ShowNotification(Source, "Sorry Nope"); //Notification
    }
}
```