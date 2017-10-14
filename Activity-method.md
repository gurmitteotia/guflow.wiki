In activity method you will do that actual work. To create a activity execution method you need to decorate it ExecuteMethodAttribute.

Activity execution methods 
1. Supports async model: You can write the activity execution method 
```cs
public class OrderActivity : Activity
{
   [ExecuteMethod]
   public async Task<ActivityResponse> ExecuteAsync(ActivityArgs args)
   {
     //.....do your work
     await io.work();
     return Complete("result");
   }
}
```
1. Supports "void"/ async Task return type: It is equal to returning "Defer" response.
2. Supports any primitive type or custom type as return type: Guflow will convert primitive type to string and serialize custom type to json and return it is completed response to Amazon SWF.
3. Support ActivityResponse as return type: This gives more flexibility and allows you return cancelled response.

Note: If an unhandled exception escape the activity execution method Guflow will convert to fail response and return it to Amazon SWF. However 