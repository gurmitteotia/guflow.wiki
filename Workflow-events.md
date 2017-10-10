In workflow you can handle workflow events to return custom action. e.g. you can handle signal event like below:

```cs
[WorkflowDescription("1.0")]
public class OrderWorkflow : Workflow
{
   [WorkflowEvent(EventName.Signal)]
   public WorkflowAction InventoryUpdated(WorkflowSignaledEvent @event)
   {
       //Many possibilities here...
       return Jump.ToActivity<OrderItem>();

      //Or return Ignore()
   }
}
```
you can use different signatures for declaring the workflow event methods. 

1. Workflow event methods can return void or WorkflowAction. "Void" return type means you're ignoring the workflow event.
examples:
```cs
....
// Following example will ignore the CancelRequestFailed event.
[WorkflowEvent(EventName.CancelRequestFailed)]
public void Ignore()
{
}
```
```cs
....
// Following example will return WorkflowAction CancelRequestFailed event.
[WorkflowEvent(EventName.CancelRequestFailed)]
public WorkflowAction CancelFailed()
{
    return Fail("reason", "detail");
}
```
Workflow event method does not allow any other types other than void and WorkflowAction.

1. Method arguments: You have couple of options:
   *  Do not pass any arguments, if you're not interested
```cs
   //In following example signal event arguments are ignored and are not passed to following method 
   [WorkflowEvent(EventName.Signal)]
   public WorkflowAction SignalName()
   {
      return Fail("reason", "detail");
   }
```
   *  Pass the "Workflow Event" type argument
```cs
   //In following WorkflowSignaledEvent, containing all the signal data, is passed. 
   [WorkflowEvent(EventName.Signal)]
   public WorkflowAction SignalName(WorkflowSignaledEvent @event)
   {
      return Fail("reason", "detail");
   }
```
   *  Pass the individual properties of "Workflow Event" type argument. Guflow will deserialize these arguments from "Workflow Event" object. 

```cs
   //In following example 'signalName' and 'input' arguments are deserialized from WorkflowSignaledEvent.SignalName and WorkflowSignaledEvent.Input properties.
   [WorkflowEvent(EventName.Signal)]
   public WorkflowAction SignalName(string signalName, string input)
   {
      return Fail("reason", "detail");
   }
```

   *  Pass the individual properties of "Workflow Event" type argument as custom type.This is useful if source properties contain complex data in JSON format. 
```cs
   //In following example input arguments will be deserialized from WorkflowSignaledEvent.Input property.
   [WorkflowEvent(EventName.Signal)]
   public WorkflowAction SignalName(MyCustomInput input)
   {
      return Fail("reason", "detail");
   }
```
If argument name is not found in "Workflow Event Type" object then default value is passed. However if argument value can not be deserialized because of conversion issues then exception is throws.