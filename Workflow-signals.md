In a workflow you can use signals in following three possible ways:
* Pause the workflow execution and wait for signals
* Inter-workflow communication
* Take any ad hock actions

This document discuss all of above approaches in details.

     Good to know
     * Signal names are case insensitive.
     * On receiving the signal workflow will either trigger the waiting item, if any, or it will ignore it.

1. **Wait for signals:** You have access to following three APIs to pause the workflow executions and wait for signals.

   * **WaitForSignal**: Wait for specific signal to continue the execution. In following example, workflow execution will be paused on completing the lambda function "SendEmail" and it will continue the execution on receiving the "EmailConfirmed" signal.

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

   * **WaitForAnySignal**: Pause the workflow execution until one of the signal is received. In following example workflow will continue the execution it received either "Accepted" or "Rejected" signal.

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
    * **WaitForAllSignals**: Wait for all signals to be received to continue the execution. In following example workflow will pause the execution after executing "PromoteEmployee" lambda function and will continue when "HRApproved" and "ManagerApproved" signals are received.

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


   As of writing this document this APIs will pause the workflow execution indefinitely. However you can wait for signal for only given time as shown in this [example]() however there is [ticket]() which will greatly simplifying the timeouts on signal. 

   You can wait for a signal at same time in parallel workflow branches and workflow will trigger the execution of one of the waiting item only. In this hypothetical example workflow has two parallel execution branches and it waits for same signal "Accepted" in both branches:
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

    By default workflow execution is continued i.e. child workflow items are scheduled on receiving the signal however you can also reschedule the waiting item on receiving the signal as shown in following example:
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
    **Customisation**: Following sets of APIs are available to you to implement the custom behaviour:
     * **IWorkflowItem.IsWaitingForSignal**: You can use to determine if the specific workflow item is waiting for specific signal.
     * **IWorkflowItem.IsWaitingForAnySignal**: You can use to determine of the specific workflow item is waiting for any signal at all.
     * **IWorkflowItem.Resume:** Resume the workflow execution from waiting workflow item. If workflow item expect more signal for it to continue then it will just record that signal as received however it will not continue the execution.
     * **IWorkflowItem.IsSignaled**: You can use it determine the specific item has received the specific signal. This is example

