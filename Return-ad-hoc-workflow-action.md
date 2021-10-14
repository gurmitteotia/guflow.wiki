On receiving a signal you can interrupt the workflow execution or schedule any workflow item. You need to define the signal event handler as explained [here](Workflow-events#signal).

In the following example workflow is cancelled on receiving the "CancelOrder" signal if the order is cancelled within grace period:
```cs
public class OrderWorkflow :Workflow
{
  public OrderWorkflow()
  {
   ScheduleLambda("GracePeriod").FireAfter(TimeSpan.FromHours(1)); 
   ScheduleLambda("ReserveOrder").AfterTimer("GracePeriod");
   ScheduleLambda("OrderCancelled").AfterTimer("GracePeriod").When(_=>false);
   ScheduleLambda("ShipOrder").AfterLambda("ReserveOrder");
  }
  [SignalEvent]
  public WorkflowAction CancelOrder() 
  {
    var timer = Timer("GracePeriod");
    if timer.IsActive()
      return CancelRequest.For(timer) + Jump.ToLambda("OrderCancelled");
    return Ignore;
  }
}
