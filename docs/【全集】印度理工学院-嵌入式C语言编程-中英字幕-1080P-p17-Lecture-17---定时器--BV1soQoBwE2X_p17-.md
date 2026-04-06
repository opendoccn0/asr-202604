# 【全集】印度理工学院-嵌入式C语言编程-中英字幕-1080P-p17-Lecture-17---定时器--BV1soQoBwE2X_p17-

![](img/3495a3e7a0bbbd7c76a7c57354f717fb_0.png)

![](img/3495a3e7a0bbbd7c76a7c57354f717fb_1.png)

Okay， so we have talked a lot about the clocking， the analog traditional conversion。

 PwM and so on capabilities of microcontrollers。A very important aspect of all of this is the timer subsystems that are present right so what are timers they are basically very versatile peripherals that are invariably present in most microcontrollers。

They can be used for many things， including things like you know generating arbitrary delays。

For pulse with modulation， of course， right as we have seen as an example。

They can be used for certain things like event counting basically for measuring frequencies and so on and for certain forms of input capture。

outputput events right pulse with modulation is a specific type of event in the sense it is just a duty cycle。

 but instead I could also have something special counts for a certain amount of time and then just triggers one pulse to say hey。

 you know I am done with the work now。A certain amount of time has passed， do some work okay。

Maybe me sample a signal and store that value somewhere， right， and they can also be used for。

Timekeeping， just keeping track of how much time has passed and in particular there is one very specific sort of application of this called a watchdog timer that we will look at later。

So。Timers， like I said， are very common in microcontrollers。

The STM 32 microcontrollers in particular， have different。

Types of timers right and if you look through the actual reference manual for the the data sheet of the SDM 32。

You will find that you know， there are， for example， something called ti 1。

 which is the timer  one or the advanced control timer， right？

There are a few terms over here that I want to sort of just pick on and elaborate。

 but for the most part， the only way to really fully understand what timers are capable of is to go through the data sheets in a fair amount of detail。

 It differs quite a bit from one microcontroller to the next。

 So what I am doing is trying to cover the。Sort of core concepts。

And what you will need to do when you actually need to use a microcontroller will be to be able to pick up the data sheet and find out what are the relevant terms and features that you need to know。

There are many advanced operation modes some of them I'll be briefly talking about。

 but for the most part they also differ from one microcontroller to another。

The important point about a timer is that it is actually it operates。Independent of the CPU。

What does that mean it means that the CPU is not actually executing instructions to count there is no sort of you know instruction in fact the CPU could be completely asleep。

 it could be turned off。And the timer circuitry would still be active。

It is separate hardware and completely independent and the different timers are also independent of each other。

Why is that useful because what it says is it helps me with things like power management。

 I can actually have the CPU basically go into a deep sleep mode while some timer is actually still active and counting and once the timer hits some kind of threshold it can generate a signal to wake up the CPU do something and then go back again to sleep。

唔嘅。So， for example， as we can see the advanced control timer， what does it do， its a 16 bit counter。

So what can we infer from that the fact that it's a 16 bit counter basically means that it can count from0 up to 65535 and then back again。

 right？That basically tells me a couple of interesting things。

 One is that if I was to give it a 48 mehertz。clocklock input to that timer。

 it would  eappsse pretty fast because 65000 of that is， you know。

 probably a little over a millisecond or so right and that's it。

 that's the maximum that I can basically have。 but that's where prescalers come into the picture。

 I can take that 48 mehers prescale it down to a lower frequency。And then tell the timer， hey。

 you know， use this prescalealr and then use this as the period of the timer。

what does the period of the timer do it basically says that。It will count up to a certain value。

And then breathe it。Okay and this resetting can also be done in a certain way where you could also have it as a down counter。

 it basically starts off with one value counts down to 0 and then again goes back and counts again。

Meaning that it can even automatically reload the value that you want it to start from。

So you could either have a compare value where it basically stops and then comes back or you could have an automatic starting point and then count down and then flip up again。

At the same time， it also has different kinds of comparison registers right so there is output compare where you can basically check the value that you have reached in your counting。

And if it has crossed a certain value right somewhere here。I turn on or of a particular signal。

 which is how I generate Pw。so things like it can be used for input capture where I could。

 for example， just have the counter going up。And you know。

 it can be used to measure the pulse length of input signal。 So whenever the let's say that I have。

A counter that' is going up to a certain value and at some point in time this input signal comes in。

I can just basically use that as an event to find out okay， what was the value in the counter？

And this number out here。Tells me the。Either the timestamp。Or the length of the signal。

How do I get the length of the signal so for example。

 I could start trigger over here when the signal starts。😊，And then。😊。

Find out at which point it lets say the signal stops right I could basically count that many cycles and it would give me an estimate of how long the signal was high。

ok。The ti 3 in this case in the case of the there is no ti 2。

 it turns out they have some specific numbering that they use for the different timers。

 but you have to look at the data sheet to find out which timers are actually present in any given microcontroller。

It looks very similar to ti 1 on the face of it， it also says you know 16 bit auto preload programmable prescalear right but it has slightly fewer functionalities if you look at it you know the advanced functionality over here is actually given in ti1 whereas over here ti3 is what they call a general purpose timer it does not have some of the advanced functionalities that are present in this although you will see that things like you know the PWM input capture and so on are basically common to both the timers。

So。How do you use a timer there are many things that you need to do again you there will be registers。

 configuration registers that you need to set certain values for， right？

Which basically comes down to things like what is the clock source？

In particular what kind of prescalealr to use right how how much should you bring the clock source down so that it fits into a sort of valid range that you can use。

You can change the mode of the counter to things like up counting down counting。

 or you could automatically tell it that you know once it compares with a certain value。

Flip from on to off and therefore create a signal of a certain duty cycle， therefore pw。

All of these is just like one register setting somewhere that allows you to control how the timer behaves。

You can， as I said， you know specify the prescaler to bring down the clock counting period as well as the period over which the let's say PWm or counting needs to happen right。

Timers can also be used for one very specific and useful purpose。

 which is to generate what is called timer interrupt right interrupt are things that we have not spoken about so far。

 we will be talking about it later because they are a very important。诶。

Usage mode of microcontrollers right and they are a very powerful construct。

 but on the other hand it requires a little bit more discussion so for the time being I'm not getting into that。

Now， there is one particular use case of timer， which I just want to sort of talk about briefly。

Which is that occasionally。😊，Either due to bad code or due to errors in your hardware you can end up with what's called a hanging system right the notion of a computer hanging is something that most of us anybody who is interacted with any kind of computing system for an ontraal amount of time will be familiar with right either your phone stops working or you know something doesn't work the way that it's expected to and we say it's hanging what do we do when it's hanging we restart the system okay。

Now， let's。We are got so used to the idea of， you know。

 something hangs and we restart it that we don't think too much about it。

Except when you are trying to build a system that you don't have access to。

And one of the most sort of interesting examples of that that was in the news few months ago was the Voyager spacecraft right Voyyager spacecraft were launched in the late 70s。

 They are now the farthest。Spacecraft from Earth that exist currently right and there。You know。

 still flying away from Earth at a tremendous speed。

Which basically means there is absolutely no chance of going there and restarting the system。

 not even of communicating with it it takes basically hours for a signal that is sent from here to even reach the spacecraft。

So in this such a scenario， what do you do， I mean， once you have launched a spacecraft and you know。

 you nobody can go and physically turn it on and off。

But it hangs because there was a bug in the code or there was a hardware error that you could not have foreseen right something happened there are things called single event upsets alpha8 particles hitting the system and so on。

 which can cause it to behave strangely。And what happens？

Maybe the code that was supposed to be while something less than。

0 or while something greater than 0 maybe change into while something less than 0 and you know the condition never gets satisfied and the code just sits over there waiting never gets out of the while loop okay。

That can happen I mean， it has happened multiple times to a point where， you know。

 you definitely don't dismiss it as something which is。Impossible。Now。

 what do you do in such a scenario， yes， you want to restart the system。

 but nobody can physically reach the system。So one possible solution is that you bring what's called a timeout。

And you say that look if a certain amount of time has passed and the system is not responding。

 just force reset it。But then comes the question who' is going to handle the timeout。

 right it can't be the CPU because the CPU is the one that' is actually hanging out there。

This is where the independent timers that are available in microcontrollers come into play right and in particular most many microcontrollers have this thing called a watchdog time。

It runs independent of the CPU and usually counts down from some number until it hits 0。

If it ever hits 0， the idea is。There there's a problem。

right which and the way that we think about it or the terminology that is used is the main program must sort of patch the watchdog at regular intervals okay this is just going to make it sound nice。

But pat the watch because we call it a watchdog because its only purpose is to sort of watch the behavior of the circuit and。

No。Bring it back if it is sort of not behaving the way it's supposed to。

So what does patting the watchdog mean？It means you need to， basically。

Do something to that timer to reset it back to its original value so that it starts counting down again。

That would be as simple as maybe writing a value into one particular register。

 All that we are saying is the main program must have something where on a regular basis its going to do that。

Which is actually fairly。😊，Reasonable right because the main program will be doing some other functionality All that you need to do is after every maybe function calls or after some number of things or maybe there is some other timer interrupt that comes along and schedules different tasks onto it。

 It needs to once in a while make sure that it goes and tells the watchdo timer hey everything is al right。

 if it does not， the watchdog timer hits 0， it assumes that something went wrong and just force resets the entire system。

ok。Which is， you know， all that you need to do is make sure that your timeout has been set long enough。

To avoid just unnecessarily resetting your system。So you put it to a long interval， maybe several。

Secondds or minutes， some time interval that's long enough that you can be sure that if your CPU hasn't responded within that time。

 something is wrong。对呀。So what are the use cases， especially in embedded systems they especially in the context of safety critical and more importantly unattended operation systems right things where it is it may not be physically possible for someone to go examine it and resett it if necessary you need to use watchdog timers right if it is just something like you know your microwave oven or your television remote control you probably don't care about watchdog timers because you know someone is always physically using the thing right and if it' is not working they can take care of switching it off and on。

But if it's something that has been deployed in， let's say deep in a mine or in a nuclear plant or something on that side。

 it's not always possible for a person to get there within a few seconds or even minutes to restart the system。

Right。So the benefits of having watchdog timers obviously reliability。

 aerostate detection and most importantly automatic recovery right you can actually restart the system rather than just sort of saying hey。

 something went wrong and giving up whole day。But obviously it comes with its own drawbacks， right？

The biggest problem that you need to be aware of and careful about is are you going to end up getting false resets right just because you put your time out too low right it didn't give it enough time to actually finish the work。

And just ended up resetting even though the CPU was actually busy doing some computation。

 then that becomes a problem。It also gives you limited debugging visibility because it just restarts the system it doesn't necessarily tell you what went wrong right and in fact unfortunately the CPU itself was hanging it was stuck so it is quite possible there was no way to get that information of what went wrong。

But it does limit your debugging capabilities。And in certain kinds of applications。

 especially ultra low power systems， just having a watchdog itself can be a problem because you know that's another source of a power draw but obviously it's a tradeoff right like everything else in engineering design。

 you need to decide whether the benefits of having the watchdog outweigh the drawbacks that reduce you。



![](img/3495a3e7a0bbbd7c76a7c57354f717fb_3.png)

![](img/3495a3e7a0bbbd7c76a7c57354f717fb_4.png)