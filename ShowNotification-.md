```csharp
UI.ShowNotification(Source, Message)
```
> *This function show a notification*

#### Arguments
| Argument | Type | Optional | Default Value | Explanation |
|----------|------|----------|---------------|-------------|
| Source | CitizenFX.Core.Player | No | - | Player |
| Message | string | No | - | Message that will be shown |

#### Example
```csharp
public void Example([FromSource] CitizenFX.Core.Player Source)
{
    UI.ShowNotification(Source, "This is a notification");
}
```