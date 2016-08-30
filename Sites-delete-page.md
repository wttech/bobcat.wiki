# Sites management

## Page deletion

#### Deleting single page
Page deletion functionality is provided by `SiteadminPage.deletePage(String title)` method.

Assuming that we have a existing page, we can delete it using example code below :

```
@Test
public void shouldDeletePage() {
    siteadminPage.deletePage(“existing Page”);
}
```

#### Deleting all pages in current context
Using `SiteadminPage` we can easily remove all sub-pages visible in the currently opened scope.
This functionality is provided by method `deleteSubPages()` .

Example code shows how to delete all pages visible in currently opened *Sites* scope

```
@Test
public void shouldDeleteAllPagesInTheScope() {
    siteadminPage.deleteSubPages();
}
```

Back to [[Sites management]]
