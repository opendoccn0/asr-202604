# 【全集】印度理工学院-嵌入式C语言编程-中英字幕-1080P-p32-Lecture-32---嵌入式系统中的错误处理与调试策略--BV1soQoBwE2X_p32-

![](img/cb1c788d7eacd7bec8f3d103d722895e_0.png)

![](img/cb1c788d7eacd7bec8f3d103d722895e_1.png)

Now there are a couple of different aspects related to error handling and debugging that well also look at in a little bit more detail once again these are ideas that benefit from the understanding of design patterns。

The first question what do we mean by an error in the first place right any kind of wrong behavior in a program or a system right by wrong it could just be that it' is unexpected。

 it could be that it' is undefined right it may not be as simple as you know a calculator that says 2 plus 2 is equal to 5 it could be some other kind of behavior where you do not expect a system。

To perform a certain kind of behavior。So what's the problem， right with errors happening？

Emmbbedd software typically is long running， meaning that you have em systems which once you switch them on are expected to pretty much just work and work and work and restarting or you know resetting the system repeatedly or often or even at all could be difficult。

There can be safety critical applications， including things like nuclear power plant control and so on where。

Essentially resetting the system is not an option， right you don't have a choice。

 you have to have the system working correctly at all times。

And one of the things where error handling in the context of embedded systems is different than in traditional software systems。

Is the resource constraints， you simply do not have enough computational power or memory to waste on wrong behavior。

系。Now there are a few sort of highly desirable characteristics of error handling systems one of them is whats called graceful recovery right I mean if an error happens how do you sort of recover from it and still keep the system going in some way right the overall user experience what happens to the user who is actually trying to use a system right when an error does occur is a key consideration out here。

And not to mention that， you know， debugging and maintenance should be as easy as possible。

 you have to sort of design assuming that certain errors or errors could happen。

Try and minimize them of course， but if they do happen。

 how easy is it to debug and maintain the system and possibly fix it。There are no。

You can broadly classify errors into into these three different types compile time errors are things like you know syntax errors。

 type mismatches。Always preferable because you can catch them early and especially in embedded systems this is a key observation right they typically have a long run time you compile once you put it onto the system and then you forget about it it is just running all the time。

So， the difference between the amount of time spent in compilation versus in actually running is huge in embedded systems right so if you can catch something at compilation time it is always preferable。

Now， what that means also is that。If you end up developing your code in certain kinds of interpreted languages like micropyython or other kinds of things that are Italy or you know embedded JavaScript or something like that。

 where there is a certain interpretation component at runtime。

You could even end up with a scenario where certain fairly simple errors don't even occur until the system has been running for a while。

Whereas certain kinds of compilers， a C compiler or certain languages such as rust which are explicitly trying to catch as many bugs early as possibly。

 especially memory related bugs those kinds of things would benefit because they would avoid a certain class of bugs from ever happening at runtime。

 just by making sure at compilation time that certain scenarios cannot arisese。Now， ideally， yes。

 you catch your errors at compile them， but what if you don't， then you go to run time。

The kind of problems that you could run the encounter there a lot of them are memory related right when youre talking about the software it is largely memory related。

 it could be buffer overflows you could have。null pointer problems and so on right you could also have hardware errors。

 but that's actually a hardware failure thats it' is not always obvious that you can you know fix those in software。

 although the whole idea of sort of detecting a fault in hardware or detecting an error that arose due to hardware and recovering from the system without necessarily you know losing the entire system is also a very important part of。

Falult tolerant design。Right。Right now we are talking more about the software related error stem cells。

And finally， you could also have logical errors there are these are actual program logic right the functionality itself is wrong。

 it is quite。Possible that you know it occurs in some very hard to reach state of the system and therefore is not caught either at compilation or even during the initial testing phases right it might be that the system goes into deadlock under some specific kinds of conditions there are things like race conditions that can happen because of asynchronous events and the order in which they occur all of that can lead to certain kinds of errors。

So now how do we handle such errors right under a few different sort of suggestions on error handling in general。

One very common thing is the idea of an error return code right every function in general。

Ideally of course it returns a value that was actually computed in the function， however。

 in a lot of cases what you want the function to do is to sort of perform something with side effects in other words you are updating something in memory you are printing something out sending data or a network okay if that is the case then this。

Value that the function is supposed to return could be used by you as a return code， right？

A common convention in C is basically to say that if something returns0。

 then it's basically there was no error。Any non zero value that gets returned from a function call is typically considered an error。

哎。そう。It ties in with the idea of modular programming where you have function calls and you have return types C unfortunately does not really give you the ability to return complicated data types。

 there are other languages that actually make some of these things you know you can actually write code in such a way that the error return type and the actual return type can be sort of combined together and can give you some very interesting properties in terms of how you write the code but we are not getting into those details。

Right now， from the point of view of a language like C。

What you can do is return a simple error code a number。If it's non zero。

 it indicates some kind of an error。有。What this means is that once the function returns whoever called this function has to check that return value and decide okay。

 was it okay or do I need to actually go in there and you know check something based on this right？

And in certain circumstances， you might find that okay， if the read sensor failed。

 whoever called read sensor in turn has to propagate that error upwards。

 maybe all the way up to the GUY that' is actually going to display an error somewhere for the user to see。

It is very simple to implement also involves very low overhead， however， it can be ignored。

The number of times that， you know， we write C code where。B。

File star Fp and then Fp is equal to f open right file open function call and then we don't really check whether the result was actually null or not right it can happen。

 it happens all the time it shouldn't ideally be done but if it does the point is that you know the error return code can be ignored。

It can also lead to clutter meaning that you have a lot of different check conditions that you need to perform in order to see what happened。

 was there an error how do I respond to the sensor？

Another alternative is to have some kind of global variable which acts as a flag right so you have some kind of an error flag which is defined somewhere in your global variable space。

And you have functions that basically are able to set the error flag right and in other places you could basically check the error condition and say okay。

 if there is an error flag then basically you know。Don't do any work， So your main loop， for example。

 could just have one thing which says every time before getting into the loop。

 check whether there are any errors and if so。Do behave in a different way。系。

Now the problem of course is there could be multiple different people who are trying to write to that particular error flag which can lead to what are called race conditions。

 maybe one of them sets the error flag to 0 another one sets it to 1 and depending on the order in which these happened。

The system might not even realize that something went wrong。So。Eror flags are common。

Simply because they are easy to check anywhere in code。

 which means that for embedded systems which don't have a lot of memory space。

 right it makes your code a little bit simpler and probably easier to implement。Asertionions are。

Actually， something which ideally。Well， this is not exactly compile time but it is just something which basically checks whether a particular condition is satisfied or not right you have a concept of something called invariance when you are writing programs which basically say that this condition must always be satisfied it could be that let's say that you know youre measuring a temperature and you can straight away say that this temperature should never be negative perhaps because it's on the Kelvin scale right and you could essentially have a check an assertion that basically says if this value ever becomes negative it means something went fundamentally wrong。

哎。It can help in terms of catching errors early because it's fairly simple to put in there and from a compiler point of view all it does is it pretty much just makes the program crash at the point where the assertion fails。

😊，However， that also means that you don't really want to put it in production code production code。

 meaning that once you are actually deploying it out in the field， because if a program just crashes。

 it doesn't matter。What the error message was as far as the end user is concerned。

 they can't be sitting there， you know， debugging and finding out what's wrong with the system。嗯。

There is also the notion of exceptions， which， as we have seen。

 are related to the idea of interrupts， but are synchronous things that basically come in。

Software generated right so you could actually say okay actually create a communication exception perhaps because you know your communication channel didn't work right so you are not able to print something out but you throw this exception。

And maybe there's a fallback communication channel or some other logging channel or something simply to you know make an LED turn on。

 right， which basically makes it work。Now exceptions are not always available for example C by itself does not have a notion of exceptions but C plus+ does right so depending on the kind of language and how you are developing things you might find that exceptions are a good way to handle certain kinds of errors but they are in general more complex to implement and they also have higher overhead than the other methods that we have looked at。

There are many other kinds of techniques we have already discussed briefly the idea behind watchdog timers there could be certain things like fail safe modes。

 there could be redundancy where we basically have multiple different things checking and one of them。

Or rather maybe you know you could， for example， have three different systems performing a computation and if one of them goes wrong。

 it still doesn't matter the majority will win。This happens， for example。

 in space related applications where there is actually a physical chance of hardware errors giving problems and you don't want to get stuck because of that。

For communication you can have error correcting codes， self tests and diagnostics are used a lot。

 especially you know when a system starts up and boots up initially the point is that there are many different ways by which errors can be handled。

Ideally， you want to prevent the errors from happening。

Or you want to catch them as early as possible at compilation time。If they happen at runtime。

 you need to have some way by which they can be handled in a way that the is as easy as possible for the user to respond to。

So there are many strategies that you can use we can basically classify errors as either recoverable or nonrecoverable errors system level or module level what does that mean recoverable means that okay something went wrong but the system continues to operate nonrecoverable is what we would normally call a crash right the system just stops working and hopefully if you restart it it works you could have system level versus module level maybe your w-fi chip alone stops working whereas the rest of the computer continues to work。

Just you know， turning it off and on hopefully willll bring it back up。

Now that's as far as the types of errors that you have but what about what do you do with errors errors how do you report them right you might want to have some kind of logging mechanism which actually records that these kind of errors occurred if you are able to communicate with the outside world then yes you should ideally send out a message saying that something went wrong。

In certain cases， you might not really have that ability you might only be able to turn on a light right which basically says say something went wrong。

ok。And finally comes the recovery mechanism itself。One could be as simple as report and proceed。

 so that's basically for recoverable errors in the first place， right。

You might have what is called graceful degradation。

 let's say that your wfi chip stop working the rest of your system continues to operate until you decide what to do right are you able to restart the wfi alone without bringing down the entire system。

If that doesn't work， maybe you have to just restart the entire OS itself。And of course。

In a lot of cases， it turns out that the recovery mechanism finally involves some kind of a system level reset。

 either a partial reset of only the affected parts or a complete shutdown and restart of the entire module。

In many embedded systems， as far as possible you do not want to have full system resets。

 but there can be scenarios where you can't escape from it and that is the only option that you have。

So having looked at all of these other software design patterns。

 we are going to look very briefly at the notion of debugging we will be looking into debugging in more detail in the context of actually the kind of。

YouExtra hardware assistance that you can get for debugging。At this point。

 we are only looking at it from a high level point of view。Now this is an interesting picture。

 it's basically literally the first reported use of the word computer bug right this was a log book by。

Admiral Grace Hopper， who has been credited with at least you know。

 sort of popularizing the term bug。Although and you know this was literally a bug that was found inside a computer。

 in this case it's a moth right which had got into one of the vacuum tubes and or a relay and was basically preventing the system from working properly。

So as you can see， it basically says it's the first actual case of a bug being found right。That part。

 what is a bug in general and especially a bug in the context of an emrate system？No。

As we sort of know， bugs are errors， yes。They could also be， you know， some kind of。

Wrong behavior so in general， you know， whatever we classified as an error earlier。

Is faulty behavior right things that you don't expect the system to do。In general。

 any bug is bad news， right？But in the case of embedded systems。

 there are some features that make the presence of bugs much worse。

Those include the fact that you have very limited visibility into the system state right it is very difficult to add a lot of logging and debugging information in embedded systems。

系诶要。There are many systems that have a real time nature。

which means that you can actually end up with some kind of transient bugs things that occur once and then next time when you are trying to reproduce the bug you are not able to get that same behavior and you could have hardware software interaction issues so many of these of course do come up in general software but they are made much worse in embedded systems because of the fact that you are also dealing with a very constrained system。

 limited computing power， limited memory resources， limited communication abilities and so on。

So what are the strategies， right， what kind of things can we use in order to do some kind of debugging？

This simplest is you know some kind of a status indicator right and we have this。

LEs so one of the reasons why LEDs are you know so popular in the context of Em systems is because they are the simplest means of communicating information from the system to the user。

Right。You literally don't even have the luxury of a print or print of statement to actually send a message across all that you can do is have some kind of a status LED and。

You know， very often we are used to this if if one particular LED glows red。

 then it indicates something went wrong whereas the convention is you know typically if something is else is glowing green then that's good news。

 it means everything is working as expected these are conventions which make it easy to just at a glance tell whether things are working as they should。

Unfortunately it also means that there is very limited expressivity over here right you can't really convey a whole lot of information using one or even a few LEDs now this is an example from I believe the 70s or so right the digital equipment cooperation computer and you can see that there are a whole lot of LEDs put out over here which are all in some sense status LED they are indicating something about the behavior of the system。

Now that was required because you know those kind of systems had very limited kind of other communication abilities or at least it was expensive to add anything more than lights over there。

 so whatever debugging you can do by sort of interpreting the different lights that you have on the system you do that first and then you figure out if there is something else you need to dig deeper into inside the actual system。

Now printf based debugging right what exactly does printf based debugging mean。

 it basically means that you put in print F commands。

Or function calls right at various points inside your code。

And you could in fact you know take a function that you have written and break it down into steps right you do some amount of work and say send a printer of saying okay this much work was finished do some more work and then put another print of saying okay finish some more work right now why would you do this it is logging right it just basically gives the person who is writing and monitoring the code some information about what has happened so far right？

And it's a very simple and powerful way of debugging。

Those of you who have booted Linux systems from scratch would know that you know there are a whole lot of messages。

 the kernel messages that scroll past before you actually start seeing the system booting and the reason that' is done is because at the time that the system is starting up you have very limited access you cannot for example draw things on the screen。

 you can just pretty much print text onto the console or onto a serial port。

So those kind of debug information or just you know。

 any useful information tells you how far along the booting process the system has come。Once again。

 the reason why it's important is because you have very limited communication facilities at that point。

 you don't have a mechanism whereby you know， you can have a pop up。

screencreen coming pop up window coming on your screen telling you something went wrong because you don't have a screen yet。

 you don't have graphics on the screen okay。So this kind of printf based debugging is very useful。

 it is brute force right it just literally tells you where you are in your code。😊。

But it does require the presence of a communication channel。

And interestingly enough it can actually affect the timing of how things work in practice right and the reason why this works is a printer for example。

 could be sending data out along a U。Now just think about a Ut peripheral operating at 9600 bits per second。

 it means roughly 1。1 milliseconds per bit that is being transferred or per bit that is being transferred。

 which means that for one by of information， I take nearly1 millisecond。Now。

 one millisecond in the context of a CPU is actually quite a long time。Even with a 1 meHtz clock。

 that's nearly that's about 1000 clock cycles。And if you have a faster CPU like a raspberry Pi or something like。

 it could be hundreds of thousands， possibly even close to millions of clockiteitis。

For the time taken to print one character。If you print an entire string， right。

 it could basically end up being like millions of clock cycles that have passed。

In the time that the print statement completed。What that means is if there was a bug that was related to。

Events occurring may be too close to each other， just the fact that there is a print of statement introduced or there could make the bug go away or behave differently。

The sort of。A joke term for this is it is called the Heisenberg right based on Heisenberg's uncertain type principle but of course nothing to do with Heisenberg himself right the point is if you observe it or you try to measure it or you try to see what it is it disappears。

There are a number of other debugging approaches that we will also be looking at in more detail later in particular the whole idea of system level simulators right in a lot of scenario system level simulation can be cheaper than actually building and testing on real hardware so you first try to have a complete simulation of everything that you want to do。

Simulators also give you much better visibility you can record as many signals as you want in your simulation right the problem with simulators is they cannot model asynchronous interactions easily there are ways of doing it right or accurately so for example if there are timing related errors that are happening in your program it becomes very difficult to catch them through simulators because simulators have sort of predictable and repeatable behavior which may not be exactly what you want in order to catch the bug。

There are debuggs that actually involve hardware in the loop。

 what that means is they allow you to literally single step through each assembly language instruction in your code。

 or it could be through。The lines of code that you have written in a language like c right so you can actually say okay。

 go forward to this particular line and then stop。GDB is an example that we have already looked at in the context of C programming。

And similar kinds of things can be done。Where， you know you can directly run Gb with a connection to a piece of external hardware。

And use its connectivity in order to actually step through the code that's running on that external hardware。

There are a number of other things such as trace buffers， logic analyzers and so on， in other words。

 a lot of different tools that are available。To help with debugging and to identify problems with programs。

This is a very complex but important part of system level design and is something that we will be looking at in a little bit more detail at a later point。



![](img/cb1c788d7eacd7bec8f3d103d722895e_3.png)

![](img/cb1c788d7eacd7bec8f3d103d722895e_4.png)