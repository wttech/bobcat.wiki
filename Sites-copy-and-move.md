# Sites management

## Copying and moving pages

Another operations using AEM Sites management page supported by `SiteadminPage` class are copying and moving pages.

#### Copying page

Copying functionality is provided by `SiteadminPage.copyPage(String title, String destination)` method.

We can check the example code below to enquire how to copy page to a location :

```java
@Test
Public void shouldCopyPage() {
    siteadminPage.copyPage(“existing Page”, “/content/example/existingPath”);
}
```

#### Moving page

Moving functionality is provided by `SiteadminPage.movePage(String title, String destination)` method.

Example code regarding moving of page :

```java
@Test
public void shouldMovePage() {
    siteadminPage.movePage(“existing Page”, “/content/example/existingPath”);
}
```

Back to [[Sites management]]
