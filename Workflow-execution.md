You can start the execution of workflow using Guflow API as shown in following example:

```cs
var domain = new Domain();
var request = StartWorkflowRequest.For<TranscodeWorkflow>("workflowid")
                  {Input = new {SessionId = 1};
await domain.StartWorkflowAsync(request);
```