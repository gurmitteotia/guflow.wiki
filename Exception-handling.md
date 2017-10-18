For simple vanilla APIs you will handle the exception using .NET try catch sytanx. However to deal with hosting related exception, Guflow supports Retry, Unhandled and Continue (RUC) model. To better understand RUC model, let us relook at how Guflow executes the hosted workflow. Guflow while executing the workflow goes in a loop and executes following steps:

```cs
while(NotStopped)
{
 // Step:1
 var decisionTask = Poll for decision task 

 // Step: 2
 var decisions = Execute decision task against workflow

 //Step: 3
 Send decisions to Amazon SWF
}
```

Exception can occur at either of above three steps and Guflow gives you complete control on how to handle the exception at each step. Some of the reasons that can cause exceptions at step 1 are:
  * Guflow is failed to communicate with Amazon SWF because of network interruption.
  * Workflow is abruptly terminated when fetching its history events.
For simplicity let us assume that in first case you want to retry and in second case you want to carry on and in any other case you probably to let to remain unhandled. To handle polling related exception you can register the handler with WorkflowsHost as shown below:
```cs
using(var host = domain.Host(new []{new OrderWorkflow()))
{
  host.OnPollingError(HandleError);
  host.StartExecution();
  .....
}
private ErrorAction HandleError(Error e)
{
  if( e is a network error)
     return ErrorAction.Retry;
  if ( e is a Workflow not found error)
    return ErrorAction.Continue;

  return ErrorAction.Unhandled;
}

Similarly exceptions can be raised in step 3 while sending the decisions to Amazon SWF. Similar to polling exception you can handle the response error as show below:
```cs
using(var host = domain.Host(new []{new OrderWorkflow()))
{
  host.OnResponseError(HandleError);
  host.StartExecution();
  .....
}
```
Exceptions in step 2 are raised when executing the workflow. Ideally you should handle any workflow related exception in your workflow class, if needed. However you have a choice to handle even workflow exception using RUC model. To handle workflow execution related error you will register the handler with generic "OnError" method as shown below:
```cs
using(var host = domain.Host(new []{new OrderWorkflow()))
{
  host.OnError(HandleError);
  host.StartExecution();
  .....
}
```
You should be bit careful while handling error using "OnError" API.

