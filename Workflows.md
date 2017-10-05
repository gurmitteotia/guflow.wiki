### Workflow
Workflow concepts is generally same either for Amazon SWF or for Guflow or for possibly your preconceived understanding. Generally a workflow represents the collection of steps which are executed in a specific order to achieve the objective. e.g. A workflow to transcode a video file, uploaded on S3 bucket, could be defined like below:

TranscodeWorkflow
   * Step 1- Download the video file to you local machine
   * Step 2- Transcode the video file to other format (MP4)
   * Step 3- Send transcoded video over FTP to a client
   * Step 4- Send email confirmation

Now you might think that you can create this workflow and implement these steps directly in your code without relying on Guflow or on Amazon SWF. Well it depends, you may be right in your thinking
 * if you implement both workflow and steps in same process
 * And do not worry about scalability and elasticity. 

However if you have the scenario where thousands of videos are coming in to your system and you want to reliably process/transcode them, then your custom build solution is not sufficient enough and that is where you need Amazon SWF and Guflow. Technically Amazon SWF are collection of REST APIs, you can directly program against them without Guflow but practically it is almost equal to hell to write complex workflows using Amazon SWF directly. Infact Amazon has created FlowFramework to program Amazon SWF in Java and Ruby language. So it is better you stick with Guflow when programming the Amazon SWF on .NET platform.
