Activity heartbeat is a way to tell the Amazon SWF that worker is running and doing its job. Heartbeats are like pulses which worker needs to send to Amazon SWF to let it know that is alive and doing its job. If Amazon SWF does not receive the heartbeat within configured interval it will raise Activity Timedout event. You can configure the workflow to take appropriate action on activity timeout.

In following example workflow is reschedule the activity on timedout:
```cs
public class TranscodeWorkflow : Workflow
{
    public TranscodeWorkflow()
    {
        ScheduleActivity<TranscodeActivity>().OnTimeout(Reschedule);
    }
}
```
Heartbeat also play important role in collaborative cancellation of activities. When worker is sending the heartbeat to AmazonSWF it also check if running activity is requested to be cancelled. 

