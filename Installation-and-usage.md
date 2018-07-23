## Installation

### Using NuGet Packages
In Visual Studio, from the Tools menu, select NuGet Package Manager | Manage NuGet packages for a solution... Open the Browser tab, and Scroll or use search to locate the **NUnit.Allure** packages.

[![NuGet](http://flauschig.ch/nubadge.php?id=NUnit.Allure)](https://www.nuget.org/packages/NUnit.Allure)

### Downloading binary File
Dowload binaries from releases.

In your test assemblies, add a reference to NUnit.Allure.dll and its referernces (Allure.Commons.dll, nunit.framework.dll, Newtonsoft.Json.dll, MimeTypesMap.dll) using the copy in the subdirectory for the appropriate runtime version.


## Usage

### Allure configuration
Create **allureConfig.json** and configure it using [Allure.Commons manual](https://github.com/allure-framework/allure-csharp/wiki/Allure.Commons#configuration). Make sure allureConfig is copied to build output directory.

### Allure NUnit usage 
Add [[AllureNUnit]](https://github.com/unickq/allure-nunit/blob/master/src/Core/AllureNUnitAttribute.cs) attribute to test fixture to have allure reports:
```csharp
[AllureNUnit]
class TestFixture
{
    [OneTimeSetUp]
    public void OneTimeSetup()
    {
        AllureLifecycle.Instance.CleanupResultDirectory();
    }
}
```
#### Platforms supported:
* .NET 4.5
* .NET Standard	2.0
