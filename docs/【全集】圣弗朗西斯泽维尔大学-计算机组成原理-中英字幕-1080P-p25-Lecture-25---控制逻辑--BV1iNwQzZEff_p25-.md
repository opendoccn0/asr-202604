# 【全集】圣弗朗西斯泽维尔大学-计算机组成原理-中英字幕-1080P-p25-Lecture-25---控制逻辑--BV1iNwQzZEff_p25-

We spent like all that time yesterday going over the instructions that we were going to include in the system。

 and I made a big point that what these instructions are is entirely up to us。

 how they do what they do is entirely up to us。 and like what exactly like the nuance of what they mean is up to us right like I could have output always output the value from register A or from a specific memory address。

 I could do add and always sort an a or maybe do a specific memory address。 we did it one way here。

 but that's not to say that this is the right way， the better way or anything。

 It's just a way All right。Also， the order of these things here。

 like the fact that load a from RA is 0001 is not really that meaningful okay the order is effectively arbitrary。

 it's not arbitrary， but the order really isn't important here I ordered these things like logically where I was like。

 okay， load RA， load direct， load Ram， load direct， save like loading。

 saving arithmetic like so I kind of grouped them， but the fact that it's 0001 means that doesn't really hold any significance。

The one exception I guess where there is some reason is that zero is no op。

Because zero means nothing。 No op means nothing。 So like there was a little method to the madness there。

 But all these other ones don't really matter。And I don't know。

 I guess I liked halt being at the end， but it didn't really matter。

 Even No op being0 doesn't really matter。 But that's the one that I think there's the biggest motivation for。

 like 0，'， it's 0。The instruction is 0，0，0，0， it's nothing， it's nothing， it's nothing。



![](img/be0d8fc75edbfd31a04233fed5d768fc_1.png)

That's basically it。Did anyone have any questions， did anyone kind of think about this。

 I hope you did。

![](img/be0d8fc75edbfd31a04233fed5d768fc_3.png)

I know you think about this class in your free time， right。

 so I hope you spent some time thinking about this particular question。



![](img/be0d8fc75edbfd31a04233fed5d768fc_5.png)

![](img/be0d8fc75edbfd31a04233fed5d768fc_6.png)

All right， so。We've established that instructions。You know， they have opera ans。And operators。

Which are just those like bit patterns， right， We know that they get fetched。

 which take a couple of steps。 and we know we need to like put it into that specialized hardware。

 that instruction register for it's starting to like decode it。

 But we still don't really have the way for the system to manipulate its own control logic。

 We can control the control logic。 Remember， imagine me that system up。

 I put all the control signals down here， right。We controlled it。

And we have a way to get the instruction and isolate it from everything and it's like ready to go。

 but we still haven't connected those dots。 We haven't connected the instruction to the systematic manipulation of the control signals。



![](img/be0d8fc75edbfd31a04233fed5d768fc_8.png)

To do the computation automatically。So we still need a way to physically。

 the system know how to like physically perform an instruction。 When I say physically。

 I know it's in a simulator。 but like literally， they think of the physical connection。

 We need to connect those dots。 We need to connect the instruction somehow to the control signals that go activate and deactivate physically the portions of the system。

We could have built this。 This is a simulator。 If you've been to my office。

 you see that thing behind me on a breadboard like you just saw the other day。

 like it is the computer， but I built it physically on a breadboard。 so like。

The computation is physically happening。😡，Like， actually。

 I know we are used to working at such a high level when we are writing code。

 But like signals and crap and transistors， all that stuff is happening physically。

 So this is being done physically。

![](img/be0d8fc75edbfd31a04233fed5d768fc_10.png)

In the simulator。 So we talked about the instruction register。 And like we talked right here。

This will store the instruction， but the instruction is made up of the operator and operaand。

 the opera end， the least significant four bits is what can go back out to the bus。

 it gets padded with the zeros， so we get 0，0，00， whatever， whatever， whatever。

 whatever goes back on the bus where whatevers are the opera end。The operator though。

 these four bits are hanging out right here and they need to be processed in some way but we also saw that big thing that like look。

 we can't just use a lookup table like a static lookup table to say take this instruction and do load A because load A takes several steps。

 notwithstanding the whole fetch cycle as well， so like we can't just say take this instruction oh go do that to the control signal because we have multiple steps。

😡，But we can。With a stupid little trick。A very stupid but clever trick。



![](img/be0d8fc75edbfd31a04233fed5d768fc_12.png)

I know， right。 stupid but clever。 So consider that。

We have the operator specify the instruction to be executed。 the most significant four bits。

 the operator end goes back out。 as previously discussed。

 each instruction requires some number of steps like load A required。

 output the operating from the instruction register input it into the address register and then output the value from the specified RA address for the a register。

 right load A took two steps plus the additional two steps of fetch that we had to get beforehand。

 So four steps。Long story short， no matter the instruction we're going to do。

 we need some number of steps and we call those steps like those microcodes， microcode steps。

 whatever， right， but the microcodes are like the sub steps to do any particular instruction。😡。



![](img/be0d8fc75edbfd31a04233fed5d768fc_14.png)

No matter what， even when doing aO opP， we need to take several steps because we need to fetch no ops before we know it's aO op。

😡。

![](img/be0d8fc75edbfd31a04233fed5d768fc_16.png)

So we need。A microcode counter。 We need another counter。 It won't be a program counter。

It'll be a counter though， but its purpose is to keep track of what microcode step we're on。

But it's still going to be just a counter。 Now， in the digital simulator。

 you can go and load up a counter。There's like a built in component counter。

 But there's actually two different counters。 One is more designed for to be like a program counter where you can load in states and whatnot。

 Another one is just a counter that just counts， right， So a simpler version。

 So although it's gonna be a counter， it will be a different type of counter than the program counter。

The whole counting feature of it is the same。 It can count。 it just we don't load data into it。

 it'll just count forever。

![](img/be0d8fc75edbfd31a04233fed5d768fc_18.png)

So the operator。Can be used to specify the steps to be executed in order to perform the instruction。

 The operator would manipulate the control signals for the system。 So we need a way to do this。

 Basically， we have the operator and we need that operator to tell the system the control signals to manipulate。

 But again， each。Operator， each instruction takes multiple control signals。

 so we need to like change the control signals actually a few times for each operator。 load A。

 I need to fetch part1， fetch part 2， instruction to address。

 Ram to a right So somehow that one operator needs to mean four different things。However。

 there is a problem with the idea since instructions take several steps， the microcodes。

 so consider the below table of the four microcode steps to load data from RAmon to re。

 I'm using that as an example that particular instruction as an example I've used it several times before。

 but hopefully get that I'm just using it as an example。



![](img/be0d8fc75edbfd31a04233fed5d768fc_20.png)

So what are the steps， so address in instruction？Address in， oh no， address in program counterout。

Address， oh no， Ramout program counter enable and instruction in， that's fetch。

And then address in instruction out。Ram out A N the four steps。

 So somehow I need to say instruction 0，0，0，1， or part of me。

 instruction is the operator and operator and。 I keep saying instruction。 really。

 I mean the operator。 The operator 0，0，0，1 means。This， this， this and this。 First。

 we have to do this， then we do this， then we do this， then we do this。 then we're done。

Of the 13 instructions we have。One instruction， the No op takes two steps。Or it requires two steps。

 fetch only。 We got to fetch it， whether we like it or not。

 we have to fetch an instruction before we even know it's a no op。

6 of the instructions take three steps and another six instructions take four steps in total。

 If we go back and look at how we talked about it， the number of steps that would be required for each of these。

Instructions that we want to have。I guess technically four take two steps because there's four no ops technically。

 but only one of them we really cared about the three blank instructions I left as no ops。

 but they really are just like whatever。

![](img/be0d8fc75edbfd31a04233fed5d768fc_22.png)

So for simplicity and consistency， consider each instruction as a group of four steps。

So below we have a table of the microcode steps for the first three instructions that we talked about。

 No op， Lo A from Ram， Lo A direct。 What would they look like。



![](img/be0d8fc75edbfd31a04233fed5d768fc_24.png)

If the operator is 0000， and we're on microcode step0。

We want a program counter out to the address register。And then if we have the operator this one。

 so think of these as two separate things， operator microcode step。

 if this is the operator and this is the step， do that， do that， do that， do that。Now。

 no ops do nothing， do nothing， we just waste clock cycles。We can change the system such that。

You can end things early， but we're not going to do that， never mind。

If we see the instruction are the operators 0001， and we are on microco step 0。😡，Fetch part A。

 Fe part B， instruction to address。Ram to A。Do you kind of see how the bit patterns here， In fact。

 I have a question for you。If I had the number， imagine I had the six bit number， 00，01，1，1。

 and I added one to it， what would the number become？

maybe hopefully this is because the question was unclear。 Let's， okay。

 let's just say I had the number 1，1，1， and you add 1 to 1，1，1。 What do you get。You get1，0，0，0。 Oh。

 wait， this is just。Look， we can actually think in the same way that we kind of did this with the。

We did this with。A very similar thing。😡，We have an operator。

 but we also have other information we need to tell me the specific step。

This the operator gives me to a block of some instructions。😡。

The counter gives me a specific instruction within that block。Do you see what I mean。Really。

 I have a six bit pattern。But four of the bits means what operator and two of the bits mean which step？

For that operator。Six bits can map。To every individual step。For the 16 operators we have。😡。

13 plus the three blanks。Is it clear， I hope this is clear。😡，But。

It really is two different pieces of information， it is what's the operator， what step am I on？

But we can kind of think of it as one group of six bits。

 but really it's two things with different meaning in the same way that the output register。

That one bit， that sign bit。We used。 We had 9 bits of information to tell us what number to output。

 but that that most significant bit had a different meaning。

 It told us which block of 256 numbers to go to。tell you what's the bit pattern if it was signed or unsigned？

Yeah。咩啊。So each operator specifies a grouping of microcodes。There are 16 groups。Of four microcodes。

Four microcodes per each group。Each group， one instruction， foreign you， right？

So each microcode can be identified by the microcode step count。



![](img/be0d8fc75edbfd31a04233fed5d768fc_26.png)

So we're going to use another counter to keep track of which step of which instruction or operator we're doing。



![](img/be0d8fc75edbfd31a04233fed5d768fc_28.png)

Consider the opera and and microcode step together。

 there' is a unique identifier for each instructions's microcode right so what is 16 times 4，64？

So there's 64 and hopefully true to the power of 6 is 64， right？😡。

So we have 64 unique microcode steps， but we can break those down into 16 groups of four。

 right logically， that's how we can think about it。



![](img/be0d8fc75edbfd31a04233fed5d768fc_30.png)

Therefore， given a mechanism to keep track of the microcode step， a counter。

 a lookup table can still be used。😡，The problem before is I just used the opera brand。

 the operaand best it could do is tell me which group of four I need。With two additional bits。

 I can tell you which exact instruction to run in that microcode。Or for that like instruction。

 I mean。Is this clear make sure this is clear this right here， by the way。

 this isn't the final part of the course， but connecting the instruction to how it controls the control logic is probably。

😡，The big thing this semester。 So were， we are in the thick of covering the big topic。

 So if you're just like， like I kind of get it， I kind of want you to get it a little bit more than that。

 I want to make sure you're all following along， because this is big。



![](img/be0d8fc75edbfd31a04233fed5d768fc_32.png)

![](img/be0d8fc75edbfd31a04233fed5d768fc_33.png)

So given a mechanism to keep track of the microcode step， a lookup table may still be used。

 map the operaand and the2 bit microcode counter step to the control logic for the specific microcode step。



![](img/be0d8fc75edbfd31a04233fed5d768fc_35.png)

Right。If I saw 0，0，0110， I would do instruction register out。

I just register in and all of the signals would be zero。

That's what that's that's that microcode step。 The， the patterns for the control logic。

 the control signals。

![](img/be0d8fc75edbfd31a04233fed5d768fc_37.png)

So fortunately， there's a simple way to keep track of a microcode step。

 a counter like a program counter， this counter will be referred to as the microcode counter。

 So here we go。 Here's what I'm going to do。

![](img/be0d8fc75edbfd31a04233fed5d768fc_39.png)

![](img/be0d8fc75edbfd31a04233fed5d768fc_40.png)

So I've taken the instruction register and I added a part to it。😡，I added， I took the opera end。

Split it into the four signals。😡。

![](img/be0d8fc75edbfd31a04233fed5d768fc_42.png)

And put it into a six bit。Well， six input。Lookup table。 So these four right here， this one， this one。

 this one and this one， those are the four signals for the operator。

And then these two signals here are from this program counter， ors not program counter。

 just a counter， it's just a counter， you'll know it's a much simpler counter because it has no way to like load data in or whatnot all it has is a clock。

 I guess an overflow， we don't care about the overflow enable。

 we always want it to be enabled we don't need to control when this counter is or is not enabled we want it to pulse every clock cycle。

RightSo it's neat。 The clock， the program counter doesn't increment every clock cycle。

 but the microcode counter does。

![](img/be0d8fc75edbfd31a04233fed5d768fc_44.png)

Because each microcode will have to happen at each clock cycle。 So that's kind of neat。

 And then it's got this clear。 It resets it when it's 0。 This could be handy。

 I'll come back to this idea shortly。 but you have a way to reset it。 So let's say this counter。

 if you right click on it。 It would be a2bit counter， right， So it could only ever count 0，1，2，3，0，1。

2，3，0，1，2，3。But like you know how for I'll give you a spoiler， we're not doing this， we could。

 it really wouldn't be very hard to implement this。嗯。

But like you know how some of those like low direct actually takes three clock cycles？

And we waste one。Right。The load direct is fetch part A， fetch part B， so two。

 and then output from the instruction register， the opera end the data into the A register。

And then there's a fourth clock cycle where we do nothing。

 because each instruction is going to take four steps no matter what。

So in that instruction in low Direct， we're wasting a clock cycle， nothing gets done。

So what you could do is you could end it early， you can reset it。

Suchuch that it would like skip that last unused one for our purposes。

 we're really not going to be able to gain much utility out of it。

 but if you had microcode steps like the fact that our instructions can take a maximum of four microcodes was our design。

 we could have more sophisticated instructions， take more than four microcode steps。

So if you wanted to count like to five or something， we'd need a way to reset it。In fact。

 we'd really need a way to set it because if we have five， but this is a three bit counter。

 the3 bit counter is going to want to go there。You don't want to go to eight， right， or seven。

So we definitely are going to want to restart it early， so this actually has quite a bit of value。

 but for our needs，' there's really little， very little we would ever get out of it。Yeah。

 so long story short， we're not going to worry about clearing it。

 but you could If you compare this counter to the program counter。

 the program counter had an ability to like read data and you could change its direction where it could count up or count down a bunch of different things。

This is a simpler version of a counter。But it's still that counter。

 basically an adder and a register， or maybe a JK flipflop thing。

 right that you did in assignment to。 That was assignment2， right yeah。Anyways， anyways， anyways。

 anyways， all we have is this value， the four bits， plus the two bits from the counter。

 we have our six bits， and with six bits we saw we could uniquely identify which group of four micro code steps we need。

 one like each group corresponds to an individual instructions。

 16 unique instructions and which specific step in that microcode。😡，OrIn that instruction。

 which microcode step do we need， is this clear？I now have a way to say， okay。

 give me from this instruction this step。I need the bit patterns for the control signals。



![](img/be0d8fc75edbfd31a04233fed5d768fc_46.png)

These are those control signals， but they're only their outputs here。For our purposes。

 we're going to observe what they're doing， but we're going to need to connect these outputs to the control signals that we had。

Those toggles that we had to control like ram in and ram out all of those things on our system that we were manually doing。

 We're just going to connect the dots from this to each signal and so on and so on and so on。

 There's this one's halt。 We haven't talked about the haltt control signal yet。

 We kind of did when we talked about the haltt program。 We need to deactivate the clock。

 You'll see how we do this shortly， super easy。You could， but we're not know。嗯。Yeah。

 so we need to go from a mapping of instruction， microcode count to what's the control signals for that particular situation？

This is what we want now。The mapping。The actual mapping needs to be put into this lookup table。

 We have to tell this lookup table。How are we going to actually like when you see this input pattern？

What does that do， we have to go tell this。Like before this as a lookup table。

 I could create a programmable logic array， like I could build a hardware solution to this problem。😡。

Where we could build a programmable logic array where it takes this input pattern and logically maps it to some other output pattern。

 we could do this。😡，But as we saw， that grows insanely fast。 And it's just too difficult to。

 to work with。 So we're gonna cheese it and use a lookup table。 That's all。 Remember。

 the lookup table just maps inputs to outputs。 That's all。 It's like， it's like a dictionary。

 That's all。😊，Any questions about this， ask now。

![](img/be0d8fc75edbfd31a04233fed5d768fc_48.png)

Alright。So unlike the program counter， this one will count every clock cycle so we don't need to control when it's enabled。



![](img/be0d8fc75edbfd31a04233fed5d768fc_50.png)

So and yeah this is just the note about we could end early so lookup table to process instructions given the 16 instructions each with 14 microcode steps。

 there are a total of 64 rows in the lookup table。

![](img/be0d8fc75edbfd31a04233fed5d768fc_52.png)

Each of these rows corresponds to the bit pattern for the control signals。

For the row identified by that six bit input， the4 and 2。Okay。Yeah。



![](img/be0d8fc75edbfd31a04233fed5d768fc_54.png)

We could write this lookup table by hand， but that would be pain in the ass we're not gonna so we're gonna write a script to do it and the script is the script might look intimidating。

 it's hilariously simple and there's a nice design to the script that I think makes it pretty easy to program and not only easy to program easy to modify like if I were to tell you go make a new instruction that does something it should be pretty simple for you to do so based on the script I give you It's probably what I'm going have you do an assignment for or something but I haven't figured it out yet。

So。Similar to the seven segment display， we're going to write a script to generate the hex file that we can load into the lookup table。

 just to make our lives easier。

![](img/be0d8fc75edbfd31a04233fed5d768fc_56.png)

With the current configuration of the ESAP system， we have 17 control signals。

 so we need to map 6 bits to 17。

![](img/be0d8fc75edbfd31a04233fed5d768fc_58.png)

Therefore， a lookup table will have 17 bit output，6 bit input。Yeah， okay。

 and each of the output bits corresponds to a specific control signal。

Below is a series of constants labeling each of the 17。

So you might how is this labeling the bits well？😡，There are。 So by the way。

 I don't know if you know this。 You can use underscores and numbers to like。Like。

Like visually separate groupings of things here， a group of eight， a group of eight。

 and then one because well 8，8117， right？So， what I'm going to say is。When I have now。

 you might look at this and be like， that's just a number。 Yes。

 but don't forget that I'm using this number to represent a specific like。诶。

Like it really is specifying a specific bit， right。

 Like the output table wants to output a 17 B number， right， now。

 I don't really want to output a 17 B number。 I want to output one followed by like if the halt signal is high。

 It just so happens that if we go here。

![](img/be0d8fc75edbfd31a04233fed5d768fc_60.png)

The most significant bit。Coming out of this is the halt signal。 to be clear， the order of this。

Is just， again， because I wanted a prettier design， right。

 If you were to build this in you get a different order， it really doesn't matter。

 All that matters is that this connects to the halt thing that this one connects to Ram out。

 This one connects to the A L U。 This one connects to the address register。

 A register in or something， right， That's all that really matters。 So the order is not important。

 But I have set an ordering。 So I have to stick with my ordering。

 And it just so happens the most significant bit is halt。



![](img/be0d8fc75edbfd31a04233fed5d768fc_62.png)

![](img/be0d8fc75edbfd31a04233fed5d768fc_63.png)

So。All I really care is the bit pattern I want going out is I need the one bit if I wanted to halt and only halt。

I need the one bit。From the 17 B output to be high， that connects to the halt part of the circuitry。

If I want to do ALU out， I need ALU， I need this bit to be high， right？😡，Now。

 as far as Python's concerned， like， oh， this is a 17 bit number， that means 128， I guess， right。

 I got lucky there。That means 128。 So Python would store the console AluU。 That's 128。

 But the fact that it's 128 isn't really what's important to me。

 The fact that the bit pattern for 128 gives me the exact1 bit high that I want。That connects。 Yeah。

 yeah， Hopefully that's clear。 Try not to get so focused on like， oh， that's。

 but that's just a number。 Yes， but it's the bit patterns that I care about。

 Bi patterns here are very important。Right？So here's my series of constants， halt， address register。

 Ram in， Ram out， instruction register out， instruction register in， El register in， sign， Subtract。

 ALU， B register out， B register in， A register out， A register in， program counter Out。

 program counter enable program counter in these。😡，There we go。 that's there we go。 Yeah。

 there we go。1 B for each of the 17 control signals would be high。If I want only halt to be high。

 I want， that's the thing I want to put out。Now， we know， though， that。Like for Lo A from Ram。

 if I were saying like Ram out。Like， think about what that would mean in terms of the number。

 if I wanted。Ram out。Which is okay， 0，0，01。I have 17。



![](img/be0d8fc75edbfd31a04233fed5d768fc_65.png)

II'm not going to bother the drawing。

![](img/be0d8fc75edbfd31a04233fed5d768fc_67.png)

I'm talking about each of these constants corresponds to like one of these things。 right。

 If I were to say like output the constant halt， all I would see is 1，0，0，0，0，0，0，0，0，0，0，0。

0 for the remaining 16。But we know that several of these microcodes steps require multiple bits to be high。

 right， I need to output maybe。I need RA out to be high。😡，A register in to be high， right。

 So I don't want just a single bit high。 I want 2 bits high。 How can I do that， right。



![](img/be0d8fc75edbfd31a04233fed5d768fc_69.png)

Turns out we know a very simple way to do that。

![](img/be0d8fc75edbfd31a04233fed5d768fc_71.png)

What we'll do is。Well， we'， I'll show you。 So here the most significant bit，17 is the haltt signal。

 Ht has yet to be discussed。 I'll show you very shortly， pretty simple stuff。

 The least significant bit controls the program counter。 And the actual order does not matter here。

 Like I already said， the fact that halt's the most significant。😊。



![](img/be0d8fc75edbfd31a04233fed5d768fc_73.png)

It has no real meaning。 All that matters is that each signal connects to the correct。

 Like if you've got a signal that I'm calling halt。Here's hope and it halts， right here。

 the order is set for the visual clarity that I talked about。 So with these constant set。

 one can easily create microcodes by performing bitwise or。



![](img/be0d8fc75edbfd31a04233fed5d768fc_75.png)

![](img/be0d8fc75edbfd31a04233fed5d768fc_76.png)

For example， if I want instruction register out， address register in。😡。

I can just or those numbers together， take the bit so IRO and ADR， the bit pattern for IRO is this。😡。

The bit pattern for ADR is that if I or them together， I get that number。😡，Again。

 the numbers I really don't care about the numbers， right， I mean， the thought of doing。

 I don't know， what is that 128，256， 5，12， 10，28，220， this is like 4000 something， if I say 4000 or。

86 or 32。Crap。Okay， that'd be okay，1，2， okay。1，2，4。 let's use a different thing。

 If I were to say take the number8 or。4。And you're like， oh， well， that clearly that's 12。

Your life going like， what？That's stupid， right， Well， why， Well，1，0，0，0 and。0，10。

0 equals like if you ore that， you get 1，1，0，0， right， So it is 12。

But we don't usually think about ore on integers because it's kind of weird。

 which is really what not what we're doing。 We are doing it as far as Python's concerned。

 but I'm doing it。 It's the bit patterns that I care about right， So hopefully that's pretty clear。

 You or these two integers together。 You get another magic integer。

 It's just the combination of the bit patterns。So this would then translate too。



![](img/be0d8fc75edbfd31a04233fed5d768fc_78.png)

If we outputted it， we'd see。0，1，0，0，1，0，0，0，0，0，0，0，0，0，0，0，0。That's what we would get。

 and that is a microcode step for the second half of fetch， right？No， that's the first part of low A。

 Yeah， that's the first part of Lo A， part of me。From the instruction register into their address register。



![](img/be0d8fc75edbfd31a04233fed5d768fc_80.png)

Yeah。So。

![](img/be0d8fc75edbfd31a04233fed5d768fc_82.png)

Each of the 16 instructions will be a collection of up to four。Instructions， for microcodes。

 the first two microcodes of every instruction is fetch， whether we like it or not。

 each of the so each list， basically what we're going to do is we're going to have 16 lists of lengths for。

Each list of length4 is the microcode steps。

![](img/be0d8fc75edbfd31a04233fed5d768fc_84.png)

For one of the 16 instructions。So what do they look like？Program counter Out， address in， RA out。

 In Reg and program counter Enable。And then it's no op， nothing， nothing。😡，What。Is there a problem？

And so I've got a label over there for NoAP。Load a from Ram， fetchch， Instruct register out。

 address in， Ram out AN。That's how we're going to generate。Every single bit pattern。Six bits come in。

 and it'll specify something in this matrix， I guess。😡，List of lists。

If the bit pattern for the operator is 0001， that corresponds to this list， if we see 000 or sorry。

00 on the microcode counter， it would be this 01， 1011。😡，That's what we would get。Okay。

So what do each of these look like， well， if we compare what we see here to what we discussed in the previous topic。

 but with words。😡，We would see an exact mapping， right， how do we do a direct？

Instruct register out A N B， well it's the same， these are the same。

 save In register out to address A out， Ram in， In out out address， B out Ram in。What's this one。

 add？A you out AN if I wanted， think about this， Remember how yesterday we said or two days ago。

 whatever we had lecture last yesterday， yesterday， yesterday。😡，Yeah。

 how wed said we could make a different where maybe a takes an opera end。😡。

And specifies a Ram address。 So what would that look like， Okay。

 I guess we'd have to say this part would be address in。😡，Address in。Ail you out。No， address in then。

Instruction register out， address in。Then ale you out ramin。😡。

That's how we would change what that instruction is。 Let me say that again。 I kind of stumbled。

 and I may have messed up if I。Ignore this if I wanted， like how would I say add？😡。

Like let's call it like add。嗯。And。B to Ram， I don't know， whatever I'd call it， I don't know。

 let's say I created a new instruction that goes into here， zero10，10。The 10th instruction right now。

 it's a no op so we can put whatever we want in there。 And what I want this to be is an ad。

 But instead of saving the result into a， I want to leave a alone。

 but save the result to some specific memory address。 Okay， so if I said this to like O X。

 F or something。If I wanted， I'm just stylizing what I would have here， this would be 10，1，0。1，1，1。

1 would be the。The full eight bit instruction。What would that turn into， well， it would be okay。

 fetch， fetch， In register out。嗯。Address in。Clock pulse， ale you out。Rammen。Yeah。

 that's how I would do it。 I would just specify the RA address， but I could make that instruction。

It's not too bad。If I wanted to write a different output where I don't specify a RA address。

 but I always just output whatever's an A because maybe I'm going to have a lot of stuff in A I need to output。

 so I should write an instruction to do that， What would that look like Well， fetch， fetch。😡。

A output in。And if it's signed Singhai as well。That's how we would modify and write our own instructions。

 just by oring together。The control signals we want for that instruction。

Assuming it fits in four cycles， if we needed to take more cycles。By the way。

 it wouldn't be hard to modify this。😡，The original version， by the way。

 of my instruction set I had was actually going to require five microcode steps。

So I needed to have it end early。 I'd have， I had a counter。 And if it ever got to 5。

 it would reset it， So it would only ever go0，1，2，3，4。 And whenever it got to 4。

 it would reset itself。 But it would do the fourth things。 So we needed5 microcode steps。

 So there is an old version。 you could find it on Github。

 an old version of this where this was a list of 16 by 5。

And I had additional things we could do to have slightly more sophisticated instructions。

But I got rid of that to simplify the design， and it's better this way， I think。But yeah。

 we could make this pretty easily。With not too much pain and suffering。

 we can make more sophisticated instructions that require more microcode steps。

 but here we only are using four。So we or them together。 So okay。

 notice that each of the 16 instructions start with the same two， no matter what we're doing。

 no matter which instruction we're running， we got to fetch it。

Now what's kind of neat is let's say for like here's just like food for thought。Consider that。

Like what must be happening in the system design？😡。

Let's say the first instruction I have on my computer。Is this？Right so load into a。

 the value stored and register。F in address F。Okay。Right？Consider that。I mean， really。

 when you turn the system on for the first time。In digital。

There is a value that will be in the instruction register。😡，And in digital。

 the value that it'll be when you turn it on always starts at zero。Now。

The same interesting phenomenon to a more interesting effect would happen if this wasn't within digital。

 but if I took my circuit that I have in my lab， in my office and turned it on。

 there would be a value in the instruction register。

 But does anyone know what that value is the moment I turn it on physically on a chip that I have。😡。

The answer is no， you don't know。 I know。I know there will be like four bits there for that specifieding instruction。

😡，Really， there'll be eight bits， it's eight bits wide， but in terms of decoding an instruction。

 I only really care about this， whatever is in that instruction register。

 I don't actually know what instruction is in the instruction register。😡，Right so before。

This like think。I need to put this instruction into the instruction register， I need to fetch it。😡。

But the fetch is the first two steps of this instruction， which is not in the instruction register。

 So how can it。How can I fetch an instruction？Where the first two parts of the instruction is fetched before I fetched it。

 this the problem？Make sense。

![](img/be0d8fc75edbfd31a04233fed5d768fc_86.png)

Do I have a picture of the whole system？spoilpoiler it goes down there。 Okay there is an instruction。

 I turn on the system， there's an instruction in here。😡。



![](img/be0d8fc75edbfd31a04233fed5d768fc_88.png)

I don't know what it is。Right。We don't know what it is。The problem is I need to get。



![](img/be0d8fc75edbfd31a04233fed5d768fc_90.png)

The instruction from RA。

![](img/be0d8fc75edbfd31a04233fed5d768fc_92.png)

I need to get this instruction from RA。😡，Okay。But。The fetch part of the instruction。Of this。

 because we know the first two steps of this is fetch。😡，So I need to get the instruction。😡，From Ram。

Without having this instructions's first two clock cycles available to me。

 because I actually have X X X X in the instruction register。X'is meaning I don't know。😡。

Is this clear？It doesn't because no matter what instruction is in there。

 no matter what bit pattern I have in the instruction register。😡。



![](img/be0d8fc75edbfd31a04233fed5d768fc_94.png)

No matter what the four bits are to specify which of these 16 we have here， no matter what it is。

We do fetch， meaning the fetch for the instruction that we're about to perform。

 the fetch part actually came from the previous instruction in the instruction register。

Do you see what I mean？Really like okay， let's say the next thing I do is load something into B。

 right， which is 001，1 and I load 111，0， the value in that one， right？😡，Consider that， okay。

 this value is in the instruction register， we move this into the address register， then Ram to A。

 Now we need to go to here， right？😡，The value， okay we are program counter， okay。

 we are starting the fetch of this instruction。😡，But the fetch？

That we're actually running for this instruction is actually this instructions fetch。

 It's the exact same fetch。 But the point is， the value in the instruction register。

Even though this is the next instruction I'm supposed to run。

 the first two parts are actually coming from this instruction's fetch part。

Which I think is kind of neat。It doesn't matter based on exactly what you said。

 the fetch is the same， no matter what we're doing， It doesn't matter what instructions in there。

Basically， if I showed you this， these two parts and said，W which instruction did this come from。

 you wouldn't know？😡，It doesn't matter， it's the same。😡，So basically what I'm saying is if I ran。😡。

In digital， when I hit run， if this is the first instruction。

 this is the second instruction in digital， I turn it on， I don't have a case of X X Xx。

 I actually have a case of 0，0，0，0， I know that that's what's going to be in the instruction register because digital starts everything at zero。

 which is nice。So I actually have a no op in fetch， so we actually run this part。

 this part of the fetch， this part of the fetch， but now this instructions in there。

 then we run this part of this instruction， then this then the next thing we're to do is try to run this instruction here。

 but really we go back and run this instruction's first part of the fetch。😡，This part of the fetch。

 then we go down to here。Down to here。 So there's actually， I kind of lied to you。

The same bit patterns are going to be run， but like where and when things are referencing the correct instructions。

 things， there's a little bit of a quirk to it。Raise your hand if this is clear。

 raise your hand if this is not clear。It's not clear。It's not clear。 Okay， what you。

 what are you wondering。So， you're saying that。My by my。So。Let's just start I turn on this system。

 we all know the first thing you have to do to run any instruction is fetch it right so if I want to run this instruction first。

 we want to run these four things right here。Right do you agree， that's what we want to happen。

But in reality， pay attention if this hasn't been clear to you。

 pay very special attention to what I'm saying。 In reality。

 that's not what's going to happen because in digital， when I turn it on， I have 0，0，0，0，0。

0 in the instruction register。 I only care about the four Bs for the operator。And that's no up。

So really， what's going to happen is what's in the instruction register currently 0，0，0， so we run 0。

0，0， microco counter 0。Increment the microcode。No ops。0，0，0， then microcode counter1。

Now the contents in the instruction register become 0001。😡，After running that part of fetch。

 because we just put it into the instruction register。So now after step。Zero after step one。

 now we actually have the instruction we want to run。In the instruction register。

That means we then run 00，01。1，0。0，0，0，1，1，1， where the counter is 1，1。

Then following instruction is this one。😡，0011，0011 corresponds to load into B from RA。

So I want to run。This line， but I'm not going to。Because what's in the instruction register currently。

 0001。So we run this instructions fetch。Now the instruction register actually updates to be this value because we now we put the new instruction into the instruction register。

😡，Now we can go and run this and then this， So the fetch part and the actual steps that we're doing to perform the instruction really are kind of independent。

I could have designed this in another way， maybe what I should have done is made it so each instruction here really was two steps and I completely eliminated the fetch from the lookup table and built like a programmable logic array。

 which would have been really easy for fetch。😡，嗯。In hardware， for the first two steps。

 like I could have redesigned it。At the end of the day。

 the point is it doesn't matter what the instruction is。Until we get to this part。

 because otherwise we're the fetch is from， it's the same no matter what。

 did that answer your question， are you sure？Mostly。Okay， and then the step by step， when in doubt。

 like everything when you're learning to program，1 in doubt， what does it say， Now。

 I realize when it's in Python And you're like， what does the code say， it's right there。 Now。

 when I'm saying， what does it say， there's a bit of a， like， well， what's the code saying。

And what does the physical layout mean， Like， there's a little bit more to it。 But one in doubt。

 you could figure this out， right， you just gotta take your time。

 Any ask questions before we wrap up。

![](img/be0d8fc75edbfd31a04233fed5d768fc_96.png)

![](img/be0d8fc75edbfd31a04233fed5d768fc_97.png)

Alright， cool。 we'll pick up here。Tuesday。It is。 you make them think。

