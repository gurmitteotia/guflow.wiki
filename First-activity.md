To create a activity in Guflow you need to:
*  Create a class and derive it from Guflow.Worker.Activity class
*  Decorate the activity class with ActivityDescriptionAttribute with required version property
*  Implement execution method in activity to carry out the work.

```cs
[ActivityDescription("1.0")]
public class OrderActivity : Activity
{
     [ExecuteMethod]
     public ActivityResponse Execute(string input)
     {
         return Complete(new {Status ="OK"});
     }
}
```
By convention Guflow uses the class's name as activity name while interacting with Amazon SWF. However you can override it providing a value in Name property of ActivityDescriptionAttribute. In above example Guflow will name above activity as "OrderActivity" while interacting with Amazon SWF.

ActivityDescription has many other properties which are required to be present when scheduling activity. However Guflow (and also Amazon SWF) provides you the flexibility to supply them at different stage- either during registration or when you are about to schedule the activity.

In above example we are returning the activity completed response immediately. But in real scenarios you will carry out some work and based on its outcome you will return the response to Amazon SWF.

From an activity you can return following responses:

1. **Complete**: It will return the success response to Amazon SWF.
1. **Cancel**: It will indicate that activity is cancelled.
1. **Fail**: It will tell the Amazon SWF that activity has failed. By default activity covert any unhandled exception in "activity method" to failed response.
1.  **Defer**: It will not return any response to Amazon SWF but will help you to return from "activity execution method". This is useful in the case where you do not have response to return to Amazon SWF immediately and you rely on human intervention to return the response.