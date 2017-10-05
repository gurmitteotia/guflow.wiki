Hosting concept is very much specific to Guflow, not to Amazon SWF. In Guflow when you host the workflow it goes in execution loop and it executes following steps:
* Poll for new decision task on Amazon SWF
* Execute the returned decisions tasks against correct workflow
* Send the workflow response 