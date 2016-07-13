# AEM Component in authoring
## Introduction
In Bobcat we can create a PageObject which represents component that can be added from AEM Sidekick and that can be used in AemParsys
## Sample class
This is fragment of ImageComponent.class - it represents Image from Geometrix 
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


