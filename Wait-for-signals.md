You have access to the following three APIs to pause the workflow execution and wait for signals.
```
Good to know:
1. Signal name is case insensitive.
2. By default, a signal will resume the workflow execution from a waiting item if any, otherwise it gets ignored.
   ```
* **WaitForSignal**: Wait for the specific signal to continue the execution. In the following example, workflow execution will be paused on the completion of the lambda function "SendEmail" and continue on receiving the "EmailConfirmed" signal.

  ```cs
  public class UserActivateWorkflow: Workflow
  {
    public UserActivateWorkflow()
    {
       ScheduleLambda("SendEmail").WithInput(_=>new{Id})
        .OnCompletion(e => e.WaitForSignal("EmailConfirmed"));
       ScheduleLambda("ActivateUser").AfterLambda("SendEmail");
    }
  }
  ``` 

* **WaitForAnySignal**: Pause the workflow execution until one of the specified signals is received. In the following example workflow will be paused after the execution of the lambda function- "ApproveExpenses" and will continue on receiving either "Accepted" or "Rejected" signal and it will selectively schedule the lambda functions based on the signal name.

  ```cs
  public class ExpenseWorkflow : Workflow
  {
     public ExpenseWorkflow()
     {
        ScheduleLambda("ApproveExpenses").WithInput(_=>new {Id})
          .OnCompletion(e => e.WaitForAnySignal("Accepted", "Rejected"));

        ScheduleLambda("SendToAccount").AfterLambda("ApproveExpenses")
          .When(_ => Signal("Accepted").IsTriggered());
        ScheduleLambda("SendBackToEmp").AfterLambda("ApproveExpenses")
          .When(_ => Signal("Rejected").IsTriggered());
     }
  }
  ```
* **WaitForAllSignals**: Wait for all the specified signals to be received to continue the execution. In the following example workflow will pause the execution after the execution of the "PromoteEmployee" lambda function and will continue when "HRApproved" and "ManagerApproved" signals are received.

  ```cs
  public class PromotionWorkflow : Workflow
  {
     public PromotionWorkflow()
     {
        ScheduleLambda("PromoteEmployee").WithInput(_=>new{Id})
          .OnCompletion(e => e.WaitForAllSignals("HRApproved", "ManagerApproved"));
        ScheduleLambda("Promoted").AfterLambda("PromoteEmployee");
        ScheduleLambda("SendForReviewToHr").AfterLambda("Promoted");
     }
  }
  ```

  You can call "Wait.." APIs anywhere in the workflow. In the following example workflow waits for the signals after completion of the child workflow:

  ```cs
  public class PromotionWorkflow : Workflow
  {
    public PromotionWorkflow()
    {
       ScheduleChildWorkflow<PromoteWorkflow>()
         .OnCompletion(e => e.WaitForAllSignals("HRApproved", "ManagerApproved"));
       ScheduleLambda("Promoted").AfterLambda("PromoteEmployee");
       ScheduleLambda("SendForReviewToHr").AfterLambda("Promoted");
    }
  }
  ``` 

  As of writing this document, waiting APIs will pause the workflow execution indefinitely. However, as shown in this [example](https://github.com/gurmitteotia/guflow-samples/blob/master/ServerlessManualApproval/Workflows/ExpenseWorkflowWithTimeout.cs) you can wait for signals for a given period. In the next release, this [ticket](https://github.com/gurmitteotia/guflow/issues/32) will greatly simplify the timeouts on the signal.
 
**Wait in parallel branches**: You can wait for a signal at the same time in parallel workflow branches and workflow will trigger the execution of only one of the waiting item. In this hypothetical example workflow has two parallel execution branches and it waits for the same signal "Accepted" in both branches. Two "Accepted" signals need to be sent to trigger the execution on both branches.

  ```cs
  public class TestWorkflow : Workflow
  {
     ScheduleLambda("Lambda1").WithInput(_=>new{Id})
       .OnCompletion(e => e.WaitForSignal("Accepted"));
     ScheduleLambda("Lambda2").AfterLambda("Lambda1");

     ScheduleLambda("Lambda3").WithInput(_=>new{Id})
       .OnCompletion(e => e.WaitForAllSignals("Accepted", "OtherAccepted"));
     ScheduleLambda("Lambda4").AfterLambda("Lambda3");
  }
  ```

**Reschedule on signal(s)**: By default workflow execution is continued i.e. child workflow items are scheduled on receiving the signal(s) however you can also reschedule the waiting item on receiving the signal as shown in the following example:

  ```cs
  public class OrderWorkflow : Workflow
  {
     public OrderWorkflow()
     {
       ScheduleLambda("ReserveItem").OnFailure(e=>e.Reason=="NotAvailable"
                        ?e.WaitForSignal("InventoryUpdated").ToReschedule()
                        :e.DefaultAction())
      .WithInput(_=>new{Id});//Send workflow id to lambda functions to send signals to this workflow.
       ScheduleLambda("ChargeCustomer").AfterLambda("ReserveItem");
       ScheduleLambda("ShipItem").AfterLambda("ChargeCustomer");
  }   
  ```
**Customisation**: 

  Following sets of APIs should give you enough flexibility to implement the complex workflows. These APIs are also used internally to support the default signal behaviour.:
  * **IWorkflowItem.IsWaitingForSignal**: You can use it to determine if the target workflow item is waiting for the specific signal.
  * **IWorkflowItem.IsWaitingForAnySignal**: You can use it to determine if the target workflow item is waiting for any signal at all.
  * **IWorkflowItem.Resume:** Resume the workflow execution from the target workflow item. If workflow item expects more signals (e.g. you're using WaitForAllSignals API) then it will just record the specified signal as received and it will not continue the execution. It will only continue the execution when all the expected signals are received. This API will throw an exception if the targeted workflow item is not waiting for the given signal.
  * **IWorkflowItem.IsSignalled**: You can use it to determine if the targeted workflow item has received the specific signal. You can call this API anytime and anywhere in the workflow.
  * **Workflow.WaitingItems**: Returns all workflow items waiting for the specific signal.
  * **Workflow.WaitingItem**: Returns one of the workflow item which will resume the execution on receiving the given signal. If there are multiple workflow items waiting for the specific signal (can happen in parallel branches) then it will return the one, waiting for the longest period.

   Following examples will clarify the usage of these APIs:

  **Example 1:** Following example does what workflow will do by default on receiving the signal.

  ```cs
  public class UserActivateWorkflow: Workflow
  {
     public UserActivateWorkflow()
     {
        ScheduleLambda("SendEmail").WithInput(_=>new{Id})
           .OnCompletion(e => e.WaitForSignal("EmailConfirmed"));
        ScheduleLambda("ActivateUser").AfterLambda("SendEmail");
     }
     [SignalEvent]
     public WorkflowAction EmailConfirmed(string signalName)
     {
       return Lambda("SendEmail").IsWaitingForSignal(signalName)
           ? Lambda("SendEmail").Resume(signalName) : Ignore;
     }
  }
  ``` 
  **Example 2:** In the following hypothetical example it will resume all the waiting workflow items on receiving the signal. By default, only one of the waiting item is resumed on receiving the signal.

  ```cs
  public class TestWorkflow: Workflow
  {
    public TestWorkflow()
    {
       ScheduleLambda("Lambda1").WithInput(_=>new{Id})
          .OnCompletion(e => e.WaitForSignal("Confirmed"));
       ScheduleLambda("Lambda2").AfterLambda("Lambda1");

       ScheduleLambda("Lambda2").WithInput(_=>new{Id})
          .OnCompletion(e => e.WaitForSignal("Confirmed"));
       ScheduleLambda("Lambda3").AfterLambda("Lambda2");

   }
   [SignalEvent]
   public WorkflowAction Confirmed(string signalName)
   {
      WorkflowAction result = Ignore;
      foreach(var item in WaitingItems(signalName)
        result+=item.Resume(signalName);
      return result;
   }
  }
  ``` 
 
**IWorkflowItem.IsSignalled vs Signal("name).IsTriggered**:

"Signal(name).IsTriggerd" is supposed to be used only after the waiting item, it returns true if the "continuation" of the workflow is triggered by the specific signal. Usage of this API makes sense only after the waiting workflow item. 

While "IWorkflowItem.IsSignalled" API can be used anywhere in the workflow, you can anytime use it to check if the workflow item has received the given signal. This API will let you handle some complex requirements as shown in the [PermitIssueWorkflow](https://github.com/gurmitteotia/guflow-samples/tree/master/ServerlessManualApproval) example.

**Things to take care**
1. Please do not mix and match multiple "Wait" APIs in response to the same event. e.g.
   ```cs
     public class UserActivateWorkflow: Workflow
     {
        public UserActivateWorkflow()
        {
            ScheduleLambda("SendEmail").WithInput(_=>new{Id})
                .OnCompletion(e => e.WaitForSignal("EmailConfirmed")+ e.WaitForSignal("PhoneConfirmed"));
            ScheduleLambda("ActivateUser").AfterLambda("SendEmail");
        }
     } 
   ```
   At the moment workflow will ignore the second "WaitForSignal" action but it can be changed in future.

2. Please do not schedule a workflow item, waiting for signals, directly. It may introduce non-deterministic behaviour in some situations. e.g "SendEmail" lambda function will wait for the signal "EmailConfirmed" after execution. It should be resumed by sending the "EmailedConfirmed" signal and not scheduled again by jumping to it:
   ```cs
     public class UserActivateWorkflow: Workflow
     {
        public UserActivateWorkflow()
        {
            ScheduleLambda("SendEmail").WithInput(_=>new{Id})
                .OnCompletion(e => e.WaitForSignal("EmailConfirmed");
            ScheduleLambda("ActivateUser").AfterLambda("SendEmail");
        }

        [SignalEvent] //Don't jump to "SendEmail" instead Resume it.
        public WorkflowAction Signal1() => Jump.ToLambda("SendEmail");
     } 
   ```