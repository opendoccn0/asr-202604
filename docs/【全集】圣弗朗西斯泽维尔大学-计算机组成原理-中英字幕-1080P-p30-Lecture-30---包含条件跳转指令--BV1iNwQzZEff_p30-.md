# 【全集】圣弗朗西斯泽维尔大学-计算机组成原理-中英字幕-1080P-p30-Lecture-30---包含条件跳转指令--BV1iNwQzZEff_p30-

All right。Where were we， we were。Conditional jump instructions， I believe， right？

Because the last thing we showed。Here amm I recording， I am perfect。What。The last thing I showed。

 I think， was like this， right， how we know what the hardware looks like to check OK zero。



![](img/dd2864624715a0c801f8b3b1cb50e2f3_1.png)

Was the carry bit high， whatever。 and was the significant bit high。 That's how it was designed。

 And again， this is the adder。 Really， the value from the adder would go back to like the bus here。

 I'm only showing it go to the hardware， the logic to check those cases。 And remember。

 we were checking if the value is coming out of like our ALU， which is just that adder。

 but we're checking if the value is coming out of our ALU or0。

 the significant bit is high or if the carry bit is high， not if like the value in the A register。

 No， no， it's we're looking at what's coming out of the ALU。

 and we want to remember if the last operation we cared about。



![](img/dd2864624715a0c801f8b3b1cb50e2f3_3.png)

Had that。Flag that signal high。 So we had to be careful about when we enable that register。

 The register will latch in。 It will save。Okay， what is the status。

 What are these signals after I'm doing like arithmetic at the right time。

 because if we don't do it at the right time， these signals get way out of whack and we're not really observing what we want to observe。



![](img/dd2864624715a0c801f8b3b1cb50e2f3_5.png)

![](img/dd2864624715a0c801f8b3b1cb50e2f3_6.png)

hoop。

![](img/dd2864624715a0c801f8b3b1cb50e2f3_8.png)

Cool， so。Great， how do we start to actually make these instructions。 We've got that hardware。

 How do we make this instructions now。😊，Again， this is another one of these cases of。

 I don't think it's hard to wrap your head around， but it's definitely not trivial。 Okay。

 it's not complicated， It's not hard， but it's not trivial。So。We know that we can do a jump。

We have a jump always instruction， right， So we know what the control logic looks like for that。

 And we also have a way to store those signals based on what the last operation was in a register。

 So really， what we want to do is like based on the contents of the register。If I want to do a jump。

 if the last instruction。If the last operation gave me a zero。

 like I want to do like a jump if it was a zero。😡，So。Only when。That zero signal is high。

Jump is going to work just like jump always， but it's not jump always。

Opper in to the program counter， right， that's how we would do the jump。

But if the zero flag is not high， we want our jump。Wanted zero to do nothing。

 we want it to be a no op effectively。So only when that flag is high， will the instruction。Do a jump。

 but how on earth do we do that？Okay， that's what we're going to learn here。

But to make sure we got the logic， let's go on， Okay， so。

The various status flags can now have determined。And stored in the flags register。

 We need conditional jumps。 We need the control logic。 We need to add this hardware or whatever。

 The existing control logic that we do have also needs to be updated。

 One of the key things that we have to update here is like， okay， fine。

 what do we need to add to the system。 We actually have to add that flags register to the system。

We need to update our instructions to be able to do like jump。Zero jump， significant jump carry。

 we want those to be there。And we also need to like how we do that well figure out。

 but we also need to like update our existing control logic for all the other operations。 I mean。

 really only for like two of the operations， but we have like a new like control signal。

If you don't remember it's。That flags register enable。

 We have a new control signal that is enable the flag register after we've done like additional or subtraction。

So it's only on those instructions where we need to have that control signal。

 but the point is how many control signals did we have before， like 17 or something， maybe it was 16。

 I can't remember。We had 17。 The reason I know is we had like eight， eight and1。We need another one。

 So we're going to need to add a new like constant and whatnot。 but okay。

So there's a couple of things we got to do here to be able to have this working in the system。

So conditional jump control logics， the conditional jumps allow the program to jump to different parts of RAM based on some condition。

 like we were talking about， when the status flag is high， when the respective status flag is high。

 a corresponding jump would do the jump， if that corresponding status flag is not high。

 it does nothing。So the program counter is updated to contain the new memory address。

 the address of the new situation， this is just the way they jump already works。 So for example。

 consider a zero jump command or a jump zero command let's call it JMP Z right JMPA was jump always this is JM Z jump 0 If the zero status flag is high。

 update the program counter If the status flag is low， ignore and carry on that's a noum。

 So this is an interesting instruction because all other instructions were always do this。

But this instruction will behave differently depending on the status signal。That's the crux here。😡。

So the instruction effectively has two cases， like the jump case or like theOop normal default case。

 let's call it， okay。😡。

![](img/dd2864624715a0c801f8b3b1cb50e2f3_10.png)

The control logic for the two version of the instructions effectively already exist。



![](img/dd2864624715a0c801f8b3b1cb50e2f3_12.png)

The jump is fetch followed by update the program kind of's the jump A instruction and the do nothing is just the know op。

 so we don't have to get overly creative with what the control like the microcode looks like for those instructions。

For the two versions， at least， we know what they are。

 we just need a way to be able to control which of the two versions we're going to do。

And there's a lot of ways we could do that。We're going to go with a familiar straightforward strategy。

Yeah， so what does not exist is a way to select which version to do。

 like the jump or the No op version。 So controlling the cases。



![](img/dd2864624715a0c801f8b3b1cb50e2f3_14.png)

Do we have any questions actually so far about where we're headed？Controlling the cases。

 so if a status flag stores the respective condition。

 they indicate the version of the instruction that should be performed。Okay。Think about it。

If we have。

![](img/dd2864624715a0c801f8b3b1cb50e2f3_16.png)

Whatever the instruction is， right？There's four bits here。

I shouldn't draw them as zeros like I'll put them as like x's because who cares what they are。

 it doesn't matter。And then why is the。Right。That's the eight bits for the let's say this is like the jump carry or jump zero or jump significant。

 It doesn't really matter。Right so we actually have two cases。We have a status signal。😡，For， like。

 let's say this is Ju 0。 So let's say we have like the J Z。

 or let's just call it the like the Z flag。That's what I called it there， I think。That's a bit。

 It's a status signal， if it's zero。Like think every other instruction jump always acts the same way。

Add always acts the same way。😡，But we have jump carry or jump zero or jump significant。

 If this is the zero flag， if the zero flag is low， this instruction should be a no up。

But if it's high， it's going to be another one。 So this flag right here basically gives us like a branch。

Right， now， have we ever seen any design where like， oh， well， okay。

 how can we kind of modify something like a lookup table。

And add another bit that has like a different meaning。

 but it basically selects two different chunks of the lookup table to run。

 Remember doing this like several times like what we already did with the lookup table for the control logic with the microcode counter and what we did for the like the sign signal for the output register。

 That's exactly what we're going to do here。We're just going to add to the lookup table。😡，In fact。

 we're going to do that three times for the。I don't know if this is the order I do。

 but we're going to do that three times for the lookup table。 Now， when you look at this。

 that means the lookup table is going to get a lot bigger。Because you got to double it。

 double it again， double it again。 In fact， it's going to be eight times bigger than it was before because we need to have the control logic for every combination of those three bits。

So lookup table is going to get a lot bigger and there's going to be a lot of redundant information because imagine like。

Imagine we have like。Load A from RA。😡，Right， what is the control logic for load A to Ram Well this is already in the lookup table。

 Well， if this flag is 0， what is the control logic， Well， it's one way， If this is one。

 what's the control logic， It's the exact same way， It doesn't change。

 So we're gonna have a lot of redundant repeated information。 that's fine。 It's a lookup table。 easy。

 P。Anyways， I'm jumping ahead， we're going to get right there。So， okay， the status flag， Okay。

 the same idea used for dealing with the output register signed unsigned case can be used here。

 Multiple lookup tables with the multiplex could be used or a single larger lookup table where one of the bits in the input pattern for the lookup table kind of controls which chunk of the lookup table to look at。

 This chunk corresponds to when the Z flag is low。 This chunk corresponds to when the Z flag is high and so on。

Here we go， so with the idea， this is what we got。We have our operator。

 we have our count for the microcodes here。' don't get it。 this was me saying the instruction。

 the operator opera and here， this is operator microcode count。

 It's just a bad coincidence that I use X and Y， and these are the various flags。

Point is our lookup table， which originally had six inputs， will have nine。Six， the four plus two。

And then three more on what do I do for each instruction based on the various stages of this？😡，哥。

Cool。So like before different segments of the input of the input to the lookup different segments of the input to the lookup table have different meaning。

 right， the least infinite2 bits， microcode counter， the middle four bits。

 that's the operator of the instruction and the new three bits are the various status flags。



![](img/dd2864624715a0c801f8b3b1cb50e2f3_18.png)

So something like this， this would be like an example of the lookup table。Okay， now。

 what do we have here。 Okay， so this is our microcode counter。 This is some instruction， right。

 so imagine we have some arbitrary instruction doesn't matter so much what it is。 We got it there。

 and then we have the various flags。 This is our new control logic lookup table。

It's got nine inputs 0 through8。The least significant two are the microcode counter， the middle four。

 that's the instruction operator。And these three here， those are the control logic。



![](img/dd2864624715a0c801f8b3b1cb50e2f3_20.png)

You'll also notice down here， we also have a FLG。 that's the flag register。En signal。

 So I also added the new， I have0 through 17 here。 So there's 18 control bits。

 control signals here because this one here would have to go to that flag register to when and when not to enable it。

So right now we're working on like， okay， we have to update the control logic。😡。



![](img/dd2864624715a0c801f8b3b1cb50e2f3_22.png)

We updated the hardware for the control logic。We've got more inputs。

God ability to input these values。The signals， and we have the ability to output additional control signal there。

That's where we are， but we haven't looked at what the lookup table's content looks like yet。

 we'll get right there。 But do you have any questions about this general design？No everyone's happy。

 cool。

![](img/dd2864624715a0c801f8b3b1cb50e2f3_24.png)

So since the additional inputs， the size of the tables inputs must grow each segment。Yes。

 so keep in mind， though。When these are all zero。We still have like 16 instructions。Right。Plus。

 each instruction has four parts to it， but there's still 16 instructions。But then when this is high。

 we have like well what the 16 instructions look like when this is high。

 what about when this is high， what about when this is high。

 what about if these two are high or these two are these two are all and sort the various cases。

 So we end up having eight batches of the 16 instructions。

 Almost all of those batches are going to be identical。

 the only difference will be how do the respective jumps work。



![](img/dd2864624715a0c801f8b3b1cb50e2f3_26.png)

Each of the eight segments of the lookup table。Since there， in addition。

 the side look of paper grows by eight times。 Yeah。

 each of the eight segments of the lookup table correspond to how the instruction should work。

 given the state of the status flags， the state of the status flags However， of the 16 instructions。

 only the three conditional jumps will be different depending on the status flags。

 So with this design， Yeah， we have a lot of redundant information。

 Is it clear that we have redundant information because like addition or load a or output is going to be the same regardless of what the status flags are。

 It's only the three jumps that we're going add。Allright， with this design in mind。

 there still needs to be control over when the status flag is enabled。

 That's what that control line is there。 That's why we have another control signal that we've added to our system。

Okay，En the flag， register so。The status flag register needs to be enabled at specific times。

 only enable it when performing addition or subtraction。

 I don't want it to be enabled at any other point in time。 In fact。

 it's not even that I want it enabled during addition and subtraction。

 I want it enabled at a very specific time during addition and subtraction right。

 So it's another microcode。 and we have to put that microcode in the right spot or modification to the microcode。

😊。

![](img/dd2864624715a0c801f8b3b1cb50e2f3_28.png)

So every instruction is allocated four clock cycles。

 although additionion in a subtraction only require3， fetch2。

 output from ALU to the A register instead the subtract signal when necessary。

 therefore the question is， when exactly should the status flag signal be set high？Okay。Right。

 so addition and subtraction， when should the status flag signal be set high。Like if we go here。

Let me go here real quick。we're going to see。This， can you see this reasonably well？

The glaring here is it's really bright， so it's kind of hard to see。

So here's addition and here's subtraction， right？So each instruction does have four。

Steps that it could have1，2，3，4 based on the microcode counter。

 unless you're thinking about what you did in the assignment right where you end early。

Raise your hand if you're doing the assignment。So the end early thing。

 you can think to that because that's what we're getting at here。When should we enable？Flag register。

 enable。Okay。First and foremost， we could talk about it， but first and foremost， not during fetch。

 That's for sure。 Should we Would it even make sense to do it there， maybe I don't know。

I suppose like。Maybe you could say。Here are long story short。

 You want all your fetches to be the same。 Never mess with fetch。 Leave fetch alone。

 Never mess with fetch。 Okay， so the question is， should I put it here， Should I put it here。

 Should I put it here。 Like， I got some questions。Could we put？The enable here。😡，No。

 that would be a problem。😡，Why， because I'm outputting from the AU into the A register。

 the value in the A register would change。What the ALU kind of like has ready for output would change。

 therefore， the status signals would be completely irrelevant to the last operation that wouldn't work。

This is kind of what we were getting at last time。 because think， remember with the addition。

 if I had like 5 and -5， let's let's say subtraction 5 and-5。 So subtraction here。Before this goes。

That adder is already like ready to output zero， right？Before we do any of this。

 it's ready to output zero。After it does this microcode step， the value in the A register goes from5。

😡，To the result， which is zero。So the value in the a register becomes 0。

 And now now our adder has 0 minus5 negative 5 ready to be output。

 but we're not going to output from that adder anymore， right。

 we've got that driver that blocks the output because remember， the adder。

 no matter what is always calculating。The result of the A and B register。

It's just when we output from that to the bus， that's like when we had control over it。

 So the point is。I can't do it here because if I did， A changes， meaning what's in the adder changes。

😡，To something that had nothing to do， I mean， it had to do with the previous operation。

 it's related to it， but it's not the result of the previous operation。😡，So quite clearly。

 we can't put it here。😡，But。😡，Can we put it here？😡，Is it safe to put it here。

Here's why I'm asking is it actually， let me make sure I don't have it explained in the content here。

Okay， therefore， the question is， where exactly we do it。

 It does not make sense to do it during the two clock cycles of fetch。 They got to be the same。

 Leave them alone。 It has nothing to do with the underlying instruction。 Okay。

 it could work during the A L U at this instant。 It could work during the A L U to A register step。

 At this instant， the value in the A L U has the value to be calculated， right， so。

The value coming out of the A L U。I want it to that's the value I'm calculating。

 So if it was like a0， the zero flag should be high。 I want to latch it then。Okay。

 this means the status flag have changed， for example。 Okay， therefore。

 the status flags at the time relevant。 Okay， this is just me saying what I already said。 Therefore。

 the flag register enables should be high at the time that the A U is being output， okay。



![](img/dd2864624715a0c801f8b3b1cb50e2f3_30.png)

Let me digital。Perfect， perfect， perfect， right， So run I've got。L。Perfect， okay。

So here I'm doing like 5 minus5。 This would be like a microcode step， right。

 I'm about to output from here。Back to the A register。

 which you know this is the stand for whatever is in the A register， right。

 so this is what I want to go back to there， but we can see at that instant。



![](img/dd2864624715a0c801f8b3b1cb50e2f3_32.png)

At that instant， that's when we want the yes， it's zero， that's when we want to latch it， yes。😡。



![](img/dd2864624715a0c801f8b3b1cb50e2f3_34.png)

Perfect。But。😡，Is it possible， Like， let's go back to our。Is it possible？That。

Like this is a big concern and we've talked about this before。

 and you may have thought of this during the assignment if you worked on this part of the assignment。

Is it possible？That。The value from the adder， it's being sent to the A register， right？😡。

So the value in the adder is being sent to the A register。

And I want this to be sent to the Fls register， right？

Is it possible that the system latches data into the A register？Thereby。

Modifying what this is in the output of this。Before that status flag can latch into the Fls register。

My question really comes down to how synchronized is my system？😡。

I want to be able to latchen the A register。😡，And latcha into the flag register at the exact same time。

I suppose it's fine if I latch the value into the flag register before the value gets latched into the A register。

Right， because I can latch into the flag register fine， oh， then a updates fine。

 but I already latched the Z flag。Okay， that's fine。

But if it was possible that the A register's value latches in before the flag registers value。

 we'd have a problem， right， we would effectively have what I've been stressing。

So how synchronized is our system。 And this is a big question。

 This right here is a question we need to be very concerned about。U in this class with our system。

 we don't really need to be that concerned， but it's something to be aware of because when it comes to designs of system like this。

 these are some of the limitations we have。 How synchronized can our system really be。

If the synchronization gets out of whack just enough， and this becomes a bit of a problem。

 imagine we think these things are being latched at the same time， but they're not。

And we think we're latching the result of the A and B we want。

 but really we're latching the result of the AB back to A updated and then latched。

 that would be a big problem。😡，So is it possible？For us， realistically， it's not possible。

 It's designed such that these these things are designed， such that when the clock happens。

The value is like sitting here。Imagine like this is my。This is my register， and I'm like right here。

😡，Okay， the values right here at the register， this is the Z flagake， and then over here。Is like。

 I'm trying to latch in。 Let's say， right here。 I'm trying to latch into the a register。

 Like the data is right there already。 The signal on that line is right there。 It just， it can't。

 It can't go into the register until there's a clock cycle。 That clock cycle is like， okay， go。

So the data is already there， it's not like there's like this like travel time that there is。

 but like consider that the data is already there。😡。

So the data is there and the same data is right here。

 So when it happens and the clock is happening such that it happens at the instant of the clock cycle。

 they're both fine。But it is reasonable to wonder。How synchronized is my system if these things aren't synchronized am I in trouble。

 if you really， really， really， really， really， really， really wanted to hedge against this。

 what you could do is say， okay， at this moment， before I ALU out at this moment the value that the ALU has is the value I want to like observe for the status signals。



![](img/dd2864624715a0c801f8b3b1cb50e2f3_36.png)

So I could latch into the flag register before any of this happens。

The only way I can do that is to move these to here the fourth step and then give latching the flag register its own microcode step。

 and then we would be super safe。Latch the status signals， then output。

 And then it has a chance to modify because it's entirely fine to latch the status flags， then a。

It's fine to do them at the same time， but it is not okay to latch A and then the status flags。

So we could design it that way， however， for us， it's not going to be an issue。

 and there is a cost to that。😡，You can say what's the harm in being more safe， the harm is。

It uses an additional clock cycle。😡，You might say。But it takes four clock cycles no matter what here anyways。

 yes， but that was our design。 and if you do the assignment。

 you will see how you can modify these to be a little faster。😡，Which is nice。

So I've said this a bunch， and I'm going to keep saying there's always a tradeoff。

 just like there's always a trade off in the software you design。

 there's this trade off in the hardware。😡，And it's interesting to think about that。Is that all clear。

 cool？

![](img/dd2864624715a0c801f8b3b1cb50e2f3_38.png)

Alright， so one may wonder is it possible for the value from the A you'd be latched into A。

 thereby altering the status signal before the value from the status signal can be latched into the flags register。

This is not an reasonableasonable question ask。 It can be addressed by making an additional in subtraction。

 take4clock cycles， right， Yeah， we just said that， however， this is not a real concern。

 Give the synchronization of the system within digital values or latched into registers。

 The instant the clock goes high and practice， there would be some delays due to physical limitations of the hardware。

 But the delay on latching of value into a register would be less than the。

This is also suggesting that the time it would take to go from the ALU to the flag register versus the time it would take to go from the ALU to the flag register。

 nope。😡，AilU to flag register would somehow take longer。Then let me draw the components。

Here's why like this concern is perhaps。There's an argument， it's unrealistic that this is a concern。

Because。AU。To flag。There is a time there。And then A U to A， there's a time there。

So is it possible that the time it takes to go from here to here。

It's somehow longer than the time it would take to go from the ALU to A back to the ALU to the flag register。

😡，Probably not。 That's ridiculous。 right， Like， why is it so ridiculous。 Well， we'd have to。

 First of all， it's clearly a greater distance， but also。

How could a second signal beat the first signal here， right， Like， it has to go that same pathway。

 So obviously， that's kind of perhaps a little overkill。

 But it's still a really interesting point of discussion， nevertheless。All right。Alright。

 including the flag register in the system。 Okay， we talked about how we have。 We have to like。

 update。The control logic， at least for adding and subtracting。Those instructions。

So like the contents of the lookup table for those corresponding instructions need to be modified。

 but okay， that's great and all， but how do we actually add this flag register to the system， Well。

 here's how I did， I put it right here。Okay， so what do we have， I took。Look， here's the adder。

 the adder still through the driver goes back to the bus。

But we've got this signal right here and also the carry signal right here。They go over here。

And if you recognize this from what we just did， this checks zero， this checks the high bit。

 and this is the carry。All right， flag register。Yeah。Then from the flag register。

 the output of the flag register， which is those three bits， just it's on a single signal。

goeses down here， gets split into the three that go into that lookup table。

So this lookup table has those nine inputs。

![](img/dd2864624715a0c801f8b3b1cb50e2f3_40.png)

And finally， we have， okay， obviously it's connected to the clock， but we have this enable signal。

That comes in while it's one of these new control lines right here。Pretty cool。



![](img/dd2864624715a0c801f8b3b1cb50e2f3_42.png)

Right now all the gaps on the EAP system are filled in A， no more gaps。 It's nice and complete。Cool。

 right？ Yeah， you better enjoy this。 The amount of time I put。😊。



![](img/dd2864624715a0c801f8b3b1cb50e2f3_44.png)

Like you might be like， how long did it take to move it。 It's not just movie。

 Every time I move something。 I have to go and update the digital files。

 I have to go and update the figures， I screenshot， output， save， resize， update。

 Maybe sometimes it requires updating the course making one damn change to any of these placements here was such a nightmare。

 And 9 times out of 10， I would take like a screenshot where I have the grid on。😊。

And then I'd upload it and be like， and then I have to do the whole thing over again。

 So what I'm saying is you better appreciate this。😊。



![](img/dd2864624715a0c801f8b3b1cb50e2f3_46.png)

It is a nice design。 I put a lot of work into it。Allright， cool。Again。

Where these signals here from the adder are basically， well we're observing the carryout。

 it's not doing anything else， we're observing the data coming out of the ALU。😡。

Zero significant carry。Flag register， the output of the flag register is always being fed into this lookup table for the control signals。

Again， microcode counter instruction operator。Control flag flags。

 And we have a control line coming into here to control when this flag register is enabled。

 We already talked about all those bits。 All we did now is combine it to the our system。

 our bigger system。All right， any questions， if you do ask them now？To be clear。If your question is。

But how does it know， It doesn't yet。 We haven't。 We haven't。 We need to go and screw with this。

 We need to actually fix this lookup table's contents。And again， thank goodness。

 it's a lookup table and not a gigantic。Messive programmable logic array of ans and ors。

Because that's just， I don't want to do that， right， So we're going， you know， a lookup table， easy。

 peasy， cool。Any questions， thoughts， concerns， comments， anything at all。



![](img/dd2864624715a0c801f8b3b1cb50e2f3_48.png)

All right，'， let's fix the lookup table content， So the content of the lookup table needs to still be updated to account for this new stuff we want。

RightThe three new commands， instructions for the three different conditional jumps need to be implemented。

 the status signals serving as inputs to the lookup table need to be accounted for。

 right we've got additional input lines and we need the additional output signal from the lookup table to control the flag enable。

So a modified version of a script that we already use。

 we wrote that script to nicely generate like which script？This script to nicely generate。Oh。

 this is the updated version。 Oh， this whole time I was using the updated version。

 you can see that I added the flag。 alright。 Well， I thought I was using the old one。 It's fine。😊。

We can update this script that we already wrote。 That's why this looks pretty damn familiarmiliar to you。

 right okay。

![](img/dd2864624715a0c801f8b3b1cb50e2f3_50.png)

First thing we do， add a new control signal。A new bit pattern for that control signal。

And I put it right here， and you say why there， why not at the end， why。

 so it would fit my pretty design。 That's why it's where I put it。 There's no other reason。😡。

And again， you look at this and you're like， that bit pattern means whatever。

Two to the power of eight。1615，2 to the power whatever that is， right？ remember。

 it's not about the integer value here。 It's about the bit patterns。

 The bit patterns are what we want these to really be。 I know that that's an integer。

 But I just care that it's a bit pattern。 How do I know that there's also 18 here。 Well。

 these are groups of 8， these underscores don't need to be there， I don't know if you know this。

 But in Python， if you want to visual to add visual clarity to your your numbers。

 you can add underscores， it has no impact on the value of the number。

 It's just a typographical thing right， So if you've got like you know， if you like groups of three。

 It' it's hay。 If you've got like millions or billions。

 and you're looking at a number like what number is that It helps for visual clarity here I did it in groups of 8。

 because。Bit bitetes make sense。So 8， 16， 1718， that's right， so I did have to update the halt。

 I did have to update these ones， obviously to insert the flag register here。And then everyone below。

 I didn't really need to add an extra the zeros here because there's assumed leading zeros。

 but you know， for consistency and intentionality， I included the leading zeros。Right？Right。Cool。

Yeah。Yeah， yeah yeah。Any questions about these constants？Remember， it's just the bit patterns， right。

 And they're just there to make it easy to be like， which signal。

Do I want to go out from this lookup table？Now， because like I'm going to also create three four new constants。

 one for each of the the jump instructions。 Jump always isn't that special。

 but it's very similar to the others。 I'm just going to set these here。 These constants。

 These are the bit patterns for those respective instructions。

 You can see that I put them in the blank spots。 These were no ops before。

 There's still no ops half the time right， but anyways。

 I just kind of grouped them together make sense。I'm just setting them aside because it'll make some。

 you know， you'll see what I do with the code。 The microcon instructions are stored in list。

 The specific microcodes for each instruction will be created with bitwise or's。

 The difference here versus before is that we've included the flag signal。Here， right。So。

This is exactly the same as before， except for I added the flag enables。😡。

We audit with these constants。All right。Now also these three。

 I've also added the instructions for jump。Jump zero， jump significant， jump carry here。

 obviously but。This would be like the default。Way they work。When all the status signals are zero。

 those jumps should do nothing， they should be no ops。So I leave them alone。Right。Yeah。So far。

 so good。 Okay， so how are we going to add these things？ Now。

 there are a lot of ways we can add these things。Maybe the way I added them。

 the way I programmatically included them in Python here to generate the lookup table。

 I will admit that I wrote it in a way to like amuse myself and impress myself with how good I am with like low bits and whatnot。

 So it may actually hurt how well you can understand it。

 I don't think it's too difficult to understand。😡，But I do admit that most of it。

 I was just kind of impressing myself with how I did it。 So if you're like。

 why would you do it that way， Because I wanted to。

 if you think it's unclear and you would have done it a different way， more power to you。

 it's entirely fine。 How many ways are there to solve a problem and infinite， right。

So here's the 16 instructions。 However， the conditional jumps need to work differently in the various cases。

 That's what this is all about。 So by just saying， oh， there're 0。 Well， yeah， there're zero。

 but that's like their default behavior。 We need to somehow account for these things。

 So and also you'll see that like， okay， here's what the 16 instructions should look like。嗯。

When the three status signals are 0， here's what I'm going to do。 I have to repeat this eight times。

 right， one for each of the various。All possible combinations of the three bit patterns。

If you're like y8 two to the power of three， right。

 how many combinations of three bits are there eight？嗯。Anyways。

 so all I'm going to do is I'm going to take this copy， paste， paste， paste， paste eight times。😡。

But for each time I'm going to just like update this or this or this。

 depending on where I am in that bit pattern。😡，I'm going to update that no op to not be a no op or the jump to not be a no op。

 but to be。😡，The jump always， basically， that's what I'm going to do。Okay， that's the idea。Alright。

 actually， I， I've got a pretty， I， I think my comment in here for how I explain how I do it is pretty nice。

 But I'm gonna see how I explained it here。 And then if I don't like it。

 I'm gonna go through my comment， so。😊，What do I have here， Okay， The above， however。

 the conditional jumps need to work differently， as discussed， each row。

 individual microcode is accessed by some input pattern in the lookup table with this new design。

 The three most significant bits correspond to the status signals， right， the C， Z and C。

 S and Z carry significant 0。😊。

![](img/dd2864624715a0c801f8b3b1cb50e2f3_52.png)

![](img/dd2864624715a0c801f8b3b1cb50e2f3_53.png)

Flags， instruction steps， the above list of 6 instruction of my code corresponds to the first set。

 so they would be like 0，00。We have those 16 we just saw。If I say 001， I have the 16 we just saw。

But this one should look， should have this。There。Right？If it was 010。This would be there if it was 1。

0，0， that should be there。 If it was 1，1，1。This should be here， here， and here， right？

Because it's possible， remember。All the status signals can be high， but I don't give a shit。

 but each jump would still work。😡，If it was， right？All right。All right。

 so the 16 patterns would follow this particular system。

 and if this pattern doesn't make sense to you， good luck。When the flags are 0，0，0， no flags are set。

 0，01，0 flags 010， sign significant flag， 011， that's as significant and the0 flag were high， 1，0，0。

 carry is high， 101， carrying 0 high， oh oh。I messed up typo typo， typo， that should say 1，1，0。

 carry ns significantignant。 and then 11，1， all of them are high。

 So I need to update those three jumps。For when they're course to be like the jump always。

When their corresponding bit is high， that's it， That's all I got to do。



![](img/dd2864624715a0c801f8b3b1cb50e2f3_55.png)

Alright， so for each of the eight groupings， the conditional jumps will act as a jump when the respect of sing goes high。

 Otherwise it acts as a noop。 So how do I do it。 Here's how I do it。 This was。

 This was like what I mean by like， I thought this was a pretty cool implementation。 I liked it。

 If you hate this， deal with it。😊，So how am I doing it， well I'm running to the hex file。

 no matter what I start with V2。0， RA， whatever。😡，And then okay， for the status。

 for the flag state in range 8， this is a loop that's going to go from 0 to7。😡，Okay。Z to seven。

 we're looping for each of these bit patterns， except this one would be correct。Okay。

So for each grouping。I'm calling it the flag state。For I instruction and enumerate instruction。

 so loop over each instruction。😡，Now， if I is equal to jump Z。

Meaning that the current instruction I want to do is equal to jump Z。😡，Right。

 which would be this one。 And if you're like， how does it know it's that one because of that constant。

 right， If it's that number， what number is that， that's 8，9，10。



![](img/dd2864624715a0c801f8b3b1cb50e2f3_57.png)

0，1，2，3，4，5，6，7，8，9，10。 If it's the jump Z instruction that I'm to be writing。

 should it be a no up or should it be a jump， right？ That's the question。So。

If it's the jump set in the status flag and 001， basically by taking the status flag count， is it 0。

1，2，3，4，5，6，7，8， ending it with one， if the result is not zero。😡，That bit was high。

 and that's what that means， right？If you're like， wait。

 what you can figure that out all right so basically if it's one。Because I'm seeing blank faces。

If I had 0，0，0，001， and I handed those together， what do I get？What's zero and zero？Z and zero。

Zero and one。Right， there you go， if I have 001 and get oh I go one。Oh， and a， that's the Z。

 That's a， that's what I want， right？If I have here， let's 1，1，0， what's1 and0？😡，One and zero。

 zero and one。You get it now， right basically when it's not zero。😡，Ay， that's what we want。

 and then I say， okay， or if it's the significant one， and I do it with that bit。

Or it's the jump carry， and it's that bit。Basically， if I found a case。😡。

Where the instruction should be the jump。I just put in the jump instruction。Okay， and wait。

 how is JMPA the index of the instruction list？😡，Because that's a9。

 and that list at index 9 is the microcode list for that particular jump。



![](img/dd2864624715a0c801f8b3b1cb50e2f3_59.png)

Right。Otherwise， just write the whole thing， just leave it alone， take the current instruction。

 and put it into that line， cool。Cool， I think that's cool。 You can see what I mean， right。

 this pretty cool coding， right， isnn't it fun， I think it's always kind of fun to program with like bits in mind。

 right， doing like actual like bitwise Booleing operations。 I think that's so fun。😊，Yeah。All right。

 all right there。 And now。Yeah， cool。 right。 Come on。 He should be。 He should be so impressed。

All right， And then finally。We would load this into our lookup table。And that's it。

With that new thing。Our system is now turning complete。We have a complete， complete。

 complete computational system。 clap， Yes， clap for me， yes。There you go。There we go， we did it。

Obviously， its biggest constraint is we have 16 bys of RA。 That's a big constraint。

 but we could do everything computationally。If we go back to that problem we had of all right。

 print out to one， if it's less， if some value is less than 10， otherwise output  zero。

 remember we talked about this like one or two topics ago and we was like， oh， curses。

 we can't do it。😡，Can we do it now， Yeah， we now have the ability to make a decision。

So how do we do it， load of value to register A， subtract 10 from the value。

 if the result is negative， the most significant bit is high。The value must be less than1。

If the result is negative， jump to the part of RA that outputs a one。

 how do we jump to the part of RA with the new instruction， JMC， which I think was a no JMPS。😡。

Which was 11， right， So the bit pattern 1，0，1，1。That's our new instruction or。B， right， no， A， yeah。

 B。Yeah。呃。

![](img/dd2864624715a0c801f8b3b1cb50e2f3_61.png)

If the result is not negative， oh put zero。 So what would the machine code look like。

 this is what the machine code would look like。Here I've put the number five because why not， right。

 but what do we have？Load into a the value from F。 What do I have， I've just got five。

 just it's some example value， it doesn't really matter。呃。I load into D B direct the value A 10。😡，E。

 that subtract。B， that's jump。Jump where， jump to memory address6。If the result。Produced if B。

 if the significant bit was high。😡，Otherwise we do nothing， so if it is high， we jump to 6， 0，1， 2。

 3，4，5，6， what do we do that's output the contents of E， the contents of e is a1。F halt。

But if we didn't jump but we just did a no op， we just carry on， I'll put the contents D。😡。

That's a zero。Halt。Now we actually can jump， this will actually work。😡，We're out of time。

 I guess I'll have to wait till next week to see it run。



![](img/dd2864624715a0c801f8b3b1cb50e2f3_63.png)

If you can't wait， you can run it on your own。Alright， I'll see you all later。

