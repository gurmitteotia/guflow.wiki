When a workflow process new history events, it takes action on them. These workflow actions are represented by WorkflowAction class in Guflow.


By convention a workflow executes as below:

1. On startup schedule all startup items (activity/timers)
1. On successful completion of activity/timer, schedule its children
1. In the end when there are 

- On activity completion schedule the children
- On activity completion complete the workflow when there are no children
- On activity failure, fail the workflow
- On activity timeout, fail the workflow
- On activity cancelled, cancel the workflow

Similarly
On timer:
*  fired, schedule the children
*  fired, complete the workflow when there are no children
*  failure, fail the worflow
*  cancelled, cancel the workflow

Guflow supports following workflow action, which can call in response to a event occurring in workflow:

1. **CompleteWorkflow**: It will complete the workflow immediately.
1. **FailWorkflow**: It will fail the workflow immediately
1. **CancelWorkflow**: It will cancel the workflow immediately.
1. **StartWorkflow**: It will cause the workflow to start execution from beginning. Unlike RestartWorkflow it will not close the current running workflow.
1. **RestartWorkflow**: It will close the current running workflow and restart a new instance of workflow in Amazon SWF.
1. **Continue**: It will continue the execution of workflow. It will schedule the children, if there are any, otherwise it will complete the workflow
1. **Ignore**: It means no action. It can be used to pause/stop the workflow execution or to ignore the event. You can pass the parameter to it indicate if workflow branch should remain active.
1. **Reschedule**: It will reschedule a given item (activity or timer)in amazon SWF again. This action supported only in the context of activity or timer events. It further expose the method to let you control number of times a item should be rescheduled or the interval between each reschedule.
1. **Jump**: Jump to particular item in workflow and start execution from there. While jumping to a target element, it ignore the "When" clause of it and simply schedule it. It let you jump to target element immediately or after a configured.
1. **Trigger**: It helps you in triggering the scheduling of first joint element the child branch of an element. This action is quite useful in supporting [Deflow algorithm](Deflow-algorithm).
1. **Default**: Return default action for a given a event. e.g. for activity failed event, default action is to fail the workflow, so it will return FailWorkflow action
1. **CancelRequest**: It helps you to generate cancel request for running workflows, activities and timer.
1. **RecordMarker**: It will help you to record a marker in workflow events. You can query all markers in workflow history events by query APIs.
1. **Signal**: It can be used to send signals to other running workflows.
