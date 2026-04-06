# 【全集】印度理工学院-嵌入式C语言编程-中英字幕-1080P-p35-Lecture-35---实时操作系统中的任务--BV1soQoBwE2X_p35-

![](img/a7bb7aaa501bfbdea195a6ce6a364d8e_0.png)

![](img/a7bb7aaa501bfbdea195a6ce6a364d8e_1.png)

Okay， now we are going to dive a little bit deeper into the various different concepts involved in art starting with the idea of a task。

So， what exactly is the task we already saw that it is an independent unit of execution。

 sometimes these are also called threads。😊，And the way that we think about it is usually that there is a main thread。

😊，Similar to the main function in a program。Or it could be the main function in a C program whose job is to create or spawn other tasks or trends right so the word spawn is sometimes used which is basically to create so another way of looking at it right now once these tasks have been created。

There is automatically a scheduler also has to come into play somewhere we will look at the scheduler later。

 but the scheduler will be responsible for switching between the different tasks。

So what we have over here is what I'm。Showing is basically an example of what the code for。

Task like this for a simple program involving two tasks would look like。Now a couple of things。

 many of these examples are things that can be run on the walkway simulator if that' is intentional right so that you can also play around with it and see what happens。

诶。😊，Which means that interestingly enough you might notice that we don't have a main function instead we have the setup and loop that is used by the Ardueno type code of course in walkway you can also write regular C programs but for all practical purposes what actually happens is that the regular C program an Arduwineno type sketch is actually translated into a C program and not through any complicated process it is more or less just a preprocessor expansion that is done right using the C preprocessor we expand out this code into a full blown C program and compile it。

In certain ways， at least this is easier to understand。

But the interesting thing is that as you can see over here we are writing regular C functions or other c++ functions in this case。

 why am I saying c++ the main thing is that we make use of certain functionalities such as for example。

 the serial class。now if instead of this awin of freer， you actually included STdiio。

h and linked it with the regular functionality， you could use printf and that would work as well。

Right in the case of the Arduino getting print of working is a bit more complicated so we are not really bothering with that right now。

 what we are going to do is directly in the most cases just use the Arduino code but write our regular C programs and C++ programs and use them。

Once again， I want to emphasize that the C+ plus that we use in this context is。You know。

 just calling methods of classes， you don't need to know too much about what classes or what object orientation is in order to。

Use code in this manner， all that matters is there is。

You can think of it as astruct which basically has some data as well as some functions associated with it and you can call those functions and you are done right you have the behavior that is required for。

😊，Using this kind of object oriented programming。We are not going to be creating classes of our own for the most part。

Now， what is important over here given that we are using Rwin our sketch approach is that we don't have the main function instead we are using setup and loop。

And as you can see over here， loop is empty。😊，And in fact this is going to be a common feature in all the code snippets that weve be looking at we don't really have any functionality inside the loop function right everything is done in setup but if you look at what is actually happening over here。

The first thing I have done is to set set up the serial console so that I can print things on the screen。

But after that， I basically create two tasks。😊，And I start this scheduler。

So what does this mean right the exact sametax for x task create in this case is not something that you need to regularly readily memorize it is not a standard C function；

 it is provided in the arts header in other words it is a library function provided by someone else。

Which means that in turn the kind of parameters that are passed to this function right you will have to look up the API。

 the application programming interface documentation in order to know exactly what these parameters stand for I am not going to go into detail on those right now what is important is you can notice for example that there is one x task create with the word task1 which actually refers to this function task one out here。

Right。This string task one that we are using is something that is used for internal sort of housekeeping。

 if any error messages or debugging messages will use this word in order to show which task that error or the informational message came from。

The rest of these things are related to certain things like the stack。

 the amount of memory available to the system， the priority and so on。

 right which right now we are going to ignore。So if you leave aside all that。

 what you can imagine is happening is two tasks get created。what do the tasks do。

 a task as you can see is again a function， but it is an interesting type of function it basically seems to be an infinite loop。

😊，So what exactly happens inside a task？I print a message。And then I call this function we task De。

Okay， and the purpose of。A task delay is basically to sort of in some sense。

 give control back to the scheduler。Right。So， what is actually happening inside this task is that by calling this V task delay and this thousand divided by port tick is just a way of converting it into milliseconds so it basically says delay by 1000 milliseconds okay。

So what task one will do is it will print out the message task one。

And then effectively for all practical purposes， it is telling the scheduler， okay。

 I am done now wake me up after 1 thousand0 milliseconds。😊，Okay。So。This is something you know。

 you actually should pay attention to it。Normally if I exit a function right I return from the function at the end of the function I can return only at the end of the function in other words the for loop should have been completed and then I return from the end of the function。

And the next time I call the function again， I would start once more from the beginning。

If that was the case， why did I need this for loop petol out here？

So that is not exactly what is happening it's not that Im returning from the function。

 what is actually happening is that the present state of the function is still there in memory。😊。

The stack corresponding with the function is still sitting there in memory。

 There are parts of the overall system that still retain the state or the context corresponding to this task。

 its just that I have。Done sort of a branch or a jump from this back into the code corresponding to my scheduler。

Which in turn will jump back straight to this point， not to the beginning of the function。Okay。

 so when I return from the scheduler back into this task， I will be entering over here。

If I had declared some variables out here， those variables would have the values that were last set。

 not something new that I am writing out here。ok。What does task2 do。

 it is also an infinite for loop and what it does in turn is print another message and then goes to sleep for 500 milliseconds。

So effectively what you can imagine these tasks would do would be that you know one of them keeps printing out the message task one once every one second。

 whereas this one prints out the message task2，Twice every second or once every 500 milliseconds。

 right？And。This is important to keep in mind that they are not actually calling the function again and again from the beginning。

 the decision on when to wake up the task once more is determined by the we task delay which is set inside the task it is not determined directly by the scheduler the task tells the scheduler when to wake it up next。

The scheduler will then later say okay which task needs to be open up wait for that much time and then wake it up next lets take a quick look at how this would look when we actually run it in a simulator like walkway。

😊，Oh。So here we have the example that I showed you， right it。

As you can imagine write a very simple piece of code it just basically has the two tasks。

 it has set up， it has an empty loop function and if you look at the hardware side there is actually nothing connected because the only output is going to come on the serial port so all that I needed to do is initialize the serial。

So let's see what happens when I run this right as you can see the messages straightway start coming out as。

 okay， I'm just going to stop this。😊，Every time that there is a task one message。

 you can see that correspondingly there are two task two messages。

 then there is a task one message and two task two messages and so on。Right， and。

The reason why is because the periodicity is different right what if I change this， lets say to 800。

So， I have just let this compiled it with 800 and I let it run through for a little amount of time。

 it is not very clear but if you sort of go through and count the number of ones and twos that are there。

 you will find that they are actually in 8 is to5 ratio。Okay。Now we can do something better， right。

 we can actually go in there and I can declare。😊，Variable in each of these。

And print out the value of the variable。Increment that variable and I can do the same thing out here。

Yeah。And now we can start seeing that， you know， as it starts printing out the tasks。

 each time this should sort of make it a bit more clear to you。

Where exactly the thing is returning in otherwise I do not run this int count equal to0 each time I go back and run the task so it is clear that I am not restarting the task from the beginning I am just basically taking over from the last point that it ran。

And if we stop this at any point in time and we look at the numbers， for example。

 if I just let it run for a little more， you would have seen that this task2 would have reached the number 50 at just about the same time that task 1 was reaching the number 30。

Right。Something to do with the ratios in which these different interrupts the different delays are being called。

Can we exactly work out what should be the ratio and why these numbers should be coming out over there possibly there could be certain sort of secondary effects which come about because of the fact that the serial print itself is taking a few milliseconds right and certain amount of the code that comes over here itself could add up to a few milliseconds so even though we say 500 over here it is not that it's exactly running every 500 milliseconds it could be a little bit more than that。

So。The important takeaways over here， one is the fact that this count that I declare gets initialized once right at the beginning of the program and thereafter it just keeps getting incremented and printed out over here。

Whi basically shows us that every time I go through the for loop。

 I am delaying only by or rather I am returning back into that point in the for loop。

 I am not going back to the beginning of the task。And。You know。

 it's also clear that the task delay that we are putting in right the scheduler is handling things in such a way that。

Each of the tasks is being called at different rates depending on the amount of delay that you have requested from the task。

Okay， so we just saw how tasks can run when actually put onto a microcontroller and compiled and run。

So that also sort of tells us there are different states associated with the task。

 a task could be currently running。😊，It could be ready but waiting for CPU time。It could be blocked。

 meaning that it' is waiting for an event or a resource， it could be suspended。

 which is usually where it has been suspended by the application itself。

Or it could have terminated meaning that it had a fixed amount of work to do it completed the work and exited this is actually exiting the function right as opposed to getting back onto the scheduler queue and then getting executed again now this exact terminology is not fixed it depends on the OS you are working with it depends on the system you are trying to build but these are common terms that are used in the context of what we have seen so far normally we would say that while this printing is happening for example the task is in the running state but once it calls Vtask delay it is basically blocking on the timer event or it it is basically ready to execute but is basically waiting for the timer event to execute so that it can then be called again and can start running now would that be in a blocked state or a waiting state blocked is usually used in the context of things which are waiting for a resource so in this case it would basically be。

But the exact terminology and how it is used， it is more important to understand what is the sort of idea behind it rather than the exact word that is used in each case。

Now， this diagram over here。Looks a bit complicated but this is essentially a state transition diagram and understanding state transition diagrams is very important not just in the context of embedded systems in general for any kind of system design it comes up all the time in digital system design it comes up when in web applications it comes up in graphical user interfaces pretty much any kind of programming and pretty much any sort of reasonably complicated system that you are trying to design can be thought of as evolving through a a sequence of states。

Now in the present state a present scenario what we are talking about is these these states correspond to the states of a particular task inside an application right so I could for example。

 have a task creation。😊，After which the task goes into the ready state。And now。

Once the scheduler considers that the task is ready to run。

 it will transition it to the running state。Now， in the running state， multiple things could happen。

I might find that I get an explicit suspend or rather a delete operation coming from the scheduler or from the operating system。

Which basically means that the task is killed。It no longer runs。

 it basically is just removed from execution altogether， its memory is freed up。

 whatever it was doing is cleaned up and taken out。Alternatively， I might find that I get suspended。

And why would that happen that could be for example something where the operating system runs out of memory or something else and decides that this particular task need not run or the task might self suspend it might basically just go into a suspended state and wait for some other resume。

Even coming from the operating system in order to take it back to the ready state。

What is a usual series of transitions to while running， I might end up blocking。

Waiting for some kind of an event， it could be a time or event or it could be a resource like a availability of a network card or a U or a disk drive or something like that。

If it turns out that some other task is using it at the same time that I ask for it。

 I go into a blocked state。And from there as and when either the event occurs。

 let's say the timer expires or。The resource becomes available I go into the ready state。

I go into the ready state， I don't automatically go into the running state because it is quite possible that multiple tasks might have been blocked and might free up at the same event。

😊，They all go into the ready state and then the scheduler decides each one of them。

It can be sent into the running state one by one。So this diagram。

 even though it looks a little messy， is a good way of capturing the different sort of transitions within the life cycle of a task。

😊，It is particularly relevant in the context of a as or an embedded system because you really need to understand the different states in which the tasks can be。

 but this of course is valid of pretty much any operating system。As well。So task management， right。

 these are functions that are provided to you by the。

OS the libraries essentially right so the free arts libraries will provide a certain set of tasks for you to run。

And those tasks are basically things like， for example， the ability to create。A new task。

 those functions include creating a new task， which would basically mean allocating memory for the task stack。

Initializing the context， basically setting up any registers and so on and finally adding the task to the scheduler's ready list。

Okay。The in the context of free rs that function call is usually something called x does create。

The first argument to that is a pointer to the task function itself。which basically says that， okay。

 this is where the function has been defined this is actually。😊。

A pointer to a function and in C you can have pointers to functions， right？

Task name is a string that's used more for debugging and so on。

 you can choose what you want to give it over there。

You can also specify the stack size and even though it says words over here。

 it actually means the number of computer words， the number of usually4 byte values， right？😊。

There could be parameters past to the task in this case I am just showing it as null and something important or here is the priority right which is basically what should the priority of the task be in other words is it a high priority task or low priority task right？

😊，And this in turn will determine if two or more tasks become ready to run at the same time which one gets picked。

so it's important that you choose this carefully if you decide for whatever reason that you know responding to a person playing the next button on a music player is more important than responding to the brakes being pressed you could cause problems in the design of your car right so it's up to the designer to ensure that priorities are sort of assigned carefully there are certain ways by which there can also be automatic updates of priority let's say that a particular task has not run for a long time it could have its priority automatically increased to the point where it automatically starts to get a better chance of actually running on the system because otherwise you have the possibility that。

Very low priority tasks never get one。Now， just like we can create a task。

 we should be able to delete a task in other words。😊，Once a task is completed。

 we remove it from the scheduler's list so that it never comes back into the ready list。

We free up any allocated memory and if there were any resources that were being used by that task we clean them up。

 meaning that we sort of free up any structures or data types that have been allocated for that any memory that was used over there and allow the resource to be reused if necessary or if possible。

So， there are different ways of looking at tasks as well。

 some of them are the run once and exit which is for example what happens in the setup right there might be tasks that you just run once when you switch on the system right they basically do a lot of initialization setup and management and then they exit they never run again until you restart the system。

The forever loop is a very common sort of pattern that you come across in embedded systems。

 the examples that we looked at earlier where you basically had infinite4 loops right so the4 semicolon semicolon basically is the equivalent of a while1 loop。

Both of them do the same thing， they basically say that whatever is inside the curly braces after that or the next statement essentially or the next block is going to run forever。

😊，Now， what does forever mean？In the context of an operating system。

 it usually means that it does a certain amount of work and then it should call some kind of a task delay or basically go to sleep right because otherwise it is not going to give up control for something else to work。

And in certain kinds of operating systems we have what is called cooperative multitasking cooperative multitasking basically means that each individual task needs to relinquish control。

 it needs to give back control to the scheduler。right and by doing so it says okay I ran up to a certain point now I am done。

 I will take a break， let somebody else run and then I will come back later thats cooperative multitasking which if you can do it is actually very good because it。

Means that it can be done with a very limited amount of overhead each task just has to sort of pass control back to the main scheduler。

 which then takes care of eventually bringing control back to it。

But you he there things can go wrong， there might be bugs in programs。

 there might be other scenarios where a task does not relinquish control。

In which case we have what is called preemptive multitasking and preemption basically means that there is some other interrupt or a timer or some other schedule task which wakes up at regular intervals and is extremely high priority higher than everything else in the system。

Stops whatever is happening and basically says okay， you know。

 if something was running away out of control， I need to put a stop to it and make sure that others also get a chance to run。

 so the forever loop is fine provided that you usually sort of you know have some kind of a task delay to。

Give control back at regular intervals but。In certain scenarios。

 you might find that there are actually other application。

 other sort of timer based threads that have extremely high priority and make sure that things don't just run away out of control。

You could also have tasks that are completely event based。

 right which even sort of starting the task is entirely based perhaps on an interrupt。

And as we will see later， it's possible for an interrupt in turn to trigger a task and to basically trigger certain kinds of processing。



![](img/a7bb7aaa501bfbdea195a6ce6a364d8e_3.png)

![](img/a7bb7aaa501bfbdea195a6ce6a364d8e_4.png)