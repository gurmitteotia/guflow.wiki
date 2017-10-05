For Guflow to execute a workflow it needs to be registered with Amazon SWF. There are two ways you can register a workflow in Amazon SWF-
* Login to Amazon Console and register it from SWF dashboard
* Let Guflow register the workflow

Advantage of using the Guflow approach is that it only register it if it is already not registered and it can prove helpful when you use different Amazon SWF configuration in different stages of your build pipeline.

Before we discuss registration let us discuss another important class in Guflow- Domain. Guflow.Domain class represents the domain in Amazon SWF. Domains in Amazon SWF are the areas under which your register all your workflows and activities. It is completely up to you on what basis you create these domains. e.g. one of the possibility is to create the domain based on environments- testing, qa or production.

Again there are two choices to create the domain in SWF:
* Create from Amazon SWF dashboard
* Or create from Guflow API


Domain class acts as entry point when you interact with Amazon SWF from Guflow. It provide methods to register workflow and activities and also domain itself.
```cs
var domain = new Domain("prod",RegionEndpoint.EUWest1)
//register the domain
await domain.RegisterAsync(retentionPeriodInDays:10, description: "Production domain")
```
Guflow relies on "AWSSDK.SimpleWorkflow" library to communicate with Amazon SWF. In above example we have not provided access key and secret key so "Guflow" will expect that you provide the these values in your App.Config file:
```xml
<configuration>
   <appSettings>
    <add key="AWSAccessKey" value="Put your value here"/>
    <add key="AWSSecretKey" value="Add secret key here"/>
  </appSettings>
</configuration>
```

However you have the choice to provide credentials in your code directly by using different constructor for Domain class
```cs
var domain = new Domain("prod", new AmazonSimpleWorkflowClient(/*pass credential here*/)
```

When registering the workflow with SWF, you have the option to provide additional workflow properties such as: "Name", "Description", "DefaultTaskListName" etc. These properties are must when you're running the workflow however you can supply them at registration time or when you are about to start the workflow. In Guflow you can provide workflow properties using WorkflowDescriptionAttribute. e.g in following code we have supplied some additional the properties for TranscodeWorkflow:

```cs
[WorkflowDescription("1.0", Name="TranscodeWorkflow", Description="Will transcode videos",
DefaultTaskListName="FastList", DefaultChildPolicy=ChildPolicy.Abandon)]
public class TranscodeWorkflow : Workflow
{
}
```
  
To register the workflow with Amazon SWF, Domain class provides various overloaded methods. One of the following overloaded method will register the workflow with SWF by populating the properties from WorkflowDescription attribute:
```cs
await domain.RegisterWorkflowAsync<TranscodeWorkflow>();
```