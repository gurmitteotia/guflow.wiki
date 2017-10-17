Scheduling of activities, timer or any other child element is powered by Dependency Flow (Deflow) algorithm. Deflow algorithm simplify the writing of complex workflow involving parallel execution branches and let you schedule elements when multiple parallel activities are finished executing.

Deflow algorithm work as described below:
1. When a scheduling element is completed then select all of its children to schedule next
1. When scheduling an element (activity or timer), ensure that all of its parent branch are inactive
1. When jumping down the executing branch, then try to schedule the first joint element as described in step 2
1. When an element can not be scheduled 

Above implementation of Deflow algorithm will work very well for many complex scenario, Guflow allows you to customize all the step of workflows execution to cater for any of your custom requirement.

