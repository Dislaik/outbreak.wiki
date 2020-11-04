```csharp
Player.RemoveWeapon(Source, Name)
```
> *This function remove a weapon from player.*

#### Arguments
| Argument | Type | Optional | Default Value | Explanation |
|----------|------|----------|---------------|-------------|
| Source | CitizenFX.Core.Player | No | - | Player |
| Name | string | No | - | Weapon Name |

#### Example
```csharp
public void Example([FromSource] CitizenFX.Core.Player Source)
{
    Player.RemoveWeapon(Source, "weapon_revolver") //Removed revolver from player
}
```