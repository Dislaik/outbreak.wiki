```csharp
UI.ShowSubtitle(Source, Message, Duration)
```
> *This function show subtitle*

#### Arguments
| Argument | Type | Optional | Default Value | Explanation |
|----------|------|----------|---------------|-------------|
| Source | CitizenFX.Core.Player | No | - | Player |
| Message | string | No | - | Message that will be shown |
| Duration | int| Yes | 2500 | Time in milliseconds |

#### Example
```csharp
public void Example([FromSource] CitizenFX.Core.Player Source)
{
    UI.ShowSubtitle(Source, "This is a subtitle", 3000);
}
```