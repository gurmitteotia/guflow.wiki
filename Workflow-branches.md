In a workflow you can schedule multiple lambda functions, activities or timers in parallel or in sequence according to your need. Set of "After.." APIs (e.g. AfterActivity, AfterLambda...) helps you to set up dependencies between lambda functions, activities, child workflow and timers.

**Example 1:**
Let us look at holiday booking workflow in which you want to schedule the activities in the order as shown in following diagram:
```
        BookRoom
           |
           v
        AddDinner
           |
           v
     ChargeCustomer
           |
           v
     SendConfirmation
```
Above described workflow can be implemented in Guflow as below:
```cs
    [WorkflowDescription("1.0")]
    public class BookHolidaysWorkflow : Workflow
    {
    
      public BookHolidaysWorkflow()
      {
        ScheduleActivity<BookRoom>();
       	ScheduleActivity<AddDinner>().AfterActivity<BookRoom>();
    	ScheduleActivity<ChargeCustomer>().AfterActivity<AddDinner>();
    	ScheduleActivity<SendConfirmation>().AfterActivity<ChargeCustomer>();
      }
    }
```
Things to note in above example:
* BookRoom is the startup activity because it does not depends on any other activity or timer. BookRoom activity will be scheduled when workflow started. 
* AddDinner activity will be scheduled after "BookRoom" activity as configured by "AfterActivity" API. 
* "SendConfirmation" is the last activity in workflow, there are no more children to be scheduled after it, hence workflow will be completed after "SendConfirmation" is successfully completed.

**Example 2:**
Let us now extend the above workflow to support the booking of flights as shown in following diagram:
```
        BookRoom            BookFlight
           |                   |
           v                   v
        AddDinner           ChooseSeat
           |                   |
           `````````|```````````
                    v       
              ChargeCustomer
                    |
                    v
             SendConfirmation
```

You can implement above workflow as shown below:
```cs
    [WorkflowDescription("1.0")]
    public class BookHolidaysWorkflow : Workflow
    {
      public BookHolidaysWorkflow()
      {
        ScheduleActivity<BookRoom>();
    	ScheduleActivity<AddDinner>().AfterActivity<BookRoom>();
    	
	ScheduleActivity<BookFlight>();
	ScheduleActivity<ChooseSeat>().AfterActivity<BookFlight>();
		
	ScheduleActivity<ChargeCustomer>().AfterActivity<AddDinner>()
	 .AfterActivity<ChooseSeat>();
    	ScheduleActivity<SendConfirmation>().AfterActivity<ChargeCustomer>();
      }
    }
```
Things to note in above example:
* BookRoom and BookFlight are startup activities and will be scheduled in parallel.
* Up to ChargeCustomer activity, there will be two parallel executing branches of activities.
* ChargeCustomer activity will be scheduled only when both AddDinner and ChooseSeat activities are completed, irrespective of their order of completion.
* After SendConfirmation activity is completed, workflow is marked as completed. 


**Example 3:**

Let us extend the BookHolidaysWorkflow further by including the user choice. e.g. some user my choose to just book hotels while some may book both hotels and flight.
```cs
    [WorkflowDescription("1.0")]
    public class BookHolidaysWorkflow : Workflow
    {
      public BookHolidaysWorkflow()
      {
        ScheduleActivity<BookRoom>().When(_=>Input.BookHotel);
    	ScheduleActivity<AddDinner>().AfterActivity<BookRoom>();
    	
	ScheduleActivity<BookFlight>().When(_=>Input.BookFlight);
	ScheduleActivity<ChooseSeat>().AfterActivity<BookFlight>();
		
	ScheduleActivity<ChargeCustomer>().AfterActivity<AddDinner>()
	    .AfterActivity<ChooseSeat>();
    	ScheduleActivity<SendConfirmation>().AfterActivity<ChargeCustomer>();
      }
    }
```
**Things to note in above example:**
1. BookRoom or BookFlight can be schedule together, if user has decided to choose book hotel and flight.
2. Only one of the activity BookRoom or BookFlight can be schedule, if user has chosen to book either hotel or flight only.
3. ChargeCustomer, in 1st scenario will be scheduled after AddDinner and ChooseSeat activity. While in second 2nd scenario it will not wait for activity which is not going to scheduled. e.g. if user has chosen to book just flight and not hotel then ChargeCustomer will be scheduled after ChooseSeat activity.

**Example 4:**
You can even schedule multiple child after an activity as shown in following diagram:
```
         DownloadFile
             |
     |`````````````````|        
     v                 v
  Transcode         Transcode
     |                 |    
     v                 v
 UploadFile        UploadFile 
     |                 |
     `````````|`````````
              v
         SendConfirmation
```
Above workflow steps can be implemented as follows:
```cs
[WorkflowDescription("1.0")]
public class TranscodeWorkflow : Workflow
{
  public TranscodeWorkflow()
  {
	 ScheduleActivity<DownloadFile>();
	 
	 ScheduleActivity<Transcode>("MP4").AfterActivity<DownloadFile>()
		.WithInput(_=>new {Format ="MP4"});
	 ScheduleActivity<UploadFile>("MP4").AfterActivity<Transcode>("MP4");
	 
	 ScheduleActivity<Transcode>("WAV").AfterActivity<Download>()
		.WithInput(_=>new {Format ="WAV"});
	 ScheduleActivity<UploadFile>("WAV").AfterActivity<Transcode>("WAV");
	 
	 
	 ScheduleActivity<SendConfirmation>().AfterActivity<UploadFile>("MP4")
			.AfterActivity<UploadFile>("WAV");
  }  
}
```
In above example for simplicity it is assumed that all these activities are executing on one machines. [TaskListRouting](https://github.com/gurmitteotia/guflow-samples/tree/master/TaskListRouting) sample shows how to configure the Transcode and UploadFile activity on the machine where DownloadFile was executed.

**Example 5:**
You can even schedule multiple branches in parallel without forking and joining. Suppose you want to execute following branches in parallel. I do not have any practical example for this situation :)
``` 
			     Lambda1	  Lambda4 
				|	   |
			     Lambda2	  Lambda5
				|	   |
			     Lambda3      Lambda5       
```
Then you can implement it as:
```cs
[WorkflowDescription("1.0")]
public class SomeWorkflow : WorkflowDescription
{
  public SomeWorkflow()
  {
	 ScheduleLambda("Lambda1");
	 ScheduleLambda("Lambda2").AfterLambda("Lambda1");
	 ScheduleLambda("Lambda3").AfterLambda("Lambda2");
	 
	 ScheduleLambda("Lambda4");
	 ScheduleLambda("Lambda5").AfterLambda("Lambda4");
	 ScheduleLambda("Lambda6").AfterLambda("Lambda5");
  }  
}

```
In above example two branches will execute in parallel and when both are successfully finished workflow will be completed. Amazon SWF [allows](https://docs.aws.amazon.com/amazonswf/latest/developerguide/swf-dg-limits.html) good number of items - activity, timer, child workflow to be in active state, which means you can have good number of parallel branches.


Workflow branch execution is powered by [Deflow algorithm](Deflow-algorithm). You can read more about it in next [section](Deflow-algorithm).