# Samples
```csharp
[AllureDisplayIgnored]
[AllureNUnit]
class TestClass
{
    [SetUp]
    public void SetUp()
    {
       Console.WriteLine("Hello, this is TestClass1 setUp");
    }

    [Test(Description = "Sample")]
    [AllureTag("TC-1")]
    [AllureSeverity(SeverityLevel.critical)]
    [AllureIssue("ISSUE-1")]
    [AllureTms("TMS-12")]
    [AllureOwner("unickq")]
    [AllureSuite("PassedSuite")]
    [AllureSubSuite("NoAssert")]
    [AllureSubSuite("Simple")]      
    public void SimpleTestPassed()
    {
        Console.WriteLine(DateTime.Now);
    }

    [Test]
    [Ignore("I'm just an ignored test")]
    public void SimpleTestIgnored1()
    {
    }

    [Test(Author = "unickq")]
    [Description("OLOLO")]
    [AllureSuite("FailedSuite")]
    [AllureSubSuite("DoesNotThrow")]
    [AllureLink("Google", "https://google.com")]
    public void SimpleTestFailed()
    {
        Console.WriteLine("Failed");
        Assert.DoesNotThrow(() =>
        {
            throw new Exception("I'm an exception");
        });
    }
}
```

#### Example project:
Test samples could be found at [TestSamples](https://github.com/unickq/allure-nunit/tree/master/src/TestSamples) folder.

