You can host the activities in Guflow using ActivitiesHosts class. Following example shows how to host OrderActivity
```cs
//following code expect secret key and access code in application config file.
var domain = new Domain("domainName", RegionEndPoint.EUWEST1);
using(var host = domain.Host(new []{typeof(OrderActivity)})
{
   host.StartExecution();
   Console.WriteLine("Press a key to terminate the host");
}
```
In above example we're hosting one activity but you can host multiple activities and it expect qrdr3
Similar to workflow, hosting concept is very much specific to Guflow not to Amazon SWF. In Guflow when you host the activity it goes in execution loop and it executes following steps:
* Poll for new decision task on Amazon SWF
* Execute the returned decisions tasks against correct workflow
* Send the workflow response back to Amazon SWF

In above example WorkflowHosts will poll for new decisions task on "DefaultTaskList" which is provided on WorkflowDescriptionAttribute, however you can specify the different task list to poll on by using other overload method:
```cs
host.StartExecution(new TaskQueue("DifferentQueue"))
```
Please look at [Exception handling](exceptionhandling) section on handling the exception

