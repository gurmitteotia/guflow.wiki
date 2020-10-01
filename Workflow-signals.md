Guflow provides rich signal APIs built upon Amazon SWF signals. Guflow lets you use the signals for:
* [Human/Manual](Wait-for-signals) interactions.
* [Inter-workflow](Inter-workflow-communication) communication.
* Returning [ad hoc](Return-ad-hoc-workflow-action) workflow action.

You can send signal to a running workflow as shown in the following example:
```cs
   var domain = new Domain("learning", RegionEndpoint.EUWest2);
   var req = new SignalWorkflowRequest("workflow id", "InventoryUpdated");
   req.SignalInput = new {Product = "Mouse", Quantity= 100};
   await domain.SignalWorkflowAsync(req);
```
