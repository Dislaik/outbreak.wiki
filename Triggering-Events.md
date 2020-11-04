### Triggering Local Events
```csharp
TriggerEvent("ModuleName:Example", Parameter);
```

### Triggering Client Events
```csharp
TriggerServerEvent("ModuleName:Example", Parameter);
```

### Triggering Server Events
```csharp
TriggerClientEvent(Source, "ModuleName:Example", Parameter);
```