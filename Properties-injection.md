# Properties injection

## Named properties

To retrieve a property from the property files, you use Guice's `@Inject` annotation with additional `@Named` annotation.
As a parameter for `@Named` annotation, you use name of the property, as stated in the property file.
Here is an example:
```java
@Inject
@Named("webdriver.type")
private String type;
 
@Inject
@Named("webdriver.defaultTimeout")
private int defaultTimeout;
```

## Injecting Properties class

It is also possible to inject Properties instance. This instance is initialized by Bobcat and contains all the properties that Bobcat found in the property files.
Example:
```java

@Singleton
public class TestEventCollector implements TestReportElement {
    // ...
 
    @Inject
    private Properties properties;
 
    // ...
}
```

Example use of the Properties is in `SimpleReporter` (which is one the implementations of the Reporter available in Bobcat):

```java
    @Override
    public void properties(Properties properties) {
    setStream();
    stream.println("Properties:");
    Iterator<Entry<Object, Object>> entryIterator = properties.entrySet().iterator();
    while (entryIterator.hasNext()) {
        Entry<Object, Object> entry = entryIterator.next();
        stream.println(String.format("%s: %s", entry.getKey(), entry.getValue()));
    }
}
```
