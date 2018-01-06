Scheduling of activities, timer or any other child element is powered by Dependency Flow (Deflow) algorithm. Deflow algorithm simplify the writing of complex workflow involving parallel execution branches and let you schedule elements when multiple parallel activities are finished executing.

Deflow algorithm work as described below:
1. When a workflow is started, schedule all of its startup items.
1. When a scheduled item is completed then select all its children to schedule next.
1. When scheduling an item make sure that all of its parent branches are inactive.
1. When a workflow item is causing the branch to be inactive then schedule the first joint item, down the branch, as described in step 3.

Above implementation of Deflow algorithm will work very well for many complex scenario, however you can customise any of above step in the workflow. Let us look at following example to to understand it better. Assume you have a workflow which schedule the activities as shown in below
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
* Activities C and D are scheduled when activities A and B a completed.
* If activity C is completed before activity D (or other way round) then activity E will not be scheduled because its other parent branch B->D is still active. Later on when activity D is completed, then activity E is scheduled because all of its parent branches are inactive now.

Let us understand the point 4 for deflow algorithm through examples. A workflow branch becomes inactive when:
* All of its items (activities, timer...) are completed.
* A workflow item (activity, timer...) is jumping down the branch after joint item. e.g. in above case if activity B or D jumps down after first join item (activity E) to either F or G and branch B->D will become inactive.
* A workflow item is not scheduled because "When" API is evaluated to false
* A workflow item has paused the execution of branch without keeping it active.


1. When jumping down the executing branch then try to schedule the first joint item as described in step 3
1. When an item can not be scheduled because scheduling condition is evaluated to false then try to schedule the first joint item as described in step 3 




