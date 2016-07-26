# Working with publish pages

Working with publish pages is similar to author pages. The only difference is extending your Page Objects with `PublishPage` abstract class instead of `AbstractPage` class. When your Page Object will override it - Bobcat will know that properties related to the publish instance should be used. Example:

```java
@PageObject
public class SquarePage extends PublishPage {

   private static final String URL = "/content/geometrixx/en/products/square.html";

   private static final String PAGE_TITLE = "Square";

   @Override
   public String getContentPath() {
      return URL;
   }

   @Override
   public String getPageTitle() {
      return PAGE_TITLE;
   }
}
```

This tells Bobcat to open declared pages on the Publish instance of your AEM. With such declaration, Bobcat will use the following properties from the `instances.properies` file:

* publish.url
* publish.ip
* publish.login
* publish.password

## Example usage in test:

Usage of publish pages doesn't differ from author pages.

```java
@RunWith(TestRunner.class)
@Modules(GuiceModule.class)
public class SquarePageTest {

  @Inject
  private AemLogin aemLogin;

  @Inject
  private SquarePage squarePage;

  @Test
  public void openSquarePageTest() {
    aemLogin.authorLogin();
    squarePage.open();
    assertTrue(squarePage.isDisplayed());
  }
}
```
