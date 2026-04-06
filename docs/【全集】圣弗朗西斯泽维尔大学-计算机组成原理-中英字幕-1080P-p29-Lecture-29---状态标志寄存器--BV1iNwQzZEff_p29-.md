# 【全集】圣弗朗西斯泽维尔大学-计算机组成原理-中英字幕-1080P-p29-Lecture-29---状态标志寄存器--BV1iNwQzZEff_p29-

So。Not dont remember exactly where we were in。 But the whole point we were making here was we have no way to branch。

 We have no way to do like an if。 If some condition do this， otherwise do that， right？ Now I'm like。

 it could be。There are a number of ways we can go about doing this。 When I say branch， really。

 I don't mean like it's like an if then else。Or something like where there's mutually exclusive execution。

 all I really care is that we've got some ability to branch。



![](img/9fddddf62418395b6af8557fe518611e_1.png)

I， for all I know， the branching could be something like this。

 which is effectively a conditioned loop， right， Run this。 and， you know。

 but the whole point I'm making is we have no way to branch。We are recording yes。Okay， and then。



![](img/9fddddf62418395b6af8557fe518611e_3.png)

But like if you think about a jump， because we do have a jump instruction， but it's a jump always。

 So no matter what it's always jumping， which we use in that counting program where we just always incremented by one and output the result。

 great。 But you know， there's some logic there that maybe like the jump can work because。

Like here's the idea of like the program I have for checking less than 10。Lo the contents of F。

 which is who cares some arbitrary number， I just put a question mark here， some number， right。

 Who cares， We would change that if we wanted to check a certain number。

And then we jump to address if it's less than 10， what address do we jump to4，0，1，2，3，4？

If it's not less than 10， carry on。 So we only jump。

 the idea here is like we only jump if the condition is true and the condition here is like less than 10。

 So if we magically somehow know if a number is less than 10， we output 0 because that's D。

 D right here。D is output unsigned。嗯。Some the value at that address， D， E， F， That's D， cool。

And then we halt， but if we jumped， we jumped to 4， 0，1，2，3，4， we output D， which is a1。

 and then halt。There， that's like an exclusive ore thing。 Now， in this particular example。

 I showed you that we effectively branched and then ended。And we stopped。

And we talked about how actually， some people hate this type of programming。 Remember。

 we talked about this。 It's coming back to me now， where like， oh， you have two halts。 Really。

 you shouldn't have two halts。 You should like come back and we ever have one exit。 fineine。

 We could do。 We could do that。 No big deal。

![](img/9fddddf62418395b6af8557fe518611e_5.png)

Unfortunately， we have no way to do a condition。

![](img/9fddddf62418395b6af8557fe518611e_7.png)

Now， which condition do we want to check， Do we want a condition to check if a number is less than 10。

 No， that's rather silly， but we could do things like， okay。

 check if a number is equal to 0 or less than 0。 That's actually not too hard to check if a number is equal to 0。

Then we can check equality pretty easily because。If I want to check if two numbers are equal。

 I can calculate their difference。 and if their difference is 0， they're equal。

If I want to know if a number is less than or greater then， I can say， like， okay。

 take the difference。 I the difference negative。 Is it not negative。

 I can know if it's like less than or greater than or equal to， right。So I now。Now。

 really you could do this with any number。Right， you don't have to do with 0， but 0 is a nice。 It。

0 makes a lot of sense to me because we're pretty happy with 0。 So we'll put our focus around 0。

 so we can put our conditions around there。 And we're actually gonna add a third condition。

 So we're gonna create a condition for if a number is equal， a number is less than 0。😊。



![](img/9fddddf62418395b6af8557fe518611e_9.png)

![](img/9fddddf62418395b6af8557fe518611e_10.png)

And we're out a third condition that'll just check like， okay， did the carry bit go high because。

 you know， we only have 8 B， right， Mean we only count up to 2，55。

So maybe if we do some sort of calculation and we go beyond its range。

 maybe knowing if we go beyond the range might be valuable in some way， so we'll have that as well。



![](img/9fddddf62418395b6af8557fe518611e_12.png)

And then there's this， like technically speaking， really for the system to be like complete。

 All we actually need is。One condition。If it has the ability to branch based on one condition。

 we can do anything。 It's just， we would have to like fix things programmatically。

 but that's a bit of a pain in the butt。 So we're not gonna， we're gonna have a few more。



![](img/9fddddf62418395b6af8557fe518611e_14.png)

Remember how I said， like， you want to check if a number is less than 0。

 where you can keep decreasing。 And if you ever pass 0， suddenly。Programmatically。

 like software can do can make up for the deficiency in like the hardware or the system's ability。

 It's an intrinsic， intrinsic ability。Like。Right， do you remember that， okay， cool？



![](img/9fddddf62418395b6af8557fe518611e_16.png)

Alright。

![](img/9fddddf62418395b6af8557fe518611e_18.png)

And then okay， yes， if you go look at your general depiction of an ALU， you see something like this。

 the two numbers， A B， the result。 but there's all this like side effect crap。 okay， the op code。

 okay， fine， that specifies which operation we're going do do we want to add them。

 Do we want to multiply them， do we want to subtract them。

 do we want to do and whatever that specifies the operator that this AU is going to do but we see this status in status out。

 This is that side effect stuff。 Apparently this produces two outputs， yeah。

 one main output and one side effect。 a status。The status that we're going to deal with is。

Was the result of the operation 0。Was the result of the operation a negative number。

 or was that significant bit high， which were you really using to check if something's negative。

 Did it result in a carry， Those are the statuses。 So we'll know if something like，oo。

 let's remember that we just resulted in a 0， for example， cool。If you remember。嗯。In the labs。

 we built like comparators， right？ And we made use of the comparator thing。

 And I think in an assignment。 I told you you can use a comparator or something， right？

 So there was the comparator。 Now， the comparator wasn't really like a status flight。

 The comparator really wasn't part of the A L U， but you can actually check conditions like otherwise。

 so。😊，The strategy that we're going to use for keeping track of like0 negative carry bit。

 those like cases for our conditions。 The strategy we're going to use to keep track of it is one of many possible strategies。

 One of many that are actually implemented in hardware。 It's a common one。

 It's a relatively simple one to understand。 But there are more sophisticated ways to deal with conditions in your code。

 like what we were doing in the lab， or at least what we were working towards in the lab。

 We never really got there。 But， you know， it was kind of introducing it。



![](img/9fddddf62418395b6af8557fe518611e_20.png)

Allright， and if you go to the digitals， it's not a builtin component。

 but it does provide a circuit for an AU that you can actually import into your design and it's got a fancy little thing that looks like this。

 We've got a B op code， I guess a carry in a Y for the output and three flags。

 These are the statuses here it's not showing it as one output， that's three separate outputs。

 but same idea。 All that really matters is there's some status that comes out of this。

 So the ALU that is within digital actually kind of has the same idea that we're working awards。

 There's no coincidence there。 Now I didn't design it to match digital。

 I designed it to match what's typical in digital design to match what is typical。



![](img/9fddddf62418395b6af8557fe518611e_22.png)

And you know what， for the sake of some fun desktop， where do I put digital？Digital， anyone see it。

 desktop， note， not documents。Desktop， digital examples。 I think it's under processors， AU。

A regular old one。And you can see， I mean， we've looked at this AU before， right。

What do you do Well each of these particular operations always is being calculated， no matter what。

 So the output signal here is always the result of each of these operations and the op code that goes in。

 by the way， these are these like little like tunnels or whatever they call them。 This is a way to。

 as soon as you label one， if they have the same label， they're just magically connected。😊，Yeah。

 but no， we don't。 that'ss that leads to bad design。 So it's appropriate in some cases。

 like here fine， right， But like， I don't know what would been so bad about just like connecting them。

 but whatever。Basically， the op code is a multiplex to select which output we actually care about。

 I know a lot of people in here in labs and whatnot。 And to be clear， this is entirely fine。

 there's nothing wrong with doing this。 arguably， it's an over engineerered solution。

 I saw people kind of like muscle that the inputs based on the op code， the inputs would map。😊。

To these and the outputs were really you only need to map。

 like you can calculate all of them and only care about the one。ItDoes't matter。

 is it clear what I mean？Is it not clear what I mean， do you not know what I mean？

You only really care like this， this is a perfectly fine design。 They're all calculated。

 Each one of these is always the result of whatever these are。

 I just only want to output the specific 1 I care about as specified by the op code。

 I saw people also kind of mapping the inputs to the operators based on the op code entirely over engineered and not thing。

 Nothing wrong with it。 Maybe it's better。 I don't know， but。😊，Maybe it saved electricity， Who knows？

But it requires more hardware and more logic in the hardware。

And you'll notice these are the now this is pretty cheesy if you ask me。

They use a comparator to check if something zero， I think that's pretty lame。

 but there's the three signals coming up for the statuses。😊。



![](img/9fddddf62418395b6af8557fe518611e_24.png)

Cool。

![](img/9fddddf62418395b6af8557fe518611e_26.png)

Status flags。 So checking if a value is 0 is a matter of checking if all the bits are 0， right。

 how do you know if the number is 0？If all the bits are zero， pretty easy。

So this could be done in several ways， to me， I think an makes the most sense， right？

Like think about like an ore。😡，Or is？Is true？Whenever everything。

 like imagine I've got like an A And B， this is obviously only forop， what am I doing。

This is obviously for only two bits， but of course， you know that this or it doesn't matter。

 you can apply or to however many bits we want if any of them are high。😡，Or。Well。0，0，0，1，1，0，1，1。

 Obviously only two bits。 we can make8 bits here。 Im just I'm not drawing that table。

 That'd be 256 rows。 Forge it。But would all of those rows would be one except the one where it's all zeros。

And you look at that and be like， well， that's not what I want。 I want it to be the opposite of that。

 Okay， nor。You just， you know， to me， nor makes the most sense。 I saw people doing with Ns。 Great。

 cool， whatever。 Yeah， it's entirely fine or no， not inputted Ns。😊，That's what they were doing。

 right， So nodding the input and entirely fine， We know from those Booleing operators way back in the beginning semester。

 it's all equivalent。 right， You can mix the match however you want。

 Use whatever makes the most sense for you。 to me， I liked No。 So think of No operator a truth table。

 yeah。😊。

![](img/9fddddf62418395b6af8557fe518611e_28.png)

![](img/9fddddf62418395b6af8557fe518611e_29.png)

Checking if a number is negative is a little tricky because it requires one to know if the integer is signed or not。

 It also requires us to know like how big our numbers are， like how many bits， how wide they are。

So if it's assigned intoteger， you look at the most significant bit。 If it's a one， Well。

 it's negative， right， that's always true。 Now， we got to be careful because people be like， oh。

 so it's a sign bit。 Yes and no， because it would be like a sign。 it wasn't quite a signed bit。

 but it effectively is。If it's an unsigned integer， the value can't be negative。Right。

 so how can our hardware know if it's an unsigned or signed integer， Well， the hardware we have。

 it can't。And you might think， oh， no， no， that just makes it your problem。

 the programmer to know this stuff。In the same way that like here's an encoding of zeros and ones。

What does it mean？😡，I don't know， you tell me。I have to know， what is that information。

 Am I decoding that as an integer as a character。 Is it a signed integer， I don't know。

 That's up to the programmer。 That's not the hardware's fault。 It's up to the programmer。

That's not a deficiency of the system。 it's just it is what it is。嗯。So yeah， it's the responsibility。

 the programmer to know if the data is signed as a system it doesn't know。 Yeah， there we go。 Okay。

 So all that we could do is check that like most significant bit。If it's a one。

And we know that we have a s integer。 Well， then it's negative。But really。

 you'll often see like even in that digital ALU。They call it like negative。

And all they're doing here by the way， if you look closely， it's taking the output。

You did this in the labs effectively， right， It's taking the output， but it's branching it off here。

 And it's got this like splitter。 And this is a weird thing you haven't seen。 But basically。

 we're only taking that 15th B。 By the way， this is clearly a 16 B A L U， right，0 or 15。

 It's looking at 15th B。 If it's high。 It's saying it's negative。 Now， I don't like that。😊。

I think that's bad because that assumes that it's a sine integer。 It might not be。 So with this。

 all I could ever say is like。This significant bit is the most significant bit a1 or a 0。

Then me as a programmer， has to go like， okay， that does mean， okay， it's a sign， okay， yeah。

You had a question or comment。 No， cool。 That's just me being overly picky。

 Perhaps I think most people would be like， yeah， it's the negative thing。 But， you know。

 it kind of actually depends， but fine。😊。

![](img/9fddddf62418395b6af8557fe518611e_31.png)

I think it's important， though， because we're learning about this stuff。So yeah。

 then the programmer knowing the context in which using the system can determine if it's negative or not。

 Finally， knowing it if an operation resulted in an overflow， A carry。

 whatever we want to call it is a matter of checking the carry signal from the adder。 right？

 So we have an adder， if we look at our A L U， we had that carry out。😊。

We could look at just like the， the gate configuration of our A of an adder。 right。

 We remember a full adder configuration of gates and whatnot， And we did have that carry out。

 but we generalized it。 We， we abstracted it to that little box in our system， right。

 because it's a little nicer to look at。😊，And it has it little carry out。

 How do we know if the operation we did caused a carry， Look at the carry bit。If it's high。

 it caused a carry。Now， I mentioned this last time。 I remember， I mentioned this last time。

 the way that we're going to do this is going to be based on。



![](img/9fddddf62418395b6af8557fe518611e_33.png)

Really like this design here。😡。

![](img/9fddddf62418395b6af8557fe518611e_35.png)

We're not going to check if a number is zero， we are。

But like the spirit of what we're going to do is， I'm not going to be like。

 is the number in the A register 0， I the number in the A register。诶。Negative。We could do that。😡。

But if I were to say， is the number in the A register？Did it cause an overflow？

That's not really a fair question。 If I look at the bit pattern 0，1，0，1，0，1，0，1。

 and I ask that it caused an overflow。 You have no idea an overflow would have had to have been caused by an operation。

In fact， we could move all of that like status information， oh， zero negative， Carrie。

 we could move all the logic of that to the ALU， but the question becomes。

Is did the result of the last operation。Cause a carry cause a negative number。 Ca a 0。

 Did it produce these things， So I'm not going to look at the a number in the A register and make a decision about it。

 I'm going to look at the result of the A L U。

![](img/9fddddf62418395b6af8557fe518611e_37.png)

As it's being output it and remember， hey， did it cause these things， Cool。

 That's the idea we're going for。

![](img/9fddddf62418395b6af8557fe518611e_39.png)

So。Yeah， okay， checking or checking that high signal there。 So how could we check， Well。

 here's an easy one for checking。

![](img/9fddddf62418395b6af8557fe518611e_41.png)

Zero， you take all the bits。I don't know。 I always kind of found find it annoying that this isn't nice and evenly separated with you。

 I wish it was consistent because it makes for some obnoxious designs you'll see in a moment。

 but I've got an eight bit number。 It's coming in。If we oral and not the result and it's a one。

 they were all zeros。Remember， and also if we nodded the inputs and then did an end。

That would also be yeah。And then finally， that high， significant bit， if it's high， well， high。

 So I'm going to call these things flags。 Okay， I've got the Z flags， Z for what，0。😊，S， for what？No。

 S for what？I just ranted about this significant， the significant bit。

 which conveniently is also signed， right， So I know I'm just being a jerk。😊。



![](img/9fddddf62418395b6af8557fe518611e_43.png)

And how do we check that carry one， Well， that one's just kind of silly。

 Imagine it's attached to the adder。 I know whatever。Imagine it's connected to the adder。

 well it would just be hooked up to the adder's carry bit， right？So there we go。

 I like how you're all like yeah， yeah it's pretty silly， so that's how we can check this stuff。

 And now I know we did this in the labs， but we're remindbinding ourselves of this。😊。



![](img/9fddddf62418395b6af8557fe518611e_45.png)

No。We've got a bit of a。Okay。Imagine I've got an adder， okay？😡，And。This adder。

 that's got an A and a B， these are coming from the A and B registers， right？😡。

And it's got the ability to do subtraction fine， whatever。 So here's what I would do。 Now。

 realistically， we know that in our ALU design or sorry in our in our ESAP， in our system design。

 the output here， this output went back to the bus。 I'm not drawing that here。 Okay。

 this goes back to the bus， whatever。 But I'm also going to like there's a branch here。

 This goes back to the bus。😡，But I'm also gonna observe that output and do， okay， Was it 0。

 Was it high， And also， was the carry high， That's the idea。 Note。

 it's not so much that I want the output to go from here to here。 No。

 I want the output to go back to the bus， but I'm observing the output。 That's what this is。 This is。

 this is my observation of the output， okay。😊，And this is what I mean about like it's kind of annoying that this isn't evenly。

See what I mean， it causes that annoying little jog。Cool， now。



![](img/9fddddf62418395b6af8557fe518611e_47.png)

What do I say here？the output A would typically be sent back to the bus， but the output， OK。



![](img/9fddddf62418395b6af8557fe518611e_49.png)

So what we want to do。Is like the goal is to know。Is the result？Of the last arithmetic operation。

 whether it was addition or subtraction， is the result of that operation。

 Did it cause any of the status signals to change。But。😡。

Think about a particular like we've got a bit of a design。Conundrum。With our system。

Let me check here， I want to see do I have。

![](img/9fddddf62418395b6af8557fe518611e_51.png)

This as an example。Desktop， I think this might be better shown with a clear example。Conditions。

 control logic with flags， control。Addtter flags， register flags， is this one？



![](img/9fddddf62418395b6af8557fe518611e_53.png)

No。This one。No， no， don't look at this， don't look at this。😡，Control logic with flat。 No。

 don't look at this either。 No， okay， I clearly don't have it。 Allright， That's fine。So。呃。Here can I。

Delie there。There， okay， run perfect。So right now I'm adding0 and zero， and of course。

 the Z flag is high， we see that， right？

![](img/9fddddf62418395b6af8557fe518611e_55.png)

Yeah。If I do like one and one， well， okay， none of that is there， right， But if I do subtraction。

 I should get a0。 Now， you might notice， oh， wait a minute。 the carry flag went high， yeah。Because。

That。This is tangent to the point I want to make， but I want to make sure you're not left going like what that makes no sense。

 no it makes perfect sense。It makes perfect sense as a consequence of。嗯。

Of two's complement and arithmetic and how we kind of like。Cheese the bit。

With are the like the the width of each like word of each， each bit pattern to work。

 What is the bit pattern for one。What is the bit pattern for one， but we're doing negative one。

 which means we actually do twos complement before it goes into the adder。

 What is the bit pattern for negative one。Right？So this is。One and negative one， but it is also。

1 and 2，55。If you add these two numbers together， what do you get， you get oh， zero， carry the one，0。

 carry the one 0，0，0，0，0，0，1。That is。Zero， if you ignore this， and that is zero if you ignore this。

 right？But the carry bit is there。😡，So don't。This is。You might say， oh， oh， no。

 that's just how it is what it is。This isn't a hardware issue， that's just how Tu's complement works。

😡，Right。う。All right。So it's one of those things we got， you know， keep keep in the back of our minds。

Alright， so there we go，0。 If we do want it negative， okay， cool， there we go。 Okay， now we did 1-3。

We see that is high， right， cool。And let's just do some really。It's not the subtraction。No。

Why is that Oh， because the significant， right， I was like， why is it saying it's negative， it's not？



![](img/9fddddf62418395b6af8557fe518611e_57.png)

It's just letting me know that the most significant bit is， in fact， high。Anyways。So cool。 Alright。

 there we go。 These are all going。 But so here's the bit of a problem we have。 So let's say。

 for example， I have one。😊，This is clock。 not hook to Oh no， it's not because it's not needed。One。

 and we do subtraction。 And we look at this and we go， like， perfect。😊，1 minus1。Does result in zero。

 and that's exactly what we see there， perfect。😡，But。Think about。

Our addition and subtraction instructions。Okay。The first part of that instruction is fetch。 fine。

 Let's say， let's say， okay， this is subtraction。 We do our fetch。Then we output。From oh here。

 we output。From the AU， and where does it go？You should know this。Where do we put the output。

 Think of the instruction， the microcode steps for， for subtraction。 We output from the adder。

 Where do we put the output from the adder。In the A register。Meaning this。Would immediately change？

To this。Now。The last instruction that we just did。Was the last instruction moved the contents of。

The adder to or like move the contents from the adder to the a register。

 not really that was a microcode instruction。 That was a microcode step of the bigger instruction of subtraction。

So the result of the last subtraction I cared about the one I said。

 save this result into the A register。😡，The result of that was a zero。Did produce a zero。

But when that instruction， the full instruction finishes。As far as this hardware is concerned。

It wasn't， do you see the problem？If it's not clear， ask now。

It's caused because the ALU is always outputting the result of the A and B register。

If I say subtract， I want to know what the value from that adder is now。😡。

Not after I change what's in the A register。😡，I change what's in the A register， this changes。

 the status signals are going to change。😡，But I wanted to know what the status signals were when I said do the addition or do the subtraction。

 is it clear？😡，So。It's at this moment， do subtraction， oh， I just want to get this value。

I want to know what was the status right now？But the full instruction would modify a to become zero。

And this changes。😡，Crap。Now， what do we do， what have we always done when there's data that we want to keep track of？

😡。

![](img/9fddddf62418395b6af8557fe518611e_59.png)

![](img/9fddddf62418395b6af8557fe518611e_60.png)

You use a register。So we will use a register to latch in the status signals。😡。

When we care about them。So we'll just have a register where we enable it。😡。

When we need to enable it and we disable it at every other time。Yeah。Yeah， registers。

 what what a tool， right。

![](img/9fddddf62418395b6af8557fe518611e_62.png)

Yeah， so the goal is to know if the last arithmetic operation performed caused any of the status signals to change。

 However， the adder is always outputting the value based on the contents of A And B。 This is true。

 Even when addition subtraction is not intentionally being performed。

 So like I could just be putting data into A And B。 And those status signals are going change。

 but I only care about them at a specific moment， right。

 I could be putting data into A And B for whatever reason I want。 and those。



![](img/9fddddf62418395b6af8557fe518611e_64.png)

These signals will change。😡，But I only care about what the signals are at a very specific moment。😡。



![](img/9fddddf62418395b6af8557fe518611e_66.png)

So consider the steps the system performs when calculating 5 minus-5， load 5。 oh。

 I've got an issue there， an extra back tick。

![](img/9fddddf62418395b6af8557fe518611e_68.png)

Load 5 and A 5 and a B said subtraction signal。 At this instant， the status signal is 0。

 The overflow will also be high。 That's just two complement。 put the value from the A U into A。

 At this instance， the status flag for 0。Will be high。 This is because the adder always will。哦。

I have this backwards will not be high。 This is because the adder always calculates the sum difference of the values。

 Therefore， since the A is output negative 5， the zero flag will be low。

 but the significant sine flag will be high。 So obviously， we've got a problem。



![](img/9fddddf62418395b6af8557fe518611e_70.png)

![](img/9fddddf62418395b6af8557fe518611e_71.png)

The second calculation was an unintentional and a consequence of the design of the system。 Okay。

 I've just got some typos in here。 I got a fix。

![](img/9fddddf62418395b6af8557fe518611e_73.png)

So here is me showing5 minus5， that's what we want。



![](img/9fddddf62418395b6af8557fe518611e_75.png)

But。The next instant， it would go to this because the 0 would go into here from a。



![](img/9fddddf62418395b6af8557fe518611e_77.png)

Yeah， yeah。

![](img/9fddddf62418395b6af8557fe518611e_79.png)

So the status signals are always changing， but these signals are to be known at very specific times。

 The result of the last operation， the last operation we actually really cared about。

 if I wanted to do 5 minus-5， that's what I cared about。 I didn't care about 5-5。

 and oh also there was this like inconsequence or this resulting0-5。

 right that was not what I cared about。 That was just a consequence of the fact that a is an accumulator。

 It's always storing some some value。In other words。

 there needs to be a way to preserve the status flag value at when the specific operation is done a register。

 we'll call this the flag register。

![](img/9fddddf62418395b6af8557fe518611e_81.png)

Raise your hand if you've come to my office and you've seen my breadboard computer behind me， right。

 That is what my design there has been missing。 I've been meaning to build it for like the past five years。

 I just haven't like， it's been in that state for a long time。 And I'm like， yeah。

 every day I walk it。 I'm like， one day。 I'll add a little register。

 It really wouldn't take very long。 I'm just lazy。 So。😊，Yeah， that's what it's missing。

And because we don't have a way to like check a condition， we can't do a branch。

 And so my system is not complete。

![](img/9fddddf62418395b6af8557fe518611e_83.png)

The key is to carefully control when the register's inputs。

 the status flag signals are actually stored， only enable the flag register to store the signal when performing the actual addition and subtraction we care about。

So here， if this was my steps， I would be like， at this instant， okay， set the subtraction。 Okay。

 so I would set the subtraction signal。

![](img/9fddddf62418395b6af8557fe518611e_85.png)

I would output from the ALU， I would input to the A register， and I would enable the flag register。

That's what I would do then。Everything else is disabled。 It's latched， It's saved。 It we're good。



![](img/9fddddf62418395b6af8557fe518611e_87.png)

Below is an example of an adder with the logic of the status flag， hold on。



![](img/9fddddf62418395b6af8557fe518611e_89.png)

In other， in all other cases， the value being output by the adder component doesn't matter。 Yeah。

 so when I'm not， when the flags register is not enabled， those signals， the values， the。

Like whether or not the value coming out of the adders is 0 or the s bit is high or carry is high。

 It doesn't matter if the flag register is not enabled。



![](img/9fddddf62418395b6af8557fe518611e_91.png)

So with this， all condition checks are based on the last arithmetic operation performed。

 all status checks， whatever， the zero， significant sign， carry conditions。

Below is an example of that design， the one that I quickly。



![](img/9fddddf62418395b6af8557fe518611e_93.png)

Let's go back。Modified there。 That's what it's supposed to look like。 So now， really。

 what I would want， if I wanted to do。1 minus-1， right？I would enable the flag register， clock pulse。

Then this could change。All at once。But we can see that like， okay。

 the result of the ALU of the 0 minus1。It's not zero。But the thing I actually cared about。

It was zero。Yeah， and the fact that this is high doesn't matter because this flag register is not enabled。

 You'll notice that like how many bits is this flag register 3， right， the least significant。

 I guess based on my design is0 s。significant， zero， significant carry。Why is it that order。

 Because I drew it that way， It could have been another order。 It doesn't matter。

 That's not really what's important。But yeah， each of those bits has a different meaning， though。

We're storing them in the same register。😡，If you really want it， if you're like， no。

 I don't like this， I don't like that， we're kind of combining this into like3 Bs and they all actually have separate meaning。

 like they're grouped。 They're logically similar。 They're all like these condition。

 these status things。 If you really wanted， you could do 3，1 B registers to be like each register。

 This is the this is the Z flag， register fine whatever， if you really wanted， you could do that。

 But you know， I just think it kind of makes sense to group it together。



![](img/9fddddf62418395b6af8557fe518611e_95.png)

![](img/9fddddf62418395b6af8557fe518611e_96.png)

![](img/9fddddf62418395b6af8557fe518611e_97.png)

Any questions about that。 So the whole point of this is we have a register to latch those status values when we actually care about them。



![](img/9fddddf62418395b6af8557fe518611e_99.png)

讲。Questions， thoughts， concerns， comments。

![](img/9fddddf62418395b6af8557fe518611e_101.png)

All right， thank you very much。