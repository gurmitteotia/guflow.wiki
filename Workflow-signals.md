In a workflow you can use signals in following three possible ways:
* Pause the workflow execution and wait for signals
* Inter-workflow communication
* Return any ad hock [workflow action](Workflow-actions)

This document discusses all of the above approaches in details.

     Good to know
     * Signal names are case insensitive.
     * On receiving the signal workflow will either trigger the waiting item, if any, or it will ignore it.

1. **Wait for signals:** You have access to following three APIs to pause the workflow executions and wait for signals.

   * **WaitForSignal**: Wait for specific signal to continue the execution. In the following example, workflow execution will be paused on completing the lambda function "SendEmail" and it will continue the execution on receiving the "EmailConfirmed" signal.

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

   * **WaitForAnySignal**: Pause the workflow execution until one of the signals is received. In the following example workflow will continue the execution it received either "Accepted" or "Rejected" signal.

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
    * **WaitForAllSignals**: Wait for all signals to be received to continue the execution. In the following example workflow will pause the execution after executing "PromoteEmployee" lambda function and will continue when "HRApproved" and "ManagerApproved" signals are received.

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
    You can call these APIs anywhere in workflow branch or in other words in response to any workflow item (lambda function, child workflow, timer or activity). In following example workflow waits for signals after completing the child workflow:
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


   As of writing this document, this APIs will pause the workflow execution indefinitely. However, you can wait for the signal for only given time as shown in this [example]() however there is [ticket]() which will greatly simplifying the timeouts on the signal. 

   You can wait for a signal at the same time in parallel workflow branches and workflow will trigger the execution of one of the waiting item only. In this hypothetical example workflow has two parallel execution branches and it waits for same signal "Accepted" in both branches:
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

    By default workflow execution is continued i.e. child workflow items are scheduled on receiving the signal however you can also reschedule the waiting item on receiving the signal as shown in the following example:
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
    **Customization**: Following sets of APIs should give you enough flexibility to implement the complex workflow. These APIs are also used internally to support the default signalling behaviour.:
     * **IWorkflowItem.IsWaitingForSignal**: You can use to determine if the specific workflow item is waiting for a specific signal.
     * **IWorkflowItem.IsWaitingForAnySignal**: You can use to determine if the specific workflow item is waiting for any signal.
     * **IWorkflowItem.Resume:** Resume the workflow execution from specific waiting workflow item. If workflow item expects more signal for it to continue then it will just record that signal as received however it will not continue the execution. This API will throw an exception if the targeted workflow item is not waiting for the given signal.
     * **IWorkflowItem.IsSignalled**: You can use it determine if the targeted workflow item has received the specific signal. You can call this API anytime and anywhere in the workflow.
     * **Workflow.WaitingItems**: Returns the list of all workflow items waiting for the specific signal.
     * **Workflow.WaitingItem**: Returns one of the workflow item which workflow will choose to resume the execution on receiving the signal. If there are multiple workflow items are waiting for the same signal in parallel branches then it will return the workflow item waiting longest for the specific signal.

     Following examples will clarify the usage of these APIs:

    ** Example 1:** Following example does what workflow will do by default on receiving the signal.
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
     **Example 2:** In following hypothetical example it will resume all the waiting workflow items on receiving the signal. By default only on the waiting item is resumed on receiving the signal.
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

Signal(name).IsTriggerd API if the "continuation" of the workflow is triggerred by the specific signal. Usage of this API make sense only after the waiting workflow item. While "IWorkflowItem.IsSignalled" API can be used anywhere in the workflow. You can't handle the requirement of this [example](https://github.com/gurmitteotia/guflow-samples/blob/master/ServerlessManualApproval/Workflows/PermitIssueWorkflow.cs) using "Signal(name).IsTriggered" API.

**Things to take care**
 1. Please do not mix and match multiple "wait" APIs in response to same event. e.g.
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
   At the moment workflow will ignore the second "WaitForSignal" action but that can change in future.

2. Please do not schedule a workflow item, waiting for signals, directly. It may introduce nondeterministic behaviour in some situations.






