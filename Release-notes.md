[1.1.24](https://www.nuget.org/packages/Guflow/1.1.24)
   * Implemented the missing functionality of Reschedule timer for lambda. Following action was throwing exception before but it is fixed now.
```cs
  ...
  ScheduleLambda("LambdaName").OnCompletion(e=>Reschedule(e).After(TimeSpan.FromSeconds(3));
  ...
```
   * Removed ScheduleTimer property from Activity. It needs to be exposed in better way.


[1.1.20](https://www.nuget.org/packages/Guflow/1.1.20)
   * Implemented LastSimilarEvents API as per [ticket](https://github.com/gurmitteotia/guflow/issues/16)

[1.1.19](https://www.nuget.org/packages/Guflow/1.1.19):
   * Updated the signature of Domain.SendActivityResponse to accept TaskToken (breaking change)
   * Removed activity task token from all activity responses to ease unit testing (breaking change)
   * Fixed the recursion when calling CancelRequest.ForTimer("ATimer") inside Timer.OnCancel API.
   * Exposed properties on activity response object to ease unit testing. 

[1.1.14](https://www.nuget.org/packages/Guflow/1.1.14):

   * Now jump to a particular item (activity, timer, lambda) using Jump.To... API does not consider the When clause of target element.
   * Removed Timer.OnCancelled API and added Timer.OnCancel API. Later API is called before timer is cancelled.
   * Activity responses - ActivityCompletedResponse, ActivityFailedResponse and ActivityCancelledResponse now accept object to pass the information to SWF. Guflow serialized that object to either JSON (for complex type) or simple string format (for primitive type)
   * Expose Timer.IsFired() and Timer.IsCancelled api
   * Added Timer.FireAfter API to provide the timeout using lambda
   * Made constructor of ActivityArg public to ease the unit testing.  


[1.1.11](https://www.nuget.org/packages/Guflow/1.1.11):
   * Renamed:
       * ActivityCompleteResponse to ActivityCompletedResponse
       * ActivityCancelResponse to ActivityCancelledResponse
       * ActivityFailResponse to ActivityFailedResponse
   * Added Domain.SendActivityResponse method
   * Added extension methods- Result<T> and Result (returns dynamic object) for ActivityCompletedEvent and LambdaCompletedEvent
 


[1.1.10](https://www.nuget.org/packages/Guflow/1.1.10):
   * Included Guflow.xml to support intellisense. 

[1.1.5](https://www.nuget.org/packages/Guflow/1.1.5):
   * Implemented the support for .net standard 1.3