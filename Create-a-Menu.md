## Example
```
Menu MainMenu = new Menu("Admin Menu", "Manage the server");

MainMenu.Register(MainMenu);
MainMenu.AddItem("Hello", "I'm a simple description uwu");

MainMenu.OnItemSelect += (name, index) =>
{
    if (name == "Hello")
    {
       Debug.WriteLine("Do something!");
    }
};

Tick += async () =>
{
    MainMenu.Initiation();

    if (Game.IsControlJustPressed(0, Control.InteractionMenu) && !MainMenu.IsAnyMenuOpen())
    {
        MainMenu.Changer();
    }

    await Task.FromResult(0);
};
```