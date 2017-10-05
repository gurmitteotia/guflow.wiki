To create a workflow in Guflow you need to:
* Create a class and derive it form Guflow.Workflow class
* Decorate the newly created with WorkflowDescription attribute and provide
* Provide the required "Version" property  

```cs
[WorkflowDescription("Version 1.0")]
public class TranscodeWorkflow : Workflow
{
}
```
By convention Guflow uses the class's name as workflow name while interacting with Amazon SWF. However you can override it providing a value in Name property of WorkflowDescription attribute. In above example Guflow will name above workflow as "TranscodeWorkflow" while interacting with Amazon SWF.

WorkflowDescription has many other properties which are required to be present when running a workflow instance. However Guflow (and also Amazon SWF) provides you the flexibility to supply them at different stage- either during registration or when you are about to start the workflow.

In above example we have defined an empty workflow, which is perfectly valid in Guflow and it will be finished as soon as it is executed.


