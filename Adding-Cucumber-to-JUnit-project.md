If you want to add Cucumber to JUnit project, you need to do 3 things:

* add this dependency to pom.xml
```
<dependency>
        <groupId>com.cognifide.qa.bb</groupId>
        <artifactId>bb-cumber</artifactId>
        <version>${bb.version}</version>
</dependency>
```

* create CucumberInjectorSource.java
```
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

* create file cucumber-guice.properties under src/test/resources with path to CucumberInjectorSource
```
guice.injector-source=com.cognifide.vmmtp.CucumberInjectorSource
```