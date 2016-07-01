# Page Object and Page Factory
## Introduction
Selenium references: 
https://github.com/SeleniumHQ/selenium/wiki/PageFactory
https://github.com/SeleniumHQ/selenium/wiki/PageObjects

PageObject is a central concept of the Bobcat. It's a term derived from Selenium framework and it means a class that encapsulates page HTML and exposes page features:

Page object class example:

```java
public class LoginPage {
    @Inject
    private WebDriver webDriver;
 
    public void login(String username, String password) {
        webDriver.findElement(By.id("username")).sendKeys(username);
        webDriver.findElement(By.id("password")).sendKeys(password);
        webDriver.findElement(By.cssSelector("button[type=submit]")).click();
    }
}
```

Page HTML details are hidden in the login() method, so user doesn't have to know all <input> fields identifiers, etc.

## @FindBy annotations
Writing webDriver.findElement(...) is not very efficient. Luckily, Selenium provides the PageFactory util class that allows us to use @FindBy annotations. You don't have to call the PageFactory manually. If you annotate the class with @PageObject, Bobcat will do it for you:

```java
@PageObject // we need this so Bobcat takes care of @FindBy fields
public class LoginPage {
 
    @FindBy(id = "username")
    private WebElement usernameField;
 
    @FindBy(id = "password")
    private WebElement passwordField;
 
    @FindBy(css = "button[type=submit]")
    private WebElement submitButton;
 
    public void login(String username, String password) {
        usernameField.sendKeys(username);
        passwordField.sendKeys(password);
        submitButton.click();
    }
}
```

## Nested page objects
Sometimes it may happen that HTML structure is too complicated to be represented by one class and it makes sense to split it into multiple classes. Consider a following page:
![page object image](assets/pageobject.png)

We'll split its markup in two parts: the outer HTML will be represented as LoginPage and the inner as LoginBox. Bobcat allows to nest one page object into another:

```java

@PageObject
public class LoginPage {
     
    @FindBy(css = "div#login-box")
    private LoginBox loginBox;
 
}
 
@PageObject
public class LoginBox {
  
    @FindBy(id = "username")
    private WebElement usernameField;
  
    @FindBy(id = "password")
    private WebElement passwordField;
  
    @FindBy(css = "button[type=submit]")
    private WebElement submitButton;
}
```

In this case we use FindBy annotation in the LoginPage to inject another page object: LoginBox. The FindBy annotations in the LoginBox looks for WebElements inside the div#login-box rather than in the whole page. The div#login-box can be called the LoginBox scope.

## @CurrentScope annotation
We can access the scope itself, using @CurrentScope annotation:

```java
@PageObject
public class LoginBox {
 
    @Inject
    @CurrentScope
    private WebElement currentScope; // it will be the div#login-box
 
//...
```

## @Global annotation
Usually page object shouldn't go out its scope, but sometime it's inevitable. If you want to find a WebElement on a whole page (rather than current scope defined by parent page objects), use @Global annotation:

```java
@PageObject
public class LoginBox {
  
    @Global
    @FindBy(tagName = "head")
    private WebElement pageBody;
  
//...
```

