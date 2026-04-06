# 【全集】印度理工学院-嵌入式C语言编程-中英字幕-1080P-p01-Lecture-1---嵌入式系统与嵌入式C语言编程入门--BV1soQoBwE2X_p1-

![](img/6bce3072168f1f59587f71b581bd6414_0.png)

![](img/6bce3072168f1f59587f71b581bd6414_1.png)

Hello everyone I would like to welcome you to the introduction to this course on Embed C programming as part of the online lectures in the Bachelor of Science and Electronics Systems at IIM Madras Im Nathan Chandra Chden and I will be giving most of the lectures for this possibly supplemented by some other specific demonstrations from other members as well。

So this course is about embedded C programming， it is meant to take you into the details of how we program embedded systems so what exactly is an embedded system what do we mean by programming an embedded system all of these are questions that we will soon be addressing。

And of course， given the fact that we are talking about C programming。

 there is an assumption here that you have already completed a basic course in C programming to start with now why exactly are we using C for this course is something that I will be talking about a bit later。

 if but the assumption is that you do have some background in C programming before you start this course。

So， we will start with an introduction to embedded systems in general。

And what better way than to start with the dictionary definition right so this is what I picked up from the Cambridge Adv learners Dictionary and thesaurus。

What do we mean by an embedded system， so it's a noun， it's in the domain of computing。

And basically what it says is it' is a computer system that does a particular task inside a machine or a larger electrical system。

😊，So this actually requires a little bit of thought。The word particular over here is important。

And that is a large defining characteristic of what we have in mind when we talk about em systems what I mean by particular in this case is it is not a general purpose machine right so particular as opposed to general we are talking about something which has a very specific type of task to perform。

And it is going to take that task and essentially repeat that as many times as required。

The other thing that needs that I want to draw your attention to is the term inside a machine or larger electrical system。

Typically。The embedded systems， the word embedded itself means something that is embedded inside something else in this case usually mean usually what we mean is this computer system that we are trying to design。

Is going to be embedded inside some other machine。It could be a machine。

 it could be another electrical system， it could also be another computer by itself。Right。

But there are certain characteristics that come about when we say that this is addressing a specific particular task inside a larger system which allow us to optimize and design these things in a different way than what we would design for a regular computing system。

Hence， the word embedded and what we will be looking at as we progress through this course is how do these systems differ from general purpose systems and in particular what does that mean for the way that you programmed？

So， there are a number of characteristics of embedded systems first and foremost is what we call dedicated functionality that is to say they are not general purpose。

So essentially this is in contrast to PCs or personal computers which are which we assume are general purpose computers。

 the whole idea of getting a computer is that it can carry out a number of computing related tasks right and in general you have the confidence that given some knowledge of programming you should be able to make it perform almost any task that any other computing system can do now that is not what an emage system is meant for Em systems usually have very specific functionality。

Wired into them when I say wired into them， it is done in such a way that it is either put into the memory of the system or into some other configuration。

 which is not trivial to change。So changing the behavior of the em system is something that requires going into the details of how it has been built and modifying things that you are not normally given access to。

Right。Now， another important characteristic of em systems is that many of them。

Have a requirement of what is called real time operation。Now。

 real time is an interesting word very often colloquially we use the word real time to mean something is fast that is not actually what real time means real time just means that within a。

Constrained time limit。So very often what you will find is that real time constraints in em systems are talking about number or time durations on the order of milliseconds。

 that is you need to respond to some kind of a stimulus within a few milliseconds or so。

And in the context of a computer， a millisecond is a very， very long time because after all。

 when you are working at a speed of one more than1 gigahHtz。

 it means that a single clock cycle inside a computer is only one nanosecond long。

Which means that one millisecond is actually a million such clock cycles。So。

Real time in other words does not necessarily mean fast what it does however mean is that there is some kind of a time constraint on how fast you need to respond and if you don't respond within that time constraint there is usually some kind of a penalty associated it could be catastrophic failure like the entire system the airbag doesn't deploy the car crashes into something the brakes fail to catch or it could be something a bit more simple such as you know skipping a video frame and getting poor quality of video。

Either way， real time means that you have a time constraint that you need to meet when you are implementing such an embedded system。

So let's look at the components that typically constitute an em system。

 how do we build up an emri system， as you might imagine and as we will be seeing throughout the rest of this course。

 a core or probably one of the most important components is going to be the microcontroller and a lot of the course is going to be talking about microcontrollers and their behavior in some sense。

But just a microcontroller by itself is not sufficient you also need some kind of sensors and auators right and typically these could be things like a temperature sensor。

 it could be a pressure gauge， it could be something else which detects the ambient light right and you would also have actuator so an actuator could be a relay a switch or it could be a motor that actually moves something or it could be a linear actctuator that actually causes something to move but not in a rotary fashion like a regular motor。

Either way， these kind of actuators and sensors are how the microcontroller is sort of talking to the outside world。

And of course， tying it all together is the software right so unless you have the software。

You can't really do much with just a microcontroller and the sensors and actuators。

But once you put all these together， what you get is a system。

And by system what we mean is everything that is involved right you need the hardware。

 you need the software， you need the algorithms， you need the right kind of sensors。

 you need the right kind of actuators， and an example of an embedded system that comes out of this is possibly a fitness band in this case what we have shown is an Apple Watch right。

And it has a number of different functions among the more useful ones are of course。

 hopefully showing the time。But the rest of it is things like you know measuring your heart rate。

 measuring the oxygen content in your blood， measuring the number of steps that you have taken right all of those are very specific kinds of functionalities that are sort of baked into the behavior of the watch。

And as a result what we get is a complete system so when you do system level design there are a lot of things that you need to keep in mind you need to choose the right kind of microcontrollers。

 you need to choose the right kind of sensors and actuators。

 you need to write the right kind of software。But on top of that there are also many other things which are not related to the technology at all or rather not related to this aspect。

 the electronic aspect of the technology that could include things like what material to use for the case。

 what kind of material to use for the band that is used in order to connect a person what battery should be used inside the system and how long is it going to last so when you design a system there are many more questions that need to be answered than just the question of what microcontroller to use。

To some extent， we will be touching upon some of these characteristics as we move forward through the course。

Now， examples of embeddeded systems in everyday life， right？They are literally everywhere。

 so you could start with the kitchen where you probably have may have come across something like a microwave oven or a refrigerator or a toaster oven。

 many other kinds of pretty much anything that has electronics and is in the kitchen is some kind of an embedded system。

Communication of course， the very fact that you are viewing these lectures online probably means that you have access to either a computer or a phone。

 chances are that you do have a phone presumably a smartphone that has a number of functionalities we'll be talking a little bit more about smartphones in a moment but technically a smartphone is a form of emage system。

Now， of course， nowadays， the fitness bands are。Big deal right everybody wants to measure how many steps they have taken。

and various other aspects of that sort， and yes， they do have a positive effect on the wellbeing of people who are using them as well right but yes。

 they constitute a class of em systems。Entertainment， of course。

 is one of the largest sort of domains where you find em systems。

Starting with as I've shown here the earbuds that can be used as headphones effectively。

 but also things like portable music players nowadays of course mostly we use phones and in order to actually play the music。

 but there could be other aspects of it， right certain kinds of specific dedicated devices that are only for the entertainment aspects。

Autommotive is a very large and important part of where we come across and where em systems are used on a regular basis this of course is just showing you what the dashboard of an automobile could look like right you have a display that shows you things like the range the current speed the amount of fuel that' is remaining in the tank the engine RPM various things that are useful to you。

In the past， these were actually dedicated hardware。

Knobs and modules the you know gauges that would actually look that would actually rotate right nowadays pretty much everything is just one display that is controlled by an embedded controller sitting somewhere in the car。

 but that's only the tip of the iceberg that's only the part that you get to see the real。The嗯。No。

 yeah， the。More powerful way in which em systems make their presence felt in the automotive domain is actually to do with engine control。

 battery management and various other aspects that are related to either the safety。

Or the operation itself of the vehicle。And these are largely things that you don't even get to see on a regular basis。

 you don't interact with them directly。Apart from all this， of course。

 industries and industrial manufacturing is a very large area where people do use embedded systems at various levels。

 right？You will come across a number of examples of these in industry industrial applications as well。

Now， if you look at what has actually driven this large increase in the number of em systems over the last。

 well， it's not just a few years， its actually been a few decades now。

It has been the tremendous growth in semiconductor technology。

 miniaturization in particular which has been going on for the past more than 50 years at this point has made microcontrollers cheap。

And accessible， in fact， cheap to the point where it is very often easier to program a microcontroller than to build custom analog circuitry。

If you go back into the history of control systems。

The most of the control theory is actually based around analog differential equations and a lot of it says about how you can apply different kinds of control by directly changing certain analog parameters。

Over time， what people found was by just throwing in a digitizer。

 a fast enough A2D and a D2A converter and doing all your computations in software。

You could get much more reproducible results and that is actually key right the whole point is that analog circuits are hard to reproduce exactly matching one analog circuit to the next is not a trivial thing to do。

Whereas with a digital circuit， you pretty much can stamp them out by the millions and they will all behave exactly the same。

Right。The next sort of evolution driver of em systems has been it is again related to semiconductor technology。

 but it has been a huge growth in the types of sensors and actuators that we have available to us there are a wider range of applications part of it driven by the semiconductor revolution。

But on top of that there are also other kinds of sensors that simply did not exist before and nowadays of course there are still a lot of new sensors that are being built。

 especially in domains like health related right biological sensors that can sense various kinds of different。

嗯。Parameterters， health related parameters。And on top of that the。

The third aspect that has made the growth of emed systems possible is advances in communication systems。

Especially wireless communication if you look at it over the past few several years there has been a significant improvements in how we can get very low power but very efficient means of communication either over very short distances or over medium ranges or even over long ranges on top of that we also have the wireless communication techniques we are currently in the 5G domain so to speak right 4G is what most of you probably have 5G is making its presence felt and 6G is already on the horizon now what do these Gs refer to it's the generations of evolution of the wireless communication。

The important part is most of these are and paying more and more attention to the requirements of embedded systems the term internet of things keeps popping up everywhere it was very popular a few years ago that its sort of died down a little bit in the sense that people don't talk about internet of things right now some people talk about the internet of everything the point is that there is a communication revolution that has happened which basically makes it possible for all these multiple different kinds of small embedded computing elements to talk to each other and exchange information and that has really changed the way we can even think of using them。

So lets look at some key application areas and the kind of impact that we can expect to see as a result of using embedded systems in these areas。

One as I already mentioned is the automotive domain and over here we have as I said we can break it up into different classes。

 we have certain things like engine control and fuel injection which are actually critical to the functioning of the system itself。

If you don't have a proper engine control unit， it means that you are not burning fuel right way。

 in fact a car probably won't even start。Modern cars typically have several hundred microcontrollers inside them and including in the engine control unit where even something like how much fuel is to be burnt at a given point in time is typically controlled by some kind of em system。

On top of that there are also safety critical aspects such as how fast do airbags deploy when there is a collision being sensed。

 how is the collision being sensed in the first place how should the brakes respond under different kinds of things。

 things like antilock bra traction control all of those are controlled by some form of em system and these are absolutely safety critical you cannot afford to say okay if it fails it doesn't matter these cannot afford to fail。

On the other hand there are also aspects such as the navigation right nowadays of course most of us probably use the maps application on a phone。

 but on the other hand there are built in navigation applications directly into many cars。

Climate control， the music system， entertainment， all of those are different kinds of things that are also parts of the embedded network that exists inside a car。

Healthca is one of the biggest and most important areas where em systems play a very important role I already mentioned fitness bands and watches which are very popular these days and play an important role I mean you know its alerting people to the effects of fitness and to the fact that you need to get more exercise is in itself a very。

Useful application of these kind of systems， but in addition to that embedded systems also find their role in。

Even more specific tasks， they can be used， for example。

 for continuous monitoring of things like blood pressure。

glucoseluco levels and various other kinds of chemical aspects of the body or even physiological aspects right the temperature or various other things that might need to be monitored on a continuous basis。

 especially for patients who are at a。you know who have just maybe recovering from a certain serious illness and the fact that these can be built in such a way that they can literally be connected up and left there to run for days possibly just collecting information and passing it on makes it very important from the point of view of actually using the healthcare systems。

And of course consumer electronics， as I already mentioned。

 there are many different applications out here， it could be something from a household goods or kitchen app plans or it could be entertainment or any number of other things that you find around the house。

 so these are sort of some key areas where you will find that embedded systems are actually being used on a daily basis。

But what is the impact what is the use of actually having all of this right one of the things is that they allow measurements and control that were not possible earlier things like continuous glucose monitoring was something that doctors would have loved to have all along。

But was simply not possible until we got to the point where you could have the sensors to detect glucose。

easily and cheaply enough and the entire microcontroller environment around it that could basically run off maybe a coin cell battery or possibly even just from the energy scavenged from movements。

All of those put to the end also it has to store the data and it has to be able to transmit it out to。

Stage system that can then be used in order to analyze the data。

 all of these developments together are what has made this kind of functionality even possible today。

Safety the fact that you can have continuous monitoring and feedback。

 something like traction control in a car or an industrial automation system where there are literally。

Hundreds or thousands of sensors looking at every aspect of the factory floor and any one of them can detect that you know things if something goes wrong。

In fact， it is now at a point where because sensors are so cheap。

 it is probably send you know it it makes sense to have multiple such sensors looking at the same。

Part of the system from different angles or different aspects and any one of them can be a fail safe and you know it so that it you don't have the problem of a single point of failure anymore and you can coordinate across multiple sensors in order to optimize various costs or to ensure safety of the system。

And in general， what has happened as a result of em systems being developed over the last several years is an overall change in user experience right the even if you go down to something like a kitchen appliance and you have a microwave oven that is capable of just adapting the。

嗯。Power level or the amount of cooking time based on what it has sensed about the food that is inside it。

 or if it can automatically detect if something is overheating and shut things off before it goes out of control。

 all of those are very useful user experience improvements that were possible。

Over the last few years。So with all of this in mind。

I'm coming back now to the idea of what we meant about the general purpose versus the specific or the custom。

 right？And general purpose computing。Our general purpose computers are expected are what we are most familiar with if you have used something like a laptop。

 especially， right？It's capable of running applications the most common applications you probably use are well a browser these days it might even be just a browser because a browser can do everything else for you right chances are of course especially if you are working with any kind of documents or programming you have used some kind of editor or word processor。

有。arere almost certainly checking mail and other kinds of messaging。

 but that is very likely to be currently inside the browser itself having said that it is an application of its own right。

And there are various other things that actually happen out here playing music， watching videos。

 things of that sort that are actually。Programmable into the system， right？

The other thing that you notice about a system like this a general purpose system is that the interaction methods are also very generic right there is a keyboard which pretty much allows you to type in anything any command or any data that you want into the system。

There is a mouse that basically allows you to sort of navigate around the screen the screen itself is used as a sort of feedback mechanism that tells you what the computer wants to convey to you right the keyboard and mouse are sort of in one direction from you to the computer the screen is the reverse。

The key part of a general purpose system， of course， is the fact that it is programmable， right？

It could be that you as the end user directly program it and hopefully as students of electronic systems course。

 you are trying to program your own laptops and computers。But。

Even if you are not programming it yourself， you might be loading other kinds of software or applications onto the system。

In order to get it to perform different kinds of behaviors。Now， contrast this with a custom system。

Where what we have is a fixed functionality， the example once again you know the microwave wind or washing machine household appliance is a good example of that right it has a set of predefined tasks at most you might have a few different cooking levels that you want to change between right。

And that's pretty much all that you are allowed to do， you can， for example。

 check your email on a microwave。😊，Maybe at some point you might be able to， but not right now。

 thankfully。There is a limited amount of interaction that you can do with this right there are things like keypas and push buttons。

So a microwave oven only requires a very specific kind of thing you need to be able to set the amount of time for which you want to cook something。

 a washing machine you just want to choose what washing cycle you want， right？

So a calculator in fact is a good example of an embedded system that you are probably used at some point and a calculator has a very specific functionality。

 it just has a set of numbers and it has a set of operations and thats all that you can do with it。

Of course， the point is people do extend calculators there are so called programmable calculators that are。

In general， right they have the ability of actually taking in a program and executing it as well。

Now most of these do have some limited amount of software programmability you might have come across at some point things where you get what's called a firmware update right and it says okay your。

TV needs to update its firmware or your washing machine needs to update its firmware and there's a new washing cycle that they've discovered that will clean your clothes even better。

Rightい。Now， firmware is a term that is used for things for it is software right the bottom line is it is software that is no argument about that。

The point is it is also not as easy to modify as regular software you can just download new firmware easily。

Somebody has to create it specifically for the device that you are trying to update。

It can just be something that people you know build as a package and release on the internet and everybody downloads it and runs it now it has to be something which is very specific to the device that you are trying to update。

So which is why firmware is a term that is used for this which lies somewhere between the software which is completely programmable and the hardware which is pretty much assumed to be fixed you don't have a choice in that and firmware is used in order to customize the behavior of the hardware but in a manner that is less flexible than generic software。

So， all of this ultimately leads us back to this thing of what is embedded within a larger device mean。

ね。Now， having talked about all of this， we have a bit of a dilemma here。

 what do we do with smartphones right smartphones are often mentioned as an example of an embedded system。

Why， well there are a number of reasons the actual core functionality of a phone is a fixed functionality right you need to be able to communicate so every smartphone the very basic minimum that it has is it has a modem。

Whose job is to connect you to the nearest cell phone tower？

And there is some kind of standard fixed functionality in there inside the modem which says okay if this is a 4G phone。

 then this is the kind of protocol that it needs to follow。

 this is the kind of signaling that it needs to do。

 this is how it connects and that shouldn't be changed it cannot be changed easily and it shouldn't be changed easily it can't be that you know you just download a new package and it somehow messes up your phone or changes things it has to be pretty much under the control also to some extent of the provider the network provider。

So this part of it is very sort of restricted in terms of what you are allowed to do with it。

Similarly， there are also a bunch of sensors， for example， the tilt sensor， the touchscreen sensor。

 the possibly a temperature sensor， maybe an IR infrared sensor， right。

 various kinds of things of that sort are also usually baked into the smartphone and are used for various purposes。

The kind of interaction you have with the smartphone is also somewhat limited。

 older phones which are nowadays sort of making a comeback。

 you know you might come across these things called feature phones。

 they tend to have a keypad with just the numbers and maybe a few other buttons on them。

Generic smartphones usually try and have a touch screen which is a very generic kind of interface right a touch screen allows you to display almost anything you want on it and。

includingncluding for example a keyboard so you could potentially have any kind of interaction using the touch screen。

 so the touch screen once again is you know no longer that clear why this is a fixed functionality。

And there are aspects of the smartphone that actually require real time response right in particular the entire communication aspects that we talked about over here。

Do have specific requirements which mean that they need to be able to come respond in real time。

 otherwise you actually lose connectivity。And you may not be able to manage overall your communication system。

So from all of these aspects， a smartphone can be thought of as an embedded system。

But at the same time， most smartphones these days are usually based are running a full blown operating system。

The majority of them。At this point in time， I'm probably running Android in terms of numbers。啊。

The other more significant operating system is， of course， the iOS， the iPhone。

But there are a few other operating systems as well that are rare but may be used in specific circumstances。

 right？The point is an operating system is a much more general thing by itself。

 what it allows you to do among other things is that you can also program the system you have applications that can run on it。

So you have an app store or a play store that allows you to download and run applications。

That have been designed for a very generic kind of smartphone and as long as your smartphone meets certain requirements possibly in terms of the OS version that is currently on it。

 you should be able to run the software on it。They have very broad computing capabilities most Android phones can actually run a full blown Linux desktop because after all the kernel。

 the core of the operating system is actually Linux in an Android system。And it is possible to have。

Almost like a full blown desktop environment running on a phone and possibly even being displayed onto a larger monitor outside。

On top of that， if you look at the raw computing power that is there in the chip in a smartphone。

 today's even mid range phones are far more powerful than what would actually classify as probably a supercomputer in the 1980s right？

these phones also typically have operating systems which are not very restrictive they in fact have the concept of a file system where you can actually store files and documents they allow access to the network and so on Okay so with all of that in mind this whole idea is a smartphone and embedded system。

Is not a very easy question to answer right and well the bottom line that at least as far as I am concerned the way that I look it is it is probably not a very important question either right if there are aspects of it that are embedded yes you need to look it in terms of an embedded system if there is a realtime constraint or if there is a power constraint or if there is some other thing that requires you to program it in a certain way you need to take those aspects of it into account。

Whereas if you are interested in developing general purpose applications。

 you can ignore all of that and treat it as a computer as well。そう。With all of this in mind。

And having seen that there are very specific kinds of functionality that you expect out of a em system。

 let's also look at some requirements of em systems right and the first and foremost in some senses a series of limitations effectively an em system is putting limits on what you can do right。

There are typically tight constraints on the kind of computing resources that are available to you。

 you don't have a very powerful processor。The memory available on most em systems is typically very limited。

 in fact， we are used today to laptops with gigabytes of memory。

In em systems you can still think of systems that are talking about kilobytes of memory in fact there are things with even less than a kilobyte of memory where you can do useful work and that actually turns out to be quite hard and challenging for most people because you are not used to writing programs in a way that require very small amounts of memory。

The number and type of interaction mechanisms are limited。

 maybe you have only a keypa so you can't really get all arbitrary characters being entered right？

There might be space constraints。You have only a limited amount of space available to you on a fitness band。

 right you can make it very big and bulky。And you also need to run it off a battery。

So given all of these constraints， you have to somehow have something which can work within these constraints and still deliver useful functionality。

There might also be certain requirements such as interactivity which especially and you know something like guaranteed response times this is especially important for safety critical systems right the antilock braking and airbags are the most common examples that usually come up。

And of course we also have the notion of continuous operation that is these are literally working 24 by 7 right a watch is not expected to be switched off or shut down after a while you just keep it permanently on。

So what all of this means is that the kind of optimizations that we do over here。

 unlike optimization on a general purpose processor。

 where primarily we would probably be interested in speed， how fast does a program run？

Or here there is a notion of something else that can。We call efficiency。

 but also needs to be defined a little bit more carefully。Right。

And you have some notion of efficiency， is it in terms of battery life。

 is it in terms of the memory that is required， is it in terms of the interactivity with the user。

 the real time constrain satisfaction？Some notion of efficiency。

Under which you are trying to optimize the performance of your system。

So to summarize embedded systems are things that are usually embedded within a larger device they are constrained severely very often in various aspects。

 the resources available， the space， the cost of actually building and。Selling the system， right？

They usually have fixed functionality and very often also have real time and safety guarantees。

And how was this entire thing enabled largely by the advances in semiconductor technology right and as things stand they affect every aspect of modern life and there are like very significant things that have been enabled by the presence of em systems that were not possible even like a few years or definitely a few decades ago。



![](img/6bce3072168f1f59587f71b581bd6414_3.png)

![](img/6bce3072168f1f59587f71b581bd6414_4.png)