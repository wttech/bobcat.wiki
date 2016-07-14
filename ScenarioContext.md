# Scenario context

In some cases you may want to share some state between scenario steps but only in a particular scenario context. This is when `ScenarioContext` comes with help. `ScenarioContext` is a communication channel  between scenario steps.  It was implemented as a `HashMap` where one step is storing information for other steps. Let's consider that we have scenario steps implementation in two different classes. If we wanted to share some information between two classes we can just inject `ScenarioContext` in both classes:

```java
@ScenarioScoped
public class AuthorPageSteps {

@Inject
private ScenarioContext scenarioContext;
//...
  @When("^I build a \"([^\"]*)\" configuration with ComponentConfigBuilder$")
  public void iBuildAConfigurationWithComponentConfigBuilder(String configName) {
    List<ConfigurationEntry> config = new ComponentConfigBuilder()
        .setTab("Tab1")
        .add("text field", "Text Field", "textfield")
        .add("path field", "Path Field", "Node1/Node2/Node3")
        .build();

    scenarioContext.add(configName, config);
  }
//...
}
```
```java
@ScenarioScoped
public class AuthorPageStepsSidekick {

@Inject
private ScenarioContext scenarioContext;
//...
  @When("^I use the \"([^\"]*)\" configuration from JSON$")
  public void iUseTheConfigurationFromJSON(String configName) {
    ComponentConfig config = new JsonToComponentConfig().readConfig(configName);
    scenarioContext.add(configName, config.getConfig());
  }
//...
}
```
As you can see `ScenarioContext` class has build-in helpers for getting String's and List's and other types. If you want to learn more about `ComponentConfigBuilder` and different ways if storing component configurations please refer to [Storing component configurations](../Storing-component-configurations) tutorial.
