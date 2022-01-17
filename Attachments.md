Make sure you use `[AllureNUnit(false)]`, so the attachments added directly to **testResult** and not root **testCase**

### Attachments
```cs
public static void Attachment()
{
    AllureLifecycle.Instance.AddAttachment("allureConfig.json","AllureConfig.json");
}
```

### Screen Diffs

```cs
public static void Diff()
{
    AllureLifecycle.Instance.AddScreenDiff("expected.png", "actual.png", "diff.png");
}
```


