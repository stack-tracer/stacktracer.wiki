Capturing the stacktrace 

E.g. W3Wp Process
 
•	If only one w3wp.exe is running, you can run the command 

             D:\StackTracer_OnPremise\x64>Stacktracer w3wp

This  will capture 10(default value  is 10)  stack samples where each sample is 1 second(default interval 1000 ms) apart.

•	Using process ID:

Get the Process Id of the W3WP Process from Task Manager. 
 
 
 
Run the command :

To collect 10 samples of StackTrace with interval of 500 ms with a delay to start sample collection for process with  process ID 11564 will be : 

              D:\StackTracer_OnPremise\x64>Stacktracer 11564  /d 1  /s 10 /I 500
 
 



•	Open the generated StackTrace  Report file in Internet Explorer : 

           Here is the sample of the stackTrace Report generated as "635509490593526748.xml"
 
 
 



