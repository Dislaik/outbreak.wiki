```csharp
Player.HasWeapon(Source, Name)
```
> *This function returns a boolean that checks whether or not the player carries a weapon.*

#### Arguments
| Argument | Type | Optional | Default Value | Explanation |
|----------|------|----------|---------------|-------------|
| Source | CitizenFX.Core.Player | No | - | Player |
| Name | string | No | - | Weapon Name |

#### Example
```csharp
public void Example([FromSource] CitizenFX.Core.Player Source)
{
    if (Player.HasWeapon(Source, "weapon_bat")) //Check if player have a bat
    {
        Player.AddWeapon(Source, "weapon_bat"); //Added bat to player
    }
    else
    {
        Player.ShowNotification(Source, "Sorry Nope"); //Notification
    }
}
```