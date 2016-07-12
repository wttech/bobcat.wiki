# Multi-threaded tests

There are two things that you need to do to run tests in parallel:
* tell Bobcat in how many threads it should run the tests,
* provide a test suite that supports multi-threading

## Defining number of threads

You can use a property to define number of threads. Add the following line to one of your property files:
```
thread.count=3
```

If you run your tests from the command line (for example in Jenkins), you can also define number of threads from command line:

```
mvn clean test -PsomeProfile -U -Dthread.count=3
```
For this to work, you need following line in your POM, in Surefire's configuration section:

```xml
<thread.count>${thread.count}</thread.count>
```

## Concurrent suite runner

`ConcurrentSuite` runner will run all test methods from one test class in one thread, in sequence.

```java
@Modules(GuiceModule.class)
@RunWith(ConcurrentSuite.class)
@Suite.SuiteClasses({
        // some classes
})
public class MySuite {
    // empty
}
```