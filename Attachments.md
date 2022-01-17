Make sure you use `[AllureNUnit(false)]`, so the attachments added directly to **testResult** and not root **testCase**

### Attachments
```cs
public static void Attachment()
{
    AllureLifecycle.Instance.AddAttachment("allureConfig.json","AllureConfig.json");
    AllureLifecycle.Instance.AddAttachment("file", "text/plain", "file.txt");
}
```

### Screen Diffs
Implementation of [screen-diff-plugin](https://github.com/allure-framework/allure2/tree/master/plugins/screen-diff-plugin). 
```cs
public static void Diff()
{
    AllureLifecycle.Instance.AddScreenDiff("expected.png", "actual.png", "diff.png");
}
```
###### screenshotDiff label is not required.



