```csharp
UI.ShowSubtitle(Message, Duration)
```
> *This function show subtitle*

#### Arguments
| Argument | Type | Optional | Default Value | Explanation |
|----------|------|----------|---------------|-------------|
| Message | string | No | - | Message that will be shown |
| Duration | int| Yes | 2500 | Time in milliseconds |

#### Example
```csharp
public void Example()
{
    UI.ShowSubtitle("This is a notification", 3000);
}
```