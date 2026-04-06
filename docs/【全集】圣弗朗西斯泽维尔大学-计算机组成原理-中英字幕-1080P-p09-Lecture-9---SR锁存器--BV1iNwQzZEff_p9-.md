# 【全集】圣弗朗西斯泽维尔大学-计算机组成原理-中英字幕-1080P-p09-Lecture-9---SR锁存器--BV1iNwQzZEff_p9-

For real this time。 So， yeah，1 bit of information。 And if we want to store， who。

 if we want to store more than one bit of information， well， that's actually not too bad。

 All we have to do is chain。Several of these things together， if I want to store  four bits， 8 bits。

 28 bits， whatever， I just chain them all together。

Each one would have like a signal line because remember we can only store one bit on one signal line。

 I know in digital we showed you how there was those mergers and splitters。

 but that's only for a visualization thing to clean things them at the end of the day。

 like each wire can only ever carry one signal high or low。

So each one of these would have some input line coming in。And some output lines coming out。

But if I wanted to store the pattern 0110， I'd have like 0110 coming in。

 and then I'd save it somehow， that's the idea。

![](img/618ab8e581dab644fa9efc6669c87f91_1.png)

And if I wanted to have like， well， okay， I could store4 Bs。

 But what if I want to be able to store like。Multiple sets of  four bits， right， I mean， this is。

 we're working towards Ram。 We we know where we're going， right， This isn't a mystery。

 I want to be able to store。Sequences of bits and a lot of different sequences of bits for whatever I want to use them for in the future。

So how do I do that， Well I just chain them together this way。

 Each one of these would have like a signal line coming in， you know， maybe like one signal line。

 like this is the， let's say like this is the zero bit。

 It doesn't really matter which end we start at like 0，1，2，3。Right or。0，1， the twos， the fours。

 the8s， whatever， right。I'd have like a line coming in that would connect to each of these because you know。

 and then I'd have to have a way for my system to select， okay， like imagine I have the pattern 01。

10。And I want to store it in here。 Well， where， right， we know zero is going to be in one of these，1。

1，0。But I need a way to be like， well， which row？RightSo I'd have to have some control over like which row。

 And if I wanted to get information out， I'd need some way to control which。

Which row I want to output。 But this is the idea。So any questions about this abstract high level idea？

It's no mystery。 Look。 I know like， we're working towards Ram and we're like discovering how to make Ram。

 But we know where we're headed。 right， There's no mystery here。 We're， we're building Ram。Memory。

 at least。

![](img/618ab8e581dab644fa9efc6669c87f91_3.png)

And then I had this design， again， let's not get too focused on what each of these boxes are。😡。

It's just a magical unit that can store1 bit of information。And have a look at this。

 We can look at this and get a sense of what it's doing。We have data lines。

 so these are the signal lines。 let's pretend this signal is like this again。

 that zero like the least significant bit。And then more and then more and then more， right。

 more significant as we go。 And each， that line is connected to each of these， right。

 Because if I want to put in the pattern 0，1，1，0，0，1，1，0。

 So each of these has like a 0 wanting to be input into here。😊，But I need to have a way to be like。

 okay， actually input into which row。And we're going to do that with the decoder。😡。

Or we could do that with the decoder。Right， which row do I want？😡，0，0， okay， activate this row。😡。

Do I want the third row， so that would be the pattern？😡，Sorry， like the fourth row， the 1，1， right，3。

 I put in a 1，1。 Well that would activate this row。So that's how I can select a row。

So like each one of these has a zero。😡，A one is like on this line coming in。

 ready to be fed into his memory。But then I want to be like， no， no， no。

 actually put it into this row or something。And in a similar way。We could do the output。



![](img/618ab8e581dab644fa9efc6669c87f91_5.png)

These are the output lines。😡，You know， again， least significant bit。Who remembers what these are？

You don't remember。It's not a D multixture。 It's a multixture， but yout close enough。

 It's a multiture。We have the address line coming down to select which one of these do I actually want to output on that line？

Which one of these， Which one of these， Which one of these。Look。Everything in this row， part of me。

 everything in this column。Is connected to this multiplexer。But only one of these rows。

 I actually want to output。Right？

![](img/618ab8e581dab644fa9efc6669c87f91_7.png)

Like， imagine I in the top row， I have 0，0，0，1，0，0，1，0，0，1，0，0，1，0，0，0。

 Let's pretend that's what we have， okay。

![](img/618ab8e581dab644fa9efc6669c87f91_9.png)

So at any given time， this one here is outputting a， this has a1。 and then 0，0，0。

 because that's what I said was in those respective rows， the last column， the least significant bit。

 They're all sitting there at the multiture。 But with the address line。I can say。

 which one of these do I actually want to map to that output？😡，That's the idea。

This is what we're going to work towards。😡，Any questions about this idea？



![](img/618ab8e581dab644fa9efc6669c87f91_11.png)

All right。Al right。

![](img/618ab8e581dab644fa9efc6669c87f91_13.png)

Now that we， like， we have a sense of。What we want to work towards。😡，But I was saying， okay。

 we have this magic way of storing information。 How do we do that。And yeah， that's tricky。

So that's what we're going to learn about， latches and flip flops。



![](img/618ab8e581dab644fa9efc6669c87f91_15.png)

The first thing we're going to look at。Is a set reset latch or an SR latch。

 sometimes written like S dash R， sometimes SR， sometimes you'll see it Rs。It's a reset set， set。

 reset， whatever。 this is the a very basic latch， but it's going to do something we haven't seen before。

 but it's totally valid， totally fine to do。We haven't seen it before。This is the design。😡。

There are other ways we can make this。 This is with no gates。

 but we can do this with other types of gates， they'll behave slightly differently。

 but the general idea is the same。 and this is how you'll you know this is a common way to like represent it。

 Sometimes S will be on top， sometimes reset will be on the bottom and you know these could be flipped。

 but it doesn't matter so much。This is the idea。And take a moment。And realize that。

Like what is the input to that top gate？The input to that top gate is R。And the output of this gate。

😡，Right。By the way， by the way， by the way， aside， critically important。Because like。

 you're gonna have to do this on a test or something。 when you're drawing， first of all。

 bring rulers。 If there's a test， bring a ruler。 Okay。

 because if I can't understand what you're doing， I can't understand what you're doing。

 And I'm not gonna waste my time。But let's pretend I have a ruler right now。

 and we're drawing signal lines。Okay， and let's say we're doing something like that decoder， right。

 where we got like 0，0 and then。whatever， and I've got these signal lines coming down， right？

How am I supposed to know what's connected to what。Okay， this is obviously connected to this wire。

 and this one's obviously to this wire。 But is this connected to this wire and this wire。

I don't know。So we have a very， very， very， very， very simple way to show this。Like that。

Now I know where it's connected。 Sometimes you will even see people do this。

 if you're ever worried about how clear your design is。

 sometimes you'll see people do something like this。Where it's like， oh， just jumping over。

Make your designs clear when you're writing them。 If I see something like the first one。

 I'm going to assume that you don't know what you're doing。And it's going to be wrong。

I need to know that what you've done is very intentional。😡，Otherwise。

 I'm going to assume there was no intention behind it and that you're just writing crap down。

Or drawing crap down。Do you have a question about what I mean here， you've been warned。

And it's on video。All right， back to， back to this。 You'll see here， even in the digital designs。

Like they do that right， like， oh， it's connected here， not here because there's no like dot。

 It doesn't do that little jump thing， but that's fine。 I think it's pretty clear。

So this is a tricky one here because。

![](img/618ab8e581dab644fa9efc6669c87f91_17.png)

There's like a feedback loop on this。By the way， if you've ever had me before。

Like things get interesting when things become like self referential。

 that's where really cool stuff happens。

![](img/618ab8e581dab644fa9efc6669c87f91_19.png)

Anyways。Okay， oh， here we go。 Okay， there are several possible designs for an S R latch。

 The textbook uses similar design to above， but uses two Nand gates instead of。

 Although this Nand design based design would work slightly differently。

 The general idea is the same。 Like I just said， you can。

 you can create this functionality in a similar way。



![](img/618ab8e581dab644fa9efc6669c87f91_21.png)

![](img/618ab8e581dab644fa9efc6669c87f91_22.png)

![](img/618ab8e581dab644fa9efc6669c87f91_23.png)

The SR latch is not specifically this design， but the functionality one gets with a design like this。



![](img/618ab8e581dab644fa9efc6669c87f91_25.png)

The behavior。So in an SR latch， S stands for set。Set the stored bit to one。R stands for Reet。

Clear the store bit out。 Now， you might say， well。Set， why not。

 Why don't you give it like a name like a 1，0， set it to a1， set it to a0。 And you're entirely right。

 But a lot of these designs come like before。Like， we built computers， right。

 So like designs like this are， are like ancient in the world of computing。

 And so a lot of like labels and names for things。Made sense at a time based on the functionality that they had and they just stuck around。

 so there's like a lot of historical reasons for some of this stuff。 don't get too hung up on it。

 okay。Like， this stuff wasn't designed to build a computer。 it was designed with like， oh you know。

 look what we can do and you know， we got other stuff。



![](img/618ab8e581dab644fa9efc6669c87f91_27.png)

Like Q is the value of the bit being stored and not Q is always the inverse。



![](img/618ab8e581dab644fa9efc6669c87f91_29.png)

All right， so based on this。

![](img/618ab8e581dab644fa9efc6669c87f91_31.png)

The way I want it to behave is if I turn that on。I want Q to be set to one。😡，If I wait， no。

 not that one， set， part of me， if I hit set， I want Q to be outputting one。😡，If I hit reset。

 I want Q to be outputting zero。😡，And by this design。Q not is always the opposite of whatever Q is。

 So if this is one， what should Q not be。Very good。In some of these designs。

 you won't even see the Q knot part because it's like implied。



![](img/618ab8e581dab644fa9efc6669c87f91_33.png)

Alright， since the circuit has some feedback， it behavior depends on the current state。All right。

 so let's look at this table。There's a lot of different cases here。You'll notice， though。That like。

 okay， there's four possible。Inputs， right， S R and then the outputs。

 But if there's four possible inputs， shouldn't there be 16 rows in this table for all possible combinations of the four inputs。

Shouldn't there be？But there's not， there's only eight。 who can tell me why。

This isn't a trick question。This is like the inputs， okay， because remember， yeah， you're like， well。

 Q and Q not。Let me take a step back。 Let me make sure it's a little clear。

 Here's how I have this designed。SNR， those are clearly inputs。Right。And Q and Q not are the outputs。

 but they're also the input。 So how am I going to do this。Well， take it easy。

 we're not there anymore。So we're treating Q and Q not。

As inputs and then Q prime and Q not prime are not Q prime is like。What it'll change to。

So if this is the current state of the output。And this is like what happens。

 this is what it'll change to。All right。So why do we not like， okay， so there's four inputs。

 S R Q and not Q。 So why is there only eight rows and not 16， Well。

 it's not possible to have the case where these are both zero。😡，And similarly。

 it's not possible to have the cases where these are both one。

 Why they must be opposites of one another。 these are not independent。

 they are entirely dependent on one another。😡，So yes， there's four inputs。

 but one of those four inputs is really just tied to another one， so it's not really four inputs。

 it is， but they're not independent。😡，All right。So。If S is 0 and r is 0， and this is the state。

Nothing changes。Ifq is 0。Notox Q is 1。And neither of these are set。These are not changed。

 Similarlyly， if  Q is1 and not Q is 0， these are not changed。Then okay。

 if we set this to one and reset is 0。And 01， well， this changes。What's the asterisk。

 do I say what the asterisk is？for emphasis later， there we go， okay， we talk about it below。

If set is 1， r is0。And Q is already one， it's unchanged。If we turn on reset。And it's already， Q is 0。

It remains unchanged。But。If we hit reset and Q is 1， it changes。

I think this might supposed to be a one1。I think that's supposed to be 1，1， right，0，0，1，0，0，1。1。

 I think that's supposed to be the case。 And then when we have the case where we set set and reset to one。

 this functionality。Is not defined for a set reset latch。 So it will behave the way it behaves。

But the abstract idea of a set reset latch。Is not designed for the case of setting and resetting at the same time。

 That has like， undefined behavior。All right， FYI。And then similarly down here， although again。

 I'm pretty sure that was supposed to be a one。 So I think that's a typo。If they're ever both one。

 and no matter what the output is， it'll set Q and Q not to be 0，0， which doesn't make any sense。

Because like， well， how could it ever be， And so it's， it's an unstable， undefined state。

Set and reset the SR latch， really we want to be able to do nothing， set or reset。😡。

Doing both at the same time。Isn't really something we're supposed to do or we want to do？All right。

 in the above table， Q and not Q designate the state before changing SNR。

 Q prime and not Q prime designate the state after changing SNR also note that Q Q not can never be equal。

 That's why we have only eight states， right， We've eliminated the states for when。



![](img/618ab8e581dab644fa9efc6669c87f91_35.png)

![](img/618ab8e581dab644fa9efc6669c87f91_36.png)

嗯。They match。When S and R are both0， the output state of the circuit will not change。

 so if neither of them are set。

![](img/618ab8e581dab644fa9efc6669c87f91_38.png)

I know I shouldn't say set。 if neither S or R are high。



![](img/618ab8e581dab644fa9efc6669c87f91_40.png)

The state of the system remains unchanged。If S is set to high， one of two things happen。

The circuit may be in a stable state。Meaning the outputs do not change。😡。

This will happen when Q is already 1。 So if Q is already1。And I try to set it。 Nothing changes。

 It's already one。 It's like， I'm telling the thing， hey， output 1， it's already outputting one。

 So it's like， okay， it's not gonna change anything。 That's the idea。Alternatively。

 the circuit may be put into an unstable state。But this unstableness is very brief。

 And when I mean brief， when I say brief， I mean like on the order of like nanoseconds。

All of these signals moving does take time physically。

And the transistors take a moment to like activate。But。😡，Very， very small amounts of time。



![](img/618ab8e581dab644fa9efc6669c87f91_42.png)

So these things are unstable， but only for a brief amount of time。



![](img/618ab8e581dab644fa9efc6669c87f91_44.png)

The output of this data is emphasized within the system。 So that's this one here， right。



![](img/618ab8e581dab644fa9efc6669c87f91_46.png)

Okay。Let's think for a moment。Okay。Let's say this is a zero。All right。Maybe let's draw this out。

All right， R。S。what am I doing here。And that's a Q knot。And。Q。😔，Okay， that's the set reset Latch。

 Okay， so if this is one。But that's 0， okay。So the output of this gate is zero， at this instant。

 it's  zero。😡，So let's pretend this is our reality that we hit pause。Okay。I hit this。

 turn this to the one and the moment。I turn it to a1。 I hit pause。 This is what's going to happen。

Okay， if this is0， this must be what one？😡，Right？And reset， look， that's zero， okay。So。Zero。One。

 zero or one is what？0 or 1 is one， and what's not one。0， right， So nor is 0 and a1。We see。

I realized this might be in people's way。Is this helpful， Yes。

 you could have said something next time， say something。So，0，1。0 or1 is1， and what's not1，0。

 because this is or R。So it's an or and we not whatever that is， so this immediately turns to a zero。

And then here， that means this input is a zero and zero or zero。Is 0。And then this turns into a。1。

But that now means that the input to this gate is now different。😡，It was just zero1。

But the input to this gate is now。A one， what's one or one？1， what's not 1，0。

 The output stays the same。 So the input changed。But the output stayed the same because it still。

 that's how that function worked。So do you see how it became unstable for a brief moment where because the output of this change changed this would change this would change it。

 but that stayed the same， so there was a moment where it was unstable。Now， okay， great。

Let's say this is now the state。This is still okay， that's still a0。 That's a1， right， Q's 1。

If I turn this to a1， what happens？1 or one。 that's1， not one is 0。 Oh that doesn't change。

 which means that doesn't change， which means that won't change。 And then， oh， so nothing changed。

 It was already stable。 Nothing changed。Now let's play the game where。Q is OK， let's  Q is 1。

 not Q is 0。Let's reset it。😡，Okay so let's turn this to a one。One or zero is one， not one is zero。

 so that changes。So we're now unstable。2 is 0。 So Q becomes 0。 That becomes 0。 This is still 0。

0 or 0 is 0， not。0ero is one。This turns into a1， which means this input here turns into a one。

 but that's stable now。The input changed， but the output didn't change。

 which means the system is now stable again。And the Q and Q not switched。All right and。

If this is the current state， and then I set S reset to  one again， what happens？😡，嗯。

One or one is one， oh nothing changes， it's stable。So once Q is0， I can spam reset。

 nothing's going to happen， it's stable。Now， I think I spooked somebody outside or theyre like。

 what's going on down there。 Now， we talked about what happens when they're both0。 Well， look。

 when they're both 0。0 or1 is one that gives me out to 0。 Nothing changed here。

 which means nothing changes here。 and 0，0。 That's a 0， not 0 is a 1， so it won't change。

 and it would work the same way the other way， right where except it would be a 0101 down here。

With the one up here， right， So those are also stable states。 It's only those two states。

That are marked with asterisks， that are unstable for that brief moment of time。

Until they become stable again， because like the moment they become like they're。

 they're unstable and then become stable because they shift。From this state to the next。

 very quickly， right？😡，Because as soon as it turns from 01 to 10。

 we're already at that state and it's stable。It just it happens like that。But there is a delay。

And that delay， that delay that exists physically。I is one of the limitations we have with our computation systems。

 with our computers that we build。Clock speeds can only go so fast。

Because of how long it takes for transistors to change states and stuff like this to happen。

Is it clear when I say like？This becomes unstable for the briefest of moments because once it changes to this。

😡，The inputs of the system become that， and it just turns into this next state immediately。😡，Yeah。

 happy， sad。Unhappy。Questions ask now。Now， for fun， let's look at what happens if we set this to。

They're both to one。 Let's say Q is 0 and Q n is one。 We set them both to one。 What happens。1。1。

 all right， so。呃。We're trying to set and reset or reset and set at the same time。 Well， well。

 what's this mean， first of all？In terms of like the spirit of what this is supposed to do。

 set means set Q to high and reset means set Q to low。So when you say， do both at the same time。

That's that doesn't even make sense。 But what would happen physically with this design。1，1， well。

 that's a one， we get a zero and then 0 here and0，1， that's a one that would become a zero。

Which means that becomes a zero。And then 10， that's still a1， and that becomes oh it's still a zero。

And it would work the same way if we flipped it， right Now， if we built this with Nand gates。

Don't quote me， but for some reason， I feel like if we built this with Ngates。

 this like undefined states behavior would be slightly differently。

 I think we would get two ones in the open， but I could be wrong either way。

This is an undefined state for this design。 Try not try to disasse to get what I mean here。

Like it's undefined， you're like， well， how could it really be undefined because I can implement it？

The implementation and the idea are separate。The idea of the SR Latch。

 how we want that functionality to exist。What would it mean to set and reset a bit to  one and 0 at the same time。

 It doesn't。 That's not a thing that doesn't make sense， right。Maybe like oscillate。

 I don't know what's going on， Some weirds going on there。 so that doesn't really make sense。

But all the other functionality we want， we can implement with this。

 except we've got that funny situation where we can physically try to set and reset at the same time。

And this is what its behavior would be。But at the end of the day， the whole point is。

 don't set and reset at the same time。 Don't do that。

Because that's not what you're supposed to do with this thing。Like， yeah。

 I can take a shovel and try to hammer nails with it。 but don't do that。 That doesn't make sense。

 That's not the tool for that。Any questions about this。



![](img/618ab8e581dab644fa9efc6669c87f91_48.png)

Alright， da。Finally， if both S and R are high， the outputs are both 0， This is an invalid state。

 It's not reasonable to set and reset at the same time further。 Yeah。

 and that's the other thing that doesn't make any sense。 How like。

These things must be inverse of one another， Q and Q n。😡，Yet apparently。

 if you try to set and reset at the same time， they both become equal。You can't do that。

 that's not valid。Okay。呃。Like I said， one could do it。But there's no utility in doing that。

 You're just trying to be a jerk at that point。

![](img/618ab8e581dab644fa9efc6669c87f91_50.png)

Okay， activity。 when the circuit turns on for the first time and all inputs are 0。😊。

What will the output of Q and Q not be， Oh， that's a fun one。



![](img/618ab8e581dab644fa9efc6669c87f91_52.png)

When the circuit turns on for the first time and all inputs are 0。What will the outputs be。

We don't have that condition here， right？And what would that mean？First of all。

 let me make sure the question is clear。This is not connected to power。😡，All right。0，0。

And set and reset are not。😡，Going anywhere， right？So how？Will this behave？

Take a moment and think about this。 seriously think about it。 You can figure this out。

 but it is kind of a funny exercise。嗯。If you're working on it good， but consider the fact。

That what I'm drawn， what I've drawn here is like， I've turned the power on。

 and this is the state of the system where I hit pause。 Not even a nanosecond has taken place。

And you can look at this and be like， well 0，0。 if you nor 0，0， you don't get a 0。

How could that be dropped remember。Nothing like the time it takes。

To produce this output has not transpired yet。Okay。But when you hit go， it will。

 what's going to happen。You're looking shifty eye like you're suspicious of something。No， no。

You don't know。Here's another hint。There's a good chance you're thinking of this in an ideal scenario。

 but try to consider the fact that these things would be physically implemented。

And all limitations of our physical reality would exist。



![](img/618ab8e581dab644fa9efc6669c87f91_54.png)

Hope I'm not in anyone's way。Stop doing that。It's for everybody to knowon， not just you。

Let's see what happens。 So here is the set reset latch。 When I hit run。

 consider the fact that this is 0。 this is like this is what this is what I mean is going to happen。

 I'm going to hit run。 What's going to happen。 What's going to be high， What's going to be low。Oh。

 okay。 I guess Q starts low。 Let's try it again。Oh， oh。Q went high。1ha。Maybe， did we just。

See it wrong the first time？嗯。What's going on here？That state。Is unstable。

If everything was happening perfectly synchronized， what would happen， Okay， 0，0 or 0，0， you get 0。

 you no it， you get a1。 So this turns into a1。 and somehow magically， at the exact same instance。

 look the same thing would happen here。That turns into a1。

 meaning that the input here is a 1 and the input here is a1，0，1， that's a1。

 that should but then turn immediately back to a0， immediately back to a0。

 and then immediately turn back to a1 and turn back to a1 and we're just going to go forever except。

The time it takes for this like this gate， all of the transistors。To shift from one state to another。

There is a time that it takes。😡，It's not instantaneous。 And there's a time it takes。

 and it's not instantaneous。 And the time that it takes between this transistor and this transistor。

Are probably not exactly the same。Meaning one of these will change its state before the other。

Thereby making the system immediately stable。What I mean is。We have a 0，0。Okay。

Let's say this bottom latch changes states。Just before the top latch。0ero， zero， that becomes a1，01。

That becomes a zero， it stays as a zero。And we're set。Because one will finish before the other。

These things won't happen at the exact same time。Where did I put my marker top。Does anyone see it？

There it is。I think that's pretty cool。I think it's pretty cool。

So to play around though with the SR latch， look， Q is 0， I can spam， reset。

 nothing changes because it's stable， right？Zero，1。Is a one， you nod it， you get a zero。1，1。Is a one。

 you no it， you get zero either way， this won't change。Okay。You turn this to set。

It changes because it became unstable for the briefest moments until it became stable again。

 Why is it stable， Well， look。The input。When I hit high。The input to here is0。And a 01 is unstable。

 but watch。Oh， I messed up。 Let's okay。Set， okay， okay， there we go。 Okay， here we go。

 This is what I want。A 0。 And when I turned that to a one。

 the input changed immediately to that other stable state。

 So it was only unstable for the time it took。For this to become high。

 and then it became stable again。 And that time it took is really fast。



![](img/618ab8e581dab644fa9efc6669c87f91_56.png)

Pretty cool。And again， I can spam this。 nothing's going to change because it's already stable。

And if I set them both high， well， there we go。For fun。

 let's see what happens that just change these to and Nor N gates。Components， logic， and。run。Okay。

 reset。Some's not quite right。 Maybe I have to invert the inputs。 I can't。

 I can't remember how to do it with Ns。Or maybe， yeah， I need to invert the inputs or something。

Is that that's the trick with it。 All right， Well， there we go。 anyways， either way， S R Latch。

Activity time， draw SR Latch。呃。But I'm not going tominally like this。Do with norgateates。

 but I won't include them here because I want to test you。And yes， this should be that trivial。

And I'm going to stop the recording for now。

![](img/618ab8e581dab644fa9efc6669c87f91_58.png)