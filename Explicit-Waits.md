## BobcatWait

BobcatWait is enhanced version of WebDriverWait which is responsible for pausing the test until given condition is fulfilled.
To use BobcatWait just inject it into your class.

```java
@Inject
private BobcatWait wait;
```

## ExpectedConditions
### UrlExpectedConditions
```java
wait.withTimeout(10).until(UrlExpectedConditions.pageUrlContains("/home"));
```

### CommonExpectedConditions
```java
wait.withTimeout(10).until(CommonExpectedConditions.elementHasAttributeWithValue(menu, "class", "visible"));
```


