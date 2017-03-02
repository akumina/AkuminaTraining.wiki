#Adding Custom Steps

##Akumina.Digispace.AddStepsAfter
In our code, we can add a custom step after a core step using the format below
```javascript
Akumina.Digispace.Loader.AddStepsAfter("<CoreStepName>", [{ name: "<NewStepName>", callback: <NewStepFunction> }]);
```
#####<CoreStepName>
Replace this with the name of the Core Step you are adding after, ie “Auto Clear Local Cache”. They are listed under the Core Steps section.
#####<NewStepName>
Replace this with the name of your new step
#####<NewStepFunction>
Replace this with the name of the function that executes your step code.
