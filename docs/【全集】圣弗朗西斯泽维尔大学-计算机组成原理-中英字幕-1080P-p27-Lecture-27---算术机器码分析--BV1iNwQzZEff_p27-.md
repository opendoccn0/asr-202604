# 【全集】圣弗朗西斯泽维尔大学-计算机组成原理-中英字幕-1080P-p27-Lecture-27---算术机器码分析--BV1iNwQzZEff_p27-

All right。This is about where we left off， right？We were having a look at。The program。For。

Adding 31 and 32 and then doing 31 minus 32， right， that's what we were doing。And this is a program。

Well， it's。It's a program in its entirety， and we remember that this chunk of it。Was instructions？

And this right here was data， right that was the 31 and 32。

Because those are the numbers we want to add， if I wanted to change the numbers。

 I could just go in and modify what's in here。All right so。And remember， like this is hex。

 but really the hex is like like it's binary， right， like instead of writing 1 E。

 I could have done 0，0，0，1，1，1，1，0 right I could have wrote in binary。

 but I've got it in Hex here because it's a little easier。

 And the nice thing I like about hex is because it's four bits in four bits。

 like one of the this is like the instruction that's the or that's the operator。

 that's the operator opera。 So it's a little nice。And of course。

 we look at this and we know exactly what it means， right。

 we know this is a obviously load A from Ram， load D from RamM， a， save output， but unsigned。Load。

 load， subtract， save output， but signed。 Of course， it's obvious， right。

 You look at those letters and you， you know exactly what the instructions mean， right， obviously。

This， by the way， if I didn't make it clear earlier， this is what we call like machine code。

 all right？😡，We input zeros and ones and it tells the computer to do something。

 there's instructions there。😡，Like。This is where like the rubber meets the road。

 This is where like like the machine code is where like the binary patterns。That we can just。

Put in a file。Get onto the hardware。And what actually runs on the hardware。

I fear that the lookup table creates too much of a level of abstraction。

That you might miss the point that。Remember， the lookup table is simply a stand in。

For like a programmable logic array， we could make the hardware with gates and transistors。

To do like 00，01 means go and do this like you were kind of doing in the lab yesterday， right。

 you were making the hardware for well， when that like when those two first bits were this and the next bits were this。

 it means add。😡，And when they change， it means a different operation。

 it means like a different instruction， so we can make the like we could do it a little bit more like physically。

 but we're kind of cheating a little bit， not cheating， but you know what I mean。

 we're jumping on a fairly abstract thing， the lookup table。

 which just is a map from inputs to outputs。😡，But it's still all running on the hardware。

So they guy was saying， this is where the rubber really meets the road with the machine code。

 this is called machine code。Sure it's in hex， but it's 01，01，1，101。

 which really mean low voltages and high voltages that run through the circuitry to actually do the computation that we want。

We were able to do this before， but we had to manually manipulate the control signals。

 now the system can do it itself。What else did I want to say about this？

 And remember last time as well。We use these two memory addresses to。

To store the result of the sum and the result of the difference。And。

I wanted to make sure it was clear that like， well， how come I didn't put them in。

 how come I didn't write them because the the。The hardware will go and save to those RAma addresses at runtime。

And think for a moment like here I'm saying。嗯。Load， like look at the line2 load。Into register A。

 the contents of the address E or 14， right this line right here。It is really。

 I really wish I could like renumber these lines from like 0 to 15。

 I think that would be a little nicer but whatever， it is what it is。Think for a moment like， okay。

This is programming。 When we write programs to solve problems with something like machine code。

 we go about it the same way we write any code in any other language。 The difference here is like。

 well， what can I do with that language。In Python， I could say print 31 plus 32， and it just does it。

Look but there's a lot more steps involved in the actual machine code。

 Now before the Python code actually runs on your computer， it gets like there's a lot of steps。

 but traditionally like it gets compiled into into machine code effectively that runs on the computer。

 So there's a translation method to go from your high-level language down to machine code that can actually run on your computer。

 All of you are using like an X 86 architecture， right so there's an instruction set for the architecture that you all are using。

 It was created decades ago and it's rather popular。 X 86。嗯。This is not X86。 It's far simpler。

 but it's getting to be just as powerful， technically speaking。So when you write like C code。

 raise your hand if you've ever written C before。 it's fine if you haven't。

 you don't have to feel bad。But if you write C， you compile that code and it turns into the zeros and ones write on your computer。

 it will turn into effectively this。Okay。All right， you write your code， you compile it to。Here。

 let's see。

![](img/bca924cf52aaa2406451f1f29df6862a_1.png)

I don't want the assembly。 I don't want the actual。I don't know， like。

I can't quite find what I'm looking for， but the point is at the end of the day。



![](img/bca924cf52aaa2406451f1f29df6862a_3.png)

It would look like something， it would turn into something that looks like this。😡，Okay， your code。

Now。Obviously， when you're writing in C， if I were to say like in day。Equals5。No， let's say 31。

Think about like what that mean， Like， what does that。

Now that we have some context about the hardware and what's running on the hardware。

 which we're going to talk a lot more about this， don't get me wrong。

 but I want to take a moment to make sure we have a sense of like， well， what's going on there？😡。

All right， fine。A 31， that's like putting 31 into here， but not quite because a is a label。

 and somehow we need to keep track of the label A。😡，References a。

 A is where the value that I care about 31 is stored。So it's almost like kind of like， oh。

 that would be like， okay， well， a， well， really， that's okay， that's the the number 31。

 This really here。 That's like address E， right， Okay， so any time I want to access it。

 I need to know it's E。 So it has to do a little bit more work。 And also like it's typed。

Which is interesting because this isn't。 And the type is more like， okay。

 when it comes to like displaying， when it comes to decoding the bit pattern that represents this right。

 because what's 31，0，0，0，1，1，1，1，0。1，1，1。One， there。Right？So that's。RightBut oh， it's an integer。 oh。

 so's okay， that means 31。 But if it was a character， that would mean something different。

So is this is。This really isn't。Something we are managing here， the type that's more on us。 Now。

 our system can only really display integers anyway。 So who cares， but。Yeah。All right。

So to go from something as simple as this to something like that， there's a lot of steps involved。う。

All right， okay， since each line。Corresponds to a RA address。 each line should be filled。 However。

 before runtime， the contents of address， B， C and D are not used， although C And D are list， okay。

See right here？These are not used， right， But because they each line in this file。Goes into into Ram。

 We should put something in there。 I'm pretty sure with digital actually， if we left these blanks。

 it would have put zeros in there， but you know put the zeros in there。So these lines are not used。

 at least they're not used。Until runtime， maybe they're used that runtime。

 which we know they are C and D are written to by the program。And also， because a halt exists。

 the address in address A right here， right here。These things could never actually be run。

 the program would stop。The program counter wouldn't move anymore。 We can't。

Fetch the next instruction， right， So it really doesn't actually matter what we put in there。 But。

 you know， if it's not supposed to be anything， put in nothing，0， no up， whatever。Therefore。

 the contents of Rammat don't matter， but you know， zero， whatever。

 So any questions about that that was mostly reviewed from two days ago。Yes。お啊。

Its specific to the system。Yes， it's not， it's more than that， It's specific to the system。

So all of what we've done so far is like a part of the system。

Remember how we invented what the instructions mean。

 so it's dependent on what the instructions are and the instructions are dependent on the system。

 So I guess there's a little bit if we really wanted to get into the nuance there， but yes。

 you couldn't take this and tell it to run on your computer。

 your computer would be like what the hell's that。Like it wouldn't know。Now mind you。

 you can take assembly for or assembly， part of me machine code for X86 and run it on your processor。

 your processor is more than happy to do it， that's all it ever does。Is run machine code for its。

Hardware and instruction set。Does that answer your question， Yeah so this is very specific for ourse。

 We could change our hardware slightly and require us to maybe update this。

I'm thinking for the assignment， I'm going to actually have you go and change your instruction set a little bit。

 so you take what we have and you modify it， which might sound like a lot。

 but it shouldn't be because you just take the code I gave you modify it to modify the instructions。

 run it， load it into your lookup table， and then you're all set。All right， okay， yeah， now。

Let's do a little bit of analysis of this code I'm not looking。

 we're not doing a computational complexity analysis right。

 like what's the computational complexity of this， well knowing what the program is。

 it's constant time it just runs and does some calculation。

 Nothing here depends on like an input size。So。Let's think of how much like what are the resources this program uses？

😡，Clock cycles。Like time effectively。And space， Ram。

 So how much time does this program take and how much space does this program take up。

 how many clock cycles？How much Ram？Well， how many clock cycles does the program take？There are。

 in fact， a total of 11 instructions，1，2，3，4，5，6，7，8，9，1011。 Okay。

 how many clock cycles does each instruction take， no matter what。2。4。Because it includes fetch。

Right， yeah， so4。So that means it takes a total of what is that？Okay。Interesting。

 it takes a total of， that's very strange。 But it is down there， too。What did I do？



![](img/bca924cf52aaa2406451f1f29df6862a_5.png)

By the way， if you ever are curious and you want to see the。



![](img/bca924cf52aaa2406451f1f29df6862a_7.png)

The markdown for that。You can just load it up。Like this。Ah， I've just got an extra back tick。

For some reason。

![](img/bca924cf52aaa2406451f1f29df6862a_9.png)

Not it's easy to fix later。Anyways。

![](img/bca924cf52aaa2406451f1f29df6862a_11.png)

So it takes a total of if there's 11 instructions， each one takes four clock cycles。

 it's 44 clock cycles。Now。Technically， it's 43 because the system halt actually will not actually take four clock cycles。

Because on the third clock cycle， it deactivates the clock。

 and it could never actually run that fourth。Microcode step of a halt。

 So if we really wanted to like。Get more specific 43 clock cycles technically， really。

 if you said 44 on a test type thing， I'd be like yeah， fine， whatever。😡。

But if you want to get fancy， Yeah， it's 43。 Is it clear why it's 43。

 Ht deactivates the system as soon as that third microcode runs， which is。

Turn the halt like stop the clock。So it can't actually do that fourth one。Because if that clocks off。

 the microcode counter won't be running。Meaning nothing is running。

A haltt only requires three clock cycles， not a full fort， which is interesting。Now。

 can the program be adjusted to take fewer clock cycles？We want to save time。Well。You remember。

 we talked about this last time。Remember how like， okay， if I A and B。

The first instruction is load 31 into here。 The next instruction is to load 32 into here。

 and then I add the result， and then I overwrite A to B 63， right。That's what happens。One， two。

 three。First， three instructions do those three things。But once we get down to line eight。

Like if I want to now the subtraction 31 minus-32， I need to put 31 back into A， Just remember。

 A is an accumulator， it overwrites its stuff。And then the next instruction， I reload 32 into B。

That was entirely unnecessary。😡，Now。Its you might say like， yeah， obviously， okay， we can， you know。

 we， we can get rid of that one instruction。 We really don't need 3 F。

 We don't need to reload 32 into B， right。对。I want to make sure this is clear。😡，When we are。Okay。

 okay， great。 Okay， we save that。 Like， did we really save a lot。 That's  fourclock cycles。 Okay。

 how much？ Well， that was 9。1% of the total amount of work that the system did。

 It's almost a 10% speed up。 That's pretty good。😊，But of course， what is the trade off？Right。

 it cost me something。 maybe it didn't in your eyes， but。

There's always something nice about having very intentional code。😡，Right where。What do I want to。

 like if I just showed you， if I ignored the first part of the program and I didn't have the load 32 in there you might be like。

 oh， what's in B， I don't know， like it requires someone to know more where if I very explicitly okay load that。

😡，It's very clear the instructions become a little bit more self explanatory。

 which is always really nice。However。That， that comes at a cost of， like。Almost 10% of the run time。

There's a trade off。Make make the machine code more self descriptive。😡，Or save time。Now。

I've talked a lot if you've had me in 161 or 162。I always try to make a point to talk about these trade offs。

😡，And what do I say， what is computer code for for humans， it's not for computers， it's for humans。😡。

But when I say that， I'm usually talking about。Let me finish。Raise your hand if you remember， okay。

 who's having me for 161 or 162。 Do you remember me saying like like。Program like code。

 computer code。😡，It's for humans， not computers。😡，But I also always finish this by saying what I always say machine code is for machines。

And that's machine code。So。At this point， the machine code and what we're coding in is the same thing。

😡，Is my point clear， like， oh， the trade off， the speed up but we want our code to be self descriptive。

 but clock cycles， how do we optimize this？There's a trade off， but in this particular case。

This is the machine code。 We want to save time。 We want to save resources。 We are。

 we get the luxury in high level languages to write verbose code that's very selfdescriptive because we have things like compilers that turn it into optimize machine code。

😊，So machine code tends to get very ugly for the sake of speed， first of all。

You probably already think it's kind of ugly， ugly in the sense that。What does this mean， crap。

 give me the look up， give me the reference sheet so I can know what each letter means， right。

So it's already hairy， but it gets even hairier because we try to do things like squeeze out everything we can out of our hardware。

The high level languages don't care about that because the compiler does that translation to the low level language here。

 we don't have that luxury。Reloading the data 32 into。嗯。And to B， we could cut that and save 9。

1% of the runtime， kind of a big deal。Any questions about that？Or was that like painfully obvious？

All right， it's neither。嗯。We already talked about this a little bit。

 What else could we do to actually reduce the total number of clock cycles。

 We talked about this before。But don't think program wise。

Don't limit yourself to think of the program， what could we do？Well， because we talked about it。

 and it might not be obvious because we talked about it is we could。

 because we know several of these instructions。Don't really need。That。

They don't really need that third， that fourth microcode。So maybe we can modify the system to。

To like reset。Yeah， like， let me show you what I mean。



![](img/bca924cf52aaa2406451f1f29df6862a_13.png)

I'll just show you。Right here。This is the microcode counter。

The microcode counter has a clear input signal。Actually， I'm curious。

 Does the Does the clear work on a clock pulse or。I's say。Use as measure L。Help。Clear。

Synchronously resets the counter If one is set to one。

 I'm guessing that means synchronized to the clock。 Okay， perfect， so。

I have the ability here if this microcode counter goes 0，1，2，3，0，1，2，3，0，1，2，3。

 maybe there's a way I can say like， okay， if I'm doing load direct。

 which only requires three clock cycles， maybe I can also reset the microcode counter。

To like save a clock cycle。RightSo maybe the microcode， that would require another control signal。

 though。Like how could I possibly reset that？Well， I can have it sew my microcode for load。Direct。

 maybe I can configure it in such a way。 Maybe this won't work。 I don't know。

 It dependss on the synchronization of the system。But maybe what I can do is I can say load direct is output'll put from the instruction register input into the A register。

And restart the clock， restart this。So we don't waste that clock cycle。

Let me try to make it clear because I'm seeing a lot of blank faces。We've got fetchch。One。

 so this is clock cycle 0，0，0 microcode counter。 really， I mean， right fetch。2， and then 1，0。

 we have。Right？That's what we're doing。And then 11 is nothing， there's nothing。

 So if I ever call this instruction， which is just one example of an instruction that only takes three steps。

We do something， we do something， we do something wasted clock cycle。Is it possible to say like， oh。

 and reset？Basically， so it doesn't go to 11， but goes back to 00。😡。

Thereby skipping this wasted clock cycle。Maybe we could do something like that， maybe。

 but it would all depend on when the reset would really do this。that neat， yeah。

So that might be another way by changing the configuration of the system。

 not so much the instructions， but we can maybe squeeze out a clock cycle in the hardware。

By the design of the hardware， not with the program。😡，It那你。

How like a change in that we can maybe even squeeze out a little bit more。

 we're not just optimizing our code。 We're optimizing the hardware that the code runs on。

Which we never were able to do in like 1，61，1，62 or 2，5，5。 You never， you can't change your hardware。

 but we can because we're inventing the hardware， which is pretty cool。😊。

Any questions about that idea？I don't know if it'll work。Maybe it won't。Maybe if I do a reset here。

 it messes up this instruction microcode， or maybe the reset would actually just be like on the next clock cycle there by skipping this one going back to 0。

 I don't know。 We'll find out later。Any questions， thoughts， concerns， comments， anything， happy。

 sad。Okay。

![](img/bca924cf52aaa2406451f1f29df6862a_15.png)

All right， so that's the clock cycles now。This takes up。15 memory addresses in total。11 instructions。

Two addresses with data。😡，And more addresses are used at runtime， two more。

 so we have 11 instructions， two， and then two。We can reduce this down to 12。😡，Remember。

 verbose code may be easy to understand。😡，But。Maybe we really want to save Ram。

 Now in this particular case did we need to save Ram。

 not really because we had enough Ram to do our job， but you know。

 if we've got bigger programs and we really do need to use all 16 memory addresses and our program needs 17。

Is there a way we can optimize it such that it can fit into 16？😡，Right。

So what can we do to reduce this well， first and foremost。

 we already talked about we really didn't need that second load 32 into B。

 if we get rid of that instruction， not only do we save a clock cycle， but we save a memory address。

'm sorryrry， four oclock cycles and a memory address， so that's good。

 so we can already save something there， great。Now。Also， because of how I designed this。

 I saved 31 into C。Sorry， I saved the result of the addition into C。

 and I rea the result of the subtraction into D。But you know。

 I saved it didn into C and then outputted C。And then I effectively like。

The next thing I wanted the system to do was output the result of this subtraction。😡。

So I didn't really need to keep storing the number 30， the result of the addition。Okay。

I could have put 31。Into。I could have put 31 into address D。Outputted address D。

 and then put the keep saying 31。😡，I could put the result of the addition into address D。😡，Output it。

 and then put the result of the subtraction into address D， outputput it。

 I could have overrote the 31 because I didn't need to actually keep it。

So I could have saved a memory address there。😡，But even more than that。If I really wanted to。

 I could have overwte the values into F。Because。I only needed to have F once to load it into here。

Right？I needed to put 32 into B， and then it was fine， I didn't need to do anything with it。

So I had 32 here。😡，Put it into B。 Once I get that， I don't need this address anymore。

 This is just wasted space at this stage， so I can actually go and overwrite which was ever in here。

😡，So I could actually have saved the result of the addition into address F。😡。

And the result of the subtraction in address F， thereby saving even more RA。Is that clear？

But this might feel a little funny to you， though，This was program code。😡，I know this is data。

 but like。A lot of people。Let me put it this way， Let me put it this way。

I could have stored the result。OfNow this is nasty， but it'll work。

Pay attention because this is weird。I could have stored the result。Instead of saying 5C。

 I could have said 50。What would that mean？Save the result in address zero。But what would that do？

Oh right the first is true。Yeah， it would overwrite the first instruction。

Does that feel like a good idea？It kind weird， so let me put it this way。

 Does it matter for the system， No， because once that instruction。

 once the value in that memory address is used with how this program is written。

I can't ever get back to it， so who cares， I can overwrite it。 I don't need that instruction anymore。

 It's free space。 I can use it， Who cares。Right。But at the same time。

 you're probably left going like， but that was an instruction。

And we're overriding an instruction with data， can we do that， Yes， should we， I don't know。

But this is something we can do with the von Neuman architecture because data and instructions share the same memory space so we can go butcher or Ram all we want。

We can do that， should we？I don't know。If you are really put in a position where you have such limited space and you need to squeeze out everything you possibly can。

Maybe that's a great feature。But with that feature， also， I imagine you can appreciate。

Has recipe for。Like disaster here， right？I'm seeing some the blank faces is throwing me off。

 I don't know if it's like because you're like， yeah， obviously I get it。

 or if it's because you have no idea what the hell I'm talking about。So I'm going to say it again。

Instead of saving to see。Or even F， like what I was saying， we could overwrite this data。

Because I didn't need it anymore， I could overwrote the contents of address zero because I didn't need it anymore。

But that was an instruction。Here， I'm overwriting data。 It's just data。

 but it was data that was given to the system before runtime。

 So it almost feels like it's like sacred。You know。

 like this was given to it if it was data that was like created at runtime and saved in Ram。

It feels a little bit more like I feel a little bit more comfortable like writing it， right？

But this was like given to it at like before runtime， meaning like， I don't， it's got， like。

 it feels a little bit more special。 So maybe overr it feels a little yucky。😊，I don't know， maybe。

 but I really think we can appreciate the fact that overriding an instruction with data is really weird。

 Now， mind you， when I say overwritingiding an instruction with data。

 really all I'm doing is I'm overriding zeros and ones with different zeros and ones。

 It's what does that bit pattern mean that's important here。

But I don't know how it feels really weird， but we could do it。In fact。I could do something like。

Instead of storing into zero， why don't I say story into0，1，2？3。Overwrite yourself。

Imagine that I could do that， though。I've already fetched the instruction。I don't need it anymore。

 So overwrite the contents of this address， the one that just said output。With the data。

 is it clear what I'm saying？I just got the instruction。

It's like you're running along like I don't know， never mind。What if I did something like this。

 though， what if I said like， okay， save into okay，0，1，2， three，4， what if I said save into four？

Would that be a good idea？Probably not。Becauseuse suddenly。

 I change the contents of like I change what the computer is going to think is the next instruction。

Okay， halting。 okay， consider the program before improving the required clock cycles， okay。

 what would happen if the halt instruction was not included？Just look at this here， there's a halt。

Right here， but imagine there was no halt there， I just put zero0。What would the system do？😡，Well。

There's no trick to it， it would fetch the next instruction， what's the next instruction， halt？Okay。

嗯。咩am。Is the next instruction halt？ I just overwrote halt with 0，0。 The next instruction is， in fact。

 no up， so it does no up four clock cycles。No up for clock cycles， no up for clock cycles。

Or actually， what did I store， I stored something into here， I stored。嗯。63。Which was one。F。

 which is interestingly， load the contents of。What is 63 in Hex？3 F。Right。Right？It 64 before here。

 Yeah， yeah yeah。Which interestingly enough， we talked about this last time， interestingly enough。

The bid pattern for the number 63。And the bit pattern from the instruction。

 load in a Reg B from RA address。15。I's the same bit pattern， which is amusing。But suddenly。

 we would get down to the data that we just saved in here。 Remember。

 this is before optimization at all。 So this was like the result of the addition was stored here。

So the system would take that data。But that data would get put into the- it would get fetched because the system never halted。

 that data would get fetched， so 3 F。Would go to the instruction register。

 The instruction register would get decoded。NowThe contents of the instruction register would get decod to mean。

 oh， load the contents of F into B。 Now here， that wouldn't really break anything that would just put。

 put 32 back in the B。Which is rather unnecessary here。 but that's what would happen。

 And then down here， though， FF would be in there。Right， because FF is negative one in。

In Hex and also 255。So the next instruction would get。Fetched， but conveniently here。

 what does the instruction F mean？😡，Halt，So it would actually stop。By dumb luck。By pure。

 sheer dumb luck。But let's say it didn't， it would suddenly get down to 1 f。

Which would mean loaded to a， the contents of 32， Okay， and then 2，0 loaded to a。Z。

 it would treat all of these things as instructions。But it's not like it's like being nasty about it。

 it's just doing what it's told。Ftch， interpret， fetch， interpret， fetch， interpret。

 it's going to fetch the contents of memory and interpret those zeros and ones as instructions because that's how the system is designed。

So it's weird how， like again， and this is all a consequence of the fact that we have shared memory for data and instructions。

Is that good or bad， I don't know， but you might actually also kind of。This is just going over it。

All right。So OK， let me make sure I'm not missing anything， however。

 the remaining memoryage is stored 63， 1 f0， although we know the contents its data。

 the system does not know the difference。In the same way that the system didn't know when I said in A。

 like the system doesn't know is an integer。 It doesn't know if it's signed or unsigned。

 I as the programmer need to know that。And that affects how I write the program for my system。

 High level languages might do a bunch of like of that heavy lifting for us in the compilation process。

 but we don't have that luxury right now。So we don't know the difference between or the system doesn't know the difference between。

Data and instructions。So the system would conclude that like well， that means load into B from Ram。

 halt， that's wrong。 That should be an F。 Oh no， the contents of address D is haltt load8 from Ram and load DD。

 but this is just pure dumb luck。Of what the data is。

 if I said add the numbers one and  two together， I'd have very different results。😡。

If I said add the numbers 100 and 200 together， I'd have very different results。

 like the binary patterns for the results of those things。Would mean very different instructions。



![](img/bca924cf52aaa2406451f1f29df6862a_17.png)

The system the program would halt after hitting D， though by pure luck， however。

 it should be clear that's something we need to be very mindful of。

So when using the save A instruction， an effort was made to save to memory addresses away from instructions。

 keeping a separation between instructions and data， however。

 this is not a requirement and any memory address could be used。

 we already talked about this a bit right like when I saved。



![](img/bca924cf52aaa2406451f1f29df6862a_19.png)

Like here，5 with save A。It's some RA address， and I was saying like we could have put it here。

 we could have put it here， we could have put it here， we could put it here， we could put it here。

 we could put it wherever we want。If one wanted， they could write data to an address that stores an instruction。

 thereby overr it。 This means that the program can actually modify its own code。Is that clear？

The program can actually modify its own instructions。

Like imagine I actually had like an instruction that was like。

This wouldn't quite work with our system， but maybe I can make a point here。

 imagine I had an instruction that said like load。😡，A Ram。嗯。In E。And then I wanted to load。嗯。

And then like stuff happens。Right。But like if I could somehow maybe get back to that instruction。

 I don't mean a copy of that instruction， I mean that instruction in Ram。

 but somehow like add one to it。Because if I wanted to load into A， the contents E。😡。

And then later load into A the contents of F。😡，If I could actually add one to that instruction。

 even though it's an instruction， not data， if I could add one or maybe even more crazy。

 I actually want to do the instruction later， I want to do load。B， that's D。B from Ram F。

 I want to do that。This bit pattern is 0，0，0，1，11，10， and this bit pattern would be 0，011，1，1。

11 so I actually have to add。One，2，4，8， 1632。Plus one。

If I could somehow add 31 to the bit pattern for this instruction。

 I get this instruction and maybe I want that。Maybe I can like。Literally like hack my code。

Like I can perform instructions， I can perform operations on my instructions to modify the code to do what I want。

😡，And maybe the thing I want。Is it a good thing？Like what if I'm an asshole and I want to like really mess up your code。

 like really mess up your system？I can do that， though， if I wanted。Right？When I。

So I've asked this before。嗯。Who took 160？Two with me。

Now raise your hand if you like how long would did you take it？2 or three years ago。

 was it in Java art C， Java， Okay， so you would have missed the boat。

 Did anyone take with me longer ago than that。No， that's fine。嗯。Back then， when I did it in C++。

And I was using visualual Studio for it。 Okay， Visual Studio is an IDdeE。 It's not the language。

 It's just a tool used and helps you write the code。 Okay， that's it。

What I did in one of the labs when teaching people about pointers。

I was showing them how you can actually go and do like pointer arithmetic like you could take Ram addresses and like add to them to get different Ram addresses right So for those of you that who hears。

Never use C++ before， okay， you're lucky。😡，ItIt's not that bad。 It's actually a lot of fun。

 I'm being silly。 but like what's interesting about C plus plus N C other languages is if I have like int。

A equals 55。 if I say， well， what's a， it gives me 55， but I could actually ask。

 and I might get this backwards。 So if I get it backwards， forgive me。But I could actually， a， no。

 no， no， is it star or does the star go in front， I can't remember。 Id say， tell me what A。

 tell me like de reference that， no， not dered what'。It's been a while。

 you' not even getting the words right， basically I could say I don't want A。

 I want you to tell me what like where is a， tell me the memory address of A。So this might be like。

 oh， well， that's OX FF。1， D，2， F，7， whatever， it's some giant number because we've got a lot of RA。

 okay？So another interesting thing is I can take a memory address。If I had somehow a memory address。

 I can then say， no， no， I don't want the memory address。

 tell me what's in that like go in that memory address。

 So if I have a memory address called a pointer，😡，So if I have like B int。😡，Star B equals like。

If this is a memory address， I could say like Ampersand， oh my gosh。Is that a 9% no， that's an L。And。

B， that'll be like， oh， don't give me the memory address。 go like in B。 And then I could say， okay，7。

 and that would go to the memory address。But inside of it， put a seven in there。

So if you really wanted， I could take this plus one and then ampers send it， I could say。

 giveive me that memory address。Add one to it。But what's in there？I don't know。WellI don't know。

Maybe it's something super important for your operating system。Maybe it's an instruction。

 maybe it's some other data you just had， maybe it's nonsense， it doesn't matter。😡，But I don't know。

I got the memory address of a。 I added one to it。 What's stored in there。

 because remember Ram is like。Think of it a giant array。Some of the stuff in there is meaningful。

 some of it's nonsense， like it doesn't matter， so I say go here， add one， what's in here。

 I don't know， but open it up and modify it。Equals 17， like go in there and modify it。

I used to make students do this in 162 for fun to show them how you can really mess things up。

Now if you're doing this in visualual Studio， visualual Studio， if you like try to do this code。

 Visual Studio goes， are you sure about this， you probably don't want to do this。

 this is very bad right， but it's not because C++ is telling you not to know C++ entirely allows you to do that。

Like what we can do with our system， we can go start screwing around with Ram a lot。

Now if you were to do this in another IDE or just a tech editor and hit run。

 your computer would be like， okay yeah sure you want to do that。

 the visual studio was being nice to be like no， no， no， don't do this。Anyways。

 you can really mess things up， all right。Any last questions before done， no， all right。

 see you all later。

![](img/bca924cf52aaa2406451f1f29df6862a_21.png)