In Guflow errors are reported by two mechanism:
* Events
* Exceptions
You can read more about error handling in Guflow [wiki](Error-handling).

1. **Events**: Any error which is reported in history events of workflow is reported as event. e.g. If an activity has send the failed response to Amazon SWF, then it will the recorded as ActivityFailedEvent in history and you can configure the workflow to handle this event:
```cs
[WorkflowDescription("1.0")]
public class TranscodeWorkflow : Workflow
{
  public TranscodeWorkflow()
  {
    //In following example I'm rescheduling the activity on any failure. You can access failure details to 
    //make more informed decision
    ScheduleActivity<DownloadActivity>().OnFailure(e=>Reschdule(e));
  }
}
```
Similarly if you Amazon SWF has failed to send the signal, sent by executing workflow to another workflow, then it also reports it as event ( in guflow it is represented by WorkflowSignalFailedEvent). You can handle these workflow specific failure events using [workflow event] handlers:
```cs
[WorkflowDescription("1.0")]
public class TranscodeWorkflow : Workflow
{
  public TranscodeWorkflow()
  {
    //In following example I'm rescheduling the activity on any failure. You can access failure details to 
    //make more informed decision
    ScheduleActivity<DownloadActivity>();
  }
}
```


**Note:** Default action of any fail/timeout event is to fail the workflow immediately. You need to handle those events if you want take custom action.


Guflow gives complete control on how you want to respond to errors. Guflow reports errors using two styles- events and exceptions. You can read more about error handling in [wiki](Error-handling).

In this part of tutorial we will handle the error events. 
* If DownloadActivity has failed to download the file, we want to reschedule it.
* If TranscodeActivity or UploadToS3Activity has timedout then depending on error we either want to reschedule them or restart the whole workflow. In this case we will restart the whole workflow.

```cs
[WorkflowDescription("1.0")]
public class TranscodeWorkflow : WorkflowDescription
{
  public TranscodeWorkflow()
  {
    //DownloadActivity will be scheduled on its default task list
	ScheduleActivity<DownloadActivity>()
			.OnFailure(a=>Reschedule(a).After(Timespan.FromSeconds(2)).UpTo(Limit.Count(3));
	 
	//TranscodeActivity will be scheduled on machine where download activity has executed. 
	ScheduleActivity<TranscodeActivity>().AfterActivity<DownloadFile>()
		.OnTaskList(a=>a.Parent().Result().PollingQueue)
		.WithInput(a=> new { InputFile=a.Parent().Result().DownloadedFile, Format ="MP4});
		.OnTimeout(a=>RestartWorkflow());
	
    //TranscodeActivity will be scheduled on machine where download activity has executed.	
	ScheduleActivity<UploadToS3Activity>().AfterActivity<TranscodeActivity>()
	    .OnTaskList(_=>Activity<DownloadActivity>().Result().PollingQueue)
		.WithInput(a=> new { InputFile=a.Parent().Result().TranscodedFile});
		.OnTimeout(a=>RestartWorkflow());
	 
    //SendConfirmationActivity can be executed on any worker machine	 
	ScheduleActivity<SendConfirmationActivity>().AfterActivity<UploadToS3Activity>();
  }  
}
```
