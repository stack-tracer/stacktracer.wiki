If you know what is stacktrace and have used other debugging tools like windbg,please skip to section  [using timeline view](https://github.com/stack-tracer/stacktracer/wiki/analyzing-stacktracer-trace#using-timeline-view)

####What is stacktrace
Before looking at the stacktracer trace,please make sure you have understood the basics of [stack trace](http://en.wikipedia.org/wiki/Stack_trace) or stack backtrace 

> Essentially a stack trace is a list of methods / functions that a thread / the program is in at a given time.

The top most line in a stack trace is the method / function that the thread / program is "currently in" (i.e. currently executing), the next line is the method / function that is calling the method given in the line above, etc...

So for example, if I have the following code (in C#):

`void Main()`  
`{`  
    `MethodcallDB();`  
`}`  

`void MethodCallDB()`  
`{`  
    `AnotherMethod()`  
`}`  

`void AnotherMethod()`  
`{`  
    `MethodExecuteStoreProcedure1();`  
    `MethodExecuteStoreProcedure2();`  
    `MethodExecuteStoreProcedure3();`  
`}`  

when the above code is executing, following will be stack trace:

`MethodExecuteStoreProcedure1()`  
`AnotherMethod()`  
`MethodcallDB()`  
`Main()`  
`<some other system method might come here>`  

####Finding the method which is taking time

When we are executing Main() we see that it is taking 5 seconds in total:

if we take stacktrace a fixed intervals(every 1 second) ,we will have to check if the top of the stack is stuck on a particular method.If not top then look at the one below. Like this we have to find the most common function which is executing 

####Using timeline view 

when you open the xml file using IE or Firefox ,you will see 

![stacktrace view in IE](http://debugging.io/stacktracer%20ie.jpg)

> You may get one more prompt to run scripts in IE,allow this.

Please make sure you "allow blocked content" in IE 

![allow blocked content in IE](http://debugging.io/allowblocked.png)

> Once opened, you will get stacks from all the .net threads running in the process. To analyze hang, you should know some base functions where you can start looking

For e.g. if you have an aspx page in your application called Featuredproducts.aspx,you may find a compiler generated method like ASP.featuredproducts_aspx.ProcessRequest as shown below

![ASP.featuredproducts_aspx.ProcessRequest](http://debugging.io/getfeaturedproductsaspx.png)

once you find a method, it is vey easy

click on the filter icon to get only the threads with matching OS Thread ID from all the samples and verify which method is on top of the stack

![stacktracer filter](http://debugging.io/filter icon.png)

Hoila!!! You just found the root cause of you slow performing app(or at least a clue :) )