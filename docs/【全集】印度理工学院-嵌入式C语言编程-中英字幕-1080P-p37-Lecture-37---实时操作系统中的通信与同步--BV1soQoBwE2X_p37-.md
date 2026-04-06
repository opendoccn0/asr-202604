# 【全集】印度理工学院-嵌入式C语言编程-中英字幕-1080P-p37-Lecture-37---实时操作系统中的通信与同步--BV1soQoBwE2X_p37-

![](img/de820d5349e3e7cb0b9b5d11e38bb904_0.png)

![](img/de820d5349e3e7cb0b9b5d11e38bb904_1.png)

Okay， so now we have seen a scenario where there are multiple tasks that are executing on a system。

But an naturalal question that might arise is okay。

 this is fine if each task is just doing its own thing， perhaps it is performing some computation。

 but in general I want to communicate between tasks it could be something as simple as one task is responsible for reading data from a sensor。

And another task is responsible for maybe either logging the data to a network or to a file or to actually perform some computations and maybe actuate something maybe turn on air conditioning or something like that right you don't want everything to be in the same task if you did then you know the whole purpose of the art to is sort of defeated。

Instead of that。However， if I do have different tasks that are you know handling this。

 then how do I communicate between them？😊，And the basic problem is how do I share data between different tasks。

 both the simplest sort of approach could be。You know。

 just maybe use the same variable between two tasks。

 but we already know that you know the scope of a variable is restricted to the block within which it was defined right what that means is if I have one function and I have another function。

A variable declared in one function be used cannot be even seen in another function。

And that's part of the how higher will。Even though C is not a very high level programming language it is considered high level compared to things like assembly right and therefore one of the sort of actual benefits of C is scoping which means that a variable declared in one place is not seen by a variable in another function。

And as we have already seen， tasks at the end of the day are functions in C。系。

Now the only the variables that can actually be seen across functions are global variables which means that yes you could declare global variables。

 but then you potentially have serious problems that are coming in in particular which task is allowed to modify a variable if you are only reading from a global variable maybe it is not so much of an issue because the value doesn't change。

But if more than one task tries to change the value of a global variable at a point in time。

 you can actually end up with very strange scenarios where you things can even go seriously wrong。系。

Now。Having said that global variables are fairly common in embedded systems programming much more so than in regular。

C pro comes。And part of the reason for this is because all of the solutions that we have for getting around this problem of you know。

 having multiple functions trying to modify a global variable at the same time。All of those。

Introduce overhead and emird systems。Generally speaking。

 cannot afford the overhead that such things require。So。

 you tend to see global variables used quite a lot in embedded programs， however。

 it is still not good practice right if it is possible to solve the problem in a slightly different way that is always preferable。

Okay， so what's the alternator we need。We could sort of explicitly pass messages between different tasks and then comes the question of okay how exactly do we pass a message and what are the kinds of issues that come up there。

 we need to sort of synchronize we need to make sure that a message sent from one task actually is guaranteed to get to another task we also need to guarantee the order in which the different messages are sent reach the destination in the correct order and so on。

So there are multiple different solutions to this problem。

What we are going to do is look at one of them in a little bit more detail， right？

And this is basically a concept of something called a queue。

 which is a first in first out data structure。Now， it turns out that queuees are actually very simple to implement。

In a language like C， they essentially require some amount of contigious memory space and pointers。

And they can be implemented very efficiently。Now。The problem is you need to be careful about how to manipulate it。

 you need to have some extra check conditions to make sure the queue is not empty when you try reading from it and that it is not full when you try putting new data into it and so on right but as long as you provide function calls and say hey use only these calls in order to either push data into the queue or get data out of it right this can be handled fairly cleanly without too much of computational overhead。

And。By their very nature， they managed to guarantee that the messages or whatever is pushed into the queue will be pulled out in the same order in which they came in。

One thing， of course， that comes in over here is the fact that。A Q is an array。

 it has a certain capacity number of elements that it can hold。

 and if I don't choose that size carefully， I can run into problems such as buffer overflow which basically says that the Q。

Is full and I am still trying to write data into it and it can cause problems。

So lets take a look at an example of what code looks like over here right in the context of free arts you basically have access to directly a data structure called a Q or Q handle in this case and what it does is there is a function called called Xq send and another similar function called called Xq receive。

And what happens over here is that there is a producer task which once again is an infinite for loop all it does is it keeps writing data into the queue。

It basically prints what data it wrote and then waits for000 milliseconds。The consumer。

 on the other hand， what it does is it basically waits over here to receive data from the queue。

As and when it receives data， it basically consumes it。

And then it sleeps for one and a half seconds in this case right now if you think carefully about it。

 there is a problem over here what is happening is the producer is writing data every one second。

The consumer is only reading one data every one and a half seconds。

Which means that I should very rapidly and end up in a scenario where。The queue fills up。Okay。

 so let's take an exam， take a look at how that actually looks in practice when we try running code like this。

😊，So the code that we have over here you know once again uses aduino free Autos library。

 it includes the Q dotage header file。And as you can see over here， right。

 basically this is exactly the example that I had。What we do is in the setup。

 we also need to create the queue。Right。And in fact over here you might notice that this queue is actually a global variable right it is something that is being shared between the producer task and the consumer task right so you might wonder hey。

 we just said don't use global variables now why are we doing this？Now。

 this is a specific kind of global variable， which is actually。You know。

 being accessed only through specific functions， send and receive。

And internally there are mechanisms that you can implement mechanisms to make sure that you know the nondeterminism that comes about when we try accessing it can be mitigated to a large extent right but in general there are ways by which you could actually probably pass the queue itself as one of the parameters to the tasks but。

As I said， that basically adds overhead to what's going to get compiled and run。

So instead over here we actually declare it as a global variable and we use it inside both the functions that is used over here in the Xq send and also in the XQ receive。

😊，Okay， so what we do is we first create the queue out here and we basically say it can store5。

Inteigous。Okay。And then I create a producer task by calling the producer task function and the consumer task and start the scheduler okay what happens when I run this。

You can see or here that， you know， the produced is basically going once every second。

 if you look carefully， you'll notice that it's been going up once every second。

And after a while you will notice that the produced has gone up， it's gone to 10， 11 and so on。

 but consumed is lagging behind。Right。But let it run for a little bit longer and you should see that after a while this pattern sort of falls into place right the difference between what being produced and whats last consumed is always 5。

In this case， once again produced of 21 comes out only after consumed of 16 Why is that because the Q only had a size of 5？

And the point is what is actually happening over here is that even though we gave a task delay of 1。

5 seconds and one second over here， effectively the producer is being forced to wait。

 even though I want to produce one data every one second。

The very fact that the consumer is going to only consume once every 1。

5 seconds means that I have to slow down。I necessarily。

 if you look at actual time intervals at which this produced messages are coming。

 you will see that it' is actually coming out only once every 1。5 seconds。

Basically the exact same rate as what the consumer task is running because only when a new place has been created on the queue am I able to put in new data right we can easily see this by sort of you know increasing this or changing this number lets make it 10 for example。

And just you know to sort of see the result more quickly I'm going to reduce these numbers from00 to 100 right let's see what happens we run this。

As you can see of course it is running 10 times faster so I am just going to stop it but lets look at the pattern out here right only after I have consumed 35 can I now produce 35 after I have consumed 34 can I produce 34 in other words since I change the size of the cube to 10 the difference between produce and consumed has gone up to 10。

Okay。But what happens if we flip this around， let's say that。

The consumer goes at 15 milliseconds in other words， the consumer works fast。Right。😊。

That's all I'm changing right so now in this scenario when I run it。

I should see something quite different。And what we would anticipate is that now the producer is actually slow。

 whereas the consumer is able to sort of access their data fast enough right what happens is that every time I produce a number I immediately consume it。

So the fact that the queue had a size of 10 is now not relevant， I never fill up the queue。

So why would I even use a queue in this context perhaps I don't need to or you could have a really small queue but the point is queues are also very good at sort of handling any uncertainty that can come into this lets say that the producer has some uncertainty rather than just producing data every00 milliseconds if it produces data between 100 to 400 milliseconds or the consumer rather than finishing every 15 milliseconds maybe it takes time between 15 to 500 milliseconds to complete in that case I could actually end up with a scenario where having a queue might result in you know I need to have multiple things stored in the queue temporarily。

But most of the time the queue is essentially empty because as soon as I write something into it。

 the consumer reads it out and makes use of it。So what has happened in this context is that Im able to use the queue。

To transfer data from one task the producer to another task the consumer in a very clean manner right I guarantee that there is no sort of loss of information if there is something else and if the consumer is not ready to accept the data the producer will actually have to wait right this is called back pressure sometimes。

And that automatically sort of makes sure that things run at the right rate。

So that the processing can actually be completed。So this approach basically allows us to generate data using the producer。

 consume data using the consumer and what we have over here are so calledled blocking rights and res in other words。

 the producer is not allowed to write into the queue。If there is data already present in the queue。

There is also a possibility of having something called a non-blocking rate which basically says the producer priced to write if the queue is full the producer is not going to wait right it says going to go ahead and pretend that the writing happened and get the next data what happens data is lost but at the very least the producer by itself is not going to get stuck that can sometimes be important especially if the producer has to sort of you know give an acknowledgement back to someone else saying okay I received the data it might be that your consumer over here is not fast enough but you don't want the upstream the source of the data to actually face that back pressure。

And if that happens， you basically end up with a scenario like buffer overflow right and buffer overflow basically says。

系。Tried to write data， the queue filled up。Any other data that I tried writing into it got lost because it had overflowed the buffer capacity that was available。

So as we can see queuees are a very simple yet effective way of communicating data between tasks right they are not the only way by which I can communicate data between tasks in particular there are ways by which I might also want to have some。

Messages that need to be sent to multiple different tasks or I might have one consumer that needs to read from many different possible sources there are multiple different ways that are built up for handling that many of them are built on top of basic queuing structures right there are in fact custom applications like MqTT the message queue transport which can be used in order to actually allow multiple different components of an embedded system to talk to each other you can even have a scenario where one producer of data publishes information that multiple subscribers can then read from the way that works is the moment something is written into the queue。

The queue in turn triggers an event that is then sent to multiple different subscribers who might be interested in that particular data。

 either any one of them could pick it up or the data could also be sent to all of them broadcast to all of them so there are many variants on it the queue is the most simple and a nice clean way of managing communication between tasks。

So now that we have seen how we can communicate between tasks。

 the next question that might come up is okay that also means that we might want to know what is the time relation between tasks in other words something called synchronization I want two tasks to work in sync with each other every time some data is produced in one place。

I want to make sure that the second task also wakes up and is able to perform some computation and then。

You know， update the state of the system right and in particular I might also have a scenario where maybe two tasks are trying to use the same resource。

It could be a serial port for communication， it could be a network card。

 it could be a disc file that needs to be shared between two different devices right in each of those cases I have requests coming from multiple tasks。

And I need to sort of have some kind of a synchronization that says， okay， wait。

All of them need to stop at a certain point， one of them will be given the access。

 the others need to wait until this one has finished and then take over。So in order to do that。

 that's another important facility that operating systems need to provide。

And inter synchronization can be thought of as one aspect of communication。in general。

 one of the more common scenarios is for controlling access to shared resources and it's a form of signaling right it basically allows us to send a signal from one task to another it could be used in order to indicate that a task has completed。

Or it could be that certain data is available in a buffer and therefore you know do something with it。

 or it could be that hey I am done with using this resource。

 maybe somebody else can take over right but we need some kind of mechanism that we can use in order to signal this information from one task to another。

There are many different approaches used for this right and the one that we have seen so far is simply the cube。

Task1 just enquees information onto a data structure called a queue and task 2 as when it sees information in that queue it basically reads it and processes it right。

Now this works fine if all I want to do is communicate or push data from one place to another。

But there are a number of other things that could happen right and there are a couple of those in particular that Ill be talking a little bit more about。

There is something called a semaphore， which is used in order to。

Essentially control access to shared resources right what happens in semahors is。

 let's say task 3 and task4 have both of them require access to a shared resource。

Task 3 needs to explicitly give control of the sema4。To task 4 and then task4 basically takes it。

 perform something with it during that time， even if task 3 becomes ready。

 it cannot use the resource。So what happens is task4 eventually once it is done with its work。

 well have to give the S4 back。At which point maybe task  three or maybe someone else could in turn take over and say。

 okay， I will take the Se4 and as long as I am holding it。

Nobody else can right a special case of that is something called a mutics， a mutually exclusive。

Control variable， right？And what happens in the context of a new t that literally I have only one resource。

And only one task is allowed to access it at a given point in time。

 whoever needs to access it needs to be able to lock the resource so that nobody else can manipulate it at that point in time。

So a mutex in some context can be thought of as a special case of a sema4 right。

But there are a few other differences between them as well what we are going to do is just look at a very high level example of some of these once again。

 the exact detailed study of these things is。Can take you fairly deep into the theory of distributed system design right our concurrent system design。

 which is more or less beyond the scope of what we have here right now we are only looking at you know a high level understanding of what these things do。

Now。What exactly does a semapho do， it basically counts the number of times a particular resources acquired okay。

And if more tasks are waiting they wait for the count to come below the limit。

 an example of this could be something like and the way to look at it might be that you have three cashiers sitting at in a bank right and a queue sort of builds up right waiting for the cashiers now since there are three cashiers over there as and when one becomes free one person can go there but as soon as all three are occupied the next person in queue just has to wait。

But the moment one of the cashs completes their task that person exits from the cashier's counter and the next person can come in there you can think of that as sort of you know there is a semapho associated with each of these cashs as and when one of them becomes free。

It gives that samapho back or basically reduces the count of how many are active elements over there。

So， that。The next person standing in the queue can take that samapho。And basically say， okay。

 now I'm increasing it back to three in this case， which means that all the three cacheiers are occupied。

Now。There is a potential problem that happens when Im sort of incrementing or decrementing this count of the number of active resources right which is that in the process of you know between the time that I actually checked the value of the count and increment the count in between those it is possible that I got an interrupt which actually did something else and made one of the resources either disappear or it could be that something else actually took over and occupied that resource。

So there is a that is essentially what's called a race condition you are doing two things very quickly at least you think there you are doing them very quickly you check something and then you increment it but in between the check and the increment something else can happen and interrupt could happen between those two interrupt instructions。

That is where the notion of socalled atomic operations comes into the picture an atomic operation basically says the checking the value and incrementing it in other words I check whether it is less than3 and increment it all happen as a single atomic instruction。

Either I can check that it's less than 3 and do the increment and therefore nobody else can basically go and interfere with it at that time。

Or I check and find that it is three or more and therefore I can't do the increment at all and then I come away right it is guaranteed to be in one of those states and you can never have a scenario where you check。

And then you try to increment， but by the time you go there to increment somebody else has already taken over right that race condition is avoided by having an atomic operation。

These kind of atomic operations can be used in order to actually， you know。

 you can guard an entire section of code and say that。You know， the。

Access to a particular resource is completely locked。

During the time that this particular I put an atomic operation。

I lock a particular section of code or some kind of a data structure。

And say that no other part of the system has access to this data structure until I release that lock。

Okay。Semaphos are a specific case of a type of lock that can be used in such systems。

So let's look at a brief example of what a semapho type code would look like。

So the code that we have over here right is basically saying if you look at this setup。

It is creating four tasks， right？But if you look at it you will see that it is basically the same function name right the task name the resource user there is just one function out here right but its being called with different string tags so theres user 1 user2 user 3 user4 right and you can also see that it has created a semi4 which basically counts up to3。

now what exactly happens out here， each of these tasks。

 what they are going to do is that they are going to basically run an infinite loop right where。

It first tries to take the semaphore。If it was able to take the Sema4。

 it basically says acquired the resource。Right。It waits for a certain amount of time。

 the original code was just waiting for one second。

 but Ive sort of changed it so that it waits for a random amount of time right up to one second。

Then prints out saying okay this was the task name that I or rather it just prints a task name and it says release the resource and gives the semapho back the give would essentially decrease the count on the semapho take would increase the count on the semapho okay。

So let's think about what's happening out here I'm creating four tasks。

That are contending for three resources because my sapho can only go up to3。

So you could think of it as three cashiers at a counter， but there are four。

Users who are constantly trying to， you know get the attention of the cashier for some reason。

 right a more realistic example in the context of a computer system would be something like let's say you have。

a large computing system a database， but there are three database connections that are possible。

 but there are multiple different clients who are trying to connect or four different clients in this case right at any point in time up to three of them are allowed to connect if a fourth one comes it has to wait for at least one of them to free up。

What happens when we run this simulation right I'm just going to interrupt this and quickly run over what the code looks like what you can see is。

User 1 acquired the resource， user 2 acquired user 3 acquired right and at that point you can actually see that a。

I don't see user4 required。Right but all four of them were basically started at the same time。So。

 at this point in time what I can see is that three of them have acquired it。

 the fourth one is not allowed to acquire because there were the samapho has hit the count of three。

Now， after some random delay user 3 released the resource。

 this was random because the amount of time that they were delaying over here was random between up to one second the moment user 3 releases the resource user 4 acquires it。

RightBecause user one and user 2 already had access to it in this case。Now。

 the moment user 2 releases it， user 3 acquires it because each of these tasks is set up such that as soon as they release it。

 they go back and wait for you know， they once again try to do the sepho tick。

And if you look at what the tasks are actually doing。

 they are know being very busy over here they are trying to take。😊，And if that did not work。

 they immediately go back and stand in the queue right they are once again waiting over there。

 so they are sort of spinning around on that。This can be done more efficiently in the way that you know you don't necessarily use up a lot of CPU clock cycles to do this right you can basically wait for something to become free and then process it。

 but this is one way of handling it。The moment user 3 acquires okay or rather the moment user 2 releases it user 3 once again acquires it as soon as user 4 releases it user 2 acquires it so you can see that whoever was the last one to release is immediately going to be the next one to acquire。

After the next release so you have a release as soon as you release somebody else acquires it。

 but as soon as somebody else acquires it you are the one who is going to acquire somebody else releases you are going to acquire and this pattern sort of continues out here。

Okay。So semaphoes basically allow you to manage multiple。

Tasks trying to access a limited number of resources as we could see over there， right？

Now we also have a special case of a semapho in particular something called a binary semapho which is a mutex or a mutually exclusive access control。

 right？What you could have is that there is， let's say。

 one data structure that needs to be shared across multiple different threads。

Now each of them tries to lock the muex right so the muex is a variable it is something like a smapho just like you have a semapho take all of them there is also something called muex acquire lock right and if I am able to acquire the lock on this muex it means that thread2 and thread3 will just have to wait the moment I acquire the lock I protect and I can access the resource。

right and at some point in time I will release the lock at which point I will go back to whatever I am doing because I don't need that particular resource anymore。

 the next one that is trying to access this could potentially get access to the mutics and then go there。

Now the important thing is when you have a mutex like this it is not as though thread 2 and thread3 automatically go into a queue and you know are going to be given the access to the data structure in the order in which they came to request for it。

 they have to sort of keep waiting over there and as and when it becomes free they access it and do something with it。

And。There are many practical examples where this can happen when you have a single shared resource in a system right or you have log files or database connections with a limited amount of access。

Now all of these are so called locking mechanisms， there is also something called lock free mechanisms。

Where you don't need to block on a muex or SMmF。They rely on the availability of something called atomic operations and this basically means that they need some kind of hardware support for performing those atomic operations right now I am not going to get into the details of lock free mechanisms over here。

 but there are certain kinds of performance guarantees and progress guarantees that can be studied in these contexts。

In the context of embedd systems， they are actually preferable for resource constrain systems because you tend to get higher performance than a lock based system。

And it is also possible to completely avoid certain conditions like deadlock。

But they are also a bit more complex to implement。So it is a trade off right like with any other kind of engineering。

 this is also a trade off which says that yes， if you are willing to accept the slightly more complex type of code that results。

 you may be able to get better performance。And avoid the possibility of deadlock happening in a system。

we will not be getting into details on how these are implemented or how they work in this case。



![](img/de820d5349e3e7cb0b9b5d11e38bb904_3.png)