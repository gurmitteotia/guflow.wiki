To create a workflow in Guflow you need to:
* Create a class and derive it form Guflow.Workflow class
* Decorate the newly created class with WorkflowDescriptionAttribute
* Provide the required "Version" property  

```cs
[WorkflowDescription("Version 1.0")]
public class TranscodeWorkflow : Workflow
{
}
```
By convention Guflow uses the class's name as workflow name while interacting with Amazon SWF. However you can override it providing a value in WorkflowDescriptionAttribute.Name property. In above example Guflow will name above workflow as "TranscodeWorkflow" while interacting with Amazon SWF.

WorkflowDescriptionAttribute has many other properties which are used by Guflow when registering/or running the workflow. Except WorkflowDescriptionAttribute.Version property, all other properties are optional. However all of them must be present when a workflow is started. You must provide all the properties either when you register the workflow or when you are starting the workflow.

In above example we have defined an empty workflow, which is perfectly valid and it will be finished as soon as it is executed.


