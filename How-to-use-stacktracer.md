[Download](https://github.com/stack-tracer/stacktracer/releases) and copy stacktracer to your machine



####Usage


**StackTracer : ProcessName|PID [options]**


`ProcessName|PID  : You can give .NET process name or Process ID `

`/D : Delay in seconds to before starting capture.This will give you time to reproduce the scenario which takes time(Default:0)`

`/S : Samples to be captured- Indicates number of samples to be captured. (Default:10)`

`/I : Interval between StackTrace samples in milliseconds (Default:1000)`

`/? : To get this help menu`

`When giving process name,don't specify the process extension exe.The output will be generated as XML file on the same folder where stacktracer is run from.`


**stacktracer w3wp**

`This command captures stacktraces of all CLR .net threads running in w3wp.exe process for 10 seconds.It will generate the output as an xml file in the same folder as stacktracer.exe.`

**stacktracer /s 20 /i 500 iexplore**

`Above command captures 20 samples where each sample is 500 milli seconds apart from iexplore.exe process.`


**stacktracer w3wp /s 60 /i 500**

`capture 60 samples for w3wp process where each sample is captured every 500 milliseconds interval`

**stacktracer w3wp /d 10 /s 60 /i 500**

`Wait for 10 seconds to take 60 samples for w3wp process where each sample is captured every 500 milliseconds interval`
