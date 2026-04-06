# 【全集】印度理工学院-嵌入式C语言编程-中英字幕-1080P-p36-Lecture-36---实时操作系统中的调度--BV1soQoBwE2X_p36-

![](img/574ab3898396e448ff7560686bc7f971_0.png)

![](img/574ab3898396e448ff7560686bc7f971_1.png)

So now that we have seen how tasks can be created。Let's look at a little bit more detail on how。

Tasks get scheduled for execution。So the first thing is， you know。

 we want to understand this concept of multitasking a little better。

Multiitasking is basically the ability to simulate。

The fact that multiple tasks can run simultaneously。

And the reason I am sort of emphasizing this word simulator over here is because in reality I may not have multiple physical processor cores at all in my system。

 I could entirely be running on a single processor core。😊，But。

The processor typically runs at at least megahertz speeds and nowadays very common to have things in the hundreds of mehertz or possibly even gigahertz。

 even embedded small embedded processors。So when we have such a thing。

When a processor is working on a nanosecond time scale。

Foling a human being who cannot even sort of sense things less than tens or possibly even hundreds of milliseconds time skills means that between every you know。

 sort of。Reaction that the human can have， you could have millions of clock cycles being processed by the actual computer。

Which means that it could potentially do many different tasks by switching between them fast enough that the human being doesn't even know that such a thing has happened in the background。

😊，Now， there are two very important terms that come up in this context that are worth understanding。

One is called concurrency concurrency basically refers to the ability to run multiple different program units。

In different orders， right an example of that is shown on the right side over here with this diagram。

Basically， what it says is this what this picture is showing is that we have。

Concurrent execution on a single core system。Okay， we have two tasks， call them task A and task B。

And what we have is task A is executed for a certain amount of time。

 then I stop switch over and run task B for a certain amount of time。

Then I switch and again run task a for a certain amount of time finish it right so at this point in time task a has completed。

And then switch back to task B and complete it by this point。Which means that by this point in time。

 both task A and task B have completed。For as long as this entire time duration was。

 let us say in the order of a few milliseconds， as far as the end user is concerned。

 it looks as what they both happened at the same time。

I cant tell the fact that they were actually broken up into segments like this to me。

 both of them happened simultaneously。😊，Okay。Now this。Concurrent execution。

Even though I am using the word simulated this is not exactly a simulation。

 what I mean over here is that the appearance of simultaneity of two things happening at the same time is being simulated。

But what is actually happening is two different programs are running。

 two tasks are running and are completing within a certain。Time budget that I have。Okay。

 so concurrency basically means that it is possible to run this。In possibly different orders。

 it doesnt matter whether I run a first and then B first or B first and then a first or a part of a。

 then a part of B go back and finish some more of a。

 then come back and finish some more of B and so on right the order doesn't matter as long as I can complete both of them。

If I have such a property that this kind of concurrency is acceptable。

Depending on the applications that I have。Then it is possible for me to slice time up and basically do both of them in such a way that both seem to be running in parallel with each other。

 even though there is only one single processor code。Right。

Now this may not always be possible there may be scenarios where I actually have dependencies I have task A which may actually require reading some data from a network interface right actually performing a web request and getting some data and task B which is actually saving that data into a file until I have actually got the data from the network I can't do anything with the data I can't process it I can't actually do anything except okay let's not consider the example of saving to a file let's say that I need to perform some computation that involves all the data that is present in the file like let's say sorting the data right I cannot actually do that until all the data has now been received。

So if I need to do something of that sort， then I clearly have a dependency task A must be completed before I can get to task B。

If that is the case， then they are not concurrent。Tasks right I cannot execute task A and task B by slicing them up like this and sort of giving the illusion that they are both running at the same time。

Now。Parallism。Takes the idea of concurrency， in other words it requires concurrency between operations and then says if I have two physical processor。

I can actually run task A and task B at exactly the same time， overlapping in time。So this。

 if I take any instant of time I will actually find that there is some part of task A。

 some instruction of task A and some instruction of task B running on the two different processes that are physically available to me。

So， parallelism is sort of building on top of concurrency saying that yes。

 I have concurrency in my system and now I have two different processes。😊，Instead of trying to。

 you know fool the user into thinking that they are happening at the same time。

 why not actually run them together at the same time。

 so concurrency in some sense is more important from the point of view of the operating system。

 you need to know what tasks can be run concurrently。

Paarailism is something that is required for performance。

 it gives you the ability to do more within a given amount of time。Unless you have concurrency。

 having parallelism is useless， you cannot run two tasks in parallel unless they have the property of concurrency to start with。

So no。We get to the problem of we have concurrent tasks。

 how do I schedule them okay and the example that we looked at was basically you know。

 once again we have these two tasks out here。😊，Given the fact that they are basically going to sleep right the task delay has been called over here I can think of them as concurrent tasks right the task sort of starts does some work and then basically says okay now I don't have anything to do just go to sleep for a issue way。

Okay， so I can think of these as being concurrent tasks they are both sort of started out。

At the beginning I do not wait for task1 to complete in fact there is no notion of completion of this task right the task never ends so if I say oh I have to wait for task  one to complete before I start task2 that's it I am stuck over here I will never get beyond task1 and never even start on task 2。

But the point is because of the way that these tasks have been created and the way that they behave。

 they can actually operate concurrently， which is why when you run this you actually see the messages task1 task2 in an interleaved manner。

So， the task creation sets up two tasks and registers them with the scheduler。😊。

The individual tasks then called the delay functionality。

 which basically gives back control to the scheduler to allow other tasks to run。Now the scheduler。

 what exactly is it doing the scheduler's job， the scheduler after all is yet another function。Right。

And if you think about it what is happening is task create task create so task one starts it does something at this point in time it is going to jump into some part of the scheduler code itself。

And in that scheduler code， what the scheduler is going to do is it will have some kind of a list of tasks。

But basically say， okay， which ones are ready to run？Which one and ready to run means that， you know。

 their timer has basically expired so they are。You know， okay。

 I waited for enough time now the next time that you are free。

 please let me run is basically what the task is saying。If there is a task that is ready to run。

 it is going to go ahead and run that task either task 1 or task 2。

 if both are ready it will do them in some priority in this case both have the same priority thats fine it will just pick them in whichever order and run them。

And once both have run and both have gone to sleep。

 we come back into the scheduler now it see there is nothing ready to run。The scheduler also waits。

 it just sits there waiting for something to become ready。So。

 that is the job of the scheduler literally all the time it is going and looking at some kind of a list of tasks that are currently ready to run if there is something ready over there it gives control to that task waits for it to return control。

so the scheduler is also a piece of code a function just like any other function that we write。

 but which has very specific behaviors in terms of how it can jump right into the middle of a task which is some other function that has been executed partially so far。

Yeah。Timers are a very important part of this entire system right it' is one of the most common types of task or actually more importantly it's a type of event that is used in order to schedule tasks。

 right？In particular you could have something which is a periodic task。

 the examples that we saw earlier were automatically scheduled those are periodic tasks where after 1000 milliseconds or after 500 milliseconds the task basically says okay schedule me again。

系。Now we could do that in a slightly different manner where we basically say that you could have something called a time or callback。

And the way that that would work is we basically create a timer。😊。

And this would actually make use of the hardware timer peripherals that are present in most microcontrollers right remember that timer peripherals are sort of things that run independent of the CPU right the CPU doesnt need to actually count or add one to a counter there is actually physical hardware that is taking care of the counting behind the scenes。

So this function timer create is actually able to set up。Or once again。

 by going through the hardware abstraction layer and the device driver will finally be able to set up one of the hardware timers that I have in my system。

In order to basically wake me up after a certain interval， it's not visible on the screen。

 but it will probably be， let's say， you know， a few tens or hundreds of milliseconds。

And what this says is that know。As long as I was able to create such a timer。

 start the timer and basically every time that the timer sort of expires this function。

 the timer call back is automatically invoked。😊，And in this case。

 what would happen is every time that this duration expires， it would print out timer trigger。

 timer trigger and so on。Im not showing an example of this actually running。

 but you can actually write code like this and test it out。

Once again what happens is there is a task scheduler still there what the task scheduler does is it now sees the timer itself as a task that needs to get executed repeatedly and therefore it ensures that you know the functionality is already provided out there。

Right。And the timer in turn could be used to trigger other kinds of tasks as well right the timer could in general even。

Be considered as an interrupt， it could be used in order to generate and interrupt and as we will see later interrupts in turn can trigger the execution of certain tasks。

So， this figure is a sort of busy figure which shows you what the internals of a scheduler typically look like right the scheduler task right the。

Function。😊，Of the scheduler。It maintains some data structures inside it which are basically something called cus right a queue is something that we will be looking at。

More later in a different context， but for all practical purposes you understand you probably have a intuitive understanding of what a queue is as and when tasks become ready they sort of come and stand。

One by one behind each other in a queue。And what the scheduler does is it basically picks up a task from the queue and runs it。

so as you can see there are typically different cues with different priorities over here or you could have a single queue。

 but it is called a priority based queue which means that the highest priority task automatically comes to the front of the queue。

😊，Either way what the scheduler needs to do is typically in a scenario like this where you have multiple cues。

 what it would do is it would first check the high priority queue if there is anything on the high priority queue it will take out one task from that。

Run it on the CPU。Once this is completed or has given control back。

 it would go pick up the next task。And run that only when the high priority queue becomes empty does it go to the medium priority queue and start running tasks over there and only when this becomes empty and this is also empty does the low priority queue get to run。

RightNow， whether you actually explicitly have three different cues or you have a single queue with。

😊，Where high priority items automatically come to the front right which can also be implemented quite efficiently as a data structure。

 right both are different ways of approaching the same problem。

So this is the job of the scheduler it just basically needs to manage this queue。

 pick out the highest priority item that is currently ready and execute now that word ready is actually important over here there may be a lot of tasks in the system many of them may be waiting they may be waiting for a timer to expire or they may be waiting for some other kind of resource to become available which means that the items that are sitting in the queue are only the ones that are actually ready to go onto the CPU if they get a chance。

So that's all the scheduler has to do it has to first check whether the queuees have something waiting and then go and switch over to them and actually run that task its entirely possible that sometimes there may be no tasks waiting to run。

😊，In which case basically there is always something called an idle task whose job is just basically wait for a certain amount of time and it is usually the lowest priority task which means that any other task that comes along at any point can promptly interrupt the id or preempt the id task and take over instead of it。



![](img/574ab3898396e448ff7560686bc7f971_3.png)

Now there are several problems that come up in the context of scheduling， right。

 one of them is so called deadlock。And this can happen， for example， if I have two tasks。

One is waiting for input from a is waiting for some input from B。

 and B in turn is waiting for some input from A。You have a scenario called deadlock。

Both tasks are waiting for something from the other task and neither one is able to move forward。

How can this happen？It is essentially a bug right it is a problem with the code but these are bugs that are not easy to find there can be scenarios that can be constructed that become fairly complicated and difficult for to even analyze and say okay。

 is there actually a possibility of deadlock happening out here？系。

There is also another possibility called starvation this especially happens for low priority tasks what happens in starvation is that you always have high priority tasks that are taking up the CPU and therefore a low priority task never gets to run at all there is so much other work happening that the low priority tasks simply never gets a chance to execute。

This if this ever happens there could be multiple possibilities。

 one of them is that maybe your priority settings are wrong you should not be assigning such high priorities to so many other tasks or it could be that your high priority tasks have a problem because they are taking too long to execute。

Or it could simply be assigned that the CPU you have chosen is not powerful enough for the system that you want to run right it is not able to finish the high priority tasks fast enough to actually manage the low priority tasks。

Now， finally there is a very interesting concept called priority inversion which I am not getting into detail over here。

 but I would strongly recommend you read about it there is a very nice anecdote about the Mars pathfinder。

The spacecraft that was sent in 1997 by NASsA to Mars and that had a problem where actually every now and the system would just basically stop responding right and what was happening over there was that there was a low priority task。

That was blocking a high priority task because the low priority task had basically taken control of a resource。

The high priority task came and preempted the low priority task。

But the low priority task did not relinquish control of the resource。

Right now it was actually a bit more complicated than that what actually was happening was normally you could sort of get around that by saying that as soon as the high priority task comes a low priority task should also relinquish。

Control of the resource to the high priority task in between。

 there was also a medium priority task that was actually interrupting the low priority task so。

It's a。Somewhat complicated story， but on the other hand very interesting in terms of the kind of things that can go wrong when you have when you are trying to assign priorities to tasks so priority inversion is essentially a scenario where you have a high priority task and a low priority task both depending on a shared resource。

The high priority task gets to preempt the low priority task。

 but still gets blocked because it is waiting on the resource that has been locked by the low priority task。

Now this and you know various other kinds of problems with it are things that people have sort of identified as issues over time。

 there are recommended ways of avoiding such scenarios and of getting around these kind of problems so especially when you get into realtime programming with such systems it's important to have a clear understanding of the issues that can happen because of priorities in tasks and how to deal with them。



![](img/574ab3898396e448ff7560686bc7f971_5.png)

![](img/574ab3898396e448ff7560686bc7f971_6.png)