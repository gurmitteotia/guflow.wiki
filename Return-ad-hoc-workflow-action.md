On receiving a signal you can also schedule interrupt the workflow execution and schedule any workflow item. You need to define the signal event handler as explained [here](Workflow-events).

In following example it cancel the workflow on receiving the signal:
```cs
public class OrderWorkflow :Workflow
{
  public OrderWorkflow()
  {
   ScheduleLambda("GracePeriod").FireAfter(TimeSpan.FromHours(1)); 
   ScheduleLambda("ReserveOrder").AfterTimer("GracePeriod");
   ScheduleLambda("OrderCancelled").AfterTimer("GracePeriod").When(_=>false);
   ... 
  }
  [SignalEvent]
  public WorkflowAction OrderCancelled() 
  {
    var timer = Timer("GracePeriod");
    if timer.IsActive()
      return CancelRequest.For(timer) + Jump.ToLambda("OrderCancelled");
    return Ignore;
  }
}
