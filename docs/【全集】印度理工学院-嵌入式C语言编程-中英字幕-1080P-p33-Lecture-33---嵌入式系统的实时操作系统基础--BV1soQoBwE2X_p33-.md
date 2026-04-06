# 【全集】印度理工学院-嵌入式C语言编程-中英字幕-1080P-p33-Lecture-33---嵌入式系统的实时操作系统基础--BV1soQoBwE2X_p33-

![](img/0c67b6d65543c0042f42e22669ad7e80_0.png)

![](img/0c67b6d65543c0042f42e22669ad7e80_1.png)

Hello everyone now we are going to look at one topic that is a slightly more advanced topic in the context of emed systems programming in the sense that you may not always need to use it。

 but when you do it turns out that it can really increase the capabilities of the kind of system that you are trying to design。

And what we are talking going to be talking about is operating systems with a specific focus on the so called real time operating systems。

So let's start by sort of trying quickly。Overviewing a quick overview of what operating systems in general are。

The first thing that we need to observe is that computers are resources and they also have resources that can be used so what do I mean when I say that computers are resources it means that。

We use them in order to accomplish certain tasks。In turn。

 computers have resources that then need to be managed and the kind of resources that we are talking about。

 the most important of course is just time。And what I mean by time is usually actually measured in terms of the number of clock cycles or the number of instructions that a computer can allocate for a given task。

So， in other words， the faster a computer is it means that within a given amount of time the more operations or instructions it can execute and therefore at least in terms of what a computer can do。

 the more work it can do， the more useful work it can do。But in order to do work。

 it needs to store data somewhere and that means that in turn the memory that is available to it is also a resource that we need to manage carefully。

In addition to that， there could be other kinds of resources available to a system。

 there could be storage which is basically maybe either flash memory or an external disk or some other kind of a file system。

 or there could be networks where you can communicate from one device to another。In other words。

 all the kind of peripheral interfaces that we have looked at so far as part of this course as being parts of a microcontroller based system。

Would be considered as resources and finally， of course。

 the power drawn by the system is itself a resource the more power you draw it means that the more heat you are going to generate。

 you need better cooling capacity and。Correspondingly， also。

 it means that the shorter the amount of time that you can run on a given battery supply because you consume more energy in a given amount of time。

So。To sum it up， computers have resources。And computers run tasks what are these tasks they could be something as simple as user interaction maybe waiting for a user to type in something on a keypad or perhaps move a mouse or touch a touch screen right and correspondingly showing something on a display it could be a seven segment it could be a single LED it could be a seven segment display it could be an LCD display or it could be a full blown active matrix Oid right the kind that you have in modern phones for example。

So， all of that would come under the category of user interaction in addition to that there are peripherals that need to be controlled some of these would of course be the human interaction devices themselves。

 but there could be other kinds of peripherals there could be for example communication systems there could be actuators。

 motor controllers and so on。And in general what they are doing is providing services an example of that would be a computer whose primary purpose is to basically listen on a network both and respond to requests pretty much most web servers fall in that category now we don't typically think of web servers as being embedded devices but they are as long as they are performing a relatively fixed function they definitely satisfy some of the criteria that we generally associate with embedded systems。

So the bottom line is you have resources and you need to execute tasks and。Taskks， use resources。

So what does that mean， It means that we need some kind of a manager， something that can。

Decide how these resources are split up and used across all the different tasks that a system needs to perform。

And that is where the operating system comes in。And it is important to understand that an operating system strictly speaking is optional。

 you do not need an operating system fundamentally you not you do not。

Absolutely require an operating system for a computer to work unlike for example a power supply if you don't have power the computer does not work end of story。

 if you don't have memory it cannot really do anything much right but an operating system in that sense at least is optional。

Because it is possible to write programs directly that execute on the computer and do useful work without using an operating system。

 however， an operating system provides a lot of different。

Cities that considerably improve the experience that you get when you actually use a computer。

So what exactly is an operating system？It's a program。

It is the first program that runs when a computer starts technically maybe not the first。

 it is usually what happens first is theres something called a bootloader which in turn loads up the operating system。

 but pretty much for all practical purposes it is the first thing that takes over the entire computer and then decides that from here onwards other applications if they are going to run on this computer will have to be loaded through this operating system。

So， what it does is it takes control of all the resources and provides so called driver functionality now what do I mean by take control of resources we already know how we could write code to interact with a peripheral。

Let's say it's a communication device like a U。😊，What we would do if we wanted to transmit data on it would be we need to write。

the byte that we want into a particular memory location or an address。

 similarly if we want to see if we have received any data。

 we could monitor one of the control registers to check whether data is present in the UR buffer and if it is we could read from another address to get the data into the system and actually process it。

Now imagine that you wanted to somehow have two different programs that are communicating with the same you are at a given time。

How do you decide who gets access to it right so managing this deciding which program gets to access which part of the computer at which point in time is something that an operating system does。

Which actually brings us to a very important role of an operating system how many tasks can run on it at a given point in time？

And it is important to understand that older operating systems were fundamentally single tasking。

 even something like MS Dos， the disc operating system that Windows in turn is based upon or builds upon。

Was。Essentially a single tasking system right at any given point in time once you start a new program you would load that program and the operating system would just transfer control over entirely to the program and the program had to exit for you to get back into the operating system and then continue doing other things with it so that was that there are in another words single tasking programs but they have limited usage because as you can imagine if I can run only one task at a time on a computer it better be something that is actually making proper use of what the computer can do。

The alternative is multitasking right and。Here is where an operating system actually plays a very important role because ultimately what happens is。

You are trying to run multiple tasks。In such a way that the user。

 the end user who is actually making use of the system。

Thinks of it as though all those tasks are actually running at the same time。

But you only have one computer， one processor in there。

 maybe you have two or four depending on the number of cores。

 but even that is a relatively recent evolution of computing power， right？

It is entirely possible with a single processing core to give the illusion that your system is actually doing multiple things at the same time。

And that is handled by the operating system， basically what it does is it sets up some kind of a timer based approach where after a certain amount of time。

 the operating system comes back into action， takes over from whatever program is currently running。

 puts it aside， just freezes or its present state， switches over to another program。

 lets that run for a while， stops that， switches over to another program and so on。

By doing this sufficiently fast and by sufficiently fast it only has to be fast enough to fool human beings it can give the illusion that things are actually running all of these programs are actually running at the same time and it turns out that computers today are so fast that giving that illusion is not very difficult for them。

So that's where multitasking。Comes in multiple tasks are running on the same processor at a given point in time except they are actually time sliced right they are slightly offset in time。

 they are not running at exactly the same instant； they are running one after the other but fast enough so that for all practical purposes they seem to be running at the same time。

Now， what that means is that there could be multiple devices that try to write to the UA the serial port or try to draw things on the screen the operating system manages those resources for the computer。

Now。What most of us are used to is a general purpose operating system right these are things which need to operate in varied environments。

 they typically have significant amounts of computing and memory resources。

And the primary focus here is on user experience because it's a user facing operating system。

So when you use Microsoft Windows or Mac or a Linux desktop environment。

 you are interacting with an OS and an environment that has been tuned for。Usage by a human being。

 right？And apart from that， they also provide you with a number of resources for development。

 you could write programs， you might be able to you know create your own programs or programming environments right and also share all the resources that are available on the system along with other programs that are running on into the same time。

 and possibly even with other users who are logged in remotely at the same time。

Examples of this of course， that most of you might have at least encountered at some point in time so far would be Linux。

 the MacOS which runs on Apple based systems， Windows。

 which is on the majority at this point in time of at least the Intel based pieces and slowly moving towards arm based laptops as well。

And apart from that， pretty much most of you would have encountered either Android or iOS as phone operating systems。

Now these are in a slightly more niche category right they are general purpose in the sense that they have all of these characteristics of general purpose operating systems。

 but they also have certain characteristics which specialize them for the usage context in which they are primarily seen right which is for communications devices basically phones。

So there are some aspects of real time operating systems， as we will see later。

 that also come into play in phone or the phone type operating systems。

So with all of that in mind so far， we talked about general purpose operating systems。

Emird systems have more specific requirements what are they typically they have limited hardware resources。

There is a limited number and type of processes that are going to run on these systems and what I mean by that is you are unlikely to run a spreadsheet and a browser and video player and games all at the same time on an embedded system there might be embedded systems that are designed for that but typically it would either be just for playing games or just for browsing the internet or maybe just for making phone calls or at least that would be its primary purpose you do not normally expect that the user could switch between any of them at any point in time。

But the important requirement for many of these systems is。

Real time response right and what real time response means real time is usually is very often confused with fast real time does not mean fast all the real time means is in a deterministic and reasonable amount of time and fixed amount of time。

In other words there will be a deadline associated with whatever task is being performed or whatever request is being sent。

 and it is important that the deadline is met that is what real time means the deadline by itself could be milliseconds or possibly even seconds into the future。

But if the deadline is violated， it means potentially catastrophic failure of the system。

 something going seriously wrong。Right。It does not necessarily mean that you have to finish things within nanoseconds or microseconds so in that sense it does not necessarily mean fast。

But you do have this requirement there are critical tasks。

 they have deadlines and the deadlines have to be met。😊，Deterministic behavior is highly desirable。

 in most cases it is mandatory， in some cases it may just be put on as desirable。😊，For example。

 if you press a button on a TV remote control， you do want the channel to switch。Immediately。

 but on the other hand， if there is a delay， it's not the end of the world， right。

 you are not going to sort of。The run and say this is a catastrophic failure。On the other hand。

 when you press the brakes of a car， you expect the car to respond immediately by slowing down if it does not。

 it could actually be catastrophic。系。Now。The flip side of having realtime response is that in general such systems may not need to deal with arbitrary programs you can sort of have restrictions on the type of programs that are even allowed to run on your system you could put extra constraints on it and say unless the program actually satisfies these requirements it won't even be allowed to run on the system you have more control over what gets to run on it。

So， with all of that in mind we can think of what a real time operating system might look like and here the primary purpose of the operating system remains the same it is managing resources but the focus is going to be on predictable timing behavior。

😊，The the design of a artos right a real time operating system emphasizes determinism。

 predictability and reliability determinism meaning that things are going to happen。

Pretty much as expected， right you are within a given amount of time。

Predictability means that you are able to predict in advance what the response is going to be。

And reliability means that every time you do a certain set of actions， you get the same behavior。😊。

So all of these are sort of requirements they are obviously interrelated right reliability and predictability for example sort of go hand in hand determinism is again something which for example。

 in a regular operating system you may not。Guarantee determinism and what that means is that there could be scenarios where depending on the order in which a mouse and a key are pressed you could end up with different behaviors so all of these what the artist requires is there should be some way of guaranteeing these kind of properties at least in the majority of cases and if it is not possible to guarantee at least it should be clear to the designer or the developer what can possibly go wrong。

So the primary purpose of an arts， of course is still to manage hardware resources and to provide services to other applications。

With the main focus， of course， being in order to ensure timely responses。Now。

 another characteristic of the arts which we will not be going into in too much detail。

Is the fact that memory management in an artos is usually much more restrictive than in a general purpose operating system now from the C programming course you know that for example we can dynamically allocate memory you can use malloc in order to。

Just allocate space for your program and in principle at least there's nothing preventing you from just allocating or requesting as much space as you want eventually the operating system might actually run short of space at which point it will take appropriate action which could include killing off the program that you started in the first place but in art very often you have more restrictive kinds of memory management。

And。There might even be scenarios where even something like virtual memory or memory protection which is otherwise provided in a general purpose operating system may be either limited or even non-existent in an arts so the fact that in a general purpose operating system one process cannot read or modify the memory owned by another process is very important because multiple tasks are running at the same time and you cannot guarantee the sort of credentials or how well qualified or how well written any given application is whereas in an arts you have more control over the applications so you can relax this constraint on memory management to some extent。

And finally， platform availability， an operating system like Linux or Windows。

The one of the aims is to run on as many different systems as possible。

 you want it to support different systems so that it can actually boot on those and you get the same kind of behavior on pretty much all of those systems Mac OS is notably different they have chosen to run it pretty much only on their own hardware and there is absolutely no guarantee in fact it will most likely refuse to even start on any other hardware that does not meet their specific requirements。

On the other hand， Linux and Windows do have a lot more targets on which they can run right。

That may not always be the case with an artus because in an artus you have you can decide ahead of time saying that these are the kinds of microcontroller or system platforms that you are targeting。

And if such a platform is not available， yes， it may be possible to put the arts onto it。

 but that's not going to be the primary goal。 it's more going to be on a given system how well can。



![](img/0c67b6d65543c0042f42e22669ad7e80_3.png)

We manage the resources。

![](img/0c67b6d65543c0042f42e22669ad7e80_5.png)