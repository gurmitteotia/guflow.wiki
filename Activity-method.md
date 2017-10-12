
1. Supports async model: You can write the activity execution method ysi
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
1. Supports "void" return type: It is equal to returning "Defer" response.
2. Supports any primitive/custom type as return type: Guflow will convert/serialize the value to string and return as completed response to Amazon SWF.
3. Support ActivityResponse as return type: This gives more flexibility and allows you return cancelled response.

Note: If an unhandled exception escape the activity execution method Guflow will convert to fail response and return it to Amazon SWF. However 