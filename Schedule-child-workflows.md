Guflow allows you to schedule child workflows with same ease as it allows activities and lambda functions.  Here is a very simple example to show child workflows usage:

```cs
[WorkflowDescription("1.0")]
public class OrderWorkflow : Workflow
{
  public OrderWorkflow()
  {
     ScheduleLambda("ReserveOrder");
     
     ScheduleChildWorkflow<ChargeCustomerWorkflow>().AfterLambda("ReserveOrder")
         .WithInput(c=>new {OrderId = Input.Id, TotalPrice = c.ParentLambda().Result().TotalValue});
     
     ScheduleLambda("ShipOrder").AfterChildWorkflow<ChargeCustomerWorkflow>()
             .WithInput(l=>l.ParentChildWorkflow().Result().PaymentId); 
  }
}

[WorkflowDescription("1.0")]
public class ChargeCustomerWorkflow : Workflow
{
  public ChargeCustomerWorkflow()
  {
    ScheduleActivity<AcceptCardDetails>();

    ScheduleActivity<ChargeCustomer>().AfterActivity<AcceptCardDetails>();
  }
}
```

### Input
By default parent workflow's input is passed to child workflow however you can provide custom input as shown above.

### Query APIs
There are various query APIs to access the information about child workflow. e.g. if you can query for it execution state, result, failure details, all events etc.. Above examples show how you can access the its result (which is in JSON format) and use it in input of lambda function.

### Error handling:
Error handling is consistent with rest of the workflow items- activity and lambda functions. By default workflow is failed when child workflow is failed/timedout/terminated however you can take custom action as shown in following example:

```cs
[WorkflowDescription("1.0")]
public class OrderWorkflow : Workflow
{
  public OrderWorkflow()
  {
    ...
    ScheduleChildWorkflow<ChargeCustomerWorkflow>().
           .OnFailure(e=>Reschedule(e).After(TimeSpan.FromSeconds(10).UpTo(times:2));
    ScheduleChildWorkflow<ShipOrder>()
           .OnTimedout(Reschedule);
  }
}

```

### Schedule same child workflow multiple times:

You can schedule the same child workflow multiple times in a workflow with the help of "positionalName" parameter as shown in following example:

```cs
[WorkflowDescription("1.0")]
public class BroadcastVideoWorkflow : Workflow
{
  public BroadcastVideoWorkflow()
  {
    ScheduleChildWorkflow<TranscodeVideo>("MP4");

    ScheduleChildWorkflow<TranscodeVideo>("WAV");
  }
}

```


### Signals
You can collaborate between workflows/child workflows by sending and receiving the signals. You can send signals not only to child workflows but to other workflows, which are not its children. In following example OrderWorkflow cancel the child workflow on receiving the signal.

```cs
[WorkflowDescription("1.0")]
public class OrderWorkflow : Workflow
{
  public OrderWorkflow()
  {
     ScheduleLambda("ReserveOrder");
     ScheduleChildWorkflow<ChargeCustomerWorkflow>().AfterLambda("ReserveOrder");
     ScheduleChildWorkflow<ShipOrderWorkflow>().AfterChildWorkflow<ChargeCustomerWorkflow>();
  }

  [WorkflowEvent(EventName.Signal)]
  public WorkflowAction OnSignal(string signalName)
  {
    var orderWorkflow = ChildWorkflow<ChargeCustomerWorkflow>();
    if(signalName == "cancel please")
           return orderWorkflow.IsActive ? CancelRequest.ForChildWorkflow(orderWorkflow)
                                         : Ignore;
  }
}
```
Please look at [child-workflow](https://github.com/gurmitteotia/guflow-samples/tree/master/ChildWorkflow) sample to see how two workflow communicate using signals and cancel the child workflow and its activities collaterally.

You can read more about Signal and other workflow actions [here](Workflow-actions)


