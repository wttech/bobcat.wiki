# Siteadmin

## Introduction
Bobcat provides classes that allows to perform actions on AEM Classic Site Admin Page. 

## Description

![Site Admin Description](./assets/siteadmin-description.png)

 Main elements:

  * SiteAdminPage is the main element and represents Site Admin Page. It  can be injected into test or test steps. This class contains method and more detailed objects for site adminstration
  * SideAdminGrid (marked by blue color) - fragment of page with action bar and list of pages existing on selected level
  * SiteAdminActionBar (marked by red color) - included in SideAdminGrid - actions available from action bar
  * SiteAdminGridRow (marked by black color) - included in SideAdminGrid - single row
  
 For use with AEM 6.1 SP1 we have to use `SiteadminPage.java` from package `com.cognifide.qa.bb.aem.touch.siteadmin.aem61`.
 For use with AEM 6.2 we have to use `SiteadminPage.java` from package `com.cognifide.qa.bb.aem.touch.siteadmin.aem62`.
  
## Usage Examples
For all available methods please look into javadoc

##### Opening Site Admin Page in selected level
```java
siteAdminPage.open("/content/geometrixx-media/en/entertainment");
```

##### Creating new page
```java
siteAdminPage.createNewPage("Page Name", "Page Template Name");
```

##### Deleting page
```java
siteAdminPage.deletePage("Page Name");
```

##### Deleting whole site
```java
siteAdminPage.clickDeleteAndConfirm("Site Title");
siteAdminPage.waitForConfirmationWindow();
siteAdminPage.clickYesOnConfirmationWindow();
```

##### Select page in grid
```java
siteAdminPage.getGrid().selectPageByTitle("Page Title");
```

##### Creating a new site
```java
List<String> languages = Arrays.asList("English (United Kingdom)", "Japanese");
List<String> chapters = Arrays.asList("Products (products)", "Support (support)");
List<String> rollOutConfigs = Arrays.asList("Push on modify", "Promote Launch");
CreateSiteWindow createSiteWindow = page.openCreateSiteWindow();
createSiteWindow.selectBlueprint("Site Title", "", "Geometrixx Site");
createSiteWindow.next();
createSiteWindow.selectLanguages(languages);
createSiteWindow.next();
createSiteWindow.selectChapters(chapters);
createSiteWindow.next();
createSiteWindow.fillLiveCopy("Administrator", false, rollOutConfigs);
createSiteWindow.next();
createSiteWindow.createSite();
page.getGrid().waitForLoaderNotPresent();
```

There is working example of activating and deactivating page:
[[Site Admin Test Example|Activate and Deactivate Page in AEM]]
