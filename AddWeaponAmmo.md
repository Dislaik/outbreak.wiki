```csharp
Player.AddWeaponAmmo(Source, Name, Ammo)
```
> *This function add weapon ammo to player.*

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
    Player.AddWeaponAmmo(Source, "weapon_revolver", 6) //Added revolver ammo to player
}
```