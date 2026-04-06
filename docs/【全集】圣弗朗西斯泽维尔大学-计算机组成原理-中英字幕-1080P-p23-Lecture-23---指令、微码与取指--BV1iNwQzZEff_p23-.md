# 【全集】圣弗朗西斯泽维尔大学-计算机组成原理-中英字幕-1080P-p23-Lecture-23---指令、微码与取指--BV1iNwQzZEff_p23-

All right， where were we last time？嗯嗯。

![](img/d28d899065fe9b5a3a09ea27684bbf55_1.png)

Nope， not there。you want to do that， iterators。Where were we instructions， This is where we were。

 We were talking about instructions。

![](img/d28d899065fe9b5a3a09ea27684bbf55_3.png)

And。We didn't get very far into it。 Basically， the whole point was we have an 8 bit wide data bus。

 and like。And our Ram is bitete addressable， which is great and all， but we can get8 bits out a Ram。

 put it on the bus， and then we have 8 bits to work with。8 B is great when it's data。

 we can have 0 to 2，52，55 like2 and 56 unique values。 That's great。

 But when we started talking about the data， like the， the stuff on the bus not being data。

 We talked about it being like instructions and how we need a way。 like， okay。

 we know how the computer did computation by manipulating the control signals， but we had to do that。

 We want to eliminate our necessity of manipulating the control signals。

 we want the computer to be able to control its own control signals。😊。

So we are going to start writing instructions。And instructions often take operaran， right。

 So I want to like， add， add what or load something into a register。

 load what output something to the output register， output what， right。

 So we need to say output something。 That's the operator， output， opera end。

What the like the argument， the， the parameter， whatever you want to call it for like our function。

 if you think of the operator as a function。We have 8 Bs for both that。 And we decided。

 like we talked about how we do 4 and 4。 We have 4 Bs to specify an operator。

 which means we have 16 unique operators we could have， and then 4 Bs to specify an operaand。

Which means we can specify 16 unique things。Often， like spoiler， often。

 we're going to be referencing Ram addresses with the operator。 So like， load what。

 load the value from this memory address。 Well， we have 160 memory addresses。For bits， it's perfect。

 perfect。And we also talked about how we talked a little bit about microcodes and how。

There are often when we are defiant。When we are saying these are the instructions for our system。

Okay，This is the set of instructions we want。 We get to decide。We pick what they are。

We know we can do a bunch of things by manipulating the control signals。

 But what do we want to do And how do we want to do it。

These are questions we get to answer because we're inventing this。

 I know whenever we're given like a computer， it's like here。

 this is what you can do with the computer。 That's not what we're doing right now。 It's。

 we have our system。 What do we want to do with it。

 We are at the stage where we get to decide what we can do with it and like how we do it。

We're inventing the instructions。 We can make the instructions as specific as we want。

 But when you make them very specific， like。嗯。I'm trying to think of an example。Like， we're still。

 our instructions are going to be very， very， very， very low level， which is good。

 But we want them to have some level of general generalization to add。Hello。

Like we could do more with one instruction。But we also don't want to make it too much because then we lose general generalizability。

 right， it's， it's， it's a fine dance we have to kind of like fit like a happy little medium。

 Ours is gonna be very， ours， our instructions are gonna be very low level。

 But if you think what needs to happen to load data into a register。Think about it。Right。

So if I want to say， think about the steps involved to perform the instruction within the context of our system。

 I want to load data from some memory address。To。So okay。

 consider the instruction of loading data from some memory address into register A。

 Any of the 16 memory addresses could be used in this example。 But let's use 15， right。

 because why not， It doesn't really matter some load of value into register A from some memory address。

 In this example， I'm gonna to use memory address 15。15 or 1，1，1，1 or F。

 depending on what base we're talking。That's what we want to do。 So what are the steps involved。

 Well， I need to first put the memory address。Into the address register。

 And that takes a clock cycle because we need a clock pulse to latch anything into a register。

Once it's in the register。I can then take the data from the register。Sorry。

The data in the register on our little Ity Bity address bus into the Ram。And then from then。

 because now we are addressing or indexing whatever word you want to use。

We are specifying a memory address， then we can output it into Reg A。

 and in order to latch it into Reg A， we need another clock pulse。My point is。This low day。

 very low level， right？ Now， I didn't say I could have made an instruction put this value in the address register。

And that instruction， if that was a whole， nice unit of， of instruction。

That would only take one clock pulse， but。When am I going to want to do that， I'm。

 I'm usually going to want to do that when doing something bigger。 So I combine like load into a。

 Well， that's a step of loading into a。 Do， do you kind of see my point。

 I'm making load into a the process of， what do I want to load into A while I specify a Ram address。

Load into A the value from this address， so I have to put it into the address register。

 then from there I can put it into a that takes two clock pulses。

I could make an instruction in our system that just says put this value in the address register。

But the utility of an instruction， that low level。Really isn't there。😡，It has value， but it。

 it always needs to be accompanied with something else。 Why did we put it in there。 Well。

 to get data out of that address to put it in the memory address， say。

 So I've made it a little bit more。 I've added two steps to micro codes。

The microcodes being the bit patterns for the control signals。

To make the instruction load data from this address into register A， it takes two steps。

I could have made it two separate independent steps。Take the value from Ram。 I can say。

 put this value。I could write an instruction that says， put this value into the address register。

And then I would need a second instruction to say， take the value from the address from Ram。To a。

 I only have 16 instructions， though。 So I need to be very。Disriminatory on what instructions I put。

 I have a very limited number。 So what are the 16 things do I want to do。

 Do I really want to have two instructions， One for put a value into the address register。

When really， it's always a part of another instruction in terms of like， its utility。

II feel like I'm having a hard time explaining this。But do you get my point？Are you sure？No。

I have 16 instructions。What could they be？Well， we're going to talk about what they could be in a moment。

 but I have to be very careful。The instructions would be like put a value into register A。

 put a value into register B， put a value， like add these values， subtract these values。

 output a value， output assigned signed value， store a value。Like。

 we're using up our 16 instructions that we could have pretty quickly。Now。

I could have one instruction。Having the bit pattern like 0，1，0，1， I made that up。 It doesn't matter。

 Whatever it is， it doesn't matter。But some instruction。That one doesn't mean one。

I have some instruction that means put a value， some vow。Into。I just register。 okay。

 And then I could have another instruction that says， put the value 0，1，1，1。 I don't know。

 Put the value from Ram。Into a。Okay。That would be one instruction， two instructions， right？Okay。

 so now I have 14 left， okay， cool。But I know I'm gonna want one for B。

 I'm gonna want to be able to save A， save B， save A。

 like store the value from the A register back in a Ram somewhere。 output a value。

 output assign value， add， subtract。 We're gonna run out of instructions quickly。

 So we need to be very。Careful on what we do。Now， putting a value into the address register is going to be a very common thing that we're going to want to do。

 but think about the instructions we're going to want to do。We're gonna want to load of value into a。

 load of value into B。 Save a value from A， save a value from B。

 put a value into the output register， put a different value in the output。 all of those things。Will。

 by the way， make use of this instruction。So what I could do is say， no， no， no。

How about the instruction for getting a value into the A register really is one instruction that does these two things。

Now I've eliminated one of the 16 possible instructions that I could use， right？

Loading a value into the address register is obviously an important step， but it's so specific。

And it's always used in combination with another instruction that we could just make。

We can generalize a little bit。To say， okay， load into a it just， it takes two steps。

 but we free up room for another instruction。I could try to general。

 I could try to be like add these values or something where it loads of value from to the address register to Ram and then another value into the。

 But suddenly like that's a little too。 We just have to always play this game of what we're gonna make our instructions。

 Do we want them to be so， so， so， so， so specific where we have a lot of control。

 Or do we want to generalize where we don't have as much control。

 but we've got more of like flexibility almost with the use of our That's the idea here。

And you'll notice that by like， this is a more abstract version load into a。 Well。

 what are the steps of that， There are two steps， And those two steps are called the microcodes。

More specifically， that would be the bit patterns。For the control signals。Right。

 the first micro code would be like， okay， I'll the value from。Wherever。The 1，1，1。

1 into the address register。Clock pulse， and then output Ram input A clock pulse。

 Those would be the two microcodes。I think I show you that。Here， exactly。So the first one is。

 I address in。 So wherever that data is coming from， we don't know。But address in。

One microcode and then RA out。AN。Another microco， two steps。 Each step takes one clock pulse。

This means if the instruction is load the value from some memory address into register A。

That instruction actually takes two clock pulses。We get tempted， I think。

 to think like each clock pulse is an instruction。 We could program。

 We could design our system like that。But that's too low level。 Like we， it's really very difficult。

 That would be something like put the value into register A。

 Like that would be like coding at the microcode level。

But we want to combine groups of microcodes to make these like nice units of instructions that we want to do。

All right。We could take it further that like and a high level programming language， like。

 let's say C， right， when you say。B equals a plus B。

That code that you wrote gets converted into this stuff， eventually。

But when I'm talking of the instruction of like load of value to register A。

 there would be a lot of crap like that going on for the simplest instruction in C。Of。

C equals a plus B。Okay， a simple instruction like that。C equals A plus B， think about it。

Think about how you would connect what we're doing in C here， a stupid instruction like this。

What would that mean for a system like the Eap system， Presumably， this would be some memory address。

 This would be another memory address。 This would be another memory。

 So I would need to get the value from the memory address labeled A， put it into some register。

 The memory address labeled B， put into another register。 Add them together。

And then store the result into Ram。 There's actually a lot of steps there， right。

 This was just loading a value in A。 So there'd be a lot of theses。 Now。

 when you have a language like C， you compile it down to stuff that would run on your system。Now。

 if you're talking about a language like Python or or Java， there's a couple of extra steps in there。

 you've compiled a byte code and it runs on a oops， runs on a virtual machine and all that stuff。

 right， But C is a little bit more。It could get you a little closer to your hardware， which is neat。

Anyways。This is even more general， but then of course。

 in a high level language like Pi or Java or C or whatever， you could write functions。

 which are groups of collections like this， and then suddenly you're realizing wow。

 there'd be a lot of individual little clock pulses。😡。

To do something as simple as like a function that you wrote to calculate。

The square root is something I don't know。Point being。More abstract， easier to use。

 but at the end of the day， it needs to get translated down to these microcodes and there's a lot of stuff going on there。

Anyways。The point I'm making。Is microcodes， They're a thing。

 But how many microcodes do we want for our instructions？ Well。

 it really depends what we want our instructions to be。Yeah， yeah。Okay。

 so these two steps put together achieve the instruction of loading the data from a specific RAM address into register A。

The steps， individual， the steps， individual steps， I need to fix that。 The steps。

 individual steps are called microcodes。 These individual steps are called microcodes。

Each of these microcodes takes one clock cycle， these instructions would be like。Yeah， anyways， thus。

 individual instructions may take multiple clock cycles。Any questions about that？Yes。

The advantage would be。You'd really have to stretch。But we could like。We could play the game of。

 do we want？Like， if we were to allow one microcode for each instruction， what can we do if。

 if we said two microcodes for each instruction， What about3。

 we could do even more if we allowed three microcodes per inch like3 clock pulses，4。

 we could do even more。 Like， there's more we can do。But it's always that game of like。

 how precise and specific do you want it。Versus how many instructions do you want to have at your fingertips？

Versus like ease of use and abstraction。 It's always a trade off。 So the advantages。

You have complete control over your system。 If you are programming it at individual microcode level。

 you really do have complete control over everything。 But do we need it， Maybe maybe you do our。

 We're gonna make it。 So it's two microcodes。 really， it's gonna be 4。

 but you'll see that it's two kind of。We're going to have two。

 each instruction that we have can take up to two microcodes which is。With two。

 you could do a lot more。 But， of course， it， there's still limitations。

 but it's still low enough level that you have like complete control over your system。

Like the story goes。Has anyone heard of the game， rollller coaster tycoon。 Yeah。

 So like the story goes like that great game。 But like that game was really like ahead of its time。

 And a lot of it was because like a lot of it was written in assembly。

 And when it was written in like very， basically very， very， very， very， very， very。

 very low level programming， very close to this。 Okay， very close to this。😊，But with that control。

 now， there's a little bit of a history here。When you have more control over your system。

 you can squeeze all of the like power out of the system。 You can make it as efficient as possible。

 It's wild， right？ And because of that， these， this game could run really well。😊，For its time。

 like it was like ahead of its time， really， because there was a lot of crap going on because it was load。

 It was designed so close to the hardware that it could squeeze。

 squeeze out every like ounce of power out of your computer to run it nicely。

 where if you have a higher level language where it's turning stuff like this automatically into things like that。

😊，You， as a human， might be able to do a little bit more。

 Okay so by being a little close to the hardware， you have more control。

 and maybe you could squeeze in a little bit more power now。

At the time roller coaster2 tycoon came out， that was actually around the time where like the compilers and other types of programming language were coming out such that。

It would be very difficult。For a human to outcomp a compiler in its ability to make good low levell stuff like this。

 So the automated tools we're getting so good that they were outperforming humans。

 So this that was kind of like the cross point。 today， if you're like。

 I'm gonna programming assembly because I can do better than the C compiler。 No you can。

 That's not gonna happen。 It just， it ain't gonna happen。

 And especially if you have these languages like Java。

 where you have these like just in time compilers and all this fancy stuff where your compiler converts it to code really specifically designed for like all these nuances about your specific hardware and all this stuff。

 like you're not gonna outcompete anymore。 But at the time， it was still kind of true。

 So there is some value programming in such a low level in theory。But really， the， the value is like。

 well， you have complete control over what's happening on your hardware。 You had your hand up。 No。

 okay， you're good。 So does that kind of answer your question。Does it matter。 That's up to us。

 It's where do we want to cut it off， like abstractions， specificity， number of instructions。

 You know， it's all kind of like， how much control do we need。1 clock pulse。

 the amount of that amount of control， like one microcode。It's great and all， but。

Kind of not that necessary。 gets a little overkill 2， still very low。

 It's the closest to one you can be。You can't have one and a half clock pulses。Kind of the。

But it's as close to one as you can be。 But you with 2。

 it's just far more and you reduce the number of inches It's so nice。 So it's， it's really good。😊。

Alright， okay。So was this clear， right， So the data， I mean， who knows。

 it doesn't really matter where this data came from， right， This would be like the operaand。Okay。

 load the value。 We have some instruction， a four bit pattern to mean load。

 Maybe it's I got rid of it，0，1，1，1， whatever。 I don't know。

 It doesn't matter what the code is the op code for the instruction。 It doesn't matter right now。

 but it means load value into register A， load of value from memory address。

 whatever into register A。So what value this value， it comes from the Data bus。

 goes in the address just register。Then。From that address， from Ram。Clock pulse。

 those are the two steps clear， so that's how the data would have to be moved around。

 and there would be the corresponding control logic data into the address register。

And then data from RA。To a。Yeah。Those are the microcodes。

 So the bit pattern would be depending on the order of these things， right。

 The order of this is kind of arbitrary。 Remember， I like。

Like the order of my control logic was really for the design。 but basically。

 everything would be0 except the address， control logic。Se's like how we'd set it。 And then here。

 everything would be 0， except for Ram out in A N。Any questions， other questions。

 It was a good question， Good question。I think a lot of these things will become more clear once we start talking about the specific instructions。

That we might want。 and then how we implement those things。All right。

 fetch and the instruction register， okay， so RAM stores both instructions and data。

So continuing this idea from above the example， I want to load data from Ram to Reg A。

The control logic。We did talk a little bit about the control logic above， right。

 Like what would those signals need to be in that table。

The instruction that tells the system this is what the control logic needs to be in this order。

Needs to come from somewhere， and it comes from RA， it's in RA。Okay。So maybe in Ram， I say like。

Addres 0， I have some 0，1，0，1。 Well， it doesn't matter what it is。 Okay， and then I went have 1，1，1。

1， right。 And you remember， this was kind of like the。啊。Operator opera brand， okay。And then。

 and then an F， I've got， I don't know， 0，1，1，0，1，1，1，1，1，2，3，4，5，6。 lookll at that perfect。

That's just some data。😡，You can't see that。 Can you see that？Now， can you sit perfect？

So this is all RA。😡，This is in RAM， though， I've got instructions and data in RAM。😡，This right here。

 as far as I'm concerned， is the number， whatever that is。😡，This appear， I mean。

 you could look at this and be like， that's just a number， but I go， no no， no， no。

 it's all about the meaning of that data。Or the meaning of that information。 This is an instruction。

 that means， again， what this pattern is doesn't matter。 In fact， I'm pretty sure。

This is the one I actually use there。This means we haven't really talked about it yet。

 but this would mean like， oh， load the value from here into register A。 That's what that means。

 So this is in Ram。 I would program this stuff into Ram。 Now。

 you may remember way at the beginning of the semester。

 I talked about the Harvard architecture and the von Neumman architecture。

 who remembers what I said that。Fine， if you don't， because it was a while ago。The design。

 the overall high level design of these systems。 there are several we can have。

 And there's two big ones。 Really， there's one really， really big one。 It's the one that in general。

 high level。 Now， there's nuance to it that all of our systems here use that it's the von Neyan architecture where you have data and instructions share the same memory space。

😊，Okay， now we go of our way to kind of like try to logically separate them。

 But at the end of the day， it's still in the same chunk of ra。The Harvard architecture has separate。

Okay， where you have a Ram for instructions and Ram for data entirely separate。

 There are pros and cons to both。 We could design our system quite easily to work like that。

 But we're gonna use the von Neuan。 There's pros and cons to both。

 One of the cons of the von Neuan is。😊，Well， we'll see。It's kind of fun。 But anyways。

 you might be able to kind of start to think， well， you know， we have anyways。 we'll see as we go。😊。

But the point is we have this。 all right， now we just talked for a moment， oh。

 I need to get this into if this means load information into register。😡。

A information from where here。 Well， this 1，1，1，1 had to go to the address register。 This is in Ram。

 so somehow I need to like， get this instruction。Decode what it means。

And then move the opera where it needs to go。😡，All right。So， okay， continue from above。

 although instructions stored in Ram， Yes， so instructions are stored in RA and in our design。

 the Ram address for the instructions start for our system will be address 0。 Make sense。

 Start at the beginning。So a program counter starts at address 0。 So the program counter goes， okay。

We start at0。 And if I want to start running a program。 Remember the program counter。

 we want to keep track of the next instruction to run。So。The value in the program counter。

 which here starts at 0， will be the address。Of the next instruction to run。

 which if it's the first one， it's zero。Then the program counter increments。

 and then it would go down to one， and then whatever instructions in here。

 the program counter would say， well， that would be the next instruction we need to run， okay。So。

To get the next instruction。We need to get information from the program counter。

 which stores which instruction do we run next？And have it go into the address register。

Address  zero in this case， and we need to get the instruction from that address， address 0。

And then decode it， is that clear？😡，We want to start here。 How do we know where to start。

 program counter knows where to start？So get the information from the program counter。

 put it into the address registered so we can index RA at that address。😡。

Now obviously we we're in a bit of a pickle here because well， the A Reg is referencing this。😡。

But we needed to later in order to load the information to Ram， we needed to reference this value。

So we had a little bit of juggling to do。Now， the program counter will know will become one。

After we run this instruction， we want the program counter to be one， so it needs to get incremented。

😡，So we can always like even if the address register is referencing this at a later point in time to get the data from here out to the A register。

😡，When it comes time to run the next instruction， we just go， okay。

 program counter tell me where to go next so we can override the fact that overwrite the contents of the address register whenever we want。

 but the point is，😡，Addds register is 0 for like before I can do anything。

 It needs to be the address of the instruction to run。 And then later， in this loading example。

 it needs to be the address of。The data that I want to get。 So we got to， yeah。

 we've got some juggling to do。 I this peculiarity。 It's not a problem。

 It's just something we have to be aware of。 Is it clear。在。Let me open up。啊。There， so what I mean is。

I have to get。A value from here put into the address register， zero for the first instruction。

 the zeroth instruction。And then I would output the instruction from Ram to the bus to go put it somewhere to do its thing。

If the instruction is low data from some memory address。

 we need to get that memory address back in the address register。

 overwrite the fact that it was referencing address 0。With 1，1，1，1。

 so we can output the data from the specified Ram address。

When it comes time to do the next instruction。The program counter should be one。

 So we output the information from the program counter。Into the addresss register， overriding the F。

 the F or1，1，1，1 to get the next instruction， which gets output from Ram and so on。

 So the addressgis register is jumping all over the place。 And that's by design。So， okay。Then can be。

 Okay， so thus， to get the deck instruction from Ram。

 the value from the program counter must be sent to the address register。

 then it can be output to from Ram to the bus。 However， as previously discussed。

 the data on the bus is transient， right， like always before， like when it came to。

The output register or the address register。If I， if I want to put something on the output register and I just output the data on the bus。

 Well， the value of the data on the bus is always changing。

 So the output register would always be jumping around。

 So if I want to isolate some data from the bus， what do I do， I put it into a register。

I want to isolate the instruction。😡，From the bus， because I need the bus to put this information back into RA and then move information from RA to the A register。

 I need the bus clear。So I need to take the instruction and put it somewhere so I can interpret what it means。

😡，And send the opera end where it needs to go based on what it means。😡，So we create another register。

 the instruction register。😡，So yeah， the bus needs to be free to transmit data around the system when performing the instruction。

 right as we saw up here。The bus needs to have this value on it。

 and then later the bus needs to have the data from here on it。

So I can't very well have the whole instruction on the bus while also using the bus to move data around。

 So I need to get the instruction and put it somewhere。

 And this is perfect because I need to also have the instruction somewhere。

 so I can interpret what it means。 So I have an instruction register。 I have a register。

 I'm gonna put the instruction containing the operaand and the operator and operaand for decoding purposes。

😊，So it's isolated from the bus。 And now I have it。 I can be， okay， what does this mean， Oh。

 this means。Put this value， the opera end into Ram。

 and then put the information from Ram to the A register。 Like， that's how it will go。So therefore。

 a new register created the instruction register。 This instruction register will store the instruction for the duration of the execution of that instruction。

 of its execution on the system。The instruction from RA must be moved to the instruction register。

 so we're creating a new register， great another register。

So the first step we have to do for any instruction is。Get it。

From Ram and put it in the instruction register。 Before I can even execute an instruction。

 I got to get it。Right？So finally， the program counter needs to be incrementalcr。 Okay， so here。

 here's why I'm saying。 The first instruction from Ram。😊，That's the instruction， yes。So。Right here。

What does this say， this says？I hit run on my system。😡。

The first instruction that I want my computer to run。It needs to know what it is。It's in Ram。

So how do I get that？😡，So I can start interpreting it。 Well， first， what do I got to do。

 I output from the program counter。Zero， first time I hit run。And put in the address register。

 pardon me。😡，The address register now stores zero。I can now get the information from RA at address0ro and put it into the instruction register。

😡，And I can also increment the program counter at this point in time。

 because the program counter increment doesn't need the bus。😡。

So it's safe to use the bus to transmit information from RA to the instruction register。

And increment the program counter at the same time。 So it becomes one ready for the next instruction。

I didn't have to increment it here， could we did talk about how we maybe could kind of increment it here。

 but we have that potential。Case where like， what if it gets latched before it gets into the。

 What if it updates before it latches into the address register。 There was potential issue there。

 It wouldn't really be an issue for us， but there's a potential issue。 So we do it here。

Okay so this is what we call the fetch cycle。 This is a well definedfined term。

 the fetch cycle before any instruction can actually be executed on the system before I can say load data from some RA address into register A before the system can even start thinking about doing that。

 it needs the instruction。We need to fetch the instruction from RA。Program counterout， address in。

Ram out instruction register in an increment program counter there。

 Now it's in the instruction register， now I can interpret it and go， oh， that means。😡。

Put data from some memory address into register A。 So before I can even start executing an instruction。

 I need to get it。 And to get it， it takes two clock cycles。

 This fetch cycle is two clock pulses in our system。Interesting。

So no matter what instruction we're going to do， it doesn't matter what we're going to do。

 we have to fetch it first。Is that clear？I can't start interpreting an instruction from Ram。

 I need to get it from Ram into its instruction register in our system before it can be decoded。

And this is how we get it there。So really， to do any instruction in our system。

 it actually takes four clock pulses。We got to fetch it。Then we can interpret it and do it like， oh。

 okay， great， I have it in the instruction register and now I'll go put the opera in back into the a address register and then Ram out to A。

😡，So it actually takes four clock pulses。Note that incremented the program counter does not require the data bus。

 so it's isolated， like I was saying， we can increment it here。

 even though other things are happening on the system。

 they can happen in parallel because they're entirely isolated and can't。Conflict with each other。

 if you don't believe me。Imagine data is going from here down to some instruction register which doesn't exist in the system yet。

 but it's going to go right around here， by the way。So the data is going here， it's on the bus。

 the bus is being used， but incrementing the program counter。

 that's just the counter is internal circuitry， it doesn't need the data bus to do it。

So we can do that and in parallel， do something over there that's entirely independent。Yeah。Come on。

 you real at this stage， I'm begging you。 You can't look at me like this。

I need to know if you're like， hey， I got it。 I got it。 Or if you're just like， like if。

 if I'm explaining something and you don't know it， just go like this。Be like frown or something。

 So I know what's up。It's yes， but I'm going to modify what you said。😡。

The fetch cycle is the first instruction。Of every instruction， not just the first。

 it's not the first instruction of the first instruction。 No matter what。

 if I had another instruction here， I need to fetch it。I need to fetch it， I need to fetch it。

 no matter what I'm doing， I must fetch。There are a lot of ways we could design our system to do a fetch cycle。

 We could build some hardware for it。 What we're going to do as we're gonna to see is we're gonna to bake the fetch cycle into every instruction that we're going to do。

 So every instruction， actually， the first two parts of every instruction is going to be a fetch cycle。

We don't need to design it like that， but for simplicity， we are going to， but more on that。

 not right now。So ultimately， the fetch cycle is the first part of any instruction。

 so all instructions must be fetched from RA and put into the instruction register。

There's actually a funny nuance about which instruction fetch cycle is actually running the next instructor。

 but you'll。We'll cross that bridge in a moment。So ultimately yeah the fetch cycle is the first part of every instruction。

Our instruction register。It's going to look like a lot of the other registers， but it's almost like。

Maybe simpler isn't the right word， but here's the idea。A clock， some stand in database bus。

 we have a register I labeled it instruction because it's the instruction register。😡。

We have instruction in， instruction out， however。😡，You will notice that the data in is the full。

Is the full？Eight bits from the database。But you'll notice that based on this design， I am saying。

 okay， take all eight bits， split it， but only take the bottom four。Merge it with zero。

 so pat it with zero。And then I'll put that to the data bus。

If you're looking at that going like what， what that means is if I ever put information。

 if this is my。To be clear， it doesn't actually matter that I do this based on our design of our system。

 But I believe in like intentionality， design， your system such that。

 like what you mean is a little bit more clear in your design。

What that would mean is if this is the whole thing I put in the instruction register。

 the only thing I ever want to put out back to the Data bus is this part。😡，So， I basically say。

Output that to the database，0，0，0，0， whatever the opera end is。This is， this would be the opera。

 And this is what I want to put back onto the bus to put into the address register to reference the data that I want to load into Reg A。

Now， the reason why padding with zero isn't necessary is if you go and you look at like the address register。

 actually， it kind of is necessary based on one of the instructions we do， but。

You might say the when you load information from the address register to the address register from the bus。

 you only ever look at the bottom four bit。 So what do I cares up here。Don't worry about that。

 It doesn't matter。 This is， This design is actually important for our system。

 But if you thought like， how is that needed， Well， there's nuance to it。

But here's the instruction register， we could put information in。We can get information out。

 but we only ever really want the bottom four least significant bits to come out of the address or the instruction register。

So we can go move around our system however we want。Cool， so yeah， yeah。

 above is a configuration of the instruction register。

 Consider the example in the previous section of loading data from Ram to the register A。😊。

The eight bits instruction is Xx， X， X， y，Y， y， y，4 and 4， the four bits， this， whatever it is。

 that's the instruction。That's the operator and the YY，Y why。 That's the opera Rt。 In this case。

 it specifies the Ram address I want to load data from。This is like a variable。

 so like in the above example we used 15。😡，But this is the information I got an output from the instruction register。

And put into the address register。So that's why it needs to go back to the bus。In other words。

 the value of these lower four Bs must be able to be put back onto the main bus。

 This allows the system to move the variable data operate between the different modules and be manipulated。

The values of the most significant four bits will remain in the instruction register for processing in some way。

 So here is now the design。We added the instruction register。If we go back up here， right。

 with this example， I said， oh， this data 1，1，1，1 comes from the data bus into here。 And then I。

 where does 1，1，1，1 come from。Here。So think about the fetch cycle， what would happen？Program counter。

Add register。Ram。To the instruction register。Feddge cycle is done now let's finish that load into Reg A。

Opperand， least significant four bits out。I just register in。Ram out。A。Those are the four floor。

 four clock cycles。Including the fetch， and then what actually matters for that specific instruction。

Program counter address。Ram out instruction。 and I guess， counter enable。Instruction here。

 the opera end。Here。Those four microcodes， two for the fetch and two for what actually has to happen for load A。

There we go。佢。😮，Now， obviously， the question remains。Okay， so what。

 how does this I keep saying the system of the instruction。

The most significant  four bits remain in the instruction register for processing。 Well。

 that processing is what tells the system。Okay。Microcode 1， microcode 2， microcode 3， microcode 4。

 or microcode 0，1，2，3。For the instruction， fetch， fetch， load part one， load part2。

So somehow we have to get that instruction。Xxxx， that's currently stored。In the instruction register。

 I need to take that value， in fact， actually， it's right here。Because we split the bottom four。

 top four， so there's an instruction hanging out right here。That somehow needs to tell the system。

Do these four micro code steps。😡，And then you've done load A。And also， we need to consider。Okay。

 how do we process like how does the system process it？But what other instructions do we want？

 We can have 16 instructions。 What do we want to do。So that's where we currently are。

I'm telling you this part， once we start talking about the instructions， it's a bit of a jump。

 I don't， I don't think it's， I don't think it's like a logical learning curve of like this or anything。

 No， no， no， no， no， no， no， I think it's like。Like that。 But there is some amount。 it's small。

 That's the joke I'm making， right， Like it's itty bitty， alright。But it does like。

 this is definitely a bit of a jump。 this is one of the more complex things that we're gonna be dealing with。

Is an instruction。 What does it mean and how does the system。Process that instruction。

 how does it know that 00，01 means low a？Which， of course， we know means those four microcodes。

 two for fetch and two for the actual like loading A。

So this is the type of thing that we need to still cover。 And we're going to cover that， starting。

Thursday， I guess， but yeah， clear questions， thoughts， concerns， anything happy， sad。

I think these are one of those topics where it kind of requires us to jump into the deep end。

 and then later I throw you the information so you can start to save yourself。

Because it does require kind of like a big picture idea before it kind of comes together for better or worse。



![](img/d28d899065fe9b5a3a09ea27684bbf55_5.png)

All right， cool。 I'll see you all later。