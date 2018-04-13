# Configuring Bobcat

With release of 1.4.0 version, two ways of configuring the framework are available: the new one (YAML-based) and the legacy one (properties files based). Below you can find description of both modes.

## YAML-based configuration
> Introduced in 1.4.0

> This configuration will become the default one in Bobcat 2.0. For now, you need to enable it. To do that, you need to run your tests with following system property: `bobcat.config=yaml`. You can set it, e.g. in Maven by adding `-Dbobcat.config=yaml` in the command line.

### Configuration structure

This mode is based on a single YAML file, placed at the root of your resources folder, named `config.yaml`.
The configuration file has the following structure:

```yaml
default: # this part contains all your properties that are loaded by default
  properties:
    property1: value1
    property2: value2
    # ...
  contexts: [context1, context2] # this property tells Bobcat which contexts to activate and load by default
                                 # you can override this choice with bobcat.config.contexts system property
                                 # Warning! You always have to provide the whole list!
contexts:
  context1:
    property1: value1
    property3: value3
  context2:
    property4: value4
  context3:
    property1: yet-another-value
    property2: a-value
  # ...    
```

Contexts are basically groups of properties that can be activated together. What are the possible use cases? For example your browser-specific WebDrivers configurations - you can have one context for a remote Selenium Grid, second for a local ChromeDriver, while the next two contain a set of properties defining your development environments, e.g. integration and staging.

### Overrides

Properties from contexts can override your default ones (or default Bobcat values), in case of the following config:
```yaml
default:
  properties:
    property1: to-be-overriden
    contexts: [context1]
contexts:
  context1:
    propery1: override
```
`property1` will end up with value `override`.

## Legacy configuration

tbd

## How Bobcat resolves its configuration

tbd