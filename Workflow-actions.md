Workflow actions are the instructions which are send to Amazon SWF in response to an event. These workflow actions are represented by Guflow.Decider.WorkflowAction class in Guflow. 

**Supported workflow actions:**

1. **CompleteWorkflow**: Completes the workflow immediately with provided result. By default this action is generated when workflow execution is reach at the end of the workflow. In following example CompleteWorkflow action will be generated after "ShipOrder" lambda:
     ```cs
     [WorkflowDescription("1.0")]
     public class OrderWorkflow : Workflow
     {
       public OrderWorkflow()
       {
         ScheduleLambda("ReserveItems");
         ScheduleLambda("ChargeCustomer").AfterLambda("ReserveItems");
         ScheduleLambda("ShipOrder").AfterLambda("ChargeCustomer");
       }
     }
     
     ```
     You can also complete workflow with custom result as shown below:
     ```cs
     [WorkflowDescription("1.0")]
     public class OrderWorkflow : Workflow
     {
       public OrderWorkflow()
       {
         ScheduleLambda("ReserveItems");
         ScheduleLambda("ChargeCustomer").AfterLambda("ReserveItems");
         ScheduleLambda("ShipOrder").AfterLambda("ChargeCustomer");
		 ScheduleAction(_=>CompleteWorkflow("Custom result")).AfterLambda("ShipOrder");
       }
     }
     
     ```
     You can return CompleteWorkflow action in response to any SWF event. In following example workflow is completed on signal
     ```cs
     [WorkflowDescription("1.0")]
     public class OrderWorkflow : Workflow
     {
        ...
       [WorkflowEvent(EventName.Signal)]
	   public WorkflowAction OnSignal()
	   {
	     return CompleteWorkflow("some result");
	   }
	   
     }
     
     ```

1. **FailWorkflow**: Fails the workflow immediately with reason and details. By default FailWorkflow action is returned in response to any failed or timedout event. It is also returned in response to child workflow terminated event. You can return FailWorkflow action in response to any SWF event. In following example workflow is failed when activity is completed with a specific result:
     ```cs
     [WorkflowDescription("1.0")]
     public class OrderWorkflow : Workflow
     {
        public OrderWorkflow()
		{
		  ScheduleActivity<ReserveOrder>()
		   .OnCompletion(e=>e.Result().Status=="Pending"? FailWorkflow("Pending", "Order")
		                                                : e.DefaultAction());
		  ...
		}
	   
     }
     
     ```

1. **CancelWorkflow**: Cancel the workflow immediately with details. By default CancelWorkflow action is returned when a cancel request is made to a workflow or activity or child workflow is cancelled. You can return CancelWorkflow action in response to any event. In following example workflow is cancelled on receiving a specific signal:
     ```cs
      [WorkflowDescription("1.0")]
      public class OrderWorkflow : Workflow
      {
        
	   [WorkflowEvent(EventName.Signal)]
	   public WorkflowAction OnSignal(string signalName)
	   {
	      return signalName =="cancel it"? CancelWorkflow("Cancelled by signal"): Ignore;
	   }
      }
     ```

1. **StartWorkflow**: It will cause the workflow to start execution from beginning. Unlike RestartWorkflow it will not close the current running workflow in Amazon SWF. By default StartWorkflow action is sent in response to workflow started event, which is raised when workflow is started. You can send StartWorkflow action in response to any SWF event. Following example uses StartWorkflow action to execute the workflows steps in a loop:
   ```cs
    WorkflowDescription("1.0")]
	public class ProcessLogWorkflow : Workflow
    {
        public ProcessLogWorkflow()
        {
           ScheduleLambda("ProcessLog");

            ScheduleLambda("UpdateMatrices").AfterLambda("ProcessLog")
                
            ScheduleAction(_ => LastEventId>20000? CompleteWorkflow("done") : StartWorkflow())
			.AfterLambda("UpdateMatrices");
        }
    }
    ```


1. **RestartWorkflow**: It will close the current running workflow and restart a new instance of workflow in Amazon SWF. This is quite useful in containing the history event. Amazon SWF allows only 25000 history events for a workflow, which is a pretty decent number for a workflow however you may run over this limit in a recurrent workflow. Following example restart the workflow when activity is scheduled 100 times:
    ```cs
    [WorkflowDescription("1.0")]
    public class ProcessLogWorkflow : Workflow
    {
        public ProcessLogWorkflow()
        {
            ScheduleActivity<ProcessLog>()
			 .OnCompletion(e => Reschedule(e).After(TimeSpan.FromMinutes(1)).UpTo(times:100));
            ScheduleAction(a => RestartWorkflow()).AfterActivity<ProcessLog>();
        }
    }
    ```
    You can return RestartWorkflow action in response to any SWF event.

1. **Continue**: It will continue the execution of workflow. It will schedule the children, if there are any, otherwise it will complete the workflow. By default "Continue" workflow action is send when a workflow item -activity, timer, lambda or child workflow is successfully completed. You can only send "Continue" workflow action in response to events of child item not in response to workflow specific events like signal, cancel request etc. Following example decided to continue the execution of workflow when lambda function fails:
     ```cs
     [WorkflowDescription("1.0")]
     public class OrderWorkflow : Workflow
     {
        public OrderWorkflow()
		{
		  ...
		  ScheduleLambda("ChargeCustomer");
          ScheduleLambda("SendEmail").AfterLambda("ChargeCustomer")
			.OnFailure(Continue);
		  ScheduleLambda("ShipOrder");
		  
		}
	 }
     
     ```



1. **Ignore**: It means no action. It can be used to pause/stop the workflow execution or to ignore the event. By default Ignore action is send in response to workflow signal event. You can use Ignore action in response to any workflow event. In following example it is being used to pause the execution of workflow:
   ```cs
     [WorkflowDescription("1.0")]
     public class OrderWorkflow : Workflow
     {
        public OrderWorkflow()
        {
          ScheduleLambda("Reserve")
           .OnFailure(e=>e.Reason ="OutOfStock"? Ignore: e.DefaultAction());
        }
     }
     ```
     When Ignore workflow action is used in a branch then to maintain deterministic behaviour workflow will try to schedule the first joint item as explained in [Deflow algorithm](https://github.com/gurmitteotia/guflow/wiki/Deflow-algorithm)

1. **Reschedule**: Reschedule a workflow item. This action supported only in the context of lambda, activity, timer and child workflow events. It further expose the method to let you control number of times a item should be rescheduled or the interval between each reschedule. e.g.:
```cs
     //Reschedule the lambda immediately on failure
     ScheduleLambda("ProcessFile").OnFailure(Reschedule);
    
    //Reschedule the lambda after 10 seconds on failure
     ScheduleLambda("ProcessFile").OnFailure(e=>Reschedule(e).After(TimeSpan.FromSeconds(10));

    //Reschedule the lambda after 10 seconds with retry limit of 2. When the limit it is reached it takes 
    //default action on that event. In case of failed event it will fail the workflow     
     ScheduleLambda("ProcessFile").OnFailure(e=>Reschedule(e).After(TimeSpan.FromSeconds(10).UpTo(times:2));

```


1. **Jump**: Jump to particular item in workflow and start execution from there. While jumping to a target element, it ignore the status of parent items (activities, timer or lambdas) and its When clause and simply schedule it. It let you jump to target element immediately or after a configured timeout.
    
    **Note:**
    1. Jump will fail if target item (activity, timer...) is already active. It is recommended to have a guard condition before jump instruction.
    1. From an workflow item(activity, timer) you can only jump it child or parent branches...jumping to sibling branches are not allowed. In following workflow setup, from activity G you can not jump to A or D activity but jumping to rest of activities are allowed:

     ```
                             A     B     C
                             |     |     |
                             D     E     F 
                             |     |     |
                             |     `` |```
                             |        G
                             |        |
                             ````|`````
                                 H
                                 |
                                 J
     ```
   In following example workflow is resumed on signal when it receive the inventory:
   ```cs
    [WorkflowDescription("1.0")]
     public class OrderWorkflow : Workflow
     {
        public OrderWorkflow()
		{
		  
		  ScheduleActivity<ReserveActivity>();
		    .OnFailure(e=>e.Reason ="OutOfStock"? Ignore: e.DefaultAction());
		  ScheduleActivity<ChargeCustome>().AfterActivity<ReserveActivity>();
       }
	   
	   [WorkflowEvent(EventName.Signal)]
	   public WorkflowAction OnSignal(string signalName)
	   {
	       if (signalName == "InventoryUpdated" && Activity<ReserveActivity>().LastFailedEvent()?.Reason=="OutOfStock")
                return Jump.ToActivity<ReserveOrder>().After(TimeSpan.FromSeconds(20));

            return Ignore;
	   }
   ```
   There are many other [examples](https://github.com/gurmitteotia/guflow-samples) related to Jump workflow action. Examples also show how you can simulate the loop using Jump workflow action. You can use Jump workflow action in response to any Amazon SWF event.

1. **Trigger**: It helps you in triggering the scheduling of first joint element the child branch of an element. This action is useful in supporting deterministic behaviour for branch execution. It is further explained in [Deflow algorithm](https://github.com/gurmitteotia/guflow/wiki/Deflow-algorithm). Trigger workflow action can be used in response to the events of only schedulable items - timer, activity, lambda functions. You will rarely need this workflow action but it is there just in case.

1. **DefaultAction**: Return default action for a given a event. e.g. for activity failed event, default action is to fail the workflow, so it will return FailWorkflow action. In following example Lambda function will be reschedule when it failed with specific error otherwise default action will be returned:
     ```cs
     [WorkflowDescription("1.0")]
     public class TranscodeVideo : Workflow
     {
        public TranscodeVideo()
		{
		  ...
		  ScheduleLambda("DownloadVideo")
		    .OnFailure(e=>e.Reason ="Timedout"? Reschedule(e): e.DefaultAction());
		  ...
       }
	
	 }
     
     ```

1. **CancelRequest**: It helps you to generate cancel request for external workflows, child workflows, activities and timer. Lambda function does not support cancellation. Examples:
   ```cs
   // Cancel all the active item- activities and child workflows- Lambda will be automatically filter out
    CancelRequest.For(WorkflowItems.Where(i => i.IsActive));
   
   //Cancel the specific activity. Please make sure it is active before you send cancellation request
    if(Activity<ReserveOrder>().IsActive)
      return CancelRequest.ForActivity<ReserveOrder>();
   
   //Cancel the specific child workflow. Please make sure it is active before you send cancellation request
    if(ChildWorkflow<ChargeCustomer>().IsActive)
      return CancelRequest.ChildWorkflow<ChargeCustomer>();
   
   // Cancel request of external workflow. 
    CancelRequest.ForWorkflow("workflowid", "runid");
   ```
By default when a item - child workflow or activity is cancelled, "CancelWorkflow" action is returned however you can easily write your custom logic where you want to cancel the workflow when all the items are cancelled.

1. **RecordMarker**: It will help you to record a marker in workflow events. You can query all markers in workflow history events by query APIs.
1. **Signal**: It can be used to send signals to other running workflows.

**Notes**:
1. Workflow actions are additive. You can return more than one compatible workflow actions in response to an event as shown in following example:
    ```cs
    [WorkflowDescription("1.0")]
    public class TranscodeWorkflow : Workflow
    {
      public TranscodeWorkflow()
      { 
        ScheduleActivity<DownloadActivity>().OnCompletion(a=>Continue(a)+RecordMarker("name", "details"));
        ...
      }
    }
    ```
1. Return compatible workflow actions in response to an event. e.g. returning two workflow actions- one to complete the workflow and other to schedule an activity together does not make sense. Guflow has a basic filtering mechanism whereby it gives priority to workflow closing WorkflowActions and filter out the non-closing WorkflowAction. e.g. Guflow will filter out the workflow action to schedule the activity when it is generated along with CompleteWorkflow action. If there are multiple workflow closing WorkflowActions generated from different parallel branches then it gives priority in following order:
    * FailWorkflow
    * CancelWorkflow
    * RestartWorkflow
    * CompleteWorkflow

If incompatible workflow actions are passed to Amazon SWF then a fault/error event will generated which, if needed, can be handled using [workflow events](Workflow-events). Please see [error handling](Error-handling) for more details.