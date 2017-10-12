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

     }
}