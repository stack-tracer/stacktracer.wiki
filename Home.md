StackTracer is a console application for capturing [stacktrace](http://en.wikipedia.org/wiki/Stack_trace) from any .net process at fixed intervals.Stacktracer helps you to bring stacktrace of all .net threads running in your application to an easily viewable timeline format using xml and xslt.

### More details

[usage](https://github.com/stack-tracer/stacktracer/wiki/How-to-use-stacktracer)   
[How to capture](https://github.com/stack-tracer/stacktracer/wiki/capturing-and-analyzing-stacktracer-trace)   
[How to analyze](https://github.com/stack-tracer/stacktracer/wiki/analyzing-stacktracer-trace)    


## Supported runtimes

* Windows vista+/Windows server 2008+ with .net framework 4.0 client side profile installed
* works with any .net process targeted for .NET Framework 3.5/4.0/4.5

## Versions

* For standalone server (https://github.com/stack-tracer/stacktracer/releases/download/v1.0/StackTracer.zip)
* For running in hosted environments like windows azure websites(https://github.com/stack-tracer/stacktracer/releases/download/v1.0/StackTracer_Azure.zip)

Each version comes with specific exe for 32 bit and 64 bit. Make sure the bitness of stacktracer and target process match.

## Usage


**StackTracer : ProcessName|PID [options]**


` ProcessName|PID  : You can give .NET process name or Process ID (Default:W3Wp)`
 `/D : Delay in seconds to before starting capture.This will give you time to reproduce the scenario which takes time(Default:0)`
 `/S : Samples to be captured- Indicates number of samples to be captured. (Default:10)`
 `/I : Interval between StackTrace samples in milliseconds (Default:1000)`
 `/? : To get this help menu`

**stacktracer wpfapp**

`The above command captures 10 samples (a sample contains stack traces of all the .net threads running in the process at a particular point of time) from wpfapp.exe where each sample is 1s (1000 ms) apart`

**stacktracer w3wp /s 60 /i 500**

`capture 60 samples for w3wp process where each sample is captured every 500 milliseconds interval`

**stacktracer w3wp /d 10 /s 60 /i 500**

`Wait for 10 seconds to take 60 samples for w3wp process where each sample is captured every 500 milliseconds interval`


