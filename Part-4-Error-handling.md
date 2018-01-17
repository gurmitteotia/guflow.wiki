Guflow reports errors using two styles- events and exceptions. You can read more about error handling in [wiki](Error-handling).

In this part of tutorial we will handle the error events in workflow. We will configure the workflow to
* Reschedule DownloadActivity on failure.
* Restart the workflow if TranscodeActivity or UploadToS3Activity have timed out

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

You can see the complete source code for this tutorial at [github](https://github.com/gurmitteotia/guflow-samples). 

I hope this tutorial has given you a head start in Guflow library. You can read the more details documents in [wiki](Home)