You can configure the Guflow to give you more information about its inner working. You have following two options:
1. Configure the generic error handler on host to log any unhandled exception
   ```cs
   var host = domain.Host(new []{new TranscodeWorkflow()); //It also apply to ActivityHost
   host.OnError(e=>{ Console.WriteLine(e.Exception); return ErrorAction.Continue;});
      ...
   ```
   You can read more about error handling [here](Error-handling).

1. Configure the logging to output its internal message. By default logging is disabled. You should enable the logging before executing any Guflow code.
   ```cs
   Log.Register(Log.Console); 
   ```
   You can also register the [custom logger](logging) if you wish to log the message to file.
  