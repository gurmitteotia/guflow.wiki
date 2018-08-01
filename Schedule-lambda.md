Guflow allows you full orchestrate the executions of AWS Lambda functions. You can schedule the lambda functions as shown in following example:
```cs
[WorkflowDescription("1.0", DefaultLambdaRole= "lambda role to invoke lambda function")]
public class BookHolidaysWorkflow : Workflow
{
  public BookHolidaysWorkflow()
  {
     ScheduleLambda("BookHotel");
     ScheduleLambda("AddDinner").After("BookHotel");
  }
}
```
### Lambda role
Create a role, as described in this [article](https://docs.aws.amazon.com/amazonswf/latest/developerguide/lambda-task.html), and provide it either in WorkflowDescriptionAttribute or when starting the workflow. This role is needed by AWS SWF to invoke the lambda functions.

### Lambda input:

By default Guflow passes the workflow input to the lambda function however you have full control on what input to pass to lambda function. Following examples shows various ways to pass input to lambda function:

```cs
[WorkflowDescription("1.0")]
public class BookHolidaysWorkflow : Workflow
{
  public BookHolidaysWorkflow()
  {
     ScheduleLambda("BookHotel").WithInput(_=> new {CustomerName = Input.CustomerName});
     ScheduleLambda("AddDinner")
             .WithInput(l=>new {BookingId = l.ParentLambda().Result().BookingId})
            .After("BookHotel");
  }
}
```

### Error handling:
By default Guflow will fail the workflow when lambda functions is failed/timedout however you can configure it take custom action as shown in below example:
 ```cs
[WorkflowDescription("1.0", DefaultLambdaRole= "lambda role to invoke lambda function")]
public class BookHolidaysWorkflow : Workflow
{
  public BookHolidaysWorkflow()
  {
     //BookHotel lambda function will be rescheduled on failure. It will retry it for 2 times after which it will fail the workflow.
     ScheduleLambda("BookHotel").OnFailure(e=>Reschedule(e).UpTo(times:2));
     
     //AddDinner lambda will be rescheduled on timedout every time.     
     ScheduleLambda("AddDinner").After("BookHotel")
                               .OnTimedout(Reschedule);
  }
}
```
### Scheduling same lambda multiple times
ScheduleLambda API accept an optional argument "positionalName", which you can use to schedule same lambda function at multiple places in same workflow:

 ```cs
[WorkflowDescription("1.0", DefaultLambdaRole= "lambda role to invoke lambda function")]
public class BookHolidaysWorkflow : Workflow
{
  public BookHolidaysWorkflow()
  {
     ScheduleLambda("TranscodeVideo", "WAVFormat").OnFailure(Reschedule);
     
     ScheduleLambda("TranscodeVideo", "MP4Format").AfterLambda("TranscodeVideo", "WAVFormat")
                               .OnTimedout(Reschedule);
  }
}
```

