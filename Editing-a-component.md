# Editing a component
Since we have our component inserted into parsys, we can edit it. In order to do that we need to open a dialog window first. Now, let's edit this component by providing our custom value for Header Text property in the dialog window. We need to obtain `AemDialog` of this component at first.

```java
AemDialog dialog = sectionHeaderComponent.getDialog();
dialog.open();
```
Now we need to access the `Header Text` dialog field and edit it. We can use a `SectionHeaderComponent#getHeaderText()` method. How does it work? In the Section Header Component class, there is a following field defined:
```java
@DialogField(label = "Header Text")
private AemTextField headerText;
```

The `@DialogField` annotation searches for the dialog field with provided label. Please note that dialog window has to be opened when using it.
![Section Header component in the sidekick](./assets/dialog.png)
The next two lines are responsible for providing a test value and saving it:
```java
title.setValue(TEST_VALUE);
dialog.ok();
```
When we click OK button on the dialog window, the page is being reloaded. We need to wait until it fully reloads and get our component once again:

```java
//wait until page reloads after modifying the component
assertTrue(summerBlockbusterHitsPage.isDisplayed());
sectionHeaderComponent = parsys.getFirstComponentOfType(SectionHeaderComponent.class);
```
The last thing in this test case is an assertion - we are comparing the component's displayed value with our expected value. The `SectionHeaderComponent` has the following field defined

```java
@FindBy(xpath = "./*/span")
private WebElement sectionText;
...

public String getText() {
	return sectionText.getText();
}
```

It holds the value of span element contained by this component. This is the element where our header text value is present
![Section Header component in the sidekick](./assets/span.png)
So this simple line in our test method is checking whether our component shows what we expect:
```java
assertThat(sectionHeaderComponent.getText(), is(TEST_VALUE));
```

This is the final test case implementation:
```java
    @Test
    public void testAddingAndEditingSectionHeader() {
        SectionHeaderComponent sectionHeaderComponent = parsys.insertComponent(SectionHeaderComponent.class);
        AemDialog dialog = sectionHeaderComponent.getDialog();
        dialog.open();
        AemTextField title = sectionHeaderComponent.getHeaderText();
        title.setValue(TEST_VALUE);
        dialog.ok();

        //wait until page reloads after modifying the component
        assertTrue(summerBlockbusterHitsPage.isDisplayed());
        sectionHeaderComponent = parsys.getFirstComponentOfType(SectionHeaderComponent.class);

        assertThat(sectionHeaderComponent.getText(), is(TEST_VALUE));
    }

```

This is a part of AEM Authoring tutorial, please refer to other tutorial steps:

* [[Finding a parsys|Finding-a-parsys]]
* [[Adding a component|Adding-a-component-into-parsys]]
+ Editing a component
* [[Summary|Summary]]