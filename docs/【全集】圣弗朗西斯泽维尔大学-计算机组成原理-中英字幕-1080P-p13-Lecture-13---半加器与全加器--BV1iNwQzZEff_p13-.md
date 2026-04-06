# 【全集】圣弗朗西斯泽维尔大学-计算机组成原理-中英字幕-1080P-p13-Lecture-13---半加器与全加器--BV1iNwQzZEff_p13-

Okay。All right。So。This is what we were talking about last time。

 and I want to reiterate this sync analogy because I blew it last time and I want to make sure I got it really well。

 Consider that this is one signal line， not like， oh， it's the bus with one，2，3，4，5。

6 signal lines on it。 No， think of this as one signal line with six different components connected to it。

The component can either be putting on a one， which would mean。Add water or a zero。

 which means drain the water，If this component is adding water right。

 and I want this component outputting a1， I want the sink to fill up with water so the water can flow to wherever it's supposed to go。

 all right？😡，Now， if this one's outputting water and all the other ones are like I'm not outputting anything。

 so let's be a zero， well the drains open and all that water that got added is just going to drain right out。

 meaning this whole sink is empty， meaning that we've put a zero onto there。😡，But I wanted a one。

 and that's because ones and zeros。 when we're thinking strictly binary， yeah。

 they're the opposite of one another， but we actually have three states on。Connected to voltage。

 connected to ground。Neither。Okay， neither is the absence of both things。 Okay， very important。

 I know I've said this a lot， but it's key to understand。

 there is the Z plug though the drain is plugged and。 Yes， and that means。

If this one's opening water and this off plugged， off plugged， off plugged， off plugged， off plugged。

 the water from here will fill this up and it can flow wherever it needs to go and then technically。

 if the drain is not plugged，It is 0， regardless of this。That's true。 Ex。 If it's an empty line。

 there's a 0 on that line。 There's not。 no water can be on that line。 It sunk。Alright the。

So we were talking about this awesome design。😡，Where we had three， we。

 we kind of like picked out where the three buses were， the data bus。

 the address bus and the control bus。呃。Arguably， it's a bit of a stretch to call this a control bus at this stage。

 and it's a bit of a stretch called this an address bus at the stage。 But it is， right。

 This is where the address lines are。 It's only gonna ever be on the here to here and same with the control logic here to here。

 But it's， you know， that's what it is。And then we were talking about how， like， well， actually。

 by controlling the signal by us controlling the signals on these data lines and the address lines and the control lines。

We can make。This does like the circuit do stuff。Like we can actually like perform computation。

 Now it's a simple computation。 it's just moving data around， but we're doing it。

All by controlling these bit patterns， by programming this hardware， simulated hardware。

 but hardware。😡，That's cool。If it wasn't clear to you。Like now we're cooking， now we are like， okay。

😡，It's computer science。 If it wasn't obvious before。

 it certainly should be becoming obvious at this stage。

One thing I noticed I wanted to really reemphasize here is。😡。

What I'm saying in these lines are what I'm putting on these lines。 Okay， so I set this to zero。

 I set this to one。 I set this to okay， Ram out to one， meaning data is going to come out of Ram。

 register0， register0， set the address lines。 but here there will be data on this data line。😡。

The data on the data line will be from RamM out， from the RA。I， though。

 am setting my data inputs to Z。 That's why they're gray。 So this does not mean， oh。

 the data on the data line is Z。 No， it means the data on these buttons。R that。No data。

And so here I've included the clock pulse， but in general， each row corresponds to a clock pulse。

Although technically here on this line， Ram out， there is no clock pulse needed， right。

 because as soon as Ram out is there， the data is out。 You don't need to wait for a clock pulse。

But if we go down here where I'm saying， okay， Ram out， register in。

 Now I'm moving data around from Ram to a register。If I set all of these signals the way I want。

Clock pulse， it does what I want。This will then take the data from here and actually put it into here。

ThatWhat's the next line doing， Ram in？Register out at a different memory address。

 So we're now moving data from Ram to the register back into Ram， but in a different memory location。

Cool。We are programming。And performing computation by controlling these signals。

We are manually controlling the signals。😡，But like I was saying last time。

 wouldn't it be great if we could get the system to kind of control its own signals。

 which is something we are。Obviously going to be working towards。

Did we have any questions about what we were doing last time？

If you're not that comfortable with this， I strongly recommend。Going to digital。

Opening the circuit and playing around。Someone give me a bit pattern。Where do you want me to put it？

Registertry。There's only one register。 You mean Ram address 3， Okay，1， that's that one， who。

Rammen clockballs， boom。 Okay， cool。Let's confirm that it's there。By saying Ramm out。0，1，1，0。

 It's there。 who， right， cool。 now for fun， let's put that into。😊，The register。Great。

 now let's put that into Ram address。Nope， Ram in， register out。

 So we're gonna put that into Ram address 2。W。1。And 0。 So now all the contents of Ram。Should be 0，1。

1，0， right？Well， let's find out Ram out。0，1，1，0，0，1，1，0，0，1，1，0。0，1，1，0， cool， cool。

So what did we do， we set the signals 0110。Put into Ram address 3。0，1，1，0。Saaved it。

 Then we took that value， put it into the register。

 and then we took the value from the register and put it into Ram address 2，1 and 0 as well。

 That's what we did。 Just by controlling those signals。 That's it。 I and low voltages。 Pretty cool。😊。

It's very important to have a pretty good understanding about what we just did before moving on in the course。

 because the rest of this is going to be based on this。

When we get to the point when we are making is a。Computer control itself。

 like instead of your manual inputs， would those be synchronized with the clock？Or with。

So it depends on within our system。嗯。Within our system。

 everything will be synchronized with the clock and it will work。

 but if we were to physically implement it， we might run into a bit of a problem。

 So who in here has ever been to my office。Are you for real。All right。Behind me in my office。

 I've got a giant breadboard with a computer on it， right， And on that configuration。

 I'd have it synchronized with the clock on the downp。

So the controls get set when the clock goes down。And then the。Execution happens on up。

So it's kind of like。It's synchized It's synchronized with the clock。

 but it's happening a half step in between。 But for hours， we could do everything on the clock pulse。

 it'll be fine。Yeah， I'm just'm just saying though it's like it's still sync things would be synchronized withcause that's how the computer。

 Yeah， exactly yeah。s pretty cool。Come on。All right。

 last chance for questions about what we just did there。Okay， of course， it's not last chance。

 all right。Half and full adder。 Now， I actually made you do this on like lab 2 or something。

Without telling you， but anyways。We've got bits。Right， zeros and ones。

 And we can think of these zeros and ones as numbers， right， binary numbers。

 And we saw that we can add binary numbers together， right。😊，That was easy。

 it works the exact same way as decimal。Except we only have two symbols。 So if I have like。1，0，1，0。

 and add 1，1，0，1。 What do I do， Okay，0 plus1 is one，1 plus1 is2。Z， carry the one。

1 plus0 plus zero is1， and then one plus1 is2。RightAnd then okay， there we go。

 Like it works like that。 right Now， take a moment。Well， I don't want to get ahead of myself。

So member was created using flip flops， which are a form of sequential logic。 Okay， lab。

 whatever the lab we just did was collect the sequential logic 1。 Okay， sequential because like。😊。

What happens？There's like a temporal aspect。 Things happened in sequence。

 Then there was combinational logic。 That was like the decoders， multiplexs。

 de multixs and programmable logic arrays where。It wasn't like stateful。 It was just input outputs。

 right， There was no like。Temporal aspect to it。 Now， don't get me wrong。

 We are going to take combinational logic and add it to sequential circuits to make。

 to make use of them in bigger sequential circuits。But in and of themselves， they're not sequential。

But the flip flops are sequential。We use combinational logic to perform those other logical operations。

 Now， combinational logic is going to be used to perform addition， arithmetic now。

If I can't remember what you call this， but。We can derive like all of our basic arithmetic with one。

Operation， increment。If you can increment something， we， we're actually gonna skip increment here。

 We're gonna do addition。 But if you can increment something。

 you can perform addition because if you say like x plus 5， that means incr when I say increment。

 I mean add one， okay， count。If I say plus 5， you increment five times。

 that means perform and incrementation。Five times。Right。If I say subtract， that means， okay。

 increment the other way， fine。😡，If I say multiplication。

 that's like a second order operation where it means like， okay， increment 5。Five times， right。

 And division is the inverse。And then we can say the same thing about like to the power and logs。

 which is like increment five times， five times five times。But again。

 these are all based on if we can count， we can do all these things。

 So we actually don't need a lot to be able to perform arithmetic。

 And we're just going to do addition。 So we're skipping increment。If you can do addition。

 you can increment， but anyways。So yeah， we're going to use combinational logic to perform edition。

 but it's going to be very clear very soon that our edition is actually a rather。

Unsophisticated logical operation that I made you do in a lab already。 You just didn't realize it。

So if one wants to add two bits together， how many output bits are needed？😡，Well， potentially two。

 right， because。Input1， input1。Output 0， sorry。That's a0。 But I mean like， okay， one input。

1 let me work on my words here。An input0， another input0， that gives me a0。An input 0。

 another input 1， that gives me a one。A one and a 0， a1。 But then a1 and a1， we get a1，0。 Okay。

 allright， so we can see when adding two ones together， we need like an extra thing going on here。

 We need a carry that we need to be able to carry in the same way that we do that with decimal。

 right， if you go， 5 plus 5。 Well， we we need we need to carry right， we need another digit。😊。

By the way， you'll only ever need one more digit。 You can't have a position where like， oh。

 can I have two， one digit numbers and get a three digit number in the end with addition， No。

 you can't because。😡，Like you， you can't， right9。99999。9。99， right。

 We're gonna just get closer and closer and closer to， yeah， right。

 but we can never really get there anyways。 So in the same way， it would work in binary。

 We would never need another。That。All right， so。When adding two bits together。

 two output bits are required because one of those cases。😡，Requires that carry bit。In general。

 when adding two n bit numbers together， n plus 1 bits is sufficient to output the correct sum。

 like I was just showing you here， like you just can't， you can't。Let's see if we can like explain。

 remember， adding a bit doubles the number of Reable values。 Okay， consider this， right。

 And this would work with decimal 2。 If you add another digit， you multiply it by 10。

And the number of representable values， right？Like in binary， if I have one bit。

 I can represent two values， if I have two bits， I double the number of values I can represent。

In decimal， if I have one， if I have two， I now multiply it by the base。

 I have 10 times the number of values I can represent， but we're dealing with binary， right。So。

If I have。Adding one more bit doubles the total number of things I could represent。

If I have the largest possible， so n plus1 bits。Would give me double the amount I have that I can represent of N。

 right？Yeah。If I have the biggest end value possible。And I added it to itself。

 the other biggest end value possible。The biggest possible number I could represent is something twice as big of itself。

 right， So we would only ever need one more bit。If you don't believe me， just think harder about it。

Anyways， not overly important， okay？So consider the below table showing the results of adding two1 bit numbers together A And B are the two1 bit numbers。

 S is the sum bit and C is the carry bit。We were talking about edition。

 but I feel like if I show you two bit edition like this， it becomes pretty freak and clear。

That it's just a。Like a function， it's just a logical function， right？IfThis is the input pattern。

 I output that。 If this is the input pattern， I output that and so on and so on。In fact。

I think it was in one of these labs。 Let's， let's see one of these labs。This one。No， not that one。

Maybe it was on the assignment。

![](img/b4f0eda242db32e37e2e81a7390e30ae_1.png)

No we together。 No， I somewhere， maybe I took it off。 I could be wrong。No我的です。



![](img/b4f0eda242db32e37e2e81a7390e30ae_3.png)

Well let me give me a second。I gave you that table on an assignment or a lab or something。

 I gave you this table。I think I even gave it like C And S。

 like Car and some and made you implement it。 So you've already implemented this。By the way。

 I just tricked you into doing it because when you put it as just a logical function， it's obvious。

 It's just a logical function。 Okay， I build the circuit to do this。 Okay， we can do that。Obviously。

 we wna， we want to have like elegant， like designs。 It always feels， you know， good to flex your。

 your brain muscle to have a nice design。 But when in doubt。

 what could we always resort to to create。😊，This type of logical function。

We have a special name for this。Programmable logic arrays。 Remember remember。

 programmable logic arrays are those like brute forcible designs。

Create every possible combination of inputs， and you add them together in whichever series of inputs you want。

For whatever output you or together to get to the output。 We'll see an example of that shortly。

 But anyways， we did this already。It's funny to think like， okay， yeah， it's addition and then go。

 oh yeah， I guess addition really is just this logical operation。 It's like logical function。😊，Okay。

 referring to the table above， notice how it's a effect logical operation。 When both inputs are 0。

 output 0，0。 When1 is1， output 0，1。 and when both are one， output 1，0， easyasy， Pasy， right。😊，Yeah。

 looks pretty much exactly like that， right？Look。What is this column？What's that column？Yeah。

 now you jumped the gun。But let's say we wanted to like， okay， I， I need to make this。

 How do we do it， Well， we could use a programmable logic array， simpleim， right。

This is a programmable logic array， an array of an gates， an array of or gates。

 There's only one becauses only one different pair of combinations do I care about S。

 I don't need an or gate when there's only one thing going to the output， right？ Remember。

 the point of the or gate was to make it so that you wouldn't have two outputs high on a single line at a time。

If I only ever have one line going out， I don't have to worry about that。 So there's no orgate there。

 I could draw maybe can digital even allow I'm curious。 Can will digital let me to make a one input。

Input bits，1。That it won't。 All right。 I wondered if it would let you and it would just do nothing。

 really， but。You could just same line that's， yeah， that's what it would be。 Yeah。

 I guess I could have done that。 Yeah， but that would have been rather silly anyways， look。

Every possible combination， off， off， on， off， off， on， on， on。 This would be input 0，0。

 What do I get。Nothing is out， nothing is high， right， zero。So this line here goes nowhere。

 and that's entirely fine。 I only include， you might say， what was the point of including that？

For visual clarity， I think。When I see a01。Go to S。Or， no10， and then a 01。Go to S。

And when they're both on。Turn the carry bit on。There。

 we can brute force this with a programmable logic array， one in doubt， programmable logic array。

Learn to love them。 They're fantastic。However。As already pointed out。

 if you pay special attention to weight。That's just and， and that's just exclusive or。

If you pay special attention to that， you'll notice we could just do exactly that。Take the inputs。

 exclusive of of them together。 That's your sum。And if they're both high and。You get your carry bit。

 Easy， peasy。 So what did I say here， Programmableologicalries are sufficient。 However。

 it's kind of like a brute force solution。 Nothing wrong with it。 But， you know， at this stage。

 you're always kind of left going like。Can we do better， you know， brute force。

's kind of ham fisting a solution， right？Is it possible to。

 it is possible to greatly simplify the circuit and use less gates transistors。

 which is always a good optimization。 It's funny because when we're writing code。

 we think about optimization。 If you're an engineer who's building something like this physically。

 Yeah， you might want to reduce the number of transistors， your design needs and transistors。

 you know， like the gates， right。😊，So this is something that we should be aware of。

This is going to be an engineering consideration。referringferring to the above table。

 notice that the S is only one when either the inputs are1。 That's just X or。C is one。

 only one both inputs are one。 That's just and。Few basic gates。 XO is a fancy gate fine。

 but it's still relatively simple operation we're all pretty familiar with。So in other words。

 instead of using five gates for the programmable logic rate， which again， I know we can be like。

 well， we don't really need this gate。Fine， we can reduce the number of gates， but still。

Instead of needing a programm ofable logic array， we could reduce it to needing only two gates。

And below is a special configuration is a typical configuration that you would see of what we call a half adder。

And for the fun of it， let's see it in action。Is that a question or you just scratching cool up arithmetic？

Half outer。Cool， cool， cool， right， So one。Wan。Allright， cool。 And I've got the tests there。

 if you really want to。at it， right， It's just that truth table。Okay， go。Oh。Guo。

Any questions about this half adder thing。It's called a half ater for a reason， because。

This can only ever add two bits together。Right。Adding two，1 bit numbers together。 Okay， great。

 What if I have two， two bit numbers I want to add together。Well， we've got of got a problem， right。

 like。Because like the carry， right， I need the carry needs like。Here's what I mean。 If I go here。

 let's say， okay， let's take this design， right。If I do that， right， and you're like， well。

 let's do two， right， let's。If we want to add two two bit numbers together， well。

This carry needs to like。Be able to be fed back in somehow。To the sum of the next bit。Right？Like。10。

0，1，10，01。If I do 1，1 OK0， there's the carry， but I need to include the carry。Like this carry here。

 assuming this is the least significant bit this one。And we do the addition。 I've got a carry。

 I need to include this carry bit in the addition of these ones。 You'll useci for that。

What do you mean sociivity you love。Maybe we do have to add three things together。 Okay。

 I see what you mean。 Yeah， you'll see in a second how we do it。So， yeah， we got a bit of a problem。

 It's a half ater。Because it can't really do the full edition。' we're getting there。

But this is the idea of a half adder。Yeah， unfortunately。

 half aters is only capable of adding two1 bit numbers together to add with more bits。

 One may be tempted to chain half aters together。 but like we were just saying。

We have no way to address that carry bit。 Think about regular base 10 edition。

 If the sum of  one digit is greater than 10， the really is greater than or equal to 10。

 The value is carried over and included in the sum of the next digit， right。7 plus。Our 77 plus。20。4。

 right， well， that's a one。But we have to carry this and do 7 plus 2 plus  one。we got it。

there's the problem。And this is a problem。 the sum of one digit is greater than or equal to 10。

 right， we have to carry over。So thus， the half adder must be modified in some way to incorporate。

An input of a carry bit。Into like the next significant bit as we go。

So this is where a full adder comes in。 A full adder is a circuit designed to add binary numbers of arbitrary size。

Now， the full ladder itself。Like when you think of like the， the。

 the like logical unit of a full adder， it will only ever add2 bits together。

 but we can chain them together。 It scale such that we can add arbitrary。

 these arbitrary sized binary numbers together。But each unit will only ever add two number， like two。

 one bit numbers the other， but we can scale it。😡，So the idea is the same as a half ater。

 They provide way， but they provide a way to input a carry bit into the。

 to be accounted for in the next bits sum， the next significant bit sum。Below is that table。

 So before we start thinking about what the design is。

 let's think about what would this table look like。 Okay， so here I have A And B。

And let's ignore the， I guess we're not going to ignore the carry bit。

Let's just think about this in terms of the logical operation。 Okay， not the arithmetic。

 the logical operation。 Yes， it's exactly the same thing， but I think it might help， so。If we see 0。

0，0， well， carry and sum is zero。0，01。 so we see a carry bit。 Well， that's 0 and one， right？0，1，0，0。

1，0，1，1。 Well， we got to head set to carry a bit high，0。1，0，0，0，1，1，0，1，1，0。 So so far， you know。

 pretty normal， right， whenever we have two bits high， we increase the carry bit。

But the special thing here is when we see 1，1，1。 When we have three ones， what do we do， Well。

1 plus 1 plus1， think about it，1，1。 And we have a carry bit coming in。😊，Okay， well， that's three。ok。

That's three。Right。Right。It would work the same way with decimal。😡，Right？7 plus 2 plus 1。 That's 10。

Right， you just， it's just what， what it is。 And you， you， you know。Now， mind you here。

 it's entirely possible that well， that carry bit may have been thrown to some other bit。

That may or may not be here， right， If there's no bit there， it's a 0， right。

And then we would just add it down to here。I'm seeing scrunched faces。嗯。one。是在那边做。This 110。Well。

 what is 1 plus 1 plus0？😡，2， so0，1， like the carry bits high。Right， it's the same as 0，1。

1 all I really matters is whenever there's 2 bits that are high。one。least two2。3。1，1， yeah。

It's carry high sum0， right。number。Other questions， thoughts， concerns， comments， anything。

 Have a look at this。 Don't think about the design right now of the circuit。 Just think about。

 is that， does that make sense， Is that that is the definition of the logical operation。 Okay。

 if that's true， does that correspond to the actual arithmetic， And I'm pretty sure it does。So again。

 observe each input。Independently， you find the pattern。So input each output independently， Right。

 So what's the pattern here。Well， like you said， some seems to be when there is an odd number。Of。

Inputs， like high inputs， we output a one when it's an even number of inputs we output is 0。

And if you remember， actually， that's what like a multi input exclusive or does。

So that's kind of nice to know。 Now， we're not gonna use a multi input exclusive or。

 We're still gonna use exclusive os， though。 But when you chain exclusive os together。

 it does that like parity check。 the like even odd thing。😊，And then， Carrie is。呃。

twoIf B is high and C is high， or if A is high and C is high， or if A is high and B is high。

 it looks like。Or A is high， B is high， and C is high。 I guess's a lot。Right。

That's when the carryout is high。 So there' some an's and or's going on。 let's think about this。

 right， So， so S is only high when three of the inputs are， when1 or three of the inputs are one。

 when an odd number of inputs are high。 Again， this is exclusive or。And C。

Is one when any combination of two or more input bits are one。 So A And B are both one。 A and C are1。

 B and C is one， or A， B and C are one。Okay。Answing to those good。Yeah， and and and and。

 But there's like or's between each of these things。 So， okay， and and and and or。

 And we just have to connect the dots then。 Now， that might feel like a lot。

 But if you really slow down。And take the time and say， what is that like what does it mean。

 like what needs to be true for this to be the case and look for that generalization。

 like we just did right here。😡，There's no magic to it other than that。

If you find out what it means like logically， then you just build it。Now。

 C O can be simplified to check if A and B are both one or if the sum of A and B is1 and C N is one。

 So we're actually going to simplify this circuit。Even more。

 So we could have hacked it together with a programmable logic array。Which did I do that？Discard。

Half outer with PLA， okay， I did not。So we could do and and and and and or them together。

 but we can actually simplify it to if A and B are both one。

Or if the sum of A And B is one and C is1。which would also yes， which is still doing the same thing。

 it's just a little simpler， right， again， optimizing the number of gates。😡，So， here we go。All right。

We're chaining those Xors together。For the S。When you do this， it's that even odd parity check。

And then what are we doing， we're checking if A and B are both one， that's the A， that one。

Or if the sum of A And B is one and C is1。 So the sum of A And B is this one。And C is one。

We add them and we're just checking， well， either of these cases than we see out。

This is our full adder。Learn to love them。And this right here is like。Look， we created RAM。

With sequential logic circuits， but at the end of the day。I'm not saying they were easy。

 but the designs are simple。We can store it now we can perform arithmetic。And I mean。

 being able to just do some number crunching。That's what your computers do。So。

We now have a way to like， do some number crunching and store data。It's unbelievable。Right。

So this is a full adder。And for the sake of demonstration， let's discard。for咩啊。Nope， no。

 don't look at this yet， no。There， full ladder， right？Just let's make sure it makes sense， one。1。Wan。

Y。Yeah。And then finally， okay， I shouldn't。Yeah。All the input， there we go， cool。Right。

 was that a question back there。No， okay， cool。So， okay， I was talking about chaining them together。

 Well， this still only adds21 B numbers together。Kind of because we have that carry in。

 But if I want to start doing more。All I really have to do is like。Take this。Taste。😔，Come on。

And then instead of having to carry out here， because I don't really give it like。

 I don't care about that。Really， what I want to do is。Like。😔，There。喂。There。 And then， okay。

 let's make this so nicer。L。Now， I mean， let's see if that'll do the trick， right， so。Let's add。1，0。

And 1，1 together。 So let's add 2 and 3 together， so。Let's pretend we've got okay，1，0 and 1，1。

 So this will be input A， input B， And this is the least significant bit， most significant bit。

 What should the answer be。0。01， right？Is that right， no？Why did I there？Z plus1 is zero， everybody。

There， that's better， four plus one，5， right， two and 3 makes sense。That might be too high。

 could you see that yeah？RightSo let's see。 So I'm saying a is。1，0， so。1，0 and B is 1，1。1，1。

 there's no carry in for the least significant bit。 Then we go， okay。1，0，1。1，0，1， right， This one。

 this is the carryout。This is the。This S is the middle1。 Obviously， it's the 0。

 And then the top one is the least significant。And if you want to keep changing these。

 you just keep going and my goodness we are way past time。Anyways， hopefully you had some fun。



![](img/b4f0eda242db32e37e2e81a7390e30ae_5.png)