You can host the workflows in Guflow using WorkflowsHost class. Following example shows how to host TranscodeWorkflow
```cs
var domain = //initialized domain
using(var host = domain.Host(new[]{new TranscodeWorkflow()})
{
   host.StartExecution();
   Console.WriteLine("Press a key to terminate the host");
   Console.ReadKey();
}
```
Hosting concept is very much specific to Guflow not to Amazon SWF. In Guflow when you host the workflow it goes in execution loop and it executes following steps:
* Poll for new decision tasks on Amazon SWF
* Execute the returned decisions tasks against correct workflow
* Send the workflow response back to Amazon SWF

In above example WorkflowHosts will poll for new decisions task on "DefaultTaskList" which is provided on WorkflowDescriptionAttribute, however you can specify the different task list to poll on by using other overload method:
```cs
var domain = //initialized domain
using(var host = domain.Host(new []{new TranscodeWorkflow()})
{
   host.StartExecution(new TaskQueue("some-queuename"));
   Console.WriteLine("Press a key to terminate the host");
   Console.ReadKey();
}
```
Please look at [error handling](Error-handling) section on handling the hosted related exceptions.

