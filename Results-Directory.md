### Results directory:

Result directory configured in ```allureConfig.json```

Final relative location depends on the executor. Visual Studio stores all data in %TEMP%, Resharper has own options to store, NUnit Console Runner uses Environment.CurrentDirectory. 

Check `AllureLifecycle.Instance.ResultsDirectory` static property.