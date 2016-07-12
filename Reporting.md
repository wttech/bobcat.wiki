# Reporters
Reporter is a utility that turns the immaterial log representation into a visible being.
Currently there are 4 reporters available: 
* html, json, simple – reporters that dump logs to a file (simple uses a plain text file),
* stdout – reporter that uses the same formatting as "simple" but report is displayed in system standard output (aka console).

You can use multiple reporters or no reporters at all. To configure reporters set property `bobcat.report.reporter`:

```properties
# possible values: html, json, simple, stdout
bobcat.report.reporter=html,json,simple,stdout
```

Simply by using test runners and turning reporting on (with a single property) you will get a basic yet comprehensive report.
 
Logging rule associated with the runners creates entries for test start, test end, tests result and all web driver events.
If a test fails, the rule automatically creates a screenshot entry and attaches it to the log.

***Currently Bobcat's reporting framework is separate from Cucumber Reports.***

## Properties
Property file `report.properties` contains two properties that control behavior of the reporting framework:
* `bobcat.report.path` – directory where Bobcat stores report files. Default value: `./target/report`.
* `bobcat.report.reporter` – reporter types; allowed values are : html, json, simple, stdout. Any comma-separated combination of these values is allowed.

## Logging utilities

Following logging utilities are available:
* `Logger` – a basic logger that allows manual creation of log entries (common set of info, warning, error entries; allows also manual creation of sub-reports),
* `BobcatAssertions` – a set of basic assertions that automatically create log entries in case of failure/success,
* `@Subreport` annotation + associated interceptor.

These utilities create log entries and store them in a in-memory collection. When reported is used, these entries are present in the report.
Logging sub-module contains two additional loggers that listen to web driver events and proxy events. They are always turned on.

### Logger

You can create log entries manually using a Logger.
To get access to the Logger, inject it into your class:

```java
import com.cognifide.qa.bb.logging.Logger;
 
// ....
 
@Inject
private Logger logger;
```

### Messages
To put a custom message in the log, create an info entry:
```java
logger.info("1");
```
There are similar methods for warning and error entries.

### Screenshots

To put a screenshot in the report, create a screenshot entry:

```java
logger.screenshot();
```

Bobcat will ask web driver to take a screenshot, store the screenshot in a file and create a log entry pointing to the file.
If you don't have an active web driver instance and try to create a screenshot, logger will throw an exception.


### WebDriver events

To add an event entry to the report, use Logger's "event" method:

```java
long start = System.currentTimeMillis();
checkPresenceOfSomeElement(".my.custom.locator");
long end = System.currentTimeMillis();
logger.event("checkingPresence", "By css (.my.custom.locator)", end - start);
```

Logging submodule automatically logs all WebDriver events, so you will rarely need to use Logger's "event" method.

### Bobcat assertions

`BobcatAssertions` class contains basic assertions.
For each assertion, framework will create a corresponding log entry, indicating if the assertion succeeded or failed.
If you want to use the assertions, inject an instance of `BobcatAssertions` in your test class:

```java

@RunWith(TestRunner.class)
@Modules(GuiceModule.class)
public class RegexMatcherTest {
 
    private static final String REGEX = "[A-Z][a-z]{2}\\s[A-Z][a-z]{2}\\s\\d{1,2}\\s\\d{1,2}:\\d{1,2}:\\d{1,2}\\s[A-Z]{2,4}\\s[0-9]{4}";
 
    @Inject
    private BobcatAssertions bobcatAssertions;
 
    @Test
    public void regexMatcherTest() {
        String time = Calendar.getInstance().getTime().toString();
        bobcatAssertions.assertMatches(time, REGEX);
    }
}
```

Most of the assertions in `BobcatAssertions` are hard assertions. We call an assertion hard if it breaks test execution immediately when it fails:

```java

@RunWith(TestRunner.class)
@Modules(GuiceModule.class)
public class CqSidekickTest {
    // ...
 
    @Test
    public void testGridByIndex() {
        sidekick.clickTab(SidekickTab.VERSIONING);
        sidekick.expandSectionIfCollapsed(SidekickSection.LAUNCHES);
        assertions.assertTrue("Checkbox is not selected", sidekick.getGrid(SidekickSection.LAUNCHES).getGridRow(0).selectGridCheckbox().isGridRowCheckboxSelected());
    }
 
    // ...
}
```

***There is one assertion that is not hard, `softAssert`. If `softAssert` fails, framework will create an error log entry, mark the test as failed and the test execution will continue.***

## Subreports

Subreport is a named section of the log, consisting of a group of log entries.
It has a beginning and end.
Subreport is also a log entry, which means subreports can be nested.
 
Recommended way to create a subreport is by annotating any test or any public method used by a test with `@Subreport` annotation.
Framework will put into the subreport all log entries created between method start point and end point. (This means that subreport will also include all entries created by methods called from the top method.)

For example:

```java
@Subreport("someMethodSubreport")
public void someMethod() {
}
```

Another way to create a subreport is by invoking `startSubreport` and `endSubreport`:

```java
@Test
public void test() {
    logger.info("1");
    logger.screenshot();
    logger.startSubreport("a");
    logger.info("2");
    someMethod();
    logger.info("3");
    logger.endSubreport("a");
    logger.info("4");
    logger.startSubreport("b");
    logger.info("5");
    logger.startSubreport("c");
    logger.info("6");
}
```
Please notice that:
* Starting a new subreport doesn't automatically close previous subreport.
* It is a good practice to close each subreport that was opened manually.
* After test completes, all opened subreports will be closed automatically.

## Example HTML report
Below you can find out how the exaple HTML test report looks like:

![Report](./assets/report.png)