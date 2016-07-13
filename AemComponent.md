# AEM Component in authoring
## Introduction
In Bobcat we can create a PageObject which represents component that can be added from AEM Sidekick and that can be used in AemParsys
## Sample class
This is fragment of ImageComponent.class - it represents Image from Geometrix 

![Image in Sidekick](./assets/image-sidekick.png)
```java
(...)
@PageObject
@AemComponent(cssClassName = "image", group = "General", name = "Image")
public class ImageComponent {

  @Inject
  private AemDialog dialog;

  @DialogField(css = ".cq-smartfile-_46_47file")
  private AemImage image;
(...)  
}
```

## @AemComponent
```java
@AemComponent(cssClassName = "image", group = "General", name = "Image")
```
This annotation allows to mark which component is represented by this class. Thanks to it it can be used by AemParsys
 * cssClassName - css class which this component has when put in parsys
 * group - component group 
 * name - name of component
 
##AemDialog
```java
@Inject
private AemDialog dialog;
```
This field gives access to component dialog

##DialogField
```java
@DialogField(css = ".cq-smartfile-_46_47file")
private AemImage image;
```

This gives access to field in dialog

![Dialog and dialog field](./assets/image-dialog.png)
