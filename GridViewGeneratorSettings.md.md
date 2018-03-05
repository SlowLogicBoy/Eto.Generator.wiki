`GridViewGeneratorSettings.HeaderTextDelegate` - allows you to change what is displayed in column header

Example using [Humanizer library](https://github.com/Humanizr/Humanizer):

```csharp
var gridViewGeneratorSettings = new GridViewGeneratorSettings{
    HeaderTextDelegate = (p) => p.Name.Humanize() //This allows you to change what is displayed in column header
}
var gridView = new GridViewGenerator().GetGridView<MyModel>(gridViewGeneratorSettings);
```

Result:

![humanizer](https://raw.githubusercontent.com/SlowLogicBoy/Eto.Generator/master/Resources/Humanizer.PNG)