# Getting contents of a component

To test our components against multiple test cases we need to be able to get their inner content as HTML. Bobcat provides an easy way to do this. Take a look at this example test case:

```java
//...
  private AuthorPage page;
//..
  @Test
  public void shouldContainEnteredText() {
    page.configureComponent(parsys, TEXT_COMP_NAME, "plain_text");
    String contents = page.getContent(TextComponent.class).getOuterHTML();
    assertThat(contents, containsString("<p>test test test</p>"));
  }
```

<sub>If you don't know how to get `AuthorPage` please refer to the [[Adding a new page]] tutorial.</sub>

The `AuthorPage#getContent` method returns instance of desired component class from a parsys defined in the `pages.yml` configuration file for this particular page. In this case the `getOuterHTML` method is invoked. You can find `TextComponent` class implementation below: 

```java
import com.cognifide.qa.bb.constants.HtmlTags;
import com.cognifide.qa.bb.qualifier.CurrentScope;
import com.cognifide.qa.bb.qualifier.PageObject;
import com.google.inject.Inject;

import org.openqa.selenium.WebElement;

@PageObject
public class TextComponent {
  //...
  @Inject
  @CurrentScope
  private WebElement component;

  public String getOuterHTML() {
    return component.getAttribute(HtmlTags.Properties.OUTER_HTML);
  }

  //...

}
```

Since the `TextComponent` is a `PageObject` - it's referring to the existing element in the DOM. This allows you to get HTML attributes from it like `outerHTML` as in this example. It returns markup of the component which can be put against any test case. 