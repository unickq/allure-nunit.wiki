If you don't like wrapping methods into steps using [WrapInStep](https://github.com/unickq/allure-nunit/blob/f3a08225f193e54e032d1d6030e1d1817a8a6f0a/src/Core/AllureExtensions.cs#L57)

```csharp
AllureLifecycle.Instance.WrapInStep(() =>
{
   //Code
}, "Step name");

var result = AllureLifecycle.Instance.WrapInStep(() =>
{
   //return result;
}, "Step name");
```
You can use [NUnit.Allure.Steps](https://www.nuget.org/packages/NUnit.Allure.Steps) package. Works only with dotnet core 2.1 as it depends on [AspectInjector](https://github.com/pamidur/aspect-injector).

```csharp
[AllureStep]
public void MethodExample()
{
    //Step name = "MethodExample"
}
```