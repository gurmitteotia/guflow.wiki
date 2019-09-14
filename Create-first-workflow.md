To create a workflow in Guflow you need to:
* Create a class and derive it form Guflow.Workflow class
* Decorate the newly created class with WorkflowDescriptionAttribute
* Provide the required "Version" property  

Following example creates an empty workflow which will be completed as soon as it is started:

```cs
[WorkflowDescription("Version 1.0")]
public class TranscodeWorkflow : Workflow
{
}
```
By convention Guflow uses the class's name as the workflow name while interacting with Amazon SWF. In above example Guflow will name above workflow as "TranscodeWorkflow".  However you can give different name to the workflow as shown in the following example:

```cs
[WorkflowDescription("Version 1.0", Name= "VideoTranscodeWorkflow")]
public class TranscodeWorkflow : Workflow
{
}
```

WorkflowDescriptionAttribute has many other properties and except "Version" all other properties are optional. However all of them must be present when a workflow is started. You can provide workflow's properties either when you register the workflow or when you are starting the workflow.


