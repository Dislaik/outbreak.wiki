```csharp
Player.RemoveWeaponAmmo(Source, Name, Ammo)
```
> *This function remove weapon ammo from player.*

#### Arguments
| Argument | Type | Optional | Default Value | Explanation |
|----------|------|----------|---------------|-------------|
| Source | CitizenFX.Core.Player | No | - | Player |
| Name | string | No | - | Weapon Name |
| Ammo | int| No | - | Weapon Ammo |

#### Example
```csharp
public void Example([FromSource] CitizenFX.Core.Player Source)
{
    Player.RemoveWeaponAmmo(Source, "weapon_revolver", 6) //Removed revolver ammo from player
}
```