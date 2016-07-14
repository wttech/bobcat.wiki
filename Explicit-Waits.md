## Explicit Waits
Selenium reference: http://www.seleniumhq.org/docs/04_webdriver_advanced.jsp#explicit-waits

BobcatWait is enhanced version of WebDriverWait which is responsible for pausing the test until given condition is fulfilled.
To use BobcatWait just inject it into your class.

```java
@Inject
private BobcatWait wait;
```

## Bobcat ExpectedConditions

### UrlExpectedConditions

Class contains expected conditions for URL, e.g.
```java
wait.withTimeout(10).until(UrlExpectedConditions.pageUrlContains("/home"));
```

### CommonExpectedConditions

Class contains custom conditions for WebElements, e.g.
```java
wait.withTimeout(10).until(CommonExpectedConditions.elementHasAttributeWithValue(menu, "class", "visible"));
```

### JcrExpectedConditions
Class contains expected conditions for JCR, e.g.
```java
  @Inject
  private JcrAuthorUtils provider;
  //..
  bobcatWait.withTimeout(10).until(JcrExpectedConditions.nodeExist(provider.getSession(), "/content"));
```

### How to write own Expected Condition
```java
  @Inject
  private WebDriver webDriver;

  @Inject
  private BobcatWait bobcatWait;
  //..
    bobcatWait.withTimeout(Timeouts.BIG).until(driver -> {
      WebElement button = driver.findElement(By.className("my-button-class"));
      return button.isEnabled();
    }, 2);
```
