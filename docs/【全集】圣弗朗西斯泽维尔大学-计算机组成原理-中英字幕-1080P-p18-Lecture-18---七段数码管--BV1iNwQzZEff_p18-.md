# 【全集】圣弗朗西斯泽维尔大学-计算机组成原理-中英字幕-1080P-p18-Lecture-18---七段数码管--BV1iNwQzZEff_p18-

Here we go。 So this is like around where we left off， right， We were talking about how we added。

This is what we had before， the little adder， we're calling it our ALU because it can do addition and subtraction。

Two registers， and now we have Ram and the address register。



![](img/04edf1e97227756b908d73a9ed2b3b62_1.png)

For the fun of it。Let's do。Let just do something here。

So now this is going to be a little tedious because how we're inputting the data。

 but you know it is what it is。 So let's say let's okay。Let's。Load into the address， register。

 the value 0， right， So memory address 0。 Now， obviously， it starts with 0。

 but let's just do it anyways。 In practice， in reality， when you turn on a circuit。

Not everything starts at 0。 It's gonna to start as who the hell knows what。

 So it's not really safe to ever assume that you're starting at 0。

 So let's put 0 into the address register。 I know we know 0 is gonna be there because it's digital。

 but we don't really know that in practice。 So into the address register。 we're gonna put the value。

0 clock pulse。 Okay， cool。 Now what。Do RA in， what value should we put into RamM？Three， I love it。1。

Okay， so now there's three there and we're going to do Ram n address zero clock perfect。

So now let's do address1。Clock pulse。 I put one on the data bus， clock pulse to address in。 Allright。

 cool。 So what should we put in。What value should we put in memory address1？1en， I love it。8ight，9。

10。Ram in。Clock balls。Perfect。So now what we have， if we right click on this。

 we should see3 and a3 is3 and a is 10， cool。So let's now add these values together。 Let's put them。

 and to do that， all we have to do is put them into the A register into the B register or register A register。

 B， doesn't really matter。So okay， go back to so right now in this value right here。

It's still storing one。So let's go back to address 0。I address register in。Clock pulse。 Okay。

 so now we can double check that this actually is storing。 Yeah， okay，0。 So for memory address，0。

 let's put it into their a register。 So Ram out。Come on。啊，我的。All right， let's start again。

I'm going to get a seat this time because it's tedious。 Why didn't you mourn me？

What did I forget to do？He said， hi， can anyone be more specific？ What do I forget to do。toチさ。Yeah。

 the input toggles at the top， the data toggles， they should have been Z。

 I I put zero on that line through those data toggles， and then I also outputted from RA。

 So I made I blundered。 so let's start again。O， okay， okay。All right， so address zero， okay。

 zeros in there， whatever， we put the value 3。Into let's make sure it's zero， Ram n。Clock pulses。

Nowan。Address in。Clock pulse， okay。Now， we wanted to put 10。Which is two。Nope。Into Ram and Holller。

 if I'm making the mistake at any point。Cool art。All right， now we're in great shape， right。

 oh shoot。I want to put one into the address。 okay， whatever address 1 is already in here。

I wanted to go back to address 0， but I'm lazy。 So we' to leave it at address 1。

 and we'll put memory address 1。 Do we want to put the value from there into the A or B register。

What do we say？A， you want to put in na， okay？So ram out。AN clock pulse。So right now， a is storing0。

Clock pulse A is now storing A perfect。These little pop ups are quite obnoxious right now。

 there we go。Now we need to go back to address 0。Okay were address in。Flock pulse。Perfect。

 go back up here， set these to Z。All right。Well， ran out。B in， right？

So now we want to take the value at address 0， why to y 0。

 Well that's what's in the address register。That's three。We putting that， and then B。

So we want to put here， it has zero。 we clock pulse， it should be three now， right， Yeah， cool。

 great。So let's turn this off。Turn this off。Well， now the value right here should be D， which is A。

 B，C， D。Which is 13。 right？ So now we have the value 13。 What do we want to do with it。

Where should we put it？We've got options。Where do we want to put it？Ram address2， Oki okayki。This。

 by the way， way too late。All right。I've already given you all the last warning weeks ago。

 You get another one because it's after reading week。 That's it。 though you show up this late again。

 I'll say goodbye， and you don't come in。All right， address too。Address 2， put it into。

The address register。

![](img/04edf1e97227756b908d73a9ed2b3b62_3.png)

Flock pulses。 So now this has。Two， good， good， good， turn that off。



![](img/04edf1e97227756b908d73a9ed2b3b62_5.png)

Very importantly， set these back to zero。All right， good， and so now what do we want to do？

We want to do， you know what for fun， Let's do 10-3。What do we think。Yeah， let's do that。

 How do we do that， Well， we want to do subtraction， which means this should now be7 perfect。

 A minus3 is 7。Ail you out。Ram in。Okay， and then。Clock pulses。Right click。There it is， the7 address2。

 there we go。The big takeaway about this， if it wasn't obvious。Is。

We are moving data around and performing some basic addition and subtraction。 that's computation。

And we're achieving this by just。Manipulating signals， high low。😡。

Some of those signals that we were manipulating， and this is very important to recognize。

Some of those signals that we were manipulating。We're data。0，1，0，1， the number three， the number 10。

 Some of those signals were data。Some of them。Was still data， but it was like。

It was data for the instructions for like what we were doing， like which memory address， right？

 So it was still data。But it， it was data for the steps involved。

 And some of the signals were just zeros and ones toggling which components were inputting and outputting。

So these signals all have meaning， but what they mean really depends on what are they for。

 what are they doing， what are we encoding， We're encoding what to move where， we're encoding data。😡。

They're all zeros and ones。But depending on how they're used， they have different meaning entirely。

 Some of its data， some of it's like。In instruction。Instruction being like how we move things around。

Which is pretty cool。

![](img/04edf1e97227756b908d73a9ed2b3b62_7.png)

Allright， yeah， and if we go back to this now， comparing it to that simplest possible design。

 we have the registers and the ALU and Ram and that。 And like I was saying last time。

 I was originally thinking of putting everything on one side。

 And I thought that would be nice in terms of like the the clarity of the layout。



![](img/04edf1e97227756b908d73a9ed2b3b62_9.png)

But the computer would get way too big and so it wasn't really great。

So we went with this strategy and I'm just having it align with。

This design that I stole from Wikipedia。Okay， and then here's like showing an example of what is this one doing。

 Lo 15，4 and 7 into Ram addresses，0，1 and 2。 That's what that does。 That's the control signals for。

Doing that。 Well， some of them are control signals。 Some of them are data signals， ones a clock。

 pulse， whatever。Any questions？And then I think here I'm saying， okay。

 load data for addition and save the result back in address 3。 Great， cool。

And then load data for subtraction。 save the result address4。Guo。So we're just playing around。

But all of these。Signals。Are moving things around and we're performing some task。

And if everything worked based on that program， that's what we would see。嗯嗯。Any last quite yes。like。

So yeah， what this would mean is like， okay。If I want to load 15，4 and 7 into RA addresseses 0。

1 and 2， so what that would mean is I need to set the address signal high。

Ram in and out are I'm doing it for the sake of space。 I have one column for Ram input output。

Because as we go， I'm going to kind of condense these charts just because of space。RA input output。

 A input output， they're all low。And we want to load in0 into the address just register。Clock pulse。

Now we know zero is in the address register， so goes low， input high， nothing， nothing。

 nothing I want to put in 15。Clock pulse。Addre high， nothing else。 I put in one clock pulse。

 This is just a table showing what we were doing。 But this is like the tiular way of kind of like representing it。

 Does that clarify。 Yeah， I mean， there's a lot of steps here，1，2，3，4，5，6。78，9，10，1112。13，14，15，16。

1718。 there'd be like 18 steps，18 clock pulses to do what we wanted to do here。

And you might notice too that， like， okay， load 15 into address 1。 You might notice that， like。

That took multiple steps。Even though it said， well， that's one instruction。

 load the value 15 and address1。Well， there was actually several steps。

 I needed to specify the address， then load the value in。 that took two clock pulses。

 So one step is not necessarily like one clock pulse。It's an important thing to notice as well。

In fact， it's very common and a little spoiler， we call these like substep， microcodes。

Which I think is kind of fun。But more on that later。



![](img/04edf1e97227756b908d73a9ed2b3b62_11.png)

Okay， now，7 segment displays。 We're taking a bit of a step away from。



![](img/04edf1e97227756b908d73a9ed2b3b62_13.png)

Like the computational aspect and looking more to like， okay， peripherals for our computer。

 How can we， it's still like an important exercise of like encoding and thinking。

 How are we going to do things。 And this leads to like important things that we're going to work towards later as well。

 But at the end of the day， there are these things called seven segment displays。 Now。

 when we are been so far when we've been looking at outputs。

 we've been looking at those like binary patterns at the bottom of our computer， right。

 those zeros and one signals。😊，Now， the problem with that is like， look。

 there's nothing wrong with binary but。You know。It's harder to， you have to like， process。

 You have to look at the binary pattern and be like， okay， what is that。

You have to figure it out where if you saw the number like 15， you'd be like， oh， it's 15， right。

 Okay， that's a bad example。 F is pretty easy。 But if you saw like 72，72 is 72。

 But if you saw a bit pattern for 72， chances are， you don't recognize it like that。So， okay。

 we're making a computer， and we want to be able to output values from our computer。

 reasonable thing to do。 You are all used to doing that。

 We are looking at the output of a computer as we speak， right， So having a nice。

 easier to understand output is going to be a good thing。 And we're gonna use7 segment displays。😊，嗯。

So we want to be able to output。 There's two problems we want to like solve here。Right。

One of the problems is。The binary， okay， we want to be able to say， like， look at a decimal。

 a base 10 number because it's easier。 So that's one of the problems。 The other problem is。Like。

When we're looking at the output of the computer right now， the output is whatevers on the data。

 But that value is always changing。So like， if I want to output a value and be like， oh， okay。

 I'm outputting the value 17。 I look at the bit pattern。 But then for the next call clock pulse。

 that value changes because it's whatevers on the data bus。 that's not very helpful。

But this is an easy thing to solve in the same way that we did it with the address register。

 Remember how the address register， like， we needed a way to like， isolate a value。

We put it into a register， and then we use the value from the register to index Ram。

We're going to do the same thing for output， we're going to use a register。

 so what we're going to want to do is take a value that we want to output。Put it into a register。

 so it's saved there and it's static。 It's not transient。 It's not we can change it whenever we want。

 but it's not going to change with every clock pulse。

 It's changing as independent from the clock pulses。

Inof far as like we can control when we want to change it。

And then we also want to take the value in that register and output it on the seven segment display。

 But we got a big problem without putting on a seven segment display。



![](img/04edf1e97227756b908d73a9ed2b3b62_15.png)

![](img/04edf1e97227756b908d73a9ed2b3b62_16.png)

The problem with the seven segment display is。The patterns to output the number like one。

And like the binary number one。Let's say we have an 8 bit，0，0，0，0，0，0，0，1。 That's the number one。

We want to output that to a7 segment display。 Okay， hook those signals up to this7 segment display。

 It ain't going to work。Because these seven segment displays work in a very specific。

 very simple way。

![](img/04edf1e97227756b908d73a9ed2b3b62_18.png)

![](img/04edf1e97227756b908d73a9ed2b3b62_19.png)

So first and foremost。A seven segment display is perfectly made up of eight segments。

 which makes perfect sense。 but it actually， it is 7 plus the decimal。 Okay。

 so we have these segments， and they go like this clockwise， A，B，C， D， E， F， G， H。😊。



![](img/04edf1e97227756b908d73a9ed2b3b62_21.png)

![](img/04edf1e97227756b908d73a9ed2b3b62_22.png)

And the signals go ABC， D， E F，G， H。You're never gonna have to memorize this。

 if I ever asked you to do something like this on a test， I would give you like the label you。

 you'd need to know that a matches with a and so on。 But basically。

 you have8 signals hooked up to this。 If this if E is low。It's off。 If it's on。It's on。So， now。

Going back to the example。With the binary number one。It really depends on how we hook up our signals。

 right， If I have my eight8 signals。We have 8 bits perfect， right， So the number one，0，0，0，0，0，0，0，1。

The first question we have is， how do I want to hook these signals up。

 the least significant to the most significant to those？I probably don't want to go like， okay， ABC。

 D， that's ridiculous， right， We're gonna want in some nice， more systematic， clean way。

 So I have a choice。 I can either do like， maybe I want to do like ABC， D， E， F， G， H。

 I could do that， or I could do ABC， D， E， F， G， H。 I could do it like that。

 It doesn't really matter。But if this was my strategy。😡，And I wanted to output the number one。

 And I gave that bit pattern to the seventh segment display。 What would we see。系。Well， what's today？

All we would see。Is if here's our seven segment display， all we would see is this on。 That's it。

 And is that the number one， no。Or similarly， Chinese。 Oh， maybe oh， problem solved。嗯。

If we did the other order， what would we see what we would see a dot， which not great。 I mean。

 if we had the number 3， we would see。For that encoding and you。

 so like obviously this isn't going to work。We need some。Translation， we need some way to decode。

What this pattern is to a pattern for that， there needs to be some form of translation。

 Do we see the problem， at least。Cool。All right。 Now。

 turns out there's a simple solution to this problem， but we'， we're working our way there。

 I kind of jumped ahead a moment。So seven segment displays， if I have a total。



![](img/04edf1e97227756b908d73a9ed2b3b62_24.png)

Of seven segments， really 8 segments。 but let's say7 segments。 I actually have two to the7。

128 unique patterns that can be represented，256。 if you include the decimal， right。

 which makes perfect sense。 That corresponds to 2 to the8， right。



![](img/04edf1e97227756b908d73a9ed2b3b62_26.png)

![](img/04edf1e97227756b908d73a9ed2b3b62_27.png)

So there we go。But a lot of those patterns， at least when thinking base 10 numbers， decimal numbers。

 a lot of those patterns are pretty useless when thinking base 10。We have 10 of those，128 or 2。

56 patterns that we care about。 The patterns being 0。One， which I guess we have a couple options。

 but usually you do it with like these two。2 would be like， okay， this one， this one， this one。

 this one， this and so on and so on and so on。 So， although we have a lot of patterns。

 like the pattern， like。It is not helpful， right， like this segment and then this segment， right？

So we really have a very small set of patterns that we care about。



![](img/04edf1e97227756b908d73a9ed2b3b62_29.png)

They're called 7 segment。 Yeah， usually we have 8。ok。So this is the idea。



![](img/04edf1e97227756b908d73a9ed2b3b62_31.png)

Here， I'm just kind of like， okay， if I turn them on， we can see how they go。

The pattern for aid is pretty simple。 Its everything on， except the decimal， I guess， but。

There's the idea。 Any questions about the general idea of the7 segment display。 Now。

 the problem is still clear， though， How do we go from the binary pattern。

 meaning a number to the pattern that the7 segment display actually wants to output。嗯嗯。😊。

So one could think of these 8 signals as 8 B，1 by。 But it's important to remember again that the patterns don't match so。

Yeah， here， if we are saying， it looks like I'm going with the pattern for。

Where a is the least significant bit。This is arbitrary。 Doesn't really matter。

 There is a design decision why I made a the least significant bit， but。嗯。You'll see in a moment。

So the number 9 is 8 plus 1，9。 That's that binary pattern down there。 But if we output that。

 we would see this， which is， of course。That's not the number nine。So， okay， I mean， if。

 if you're psycho， you could learn all， oh， that's clearly annoying9 because we know like， no， But。

 of course， that's not what we're gonna do here。 because then what's the point of going from binary to something else if we just have some weird。

 freaky new binary encoding， right。That follows a funny pattern。Alright， so in other words。

 the byte representing 9 is the integer has an entirely different meaning when used to display。

Remember。0，0，0，0，1，0，0，1。 It's an encoding of something。How do we decode it？Well， it's a number。

 And this is a funny one because like， okay， well， it's， it's an integer。 It's the integer 9。 Yes。

 but to decode the integer 9， it has different meaning and different。 Like。

 we still have different rules on how we decode it。Based on the context。



![](img/04edf1e97227756b908d73a9ed2b3b62_33.png)

Okay， so。We need some system to convert these binary numbers to their respective seven segment displays。

😡，Sorry， there are seven statement display patterns。

A single byte can be used for each of the seven segment display patterns。So， okay， there we go。

 So here the displays a input will be the least significant bit。 and H will be the most significant。

 This ordering is a design decision and not a requirement already just said this And below is a table showing what it would be。

 So if I wanted。

![](img/04edf1e97227756b908d73a9ed2b3b62_35.png)

The number0， what's the binary pattern for zero？It's that。What's the display pattern？😡，Well。

 it would be A。A，B，C， D， E， F， need to be on。A，BC， D， E， F， R on。G is not， and H is not。I mean。

 H could be on， but we're not gonna。 So there we go。 And what is that in H。

 because it's a little nice to look at is3 F。 Co。 So3 F， of course， is 0。 We all know that。😊。

The pattern for one。Well。1 is。One， and what do we want， what we want B and C on。

And that would be six。And so on。And so on。This is just how do we go from the number we care about to the pattern to represent that number？



![](img/04edf1e97227756b908d73a9ed2b3b62_37.png)

We're sticking with decimal， though。So，10。Its not going to be A。

 We can make an A with a seven segment display pretty easily， actually。What would A look like？哎。

What's actually nice is you could do yeah， all of the hex patterns。

 And7 say when to say display pretty easily。 We're not going to， but we could。

So there's a to capital A， right， if you don't see it。Right， a。Well， so A， B can be like this。See。

 we have a couple options。 We could do something like this or like a bigger C， whatever。And then。

 lastly。E， no， not lastly， now lastly， F。We could do that。 In fact， if you're like， oh， by the way。

 if you go into。

![](img/04edf1e97227756b908d73a9ed2b3b62_39.png)

Components， we did this yesterday。I O displays。 You could do a hex display。

 and that actually will take a byte or sorry， a4 bit。Number， and it will do the decoding for us。

But we're not doing hes， We're doing decimal。

![](img/04edf1e97227756b908d73a9ed2b3b62_41.png)

Which creates a bit of a problem。Because。If I have the number 10， how do I represent it？

I need another seven segment display。If I have the number 100， which is entirely representable。

With 8 Bs， with our 8 bit system， we're can represent up to 255。I need three。Displays。In fact。

I also have a peculiarity about like， well， what do I do when I have a negative number。F。Right， like。

But we're working towardss that。Okay， one may have noticed that 7 and said， oh yeah， oh， by the way。

 this is so nice。 this is just a quirk。Of the universe。The pattern for the number seven。

For a7 segment display is 7。Which I think is so nice， right？Isn't that cool， Yeah，7，7，7 is perfect。😊。

There's proof。 There's a God right there， I think， right， Like it' there we go。 It's too good。

 It's a little signature。Anyways。So， yeah，7 statement display pattern for the number 7 is the binary pattern 7。

 This is by no way meaningful in any way shape or form。 It's just a nice little quirk。

 And it really is a consequence of the fact that I picked a to be the least significant bit。

 I could have done it the other way than we would have different patterns， of course。 But， you know。

 I think that's phenomenal。 I just， I love it。😊。

![](img/04edf1e97227756b908d73a9ed2b3b62_43.png)

It makes me happy。 Okay， so back to that problem， Consider how the number 10。😊。

Which is very easily representable with8 bits， it's representable with four bits。Right。

How can we represent this with a single digit？ We can't。 If we use hex， we can。

But we're showing decimal numbers because the point is to go to a number system that a normal human is happy to look at。

You might be happy with Hex， but your roommate isn't right， like， that's what I mean。



![](img/04edf1e97227756b908d73a9ed2b3b62_45.png)

So the system being designed can represent 8 bit numbers， a total of 256， so like 0 through 255。

 or negative 128 to 127， like we already saw with twos complement。 but more on that later。

 So a total of three digits are going to be required for the systems output。 but fortunately。

 we have a very simple way to deal with this。 we'll use three displays and three bys for every 8 bit number。

What do I mean by this？If I had the number 10， well， let's look at the number 123， for example。

 this is the binary pattern for 123。So if I had this binary pattern， remember， if I just had a three。

 which is those bits there， I would only care about this bit pattern。For the number 3。But I have 123。

 meaning123 actually needs to map to。38 bit patterns。

Three patterns for three different seven segment displays。Which is， it's a simple solution， but。

 it might feel almost like a little hacky， but no， that's exactly what we need。So。

If I have a total of 256。Numbers， I need a total of 256 mappings for all three bytes。

 all three seven segment displays。One8 bit number。Maps。To 24 bits。Right？8ight，16，24。But that's。

 that's just a mapping process。 And I saw you were doing it。

 You were chsing something yesterday when we needed to map some input pattern to an output pattern。

 What did you use。A lookup table， exactly， right？

![](img/04edf1e97227756b908d73a9ed2b3b62_47.png)

Whi is which is exactly what we're going to do。 But again， I'm jumping ahead so。



![](img/04edf1e97227756b908d73a9ed2b3b62_49.png)

So since the system works with twos complement， we need to work with negative numbers。

 This is achieved with simply a fourth pattern。

![](img/04edf1e97227756b908d73a9ed2b3b62_51.png)

If I had negative of 123。 Now， this actual last pattern here， we really don't need。8 B，4， right。

 what we could do is be like， look， for a negative， if the negative is not on。Everything's a zero。

If the number is negative， we just need to turn on what AB，C， D， E， F， G， We just need to turn on G。

 That's it。 So this last bit， this last7 segmentma display， instead of needing 24 B。We could say。

 well。Let's use 32 for the fourth knowledge。25。Okay。8，1624，25。 That's what we'll do。



![](img/04edf1e97227756b908d73a9ed2b3b62_53.png)

![](img/04edf1e97227756b908d73a9ed2b3b62_54.png)

It almost feels like maybe we could even get away with。22。Does anyone know like。

 why am I saying 22 here？ we don't really need those decimals。 but now。

 that all comes down to how do we want to build this thing。 And it's easy to do one or the other。

 but we'll see。

![](img/04edf1e97227756b908d73a9ed2b3b62_56.png)

。Now， you might remember programmable logic array。嗯。With a programmable logic arrayse， remember。

 that was the series of like and gates and then or gates to map any input pattern to any output pattern。

 output pattern。Easy to build。Simple to build。Tedious is held to build， though。 yes， that's It is。

 it's such like a brute force solution。 There's nothing wrong with that。

 And we're still going to effectively do that。 But in a nicer way。 So as discussed earlier。

 the semester， programmable logic array could be used to really create any logical mapping we want any binary function where you want to map some inputs and some outputs you can make with a programmable logic array。

 Eas， peasy。😊，They're ideal for mapping， they are perfect for this situation。Unfortunately。

 they scale very poorly with input size， they scale exponentially。Which is move。



![](img/04edf1e97227756b908d73a9ed2b3b62_58.png)

Here is， for example。A programmable logic array mapping4 Bs to only one or to only the least significant digits seven segment display pattern。

So this is four bits。To1，7 saving display。 So this couldn't this is what your Minecraft thing could do。

 I can't even show you the number 8 or 9。

![](img/04edf1e97227756b908d73a9ed2b3b62_60.png)

But this is a programmable logic array one for four bits， we have eight， and to get to eight。

 every time we add one， we double and double and double and double， right？😡。



![](img/04edf1e97227756b908d73a9ed2b3b62_62.png)

![](img/04edf1e97227756b908d73a9ed2b3b62_63.png)

So this is what it would look like。For four bits。

![](img/04edf1e97227756b908d73a9ed2b3b62_65.png)

Oh yeah， H is whatever。 It doesn't matter。H is always off， so I don't care。



![](img/04edf1e97227756b908d73a9ed2b3b62_67.png)

This is the design。

![](img/04edf1e97227756b908d73a9ed2b3b62_69.png)

It would be twice as big for five bits， four times as big for six， eight。

For 7 and 16 times as big for 8 B。Forget it， right， not doing it。 Now， you may have noticed。

 by the way， if you've been playing around in digital。

 and that's how I built this is digital will actually like generate programmable logic race for you。

 All All you have to do is like create the truth table， and then it'll build it for you。

 But even creating the truth table is a giant pain in the ass。😊，So。There's got to be a better way。

well， it turns out there is， which we already learned about， look up tables。



![](img/04edf1e97227756b908d73a9ed2b3b62_71.png)

What we can do。Is。Use a lookup table。In fact， one can edit the lookup table easily to enter bit patterns。

 So what I need here is a lookup table that has 28 B output，8 B input。

 That means it'll map 8 B inputs。To 25 bit outputs。How many8 bit inputs are there， well。

 however many there would be with 8 bits， 256，2 to the power of 8。

 which this is exactly what we need。Each row， each line in that lookup table corresponds to like the input 8 bit pattern based in order。

 starting the first line will be 0，0，0，0，0，0，0，0。 And then it would have 8 bits。 or sorry。

25 bits saying whatever。We've got there。The next line would be 00，00，0001。

Whatever 25 B pattern there is here。 Okay， now， when you open up the lookup table like this in digital。

 it actually does it as a matrix。 So it goes in groups of8 that way。 So really， each cell is a row。

 But it's just kind of like， you know， showing it to you like like that。😊。

A little easier to kind of wrap your head around， maybe I don't know。Now， here。

 I'm only manipulating 8 bit patterns here for the output。 We need 25 B patterns， right？

 So how do I know there's only 8 bit。 Well，2 hex would be 4 plus 4，8 Bs here， but I need 25。

 So I actually need 25 B patterns in here。So this is， you know， just for demonstration purposes。

 not really what we would have。 So for each cell here， I would be like， okay， if the number is 0，0。

Okay，'s what's that 25。What's that 25 B pattern for that， Okay， well， it's not， it's okay，0。诶。0，1，1。

 right， like we would start having a type。25 bits for each cell in here。

Now at this stage you're probably thinking to yourself。

Is that really better than building the programm logic array。

 I have to go to each of these 256 things。And type。A 25 bit pattern。



![](img/04edf1e97227756b908d73a9ed2b3b62_73.png)

Really？Yeah， of course not。 That's ridiculous。 we're not going to do that either。 Instead。

 let's just programmatically make this。 We know the system of rules。

So let's write a program to generate something。Because these lookup tables。

 you can load in a hex file， which is just a series of values， hex values。

 you could actually encode decimal or binary， and it'll read it too。 but it's you know， raw。

 it's hex。Where each line corresponds to。Each cell， each row in that table accordingly。

So if we look up here，3 F， this would be like this would be the hex file。



![](img/04edf1e97227756b908d73a9ed2b3b62_75.png)

For this。I'll show you an example of how one would do this very shortly。



![](img/04edf1e97227756b908d73a9ed2b3b62_77.png)

Annoyly， the first line of every hex file needs to be this。 I don't know why I blame。

 I think it had something to do with Intel decades ago， Intel said that has to be there。

 And since then， it's always been there。嗯。So all of your line numbers are going to be off by one。

LikeBecause if you look at like， oh， well， like what line number would this view， that'd be two。

 and you're like， well， really， it's one， Well， really， it's 0。Right。

 but so everything's already off， you just have to minus2 to everything because anyways。

So you can we can create a text file where we create the bit 25 bit patterns in each row here。



![](img/04edf1e97227756b908d73a9ed2b3b62_79.png)

But， of course， we're not going to do that。 We're going to write a program to make。



![](img/04edf1e97227756b908d73a9ed2b3b62_81.png)

嗯。Those hex files， but we'll get there shortly。So yeah。

 clearly this example is just a little example of what a hex file would look like because this is like this is far from mapping each eight bit number to a three digit display。

 four digit display， really。That's through here。Let's do an activity。呃。Give me。Following the say。

 listen up。Following the same order。Where A is the least significant bit。Give me the 24。

Bit pattern for the number。呃。128。I want the bit pattern for the seven segment display。

 there should be 24 bits in order where it's 0，0，0，0，00，0，0 is A，BC， D， E， F， G， H。

And if I want the number 128， I want it to be like least significant decimal number next。😡，Next。

 so the most significant bit。Would be the most significant bit of the most significant digit。

So it should be like the ones，8 bits， 28 bits。8ight。8ight bits。 That's how I want it。 clear， clear。

I'll put this。

![](img/04edf1e97227756b908d73a9ed2b3b62_83.png)

On this， just to help a little bit。 But of course， you can use the website and go to that table。

 It might be handy。 I don't know。

![](img/04edf1e97227756b908d73a9ed2b3b62_85.png)

I。