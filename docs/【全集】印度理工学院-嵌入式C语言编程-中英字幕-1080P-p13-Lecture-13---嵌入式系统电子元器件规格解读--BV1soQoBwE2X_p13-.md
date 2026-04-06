# 【全集】印度理工学院-嵌入式C语言编程-中英字幕-1080P-p13-Lecture-13---嵌入式系统电子元器件规格解读--BV1soQoBwE2X_p13-

![](img/9e7c9a15a7ac6b45fce47b85c5469b37_0.png)

![](img/9e7c9a15a7ac6b45fce47b85c5469b37_1.png)

So far we have been looking at we have looked at different aspects of the physical infrastructure around the microcontroller right。

 for example GPIs。😊，And the communication protocol Us but one very important aspect of this is to also take a look at you know some details and to say okay。

How do I even know what a microcontroller has？And this information is usually provided by means of what are called data sheets。

 which basically their entire purpose is to sort of describe an electronic component in sufficient detail that you can use do something useful with it。

そう。What is important in terms of data sheets is of course to know what they are。

 they basically describe electronic components。But more importantly。

 you need to know what to look for and where。So what I'm going to do is to very briefly look at examples of。

A couple of data sheets， one of them is for the SDM 32 microcontroller。

 the C031 family that is being used in the examples that we are looking at。

And another one is basically for a standard red LED right and this is from the funnel web page funnel being a sort of reseller of electronic components so they have a data sheet corresponding to one of the LEDs that is available in their inventory and we are going to take a look at you know what we can infer from that。

So what we have over here is actually a data brief it is not quite a data sheet right and this is for the STM 32 nucle 64 bolts and if you look at it basically whats the difference between a data brief and a data sheet a data brief is more meant its not exactly a marketing document but it is meant more for getting a highleve picture of what a particular part or a component or something is going to do without necessarily going into a lot of detail about how it does it。

In this particular case for the STM 32 Nucle boards， what it tells you is， for example。

 it gives you information about the different families that are present in here， the Nucle C031 c6。

Nucleo F series， nuclearcle G series， L series， and so on， right？And。In particular。

 if you're located， it also in this case has hyperlinks that give you more information about each and every one of these if you were to click on them。

 but that is not our purpose right now。It gives you some information about common features it tells you for example。

 that all of these boards use an STM 32 microcontroller。In an LQFP 64 or 48 package。

 what is LQFP it refers to the type of package or the chip。Package that is used， right？

Not relevant for the end user， but very relevant for a system designer because this is the kind of path that you choose and the design of your PCB depends on the package that you choose。

Yeah。It also tells you a bit more about the boards。

 for example there is one user LED that is similar to the Arduino kind of system；

 it has two push buttons， one is a user push button and one is for resetting the entire system。

It uses a crystal oscillator， this is how it provides a clock to the system at 32。768 kilohertz。

 why this particular number because it is actually2 to the power of 15。

 which means that it can very easily be divided down to get like 1 hertz。signalant。

So it turns out that because of that people sort of chose this as a nice reference and it's common enough that you find it in other places。

 But does that mean the system works at 32 kiloherz No。

 there are other ways by which the internal clocking can be made much faster。

So I am not going to go through each and every one of these what is important is it sort of gives you a list of common features and also tells you something about what is specific to some of the boards。

In particular， you can find that there are some of the boards that provide you with USB connectivity。

 some of which have cryptography primitives built into them so they can actually do high speed cryptography。

 encryption， decryption and so on。The different kinds of connectors that are available on the boards。

The debugging capabilities and then of course it gives you a little bit more actual description of the boards themselves。

After that， it goes into information about ordering。

how you can order what are the different variants in which it can be ordered？

The marking which basically talks about the variance， the product codes。

 product identification and so on， right？Again。Not really important unless you are getting to the point of designing a system。

 but you should be able to look at a board and at least read some of this documentation and understand what it refers to。

Right。including things like the codification， what is the MCU series。

 the product line the package pin count and so on， all of this is useful to know because at the end of the day it impacts what you can do with a particular microcontroller。

The development environment， you know， the system requirements。

 these are actually a bit more to do with the specific tool chains that are provided as part from ST microelectronics。

And you know what demonstration software is there and finally the document revision history which actually tells you what were the changes made to the document itself。

 pretty much all data briefs and data sheets will have some kind of standard structure like this。

Al right， so this was with regard to the data brief for the nuclear boards。On the other hand。

 the data sheet corresponding to something like the actual。STM 32 c0。

31 or here right this refers to the specific microcontroller， not the board。

 it refers to just the chip alone。 And here it's actually a bit easier to see the different variant right。

 you can see the kind of packages it is available in one of them is called a T S S O P Another one is the LqFP that's the low quad flat package。

Then there is the UF QFP， which if you look carefully at it。

 you will see that the pins over here are actually literally almost under the package。

These two are and in fact， all of these are meant for what are called surface mount kind of technology for the PCB design。

 which is the most common form for any non trivial no no not non trivial but you know for any。

Even slightly complex form of PCB， especially involving microcontrollers and so on。

Through hole components are very rarely used in PCBs。

 they can only really function at fairly low speeds compared to what you need。

 and it is relatively rare to find throughhold type of microcontrollers except for things that are specifically targeted run at low speeds。

 in which case they might even be available in packages that can directly fit on redboards。

It is not unheard of in fact the atmega series for example has things that can directly be plugged into breadboards and that's perfectly usable。

 but whenever in terms of you know the use cases where you are designing a board and you want to have more functionality。

 the most common forms are some kind of surface mount devices。

So this sort of tells you about the different kinds of packages that are available。😊。

But the very first line out here is itself very informative right it tells you that the STm32 C0 series has an arm cortex M0 plus type of MC。

It's a 32 bit MC， which basically means it refers to you know the size of the registers internally。

It has 32 kilobytes of flash memory， which can be used for storing the program。

As well as configuration information。And 12 kilobytes of Ram。Interestingly， you know。

 you can have a larger program and a smaller amount of Ram the Ram is used for the actual running of the system。

 right the。All the variables the temporary storage what gets the program needs to get loaded into RA and then run from there。

 so the RamM is what finally determines what can run at the actual execution time。

 the flash can be used for storing additional information， the configuration。

 the actual program or parts of it which get loaded as and when necessary。

It also tells you that it has two USARTs， universal synchronous asynchronous receiver transmitters。

 of course we have primarily been talking about using them as Us。

 but this is sort of a superet of the same。It has timers which we will encounter later when we look at how they can be used for automatically triggering events that need to be responded to an ADC analog traditional converter。

Communication interfaces now what are these communication interfaces youll have to look through the data sheet to find out and finally it also says 2 to 3。

6 volts those are the usual operating range of voltages for this。Right。

And of course the features so the first page of a data sheet typically has a summary of the features right it basically talks about the core it tells you about the minimum and maximum operating temperatures。

 the different kinds of memories， various kinds of you features that it has clock management。

 how it can work with different kinds of crystal oscillators。And other kinds of oscillators as well。

 it also turns out to have an internal oscillator。W which you can use if you don't， for example。

 want to provide a separate external crystal。To reduce the number of parts on your PCB。

But as you can see this clock is not very accurate。

 it only gives you a tolerance of 1% or in some cases up to 5%。

What that means is your frequency could be off by  one to5% from what you expect。

Right in other words， not good for very。Accurate timing if you were to run。

 let's say a watch using this and use the 32 kilohertz Rrc oscillator in order to count seconds。

You would basically be off by maybe one or two seconds every minute right and you would rapidly lose time so it is not really meant for that kind of application whereas crystal oscillators can be very finely tuned。

Up to 45 fast Is， what that means is depending on the type of package that you have over here。

 you could have a different number of GPIs， right？And interestingly。

 so this basically says they are all5 volt tolerant。So you remember。

 we had the discussion about whether what happens if I。

Connect a 5 volt sensor when my CPU is running at 1。

8 volts or so in this case the CPU is not running at 1。8。

 it would be at something higher than that 2 to3 volts at least。

And what it says is that because of that， if you were to directly take an external peripheral。

 which is generating a 5 volt signal and connect it here。You are fine。

 your CPU is not going to get damaged， it is tolerant of 5 volts。

There is DMA which we will talk about later there is also 8D converters which can have up to 19 channels for conversion right there are timers there is a RTC what is called the real time clock right？

And the communication interfaces， right this comm IFs that was written up here more details about it。

 it basically says one I square sea bus。All of these we will look at later in terms of understanding what these buses are。

2 USARTs and1 SPI which can go up to 24 megabits per second it has debugging support and well these are more to do with the packaging itself and they are more standards in terms of compliance in terms of safety and disposability and lifecycl management of the actual physical parts。

So this was the one page summary of the data sheet。

 but then it starts going into a lot of detail as you can see here right it gives you a functional overview。

It talks about how the peripherals are connected。It gives you information about the real time clock。

 it describes the pins。And the electrical characteristics which includes things like how much is the minimum voltage。

 the maximum voltage， how much current will be drawn by it。

 what are the different sort of you know power management modes that can be available and finally also the different packages in which you can buy this。

Right。Soう。There is a lot of information in the data sheet as you can see， you know。

 the introduction basically tells you a little bit more about。And。The functioning of the thing。

 but for example things like memory mapping and the control registers are not covered in the data sheet right for that you need to go and look at the reference manual but this tells you exactly where to look so you need to look for this particular reference manual。

And in that， for this cortex series， it will give you information about how the memory map is constructed。

 which address is to be used for speaking with which register and which are the controlled registers that are available in the system。

And once you have that， there is also more information about the different variants of the family。

Each of which has some differences， the amount of flash memory， or maybe the number of GPIOs。

 the number of ADC channels， those might be the differentiating parameters in each of these configurations。

So。There is also a complete block diagram， which is worth looking at because basically what it shows you is that you know the CPU by itself is actually a small part of your entire system。

What you do have after that is voltage regulators， the internal clocks。

 the reset clock control the GPIO ports over here the H2D converter SPI。And you know。

 this entire bus out here which communicates with the timers， the USATs， the I square C interface。

 and so on。ok。So， knowing how to read this data sheet plays an important role in how you can make use of it and the kinds of things that you can infer from you know。

NowThe kind of uses to which you can put this， for example。

 if you need to get a microcontroller with a large number of ADC channels because it needs to collect data from many different sensors。

 or if you need something more than two USARTs， or if you need multiple SI communication capabilities in order to control other kinds of peripherals。

 right？Or the timers， as well see， can be used for things like pulse with modulation。

 which means that you can actually use it in order to control the drive for motors and things like that。

 Different families over here have different capabilities in those terms。

 This is of course the cortex M0 series。If you look at the ESP series of microcontrollers there will be similar data sheets that describe their capabilities if you look at the MSP 430 from Texas instrumentnstruments。

 they will have their own data sheets， pick AdML each of them will have their own data sheets。

Many of them will be similar in some aspects， but almost certainly they each one will have its own differentiating factors。

 so knowing what to look for and identifying which are the ones that are actually matter to you in terms of your design。

Will be something important in terms of how you build a system。

Or how you use a pre existingist system。Yeah。So， this is one other example of a data sheet。

 as I said this is from the Farll website， but it basically corresponds to the data sheet for a standard LED。

 which is the red emiting color which is made by a company called Multicom。

And it sort of gives you very brief features， but it is an LED it has only so many features you know it is not a very complicated data sheet right it tells you things including the physical package dimensions right and the tolerances of each of these meaning。

Okay， it's supposed to be 5 mm， but it might be off by up to 02 mm or so right so that's basically what it's indicating out here。

No rather you know 5 mm thats this is also in inches millimeters and inches。

 so this is not really talking about tolerances， what this is giving you actually is that these are the sort of you know nominal values and there is something else it sort of talks about the minimum values that you could potentially see over here。

Right。And yeah the tolerances are 0。25 mm unless otherwise noted。

 meaning that all of these things when it says something like 5 mm or here。

 it could be 5 plus or minus 0。25 mm。Physical。Real life， right。

 is not like a program where everything is just either a0 or a 1。 You have tolerances。

 You have some kind of inaccuracies in your measurements。

 And this needs to indicate that because when you are actually designing your。

Mechanical board you need to be aware of the fact that something which say 5Mm may not be exactly 5Mm it could be up to 5。

25 mm in this case。But what's more important or interesting from our point of view is the second part which talks about the。

The maximum ratings， right？It says， for example， that the power dissipation maximum is 80 millitts。

So where does that come from right we have to look at where is the power dissipation inside the LED going to come from。

One of the things there is whats called the peak forward current and it says that the maximum current that it can take without getting damaged is 100 millamps。

But that should only happen at a 11th duty cycle in other words。

 if I continuously try pumping 100 milliamps through this， right？For more than 0。1 milliseconds。

 I could potentially damage my device， but if I have00 milliamps for about 0。1 milliseconds and then。

For at least nine times that long， in other words for about 1 millisecond after that。

 I don't pump 100 millamps through it and then once again I have a short burst of 0。

1 milliseconds of 100 mills。That should be okay，LED will still survive。

 that's basically what this piece of information is telling you。

On the other hand the continuous forward current can be 20 millms that is what it is rated for in fact。

 when you are doing your current limiting calculations this is the number that you should ideally use right use 20 millms because it says this is the current it can safely tolerate in a forward direction。

It also says that the reverse voltage is 5 volts what that means is that if you have。

 if you accidentally or intentionally connect。The voltage is in the wrong direction。

 right you switch the anode and cathode of the diode and connect them the wrong way and you put effectively Was of minus5 volts across it。

Anything worse than that is going to damage the diode。Right。

And the derating essentially says that once you go above 50 degrees centigrade。

 the current that you are allowed to sort of pump through it sort of decreases。

 you shouldnt be trying to send too much current because as it is the system has got hot。

The behavior of the semiconductors also changes slightly at higher temperatures。

And trying to send too much current through it is most likely going to damage it。

The operating temperature range is specified all of this once again as for system designers but。

If you happen to find yourself in Antarctica and wonder why your microcontroller is not working。

 be aware that there are limits on where how much temperature your system can tolerate。And of course。

 the other interesting thing about this particular data sheet is that it also gives you the actual diode characteristic right which basically tells you why this you know the 20 millims at around 2。

2 volts of forward voltage is what it is。Sort of nominally expected to operate at。As you go to 2。4。

 2。6， you have gone above 50 milliamps and that's most likely going to start damaging your system。

It also tells you about the wavelength characteristic which tells you why it is basically red in color right you have a nice thing between 600 to 615 nanometers which is in the red range of the visible spectrum。

😊，It also gives you more information about the intensity and so on which I am going to skip over but you can look at if you are interested so the bottom line is these kind of data sheets provide a lot of useful information not just for the system designer but also the system end user right in order to know what the capabilities of your system actually are and knowing how to read the data sheets is very important from a practical point of view。



![](img/9e7c9a15a7ac6b45fce47b85c5469b37_3.png)

![](img/9e7c9a15a7ac6b45fce47b85c5469b37_4.png)