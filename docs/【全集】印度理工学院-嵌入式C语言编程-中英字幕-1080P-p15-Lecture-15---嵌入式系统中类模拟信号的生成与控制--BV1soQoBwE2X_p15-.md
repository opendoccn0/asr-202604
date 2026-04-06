# 【全集】印度理工学院-嵌入式C语言编程-中英字幕-1080P-p15-Lecture-15---嵌入式系统中类模拟信号的生成与控制--BV1soQoBwE2X_p15-

![](img/51438854f4d69206230dfe1a98db2897_0.png)

![](img/51438854f4d69206230dfe1a98db2897_1.png)

Okay， now we are going to look at the topic of pulse width modulation。

So in order to understand pulse with modulation， the first thing to understand is what is digital to analog conversion right we have already looked at analog to digital conversion。

 we know that there are sensors that can。Pick up real world signals and convert them into voltages and the analog to digital would basically take that voltage and convert it into a number。

There are some cases where I want to do the opposite， which is to say that I have a number。

And I want a voltage that is representative of that number。Right？Now， there are many applications。

 as we will see for something like this。An example of this would be。

 let's say that I want to generate a voltage in the range of 0 to 3。

3 volts right and maybe my numeric input is。10 bits just like the ADc was 10 bits。

 maybe my Dc digital to conversion is also 10 bits， so I give it a number between 0 to 1023。Now。

 what happens is that let's say I wanted to generate a value of。Corresponding to the number 400。

What would happen is I would take this 400。Multiplily by 3。3 volts divide by 1024。

 which is the step size， 3。3 volts divided by 1024 is your step size。Which means that the number 400。

Should ideally correspond to the number 1。289 volts。Now。

 clearly this is already you know overspecified because I know that my resolution is only 3 millivolts。

 so I can't really get 1。289， I can only say 1。289 plus or minus 3 millivolts basically， right？

And not just that this is an ideal value in reality there will be the quantization noise which means that there is actual resolution step size that you have。

 there will be random noise which could be temperature related it could be related to how the circuit was built and there could be nonideities which means that the number 400 even though ideally I would want it at 1。

89 volts or so might end up getting mapped to something higher or lower in a systematic fashion every time I give the number 400 it might give me a wrong value off by a certain amount thats more like a systematic deviation rather than a noise which is expected to be random。

But the bottom line is I there can be scenarios where I would actually like to see this kind of behavior。

 I give it a number， I want to see a voltage that is related to that number。So。

 what we do instead the alternative approach so the bottom line is yes。

 just like we built analog to digital converters， it is possible to create digital to analog converters as well。

Right？And they would take in a number and they would generate a voltage that is proportional to that number。

The point is in a lot of cases it turns out thats a bit more complicated than we really want the circuit for doing the digital dialogue conversion is not a very trivial circuit it does require a certain amount of work。

It's not the most complex circuit in the world， but you know we would like to simplify if we can。

And here is a way of simplifying it right basically what we say is let me look at some kind of a high speed clock where I have some kind of clock period and a frequency so that t is equal to 1 over f is the clock period。

And what I do is I basically generate a signal which is you know。

 all I do is the signal is either  zero or 1， its this blue curl that I have out here， right？😊。

So I say that I'm either going to be at zero。Or I'm going to be at one。

And the way that Im going to do it is I will switch over from0 to 1 for maybe two clock cycles。

Then Ill switch back to zero for three clock cycles， go to one for two clock cycles。

 go back to zero for three clock cycles and so on。And what effectively happens as a result is that at the output。

 right somebody who is seeing the signal from the outside。Especially if you sort of see this if this。

Switching is happening fast enough， I am not really going to see each of these variations。

 what I'll end up seeing is some kind of an average value。😊。

And what is that average value going to be determined by？

How long was the signal on versus how long was it off？

So I have some overall period of the signal which is given by this ton plus Toff。Out of that。

 I have some time for which it is actually on。And this ratio Ton divided by Ton plus T of is called the duty cycle。

Okay。Now， that duty cycle multiplied by the actual voltage corresponding to the on value。

is going to give me my long term average value at the output。In this case。

 if it's on for two cycles or for three cycles， I can expect that 2 by5 or 40% is my duty cycle。

And as a result， if I had 3。3 volts as my plus supply， I would get 40% of 3。3 volts。

 which is around 1。29 or so or 1。3 volts as my actual output。Thank。

So this approach is whats called pulse with modulation。

 basically what it' is saying is that you can think of this part over here as a pulse。

Wwhich is a part of an overall time period and by changing the width of this pulse。

 that is for how long it is high。I can get pretty much any average value between zero by just keeping it off all the time。

2 BDD by keeping it on all the time。Right any value in between can be obtained by changing the。

Dutty cycle of this pulse。So pulse with modulation basically depends on or relies on a high frequency clock。

And some kind of a timer that basically counts up to Tion。

And then up to T off and during that time while it is。

In Ton some signal is kept on after that the signal is turned off and by controlling that I can basically get any duty cycle that I want。

The resolution， how fine can I sort of vary the output that I see is going to be determined by T。

But you also need to understand that the actual voltage that I' am going to see over there is not exactly that you know duty cycle into Bdd it is only that value on average over a long term average so how do I get this averaging。

It turns out that averaging is。The equivalent of whats called lopa filtering right which is sort of an implicit physical property of most physical systems right if I have something that is varying very fast when I locate it from outside pretty much all that I see is the average value。

Because I am not sensitive。Either， you know， if I'm looking at something then my eye is not sensitive enough to the high speed variations or if I'm sort of sensing or if I'm you know trying to type something or if I'm trying to measure something。

 the measuring system is only sort of。Sensitive to the average value rather than to those high speed variations。

 which it sort of just reject as more or less noise。So， this average signal value is what we want。

 what we get at the output。And the interesting thing is without having any analog circuit tree actually。

 I have managed to get a very low complexity digital digital to analog conversion I have managed to create an output signal that basically looks like an analog signal。

Without having to go through an actual analog process。哎。

Now in terms of what the code for something this would look like right this is the C code it's not the I level code you would actually need to do something like this you you would basically use certain。

Concepts that are there as part of the see you know the programming APIs that are or the software development kit。

 the SDK APIs that are given to you right you can basically define something called a timer which is a structure in C this is part of the HL the hardware abstraction layer right which basically says you can just set things like you know you use a prescalear of a factor of 16。

Assuming that you have a 16 megahertz clock to start with。ok。So you have a 16 megahertz clock。

 you give it a prescalealar of 16， it divides by 16 and you get a 1 megahertz clock。

And by doing that I then say that the timer period is 1000。

I also give it a timer comparison value of 500。And basically effectively implicitly。

 what this is saying is that because I have set the mode over here to PwM mode。

There is going to be a counter that is going to count high for 500 cycles and then count remain low for the next 500 cycles。

And what is the clock that it gets， it 16 megahertz down converted by a factor of 16， so 1 megahertz。

Therefore， this。Timer that I finally get is going to be something that looks like。500。Yeah so。Yeah。

 for 500 microseconds， it will be high for 500 microconds it will be low。

And what I will finally end up with is a 1 millisecond or。one。Killowhers。signant。Now at 1 kilohertz。

 I am essentially sending out this square wave like this。Which means that from the outside world。

 if something is not really。Responding to something as fast as 1 kilohertz。

 what it see is an average value right which just looks like 0。5。Of whatever 3。3 volts or validity。

And by changing this compare values to let's say 300， I could easily get。30% duty cycle。

so these kind of changes can be easily made in。By just sort of changing the comparison value the period and so on。

 you can get pulse with modulation of different sort of behaviors。然后。

You might wonder why did we use this prescaleer， bring it down and so on because sometimes by having extremely high PwM frequencies that can cause other kinds of issues in terms of you know interfering generating signals that are interfering with other kinds of electronics around you so you don't always want even though you have a 16 megatz signal you don't want to run it directly your pulse with modulation directly at 16 meHz。

 it makes more sense to bring it down to a。Safer frequency that can be used。

Whi will generate less interference with the rest of your system。

As long as that frequency is still high enough so that your physical system that is being driven does not really rely on does not depend on what you are doing out here。

Okay。There are many applications of this， by the way。

 a common one is that you can actually use this for LED brightness。The dimmer controls in LEDs。

 right your。Probably aware of how LEDs work， they have a sort of cutting voltage。

 a forward voltage beyond which they are for all practical purposes on。And below which， they are off。

So LEDs， unlike regular the incandescent light bulbs。

 right the ones with like the tungsten filaments and so on。

Just by increasing the current through it you cant the variation in brightness is a second order effect。

 it is not directly proportional to the amount of current and in fact increasing the voltage and hence increasing the current through the LED is usually a bad idea because they tend to have that very sharp variation with voltage means that you can easily actually damage the LED if you end up sending too much current through it without really getting the kind of benefits in brightness that you would like to see。

So if you want to control the brightness of an LED， what do you do instead？

One way of doing it is pulse with modulation right and essentially what pulse width modulation does is that it sort of turns the LED on off on off on off fast enough。

That for all practical purposes， as far as the LED is concerned。

It is being turned on and off at such a high frequency that a person looking at it sees only the average amplitude or average intensity of brightness coming out of the LED。

 The LED itself is not glowing at half brightness or one third brightness。

 It is either on or it is off。😊，But because your eye implicitly cannot see things that are varying at 1 kiloHtz。

 it automatically does an averaging and tells you that hey。

 this looks like an LED at  one third brightness。Similar things can be used for motor speed what happens with motors is that once again there are scenarios where rather than trying to you know explicitly say that I by sort of controlling the speed at which the motor is being turned or in order to control the speed at which a motor is being turned you might want to change the voltage that is being applied to it。

The alternative is to use PWM， you basically turn the motor on off on。

 off on off fast enough that on average it ends up going at a certain speed。

And by essentially increasing the duty cycle。It will turn faster and faster by reducing the duty cycle。

 it will turn less and less and therefore it effectively gives you the illusion that it' is just going slower whereas it's actually turning on and then off for longer durations that's the actual thing that's happening。

In both of these cases， the properties are the physical system。

Or you know what is actually giving you the implicit averaging process right either the eye is not able to respond fast enough to the LEDs blinking or the motor's inertia keeps it going so that it averages out and gives you a certain speed。

There are many other applications， power delivery you probably at least have heard the term S or switched mode power supply。

 which is used in most electronic systems including laptops and so on。

There are communication systems where they can be used sometimes for certain kinds of waveform generation。

 though not very common there。Temperature control and things like that where you know you can either just turn on or off maybe it's an air conditioner and you don't really have a very fine grain control over the output temperature of the air what you could do is just turn it on then off on off such that it averages out to the right speed。

In general， what you are doing is a generic form of digital to analog conversion。Right。

The simplicity is the primary benefit you don't need separate circuitry to do digital dialogue conversion。

It is also quite efficient because your circuitry itself is always operating either in the on state or the off state。

 it does not need to operate in some kind of intermediate state in particular certain kinds of leakage currents and so on can be avoided by doing this。

And you can get fairly good precision by choosing a high enough clock。Having said that。

 there are obviously some drawbacks as well。One of them is the fact that although your clock does give you precision control。

 it also limits your resolution and response time。系。

Some of the bigger problems with PwM are the fact that this high speed switching in turn can actually cause。

Raddiative effects， right， you can actually have things where you are effectively generating。

A radio waves at some other frequency， which can escape from your PCb and then just radiate out into the air and interfere with other devices around you。

哎。They can even sometimes create an audible buzz right that can be I mean if you go down into the kilohertz range and you might have experienced this sometimes with UPSs and certain kinds of switch more power supplies that there is some kind of a buzz that you hear while they are operational which is partly because of the rate at which this switching is happening。

哎。And not only that， if you have a system where there is your digital circuit and you also have some sensitive analog measurements that need to be performed。

 this kind of high speed switching can end up causing leakage of that signal right through some inductive coupling and so on onto different parts of the circuit and thereby interfering with your analog measurements。

ok。So this requires fairly careful design at the circuit board level and。Bottom line is， you know。

 it's。For simple applications， of course it is the easiest way to go。

 but depending on the kind of application you have， you might actually need to。Design your board。

 your system， your environment， everything carefully。Soう。This is an example。

In order to show how the same idea of pulse with modulation can be used in order to control。

Let's say LED brightness or the position of what's called a servo motor， which I talk about briefly。

Now， unfortunately， this example does not work directly with the STM 32 simulation。

 right although we will try to sort of set things up so that you can actually use an STM 32 board at some point。

So what I'm using over here is the Arduino uno as the simulator now why does it not work with STM 32 it's a software limitation。

 the simulator does not support the timers that are required for doing pulseul width modulation demonstrations over here。

Okay。How does it work basically what we say is the potential meter pin is a0。

 just like in the case of the analog circuit， I've basically taken a potential meter and connected it up over here so that this signal。

Right， is。PWn is able to generate。And analog value。And as I turn this thing。

 the value that' is being read back from the potential meter would be something between 0 to 2023。

Okay， so far so good， I also have an LED pin， which is just pin number nine。

And what I do is I set the LED pin as output。The potential meter pin by default is an input。

 I need to actually initialize it as an analog mode， but that's the default state anyway。

 so it doesn't matter right。I also initialize the serial port just so that I can print the values out on the screen。

And what I do in the loop is I basically read the value from analog。

I convert the value which I get over here， which is a sort of convenience function provided in the Arbuino libraries。

 which basically tells you that you take the value from 0 to 023。And map it into the value 0 to 255。

Now why 0 to 255 because it turns out that the analog right function。

 which is Arduino is equivalent of how to do pwM assumes a value between 0 to 255。

So what does this mean like if you think about it right all the details that we said that theres a timer there's a duty cycle there is some prescaleer。

 all of that stuff is just being hidden away it's abstracted for you。

And all you get is a function called analog， right？Which。

Allows you to give it a value PWM right and implicitly it sort of creates a pulse with modulated output for you。

The flip side， right not only do you not get control over the prescalealar and the various timers being used。

 it also limits you to 255 levels or 256 levels， right？

So these are tradeoffs what the Ardueno ecosystem has done is it has said that for most practical purposes at least for a lot of useful applications。

 having this simplicity allows you to get started and going with it much more easily than worrying about every single setting inside the HL of the system。

Not only that this code could pretty much be migrated into the SDM 32 series with very minimal changes。

 all that somebody needs to do is you know figure out how to write an analog right function over there。

 which will automatically set up the timers for doing pulse with modulation。

 assuming that they take a value in the range 0 to 255。How does it work。

 What happens when I run this is that you can actually see that， you know。

 this LED seems to have turned on。Where it gets interesting is if I slowly sort of you know try changing that value。

 you can sort of make out that the brightness on the L is changing。

 but it' is not very easy to sort of make out at this level。Right。

The another similar application of this。Pulse with modulation is in something called servo motor control now servo motortors are a very specific type of motor they are meant for position control and not for speed control and what happens in the case of a servo motor is that it takes in two signals which is the actual voltage and ground but it also takes another signal called the PWM signal which is basically supposed to be an analog signal。

And what happens is depending on the value being provided to it as part of the PWM the angle or the position at which this is oriented can be changed right so in this particular case when I run this I can see that for example as I move this thing I can basically turn the position to which the so motor is tilted right it has a sort of limited range of operation when I go outside the range it sort of flips out and ends up with the wrong value and similarly when I go outside the range in the other direction as well it sort of just saturates somewhere right but within the range that I have I can actually sort of get it to move around just by turning the potential meter which implicitly is changing the analog value being read in。

That in turn is giving a different PWM value to the servo and changing the orientation at which it points。

So once again， the bottom line over here is that this code is easy to use。

 but has hidden away a lot of the。Power that you get in terms of controlling the different capabilities of the PwM as well。



![](img/51438854f4d69206230dfe1a98db2897_3.png)

![](img/51438854f4d69206230dfe1a98db2897_4.png)