For simple APIs

### Workflow:
To deal with hosting related exception Guflow supports Retry, Unhandled and Continue (RUC) model. To better understand RUC model let us understand how the hosted workflows are executed. HostedWorkflows, when execution is started, goes is in a loop and executes the steps as shown in following example:

```cs
while(NotStopped)
{
 // Step:1
 var decisionTask = Poll for decision task 

 // Step: 2
 var decisions = Execute new events against a workflow

 //Step: 3
 Send decisions to Amazon SWF
}
```
Exception can occur at either of above three steps and you get the opportunity to handle them on all of them. HostedWorkflows provides API, as shown in following example, to handle the exception for all of above steps:

```cs
using(var host = domain.Host(new []{new OrderWorkflow()))
{
  //Use following API you will register the error handler for polling error
  host.OnPollingError(HandlePollingError);

  //Use following API you can register the error handler for execution error. It also acts a fallback handler, which 
  //means any unhandled polling or response error is also forwarded to this handler.
  host.OnError(HandleGenericError);

  //Use following API you can register the error handler for response error
  host.OnResponseError(HandleResponseError);
  
  host.StartExecution();
  Console.WriteLine("Press any key to terminate");
  Console.ReadKey();
}

private ErrorAction HandlePollingError(Error e)
{
  //You can return either of following status depending on error
  return ErrorAction.Continue; //ErrorAction.Retry // ErrorAction.Unhandled;
}

private ErrorAction HandleGenericError(Error e)
{
  //You can return either of following status depending on error
  return ErrorAction.Continue; //ErrorAction.Retry // ErrorAction.Unhandled;
}

private ErrorAction HandleResponseError(Error e)
{
  //You can return either of following status depending on error
  return ErrorAction.Continue; //ErrorAction.Retry // ErrorAction.Unhandled;
}
```
Now let us look at how different ErrorActions impact the execution at step 1 (polling step):

**ErrorAction.Continue**: It will pretty much act like a continue statement in a loop. It will skip the execution of remaining part and start the execution from the starting of loop.

**ErrorAction.Retry**: It will re-execute the same step.

**ErrorAction.Unhandled**: It will forward the error to generic error handler, registered using OnError API.
If exception remains unhandled then HostedWorkflows become faulted and it no more polls for new history events on Amazon SWF.

Step 3 (Response step) also behave similar to step 1 (polling step). However in case of step 2 any step unhandled exception cause HostedWorflows to become faulted.


Some of the reasons that can cause exceptions at step 1/step 3 are:
  * Network interruption,
  * Workflow is abruptly terminated or timed out.

Exceptions in step 2 are raised when executing the workflow. Ideally you should handle any workflow related exception in your workflow class, if needed. However you have a choice to handle even workflow exception using RUC model.

### Activity:


