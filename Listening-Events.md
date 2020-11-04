```csharp
EventHandlers["ModuleName:Example"] += new Action<string>(TargetMethod);


private void TargetMethod(string eventParam)
{
    Console.Debug(eventParam);
}
```