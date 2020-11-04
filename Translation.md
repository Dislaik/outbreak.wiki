`"ModuleName"/Data/Locales.cs`
```csharp
public partial class Example
{
    public void Locales()
    {
        Translate.Locale["EN"] = new Dictionary<string, string>(){
            {"Example:Test", "This is a Example"}
        };

        Translate.Locale["ES"] = new Dictionary<string, string>(){
            {"Example:Test", "Esto es un ejemplo"}
        };
    }
}
```
`"ModuleName"/Main.cs`
```csharp
public partial class Example : BaseScript
{
    Translation Translate { get; } = new Translation(Config.Lang);
    public Example()
    {
        Events();
        Locales();

        Console.Debug(Translate._("Example:Test"));//Prints "This is a Example"

    }
}
```