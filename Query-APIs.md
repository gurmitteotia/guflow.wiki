Query APIs let you query the workflow history events for various useful information. This information can be quite useful in taking custom workflow action. Query APIs are loosely grouped in to two categories:

1. **Workflow specific query APIs**: Using these APIs you can query workflow specific events and these are available in Guflow.Decider.Workflow class. Here is the list of APIs:
    * AllSignalEvents: It will return all the signals, this workflow instance has received.
    * AllMarkerEvents: Returns all the marker recorded in to the history of the workflow.
    * AllCancellationRequestedEvents: Returns all the cancellation requests, made to the workflow.
    * HasActiveEvent: Return true if workflow history has any active/live event for any of its children. e.g. if an activity is just scheduled but not picked up and completed by a worker then it means this activity is active.
    * StartedEvent: Returns workflow started event. WorkflowStartedEvent has useful information like workflow input and various timeouts.

2. **Workflow children specific query APIs**: Using these APIs you can query the status of any workflow child items. Some these APIs are specific to activity and timer while some common for both. Here is the list of available APIs:

    **IWorkflowItem.IsActive**: It is a generic APIs available for both timer and activity. It returns true if the timer of or activity is still active in Amazon SWF.
    **IWorkflowItem.AllEvents**: Returns all events for given workflow item.

 