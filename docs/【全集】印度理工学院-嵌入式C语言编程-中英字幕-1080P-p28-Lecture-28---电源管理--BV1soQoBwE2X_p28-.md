# 【全集】印度理工学院-嵌入式C语言编程-中英字幕-1080P-p28-Lecture-28---电源管理--BV1soQoBwE2X_p28-

![](img/28c08e18a363900e13068618b6bd1b56_0.png)

![](img/28c08e18a363900e13068618b6bd1b56_1.png)

Embbedded systems require a lot of power management and what I mean by power management is that in a lot of cases embedded systems are things that are meant to run on limited sources of power。

 it could be a battery it could be a solar cell or something which does not have the ability to provide either continuous or large amounts of power。

So there are many contexts in which you actually have a limit on the kind of design that you are allowed to create。

So。A little bit more detail on you know what we mean by power and energy and why it is important in the context of an emrate system。

For this， unlike all the other programming that we have been looking at。

 we do need to look at the electrical aspects of things and what we have is that pretty much any system。

 any electronic system ultimately has some kind of a voltage source that actually provides。Power。

 typically a fixed voltage supply。诶。😊，And there is a system that when it runs。

 when it actually performs computations， bras current from that supply。はい。And。

In the context of an embeddeded system， what are the kinds of work that a system could do that would cause a flow of current this could be as simple as you know just executing CPU operations。

Or it could be something actually involving you know， talking to peripherals。

 maybe counting a time or maybe communicating with another system and so on。诶。😊，Now。

 why exactly does current get drawn over here， that's because there are logic gates inside this system that are actually switching and for them to switch from zero to one or you know back to zero。

 some amount of current has to flow from one place to another。Over time。

 what ends up happening is that current is drawn out of this supply and finally goes to ground in other words it basically completes the circuit。

 but in the process of so doing that。Current is basically。

Treated as you know energy that has been drawn out of the source。

And if this is sourced with a finite amount of energy stored in it。Over time。

 that energy will get drained away。And its no longer the source is no longer going to be capable of delivering energy。

No。In general， if I have a voltage right across two terminals and I have a current which is flowing between those terminals。

 the power being dissipated is given by this equation p is equal to v into I。诶。This you know。

 from basic electronics。And the flip side of that or rather the extension of that is that the total energy that is consumed within some time t。

If I am consuming power， V into2 I is going to be given by B into I N T。Right。😊，Basically。

 power is energy per unit time or energy is power integrated over time。So either way you look at it。

 of course。Then I say V into I am assuming that V and I are constant， if they are not。

 then you need to sort of break it up into small parts and sum them up。

 basically integrate the power over a certain time duration。Now。

 why do we differentiate between these two and why。

 why is each one important is something that you actually need to understand in terms of embedded design？

系。So， power in other words in the context of electronic systems is usually directly determined by the current it is also dependent on the voltage of course。

 but if you have a constant voltage source， then it is only the current that you care about。

Certain systems do use something called voltage scaling where they might actually vary the voltage that is applied to your processor。

 but in many embedded systems that may not be very common because that itself requires extra logic and circuitry。

 but there could be， for example phones have a fair amount of voltage scaling that is applied to them right。

Now the thing about power consumption is that the power being drawn or the current being drawn through the system directly affects the amount of heat being produced in the system。

系。😊，Which means that when you design a system， you need to design for good heat sinks or fans or in general。

 the thermal design of your system needs to be good。So for example。

 when you use a mobile phone and you find that it's heating up。

It means that clearly the designers have put a certain amount of effort into managing the heat there is you know。

 current being drawn from the battery。And the different components are there are heating up。

They are being that heat is being dissipated， but despite all of that。

 the overall system does sort of tend to get a bit warm。

Which means that the designers have actually taken that into account they have sort of measured how much is the heat。

 what kind of heat sinks and what kind of heat dissipation mechanisms they have。

And based on all of that， they can estimate what is the maximum temperature it' is likely to come to。

And this is a very important part of the design process because especially for something like a mobile phone。

 you do not want it to get to the point where it can， for example。

 you know actually hurt the person who is using it。Now energy on the other hand。

 is a more long term thing right it basically talks about the long term impact of operations。

What that means is that you could have something which is running at high power。

But basically runs for a short amount of time and stops。Or something which is running at low power。

 but continues to run for a very long time。😊，And it is quite possible that both of these could potentially end up consuming the same amount of energy。

 depending on the time that you are running for。Right。So what does it mean。

 it finally means that you have a problem with battery life。

If you want something to run for a long time。You should have a sufficient amount of energy stored in your battery。

And that energy is directly what is getting converted into the runtime of the system。

So the longer that you have that you want your system to run。

 of course you would like to have larger batteries。

 but more importantly you then need to make your trade offs do you want to keep your entire system running at low power which sounds good。

Or can you have short bursts of high power， but for a short duration of time and then go back into some kind of deep sleep mode where very low power is being considereded？

These considerations actually end up being fairly complicated because you do want to do useful work at the same time you want your system to last as long as possible。

 the tradeoffs between those lead to very interesting design choices in terms of how you build an actual system。

Now， microcontrollers typically provide you with a lot of facilities and capabilities for handling all of this。

 right， but it's heavily dependent on the type of microcontroller that you have。Typically。

 you have multiple power modes associated with each microcontroller。

Common names of those are sleep mode。Stand by mode。Shut down and so on， right？Versus of course。

 what is the normal operation of the processor where you are actually running at the rated clock speed of the system executing instructions and generally doing useful amounts。

 useful work。喂。😊，Each of these different modes consumes different levels of power the and usually in the data sheet。

 this is expressed as a certain amount of current that is drawn in that particular mode。系。

And how you manage this by actually switching between different modes using software or perhaps by using hardware wake up。

 actually going into deep sleep or even shutdown modes。

While keeping one particular timer or maybe a push button alone alive over there to wake up your system。

Right， all of those can determine。How long your battery is going to last？喂。😊，And。

All of these together can determine whether you can actually get a low power design。

 which means that you have good thermal you know design properties right your system is not going to heat up too much。

Or and。Or right either one of those or possibly a combination of both low energy whereby you basically say that I want this system to run on a single battery for as long as possible。

All of these are important aspects of the design process and how you go about choosing all of the relevant data from the data sheet and figuring out what are the right kind of combinations to use in order to get a given target。



![](img/28c08e18a363900e13068618b6bd1b56_3.png)

Set of operating conditions is an important part of how you design an embedded system。



![](img/28c08e18a363900e13068618b6bd1b56_5.png)