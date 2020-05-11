Execution of workflow branches is powered by what I fondly called Dependency Flow (Deflow) algorithm. Deflow algorithm simplify the writing of complex workflows involving parallel execution of branches. 

Deflow algorithm works as described below:

1. Schedule startup items(activity, timer....) when workflow is started
1. When a workflow item is completed then choose all of its children to schedule next
1. Schedule a item only when all of its parent branches are inactive
1. Trigger the scheduling of the first joint items, subjected to condition of step 3, when a branch becomes inactive

Above implementation of Deflow algorithm will work very well for many complex scenario, however you can customise any of above step in the workflow. Let us understand it further using through an example:
```
     A          B
     |          |
     C          D
     |          |
     ````````````
          |
          E
          |
          F
          |
          G
```

* In above workflow A and B are startup activities which will be scheduled in parallel in when workflow is started
* Activities C and D are scheduled when activities A and B are completed.
* If activity C is completed before activity D (or other way round) then activity E will not be scheduled because its other parent branch B->D is still active. Later on when activity D is completed, then activity E is scheduled because all of its parent branches are inactive now.

Let us understand the point 4 for Deflow algorithm through examples. A workflow branch becomes inactive when:
* All of its items (activities, timer...) are completed.
* A workflow item (activity, timer...) is jumping down the branch after joint item. e.g. in above case if activity B or D jumps down after first join item (activity E) to either F or G and branch B->D will become inactive.
* A workflow item is not scheduled because "When" API is evaluated to false. e.g. if  D is not scheduled because its When condition is evaluated to be false, then it will try to trigger the scheduling of activity E.
* A workflow item has paused the execution of branch without keeping it active. e.g. if activity D pause the execution on its completion then branch B->D will become inactive.


For step 3, Guflow uses following algorithm to determine if a branch is active or inactive.
   * Find the latest event in a branch.
   * If there is no event then branch is inactive.
   * If latest event is an active event (e.g. LambdaScheduledEvent) then branch is active.
   * If the action on latest event is schedule some item in parent branches then branch is active.
   * If the latest event is causing the workflow to wait for signal then branch is active 




