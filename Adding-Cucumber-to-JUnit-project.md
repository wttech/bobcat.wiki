If you want to add Cucumber to JUnit project, you need to do few things:

* add this dependency to pom.xml
```xml
<dependency>
        <groupId>com.cognifide.qa.bb</groupId>
        <artifactId>bb-cumber</artifactId>
        <version>${bb.version}</version>
</dependency>
```

* create CucumberInjectorSource.java
```java
package com.cognifide.vmmtp;

import com.google.inject.Guice;
import com.google.inject.Injector;
import cucumber.api.guice.CucumberModules;
import cucumber.runtime.java.guice.InjectorSource;

public class CucumberInjectorSource implements InjectorSource {

	@Override
	public Injector getInjector() {
		return Guice.createInjector(CucumberModules.SCENARIO, new GuiceModule());
	}

}
```

* create cucumber-guice.properties under src/test/resources with path to CucumberInjectorSource
```properties
guice.injector-source=com.cognifide.vmmtp.CucumberInjectorSource
```

* create package 'hooks' under src/main/java/com.cognifide.vmmtp

* create TakeScreenshot.java in hooks
```java
package com.cognifide.vmmtp.hooks;

import com.google.inject.Inject;
import cucumber.api.Scenario;
import cucumber.api.java.After;
import org.openqa.selenium.OutputType;
import org.openqa.selenium.TakesScreenshot;
import org.openqa.selenium.WebDriver;

/**
 * A helper class that can create a screenshot file.
 */
public class TakeScreenshot {
	/**
	 * Inject a WebDriver instance, because it will create the screenshot.
	 */
	@Inject
	private WebDriver webDriver;

	/**
	 * Creates the screenshot, embeds it in the scenario and closes webDriver.
	 */
	@After
	public void takeScreenshotAndClose(Scenario scenario) {
		if (scenario.isFailed() && webDriver instanceof TakesScreenshot) {
			byte[] screenshot = ((TakesScreenshot) webDriver).getScreenshotAs(OutputType.BYTES);
			scenario.embed(screenshot, "image/png");
		}
		webDriver.quit();
	}

}

```

* create also WindowMaximize.java in hooks
```java
package com.cognifide.vmmtp.hooks;

import com.google.inject.Inject;
import cucumber.api.java.Before;
import org.openqa.selenium.WebDriver;

/**
 * A helper class that will maximize window
 */
public class WindowMaximize {

	@Inject
	private WebDriver webDriver;

	@Before
	public void maximize() {
		webDriver.manage().window().maximize();
	}
}
```