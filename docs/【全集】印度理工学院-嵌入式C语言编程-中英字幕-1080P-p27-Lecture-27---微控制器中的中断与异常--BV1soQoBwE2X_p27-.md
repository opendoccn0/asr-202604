# 【全集】印度理工学院-嵌入式C语言编程-中英字幕-1080P-p27-Lecture-27---微控制器中的中断与异常--BV1soQoBwE2X_p27-

![](img/1a0df690955a09af79e16abc490999f2_0.png)

![](img/1a0df690955a09af79e16abc490999f2_1.png)

Let's now look at a couple of。Interesting concepts that are very important for the overall usage of microcontrollers we are talking about encrypts and exceptions。

So what is an encrypt the idea is that you have a CPU that's doing its work what what work well it's fetching instructions。

 decoding them， executing them， modifying memory as requested by those instructions and so on right but there are external agents that are constantly poking the CPU it could be reset condition it could be some kind of a timer that you know is causing a particular pin to。

go high at regular intervals， it could be a communication。

 maybe there was something coming in on a U or some other kind of peripheral that needs attention that basically you know wants the CPU to look into it。

The important point is the kind of changes that we are talking about over here are asynchronous。

 the CPU cannot sort of predict ahead of time when they will come。More importantly。

 they may not even be aligned with whatever the CPU is currently doing at the moment it may not even be aligned with the clock that is being used inside the CPU in order to execute instructions it might come literally in the middle of an instruction that the CPU is currently performing。

ok。What is done in such a case is that we use we don't sort of just ignore them。

 we find that you know these kind of interrupts can actually be put to a lot of good use the simple way to do it is by writing some piece of code called an interrupt service routine right so what happens is that the normal flow of control in a processor is。

Program counter fetches instructions program counter increments fetches next instruction program counter increments fetch next instruction and so on。

 right unless you have a branch in which case program counter jumps to new location fetches instruction executes and so on。

But when you get an interrupt， you actually need some kind of hardware support that says， hey。

 hold on。Let me just save the present state of where we are right。

 just take the value of the program counter that we are at currently， save it somewhere。

Right either into a register or somewhere in the memory of the system。

And now do something corresponding to whatever interrupt came along， right。

 I need to jump to a new address because after all the only thing that a CPU knows how to do is fetch instructions and execute them。

So the interrupt that came along。Must also get translated in some way into a process by which I fetch instructions and execute them。

So what I'm going to do is say that a， if an interrupt comes。

Jump to a specific address corresponding to that interrupt。Right。Now。

 the point is there can be different kinds of interrupts。

And this new address to which I jump is something called an interrupt vector。

Why not call it an interrupt pointer， an interrupt pointer is probably a more accurate term given that we are using the word pointer for all other addresses。

In this particular case， historically， it is called an interrupt vector。诶。😊。

But the interesting thing is I can now have different interrupt vectors for different interrupts what kind of interrupts will I could have an interrupt which came about because somebody pressed a reset button。

I might have another interrupt simply because you know one of the GPIs。Went from zero to one。

I might have an interrupt because the UART received some data and decides that it wants to wake the processor。

I might have an interrupt because a time or peripheral sort of， you know。

 counted down some number and then decided to wake up the processor。

All of those come as different pins somewhere in the logic of my processor。喂。

Or through some kind of a mechanism called an interrupt controller。Either way， the processor。

 what it gets is it gets to know something called which interrupt actually occurred at a given point in time。

And if it knows the incorrect number。I can use a table， a lookup table。In order to。

Convert that number into an address which to jump。In other words。

 if I get a push button being pressed。I should go and do run a particular function instead。

 if it was a timer interrupt that came along， I should run some other function。

All of that can be handled very cleanly through the use of a vector table。For different interrupts。

 which just contains a set of pointers to which to jump and execute code。

This type of code is called an interrupt service routine。And。Plays a very important part。

 especially in the context of how microcontroller based systems are built。

Now there is one thing that you can do with interrupts。

 which is that there is a possibility to mask interrupts。

Masking is basically the equivalent of a do not disturb sign right it basically says the processor does not want to be disturbed by an interrupt I can either selectively or collectively disable interrupts I can either disable all the interrupt or I can say I don't want this kind of interrupt to come through。

but you have to be very careful when you use this kind of interrupt masking for the simple reason that there are certain contexts in which。

有。need some way of getting the processor out of you know some place where it is stuck so in particular things like a reset at least you should not be able to even mask right there should be some way by which you say that he you know。

This always has to be responded now a reset is slightly different it may not even be thought of as an interrupt as such you literally sort of force the program counter to0。

But。Another way of doing it is by using something called non maskscable interrupts。

 and many processor do have some way by which you can create non maskscable interrupts。

Not all of them， right there are a certain process that do not really have a notion of something called a non masksable interrupt。

 but it can be useful in different contexts。有。So far I've talked about interrupts right there is also another variant or a different related concept called an exception。

Now， an exception is something which is internal to the CPU。

 it's not something that's coming from the outside world。Examples of exceptions are， for example。

 when you do divide by0 or let's say you encounter an undefined instruction right the program counter points to a location in memory。

Loads that into the you know the decode logic of the CPU and the CPU can't interpret it it doesn't look like any known instruction right what should it do should it just ignore it and continue moving forward。

What usually happens in most processor is that it actually creates something called an undefined instruction exception。

Now， the primary difference between an exception and an interrupt is that exceptions are synchronous。

 as you can see from these examples， they are related to the instructions that are actually running inside the processor。

So they are synchronized with the clock the processor is working at。And in a lot of cases， you know。

 they are sort of internally generated。They are typically internally generated。Once again。

 exception handlers， just like interrupt service routines， are also software routines。

You could have some kind of an exception vector table， but you know。

 all that you need really is some way by which， given the exception。

 you should have some way of finding the。Function to be run。

 saving the present context and jumping to that function so that you know。

 let's say I have a divide by 0， either I can try to print out a message on the screen saying dont divide by0。

Or I can halt my entire system， or I can just you know ignore it and move on and say， okay you know。

 I encountered a divide by 0， I' am going to treat this as an infinity or not a number or some other way of dealing with。

All of those can be done。In software without requiring any extra hardware support。Now。Exceptions。

 as well as interrupts have a lot of commonalities effectively they are。

Exceptions right to the normal flow of control of the processor， right？Now。

 there is a possibility that more than one interrupt or exception can occur simultaneously and what I mean by simultaneously is not exactly at the same time instant。

 but possibly while one is being processed another one also comes along or。You know。

 because maybe the CPU is in some slow mode or something like that。

 two interrupts actually come close enough that it's difficult to find out which one came first。

now what do you do in such a scenario， do you just pick one and you know， say， okay。

 this is the interrupt that I decided came first。What is usually done is that you prioritize right and you figure out that okay maybe some interrupts like a reset or you know some kind of a non maskaskable interrupt is a very high priority。

Or I might decide that timers have higher priority than let's say you are。And by doing that。

 what we can do is we can either choose to queue up all the other interrupts and finish them one after the other。

 or I can just say that hey I'll handle the most important interrupts and possibly even just discard whatever remains after that。

は。In this context， the idea of nesting interrupts where while I am handling one particular interrupt。

 the next one comes along， that's also。An important concept to understand right and that brings in a notion of so called reentrant service routines。

 which basically says that while I am in the middle of a service routine and interrupt service routine。

 I may need to actually go in there and handle another service routine。

Not all interrupt service routines can be made reentrant。

 there can be scenarios where while you are handling a particular interrupt。

 if another interrupt comes along and you try to handle it。

 it can actually cause instability or you know cause the problem to cause the entire system to。

Behave in unpredictable or unknown ways or undefined ways， right？そう。

Creating ISRs that are reentrant is not by itself a trivial task it requires quite a bit of resource and state management。

 but it is very often required especially in the context of things like operating systems。

For now we are not really getting into how to write ISRs right at this point all that we are talking about is the idea of interrupts where they occur and why they occur。

and also a little bit about， you know， one particular piece of information that you need to keep in mind with regard to I services in general they should the response to this because of the fact that they are exceptional behavior they are not you know the normal flow of the。

System， the response to an ISR should typically be kept as short as possible。

You do not want to respond to an interrupt and then start running some kind of long computation that will take ages to finish because what that means is that during that time if another interrupt comes along you again have the problem with three interrant ISrs and more importantly the actual work that you are doing would never get done because interrupts typically。

Break whatever normal flow of computation that you are doing。

And you are unlikely to get back to it if you are going to take a lot of time in the IR itself。

Uually what is done in that cases is rather than trying to handle everything immediately as soon as the interrupt happened。

 you just sort of set some kind of action flag。In some kind of operating system table and say， hey。

 this needs to be handled， maybe you know， there is data coming in from the U。

 you tell the operating system。There is data setting somewhere in a buffer。

 go and fetch it and you know move it out into some safe location。

But the actual taking the data and copying it somewhere else maybe takes many hundreds of clock cycles so you don't want to spend that time inside the ISR right now。

 you will come back to it later when there is free time from something else。



![](img/1a0df690955a09af79e16abc490999f2_3.png)

So interrupts and exceptions are a core part of how a processor works， and in fact， as we go forward。

 well see that you know even the。Basic idea of executing more than one program of having some kind of an operating system that can multitask。

Requires you to have some support in hardware in the form of interrupts， especially timers。

So for the time being we are not really getting into the actual implementation of ISR code at some point we will be looking at examples of that as well。



![](img/1a0df690955a09af79e16abc490999f2_5.png)