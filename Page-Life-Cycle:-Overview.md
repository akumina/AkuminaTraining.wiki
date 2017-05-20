## Applies to
Akumina Foundation 3.3.0.0 and later

## Overview
The **Page Life Cycle** is a series of steps that are executed when a user navigates to a page. Steps call a function that can do anything from getting data, populating markup, provide “Loading…” feedback to the user, and updating the User and Configuration Contexts. Step functions have the following structure:
```javascript
function MyCustomStep() {
    //perform step functionality

    //the framework will not go to the next step until you fire this event, so you can get data from an endpoint if needed
    Akumina.Digispace.AppPart.Eventing.Publish('/loader/onexecuted/');

}
```
### Context Objects
Steps within the page life cycle can retrieve and update information within the [Akumina.Digispace.ConfigurationContext](https://github.com/akumina/AkuminaTraining/wiki/Framework:-ConfigurationContext) and [Akumina.Digispace.UserContext](https://github.com/akumina/AkuminaTraining/wiki/Framework:-UserContext) objects.

## References
To learn how to customize the Page Life Cycle using the Akumina Framework see the following articles:
* [Core Steps](https://github.com/akumina/AkuminaTraining/wiki/Page-Life-Cycle:-Core-Steps)
* [Akumina Foundation Site Steps](https://github.com/akumina/AkuminaTraining/wiki/Page-Life-Cycle:-Akumina-Foundation-Shipped-Site-Steps)
* [Execution Steps](https://github.com/akumina/AkuminaTraining/wiki/Page-Life-Cycle-framework:-execution-steps)
* [Adding Custom Steps](https://github.com/akumina/AkuminaTraining/wiki/Page-Life-Cycle:-Adding-Custom-Steps)
* [Hello World Step](https://github.com/akumina/AkuminaTraining/wiki/Page-Life-Cycle:-Hello-World-Step)
* [Accessing a List within the Page Life Cycle](https://github.com/akumina/AkuminaTraining/wiki/Page-Life-Cycle:-Accessing-a-List)
* [Accessing a Context within the Page Life Cycle](https://github.com/akumina/AkuminaTraining/wiki/Page-Life-Cycle:-Accessing-UserContext)
* [Appending Additional Markup during the Page Life Cycle](https://github.com/akumina/AkuminaTraining/wiki/Page-Life-Cycle:-Adding-Custom-Steps)