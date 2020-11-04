```csharp

```

### Listening Local Events
```csharp
EventHandlers["ModuleName:Example"] += new Action<string>(TargetMethod);


private void TargetMethod(string eventParam)
{
    Console.Debug(eventParam);
}
```

### Listening Client Events
```csharp
EventHandlers["ModuleName:Example"] += new Action<string>(TargetMethod);


private void TargetMethod(string eventParam)
{
    Console.Debug(eventParam);
}
```

### Listening Server Events
```csharp
EventHandlers["ModuleName:Example"] += new Action<CitizenFX.Core.Player, string>(TargetMethod);


private void TargetMethod([FromSource] CitizenFX.Core.Player Source, string eventParam)
{
    Console.Debug(eventParam);
}
```