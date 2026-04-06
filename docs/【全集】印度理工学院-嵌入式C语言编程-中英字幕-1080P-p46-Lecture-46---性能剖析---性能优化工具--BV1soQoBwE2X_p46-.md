# 【全集】印度理工学院-嵌入式C语言编程-中英字幕-1080P-p46-Lecture-46---性能剖析---性能优化工具--BV1soQoBwE2X_p46-

![](img/5d568df90aceebad8da8ef967522668e_0.png)

![](img/5d568df90aceebad8da8ef967522668e_1.png)

The next topic that we are going to look at is so called profiling。

So what do we mean by profiling profiling basically refers to analyzing the runtime behavior of a program right as opposed to the compilation time behavior of course debugging also deals with the runtime behavior of the program in general a bug is not a bug until it actually happens at runtime。

 otherwise it is just a syn etc that you fix before the program actually runs。

Profiling on the other hand， not on the other hand profiling also is something that is very specific to runtime what we are interested in is can we identify certain classes of information。

Performance bottlenecks， why is a program running slow？Memory resource constraints。

 why is the program using up too much memory and then ending up either crashing or causing problems for other programs that are trying to run？

And at the end of the day， can we identify scope for improvement in the program itself？So。

 profiling provides。Answers to these important questions。

And what we would like to do is think of are there different ways by which we could answer those questions。

 where are the performance bottlenecks， where is the memory being used and so on？Now。

 one of the simplest ways of performing profiling is socalled instrumentation right where we literally sort of add extra code into a program a typical way by which this could be done would be something like this we would literally have something where I basically measure the clock at the start and the end of a given function that I want to profile。

and I can basically find out the time used in between right and this code will actually work I mean most operating systems have support for the time dotage header and the clock function which basically allows you to sort of translate time right find or measure the time between two operations now what happens is that there is there are lots of limitations on the measurement accuracy right how accurately are you able to measure time that has passed is dependent on the operating system its dependent on the way that the clock function works right and it's quite possible that you only have accuracy down to the order of microseconds or even worse might be milliseconds。

Keep in mind that for a processor， even something like the raspberry pi which is close to 1 gigahertz operational speed。

One microsecond is 1 thousand0 clock cycles，1 millisecond is a million clock cycles which is a lot of time a lot of things could happen within that time right。

So these measurements may not be all that accurate and more importantly you also have overheads due to this instrumentation code you are basically added extra lines over here which are causing changes in behavior。

Okay。So how do you sort of， I mean， but at the same time instrumentation is still a useful technique in order to get useful information about how long a program takes to run。

Now you could also add instrumentation code for a different purpose which is memory measurement right so for example you could have something which basically a function that checks the state of the heap or checks the state of the free memory available in the system。

And basically tells you okay how much was available before and after the running of a given function or you could even have it during the running of a given function sort of dump out information at regular intervals saying okay。

 this is how much memory is being used by the system how much memory is still available so instrumentation is not limited to timing although it is definitely one of the key areas that you do add instrumentation code for。

Another way of sort of getting information about a program is sampling right where what you do is you sort of periodically sample or record the state of the program right it could be either the just the program counter or it could also be some kind of internal registers that you have。

What sampling means is that you basically need to stop the program in some way possibly by having either a time or interrupt or something else。

 which then checks okay what was the last running code right what was the last program countervalue that was running before I interrupted it。

And this is kind of interesting because that is good enough to give you an actually a reasonably good flavor of how the program runs lets say that you are able to take a program that runs for one second。

And just interrupt it 100 times once every 10 milliseconds or so right and during those 100 times you basicallyly say okay。

 what was the program counter which function was it running in right that's actually enough information to tell you where the majority of the time was spent。

Now， obviously， if you only interrupt it 100 times in one second， that's。

The best granularity you have is that you know a program is doing something once every 10 milliseconds or so。

 there is a possibility that you end up missing a whole lot of events， right？

Having said that typically this is less overhead than instrumentation。

 you don't really have to go and modify your code， you could have some other kind of an interrupt based mechanism that allows you to do this sampling for you。

So one of the tools that exists on most Linux like systems is a profiler is called GProf。

 which is the new Pror which basically evolved from an earlier version program called just Prof which is the Pror right it uses a combination of instrumentation and profiling instrumentation directly by modifying the binary itself you don't need to change your code it actually goes in there and modifies the binary to add extra logic to it if necessary。

primarilymarily by means of sort of adding on extra different functions or linking in different function libraries。

 which already have instrumented code within them。It builds up something called a call graph and a call graph is essentially some kind of a connectivity diagram which tells you which function called which other function and it also keeps track of how many times this happened。

This basically allows you to estimate the time spent in each function and its descendants。

 which means that hopefully you'll be able to use it in order to identify bottlenecks in the code。



![](img/5d568df90aceebad8da8ef967522668e_3.png)

2。So the code that I have put up over here is just something I'm going to use as an example to demonstrate how GR could work。

 It's a completely toy example。 What happens over here is I've defined three functions function a function B and function C I have also declared some global variables count a count B and count C which as you can imagine are basically going to keep track of how many times each of these functions is getting called I also have another variable called count internal which we will see in a moment what it does。

So if you go look into count into function a， what you can see is that the first thing it does is increment count a。

 so you know how many times the function a got called。Inside a for loop。

 it prints out some message corresponding to the function A。

 and then if some condition on I is satisfied， it calls function B。And in this case， just you know。

 to make sure that the program runs a sufficiently large number of times。

 I'm calling it function B with i into i or I squared。

what does function B do if first increments count b to keep track of how many times function b got called。

It then runs another for loopbe where it calls function C。

Now you could also print out saying message saying that you are in function B。

 but the number of times that function B is going to get called is going to be significantly more than the number of times a is getting called which is why I would like to avoid it。

 I don't want to sort of be printing too much information it turns out that printing information makes things very slow。

Right。Function C is pretty much exactly the same keep track of how many times it got called and now also increment this internal counter out here right which is just basically running yet another nested for loop internally over here and just sort of incrementing so finally what I do is I just basically in my main function I call function a。

I then print out how many times a， B and C got called and also some value corresponding to count internal right。

Now， what do I do with this， I need to compile it and for compiling。

 I'm basically going to compile with。And set of flags called the Pg。

 which is basically the profile generation flag right once I have added this and I give it。

Prof Dary of course this is on a Linux based system again this is not directly relevant to an embedded system although a lot of embedded systems actually use Gcc as the compiler under the hood right so it is quite possible if you have an emulator or something that you might actually be able to make use of this。

I am showing this in the context of just regular compiler compiling code for an X86 processor。

 so this is just for demonstration， as you can imagine。So I've compiled the code。

 what happens when I run it？It starts printing a lot of information out。

 it takes a little bit of time， it basically shows how many times function a was called and so on。

The interesting thing over here is forget about what gets printed out or here this was printed based on how many times it ran through the loop right so it is not actually the function it was called that many times it more the value of I as I run through the loop。

The interesting thing is that is printing out information saying function A was called one time function B was called 20 times and function C was called 9。

880 times。If you go in there and actually look at the for loads。

 it should be possible to verify that this was， in fact the case。Interestingly。

 the number of times the innermost for loop is called showing up as a negative number。

Why is that I'll leave that to you to think about and make sure that you understand why that is the case。

But this is not the interesting part all that happened was I ran through some code and if you think about it what I have done by printing out count A count count C is some form of instrumentation I have added my instrumentation code that allowed me to find out how many times each function was called。

But that's it it only tells me how many times each function was called right what's more interesting is the fact that the profile was generated I can now run a command called G Prof。

Wwhich I give it the name of the executable that I ran which in this case was Prof and it also creates a file called g1 dot out。

 this is the default name of the file generated how did it get generated just by running this program dot slash Prof。

It automatically dumps out a file called G1 dotout。

Now running this is going to give me some kind of analysis。

 I don't want it to just run all over the screen， so I'm actually going to end up putting it into another file。

 which I'll call analysis。 textex。Okay， so now that's being created。

 let me open the file analysislysis。tex and actually look inside it， right？

Now there are a few things that you can see over here right right up front of course after a few comments that are there。

 you will see that it basically talks about a little bit of information about the code itself。

which basically tells you the percentage of time spent in each function。

The actual time that was spent inside the function。诶。

How much of the time was basically what's called the self seconds self seconds means that how much of that time was。

Actually， running that particular function itself versus how much of it was running other functions that were called by that function。

Now， as you can see from this one of the things that becomes clear is that it is basically these three the numbers。

 9880，20 and1 correspond of course exactly to the numbers that we printed out so in other words。

The counters that we added matched with what was actually counted by the system itself， right。

 It also kept track of how many times each function was called and arrived at exactly the same values that we did。

 which is good。 It's just sort of a sanity check。 right What is more important or more useful is this information about the time。

 which basically tells you that。Function C， function B and function A took a certain amount of time。

 of which C is the one where we spent the maximum amount of time the self seconds in other words was 5。

26 seconds。By comparison， function B and function A basically took zero time。

what does that mean it means that the amount of time taken for running function A and function B。

 even though function B ran 20 times the total time taken by it was so small。

That basically went below the sort of least count of what we are reporting。

Now this is useful information already， but what makes it even more useful is when we go down and look at this thing called a call graph。

And the call graph basically tells us this piece of useful information out here。

 which basically says that。This。Is the function？Let me just the colors。不同。In fact。

 without colors it is a little better， so the call graph is basically telling you a little bit more useful information what it says is。

😊，Out here you see that function C is at a different level of indentation than function B， right？

The way to interpret this is function C was called by function B。Okay。

Function C was called a total of 9，880 times。All those 9880 were when it was called from function B。

Okay。Did it function C by the way did not have any other children that is it did not call any other functions of its own right and but the time that it took was 5。

26 seconds across all of these 9880 executions of the function。Okay。

Let's go down to the next part which basically says okay， now let's look at function B。

ACoup of things one is it was in turn called by function a， that's the one above it。In turn。

 it called function C。So what we can see is that function b basically was called 20 times。

Its children that is function C in this case took 5。26 seconds。

Function B was in turn called by function a whose children took 5。26 seconds。

 which interestingly is the children of function A are of course function B and function C right function C is。

Sort of the next level， right the second generation。And of course。

 we can also go to the top level the main function where we can see that。

That in turn called function a which in turn called function B and the numbers all match up over here right so what is the purpose of all of this it basically tells you that in this case of course it was fairly straightforward I know that different functions are being called and I can even probably hand calculate how many times each one is going to be called。

If not， then if I want to add sort of instrumentation code to keep track of how many times a function is called even that is fairly straightforward。

 but the point is I don't need to add any of that extra code GProf by itself allows me to do this and not only that it actually does the analysis for me and tells me where each function got called。

Now this gets much more interesting of course when you have a given function that's called from multiple other functions right a varying number of times all of those would basically call up show up in the call segment corresponding to this code so in other words I would probably see something like function be executed a total of 20 times。

Out of which some number were because it was called by function a and maybe some other number was because it was called by some other function。

Similarly， I could also see that function B in turn had all of these other children child functions below it。

 which each individually took a certain amount of time and were called a certain number of times。

All that information gets extracted straight away， which means that at a quick glance you are straight away able to say okay。

 where is the likely bottleneck in this code which is the function that' is being called the most amount of time。

Which is the one that's actually taking the maximum amount of time to run。

Is it the function itself that is taking time or is it the children of the function that is taking that are taking time to run？

If so， should we do something about optimizing the child functions or the number of times that the child function is being called。

Or should we optimize the parent level function by itself。

 all that information can sort of be extracted by using this call graph analysis。



![](img/5d568df90aceebad8da8ef967522668e_5.png)

So the call graph analysis is this connectivity diagram and can be very useful in terms of knowing how a program spends its time。

你。There are other tools in fact there is a series of tools called vgri。

 apparently it's pronounced vgri and not vgri which is primarily sort of targeted at Linuxux and un like systems but。

Essentially， the purpose of it is to help with a whole lot of different kinds of bugs。

 right its capable of。Helping you to identify classes of memory bugs。

 threading related bugs where you have multiple threads that might potentially try to access the same variable or modify the same variable more importantly。

And also performance issues including things like how well is the cache memory of the system doing and so on so all of these different tools can be used right once again vgr is also something which is more or less specific to it assumes that there is an underlying operating system and then makes use of that in order to build the profiling information。

How does it work， it basically does something called dynamic binary instrumentation。

 it basically modifies the binary that you are going to run directly without requiring source code modification。

It also runs your code under some kind of a virtual environment which allows it to keep track of how the code is running and also do whatever extra counting is required。

If necessary extra instrumentation code can be added or function calls can be intercepted as necessary。

 and basically it does an analysis of everything that you have over here。

And the kind of things that it helps with can include memory errors which could include things like uninitialized memory。

 let's say that you have code where you have not initialized a pointer and are trying or initialized an array but are trying to access it without initializing。

Or if you have a memory leak， you have not freed a pointer after its last usage or you have an overflow。

 you try to write something into a part of memory that is not formally allocated to your program。

It could help you detect threading related bugs， which could be race conditions or deadlocks。

 you know sort of even understanding this is sort of beyond the scope of what we can look at。

 although we have seen the basic idea behind it when we looked at tasks in operating system or arts。

Performance issues are something that vgrin can help with it can basically tell you the time spent in different parts of the code and also more detailed information like how well did the cache memory of the system perform was there branch prediction enabled in the CPU and how well was it able to predict your branches and therefore how good is the performance corresponding to that？

And last but not least it can also help you with dynamic memory allocation find out how the heap allocated for your system is performing are you doing a lot of malloc and free kind of operations is there some way by which you know you could probably modify that is that ending up taking up a lot of time is it taking up too much memory what are the optimizations that you could come up with over。

So these are tools， GR vgr and so on that can be used in order to get a lot of useful information about the code that you are writing and using。

Now in the context of embedded systems， there are a few more challenges right as usual。

 one is that you have limited resources， which means that it may not even be possible to add extra instrumentation code。

 even something where you declare a new variable and say I'm incrementing this variable every time I run may become difficult if the total memory that you have is literally squeezing the limits of whats available in the system and that can happen。

嗯。Not just that adding instrumentation code can very often interfere with the actual running of the system it。

Makes it slower in certain parts， it makes it more deterministic in certain parts in short。

 it basically changes the behavior。And that can have an impact on the code that you are trying to profile in the first place。

The fact that many embedded systems do not have a full blown operating system means that certain tools like JePR of vgriine and so on are。

Unlikelikely to work directly because they very often need to hook into the libraries of the operating system。

And emrate systems also tend to have a lot of very small and fast functions。

 fast meaning that they are very short level functions。

 these just perform some small calculations and then exit。

 but they run those repeatedly a very large number of times。

Which means that a sampling based profiler could very easily miss the information that is present in those kind of functions。

So what do we do going back just like we did in the case of debugging。

 there is hardware support that is generally provided for profiling and given the fact that JtAG and singlewi debug have already been there just for the purpose of debugging。

 it makes sense to reuse those mechanisms for profiling as well。

They basically allow you to access internal registers of the CPU。

 you can actually halt a CPU and measure。Varous things that you could have counters inside which say how many instructions have elapsed since the system started。

 how many clock cycles have elapsed how many times have you accessed a certain part of memory all of those things could be tracked and you could pull that information out using the Jtag or single wire debug which basically means that you are using the debugging。

Mechanisms to profile your code and get useful information about the performance of the code。Now。

 once again， just like in the case of single wire debug being arm proprietary。

 many arm vendors or many microcontroller vendors provide their own custom debugging and profiling interfaces right so ST microelectronics would have their own support for certain kinds of counters and also the mechanisms for actually reading those counters or modifying certain status registers。

Most of it ends up being fairly specific to the individual CPUs that you are working with。

 the only way to get a thorough understanding is to take a particular CPU that you have chosen and understand fully what the debug and profiling capabilities of that system are。

They also in the context of embedded systems especially but also in other kinds of software。

 the idea of tracebased profilers is also useful so sampling based profilers pretty much do intermittent sampling of the system to find out what is currently running tracebased profilers take a slightly different approach they basically say as the system is running just record every single instruction that got executed obviously this generates a huge amount of information and can be quite hard to record or you know keep safe。

But especially when you are sort of bringing up a new piece of hardware for the first time this can be invaluable so even if you sort of have just a fixed length trace。

 let's say you store the last 1000 instructions that got executed。

And you have some mechanism whereby whenever there' is a problem you have a way of sort of interrupting or stopping the system。

 you can then go back and examine the last 1000 or you know 4000 or some n number of instructions。

And hopefully that will help you identify where the potential problems were。

So what is usually done in these cases is that you take hardware trace modules once again you combine them with the facilities provided by JA or single wire debug in order to dump this information onto the host PC or workstation and do the actual debugging or profiling out there so that you can then use that the capabilities of the host system。

To actually run more sophisticated analysis of your code。

Most CPUs also have built in performance counters， for example in many arm processors there is something called the data watchdog and trace counter right and literally you can just basically treat it it comes across as one of the registers that is present somewhere in the memory map of the system。

And usually the C compiler will have some kind of a hash define。

 this DwT cycle count that you can see over here is actually a hash define which is actually the address corresponding to this particular data watchdog and trace register。

By reading from it， which is basically dereferencing it using the star of the pointer what we are getting back is a cycle count which basically says okay this is the number of cycles since maybe the system started。

It or some other event happened so you can directly read the register it gives you the number of cyclists and in other words it makes the problem of finding time much simpler and much more accurate you don't need to worry about whether this is milliseconds or microseconds it is literally the number of clock cycles which is pretty much the most accurate measure that you can think of in the context of a CPU。

So to summarize the way to look at debugging and profiling is that debugging is sort of helping you with ensuring correctness of your program。

While profiling is more interested in the performance。

 so presumably you have finished debugging and you know that your program is working correctly。

Before you start actually profiling and improving the performance。

 although usually in practice it' is sort of a mix of both right you don't wait until you are sure that your program is completely debugged。

 you make sure all the obvious bugs and obvious problems are gone you start profiling and then very likely you encounter more bugs and iterate on this。

Uing good tools for this are crucial for especially in the context of resource limited embedded systems and a proper understanding of all the entire system and the tools that are available to you is essential to really be able to do a good job with the mechanisms that you have。



![](img/5d568df90aceebad8da8ef967522668e_7.png)

![](img/5d568df90aceebad8da8ef967522668e_8.png)