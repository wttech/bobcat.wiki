##TrafficAnalyzer

TrafficAnalyzer provides a set of tools that lets you capture and analyze network traffic between browser controlled by Bobcat and the internet.

##How to start?
Add dependencies to your POM file:
```
<dependency>
    <groupId>com.cognifide.qa.bb</groupId>
    <artifactId>bb-traffic</artifactId>
    <version>${bb.version}</version>
</dependency>
```

Enable proxy by property:
```
proxy.enabled=true
```

Install TrafficModule in GuiceModule
```java
install(new TrafficModule());
```

###Write a test
```java
  //Inject TrafficAnalyzer
  @Inject
  private TrafficAnalyzer analyzerUnderTest;

  @Test
  public void shouldReportThatExpectedCallWasPresent() throws ExecutionException, InterruptedException {

    //Prepare predicate
    Map<String, String> queryStringEntries = new HashMap<>();
    queryStringEntries.put("id", "GTM-W2M8HH");
    Future<Boolean> analysisResult = analyzerUnderTest.analyzeTraffic("/gtm.js", queryStringEntries, 10);

    //Open page in webDriver
    webDriver.get("http://www.cognifide.com/contact-us");

    //Check results
    assertThat(analysisResult.get(), is(true));
    }
```
