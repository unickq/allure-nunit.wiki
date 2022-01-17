## Class only attributes
* **AllureNUnit** - main attribute for Allure reporting.
  - `[AllureNUnit]` - creates base root test step. Is useful for displaying setUp/tearDown method results
  - `[AllureNUnit(false)]` - doesn't creates root test step. Is required for [ScreenDiffs](https://github.com/unickq/allure-nunit/wiki/Attachments#screen-diffs)

* **AllureDisplayIgnored** - adds ignored test to reports.
## Class and method attributes
### Suite attributes:
* AllureParentSuite
* AllureSuite
* AllureSubSuite
### Behaviours attributes:
* AllureEpic
* AllureFeature
* AllureStory
### Links attributes:
* AllureTms
* AllureLink
* AllureIssue
### Other attributes:
* AllureLabel
* AllureTag
* AllureSeverity
* AllureOwner
* [AllureStep](https://github.com/unickq/allure-nunit/wiki/AllureStep)