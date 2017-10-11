Workflow events are not associated with a scheduled element- activity, timer, child workflow or lamdba. Examples of workflow events are signal event, cancel request event or workflow specific failure event. Guflow gives you complete control on handling all the workflow events.

To handle a workflow event you will-
* Define a method in your workflow with return type as void or WorkflowAction
* Decorate the method with WorkflowEventAttribute

To handle a signal event in workflow you can define a handler like below:
```cs
public class OrderWorkflow : Workflow
{

    [WorkflowEvent(EventName.Signal)]
    public WorkflowAction OnSignal(WorkflowSignaledEvent @event)
    {
       return Jump.ToActivity<FullfillOrderActivity>();
    }
}
```

You can declare the signature of workflow event handler in many ways to suit your requirement or style. Guflow gives you following options in declaring the workflow event handler method:
1. Return type can be void: If you do not want to return a workflow action then you can define the return type as void. 
```cs
 public class OrderWorkflow : Workflow
 {
    [WorkflowEvent(EventName.CancelRequestFailed)]
    public void OnCancellationFailure()
    {
      //Log and return nothing.
    }
 }
```
1. Method arguments are optional: If you're not interested in event details then do not pass any argument.
2. Method argument can be "workflow event type": Each of workflow event is associated with a event type. e.g. Signal event is represented by WorkflowSignaledEvent and Cancel request is represented by WorkflowCancellationRequestEvent. You can find more details about all supported workflow events and their type in following section. You can pass whole "workflow event type" object as method argument.
```cs
public class OrderWorkflow : Workflow
{
    [WorkflowEvent(EventName.Signal)]
    public WorkflowAction OnSignal(WorkflowSignaledEvent @event)
    {
        //In this case it will schedule a activity when workflow receives the signal
        return Jump.ToActivity<FullfillOrderActivity>();
    }
}
```
3. Method arguments can be individual properties of "workflow event type": You can selectively choose the properties of associated "workflow event type" as method arguments. These arguments does not need to be of same type as source properties. Guflow can successfully populate arguments when argument name is same as one of the source property and it convertible from it.
```cs
public class OrderWorkflow : Workflow
{
    //In following example signalName and input is populated from WorkflowSignaledEvent's properties
    [WorkflowEvent(EventName.Signal)]
    public WorkflowAction InventoryUpdated(string signalName, string input)
    {
        return Ignore();
    }
}