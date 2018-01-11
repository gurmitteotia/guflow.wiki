When a workflow process new history events, it takes action on them. These workflow actions are represented by WorkflowAction class in Guflow.

Guflow supports following workflow action which can be called in response to a event occurring in workflow:

1. **CompleteWorkflow**: Completes the workflow immediately with result.
1. **FailWorkflow**: Fails the workflow immediately with reason and details.
1. **CancelWorkflow**: Cancel the workflow immediately with details.
1. **StartWorkflow**: It will cause the workflow to start execution from beginning. Unlike RestartWorkflow it will not close the current running workflow in Amazon SWF.
1. **RestartWorkflow**: It will close the current running workflow and restart a new instance of workflow in Amazon SWF.
1. **Continue**: It will continue the execution of workflow. It will schedule the children, if there are any, otherwise it will complete the workflow
1. **Ignore**: It means no action. It can be used to pause/stop the workflow execution or to ignore the event. You can pass the parameter to it indicate if workflow branch should remain active.
1. **Reschedule**: It will reschedule a given item (activity or timer)in amazon SWF again. This action supported only in the context of activity or timer events. It further expose the method to let you control number of times a item should be rescheduled or the interval between each reschedule.
1. **Jump**: Jump to particular item in workflow and start execution from there. While jumping to a target element, it ignore the "When" clause of it and simply schedule it. It let you jump to target element immediately or after a configured timeout.
1. **Trigger**: It helps you in triggering the scheduling of first joint element the child branch of an element. This action is useful in supporting [Deflow algorithm](Deflow-algorithm).
1. **Default**: Return default action for a given a event. e.g. for activity failed event, default action is to fail the workflow, so it will return FailWorkflow action
1. **CancelRequest**: It helps you to generate cancel request for running workflows, activities and timer.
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
1. Return compatible workflow actions in response to an event. e.g. returning two workflow actions- one to complete the workflow and other to schedule an activity together does not make sense. Guflow has a basic filtering mechanism whereby it gives priority to workflow closing WorkflowActions and filter out the non-closing WorkflowAction. In above case Guflow will filter out the workflow action to schedule the activity. If there are multiple workflow closing WorkflowActions then it gives priority in following order:
    * FailWorkflow
    * CancelWorkflow
    * RestartWorkflow
    * CompleteWorkflow

If incompatible workflow actions are passed to Amazon SWF then a fault/error event will generated which, if needed, can be handled using [workflow events](Workflow-events). Please see [error handling](Error-handling) for more details.