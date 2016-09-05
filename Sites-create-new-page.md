# Sites management

## Create page using Sites management

We can create new page using SiteadminAction API using method createNewPage.
Method exists in two versions : with and without page name argument.
 
To create a page on certain path, we need a SiteadminPage instance, and run code below :
```java
private void createPage() {
    String destinationPath = “/content/geometrixx-outdoors-mobile”;
    siteadminPage.open(destinationPath).createNewPage(“pageTitle”, “pageName”, "Template Name");
    
    //We can open siteAdmin on the destination Path if we want further operations on our page.
    siteadminPage.open(destinationPath);
  }
```

Back to [[Sites management]]
