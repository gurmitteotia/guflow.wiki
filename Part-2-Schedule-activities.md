In part-1 we created an empty transcoding workflow. In this part of tutorial we will enhance the transcoding workflow to schedule the activities. For this tutorial we will write the activities in Guflow but you can write them in any other framework too.

Now let us give a meaning to transcode workflow by scheduling the activities-
```cs
[WorkflowDescription("1.0")
public class TranscodeWorkflow : Workflow
{
 public TranscodeWorkflow()
 {
   ScheduleActivity<Downloadactivity>().WithInput(a=>new {DownloadFolder=Input.SessionId});
 
   ScheduleActivity<Transcodeactivity>().After<Downloadactivity>()
      .WithInput(a=>new {InputFile= a.Parent().Result().DownloadedFile, Format ="mp4"});
  
   ScheduleActivity<Uploadactivity>().After<Transcodeactivity>()
      .WithInput(a=> new {InputFile= a.Parent().Result.TranscodedFile });
 }
}
```

Things to note in above example-

* Activties are scheduled using ScheduleActivity api. 
* Workflow input is read from Input property of workflow, which is a dynamic object and allow you to access JSON format data with ease.

In above example

1. "DownloadActivity" is the startup activity, which will be scheduled when workflow is started and it is passed "SessionId" ( which is being read from workflow input) as download folder.
2. "TranscodeActivity" is scheduled after "DownloadActivity" is completed and is passed in input the path of  downloaded file and the transcoding format.
3. "UploadActivity" is scheduled after "TranscodeActivity" and path of transcoded file is passed as input.
4.  Workflow is completed after "UploadActivity" is completed.

Note- In above execution is quite serial but Guflows allows you to schedule the activities (or other items) in parallel. In above example we're scheduling the activities written in Guflow but you can schedule the activities written in other frameworks as well. In part 2 of this tutorial we will enhance our workflow for error handling-


Let us write the activities. For the sake of simplicity we will leave out implementation details of activities.
Here is the DownloadActivity
```cs
[ActivityDescription("1.0")]
public class DownloadActivity : Activity
{
 [ActivityMethod]
 public ActivityResult Execute(string downloadFolder)
 {
  //write code to download it from downloadFolder
  var downloadedPath = ....assigned downloaded path.
  return Completed(downloadedPath)
 }
}
```

Minimum requirement in Guflow to create an activity is to 
* Derive a class from Activity class 
* Decorate it with ActivityDescription attribute. 
* And implement a method with ActivityMethod attribute

In ActivityDescription, "Version" property is only required property. By default activity's name is derived from class name but you can override by setting the Name property of ActivityDescription. Other properties of ActivityDescription are optional while registering the activity but are required while scheduling the activity. Either you provide these activity attributes at registration time or at scheduling time. For this tutorial, we will provide these attributes at registration time.

Let us now define DownloadActivity activity with all attributes-
```cs
[ActivityDescription("1.0",DefaultTaskList ="list", TimeoutInSeconds = 20)]
public class DownloadActivity : Activity
{
 [ActivityMethod]
 public ActivityResult Execute(string downloadFolder)
 {
  //write code to download it from downloadFolder
  Console.WriteLine("Downloading from from S3 bucket {0}",downloadFolder);
  return Completed("downloaded\path.mov")
 }
}
```
Lets us define our remaining activities-
```cs
[ActivityDescription("1.0",DefaultTaskList ="list", TimeoutInSeconds = 20)]
public class TranscodeActivity : Activity
{
 [ActivityMethod]
 public ActivityResult Execute(string inputFile, string format)
 {
  Console.WriteLine("Transcoding the input file {0} to format {1}", inputFile, format);
  return Completed("transocoded\path.mpg")
 }
}

[ActivityDescription("1.0",DefaultTaskList ="list", TimeoutInSeconds = 20)]
public class UploadActivity : Activity
{
 [ActivityMethod]
 public ActivityResult Execute(string inputFile)
 {
   Console.WriteLine("Uploading the input file {0} to bucket",inputFile);
   return Completed()
 }
}

```
Let us host these activities-
```cs
var activityClient = new ActivityClient();
var hostedActivities = new []{typeof(DownloadActivity), typeof(TranscodeActivity), typeof(UploadActivity)};

hostedActivities.ForEach(t=&gt;activityClient.Register(t));

activityClient.Regiser<downloadactivity>();
activityClient.Regiser<transcodeactivity>();
activityClient.Regiser<uploadactivity>();

using(var activityHost = activityClient.CreateHostFor(hostedActivities))
{
 activityHost.Open();
}
```

In above example Guflow expectes activities to have default constructor but it allows you to take control of object creation in case you have parameterized constructor.

