# Retry failed junit tests

It is possible to rerun failed junit tests if they are using TestRunner class. Such test method should be marked by @Retry annotation
Default number of attempts is set in _junit.reruns_ property. It is also possible to set different number of attempts for each test method using _reruns_ field in annotation.

Here we use default value
```java
@Test
@Retry
public void shouldActivateAndDeactivatePageProperly() {
  ...
}
```

Here custom number of attempts for test is declared
```java
@Test
@Retry(reruns = 2)
public void shouldActivateAndDeactivatePageProperly() {
  ...
}
```
