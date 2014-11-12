If you know what is stacktrace and have used other debugging tools like windbg,please skip to section  using timeline view

##What is stacktrace
Before looking at the stacktracer trace,please make sure you have understood the basics of [stack trace](http://en.wikipedia.org/wiki/Stack_trace) or stack backtrace 

Essentially a stack trace is a list of methods / functions that a thread / the program is in at a given time.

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

following will be stack trace(or part of):

`MethodExecuteStoreProcedure1()`  
`AnotherMethod()`  
`MethodcallDB()`  
`Main()`  
`<some other system method might come here>`  

##Finding the method which is taking time

What we will have to see is **At different timeframe if same method is executing or moving to another method on top of the stack**

E.g.

when we are executing Main() we see that it is taking 5 seconds in total,if we take stacktrace a fixed intervals(every 1 second) ,we can see 


| 1st second| 2nd second| 3rd second|4th Second|5th Second
| ------------- |:-------------:| | ------------- |:-------------:| | ------------- |
|`MethodExecuteStoreProcedure1()`  
`AnotherMethod()`  
`MethodcallDB()`  
`Main()`  
| `MethodExecuteStoreProcedure2()`  
`AnotherMethod()`  
`MethodcallDB()`  
`Main()`  
|`MethodExecuteStoreProcedure2()`  
`AnotherMethod()`  
`MethodcallDB()`  
`Main()`  
|
`MethodExecuteStoreProcedure2()`   
`AnotherMethod()`   
`MethodcallDB()`  
`Main()`   
|

From the above stack sequence we can see that MethodExecuteStoreProcedure2 was executing for 2,3,4,5 th second and that is taking the time.Now we can concentrate more on the MethodExecuteStoreProcedure2 and what is is doing.

##Using timeline view of stacktracer trace.