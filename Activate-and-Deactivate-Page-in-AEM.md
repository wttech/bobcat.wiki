# Activate and Deactivate Page in AEM

## Basics

In order to have something to activate and deactivate we need to create a page. At first we have to inject our Site Admin Page which will be used to create, activate and deactivate the page and AEM Login to get logged in.

```java
  @Inject
  private AemLogin aemLogin;

  @Inject
  private SiteAdminPage siteAdminPage;
```
Now - let's create a method which will be creating our page:

```java
  private static final String CREATED_PAGE_TITLE = "What is bobcat";
  private static final String CREATE_PAGE_TEMPLATE = "Media Article";
...
 private void createPage() {
    if (!siteAdminPage.isPagePresent(CREATED_PAGE_TITLE)) {
      page.createNewPage(CREATED_PAGE_TITLE, CREATE_PAGE_TEMPLATE);
    }
    assertTrue(siteAdminPage.isPagePresent(CREATED_PAGE_TITLE));
    assertTrue(siteAdminPage.isTemplateOnTheList(CREATED_PAGE_TITLE, CREATE_PAGE_TEMPLATE));
    reportEntryLogger.info("test page created");
  }
```
This method will use the Site Admin page to creeate our test page if it doesn't already exist . But wait - how to open the Site Admin page? We can use `@Before` annotation:

```java
  private static final String BASE_PARENT_URL = "/content/geometrixx-media/en/entertainment";
  ...
  @Before
  public void openSiteadminPage() {
    aemLogin.authorLogin();
    siteAdminPage.open(BASE_PARENT_URL);
  }
```

This tells Bobcat that before each test it should login to the AEM with author credentials and open some base page in the site admin page's context. Now - let's implement a method that will be creating our test page:

```java
private void createPage() {
    if (!page.isPagePresent(CREATED_PAGE_TITLE)) {
      page.createNewPage(CREATED_PAGE_TITLE, CREATE_PAGE_TEMPLATE);
    }
    assertTrue(page.isPagePresent(CREATED_PAGE_TITLE));
    assertTrue(page.isTemplateOnTheList(CREATED_PAGE_TITLE, CREATE_PAGE_TEMPLATE));
    reportEntryLogger.info("test page created");
  }
```

Please bear in mind that your test suite should left the environment intact after testing. So - when we are creating a test page for testing we should delete it after test. `@After` annotation can be useful here:

```java
 private void removePage(String parentPath, String pageTitle) {
    page.open(parentPath);
    if (page.isPagePresent(pageTitle)) {
      page.deletePage(pageTitle);
    }
  }

  @After
  public void cleanUp() {
    removePage(DESTINATION_PARENT_URL, CREATED_PAGE_TITLE);
  }
```

## Page activation and deactivation

When the test page is not present, method `createNewPage` will create a page of name `CREATED_PAGE_TITLE` from `CREATE_PAGE_TEMPLATE` page template. Now we can start implementing our test cases. Let's start from basic activation and deactivation:

```java
  @Test
  public void shouldActivateAndDeactivatePageProperly() {
    SiteAdminGridRow createdPageGridRow;
    createPage();

    page.activatePage(CREATED_PAGE_TITLE);
    createdPageGridRow = page.getGrid().selectPageByTitle(CREATED_PAGE_TITLE);
    assertThat(createdPageGridRow.getActivationStatus(), is(ActivationStatus.ACTIVATED));

    page.deactivatePage(CREATED_PAGE_TITLE);
    createdPageGridRow = page.getGrid().selectPageByTitle(CREATED_PAGE_TITLE);
    assertThat(createdPageGridRow.getActivationStatus(), is(ActivationStatus.DEACTIVATED));
  }
```

Now let's take a closer look at this method step by step:

```java
   SiteAdminGridRow createdPageGridRow;
   createPage();
```
At first we are defining our SiteAdminGridRow variable which will be used to manage Site Admin data, it will be described more clearly in a second. After that we are creating our test page using a method that we know well already.


```java
  page.activatePage(CREATED_PAGE_TITLE);
  createdPageGridRow = page.getGrid().selectPageByTitle(CREATED_PAGE_TITLE);
  assertThat(createdPageGridRow.getActivationStatus(), is(ActivationStatus.ACTIVATED));
```

First method is obvious - we are activating the created page using Site Admin Page. On the second line we are initializng the `createdPageGridRow` by obtaining Site Admin's grid and selecting the test page we created before. The last step is just comparing the expected activation status with the actual status in the Site Admin Page Grid Row.

> But what is this grid row actually?

It should be well described by this picture:

![SiteAdminGridRow of example page](./assets/siteadmin.png)

The `SiteAdminGridRow` is marked by black rectangle - it contains lots of information, including activation and deactivation status which is obtained by `getActivationStatus()` method. The test case with deactivating a page looks similar and should be obvious now.



## Scheduling page activation and deactivation

Now let's test a case in which we will be scheduling page activation and deactivation to some time in the future. Scheduling activation:

```java
  @Test
  public void shouldActivatePageLater() {
    createPage();
    page.activatePageLater(CREATED_PAGE_TITLE, "21/06/16", "10:12 AM");
    SiteAdminGridRow createdPageGridRow = page.getGrid().selectPageByTitle(CREATED_PAGE_TITLE);
    assertThat(createdPageGridRow.getPageStatusToolTip(),
        containsString(PageStatus.SCHEDULED_ACTIVATION.getStatusCss()));
  }
``` 
Let's take a closer look at this method:

`page.activatePageLater(CREATED_PAGE_TITLE, "21/06/16", "10:12 AM");`
This line is scheduling page activation by clicking _Activate Later_ button and providing date and time as shown at the following image:

![SiteAdminGridRow of example page](./assets/activate-later.png)

The last line is checking whether the Page Status Tooltip contains proper information by hovering a mouse cursor on it as shown at the image below:

![Scheduled Activation Status](./assets/shcheduled-activation-status.png)

The test case for scheduling page deactviation looks similar:

```java
  @Test
  public void shouldDeactivatePageLater() {
    createPage();
    page.deactivatePageLater(CREATED_PAGE_TITLE, "21/06/16", "10:12 AM");
    SiteAdminGridRow createdPageGridRow = page.getGrid().selectPageByTitle(CREATED_PAGE_TITLE);
    assertThat(createdPageGridRow.getPageStatusToolTip(),
            containsString(PageStatus.SCHEDULED_DEACTIVATION.getStatusCss()));
  }
```

## Final code

This concludes the page activation and deactivation tutorial. The complete code can be found below:

```java
import static org.hamcrest.CoreMatchers.containsString;
import static org.hamcrest.CoreMatchers.is;
import static org.junit.Assert.assertThat;

import org.junit.After;
import org.junit.Before;
import org.junit.Test;
import org.junit.runner.RunWith;

import com.cognifide.qa.bb.aem.ui.wcm.constants.PageStatus;
import com.cognifide.bdd.demo.GuiceModule;
import com.cognifide.qa.bb.aem.AemLogin;
import com.cognifide.qa.bb.aem.ui.wcm.SiteAdminPage;
import com.cognifide.qa.bb.aem.ui.wcm.constants.ActivationStatus;
import com.cognifide.qa.bb.aem.ui.wcm.elements.SiteAdminGridRow;
import com.cognifide.qa.bb.junit.Modules;
import com.cognifide.qa.bb.junit.TestRunner;
import com.google.inject.Inject;


@RunWith(TestRunner.class)
@Modules(GuiceModule.class)
public class SiteAdminTest {

  private static final String CREATE_PAGE_TEMPLATE = "Media Article";

  private static final String BASE_PARENT_URL = "/content/geometrixx-media/en/entertainment";

  private static final String CREATED_PAGE_TITLE = "What is bobcat";


  @Inject
  private AemLogin aemLogin;

  @Inject
  private SiteAdminPage page;

  @Before
  public void openSiteadminPage() {
    aemLogin.authorLogin();
    page.open(BASE_PARENT_URL);
  }

  @Test
  public void shouldActivateAndDeactivatePageProperly() {
    SiteAdminGridRow createdPageGridRow;
    createPage();

    page.activatePage(CREATED_PAGE_TITLE);
    createdPageGridRow = page.getGrid().selectPageByTitle(CREATED_PAGE_TITLE);
    assertThat(createdPageGridRow.getActivationStatus(), is(ActivationStatus.ACTIVATED));

    page.deactivatePage(CREATED_PAGE_TITLE);
    createdPageGridRow = page.getGrid().selectPageByTitle(CREATED_PAGE_TITLE);
    assertThat(createdPageGridRow.getActivationStatus(), is(ActivationStatus.DEACTIVATED));
  }

  @Test
  public void shouldActivatePageLater() {
    createPage();
    page.activatePageLater(CREATED_PAGE_TITLE, "21/06/16", "10:12 AM");
    SiteAdminGridRow createdPageGridRow = page.getGrid().selectPageByTitle(CREATED_PAGE_TITLE);
    assertThat(createdPageGridRow.getPageStatusToolTip(),
        containsString(PageStatus.SCHEDULED_ACTIVATION.getStatusCss()));
  }

  @Test
  public void shouldDeactivatePageLater() {
    createPage();
    page.deactivatePageLater(CREATED_PAGE_TITLE, "21/06/16", "10:12 AM");
    SiteAdminGridRow createdPageGridRow = page.getGrid().selectPageByTitle(CREATED_PAGE_TITLE);
    assertThat(createdPageGridRow.getPageStatusToolTip(),
            containsString(PageStatus.SCHEDULED_DEACTIVATION.getStatusCss()));
  }

  private void removePage(String parentPath, String pageTitle) {
    page.open(parentPath);
    if (page.isPagePresent(pageTitle)) {
      page.deletePage(pageTitle);
    }
  }

  private void createPage() {
    if (!page.isPagePresent(CREATED_PAGE_TITLE)) {
      page.createNewPage(CREATED_PAGE_TITLE, CREATE_PAGE_TEMPLATE);
    }
    assertTrue(page.isPagePresent(CREATED_PAGE_TITLE));
    assertTrue(page.isTemplateOnTheList(CREATED_PAGE_TITLE, CREATE_PAGE_TEMPLATE));
    reportEntryLogger.info("test page created");
  }


  @After
  public void cleanUp() {
    removePage(BASE_PARENT_URL, CREATED_PAGE_TITLE);
  }

}
```

