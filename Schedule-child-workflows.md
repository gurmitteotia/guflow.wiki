Guflow allows you to schedule child workflows with same ease as it allows activities and lambdas. Just like activities and lambda functions, child workflows can be part of your workflow.  Here is a very simple example to show child workflows usage:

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

```

### Input
By default parent workflow's input is passed to child workflow however you can provide custom input as shown above.

### Query APIs
There are various query APIs to access the information about child workflow. e.g. if you can query for it execution state, result, failure details, all events etc.. Above examples show how you can access the its result (which is in JSON format) and use it in input of lambda function.

### Error handling:
Error handling is pretty much consistent with rest of workflow items like- activity and lambda functions. Guflow exposes the API to react to 