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
Heartbeat also play important role in collaborative cancellation of activities. When worker is sending the heartbeat to AmazonSWF it also check if running activity is requested to be cancelled. Guflow gives you easy way to respond to cancellation request in your activity.

1. One of the approach is to pass CancellationToken as one of the argument to your activity execution method. Guflow will signal CancellationToken as when it will detect that activity is requested to to be cancelled. Following example clarify it further
```cs
public class OrderActivit: Activity
{
    [ExecuteMethod]
    public async Task<AsynResponse> OnExecute(ActivityArgs args, CancellationToken token)
    {
        await do.ioworkfow
        token.ThrowWhenCancelled();
        await do.anotheriowork

        //...
 
        return Complete("done");
    }
}
```
