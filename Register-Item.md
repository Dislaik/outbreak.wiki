#### Server-Side
```csharp
EventHandlers["Inventory:RegisterItem[ItemName]"] += new Action<CitizenFX.Core.Player, string>(TargetMethod);


private void TargetMethod([FromSource] CitizenFX.Core.Player Source, string Name)
{
    Console.Debug($"Item {Name} doing something");
}
```