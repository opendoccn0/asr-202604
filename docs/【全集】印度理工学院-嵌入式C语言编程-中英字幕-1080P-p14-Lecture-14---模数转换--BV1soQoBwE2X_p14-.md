# 【全集】印度理工学院-嵌入式C语言编程-中英字幕-1080P-p14-Lecture-14---模数转换--BV1soQoBwE2X_p14-

![](img/f98cc2ef59d851ab4d52bc9913455914_0.png)

![](img/f98cc2ef59d851ab4d52bc9913455914_1.png)

We are now going to talk about one very useful aspect of that is often integrated into microcontrollers called analog to digital conversion。

The first question is what do we mean by analog right analog in general refers to things we are using it to refer to things that are continuously variable right as opposed to digital which usually switches between 0 and 1 I mean they are essentially binary they have two different values that they can take whereas analog can take on a range of values right。

Now。What does that mean where would you actually come across something like that in real life everywhere right so you could start with something like maybe you have a temperature sensor which could be a thermoestister which ultimately sort of says that you know the resistance of that block or the current that passes through it is going to be related to the temperature of the system？

You could have light sensors which basically generate some kind of current that's related to how much light is falling on the sensor。

There are pressure sensors which are usually on the principle of piso electricity。

 where the amount of pressure thats applied will change the。

You know voltagetage current characteristics of the system。Humidity sensors， force sensors。

 gas concentration， sound right at the end of the day sound is a real physical quantity。

Its measured using microphones， what does that mean a microphone has some kind of mechanism that takes the sound waves and converts them into varying currents right or voltages which in turn can then be。

Sort of， you know。Digitized as we will see later and handled inside your processor。

 but the signal itself is an analog signal。Position sensors。

 right things which are actually looking for how much have you moved。

 how far have you moved in a particular direction are usually also analog。Things like ST sensors。

 pH sensors， right moisture sensors， all kinds of things that you use in the context of agriculture。

 farming， soil management and so on， most of them are dealing with analog quantities。

So what that means in other words is that if you would like your microcontroller to talk to the outside world。

 you need some way by which you know these things can somehow be converted into a form that DMMC can。

Interact with it。So the problem over here is that the MCU， the core of the MCU， the CPU。

 the processing unit。Doesn't work with analog values， right It only works with numbers。

As long as they have already been converted into binary form。So。

 what that means is we basically need to take our analog values and convert them into binary before we try to make use of them。

And。A common way by which this is done is to say that， look。

 I had some kind of an analog signal which may be you know this orange curve that we have over here right is the actual nature of the analog signal。

But I can't store it at every single point over there。

 what I' am going to do instead is look at what is the value at this instant of time。

 then again look at the value at a certain later instant of time， this one， this one。

 basically what I am doing is sampling。Rather than trying to somehow tell me exactly what the value is at every single instant of time。

I'm making the assumption that if I have sampled often enough。

I will be able to answer the question if you ask me what was the value at the instant 1。

267395 seconds after the system started， I don't know but I do know what it was at the 01。23 and 1。

24 seconds。And from there， I can sort of， you know， make an interpolation and say， hey。

 is probably close to this。So I don't really know the value at each and every instant of time。

 but I know it at sufficiently many instances that anything else I can kind of interpolate and tell you what the value was probably close to。

Right。Now， obviously， there is a problem potential problem there， as you can see， for example。

 you know， in something like this， right？😊，The actual signal dipped and then went back up。

 but there is no way that I can store that information by just having these two values out here。

So what should I have done， should I also have sampled at this point？Then， you know。

 maybe at this place， I would certainly find that， hey。

 if I actually also sample over here it's a waste because， you know。

 it's not really telling me anything extra about what's happening。😊。

Now there is a lot of theory behind how this works and in fact in a signal crossing course you would learn a lot about how to go about deciding what kind of sampling needs to be done and so on。

But there are some fundamental principles that govern how to go about deciding this。

Out of scope of this particular course， so for now we are just going to say that you need to understand that sampling means taking a real world analog signal and converting it into a set of numbers at different instance of time。

So that's discretization。😊，In time， you are making it discrete in time。

 you are sort of breaking time into discrete steps。Now。

 that's not the end of the story because after all， like I said。

 what gets stored inside a CPU is not a real valued number。

It is an approximation to a real valued number based on a certain number of bits I might store an 8 bit value or a 16 bit value or a 32 bit value。

But for example， I can never store the value of pi。

 which is an irrational number with an infinite number of digits。Exactly。

There is no exact way of storing that in a digital representation I may be able to store it up to three decimal places or 10 decimal places or if I want if you absolutely want it you can store pi to 100 decimal places or even to a million decimal places the point is you will need a number large enough to store that many decimal places and still the million plus one place is round of there is a round of error out there。

Right。Rather than worrying about all that， what we instead say， hey， you know。

 we know what kind of signals we are dealing with。Let's decide on something which basically tells us what is the different amplitude levels that we need to store。

And make sure that we have enough such amplitude levels that we have a good way of recovering the signal。

So let's say that you know my orange curve over here had this kind of a behavior。

 I chose these red lines out here as my possible amplitude values to be stored。

What does that mean it means that the actual value that gets stored would look something like this I would look at this time instant find out which is the nearest red line to it。

 not the orange。😊，Right。And store that value which basically looks like zero until the next time instant。

 remember I'm quantizing in time also。At the next time instant。

 I go and look which is the nearest red yellow crossing。That I get to。

 and it turns out it's this value， so the green basically jumps from here all the way up to here。😊。

It then goes here。As you can see from this， it is sort of approximating the shape of the original curve。

But。Clearly， there is。A difference between what the green is showing versus what the original orange curve looked like that is something we live with right we basically say that I wanted to discretize in time I wanted to discretize in amplitude once I have done both of those I end up with what is called a digital signal。

And this process of converting from this orange curve to this green curve is what is called analog to digital conversion。

And it is performed by circuits that are called analog to digital converters or ADCs。It。

So there are a couple of properties of ADCs that you at least need to be broadly aware of。

 although how exactly they function， how they are built is out of scope and Ill not be getting into those details。

what you do need to know is that for example， there is some range of values over which an ADC works。

 which is usually called the full scale range of the ADC。

ADCs are usually considered to convert to take an input voltage and convert it into a number。

You could have something which is an input current and convert it to a number but。

Without loss of generality， I am going to assume that your input is a voltage。

 right the principle doesnt change。The ideal ADC， what it says is I have this range of input voltages and I have a range of output numbers which goes from from 0 up to some n max。

Okay， what is that n max I'll have to decide that later。And the ideal ADc。

 which is shown by this orange line over here， essentially would gi the output 0 corresponding to an input of Vm。

Now， I'm intentionally calling this v in and not zero because there's no fundamental reason that the。

Minimum input or ADC has to be 0， it could be negative right so it could be that there is a certain range of values across which the ADC works。

Wwhich get converted in a certain way you could make a choice that this beammin is negative and for a negative value the ADC returns to 0 or you could decide that the ADC actually has to return an actual tools complement number so that positive and negative are handled properly and so on。

Or you might say that at the circuit level， I will make sure that I push everything up so that it goes from0 to something else and then convert it。

All that doesn't matter， right the point is there is a certain range of voltages。

And there is a certain range of numbers。The ideal ADC would actually say， you know。

 for as I sort of go linearly across this， this n value that I output will just follow that curve exactly。

That straight line， exactly。Now this green line that I have instead is something which is intentionally a little bit woy。

😊，What it says is。There' is a little bit of non linearity right it's saying that for certain input voltages the output code that comes out from the ADC。

over here is maybe higher than what it should be because the orange curve is what it should be the green curve is what it is it is a little bit higher than what it should be on the other hand out here for example。

 the green curve is below the orange curve。The output code that I get is slightly lower than what I expect。

Now why does that happen， it is because of the way circuits are built right there is some kind of inaccuracy。

 there is some nonideity， you can't do anything about it， you have to live with it。Okay。

So such things are possible in other words this is probably what the possible characteristic looks like。

 it' is not always this kind of a shape it might be very closely tracking the ideal scenario or it might be completely off by a much larger amount。

 it depends on the quality the how well the ADC has been designed and how well you are able to build it。

And how lucky you got at the end of the day？So， like I said。

 the output range of the ADC is typically an n bit value。Because it's a binary number。

whichch means that if you have n bits and you are treating them as unsigned binary numbers right so I am not worrying about twoth complement and so on basically the output range becomes 0 as the lowest value all the way up to2th per power of n minus1 as the highest value。

Ideally， what we would like is that women gets mapped to the output code。ゼロ？

V max gets mapped to the output code2 to the power of n minus1。Right。

Which means that everything else in between is based on a step size。

 I have v max minus v in the total range and within that I have two to the power of n different steps。

So sort of the increment that I can get on each step or there is。

1 by 2 to the power of n of this v max minus b in。Right。

So to take some concrete examples right you can let us look at the number that n is equal to 10 what that means is the smallest number that I can get is 0。

The largest number is 1023。Once again assume that my V min that I am trying to digitize or trying to a2D convert is 0 volts v max is let's say 3。

3 volts maybe it's the power supply that' is being used for the microcontroll what that means is that your step size is 3。

3 volts divided by 1024。Which is this number， which is approximately 3 millivolts， right？

And this number is called the resolution， so what this is saying in other words is because I had these thousand steps。

 I can basically measure some voltage down to an accuracy of 3 millivolts。Plus minus， right？

What that implies is that if I was actually trying to measure。

 let's say some electrical signal in the brain or a muscle potential or something。

This is probably not good enough right because you are talking about microvolts over there。

 but then the problem that arises is。Is this even the right application because microvolts kind of voltages have other problems you it's not just an issue of hey。

 maybe I need like n equal to 20 over there。That' is not good enough because what ends up happening over there is there will be physical noise associated with the system there will be noise in your amplifier。

 there will be noise in your analog circuits， there will be noise nonlinearities or nonideities in your A2D converter。

All of which add up and tell you that you know what， it doesn't matter if you put 20 bits over there。

 only 10 of them actually make sense。Okay， so the number of bits is something that you have to choose carefully。

 it depends on your application， it depends on your signal。

 it depends on what's called signal conditioning， how well are you able to improve the signal or amplify it before you try quantizing it。

So quantizing or digitizing are sort of the same concept， at least here。

Now a word about sampling rate right we already saw that you could take a analog signal like this and convert it into a discrete time signal。

And what you can see is there is a certain sampling interval out here。

 there is a time T between samples that you can see out here， right。

And what we usually say is that t is the sampling interval and Fs is equal to 1 over t is called the sampling frequency。

The question we might ask is， what sampling frequency should I use？

In order to get a good picture of what is。What the original signal was。And on the face of it。

 it looks as though you know， if you keep increasing this Fs， that is you keep decreasing t。

 you get finer and finer details over here。😊，You will get better capture。Right？

The problem is you have more numbers to deal with， you get more data to process。Right。

So you might say hey so what I can't afford to lose any information right now it turns out that there is a whole amount of theory out there which actually tells you that beyond the point you are not gaining anything by actually sampling with lower and lower。

Intervals right， and this is called the Nquist criterion。

Which tells you that you can sort of understand what kind of frequency content this signal has how fast is it varying in other words？

And based on that， you can then say okay this， if I sample at this rate。

 I will be able to reconstruct the original signal back with a high degree of fidelity or accuracy。

And if I sample it anything faster than that， I will not get any improvements。Okay。

 so it is a very interesting result when you think about it right and can be used in order to determine what is the rate at which you actually need to sample and the bottom line is once you go beyond that rate。

You are in the point of diminishing returns you don't really get any real benefits by sampling faster than that。

 of course practical matters are slightly different you do need to sample a little bit above what is called an equitrate。

 but going significantly beyond it does not help。So all of this in other words is determined by the signal characteristics。

 which means that it is not as simple a problem as saying hey。

 I'll take the fastest possible ADC that is available to me and use it。

 you need to choose an ADC which meets your requirements you need to understand the signal that you are working with and choose an ADC that is good enough。

And at the same time， provides you with enough information that you can perform useful computations with it。

So what happens when you are actually trying to put an ADC you know activate an ADC in a microcontroller。

 it turns out that for the SDM 32 for example， you can actually choose right you I mean unless you explicitly activate and say that you know this pin。

Is going to be treated as an E2D converter only after I select this particular in4 over here does this thing the PA4 basically turn on and say this is going to be ADC 1 underscore in4。

Meaning that I can connect an analog signal to the spin now。

And then write code inside the microcontroller that will sample that。Okay， by default。

All pins are not considered active for analog， I can't really activate them。

 I need to explicitly turn them into analog mode so that I can use them。And。

Or I need to have some kind of setting by which I can actually activate the analog mode and activate the ADCs for sampling。

Now it turns out when you look at this thing out here。

 you will find that there are a whole lot of different parameters that need to be set for a2 de conversion right there are many terms you will come across。

I'm going to be touching on very few of them over here right what you actually need to do is actually look into the reference manual for the ST micro series and go through those in order to really understand how to use the ADCs to their full capabilities。

Examples of the settings that you need for different ADCs are for something like the prescalealar。

 we already sort of briefly saw the prescalealar in the clock settings。

And what it basically says is that it allows the ADC to work on a clock which is a divided version of your master clock right you can sort of go down to a slightly lower frequency which is more suited for the sampling rate that you want and then use that for your sampling。

You can also configure the resolution you can say you want it to be either 12 bits or 10 bits or 8 bits now you might wonder why I would want to change that and it turns out that the kind of ADcs that are actually used over here are very often something called successive approximation ADcs right meaning that。

They take more time to convert a 12 bit number than to convert to an 8 bit number。

So you could potentially do faster sampling by just going for8 bit values。

If that is good enough for you right if you find that your signal only requires 8 bits of resolution there' is already too much noise in it going to 12 bits is not really giving you useful information fine just stick to 8 bits and it could probably finish the conversion faster and consume。

Less power。And consume less area because storing 8 bits requires fewer。Memory locations。

 then storing 12 bits per sample。There is also implicitly some kind of alignment that you can do。

 which is the interesting thing is supposing you actually have only 10 bits of data。

When you actually read it into the register inside the microcontroller。

 you don't have a 10 bit register， you either have a 16 bit register or a 32 bit register。

And you can sort of implicitly give it instructions for what alignment to use now it might seem obvious that you know right alignment is the way to go。

 which is that you just take your data put it in the LsB bits of the signal and just sort of you know pad it out with zeros。

Now， okay， that's all right if you are just trying to deal with it as a number。

 the problem is what about you know。If you are dealing with positive and negative numbers。

 if your ADC had a plus n minus range， then there should not really be zeros。

 it should be a s extension of what you have out here。

The alternative is what's called left alignment where I could do something like this where the important bits。

 the actual ADC bits go into the left part of the data。Once again。

 these are options that you can use in order to tune the behavior。

What is probably most important as a designer is that you need to choose the right resolution for your system。

 the other things are more sort of secondary in the sense that they are more in terms of tuning the behavior of your actual performance of your system。

One other sort of important concept to keep in mind in the context of ADcs in a microcontroller is that。

Typically， you have。What are called multiple channels。Right。And the idea is that you use a single。

Alog to digital converter， but it has multiple inputs。

And these inputs can basically get multiplexed into the single ADc and what the ADc can then do is it can quantize in one or in2 or in 3。

Depending on which channel you have chosen。So by just having one physical piece of hardware and one multiplexer。

 I can perform conversion of multiple different signals。Now， the flip side is that。

There are a couple of things that happened one is， lets say that there was a temperature and humidity and moisture value that I wanted to sample。

Because of the fact that are time they are being multiplex like this。

 there is no way that I can get all three of them at exactly the same time instinct。

Because I'll first have to convert this， then this and then this。

And what that means is there is going to be some time taken for converting in one。

After which I can start converting into after which I can start converting in three。Now。

Especially in applications where your sampling rates are fairly low right this may not matter because the time between samples is probably an order of milliseconds and this time for sort of switching between one to the other is probably in the microsecond so you don't care it is fast enough。

But for applications， for example， like you know， software defined radio or other things where your sampling rate themselves are very high。

The difference in time between different samples might be on the same order as the sampling interval itself。

Which means that the time instance at which you are getting your data are actually sufficiently different that you need to compensate for that in your algorithms。

Now thats as far as the sampling itself is concerned across channels。

 but there are a lot of settings that you can use， one of them is what is called a scan setting which basically says that the microcontroller can be configured to automatically scan across channels one after the other。

And the moment I ask it to convert in one， it will then immediately go on in2 and then in  three after it has finished in one。

I can also use the sequencer in order to determine the sequence in which to do this it could do in one。

 then in3 and then in two and so on， you could change that around。

And yet another thing that can be done is you can go into what's called continuous mode sampling。

 right？To some extent， the picture that Ive been showing all this while where I am just taking a signal and digitizing it you know into small steps is continuous mode sampling where I want a large number of samples of a signal。

But I might also have whats called just event based sampling right maybe once in every second I just want to see what the temperature is like that is not really enough data to find out the fine grain variations in temperature。

 but maybe it is good enough for what I have in mind。

So if that is the case then I don't do continuous sampling， I just sort of do event based sampling。

 maybe I set a event which wakes up my microcontroller once every second or once every minute。

 looks around samples all my sensors。Sends them off somewhere and then goes back to sleep。Okay。

 so continuous sampling would basically say as soon as I have finished sampling something over here。

 go back and sample it again， of course if there are multiple channels and finish all of them and then go back to the first one and repeat。

😊，But obviously that is going to consume a lot of power and may not be what I want in the first place right so you can basically change that around。

Now there is also。A notion of what's called the sample and hold circuit tree inside an ADC。

 which is basically saying that you know， you have a signal。Before you can convert it into a number。

That takes a certain amount of time the conversion because there is some circuitry which actually goes through a few steps in order to convert so what do you do during that time the signal might change。

To prevent that from happening what you do is you briefly close one switch over here。

 let that signal come onto this capacitor and then open the switch again。

And the idea is once you have opened the switch， this capacitor will just hold the last voltage that it solve from here。

It will hold that value for a certain amount of time and that is what is used for conversion and by sort of this closing opening you are able to sample the signal at different time instants and make sure that those different values are the ones that get converted into numbers。

Longer sample and hold times give you usually better conversion because it gives a better chance for this capacitor to exactly take the voltage that you have here。

 but it also means slower conversion rates because you have to wait for a certain amount of time and then do the conversion。

So for very high speed applications you don't have long sample and hold。

 you need to keep this as short as possible， but at the same time you want it to be such that you know the conversion also happens in a meaningful manner。

So once again， the sample in whole parameters are things that can be controlled。

Using the different settings that are there in the configuration of the ADC。

And one of the more important questions that you need to answer as far as A toD conversion is concerned is when should I start or rather when should I do a conversion right like I said you could have an automatic conversion process which is typically what you want when you are taking a realtime signal and trying to convert it into something that's when things like Nquisrate and so on come into the picture right you sample you convert。

And repeat this process， that's it right as soon as you have finished a conversion。

 you basically go back and repeat with the next sample。Right。

So you then choose something which is more or less sampling at a high enough rate that you get。

High fidelity reconstruction capability for your signal。It also means higher power consumption。

 it means that you are sampling the signal at whatever you know your rated system speed is。

On the other hand， like I said， you might basically have something that is triggered which could be either an explicit request from software right every every now and then your software basically says a read and analog value from here。

And。You know， the system basically goes， triggers and analog traditional conversion and gives you back a value。

And the alternative would be to basically say， okay， you know， I have some kind of a。

Event that is generated perhaps by a timer so there is a timer which basically automatically generates some kind of a signal once every second or once every minute and based on that my analog traditional converter kicks in performs a conversion and gives me a number。

So how you trigger the conversions is also something that can be controlled from software。

So to summarize what is the purpose of ADCs in the first place interface with the physical world right because the majority of physical real life signals are analog。

We have various kinds of sensors that can take those analog signals and convert them into voltages。

And then I need to take those voltages and convert them into numbers。

There are many parameters that you need to be aware of of an ADC， one is the resolution。

 the other is the full scale or the full range of conversion， the maximum sampling frequency。

 all of these are properties of the converter。And also are determined at the end of the day based on what kind of signal you are trying to convert。

They are very common in MCU applications right and you can in the context of MCUs in particular。

 there are specific ideas such as the multichannel values。

 multichannel signals and sequencing across channels and triggering that you need to be aware of and need to keep in mind while designing systems with H2D conversion。

So here what I'm showing is an example of how we can use。The Arduino type of coding。

 not the basic C level coding。In order to read an analog value right and I just want to sort of use this in order to illustrate a couple of different things。

1 is how you would go about you know once again something like the analog pin PA0 this is one of those parameters right the hardware abstractstruction layer takes care of it。

 it tells you that you can use this number this token pa 0 in order to indicate。This particular pin。

 the a0 that is to be used for the sampling。The setup part of your code basically says two things。

 one is it sets up a serial communication by straight away just using the serial interface and saying begin at 9600 right？

Now。Part of the reason why in this course， Im going to be looking a lot more at other examples where we go into more details of the C code。

I because the Ardueno kind of interface abstracts away a little too much sometimes and we will look at specific examples of that later。

On the other hand， I will also be using the Arduino type of code because it allows us to get a good feel for you know。

 what are the ways of。Using the different interfaces on the microcontroller in a very simple and straightforward manner。

So what is it that the Arduino has done Arduino type of code has done over here。

 it allowed you to basically just initialize the serial port you don't need to worry about which pin it is connected to you don't need to worry about the settings on the pin you don't need to worry about how to initialize those pins into output mode what pull up and so on if at all required right all of that is sort of hidden behind this one function call。

But what it has done is it sort of also implicitly assumed that you wanted eight bits， no parity。

 one stop bit。which is the most common kind of scenario but it didn't really give you an option at all over here you just assume that that' is the default now that's great when you are able to work with defaults when you want to work with different settings it becomes a little bit more difficult and you will often find that in order to get the best functionality out of your MCU application you can't really stay with the Arduous style of code you need to drop back into a version which allows you finer grain control over the different settings。

For now， Im just using this to demonstrate the。You know how to communicate with the peripheral in the first place。

 so I'm going to leave aside this and you know use the easy to explain code。

The pin mode analog pin input， whats analog pin， it is this hash defined that we had out here。

I'm using input as a token。Into this pin mode function。

which would ultimately behind the scenes go in and basically write into some settings register in my GPIO port and say hey。

 this particular pin which corresponds to PA0 should be configured in analog mode which means that the ADC needs to be set up。

 the sampling frequency for the ADC needs to be set up。

 whatever you know the mode of conversion lots of defaults basically need to be set。

All of which get hidden behind this one function call。Right。Then what do we do in the actual loop。

 I simply go ahead and say analog read。What does this do this is an actual trigger this is a trigger event right so unlike a continuous mode conversion where I basically say hey。

 you know， I turn on the ADC and it just goes into continuous mode。

 this is saying this is software triggered。Only when I call this function analog read will it actually writes some value into a particular register which triggers the analog conversion。

 wait a certain amount of time， get back the value from the register。

Convert it into a number for you and finally put it into this register called ADC value。Right。And。

The good thing is over here all that we really care about is can I print that value can I look at it right and finally what I do is I put in a small delay between readings just to sort of make it you know easy to read what is going on。

I wait for one second between readings。So， what does my circuit itself look like。

 what I've got here is a model of a potent meter。Circular knob， which as I turn this around。

 I should find that you know， the voltage that is going into this a0 pin。

Varies between what I have over here， which is the ground potential which is connected using black to this GND pin。

And this red wire， which is VCC， which is 3。3 volts。This potent meter signal， right。

 the green wire is connected to a0。What this means is at any given point in time as I turn this right by clicking and turning around on it。

When its at the leftmost point， it' is basically going to send a voltage of 0 volts on the S。

 the signal。At the rightmost point， it will send 3。3 volts and somewhere in the middle it will send。

11 and a half 1。65 volts， right， which is halfway and all the values in between。

What my A2D converter should do is every time I run the analog read， it will sample。

The value that is seen on a0。Convert it into a number。And print it out。On this on to the terminal。

So let's run this right when I run this you can see that yes it's printing out ADC value 000 and you can see that there is a one second pause between values。

What I can do is I can basically click on this and slowly drag it upwards and you can see that the numbers start changing。

You can see that it is going up and up and up and when I reach somewhere near the top it has come close to 500 and as I go all the way and pull it to the other extreme now I find that when I go beyond that it basically sticks at this point and the value has become 1023。

Why， because by default， what this has done is it has done a 10 bit conversion of the data。

So the range of values between 0 to 3。3 volts was converted into a number between 0 to 1023。

Wwhich is what is coming out depending on the value from this potent meter right and as I change it when I go roughly halfway I find that the output becomes508 exactly halfway would have been 511 probably。

but you know that depends it's an analog value， I'm not able to control it that well out here。

 but it's close enough。So this is just a demonstration to show you two things。

 one is how exactly the communication happens。How the triggering of the analog conversion happens。

And more importantly， the fact that the Arduinal sort of hides most of that complexity the Ardual style of coding。

 the sketch style of coding hides most of that complexity from you right you basically just call the analog read function and the pin mode function。

That has automatically。Set up the A2D converter， activated it， set it to 10 bit mode of conversion。

And is also set to manually trigger so all of these things have sort of been either done explicitly as part of one of these functions or are the default values that are present in the system。

系。😊，It obviously makes her life much easier in terms of how you use it。

 but it has its own drawbacks if you think about it from the point of view of what level of control you can get。

If you wanted for example to increase the serial speed or if you wanted to change this to 12 bit values。

 it is not so straightforward to do it using this kind of code and you would find that you need to fall back to the regular C code in order to get that level of control。



![](img/f98cc2ef59d851ab4d52bc9913455914_3.png)

![](img/f98cc2ef59d851ab4d52bc9913455914_4.png)