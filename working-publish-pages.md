# Working with publish pages

Working with publish pages is similar to author pages. The only difference is extending your Page Objects with `PublishPage` abstract class instead of `AbstractPage` class. When your Page Object will override it - Bobcat will know that properties related to the publish instance should be used. Example:

```java
@PageObject
public class SummerBlockbusterHitsPage extends PublishPage {
//..
}
```

This tells Bobcat to open declared pages on the Publish instance of your AEM. With such declaration, Bobcat will use the following properties from the `instances.properies` file:

* publish.url
* publish.ip
* publish.login
* publish.password
