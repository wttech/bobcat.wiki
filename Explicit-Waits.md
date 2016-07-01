## Explicit Waits
Selenium reference: http://www.seleniumhq.org/docs/04_webdriver_advanced.jsp#explicit-waits

BobcatWait is enhanced version of WebDriverWait which is responsible for pausing the test until given condition is fulfilled.
To use BobcatWait just inject it into your class.

```java
@Inject
private BobcatWait wait;
```

## Custom ExpectedConditions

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


