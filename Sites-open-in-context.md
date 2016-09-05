# Sites management

## Open sites in desired context

We can use SiteadminPage to open siteadmin in desired context.

Let’s say, we want to open siteadmin in context of */content/geometrixx-outdoors-mobile*.

Assuming, we have a SiteadminPage instance, all we need to do is :
 
```java
@Test
Public void shouldOpenSiteadminInDesiredContext() {
    siteadminPage.open(“/content/geometrixx-outdoors-mobile”);
}
```

Back to [[Sites management]]
