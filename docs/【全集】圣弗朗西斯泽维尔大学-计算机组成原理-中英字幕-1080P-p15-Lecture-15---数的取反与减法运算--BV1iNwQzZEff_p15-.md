# 【全集】圣弗朗西斯泽维尔大学-计算机组成原理-中英字幕-1080P-p15-Lecture-15---数的取反与减法运算--BV1iNwQzZEff_p15-

Okay， this is about where we left off last time， we learned about two's complement。Now， remember。

 ones compliment is you just go through。 And I've always thought the naming was a little funny。

But one's compliment is you go through and you flip every bit。 So you just just like you apply not。

All right。But then you add one。To the number。 And that creates a negative number。 But I put it。

 I'd really tried to emphasize the fact that， like。If I？Wanted to。Like when I add one to a number。

Like if I have A plus B。Or minus whatever。 plus a minus number。 It doesn't really matter。Plus， one。

Right。Remember， when we were doing the arithmetic with one's complement negative numbers。

We were always off by one， right？ We were always like lower by one， like one lower in the table。

 So the trick， we， you know， we could just add one to the final result， right， So we did a plus B。

Plus1， again， really it was a minus b right a plus a negative number。

 which is just minus right but a plus negative B， whatever。😡，We would do that， we were off by one。

 so we fixed it by adding one。😡，Right， right， right。

 because remember once compliment is fliplip every bit。And then， that's it。But it wasn't quite right。

 we added one。So the trick we did was， well， bake this plus one that we were doing after the addition of a negative number。

Bake that in to the negative number。😡，And why are we allowed to do this。

 Because a plus negative B plus1， it This is the same thing。 It doesn't matter when I add the 1。

 I could add the one before， after whatever。 If you're thinking， well。

 I guess you could have added the one to the A。 Yeah， but that doesn't no， don't do that。

 B was the one that were like negating， right。So we bake that plus one into the one's complement number to get two's complement。

😡，Okay， that was To's complement。 Any final questions about Tu's complement as an idea。Now。

 that rant was all about how we can bake the plus one into the encoding of the negative number。

 all right。But the point remains how， where， why， and when I add a one。Doesn't really matter。ok。

When you want an encoding， yeah， it matters， you bake it into the encoding of the negative number。

 okay？😡，But when you're actually doing the operation， we could have added the one at the end。

 We could have added it in the middle， before， whatever。 Okay， O， so。Tos complement， Yeah， any。

 any questions about two's complement asked now before we carry on。All right。

 so negation and subtraction。 Well， first of all。If I want to do。

 if I want to create a negative number， all I have to do is。😡，Niggate all of the inputs。😡，Like sorry。

 not all of the inputs and add one。😡，Okay， so how do I do that？Here's a really easy way to do it。

You take your number。You invert it。 Now this is an adder。 It's a full adder。

 and I want it to produce。This。Like the negative number， okay？

So if I've got my negative number or sorry， my positive number that I want in to gate。😡。

What do I like， okay， it really depends on my configuration here。

 I could have done it in multiple ways， but。What is B， when you look at this。

 who can tell me what B is based on this configuration？😡。

We saw this near the beginning of the semester， so you might not quite remember。

This is some bit pattern based on the inputs。 we negate it， it goes into A。All right。

 what does this give me， is who remembers what this symbol is。Pull down resistor。

 which means it's like zero。Okay， and then we take 0。Into 8 Bs。

 put it into one signal line because it's an 8 B adder。 So we've got B is 0。So we negate。The A。

 we add zero to it。😡，But what am I adding in the Carion？ Remember， Carion is only one bit wide。

Either we carry something or we don't。 What is this called a pull up resistor。

 meaning its signal is what？😡，1。So。Based on the inputs of this full adder， we have a。

 which is the complement of the input， B， which is0。😡，And then we add one because carry is high。😡。

That in the gates。And I want to show you something real quick here up。No。No。Numbers。

 twos complement negation， okay。So here we go。 So by the way， by the way。

 I do switch in the course because this can be a little confusing to people， not confusing， but。

There's more like circuitry involved。 like you have to know a little bit more。

 One thing that you might see me use is pay attention to。 This is big。

 You're gonna see it is constant values。Where you can set this to be a 1 or a0 or really whatever you want it to be。

 if it's， if it's a multiple。Bit input。I left it like this to make it a little bit more low level to like what the circuitry is。

 But I can set this to one。And I could even have So like this， nope， no。Yeah。Oh my goodness。

Just go with it。And I could have。Done this。 But like how many data bit 8。And we give it0。

ThereAnd now when I run， oh， what did I do wrong。Xi。😔，Dabbits 1。Would did it say it was mad。

I think it it's touching。 It's touching one of them。Oh， there。 Yeah， I think you're right。Delete。Re。

There。All right， there we go， So now。what is this？Let's do a smaller number。5。

And this I'm guessing this is negative5。Right，1，1，0，1。 Let's go back here and look at the table。

Perfect， and remember， though， like the leading ones right is like negative now。You， of course。

 might notice that's not negative 5。255 minus4， that's 251。😡，Yes， it's the same bit pattern。251。

 I think that's what this is，2，51， right，2，55 minus the4。Let' let's verify。251 in binary。



![](img/65cb1ee387155726cd3dc1c381fdc1be_1.png)

Yes， perfect，1，1，1，1，1，0，1，1， perfect， yes。

![](img/65cb1ee387155726cd3dc1c381fdc1be_3.png)

So pay attention。You say， how am I supposed to know if that's negative5？😡，Or 251。

 who can tell me based on seeing this bit pattern， how do you know？

That's the only way to know if you only saw the bit pattern。There's no way to know。Because remember。

It's an encoding。And if I don't know how to decode it。I can't decode it。

Do I decode it as a negative number if I do？It's。2，50 or its's negative 5。

 Do I decode it as a positive number。 Well， then it's 200 weight， negative5。 Yeah，2，51。

 Do I encode it as a decimal number， if it is， it's 1，2，3，1，2，3，10 million， Oh no，11 million111000。😊。

And 11， right， Like I， I don't know。 Now， you might say， but there's no， I know。

 I I'm just saying they're ones， right。The point is。I don't know。

And this is something we need to be careful of。All of our modern programming languages have the types built in。

The computer knows， oh， this is an integer。 So I decocodeed it as an integer。 This is a character。

 I decocodeed it as a character。 This is an unsigned integer。 So I can like it knows。

 But there was a time where like Forran invented types。 Before that， you had to know。

 You had to do all of this extra， like bookkeeping in your head， which is fine。

 But it's one of those nice things that you bake into the language。 And it takes care of it for you。

 which is nice。 But at the end of the day， it's just high voltages and low voltages。

 That's all it is。😊，That's it。I don't know if it's a negative5 or a 251。

I would have to know strictly by the context， what am I doing？😡，And even then。

 we might trip up if I've got two numbers。And I add them together， and I see this。

I may have added a negative number。Right， and if I added a negative number。

 I may have gotten a negative number， but I don't know。 Maybe I added two positive numbers。

 And if I did， maybe I got 2，50。The point is， I don't know， even if I do know the context。

 I got to be careful。So point being， it's just signals。

 we have to be very careful and be very aware of our data and what we're doing。😡，Makes sense。

As much as it can， at least， yeah。So。Anyways， how does this work。 Remember one's or one's complement。

 that's this part。 The input invert it。 not it。 This right here， you're like， that's a one， not。

 Yeah， this is an8 input， not。It just it'll not every single bit on that line， which is nice。嗯。

We not it， and then we add one， How do we add one， Well， the thing plus0 plus one， we added one。

 and then this gives us our result。 cool， cool。Any questions， thoughts， concerns or anything， Yes。

 does bit 7 have to be a0。Positive number。M。If。I don't know， because at the end of the day。If I have。

And I know I have a sine integer， yes。If I know it is a signed integer。

 if I somehow magically know I have a signed integer。

 bit 7 would need to be0 to know it's not negative because it could be 0， right。

 like these could all be 0。Right， so that's a good point if it isnt。If it is a sine integer。

 and I know that that bit pattern is a sine integer。When this is a1。

 I know when the most significant bit is a 1， I know it's a negative number。

But if I don't know if it's signed or not。If I had the bit pattern，1，0，1，0。Yeah。1，0，1，0，0，1，0，1，0，1。

0，1。What is that， Well， that's 55 in hex。 I know that。 That's easy。

 I don't know what that is in decimal， though， I don't know offhand。 We could find out quickly。

 But the point is， this bit pattern will mean， I think， I think you might be right。This bit pattern。

You know that because it's on the assignments because I， I love these bit。 I love this bit pattern。

 and I also love this bit pattern。😊，Why I mean just look at them。1。I don't know。

 But if you add them together， you get 255。 That's for sure。 How do you， how do you know， Well， look。

 you just， you know the first four bits do you。Well the tens small quite ten down  sixteen and ten there you go。

但他呃。Close， but yeah， look， you just， this would be 1，1，1，1，1，1，1，1。1 times1Yeah， I gotcha。So。Anyways。

The big pattern， 0，1，0，1，0，1，0，1。What is that well？What is that？In。See if we can find them。No。

 I don't。 I w to add the binary to decimal。

![](img/65cb1ee387155726cd3dc1c381fdc1be_5.png)

1，0。0，1，0，1，0，1，0，1。Is 85。It's telling me the compliment。 But no， I want。I suppose the problem is if。

It really is when that leading one is。呃。

![](img/65cb1ee387155726cd3dc1c381fdc1be_7.png)

Wops。😔，This is all to say， if I don't know if I've assigned or unsigned。

When it's a one at the beginning， it might be positive。 It might be negative。That's all。

 If it is a 0， well， then I guess it must be a positive。Right， either way。

 because if you have an if you have an assigned signed integer， I mean。

 should even you have the same number of integers on both sides of0。Right。

 and every bit doubles the number of Yeah， but okay， so 0，1，0，1，0，1，0，1。 Okay， if this is。Signed。

I know it must be positive， though， because this。Is not a one if。Unsigned， well， it doesn't matter。

 It It doesn't matter。 It is what it is， yeah。So there's still ambiguity。

 And that leads to a problem。 We just have to be careful about what we're doing。

 Another thing that gets tricky is like。Soon， we're going to be talking about like。

What can I tell about like if I want to know a number is 0， how can I do that， Well。

 I ignore all the bits。Right。Because think or nor， nor is only true when everything is0 right。

 or is true whenever it's not， whenever there's no inputs that are always zero， right， remember or。😡。

こ。0，1，1，1。 This would generalize to more inputs， right？Nor is well 1，0，0，0。

 right so if you ignore all of the inputs。嗯。And you get a1， then now I know the number is0。Okay。

But like， if I add the number， if I have like。嗯。1 plus 255，1，2，3，4，1，2，3，4。Right？

And I do that operation。 What do I get， Well， I get， Okay，0 carry， Oh，0，0，0 carry，0， carry，0。

 carry 0， carry 0， carry 1， but。Five， eight bits。We lost it。Now the carry bit。😡。

The carry out would be high。Right。Which is cool， because sometimes it's nice to know did I。

 did my operation produce a carry that I can't keep track of。 So the carry bit would be high。😊。

But also， oh， the result zero， but was it zero， I mean， it kind of was， it's zero because we lost it。

 the answer was 256。 but as far as the circuitry is concerned， if I or nor all this together。

 it tells me that the answer is  zero。Right。Was it zero kinda， Did we have a karaote， yeah。Now。

 who can tell me what this number is and whose's complement？😡。

What does this negative number assume this is a sine integer？😡，Negative1。 What is1 plus negative1？0。

The arithmetic has done the exact same way， and of course，1 plus negative 1 is 0。

But by virtue of how the addition works， the carry， but would be high。嗯呃。

Now we have the opposite problem where， oh， 256 is the answer really zero， no。

 but there was a carry bit。1 plus negative  one。 The answer is 0， but it produces a carry。

 Was there really a carry。This is a problem that we're going to hit a little later in the course。

 but it's not really a problem。 It's just another case of we have to be aware of what we're doing。

We got to keep track of this stuff。Anyways， anyways， anyways， anyways。

So that's how we can negate a number。Now， okay， in the above example。

 the input bits are flipped with a knot。😡，And then here， the full adder is adding 0。

And we're setting to carry a bit to one because that's an easy way to add one to something。

So now we could actually， let's do this。Create it slightly here。 I'll just open it up and go away。

Open discard subtraction。Now we could actually modify our full ladder to be able to do subtraction。

Give yourselves。I'll explain it， and I'm going to give yourselves a few moments to think about it。

 okay。😡，A。So imagine I had the number A and B， and I want to add them together。

 What do I do Will I take A。B。I input it into here now I know you're going like， well what's all it。

 just wait a moment， that's the magic subtraction stuff that we're going to look at in a moment。😡。

A and B。Produces the output， right， It's a add， nothing special。But if I want to do a minus B， well。

 remember， a minus b is the same as like a plus the negation of B， right。

 this shouldn't scare anybody。😡，5 minus2 is the same as 5 plus negative 2。Right。

Think back to grade two。Maybe grade three， I don't know。

So what we're going to do is we're going to just negate the number。 We're going to do addition。

 but just negate the number。 How are we going to negate it with that twos complement It invert the input。

And。The invert the input and。Yeah， then do the addition。 By the way。

 who submitted the pull request last night。 Who was that。 It was you Well done。 Good catch。

 Very good catch。 In fact， I was like，of， that was a bad mistake that I put in there。

 Everyone was gonna get it wrong。 Speaking of， look， we've got a bit inverter。😊。

Did anyone start assignment2？Just this guy right here then， I guess。

Good because there was a mistake in it that would have made question one not really possible。

And question one is about this exactly we are using in XR now。First of all。

 we've got this new signal here called sub。 We're going to call it a control signal。

 It controls whether or not we're doing subtraction so。The first thing we could see here is， okay。

 sub。Is going down into the carry When it's not on， we are adding 0 to the carry。 When it is on。

 we are adding one to the carry。By the way， if you're saying， oh。

 so this is the circuit to do subtraction， this is a circuit to do subtraction。

 I'm not saying this is particularly a good one。 These designs are specifically chosen to demonstrate ideas。

 but we can do subtractors different ways。 In fact， if you go into digital。There's a subtract。

 like it's just， you know， whatever。 but anyways。So when subtract is on， I want to do subtraction。😡。

So to do some traction， we need to do the twos complement thing。 Well sub。

That signal would turn the carry too high， meaning okay， add1。But like what's going on here。

 And I'll give you 30 seconds to look at this， Think about it and see。

 see if you can make sense of why that matters。 Like， what is that X or doing。

It better too long before you shake it。Yeah， it it it forms like a， a nice， like membrane。 Yeah。

What kind of auto blender do you have in there is it a ball or the thing at the top have to clean it afterward？

You're not wrong。So what is that XO doing？It's basically to。Exactly， it's a controllable inverter。

Think about it， It's XO， right， we have some B signal。And then I'll call S for like。The sub。

 it can either be0。1，0，1。And the B can either be 0，0，1，1， right？What functionality do I want here？

 Well， okay， look， it's X or。 So we know what we're going to get。 We're going to get 0，1，1，0， right。

If b is a zero。And the sub is off。We got a zero。Let's just go down here。

 we're going to skip this one。😡，If B is a1 and sub is off。We got a one。

If the subtract signal is not on， it just relays what was there。Okay， but。

If we turn that sub signal on， it inverts the input。If we see a0， we get a1。If we get a1。

 we get a zero。So we are using exclusive ore。As a controllable inverter。When this is on。

 I invert these inputs。 When this is off， I just leave the inputs alone。So even， so X or。

If you think about it。Like this， you've got to control like you've got a bit inverter。

 which is pretty cool。Which is question one on the assignment。Spoiler， yeah。It's pretty neat， right？

Yeah， yeah， we go， cool。 So what does that mean Well when this is on， we invert the inputs。

And we add one。So this is twos complemented。So we add the negative。We get。The result in there。

Any questions， thoughts， concerns， comments， anything？Everyone's happy， sad， no questions， really。

 is it because it's one of you。Y'all are really quiet， is it because it's so simple。

 like it makes it so easy or is it because it's so scary you're confused？I I'm so good at this。

 I know， I know。 Thank you。Who said that I want to know who to give extra points to perfect。

All right， cool。 So there is our adder that can now do subtraction， which is awesome。😊。

You might think like。Okay， if I can do addition。Okay， look， we've， we've got a。

There's always this like hardware software thing。If I have a minimal but complete set of hardware。😡。

I can make software to do whatever I want。 if I have like an adder。Okay。I can do multiplication。

 right？Because if I'm like， if it's five times five， well I just do fuck like。Plus five。

 five times like I loop， just do a loop， do addition five times by looping， right？😡，But of course。

When you do that。Like how many steps， how many floating point， Like how many operations are required。

 Well， if I'm doing like five times 5， I have to like add five times， right so。

There's like a cost there。Not a big deal。 but when we do something in software， like， okay。

 it might take a couple of instructions to do the multiplication。But。😡，If I could magically build。

Like， let's see if digital has it built here， because we have a。A multiply component。

 Like what's going on there。So。So， can we。Open。嗯。Where would we find。like。Processor， maybe processor。

No。Multiply。Okay， well， they're using multiple full ladderers。So， they're kind of。

But the point you can see that they're doing something in hardware。

I'm guessing this is just using the multiply。ComOh no。The point is。

 like there are some things like you can make the hardware to do something。And。

That might not take multiple， like clock cycles。Or you can make a minimal set hardware。

 But then you can do things in software。There's always this like cost benefit analysis。

 It's going to cost a lot more to make a multiplier piece of hardware。

But it would make our computers faster so you can have specialized hardware for certain operations that speed things up。

 but that could cost you。No。There's always these considerations。All right。Yeah。

Any last questions before we move on to the ALU and the EAP？And it is getting crazy。

 Now we're real cooking。No questions。 Okay， so the A L U。And the Esap， have I said Eap yet。Okay。

 cool。 I'll describe that in here then。 Okay， so the A L U is a combinational logic circuit for integer。

 arithmetic and logical operations。 We're not doing any float stuff。 Fats are annoying。 Okay。

 so in this world， everything's discrete， no。😊，Deimals， all right？嗯。

And notice that I said it's combinational。 There's no like sequentialness to the addition。Right。

 the addition didn't require multiple clock cycles。 It just needed like。As soon as the ALU。

 like as soon as those series of gates that were doing like the full adder gates。

Got the input to produce the output。 There was no， like。Not like a register。

 which took a moment like it needed clock cycles to get stuff into it。

 So some things so far require clock cycles。Some don't。And that's fine， but。We' just got to be aware。

 So the A L U。Is a combinational logic circuit。 It doesn't actually require any。

It doesn't require additional multiple clock cycles。So the idea of the A L U。

 So this is a generic to listen to me， The adder is not an A L U。 And A L U will have an adder in it。

 Okay， it's a part of a bigger thing。 Does anyone know what A L U stands for。Yeah， there you go。

I guess I told， I yeah， A L U。 I've been calling it A L U when I actually called it A L U。Oh。

 this should be an uppercase L for consistency。 Someone's got an easy pull request there if they want。

Anyways， the idea of the ALU， okay， this is a generic symbol。Okay。Opper end， upper end。Op code。

 that's like the operator。 Okay， so I give this magic component two values。😊，And then maybe I say。

 like add them together and you get the result。Subtract them， you get the result。

Do logical or on them。 You get the result。 That's what this is， so。It has one， two， three inputs。

And it produces an output， but of course， you look at this and you're like， well， no， hold on。

 there's the status and a status thing。Yes。So。I know who's had me before。

And who knows how much I talk about side effects being bad。Yes， you， you all know this。

 sideide effects are bad。 We don't like side effect things。

 We like pure functions For those of you that don't remember， a pure function is a function。

It takes inputs and produces its result。 That's it。

 Something with a side effect is like it takes inputs。 It may or may not produce an output， but also。

 I change some Ram somewhere else。 And， you know， I'd say change some value somewhere else。

 like side effects yucky， bad right， A side effect would be something like death。So。List。诶。

A dot append。7， something stupid， right， but there， that is a function with the side effect， why。

Because it got reference to this list and it modified that list。

 It didn't return anything side effect， right。Is it bad， no， but it's a recipe for trouble。

 avoid side effects。 now you look at this。We got some side effects。

Sometimes an operation results in like。A carried bit。Happening。

 and sometimes it's important for a computer to know， did the operation I just do。

Do something noteworthy， like produce a carry bit。 Pro a0， produce a negative number， etc cetera。

 Sometimes that's important to know。 So the A U produces the result。

But it also might keep track of it I just。God is zero。

And this is remarkably important for our system。😡，Further。The status before the operation， like。

 did the operation I just do produce a zero might be important for how this operates。 Okay。

 so this is the side effectiveness here。Now， how do you resolve this conflict of like， well。

 he's always talking about side effects being bad， we， when we are operating at such a high level。

 like in Java or whatever language we're using。We have the luxury of not having to like we can avoid side effects at all costs。

 right， But when it comes to this low level stuff， we're kind of like it is what it is。

So we just kind of have to deal with it without going deeper into the philosophy of side effects。

So with sophisticated A L U， some operation is applied to the input opera to produce some output。

 The operator is specified with some op code passed to the A L U。

Our ALU is going to be far simpler than this like very general idea。

 Our ALU is just going to do addition and subtraction， all right。So our op code is basically。

 are we doing subtraction on just regular edition， Okay， that's what it's going to be for us。

But these sophisticated ALUs might have things like well， I can do addition subtraction。

 sometimes an increment decrement is handy。 that's a nice little operation that you might say like。

 well， that's the same as adding one， Yeah， but there might be some circuitry that makes it like more efficient。

And or not Xor some stuff， F shift rotates。 Does anyone know what these are。Bye bye。Effectively。

 yeah， a bit shift is if I have 0，1，0，1， and you bit shift  one to the left， that becomes。1，0，1，0。

 right， if I bid shift。Two， that would become。0，1，0，0。ok。But， it gets padded。With zeros， similarly。

 if I bid did bit shifts to the right。 But then there's also rotates， which means like， well。

 that would have actually produced。Like if this was a rotate， these go back there。

 These operations are handy for a variety of reasons。

 but we're not dealing with them with our our implementation at this stage， at least。

Did you have a question， No， okay。All right， the A you may update the system status flag things like。

Did my operation do something noteworthy that I might want to keep track of later。 By the way。

 these status flags are very important。 but yeah， we'll talk about them a little later in the course。

 yeah， that may have effect on。 yeah anyways。 for example。

 the system may remember the last operation output at0， the Sa flag or a topic for later。

 digital does not have a built in A L U。Like if I go into here component。Like， there's no A L U here。

 but you can load up a custom like you can somehow。Maybe。😔，Update， update， no。you can。

 I just don't remember how right now， library。Noo。So， okay， there might actually be an A U in。

One of these。I take one of these might be an LU， I don't know。Actually。

 I'll talk about those now because we， we， we don't really have time to get into the ALU fully。

 but there is a import。 What， there is a way to import a， a circuit。

 and you can actually input one of the like， okay。Open。诶。Open。哎 you。I don't。

 I'll just go with this one。 Hele you open。 Great。 So this is like an A L U。 Okay。

 and it's a beautiful design， A B。😊，Op code stuff。 Okay， but look， it's just， it's just like， okay。

 am I doing ad subtract and or exclusive or not。Ngate。I don't know。 swap。

 I don't know what these ones are。 multiply。 There's a multiply down there。 That's cool。

And it's just these giant D multiplexors。Or no， a giant multiplexer。That says， well， like which。

 which op code am I actually doing and it selects and it produces the output。 Like that's。

 it's just a series of all of these operations that we might want to do。

 That's really all it's going be。 Ours is this。😊，I mean， it's kind of like these two， except we we。

 you know， we hacked our own subtract on to the adder effectively。

You can import this into what's what's cool about digital is you can make circuits importable。

 And when you importable， import them， you can even like select a special symbol for them。

 And if you do in digital， no。😊，You would see this。By the way， like， it's got a special symbol。

 which you're like， hey， it's like that。 Yeah， it is。 It's just the other way。😊，0。

 negate or negative carry。 Hey， look， those are the flags。 Those are the status flags。

 Those are the status flags we're gonna use。Although we call a negate the significant bit because。

 again， you don't know is it really negation。 I don't know， becauseuse was it signed or unsigned。

All you can do is really observe the most significant bit and try to determine what's going on anyways。

啊。Digital does not have a built in A U， like the other components however。 It does have a custom A U。

 You can import。 This A U will not be used。 We're not using this one。 We've got a simpler one。 It's。

 but the general idea is， as I just showed you。Remarkably straightforward， just you series them up。

 All of them's what's kind of cool here is it's kind of like Ram。

 Remember how Ram everything was outputting。😊，It wasn't like we were turning on one of the functions。

😡，Here， we're not going to turn on one of the functions， all of these circuits。😡。

Are always calculating their the result。 It's just all of the results are on their output signal lines。

 And then whichever one we actually care about， that's what we're going to turn on， okay。

In the same way like RA。All of the rows were like outputting。

 but RA itself only output the specific row through a multiplexer， right， right， right， yeah。Anyways。

 the general design is pretty simple。 Now one thing。Now， here， I was talking about。74 X X。

 So there's like the series of little like chips called 74。A lot of them are LS。

 but they have different light codes。Like 74， 80。74，82， 74，83， there's all of these。

 like the 7400 series， okay？If you go。You will find。A giant list of where are they。 There。

 There you go。 You wanna， you want to find a like， oh， I want a hex inverter。 I want a。

4 input and gates，4，2 input N gates。 And then all of these， like， you can go find these chips。Okay。

Originally when I was designing this course， I had these chips in mind。

 and then I realized that was a bad idea。So like here。quad2 input and gate。

 What that means is we'll have a chip that has4 two input and gates on it。 Okay。

 so we're gonna look for 74，0，8。NowLet's do new。Component。Basic 74。Oh wait， there。Right， you know。

 you've seen these chips before， right？ I mean， here it's like。

 it it doesn't quite look exactly like this。 It's a little black thing， right。

 but it looks like this。 This， you hook up to some voltage。 This， you hook up to ground。

 And then we have。1，A，1， B， Y。 So this is like input， input， output。Okay， in fact。

For the sake of fun。And we're going to have to have okay。呃。Ground。啊行。Crerap。Okay， whatever。

 if I were to go like this is， it's just and， it does and。 Okay， and they have a common form factor。

 All of these chips。 A lot of them have what is it 14，1，2，3，4，5，6，7， Yeah，14， but some are bigger。

 they can be bigger， depending on what they're doing。

 but they have a common form factor where this is always ground， this is always high。

 And depending on these。 And this common form factor is really nice for engineering purposes。

 Like if we go， and we see a。😊，Like here's a drivers okay， right， like， oh， okay。

 based on what we've got right， all these different things， right。Anyways， yeah， why would yeah。

 that's what these chips are。 Okay， depending on what the code is。

 they'll have different circuitry inside of them。 They can become very complex。

 They can become very simple。 But this is what they are。 sometimes in digital。 Oh， look at that。

Look at that， the driver， hey， you know how we were trying to figure out how to do drivers with transistors。

 look， that's what they're doing。That's not really what I meant， though。诶。Shape。

 you can change it to like a simple view， so it just kind of looks like that。

But at the end of the day， they are the 7400 series。And that's that。 All right， cool。

 We'll stop there。 See you all later。

![](img/65cb1ee387155726cd3dc1c381fdc1be_9.png)