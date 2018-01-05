Scheduling of activities, timer or any other child element is powered by Dependency Flow (Deflow) algorithm. Deflow algorithm simplify the writing of complex workflow involving parallel execution branches and let you schedule elements when multiple parallel activities are finished executing.

Deflow algorithm work as described below:
1. When a workflow is started, schedule all of its startup items.
1. When a scheduled item is completed then select all its children to schedule next.
1. When scheduling an item make sure that all of its parent branches are inactive.
1. When a workflow item is causing the branch to be inactive then schedule the first joint item, down the branch, as described in step 3.

Above implementation of Deflow algorithm will work very well for many complex scenario, however you can customise any of above step in the workflow.

1. When jumping down the executing branch then try to schedule the first joint item as described in step 3
1. When an item can not be scheduled because scheduling condition is evaluated to false then try to schedule the first joint item as described in step 3 




