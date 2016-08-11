# Rerun failed tests

### Recording information about failed tests
To record information about failed test use annotation @StoreFailedResults.
```java
@RunWith(Bobcumber.class)
@StoreFailedResults("target/failedTests.properties")
@CucumberOptions(
    features = "src/test/resources/",
    plugin = {"pretty", "html:target/cucumber-html-report/aem-checkbox",
        "json:target/aemCheckboxTest.json"},
    tags = {"@aemCheckbox", "~@disabled"},
    glue = "com.cognifide.qa"
)
public class AemCheckboxTest {
}
```

After this, information about failed tests will be stored in provided file.
You can use the same file to more than one test suite.

### Rerun failed tests
To rerun failed tests use standard Bobcumber runner. In cucumber features options indicate where is file with filed tests.
```java
@RunWith(Bobcumber.class)
@CucumberOptions(
    features = {"@target/failedTests.properties"},
    plugin = {"pretty", "html:target/cucumber-html-report/rerun",
        "json:target/rerun.json"},
    glue = "com.cognifide.qa"
)
public class RerunFailedTests {
}
```

> Feature files should be stored in project resources.
