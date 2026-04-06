# 【全集】印度理工学院-嵌入式C语言编程-中英字幕-1080P-p16-Lecture-16---微控制器中的时钟系统--BV1soQoBwE2X_p16-

![](img/6c72d5d97f2c077d2d1ff83a05703a9d_0.png)

![](img/6c72d5d97f2c077d2d1ff83a05703a9d_1.png)

Hello everybody， welcome to unitt4 of the Co and Em systems programming。

 what we are going to be looking at over here are some topics related to clocks and timing in the context of microcontrolls。

So an outline， I'll be starting by talking about clocking in the context of microcontrollers。

Then talk a little bit about the concept of sampling， analog to digital conversion。

A very interesting application in that is very commonly used in the context of microcontrollers called PWM or pulse with modulation。

And finally talk a little bit more detail about the general concept of how timers are used in microcontrollers in particular for things like input capture and so on。

So let's start by talking about clocking。The first thing we need to understand is what is a clock in the context of a digital circuit？

So。A generic digital circuit right and I' am assuming here that most all of you are familiar with the basic components of digital circuits。

 you all know that there are combinational logic， things like and gates or gates， not gates。

 N gates and so on， which are used in order to implement basic Boolean functions。Now。

 the property of a combinationary gate is that the output which is either a 0 or 1。

 is a binary output or a boolean output。Is purely dependent on its inputs， its just a combination。

 a combinational function of what the current inputs are。

So if any one of the inputs changes the output may or may not change of course。

 so for example if one of the inputs of an and gate is 0 it doesn't matter what the other input does whether it changes from0 to 1 or not the output is going to remain 0 so it is not that the output of a combinational gate has to change for every change in the inputs but it is always a direct function of the inputs in other words the inputs are known。

 the output is known as well。Now。That's fine， except that we also have another kind of element in digital circuits。

 which are usually called the sequential elements。😊。

And these are used in order to maintain some notion of state。

or storage essentially what they allow you to do is to take a particular value and to store it for later use and this brings about a very useful concept of retaining a state associated with a system the state essentially says that this is the present state I'm using the term sort of informally and loosely over here so its sort of a circular definitionm using the word state in order to define state but there are more formal definitions possible but you know what I want to try and do is just focus on the core concept here。

So the idea of a state of a system is this is the present set of all the values that you have。

Something has been stored over here based on maybe prior computations or the prior history of what the system went through。

And this part of it gets stored in elements called flip flops or latches or registers。

 right there are multiple terms used for that。Now， in general。

 any digital circuit can be viewed in this fashion you have a present state of the system。

You also have certain other inputs， which is not explicitly shown over here， right？

Now a combination of this present state and the inputs to the system goes through combinational logic and comes back as the next state and in addition to this so in other words what we have over here is these other。

Inputs and you have this coming out as。Outputs， of course。

 this could also a portion of this could also be treated as the outputs of the system。

The point being that just these two different kinds of circuit elements are sufficient to give rise to a very broad variety of different functionalities。

And in particular， all forms of computation that we are aware of today can be sort of encapsulated within this kind of logic。

 right？そう。What is the important point over here essentially the thing is that there is some notion of a sequential element that stores state and the most important difference between the sequential element and the combinational element is that。

The state stored in the sequential element is dependent not just on the present inputs。

But also on when the time at which a particular signal called the clock。

Had a transition or changed its value。So it is quite possible that the clock has a certain value。

 the inputs have certain values， but the output is dependent on what happened at the last time that the clock changed its value and not on what the present value of the inputs are。

That is a crucial difference between a sequential element and this combinational logic where at any point in time if I change one of the inputs。

 the output is always directly a function of what the present inputs are。😊，Okay。

 so just to recap the whole purpose of this system state is that it retains some kind of previous history of the circuit。

 its a memory device。And therefore， we can compute an output as a combination of the previous state or previously。

Created state and the present inputs to the system。

There are many terms that are used for these kind of circuit elements you will come across things like flipflop。

 register， latch。We are not concerning ourselves with how exactly the sequential element is going to be implemented that you would have seen in the course on digital systems。

 there are multiple different elements。But what matters is that the most common among them is probably whats called the edge triggered flipflop so the majority of digital circuits today rely on edge triggered flip flops now there are reasons for this the primary reason being that edge triggered flip flops make it easier for us to analyze the behavior of the circuit in particular there is a notion of critical paths and the critical timing that is associated critical delay that is associated with the circuit elements。

which is easiest to analyze when you are working with edge triggered flip flops。

 that is why they are the most common， but they are not the only means by which you can retain state in a circuit。

Once again， as purely an embedded systems designer。

 you probably don't even need to worry about the different kinds of such elements。

 all that you need to know at this point is that there is a signal called a clock。😊。

And how often that clock signal transitions is ultimately going to determine at what rate the outputs can change and therefore at what rate the system can perform computations。

So， if I have a flip flop like this or an in triggered register right I use the terms interchangeably over here Latch usually refers to something slightly different it is what is called a level triggered latch。

 having said that there are contexts in which people just use all of those terms sort of interchangeably what matters is that they are sequential elements。

😊，So as far as we are concerned， since we have decided to focus on edge trigger elements。

 we are looking at what's called a positive edge， a positive edge on a clock is something where the clock signal which is after all a digital signal and therefore we are going to assume it takes on two values。

0 VDD0 VDD it can switch between those of course it goes through all the values in between in the process of transition but the0 and VDD are the only relevant Boolean values or binary values that you care about。

Now， when the clock transitions from 0 to 1， we consider that as a positive edge and therefore we are interested in how many such positive edges。

Occur per unit time in the system because on each of those positive edges。

 this register allows some data to go through from input to output。And once it is at the output。

 it can then be used by the combinational logic for a new evaluation。

 which will in turn make its way back over here and update the state of the system。So。Intuitively。

 you can imagine that the more number of edges that you have or the more such edges that you have per unit time。

 the more computation you can perform in the same amount of time。So a CPU in general。

 a processing unit， right which is after all the core element of a microcontroller。

Can be thought of as some kind of a complex state machine right and what do I mean by a state machine。

 it is something that retains a state。And then performs computations based on a combination of that present state and the current inputs。

So in a CPU， the registers that are there in the CPU as well as some parts of the control logic such as the program counter and so on。

Together， constitute the present state of the system。

And the instructions and any other inputs that are available to the system that combined with this state will decide what computation actually happens。

All this means that you need a clock in order to update these registers and that ultimately is the clock that we are referring to when we talk about the speed of a processor。

诶。So in general， the speed of a clock is measured in terms of the number of cycles per second。

 the idea being that if I have， let's say 1000 cycles per second。

 I can potentially perform 1 thousand00 computations in one second。Typical speeds。

 even for simple microcontrollers are probably in the range of more than1 megahertz。

 meaning more than 1 million cycles per second。And of course。

 you probably have at least seen the numbers associated with you know the processors in your laptop or even your phone these days。

 which is upward of1 gigahertz， which means 10 to the power of  nine。Clock edges per second。

So that is why computers appear fast right they are able to perform so many different computations per second that they can fool the human beings into thinking that they are doing multiple things all at the same time even though they might be doing them one after the other。

Now， the。Therefore， it seems obvious that having more cycles per second is a good thing。

There are drawbacks which we will get to later。But then comes the question why not keep increasing it。

 Why do I stop at 1 mehertz Why do I stop at 1 gigHtz Why not go to 102000 or 1terHz right and the point is that at the end of the day these logic gates that we are talking about are ultimately built out of physical elements。

 there are transistors， there are resistors， there are capacitors。As a result。

 there is it takes a finite amount of time for voltages to build up and discharge on each of these elements。

That in turn translates into a delay through each gate。So。

 the delay through the gates are completely determined by electrical characteristics of the system。😊。

And as a result， there are limits on how fast a system can work。Therefore。

 when you see that a particular processor works at1 gigahHtz。

 the reason is that the circuit elements that have been put together in there have a total delay through them which basically limits the speed at which I can。

Reliably clock this system，2。A time period of1 nanosecond or a clock frequency of 1 gigH if I try switching the clock faster than that there may be computations which are not able to make their way through all the different levels of logic and as a result I get the wrong results for whatever computation I' am trying to do。

So， the electrical characteristics which you would come across in the course on digital design are ultimately what determine the speed at which a given circuit can work for now all that we care about is there is a number associated with each clock which is a number of cycles per second。

On the face of it， the first guess would be that we would like that number to be as large as possible and we would also like to understand what are the limitations why would we not want it to be as large as possible。

So。Just to sort of summarize what we understand about clock speed。As you might imagine。

 the first thing is a desirable property of this seems to be that we would like it to be high speed。

 meaning more computations can be performed per second right after all if more data can be sort of switched across the register。

It means that more of that data can then run through that combinational logic。

 come back as a state update。And therefore everything works out well now obviously every time I switch the clock it then has to go through the combinational logic and come back before the next clockage so that I can update the state in preparation for the next computation that as we said is what determines the limit on the speed。

Now， there are problems also associated with this right and the primary problem with having a high speed over here is that。

You the more switching that you have right or the more times that any logic gate sort of switches up and down。

It translates into more power being consumed by the system。We'll get to that again in a moment。

 right？There are also issues for example， there are certain protocols such as the UART that we have already encountered。

Which are。By comparison to the CPU and such systems slow protocols as you might imagine the typical operating speed of the UART is 9600 bits per second。

 it could go up more but maybe up to around 100 kilobits per second it is not really designed for much higher speeds than that。

But the CPUs typically start at 1 megaherz and then start going up from there。

 so they are at least like 10 times faster than what the UR can do。

So that becomes a question right I mean， how do I sort of balance these different flocks by the time one bit or one white has been transmitted？

The CPU has probably performed million or hundreds of instructions。

Similarly apart from the U there could be other peripherals with differing capabilities right so there could be high speed peripherals such as ethernet or cameras where the speed might actually even be more than what the CPU is capable of handling。

😊，On the other end there are low speed peripherals like keyboards or keypas。

 which are extremely slow， meaning that you know they typically operate on the order of like hundreds of milliseconds。

 reason being that its human interaction， it requires a human to actually press a key which takes several tens to hundreds of milliseconds for meaningful interaction to occur。

そう。啊。Both of these， I mean， all of these are essentially reasons why just going for raw speed may not always be the best option right when you are looking for the kind of operating speed of a microcontrolled。

But let's look a little bit more into this particular problem of power consumption， right？

Now this is going to be a very sort of hand wavaving explanation。

 I am not getting into the details of what is happening over here because in order to really understand what happens at this point。

 you need to get into how logic gates are implemented at a transistor level。

And that's out of the scope of what we are doing in this course but what I do want to convey is that there are certain characteristics that you need to keep in mind which will help you in terms of understanding。

What could make a circuit？Consume more power or what can be done to make it consume less power。

So at a very sort of broad level you can think of。😊，A gate in a digital circuit。

 the simplest gate is of course the inverter， the node gate， I provide an input。

 the output is basically the inverted form of that。

Input right so for example the input goes from 0 to 1 and then goes back to 0 after some time。

 I will see that the output starts off high。It goes low when the input goes high and then goes back high when the input goes low。

 right？Now， what I am saying over here is this is an electrical signal。

 it's a voltage switching between 0 to8d。😊，This gate is in turn made up of some kinds of transistors which are configured as switches and so on。

In turn， this output of this gate is connected to some other logic。

But from an electrical point of view， I don't really care what that logic is。

 what matters is that it looks to me like a capacitance。

And what that means is I can either have a zero voltage on this capacitance。

 meaning that there is no charge stored in the capacitance。

And there is no current flowing through it， or this voltage over here goes high to VD。

I still have no current flowing through this because that is how the gates are constructed right I don't have a static current flowing through this so there is unless there is a very minor form of leakage current。

As a first approximation， I can basically assume that there is no current and therefore this is just a capacitance。

Now， what that means is I have a capacitance。And the voltage over here has been charged up to Vdd。

 the supply voltage because after all that what corresponds to a logic1。Now， from physics。

 you know that what's going to happen over here is when a capacitor has a voltage。Across it。

 it means there is charge stored on the capacitance。And equivalently。

 we can also infer that there is a certain amount of energy stored on this capacitor。

And the magnitude of that energy is half c squared。That's just from physics。what does that mean。

 it basically means that initially I had zero charge over here， zero energy stored on the capacitor。

 but after switching this gate somehow some VDD amount of voltage meaning that c VDD amount of charge and therefore half c squared of energy。

Got deposited on this capacitor。How did that happen。

 some current must have flowed from the supply voltage into the capacitor， causing it to charge。Now。

 on the other hand when the output sort of falls goes low。

 whatever voltage us over here has to discharge means that some current flows through the capacitor it is a dynamic current right some CDV by Dt is going to happen and therefore there will be a current flowing through it will cause this capacitor to discharge。

Which means that I have a source or here VD， it provides some charge which then gets discharged later to ground。

In both of these processes， it is passing through some circuit elements。

And those circuit elements in turn are dissipative， they end up burning energy。

 they are basically dissipating some kind of energy over there。

The long and short of it is in one sort of up and down transition of the input and therefore of the output as well。

A good approximation is to say that a total amount of energy equal to CV squared。

Gets pulled out of the source and dissipated as heat essentially。In the circuit。Okay케。In turn。

 what that means is if my output is somehow switching at some high frequency because the input was changing and therefore the output also kept changing at some speed。

I can infer that。Power that is the energy being dissipated per unit amount of time is going to be proportional。

Right not exactly equal， its proportional because there are a couple of other factors at play over here。

To this capacitance。The square of the voltage into the switching frequency。

 the rate at which this output is switching。O。No。😡。

Let us look at this equation a little carefully what it says is there are multiple components that determine the power being consumed in a circuit。

 one of them is f which is the operating frequency or more accurately the rate at which this particular element is switching。

ok。Switching back and forth zero to 1 and then back to0 right one full cycle is one I mean。

 the number of such full cycles per second is basically what we are looking at in terms of F。

V is the supply voltage because after all I am pulling it up to VDD and then discharging it back down to ground。

 so V squared。It's interesting。 what it tells you is that。5vol supply。

Is probably going to consume four times the power of a 2。45 volt supply。

So it's not just double the power， it's four times because there's a quadratic term on there。

So voltage can actually have a very strong effect in terms of the total power being consumed by a circuit。

And lastly this C that I have talked about over here is just one particular capacitance which is the load on this particular gate in reality it is all the gates that are present in my circuit each and every one of them is connected to some load which in turn looks like a capacitance so effectively I need to add up the capacitances across the entire system。

Meaning that a large circuit with a large number of gates。😊。

will essentially consume more power so intuitively in other words， at a very high abstract level。

The faster that a circuit switches， the more power it's going to consume。

The higher the voltage at which it's operating。The more power it will consume and not just that in a quadratic fashion。

And finally， the larger the circuit， the more gates it has， the more power will be consumed。

So all of these are sort of， you know， they are giving you clues already about what you need to do if you want to build a low power system。

 a low power circuit。So you could play around with this equation and say that hey。

 if I reduce the operating frequency I can actually bring down the power。

 similarly if I use a smaller circuit， it will consume less power than a larger circuit that does the same work what that means is that a simpler microcontroller with less gates and less logic will consume less power in general。

Then a more complex and possibly know more powerful processor that is doing the same task。

And finally， if I can operate things at low voltages。I can really win。

 I can get a huge improvement in the power。So clearly this tells us that you know operating at high speeds has a drawback。

 yes I can perform computations fast， but it can potentially be problematic as well。😊。

But the question you might ask is， okay， why not just keep reducing V？

Right and it turns out that reducing V。causesuses problems。

 it means that my transistors can no longer deliver current fast enough。

They can't switch fast enough， and that in turn brings down the frequency at which I can operate。

It ends up slowing the whole system down very dramatically。

 and I most likely won't be able to perform my computations on time if I reduce B too much。

So these are some aspects that will keep coming up at various points when we talk about what we can do to reduce the power consumption in a circuit。

All with all of that background in terms of what are the desirable aspects of a clock。

 lets look specifically at the context of a microcontroller。And。

What are the different kinds of clocks that are present over there。

 So the first thing that you will realize when you start reading data sheets for microcontrollers is that they typically have。

Multiply locks。Right， and。The natural question to be asked at that point is why because after all if I have one single clock right I should be able to connect that to every flipfl and if I don't want to perform a computation maybe just you know don't make a transition or don't use it at that point or design my circuit such that。

Does the work。 And， you know， afterwards。Maybe sit id or does something else？

But it turns out that you get a lot of flexibility。

 especially in terms of trading of performance for power。

 you can actually selectively run different parts of the circuit at different speeds right if you have multiple clocks available in the system。

So that's why this is considered a useful thing to have and is actually made use of while you know building complicated embedded systems。

It allows you actually to partially shut down parts of the。System。

So you might have a microcontroller where perhaps for your particular application。

 the entire communication subsystem， die square C and SPI buses and so on are not going to be used。

The good thing is you can just shut off the clock and in fact。

 you can even shut off power to those parts of the system。

And thereby save one power right remember that power only gets dissipated when there is actual transitions on the gates。

 so if I shut off the clock make f equal to 0。😊，Presumably。

 I should be able to save some amount of power。There is also something else called a real time clock。

 which has a number of other useful applications in particular you there are applications where you can put pretty much the whole microcontroller to sleep。

Except for this one。Slow clock which is almost at the you know herdtz level right it's operating at a very low frequency compared to what the microcontroller would normally work at right。

But it can instantaneously or very quickly rather wake up the entire microcontroller and get it back into a functional state。

 so just by having this one alone for example you could trigger it to do things like maybe wake up once every few seconds。

 do some work and then go back into deep sleep。The rest of the microcontroller will just be completely asleep。

 the real time clock alone will take care of waking the system up。

Getting it to do some work and then finally the system can go back to sleep and wait for the next tick from the real time clock。

So it looks like there are some benefits to be gained from this and knowing how to control the clocks in a system can play an important part in efficient design of an embedded platform。

So lets quickly look at some of the clocks that are present in such systems。

 one of them is of course the cis clock the system clock which is fed to the CPU core typically this is the highest speed clock in the system because you want to have the maximum processing power。

Occasionally， you might end up with scenarios where either a camera or a high speed peripheral like Ethernet。

Could potentially require a higher clock than what is actually being used in the CPU。

 but for the most part that's unlikely because the CPU still needs to be able to process the data coming from those peripherals at some level so it's very rare to find a scenario where the CPU clock is actually significantly less than some other part of the system。

Now apart from the CPU you typically have a large number of peripherals associated with a microcontroller after all that's what a microcontroller is right it includes the CPU and peripherals。

😊，And in a lot of cases， you want to have separate clocks for those peripherals。

 why because you might have a peripheral like the UART or you might have analog to digital converters that we will talk about later。

And these might actually not need to operate at the same speed as your CPU。

As we will see later for the STM 32 microcontrollers， for example。

The CPU core typically works at 48 megaherz or some frequency around that。

The U as we know is less than 1 megahertz and ADCs could possibly go up to 1 or a small number of megahertz。

 but unlikely to operate at speeds like 48 mehertz， you are not expected to operate at those speeds。

So why give them such a high clock because after all as we know that high clocks will also result in higher power dissipation so instead what is done is you actually derive different peripheral clocks that are fed to those parts of the systems and can just be used to trigger them in some sort of。

Close to optimal fashion。Then there is the RTC， right the real time clock， as I already mentioned。😊。

This is extremely low speed compared to the system clock。

 typically this would be in the tens of megahertz range。This RTC would be in the kilohertz range。

 a common speed is 32 kilohertz。Right。Whi also means presumably that it is low power but it is low power for two reasons。

 one is that it is a slow clock， but the important thing is it is actually not used for performing computation as such all that the RTC does is increment counter。

And at certain intervals， it can basically give a signal that wakes up the rest of the CPU to do some useful work。

So it does timekeeping， it allows you to operate even when the CPU is sleeping so for example if I want to sleep for one minute and then wake up my CPU doesnt need to sit there and actually count。

 it can just say you know Im going to sleep， wake me up after one minute。

And the RTC can count 60 seconds。And send a signal to wake up the CPU at that point。

So alarm and wakeup is one of the most common functionalities that RTCs do。

They can also be used for certain kinds of timetamping applications so if you have events that are not sort of happening very often the RTC just keeps track of time and every time the event happens you just basically look at what is the count on the RTC。

 the CPU wakes up， takes that count from the RTC saves it somewhere or sends it off to some other host that's collecting data and then goes back to sleep。

And that way you can do time stamping of events right every time that the event occurs。

 the CPU wakes up， looks at the RTC counter and figures out how much time has passed since the last invocation of this event or last occurrence of this event。

So the RTC is typically found in pretty much。All microcontroller systems。

 right and has some very specific use cases。Now， of course。

 comes the question of where are these clocks coming from right because as we already saw we have circuits。

 the digital circuits which are the gates and the flip flops， but those are。

Elements that just exist inside。The circuit itself。

The only other thing that is required for them to work is a power supply whereas over here we are talking about a signal that actually explicitly needs to toggle back and forth。

 it needs to go from 0 to 11 to 00 to 11 to 0 and so on right so we would like it to look something like a square wave。

😊，There are multiple ways of generating these signals in the basic circuit course you have probably already seen what oscillators look like right there are multiple ways of building oscillators。

There are things called Rrc oscillators which basically use a resistor and capacitor along with some kind of feedback element in order to create oscillations。

 there can be things using circuit elements called smiditt triggerggs right all of these can be used in order to create。

A clock like signal which is basically a square wave right and these Rrc oscillators can are very often in fact built in to most microcontrollers。

Right。Now， what that means is that if I just take a microcontroller chip。

 I can actually use it without even providing a separate clock because it has its own internal notion of a clock。

Which is great， I mean， it reduces the number of parts that you need to build a system。

The problem is Rrc ocillators in general are not very accurate right they are heavily dependent on the circuit temperature。

 the voltage supply， the environmental conditions including things like humidity and so on which you may not really have control over right。

So typically they are rated at something like you know a 1% accuracy or 5% accuracy now that sounds like 1% sounds reasonable until you realize that if I was actually trying to count the number of clock cycles in order to run let's say a digital clock a display corresponding to a clock and I had a 1% error then every minute I would be losing almost one second losing or gaining almost one second every hour I would be losing or gaining almost one minute so within a day I'm pretty much off by 15 minutes and it's not really viable way of running something like a clock and that's with a 1% error Rrc ocillators could potentially go up to a 5% error state and so on which makes them not useful if you really care about how accurate your clocks are。

So， what you do instead， there can be external crystal oscillators。

 right crystals are quads crystals they are literally made out of small pieces of quads that have a behavior that their oscillation frequency is purely determined by the physical dimensions of the system。

 and they can be made extremely accurate。And extremely stable。

 meaning that they don't really vary with temperature and environmental conditions。

So you can get crystal oscillators that are very high accuracy and low drift temperature sensitivity。

 but it is an external component they are sufficiently common that you know you have。

Sources of these readily available as chips that can be integrated into your design， but like I said。

 you know， it's still an extra component that you need。Now。

This is fine an oscillator either RC or crystal can give you one particular frequency。

 but as we already saw I would like to have multiple clocks within my system。

 I don't want everything to operate at 48 meHz at the same time I don't want everything to work at 1 meH either I want to be able to generate different frequencies。

And there are ways of doing that。One method is something called phase lock loops。

 which is a specific kind of circuit。Wwhich again is the details of how it works are out of scope of this course。

 but what phase lock loops or PLLs as they are called can do is frequency conversion。

They can up as well as down convert primarily they are used for up conversion down conversion is actually easy I'll get to that in a moment。

 but up conversion taking a frequency of let's say1 megahertz and converting it into 4 megahertz or 16 megaherz。

😊，How do you even do something of that sort， right because you are saying that I have a clock toggling at some slow speed。

 I want it to toggle faster than that。That's not in general， a very easy。Even conceptually。

So it turns out that PLs can do this， they have different kinds of oscillators and locking mechanisms by which they are able to generate multiples of your source frequency and lock onto that accurately。

And that's great news because for example， I could feed in something like a 4 mehertz crystal input and from that using a PLL generate a 48 megahertz internally that can be used as the clock for my system。

😊，Right。Now， going in the other direction is called clock division where I go from a high frequency down to a lower frequency。

 So for example， if I have a frequency F。All that I need to do really is you know。

 have a very simple digital circuit that says on this edge。

 whenever there is a one clockage over here， I make my output go high。

Now on the nextage I make the output go low on the nextage I make the output go high on the nextage I make it go low。

Automatically， you can see that this second signal is half the frequency of the first one。

What if I instead said on the first cycle， make it high？Skip the next cycle。

Wait for one more cycle and then make it go low， skip another cycle， make it go high， skip a cycle。

 make it go low， I've got f by 4。What if I do go up， skip two cycles go low， skip two cycles go high。

 I've got f by 6 so I am not limited to powers of 2 I can get f by 6 and so on but it is not as easy f by3 for example is not so straightforward right if I want to get a frequency of f by 3 and what is called a 50% duty cycle that is its on half the time of half the time it is not so straightforward to do it using this kind of clock division technique but it can be done usually what is done is a combination of clock dividers and PLLs it be used in order to pretty much create。

A wide variety of different。Clock frequencies starting from simple inputs。

And this picture over here is actually showing you the clock configuration settings that are available in the STM 32。

Environment。Now。This is something that we have you know this is a snapshot from the STM 32 cube IDE right so cubebe integrated development environment is the standard software environment that is provided by ST micro for programming their microcontrollers。

And if you create a project in that， pick any microcontroller you want and create a project with it。

 one of the options that you will see or there will be that you can actually choose the。

Clocks that are available in the system right you can choose the clock sources。

 you can choose the frequencies， you can configure a lot of things just by sort of making certain selections in this GI right the graphical interface。

As you can see， there are a couple of things to be noted over here one is that it already mentions。

There are two possibilities， one is that you can have an internal Rrc oscillator。

 right the resistor capacitor oscillator。Which it says is a frequency between 31 to 32 kilohertz。

Ideally it should have been exactly 32 kilohertz， but that's the point it's saying that it is not all that accurate it's between 31 to 32 kilohertz。

 on the other hand， you could give an external。Input of 32 kilohertz and the in fact。

 if you look at the number that's used， it's usually 32。768 kilohertz。Now。

 why this number because 32，768 is exactly 2 to the power of 15。

Which means that by doing clock division from this 320768 by counting for 16384 and then again。

You know， inverting every 16，384 clock cycles， I will get an exact one hertz or one cycle per second tick out of this。

So that's why crystals running at exactly the speed are common and can be used in order to provide the real time clock of a system。

Now， the interesting thing is you can see that you know。

 whatever clock is given over here is actually fed into a multiplexer。

What does this multiplexer do basically what it is doing is it is saying that any one of these different clock sources could be selected and fed into the RTC which is in the range of kilohertz in this case by default is the internal clock that is being fed to the RTC。

What are your other options you have another 48 megahertz Rrc oscillator。

Where again you could have replaced it with an input frequency which is crystal driven。

 which could be between 4 to 48 megahertz。And。😊，Once again in the configuration tool you can decide whether you want to take this or you want to take this in this case as you can see it is connected up to the external oscillator out here right this one is the one that has been selected。

That in turn goes through and comes out as a cis clock， your system clock of 48 meHz。

Now there are these things called prescaleers that keep coming up in multiple places out here。

 a prescalear is basically a form of divider just like I showed in the previous picture right as you can see over here this is sort of you can think of it as a prescalear by a factor of two this is a prescalear or a divide by 4 right those prescalers can be used in order to derive clocks from a master clock。

Right。Because of that， we can basically start with a high frequency and then prescale it down into the different lower frequencies。

Now， looking over here， you can see that there are many different clock frequencies that are created。

 so for example it says that the overall power system gets 48 megahertz。The AHB bus。

 the AmA high performance bus which is a bus used by the arm processors to communicate with what are usually considered high speed peripherals right。

 especially as there's something called the DMA which we will talk about later right thats again running at the full 48 megaHtz。

The cortex system timer， the timers are running at 48 megahertz， we be talking about those later。

And the F clock in some sense， is your core clock， that's the one at which your system is actually running。

As you can see in this particular case， because of the settings that have been chosen over here。

 all of these clocks are the same。If you wanted to make them different。

 you could basically choose either you know the multiplexes or the prescalers at different levels and get different values out here。

Now， why would you do that if you knew that your application for example didn't need everything to run at 48 megaHtz。

 certain things could be turned off or run at a lower speed。

 you can benefit in terms of power consumption by choosing your clocks properly。So。

 what are the implications of clocks in a microcontroller the first of course is it determines the performance of the system right high speed means that you can perform more computations。

But the flip side is it will consume more power。Now。

 there are certain interesting things that you can do with clocks。

 there is something called dynamic frequency scaling。

Which means that at runtime I am able to change the clock right this picture that we saw here is pretty much a fixed picture it says that I have all of these clocks that are determined by a configuration setting before the system even starts。

But there are ways and depending on microcontrollers， not all of them may support it。

 but some of them do support mechanisms。Thereby you can actually change the frequency of operation。😊。

At run time。Right。How this happens is that your PLs can be configured to work differently so they can actually change their frequency output it usually takes a few maybe microseconds or so in order to switch from one frequency to another so during that time you can't perform useful computations but after that you will either be working at a lower speed or a higher speed than what you were doing before。

Now， this is something that you are probably in fact used to in both your phones as well as your laptops。

 you might have encountered that， you know when you are just sort of。Maybe you know。

 reading a document or something or browsing through a mostly static web page。

Your system is quite slow and cool right， but then you turn on some video and then you know you're playing a game or something like that。

The fans kick in， the overall system starts getting warmer。

And why that is happening is that your CPU has basically responded to the fact that it has more load。

 more work to perform。Kicked up the frequency at which it's operating。

Which means that it is more responsive as far as you are concerned。

 you see it as he I am able to play a game smoothly。But the flip side is it's heating up。

 more powers being dissipated。Okay， so this can happen dynamically the most computers today actually have mechanisms by which the software can control at what point to switch between different modes of operation。

And apart from that， you can also choose many kinds of low power modes。

 so low power modes typically there are multiple such modes in every microcontroller。

The lowest power is usually what is called deep sleep。

 of course the lowest power is when the system is off。

 but something where you can actually get useful behavior is something called deep sleep where for all practical purposes。

The core system is cut off， the only thing that' is really working is the real time clock。

What that means though is that there is still something that is providing power to that clock providing a voltage supply。

 it draws a very minimal amount of current so that it can probably last even for months。

 possibly even for years on that real time clock。And then suddenly wake up and do something useful。系。

So those of you who have seen things where you know there is one button cell that powers systems for like ages and ages。

 this is the kind of behavior that it has it pretty much just goes into deep sleep until you press a button on the remote or something else which wakes it up。

And allows it to then you know respond to all the clicks that you are doing。

 send out infrared codes for turning on your television or something else like that and then go back into deep sleep。

Yeah。So all of this essentially。These implications come about because of the fact that you have multiple clocks and it's a question of how well you are able to use them for the various kinds of functionalities that you need。

😊。

![](img/6c72d5d97f2c077d2d1ff83a05703a9d_3.png)

![](img/6c72d5d97f2c077d2d1ff83a05703a9d_4.png)