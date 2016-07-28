# Component descriptions

Each component with Touch UI configuration available has to have it's description in order to properly configure it using `DialogConfigurer`. Component description is a YAML configuration file with three possible properties (bold means mandatory):

* **datapath**
* **clazz**
* variants

Datapath is a HTML data-attribute of a component truncated after `/jcr:content`. You can omit underscore and id after it as it the component description mechanism only first characters. The `clazz` property indicated fully qualified class name (with package) to the Page Object responsible for that particular component. Variants is a property that can hold multiple component variant with their css classes.

## Example

Let's take a look at the example of Text component description:

```yaml
Text:
    datapath: /text
    clazz: com.cognifide.bdd.demo.po.touchui.TextComponent
    variants:
      Hide on Mobile View,Hide on Tablet View: hidden-xs,hidden-sm
```
