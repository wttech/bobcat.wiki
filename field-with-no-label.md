# Fields with no label

When providing configuration in BDD approach for complex types like multifields it sometimes happen that field has no label. Here is an example of handling such situation:
![Multifield](./assets/multifield.png)

Here's how to access the first textfield : 

| Type  | Label   | Explanation   |
|-------|---------|---------------|
| multifield#0#text field  | Items#no label | If there is no label for field, label value is replaced by "no label" caption| 

Example with label:

![Multifield](./assets/multifield1.png)

BDD configuration data table:  

| Type  | Label   | Explanation   |
|-------|---------|---------------|
| multifield#0#text field  | Images list#Image path | |  

For more information about providing component configuration please refer to [Storing component configurations tutorial](Storing-component-configurations)
