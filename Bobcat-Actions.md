# Bobcat Actions

Selenium references: https://github.com/SeleniumHQ/selenium/wiki/Advanced-User-Interactions

Selenium offers Advanced User Interactions API for describing actions a user can perform on a web page. This includes actions such as drag and drop or clicking multiple elements while holding down the Control key.
Out of the box usage is to create new Actions object:

```java
Actions actions = new Actions(driver);
actions.moveToElement(webElement).clickAndHold().perform();
```

Bobcat allows to inject Actions object, so there is no need to create it every time:

```java
@Inject 
private Actions actions;
 
//...
 
actions.moveToElement(webElement).clickAndHold().perform();
```