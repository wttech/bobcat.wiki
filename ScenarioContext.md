# Scenario context

`ScenarioContext` is a communication channel  between scenario steps.  It was implemented as a `HashMap` where one step is storing information for other steps. Example usage:

```java
//...
 
    @Inject
    private ScenarioContext scenarioContext;
 
//...
 
        scenarioContext.add("property", someProperty);
 
//...
 
        scenarioContext.getString("property")
```
`ScenarioContext` class has build-in helpers for getting String's and List's  or get method for other types, where Object type must me provided.
