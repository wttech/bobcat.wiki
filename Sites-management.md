# Touch UI Sites management

## Description
![Site management](./assets/sites-management.png)

 Main elements:
   
   * SiteadminPage class is the main part of Bobcat's support of AEM Sites mangement.
   * ChildPageRow class

## SiteadminPage class

Operating on AEM Sites page management tool is possible using `SiteadminPage` class, which implements `SiteadminActions` interface.
Several operations are supported, i.e. creating, copying, moving, activating. There is also several additional methods added to API that provides useful functionalities.

To operate using SiteadminPage class we need be logged in to AEM author instance. It can be done using `AemLogin` class as in example below :

```
public class SiteadminTest {

  @Inject
  private SiteadminPage siteadminPage;

  @Inject
  private AemLogin login;

  @Before
  public void setUp() {
    login.authorLogin();
  }

  @Test
  public void shouldOpenSiteadminInDesiredContext() {
      siteadminPage.open("/content/desiredContext");
  }
```

 List of operations supported :
 
  * [[Open sites in context|Sites open in context]]
  * [[Create new page|Sites create new page]]
  * [[Publish and unpublish|Sites publish and unpublish]]
  * [[Delete page|Sites delete page]]
  * [[Copy and move page|Sites copy and move]]
  * [[Check page presence|Sites miscelaneous(#check-page-presence)]]
  * [[Wait for page count|Sites miscelaneous(#wait-for-page-count)]]
  * [[Check if subPages are present|Sites miscelaneous(#check-if-subpages-are-present)]]

## ChildPageRow class

As `AEM Sites` is used to maintain pages, we can have access to single page's information in the list of sub-pages.
`ChildPageRow` class provides functionalities listed below:

  * page title
  * page href
  * ability to select page in the list
  * getting [[PageModificationInfo|Sites ChildPageRow(#pagemodificationinfo)]] of the page
  * getting [[PageActivationStatus|Sites ChildPageRow(#pageactivationstatus)]] of the page
  
More detailed documentation is available on the [[ChildPageRow class|Sites ChildPageRow]] page.
