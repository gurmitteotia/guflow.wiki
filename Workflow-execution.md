You can start the execution of workflow using either of three approaches:
* Amazon SWF dashboard
* Amazon SWF REST API
* Guflow API

Guflow simplify the starting of workflow execution a bit. In Guflow domain class provides the method to start workflow execution. You can start a workflow execution like below:
```cs
var domain = // initialized
var request = StartWorkflowRequest.For<TranscodeWorkflow>("workflowid")
                  {Input = new {SessionId = 1};
await domain.StartWorkflowAsync(request);
```