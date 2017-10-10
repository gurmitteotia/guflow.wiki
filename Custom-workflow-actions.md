By convention workflow execute certain actions on 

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
