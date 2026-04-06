# 【全集】圣弗朗西斯泽维尔大学-计算机组成原理-中英字幕-1080P-p24-Lecture-24---指令集--BV1iNwQzZEff_p24-

I believe we basically ended on the instruction register， right， We've got instructions。



![](img/0011d9c0e07cbe320f3f0cc658534594_1.png)

That。Well， first， we talked a little bit about the fetch cycle and the instruction register， right。

 so the program counter knows。Which address the next instruction is on。

 So we get the value from the program counter， put into the address register so the address register can tell Ram which address to look at。

 We get the value from Ram put in the instruction register。 That was the fetch cycle。 Oh。

 and increment the program counter。So we need to get the instruction。

 And no matter what instruction we're doing， we got to fetch it first。 It doesn't matter。

 We need to get it with our design。So it's in the instruction register。



![](img/0011d9c0e07cbe320f3f0cc658534594_3.png)

Within the instruction register， which is right here， I've put it here。

You'll notice that we split the by in half， the least significant four bits get padted with zeros and goes back to。

Gets back， goes back to。Should it be。😔，What zeros。I do it with ones。So， unrelated thing。

Pow with zero is put it back on the bus。 This would be like the opera end。

 the least significant four bits， the opera end， right。

 so that would be like go load data from this memory address。

 The memory address goes back to the bus， and we can put it back into the address register to reference the memory address of where the data we want is。

But the most significant four bits are still hanging out right here， and they still need to be like。

 decoded。Because I have an instruction which is going to be represented by a bit pattern。

 we have 16 unique bit patterns， four bits。That will specify one of。

Some number of instructions we're going to make where we have a total of a maximum number of 16 we can make。

 and that bit pattern， if the bit pattern is like load 0，0，0，1。That bid pattern。

 as we were discussing， has to mean。

![](img/0011d9c0e07cbe320f3f0cc658534594_5.png)

In this particular case， it's not included here because we hadn't talked about the instruction Reg yet。

 but basically instruction register out， add just register in。Then ram out AN。

So that bit pattern needs to tell the computer to do these two steps somehow。

Doing the one step isn't too bad， right， Like， how on earth can we do the one step well。

It's just a bit pattern。 We need to map like in this case。

 imagine load only really required one microcode step。 So ignore this second line here。

If we needed to map some bit pattern to another bit pattern。😡。

We could use a programmable logic array or a lookup table， pretty easy， right。

 it's just a dictionary map this to that。So we could do that。

 But there's a bit of a problem here because it actually needs to reference。

 like we need multiple pieces of information。 So there's a little bit of a peculiarity to this that we have to deal with。

 But don't worry， it's actually somewhat straightforward to address。 But， you know。

 be aware of the or the the problem here， let's say。



![](img/0011d9c0e07cbe320f3f0cc658534594_7.png)

And then we also talked about fetch and how fetch itself actually takes two instructions。

 So somehow the computer needs to be able to do these two steps to get the fetch。

Regardless of the instruction it is， we have to get the instruction first before we can do anything about it。



![](img/0011d9c0e07cbe320f3f0cc658534594_9.png)

![](img/0011d9c0e07cbe320f3f0cc658534594_10.png)

![](img/0011d9c0e07cbe320f3f0cc658534594_11.png)

And then we have the instruction register added to the system。

 Do we have any questions about this right here？

![](img/0011d9c0e07cbe320f3f0cc658534594_13.png)

Control signals are still there。 We just have this instruction register。



![](img/0011d9c0e07cbe320f3f0cc658534594_15.png)

Any questions， thoughts， concerns， comments， anything？



![](img/0011d9c0e07cbe320f3f0cc658534594_17.png)

All right， so。

![](img/0011d9c0e07cbe320f3f0cc658534594_19.png)

Really， if you think of the load。Instruction， whatever bit pattern it is。

 it needs to really decode to these four steps now。It's， it's a bit， there's a bit of。

 a funny thing here， though， because no matter what instruction we got to do， we got to fetch it。

 So address in program counter out， Ram out。Program counter enableable an instruction in。

Those two steps。 But how would the system know to do fetch for an instruction it doesn't even have yet。

Because at this point， there's no like not until this instruction is done。

 not until this microcode step is done。😡，Is the instruction actually in the instruction register？

There's no instruction in the instruction register until we get to this part。

 So how on earth could it know to do this， How can these two steps be a part of that instruction。

But we'll come back to this particular problem， but once the instructions in the instruction register address in。

Instruction out。Ram out AN。There's the four steps for loading into a。

 fetch the instruction then actually do what the instruction wants。😡。

I'll give you a little bit of a spoiler on how on earth does it know how to fetch every instruction。

 every single instruction we're going to put into our system is going to start with these two things。

So let's say the instruction before。Was some other instruction。Well。

 the first two steps of that other instruction is actually going to be the same thing。

 so it doesn't really matter， no matter what， no matter what the instruction is this is going to happen。

So the fact that like load A might not actually be in the instruction register， like the。

 the actual instruction we want to perform might not actually be in the instruction register yet。

 Whatever is in the instruction register， the first two steps would always be fetch anyways， but。

We'll talk about that in more detail if that kind of left you scratch in your head。



![](img/0011d9c0e07cbe320f3f0cc658534594_21.png)

So going back to that overall design， we have everything else。

 but what we've added now is that instruction register。Any questions about what we see here？



![](img/0011d9c0e07cbe320f3f0cc658534594_23.png)

So that's all well and good。Okay， we talked a lot about instructions and we used that load instruction a lot。

 load into A from RAM。What instructions do we actually want our system to be able to do。

 I suppose there's two there's multiple parts of this question is。

 what can our system do and what do we want it to do And how are we gonna do those things， Like。

 what do we， what do we mean when we say， load something into a， Like， what do we really mean。

If I were to like， look， our system can add， so presumably we were going to have an ad instruction。

 like we talked about in lab yesterday。That ad， what does ad do， How should it work？

So these are questions we have to ask and answer。😡，Okay， so the instruction set。

 this is a well definedfin term， instruction set。 you go find any processor。

 you will find an instruction set for your processor。

An instruction set is a collection of instructions that you can actually execute on the specific hardware。

 like， for example， loading data from RA into Reg A， our hardware can do that。

 This can be in in our our instruction set。Our hardware does not have the ability to multiply。

 The hardware doesn't have the ability to multiply。So I can't have an instruction to say multiply。

 at least in hardware。 now， we'll be able to make multiplication happen in software。

 but there's no hardware for it。 And there's always like a tradeoff like that type of stuff。



![](img/0011d9c0e07cbe320f3f0cc658534594_25.png)

So consider the type of functionality we want a typical computer to be able to do， right。

 We've all used computers。 We all have written code so far。 What do they do， Well。

 we want to be able to move data around access， read， write data。 We want to do some arithmetic。

 right， maybe some Boolean stuff。 We want to be able to output data。 We like loops， Con。

 make decisions。 These are all like our basic building block blocks of the programs。 We write。

 regardless of the programming language。 So our system needs to be able to actually do this type of stuff。

😊，So。Like I said before， though， we only have 4 bits。

 meaning we can only have a total of 16 unique instructions， which is a limited instruction set， but。

As we will see， technically， this will be a touring complete computer。 So even though it's a limited。

 there's constraints on the system， but computationally， it can do whatever we want eventually。

So each of these in 16 instructions that we're gonna write will have a unique bit pattern identifying it。

 right， If we have 16 unique things， we need to be able to uniquely identify it with a bit pattern。

 right， That's why we can only have 16。 We have 4 bits only。 So there's only 16 unique。



![](img/0011d9c0e07cbe320f3f0cc658534594_27.png)

![](img/0011d9c0e07cbe320f3f0cc658534594_28.png)

Bit patterns of four bits。So the specific instructions， this is a big deal。

 The specific instructions that we want our computer to have is designed and chosen by us。

 We designed the hardware， and now we can decide what instructions we want the hardware to be able to do。

 assuming it can do it。 We get to invent this。A lot of people at this stage like to ask the question。

Well， like， well， now what， you tell me， it's up to you。 We're gonna make decisions together。

 Don't get me wrong。 But if one we're designing this， it's entirely up to you。 What's the right one。

 It know。 What do you want it to do。So below， I'm going to discuss 13 instructions。Okay。

 so it does leave room for， if we have 16。 It does leave room for。For three more。

 if we really wanted to add more in the future or something。

 And I also want to be clear that like like okay， look， I picked these 13。

I spent some time thinking about these 13， and。The 13 I've chosen I picked because one。

 it's a small number of instructions while still providing a nice's breadth of functionality。

It minimizes the amount of Ram required。 Like， I made an attempt to minimize the amount of Ram required to describe a program。

If you make your instructions too specific， you need more instructions to solve a problem。

 which takes up more RA。 We only have 16 bys， you know。

 so we've got constraints that we need to be aware of。

 and it also I picked them such that it minimizes the number of clock cycles or microcode steps that we needed instruction to take right。

 remember how we saw like， okay， there was four。But。

I could have more sophisticated programs or instructions that might take more microcode steps。

 which would take up less RA。But now I'm using extra clock cycles， which is slow。

 So there's always a balancing game。 This is an engineering design problem， okay。😊，To be clear。

This is， I could have picked anything my hardware could do。

And this was my motivation for picking what I picked。

 But that is not to say that what I picked is necessarily a really good instruction set。 In fact。

 there are things about the instruction set that I think is kind of cheesy and lame。But。It's what I。

 it's what I picked， okay。嗯。And that's also how I'm doing these instructions。

 like what each instruction really means for the system。Was just picked by me。

 but it's not necessarily。The great idea。 And I will explain what I mean with the specific example。

 as we go。

![](img/0011d9c0e07cbe320f3f0cc658534594_30.png)

So these further， these 3，13 instructions may be changed at a later time by the designers。

 That's just it， too。 Once we pick these instructions， especially with how we're designing it。

 we're gonna to use a lookup table to like map instruction to the microcodes。

It becomes pretty easy to change what an instruction can mean by just updating the lookup table。

If we built it like physically with hardware， imagine making like a physical programm of a logical right。

 and then you need to go change it so it des that's a little bit more tedious right。

 but a lookup table is a little bit easier to manipulate。So。Yeah， we can change these things out。

One may discover that certain instructions are effectively redundant or entirely unnecessary， right。

 So if I only have 16 instructions and one of them is kind of useless， then well get rid of it。

 It frees up another room for another new instruction。 That might be more helpful。

 We also might want to refine the instruction set。And maybe we find different and useful instructions to be included later on。

 just， okay， the process of refining the instruction set is a form of optimization for computational systems in general。

 People are paid big bucks。 I mean， I don't know anymore。 I assume they still are。

 but I know you go back a couple decades， like microcode optimization and this type of stuff was a big deal。

 I'm pretty sure the guy that invented Java started their career doing like microcode optimization。

 which was pretty neat。I could be wrong。

![](img/0011d9c0e07cbe320f3f0cc658534594_32.png)

But either way， it was a pretty big deal job。 I'm sure it still is in the industry。

 just I'm not as aware of it。

![](img/0011d9c0e07cbe320f3f0cc658534594_34.png)

How each instructions bit pattern ultimately manages the control logic of the system will be discussed later。

 It's going to be a lookup table。And here， the only the instructions。

 along with their bit patterns are going to be presented。

 So all I'm going to do right here is to tell you the 13 instructions。

That we're going to include in our system。Like what we want to do。

 how we do that we'll discuss later。 But everything I'm about to show you is the instructions that we will be adding to the system。

 things that our system can do。And then later， we're gonna to see。

 how do we actually make the system do these things， Okay， okay。



![](img/0011d9c0e07cbe320f3f0cc658534594_36.png)

So what are the 13 instructions， Well， here we go。The first instruction， bit pattern 0，0，0，0。

 That's the opera end。In he it's the zero。And I'm going to call it No op， N OO P。

It's common for No op。 I've also included like， okay， so there's the four bit bit pattern。

 a hex the hex value of that bit pattern， so 0 through F。

I'm also including these like four character like labels here。 That's just for ease for later。 Okay。

 But what does it mean， That's no operation。Yeah。Yep， they're there。 There's several no ops。 Yep。

 I know that's cause I only have 13 instructions and I need to fill all 16。

 So I'll just make the three here that we're not using also no ops。 I know it sounds like， well。

 that's。It's 16 instructions， but you have four no ops。

 Well I only really want one no op and the other no ops are just like， just don't do anything。

Like they're not set yet， undefined， whatever。No operation。 That is going to be something that says。

 like do nothing。That might sound silly， but we'll come back to that in a moment。

 Then we're going to have load a from Ram。So load into register a some value at some specific memory address。

 And then I have load a direct。 That's going to be load into a some specific value。

 So there's a difference between these two instructions。 One is load data into Ram。 or sorry。

 load data into a from Ram。And the Ram address is the opera end。 This one will be load data into a。

 where the opera end is the data， however。What， how big can the number be if I'm loading into a。

From Ram。The question must be unclear。I specify a RAM address how much data is stored in an individual RAM address。

8ight bits。Which means I can have 0 to 2，55， right， or 0 to Yeah，0 to 2，55。

 But if I'm loading a direct， I only have4 bits to represent the data。 So load a direct is handy。

 but I can only load a value up to like 15。So that's a little bit of a peculiarity。

 But this is also nice。 And we'll talk about this in a moment。😊，Load B from Ram， load B direct。 Okay。

 save A， save B。 These are save from A to Ram at a specific Ram address。Then we have add。A， B， A， D。

 A B， add B to A。 Okay， this is effectively a plus equals B。Okay， so what this says is。

Take the value from the A register and the B register。

 add them together and put the result back into the A register。 So it overwrites what's in A。😡。



![](img/0011d9c0e07cbe320f3f0cc658534594_38.png)

We're going to talk about each instruction in a little bit more detail below， don't worry。Subtract。

 same idea， but subtract。 Then we have jump A， JM， jump always。Okay。No op， no op， No op。

 These are the three undefined。嗯。I only had 13 instructions。 We could have 16。 So this is the 14th。

15th and 16th。 They're just not defined yet。 I'm leaving them blank because I'm leaving them blank。

 They're effectively no ops， so I'm calling them no ops。And then we have two outputs out U and out S。

 Remember how we can output a signed or unsigned number， right？ So output U is output unsed integer。

 and output S output signed integer。 And then finally， we have halt， which means stop。Okay。

 there we go。 So let's talk a little bit about each of these instructions。 No up。

 It's an instruction that will take a no number of clock cycles， but ultimately means do nothing。

This might seem rather ridiculous， but there are some nice。

 practical reasons for having this operation。 For our system specifically。

 it really is effective as a time delay， right， If I know it takes4 clock cycles， I can be like。

 okay， well， I want to leave this this value on the display。

 like imagine I'm constantly updating the value on display。 But I。

 but like if if the program's running so fast， the output might be going like you can't see So maybe you need a little bit of a delay。

 a no off might be a nice thing for something like that。 a predictable known number of clock cycles。

 you can kind of calculate how long itll take right， if my system's running at 100 Hz。😊，Okay。

 that gives me how much time between， right。 So that's the idea。Load a from Ram。

 load data from register A from some specific Ram address。

 The4 bit opera here specifies the memory address to load from。

 So consider the full 8 bit instruction 0，0，0，1。 And then y， why， why， why。 That's why， why， why。

 why is just the opera。 The memory address。 So the operator 0，0，0，1 means load a from Ram。

 And the y is the memory address。😊。

![](img/0011d9c0e07cbe320f3f0cc658534594_40.png)

Now， the higher level microcode steps would be as follows。Output the opera end。

 We've already talked about this one， right， Output the opera end， the memory address。

From the instruction register and put in the address register。

 and then output the value from the RA and put into the A Reg A。Yeah， that's low A from Ram。

Then we have load a direct， the four bits specify the data to be loaded。

The other one specified the Ram address of the data。And this one specifies the data。

What's nice about this？Though， like we just said。There is a， a problem， I guess。

 with this one where when you love from Ram。You get a full eight bit number you can put into register A。

But when you load direct， you can only ever have a four bit number put directly into a。

Which is kind of garbage， right， Only 16 numbers I could put in there。 But why is this nice， Well。

 it's not uncommon for programs to load like， to make use of small numbers a lot。 Like。

 imagine you're writing a program to increment。 Well you want to add one。

 addinging one is such a common thing。 It's， it's really nice。 Now， load a from Ram actually takes。😊。

Two memory addresses。To work， you need the memory address of the instruction。

 and you need a memory address containing the data you want to load。Where this one only takes one。

 just the instruction and the small data you want to load。 So this is a nice Ram saving instruction。

There's actually a bit of a。Prob。Okay， I'll finish this。

 and I'm going talk a little bit about a problem with this， actually， though。



![](img/0011d9c0e07cbe320f3f0cc658534594_42.png)

Reduces the number of Ram needed to include the O。 Consider takes two marriage high level microcode steps would be as follows。

 Okay， so here's the microcode steps for this， right， so we've got our fetch。

 and then the output the opera and data from the instruction register and put it in day。 So really。

 this one actually only took。 It takes the two clock cycles of fetch。

 and then one more clock cycle for this。😊，So it actually takes less clock cycles than。Load from Ram。

 load from Ram。 we had to put the operating into the A register。s into the address register。

 Then Ram to a this， I just go straight to a。 I save a clock cycle， too。

 So that's actually kind of cool。 Although our system is gonna take four clock cycles per instruction。

 no matter what。😊，嗯。There's actually a bit of a。

![](img/0011d9c0e07cbe320f3f0cc658534594_44.png)

Something I actually only discovered yesterday。There's actually a bit of a conundrum。

With load A direct。In that。Okay， is the data that I'm using signed or unsigned。 Well， that's。

 that's important for the。That's important for the programmer to keep。In their mind。

Like if I want to load the value， imagine in register。F in my Ram。Register and memory address。

 F and Ram。 I don't think this one works well。I have the value negative  one。RightWell， in H bits。

 what is negative1？1，2，3，4，5，6，7， That's negative 1，2's complement， right， or it's 2，55。

 if you think it's unsigned。 But in two's complement， this is negative 1， right。Now。

 what's negative one in four bits？One， one， one， one， right？Or if it's unsigned， it's 15。

 can you see that？If it's unsigned， that's 15。嗯。If it's， if it's signed， it's。诶。Negative  one， right？

So。If I add one to negative one。What do I get？😡，Well， I get 0，0，0，0，0，0。 Well I get 0，0，0，0，0，0，0，0。

 and then one， this carry bent， But that carry bit disappears and it's gone， which is funny because。

 I mean， the whole magic of how twos complement works in this hardware is the fact that the carry bit disappears。

 right， like1，1，1，1， like the fact that adding  one to 2，55。😊，Gives us 256， but we lose it。😡。

But also adding one to negative one gives a0 because we lose that carry bit right。

 So it's the same thing， right， It's just that funiness of the carry bit。

 which we kind of take advantage of。 This is lost。So who cares？ But with load direct， if you're like。

 I want to load， okay， look， I need to keep track of the data， I'm going to load 15， right。

 So I could say LD A DF or something or 1，1，1，1 to load 15 into the A register， great。😡。

And you could add， and then let's say 15 goes into the A register。 So， okay。

 when I output the opera end here， what actually goes on the bus。0，0，0，0， right。

That goes on the bus why， because I always pad with the zeros。

 so the opera end 15 goes here and I put it into the A register。And if I add one to that。

 what do I get， Well， I get 16， right？Mhm。I get 16 because it's 0，0，0，01， right， I get 16。

 So I get the full8 bit pattern of0，0，0，1，0，0，0，0。But let's say you do it again， I don't know。

 I want to load 15 in there。 I want to load negative 1 into there。That's what I get。

And what happens if I low if I add， because the negative one in  four bits is 1，1，1，1？😡。

If I add one to it， what do I get？😡，If I have negative 1 and I add one to it， what should I get。

 I should get0， I should get 0，0，0，0，0，0，0，0。But I don't。I get0，0，0，1， I get 16。

Why because negative one in8 bits？Is81s， negative one in four bits。Is four ones。

But what actually gets added to the a register，0，0，0，0，1，1，1，1。

 I can never load into a direct a negative number。 I can't。 It can actually only ever be positive。

And that is a limitation of the system， as it is designed。We could do something where like， well。

 somehow maybe I can add some hardware where if。If I'm loading a direct。😡。

And I want it to be negative。 I can pat it with ones because then I need ones to actually go here。

 But if it's not negative， I want it to be zeros。 Look。

 now we're like hacking the hardware for a peculiar case。 At the end of the day。

 this really comes down to a limitation of the system。 We can load a direct。

 but it can only ever be positive numbers。If you're ever dealing with assembly languages。

And you're reading the instruction sets and you come across like these funny rules。 You're like。

 why can't I load a negative number。 That's dumb。 It's because the hardware。 Like。

 I'm using this as an example， But there's gonna to be a lot of peculiarities when dealing with low levelve stuff like that。

 And if you ever like， well， that's stupid， there's a reason why。 And that's the reason why。

 was the problem clear。Like I want to load negative 1。 Well， that's the same bit pattern is 16。

 but the problem is the twos complement， like it's expecting 8 bits。

 and these should have been ones if I wanted to be negative  one。But I can't。This is 15。

 whether it's signed or unsigned。This is different， whether it's signed or unsigned。

 It's either 255 or negative 1。 but this， it doesn't make a difference。

 And as far as the system's concerned， it got the number 0，0，0，0，1，1，1，1。 That's 15。

 There's no negative 1 there。 It can't be。So this is a bit of a little bit of a conundrum。

 and I discovered this yesterday where I'm like why isn't it not zero。

 somehowhow I missed this little peculiarity here， but I found it yesterday when I was trying to load negative 1。

 and I'm like， why is negative 1 plus 1，16， That makes no sense。

And I spent some time figuring it out。 and well， shocks。



![](img/0011d9c0e07cbe320f3f0cc658534594_46.png)

So。Funny little thing。Any questions about that， these types of things I always find kind of interesting。

 It's not even like curses。 Like， obviously， like， I guess that limitation is kind of lame。

But it's always kind of funny to see like， oh， that's interesting。 How like with how it was designed。

 this limitation exists。It is what it is。

![](img/0011d9c0e07cbe320f3f0cc658534594_48.png)

Alright。So the instructions， load a， load direct。 Okay， load the B And D ones are the same。

 but for register B， save A， Okay， the4 bit in the opera and specify the Ram address to save two。

 So what would the high level like instructions B will after fetch。

 we output the opera into the Ram to memory address register， which the memory address。

 And then we put the value from A into Ram。Sa B， saying the same thing。 Now， a adding。

 this is one where we really actually have several possible ways we could do this ad。

 I designed it to work this way because I think it's going to reduce。 I think in general。

 it reduces the number of instructions。 I could have added maybe two versions of the ad。

 I don't know， but。What do I want ad to do， The way I'm designing my ad is take the value from the adder。

 which has always got the sum of A And B， right？ It always has those values there。

So I don't need to specifically say， add。 I just need to say， like， okay。

 output what the adder is saying， right， But where do I put that。Where do I put it here， I'm saying。

 add a B。I'm going to take the result and put it back into A。😡，So it overwrites the a register。 Now。

 this design， by the way， is a common design in architecture like this。 It's called an accumulator。

All right， in fact。And often these registers are called A because they're accumulators。

 a accumulator， but I've also a double duty， whatever。So it's an accumulator。

 It's where you put like， like a result of something that's maybe in the process of being worked with。

 But anyways。 So it's an accumulator。But anyways。This instruction doesn't take an opera end because it doesn't need to specify anything。

 It just， what does it need to do， output some from the ALU and put it into the A register。

 But this overwrites whatever was in the A register。Be aware of that。But that's fine。

 if we really need the value that was in the A register before we we could save the value from the A register to Ram。

 then overwrite it， and then retrieve it whatever。 we can do that。But that's how I designed it。 Now。

 I spent a lot of time going like。How should this actually work though？You know。Should I。

Should add A B actually take an operaand where it takes the sum， and then we save the result to RAM？

😡，The specified memory address。To be very clear。We could make that instruction。In fact。

 we have three open spots。 Maybe I can make another ad that takes an operaand where it says a plus B。

 but store the sum in this memory address。 And if that's what we wanted。

 all we would have to do is first put that value in the address register， then output to the RA。😡。

That's it。That's it。 So we could do that。 Our hardware is entirely capable of doing that instruction。

 but I didn't do it here。Some are different， same idea， it doesn't take an opera and。

 it overwrites what's an A。I could have made it such that it saves to Ram。 In fact。

 I also have the room such that I can make another different， another like subtract。 I said some。

 I meant subtract。I could make a different one that would save du Ram。 I could do that。

 so I could have two versions of a， just like I had two versions of A or load load into A and load into B。

 I could do that。😡，But I just， I didn't。 Why。 I dont know。

 I I think this is like a pretty good design， but maybe I'm wrong。

 Maybe we should update the instruction set such that No， no， it's don't overwride。 I save it to Ram。

And then if you need it， go get it from RA。Any questions about that， this is a pretty big concept。

This is really getting into like， when I say add， what do I mean。

What should the hardware do when I say add here I overwrite a。 Was that a good idea。

 Maybe I should save the。Save it。 Maybe why not put it in the B register。

 Why not take a plus B and put it into B， right？ Why not A plus B put it in the Ram， Sure， whatever。

 Like we could do that， right， Maybe I should have one where I take the sum and immediately output it to the output register。

 I could do that。😡，So it all comes down to do I， what like。

 how specific do I want the instructions that can reduce the total number of instructions I for a program。

 but it needs to be general enough that like these instructions aren't useless most of the time。

 There's always a trade off that we have to figure out。

 And I am not saying that what I have here is even a good instruction set。 It's sufficient。

 But maybe we can have a way better  one。 I don't know。It's so constrained。

 We have to really think about these things。Like， think about it。

 Imagine you write programs like if your system is designed where you're gonna be doing a lot of additions and then outputting the result a lot。

 it's probably smart to have an instruction that says， okay。

 add an output where it's like one instruction will calculate the sum and put it in the output register。

That makes sense。😡，Right？Becauseuse as of now， we didn't see。

 But there's going be an instruction that， you know。

 output the value at a specific output register at a specific memory address， right？ So as of now。

 what I would have to do。Based on how I've designed this is。Put a value into A， Put a value into B。

Add， it overwrdes A， save A， so the instructions would be okay。😡，Load A， LD， A， LD B， add。

 I'm not using the proper tags， but whatever add， save。A， and then out。The value， right， So load a。

 like 1，1， A， Okay， we add save to like F and then output F， right， So this would say。

Load one into A， load1 into B， add the result that goes back into A， save A to memory address F。

 output F， right？Okay， whatever， one， two， three， four， five instructions， cool， whatever。

That fits into 16 B。 fine。 But， if I'm doing this a bunch。

 I'm going run out of bys pretty fast and Ram。Actually， I suppose this takes 1，2，3，4，5。

6 by because we also use F as a place to store data， right。So the last memory address is actually。

 it can't be used for an instruction， it stores data， right？But if I'm doing this so often。

And I'm designing the hardware。 So let's say I'm designing a robot that needs to add and always output a value。

 We'll make a single instruction to do maybe these three things where a just immediately bypasses saving the result from A and putting it into an output right。

 What if we just say add immediately throws it to the output register。

We can replace three instructions with one。And if that's what your system is doing。

 do that if you're like you are designing your system。

 And if that makes using your system way more efficient， great。 But as of now。

 this takes four clock cycles， This takes four clock cycles。 this will take four clock cycles。

For fetch and doing it， fetch and doing it， fetch and doing it。

 I realize a only actually takes three， but it's going to have a wasted clock cycle。 we'll see。

But if I could replace that， like I couldn't do all those steps in far less clock cycles if I made a different instruction to do something more specific for what I need。

😡，For us， we want this to be a more general purpose computer where're like， well。

 you're not necessarily going to be outputting the result all the time。

 So let's not waste one of those very valuable spots for an instruction。

 those 16 instructions we can have。 I'm not going to waste for such a specific instruction。😡，Yeah。

 it's valuable in specific cases。So we can make the hardware do it。

 or we can do it in software with additional steps。😡，Always a trade off。Is that clear。

 I hope my point is clear。😡，嗯嗯。And another thing， too， is like， look， you may。

 you might not really have noticed yet， right， but like the value of the B register is perhaps like。



![](img/0011d9c0e07cbe320f3f0cc658534594_50.png)

You even note， okay， the original simpleest possible design。

 we can only have our input into the B register， we can never output from the B register。😡，Right？Why。

 well， look。You might say having more registers to I O is great。 Like more hands to be working with。

 right， move your data around。 I'm gonna to store it and be temporarily while I'm doing something else。

 You're right， but I also have Ram that I can write to to do the same thing。

 If I need to temporarily store data， It doesn't necessarily need to be in a register。

 It could be in Ram。😊，Right。In fact， it really seems like B， the only purpose B really has。

Is for adding and subtracting， for having a second value for adding and subtracting。

So what I could do is entirely eliminate the ability to load。And save data from B to and from B。

 I can eliminate those instructions entirely。 That would save me three instructions， right。

 I don't need to load from Ram， direct or。A save B。Because I don't really need it。But my ad。

What ad could do and subtract similarly is， they could say， okay， add a value in a。

 I could say add the value in this memory address to a。 And what would that mean。

 Lo the memory address to the address register。 output it from that address to B。

 The hardware could still do it。 I just don't have an instruction for it。

 Take the result and put it back in the A。Again， what these instructions are。

 how we want our system to work entirely up to us entirely。😡，We inventedvent it。

Is that a better version， maybe I don't know。It really depends。

 and it depends on what this thing is supposed to do。This is a general purpose system。

 so I'm going to try to make it as general purpose as possible。But。

If you've got a design in mind for a specific use case， use that。

Exploit what you know about the problem you're solving to make the system better designed。

It's always an engineering problem and there's always trade offs。 What's better than the other。

At a high thousand foot view， it doesn't really matter。

The devil's in the details of what you're doing， though。And that right there。

 like that like flexibility and magic， I think is so cool。Like， we get to do。 Like。

 what do we want it to mean。 I don't know。 What's good for my system。

 And then thinking of that type of optimization， like。

 we've all thought about it how to optimize our code before。 Now， we're thinking of like。

 how do we optimize our hardware。How do we optimize the micro codes for our。

 How do we optimize what the instruction set should be to make programming easier， Like。

 these are new things to optimize， which I think is so cool， especially because it's so low level。😊。



![](img/0011d9c0e07cbe320f3f0cc658534594_52.png)

What time we got， oh， we got plenty of time。

![](img/0011d9c0e07cbe320f3f0cc658534594_54.png)

So， yeah， the ad A and ad B。 Now we have jump。 Ju is gonna be handy for like looping， right？ Now。

 how is jump going to work。

![](img/0011d9c0e07cbe320f3f0cc658534594_56.png)

The trick with so the idea of jump is， okay， imagine I down here， I had like jump。

And I want to jump to zero。This will be like a memory address， a line number effectively。 Okay。

 I see you can't see。 There's， there's a jump is 0。Okay， so what I would want to happen here is。

Put one in a， ohh， no， let's say。Jump one or one， two，ooh， this is actually a fun program。

Think about what this program would mean。😡，Okay， what are we doing？Load one into A， one into B。

 add it， A becomes what？😡，What's one plus one， Very good。 Save that to F， output F， jump 2。Add。

What's 2 plus one？Three， save it to F。Output F。 So what's output2。Oh no，3 now and so on。 right。

 So this actually would just count。It's a little program。 It'll run forever。

 There's no halt because it's got like an infinite loop here， right， this jump。

 but this jump allows us to。Jump。😡，Now， how is this going to work， though。

 How can we make the system do this， The trick with this is just the program counter。 We can。

 we have a program counter out a program counter enable， which increments。

 And we also have a program counter in。And remember。

 the program counter stores the address of the next instruction the systems should should run。

So when I get down here， the program counter must contain， okay，0，1，2，3，4，5。 Right now。

 the program counter would be5。Right？But what this instruction would do is， okay。

 output the opera end。And input it into the program counter， such that this goes to two。

It finishes fetch cycle。 I'll put the program counter。 Oh， that's true。 to the address register。

 meaning the program counter is effectively here。 and then it will just go。That， forever。Yeah。

So the trick with jump is update the value in the program counter， because the program counter。

Is the next instruction to be run？So jump instruction to a specific memory address。

This sets the program counter of the specific address such that it stores the next instruction to be run。

 The for bit opera end for the instruction specifies the memory address to jump to the address of the instruction to run next。

 right， So the high level microcode is output the opera and address to jump to。

From the instruction register and put it into the program counter。

 So that would be like instruction out program counter in。

 This would be another example of something that really only took three clock cycles。 Again。

 whenever I say3， I'm including， when I say 3 or 4。

 I'm including the two of fetch that just have to be there。

No matter what two clock cycles of every instruction we're ever going to run。Is the fetch？

You may have also thought at this stage if you haven't yet， maybe you will think of it。

 But in case you have thought of it yet， you might be like。

Does the fetch really happen before the instruction runs or you always like or is fetch kind of like happening after every instruction。

 like you run the instruction and then you fetch the next instruction and then it starts to run？

It really is whatever youll want it to be， but you'll see how this is going to work。Oh U。

 this is gonna to be output data， but it's an unsigned integer， meaning it could go up to like 255。

 And there's also gonna be an out S output signed that could be from negative 128 to 127， right。

 So this would be output assigned integer。The only difference between these two things is， okay。

 first of all， what do we， what do we want to do， I want to output the value from some specific memory address。

 I could have made this， output the value of whatever is an A。 I could have made it。

 output the value， whatever stored in B for all I care， right， I could have made an output。

From where a I， I could have done that。 Maybe I could make another instruction。 Again。

 I have three empty spots to add instructions where I have an out where you specify the memory address of the data to output。

 and I could have an out where it's just whatevers an A。

But here I'm outputting from a specific memory address。

 So put the memory address from as from the opera end from the instruction register。

 put that in the address register， and then output from Ram to the output register。



![](img/0011d9c0e07cbe320f3f0cc658534594_58.png)

That's it。 And the output S is the exact same。 The only difference is I also set that sign signal。

 that control signal for that sign。 Remember in the output register。



![](img/0011d9c0e07cbe320f3f0cc658534594_60.png)

![](img/0011d9c0e07cbe320f3f0cc658534594_61.png)

There was the signal here， sign， remember， and that that became that like ninth bit down here。

 which said which block？Of the bit patterns to look at。

I also have to use that sine 1 because it might be a sign。

 So it needs to be represented output wise a little differently。 because remember， this is our。

 our fancy high power GPU， right。

![](img/0011d9c0e07cbe320f3f0cc658534594_63.png)

It's what it is。You know。So outputll put sign， same idea。 And then finally， down here。

 the last instruction we're gonna to have 1，1，1，1。 That's just stop。 right， When the program's done。

 stop。 This will mean。Stop， That's it。It's only going to take one more instruction after the clock。

 after the fetch， and what we do， currently we don't have hardware for this。

 but making hardware for this is shockingly simple。 We all know what this hardware would look like。

 send some signal to turn off the clock。We could do that with like a hand geek， right？

Put the clock signal into an and gate with this signal to control whether or not it it's actually allowed to go through or not。

 We'll add that in the next topic or something。 So halt， there we go now。



![](img/0011d9c0e07cbe320f3f0cc658534594_65.png)

I have this as an activity。 We don't really have time。 but really。

 the question that you should think about before， like between now and tomorrow is like。

What other instructions could be added？What variations of the instructions could be included。

 We kind of talked about this right as we went。 And here's something else。 Like。

 is there anything that our system can't do that we are going to need it to do， because right now。

 our system with these instructions has a giant gap， a huge gap。There's stuff we just can't do。

 which is a problem， it's not turninguring complete。But we're getting there。

 Then we can start to write programs for this system。 But there is a limitation here。

Any questions about what we just saw？So now we're really into the thick of it。 We are。

 we have our hardware。 We can control it to start doing computation。

 And now we've started to talk about like。What like we know we need a way to automatically have the system execute these microcodes to perform instructions。

 so we're defining what the instructions we want。😡，But we need to somehow put this all together。

 how do we go from the instruction to do it？We did it before。

 mainly by toggling all those things and hitting the clock。😡，But how does the system actually do it？



![](img/0011d9c0e07cbe320f3f0cc658534594_67.png)

That's the next big thing that we're going to cover。

 And we're going to talk about that in the control logic。

The control logic is all about how do we manipulate those control signals？Any last questions？

All right， I'll see all later。

![](img/0011d9c0e07cbe320f3f0cc658534594_69.png)