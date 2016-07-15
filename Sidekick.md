# Sidekick

## Introduction
Bobcat provides classes that allows to perform actions on AEM Classic Sidekick. 

## Description
![Sidekick Description](./assets/sidekick-description.png)

 Main elements:

 * AemSidekick - page object that represents whole sidekick
 * SidekickActions - helper class for performing operations (included in AemSideKick)
 * SidekickTab - enum for tabs on sidekick (marked by red color)
 * ModeIcon - enum for choosing different sidekick modes (marked by blue color)
 * PageOperation - enum for choosing different page operations (marked by black color)
 * SidekickSection - enum for opening different sections if they are available on tab (marked by green color)
 
## Usage Examples
For all available methods please look into javadoc

###### Opening component group on "Components" tab
```java
sidekick.clickComponentGroupToggle("General");
```

###### Checking if component is present group on "Components" tab
```java
sidekick.isComponentGroupPresent("General");
```

