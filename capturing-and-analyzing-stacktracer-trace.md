
If you have already captured a stacktracer xml trace,please check out on how to analyze [here](https://github.com/stack-tracer/stacktracer/wiki/analyzing-stacktracer-trace)

###Downloads

| Version| | 
| ------------- |:-------------:| 
| standalone servers      | [download](https://github.com/stack-tracer/stacktracer/releases/download/v1.0/StackTracer.zip) | 
| Hosted environment(like waws)    | [download](https://github.com/stack-tracer/stacktracer/releases/download/v1.0/StackTracer_For_Azure_Websites.zip)| 

Once downloaded, make sure you uncheck the block stream from the properties.

![unblock stacktracer](http://debugging.io/unblock.png)


####Capturing the stacktrace 

E.g. w3wp.exe Process
 
•	If only one w3wp.exe is running, you can run the command 

             D:\StackTracer_OnPremise\x64>Stacktracer w3wp

This  will capture 10(default value  is 10)  stack samples where each sample is 1 second(default interval 1000 ms) apart.

•	Using process ID:

Get the Process Id of the W3WP Process from Task Manager. 
 
![w3wp.exe taskmanager PID](http://debugging.io/stacktracer%20taskmanagerview.png)
 
Run the command :

To collect 10 samples of StackTrace with interval of 500 ms with a delay to start sample collection for process with  process ID 11564 will be : 

              D:\StackTracer_OnPremise\x64>Stacktracer 11564  /d 1  /s 10 /I 500
 
 ![stacktracer command line view](http://debugging.io/stacktracer_command_%20line_view.jpg)



•	Open the generated StackTrace  Report file in Internet Explorer : 

           Here is the sample of the stackTrace Report generated as "635509490593526748.xml"
 
![stacktrace view in IE](http://debugging.io/stacktracer%20ie.jpg)
 

For how to analyze the trace, Please check [this](https://github.com/stack-tracer/stacktracer/wiki/analyzing-stacktracer-trace)

