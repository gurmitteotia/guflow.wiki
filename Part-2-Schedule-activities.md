In [part-1](Part-1-Create-empty-workflow) we created an empty transcoding workflow. In this part of tutorial we will enhance the transcoding workflow to schedule the activities. For this tutorial we will write the activities in Guflow but you can write them in any other framework too.

Now let us give a meaning to transcode workflow by scheduling the activities-
```cs
[WorkflowDescription("1.0", DefaultChildPolicy = ChildPolicy.Terminate,
DefaultExecutionStartToCloseTimeoutInSeconds =10000, DefaultTaskListName = "tasklist",
DefaultTaskStartToCloseTimeoutInSeconds = 20)]
public class TranscodeWorkflow : Workflow
{
  public TranscodeWorkflow()
  {
    ScheduleActivity<DownloadActivity>();

    ScheduleActivity<TranscodeActivity>().AfterActivity<DownloadActivity>()
        .WithInput(a => new {InputFile = ParentResult(a).DownloadedFile, Format = "MP4"});

    ScheduleActivity<UploadToS3Activity>().AfterActivity<TranscodeActivity>()
        .WithInput(a => new { InputFile = ParentResult(a).Result().TranscodedFile });

    ScheduleActivity<SendConfirmationActivity>().AfterActivity<UploadToS3Activity>();
  }
  private static dynamic ParentResult(IActivityItem a) => a.ParentActivity().Result();
}
```

Things to note in above example-

* Activties are scheduled using ScheduleActivity api. 
* Workflow input is read from Input property of workflow. Workflow.Input returns a dynamic object and allow you to access JSON format data with ease.

In above example

1. "DownloadActivity" is the startup activity, which will be scheduled when workflow is started and it is passed "SessionId" ( which is being read from workflow input) as download folder.
2. "TranscodeActivity" is scheduled after "DownloadActivity" is completed and is passed in input the path of  downloaded file and the transcoding format.
3. "UploadToS3Activity" is scheduled after "TranscodeActivity" and path of transcoded file is passed as input.
4.  Workflow is completed after "UploadToS3Activity" is completed.

**Note**- In above execution is quite serial but Guflows allows you to schedule the activities (or other items) in parallel[Execution-branches]. In above example we're scheduling the activities written in Guflow but you can schedule the activities written in other frameworks.

In the activity implementation, in following section, we will leave out implementation details for the sake of simplicity:
```cs
[ActivityDescription("1.0")]
public class DownloadActivity : Activity
{
 //Activity method can be async
 [ActivityMethod]
 public async Task<Response> Execute(Input input)
 {
  //write code to download it from downloadFolder
  var downloadedPath = ....assigned downloaded path.
  return new Response(){ DownloadedPath = "local downloaded path"};
 }
 private class Response
 {
   public string DownloadedFile;
 }
 private class Input
 {
   public string DownloadFolder;
 }
}
```

Minimum requirement in Guflow to create an activity is to 
* Derive a class from Activity class 
* Decorate it with ActivityDescriptionAttribute. 
* And implement a method with [ActivityMethod](Activity-method) attribute

In ActivityDescriptionAttribute, "Version" is the only required property. By default activity's name is derived from class name but you can override by setting the Name property of ActivityDescriptionAttribute. Other properties of ActivityDescriptionAttribute are optional while registering the activity but are required while scheduling the activity. Either you provide these activity attributes at registration time or at scheduling time. For this tutorial, we will provide these attributes at registration time.

Let us now define DownloadActivity activity with all attributes-
```cs
[ActivityDescription("1.0", DefaultHeartbeatTimeoutInSeconds = 100, DefaultScheduleToCloseTimeoutInSeconds = 50,
  DefaultScheduleToStartTimeoutInSeconds = 20, DefaultStartToCloseTimeoutInSeconds = 80,
  DefaultTaskListName = "sometask", DefaultTaskPriority = 10)]
public class DownloadActivity : Activity
{
 [ActivityMethod]
 public async Task<Response> Execute(Input input)
 {
  //write code to download it from downloadFolder
  Console.WriteLine("Downloading from from S3 bucket {0}",downloadFolder);
  await Task.Delay(10);
  return new Response(){ DownloadedPath = "local downloaded path"};
 }
 private class Response
 {
   public string DownloadedFile;
 }
 private class Input
 {
   public string DownloadFolder;
 }
}
```
Lets us define our remaining activities-
```cs
[ActivityDescription("1.0", DefaultHeartbeatTimeoutInSeconds = 100, DefaultScheduleToCloseTimeoutInSeconds = 50,
    DefaultScheduleToStartTimeoutInSeconds = 20, DefaultStartToCloseTimeoutInSeconds = 80,
    DefaultTaskListName = "sometask", DefaultTaskPriority = 10)]
public class TranscodeActivity : Activity
{
  [ActivityMethod]
  public Response Execute(Input input)
  {
      //simulate upload to s3
      await Task.Delay(10);
      return new Response{TranscodedFile ="some file"};
  }
  public class Input
  {
      public string FilePath;
  }
  public class Response
  {
    public string TranscodedFile;
  }
}

[ActivityDescription("1.0", DefaultHeartbeatTimeoutInSeconds = 100, DefaultScheduleToCloseTimeoutInSeconds = 50,
    DefaultScheduleToStartTimeoutInSeconds = 20, DefaultStartToCloseTimeoutInSeconds = 80,
    DefaultTaskListName = "sometask", DefaultTaskPriority = 10)]
public class UploadToS3Activity : Activity
{
  [ActivityMethod]
  public async Task<string> Execute(Input input)
  {
      //simulate upload to s3
      await Task.Delay(10);
      return "done";
  }
  public class Input
  {
      public string FilePath;
  }
}

[ActivityDescription("1.0", DefaultHeartbeatTimeoutInSeconds = 100, DefaultScheduleToCloseTimeoutInSeconds = 50,
    DefaultScheduleToStartTimeoutInSeconds = 20, DefaultStartToCloseTimeoutInSeconds = 80,
    DefaultTaskListName = "sometask", DefaultTaskPriority = 10)]
public class SendConfirmationActivity : Activity
{
  [ActivityMethod]
  public async Task<string> Execute(string input)
  {
      //simulate send email
      await Task.Delay(10);
      return "done";
  }
}


```
Let us host above workflow and activities-
```cs
var domain = new Domain("learning", RegionEndpoint.EUWest2);
await domain.RegisterAsync(10);
var activities = new[]
{
    typeof(DownloadActivity), typeof(TranscodeActivity), typeof(UploadToS3Activity),
    typeof(SendConfirmationActivity)
};
foreach (var a in activities)
    await domain.RegisterActivityAsync(a);

await domain.RegisterWorkflowAsync<TranscodeWorkflow>();

using (var workflowHost = domain.Host(new[] { new TranscodeWorkflow() }))
using (var activityHost = domain.Host(activities))
{
    workflowHost.StartExecution();
    activityHost.StartExecution(new TaskList("dtasklist"));
    Console.WriteLine("Press any key to terminate");
    Console.ReadKey();
}          
```

In above example Guflow expect activities to have default constructor but it allows you to take control of activity instance creation in case you have parameterized constructor as shown in following example:
```cs
    using (var activityHost = domain.Host(activities, t=>_yourServiceLocator.CreateInstance(t))
    {
       activityHost.StartExecution(new TaskList("somequeue"));
       Console.WriteLine("Press any key to terminate");
       Console.ReadKey();
    }
```

Above setup will work fine if you have only one worker machine to execute all the activities but in reality you may have multiple worker machines to execute the activities. In such scenario above setup will fail. e.g. if DownloadActivity is executed on machine A, then TranscodeActivity and UploadToS3Activity should be executed on same machine A but that may not happen in above setup. [Next section](Part-3-Task-routing) takes care of this situation.
