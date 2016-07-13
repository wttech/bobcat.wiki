#Aem Content Finder

## Introduction
AEM page in classic authoring mode has Content Finder. Bobcat allows to access it by using AemContentFinder class
 
## How to use it
All methods are described in javadoc
```java
@Inject
private AemContentFinder contentFinder;
```
AemContentFinder can be injected into test or page

```java
contentFinder.clickTab("Images");
```
Switching tabs using their names

```java
contentFinder.search("");
```
Using search field

```java
contentFinder.getResults();
```
Retrieving search results

```java
contentFinder.getElementByIndex(0)
```
Retriving first element from list

### Test example
This test uses AemContentFinder to change image in Image component

```java
package example;

import static org.junit.Assert.assertTrue;

import java.util.List;

import org.junit.AfterClass;
import org.junit.Before;
import org.junit.Test;
import org.junit.runner.RunWith;

import com.cognifide.qa.bb.aem.ui.AemContentFinder;
import com.cognifide.qa.bb.junit.Modules;
import com.cognifide.qa.bb.junit.TestRunner;
import com.cognifide.qa.bb.provider.selenium.BobcatWait;
import com.google.inject.Inject;

import example.GuiceModule;
import example.pageobjects.login.LoginPage;
import example.pageobjects.summer.ImageComponent;
import example.pageobjects.summer.SummerBlockbusterHitsPage;

@RunWith(TestRunner.class)
@Modules(GuiceModule.class)
public class ImageComponentTest {

  @Inject
  private LoginPage loginPage;

  @Inject
  private SummerBlockbusterHitsPage page;

  @Inject
  private AemContentFinder contentFinder;

  private ImageComponent imageComponent;

  @AfterClass()
  public static void afterClass() {
    BobcatWait.sleep(1);
  }

  @Before
  public void before() {
    logIn();
    openPageToTest();
    imageComponent = page.getImageComponent();
  }

  private void openPageToTest() {
    page.open();
    assertTrue("Page is not displayed", page.isDisplayed());
  }

  private void logIn() {
    assertTrue("Login page is not displayed", loginPage.loginAsAuthor().isDisplayed());
  }

  @Test
  public void insertImageTest() {
    contentFinder.clickTab("Images");
    contentFinder.search("");
    List<String> results = contentFinder.getResults();
    if (results.size() > 0) {
      imageComponent.getDialog().open();
      imageComponent.insert(contentFinder.getElementByIndex(0));
      imageComponent.getDialog().ok();
      assertTrue("Image not found",
          results.get(0).contains(imageComponent.getImgAttribute("title")));
    }

  }
}
```
