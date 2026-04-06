# 【全集】圣弗朗西斯泽维尔大学-计算机组成原理-中英字幕-1080P-p22-Lecture-22---程序计数器的操作与指令启动--BV1iNwQzZEff_p22-

You'll remember， this is where we left off last time， right， the program counter。

 and we were going to start using the program counter to。You know， run， help us run a program。

And I made a big to do。About。You know， in the previous one。

 because we were making use of RAM and we kind of programmed RA beforehand and by programmed， I mean。

 assigned data into the Ram addresses， I didn't really need to add any data to the system as it was running。

 but I kind of did because I had to。Manipulate the input toggles for the address of the Ram that I wanted。

 where now I'm going to see if I can do this without。Without。Touching those input toggles at all。

 All right， I'm still going to manipulate the control signals。When I say I don know。

 it's still running， when I mean this part right here， I don't want to touch this。

 I'm going to have to touch this。But this part， I don't want to have to touch。

And we saw last time that we also had。Like a program that we're going to load into RAM。

 so when I hit run。If I go here， we surely have F and4。 right， I want to add 15 in 4。哥。Cool， cool。

 Now we also saw in that hex file I also had like a0 and a0。

 whatever that doesn't really matter because digital pads are set with zeros。 in reality。

 Ram wouldn't be starting with a bunch of zeros。 It would have a bunch of nonsense in it。

But we're a little lucky。Okay， so now。Let's think about this for a second if I have。

The program counter is currently holding a zero。Now look， when we hit run， again。

 the address register and all the registers， they start with the value zero in it。But in practice。

 they don't。 I mean， the program counter won't because， well， actually， really。

 it shouldn't start with 0。 It should start with an arbitrary value。

 and sometimes it needs to kind of like reset but。It starts at 0 for our needs。

 But the address register when we hit run， the contents might be a bunch of nonsense in digital。

 it won't be。 it'll be 0。 but in practice， it would be。 So I'm going to run this as if like， okay。

 I don't know what's in there。 So what am I gonna have to do。

 The program counter contains the value 0。 I need the data from 0。 and I want to put in register a。

So what do I do， I go down here。 And this is getting tough to do I want。Program counter out。And Ram。

I't no， I'll just register in， okay？So。Clock pulse， right， I should move the clock down here。

 shouldn't I。All right， so。Zeros on the bus。Ooh were these all they're not said， I should set the。No。

 what was I thinking， Okay， let's start again。 Do we see what happened。

 I was outputting from the program counter and that I tried to manipulate。Let's try that again。Run。

 okay， set these to Z。 And I， you know what， no。Let's just do this。We don't need it anymore。

 I don't think。There。There's no more input， okay？At least that's the goal。

 Can I do this without using those inputs Okay， run， All right， so now there's no concern。

This would be so much easier if I could use a mouse， okay， program counter out。Adddress N。App。Paulse。

 okay， cool。 So this now has a zero， good。Okay。So now we'll turn these off， and now I want Ramout。

A N， right？Now。No here let''s's let's do this， okay。Clock pulse。 Okay， cool now。Turn these off。

15 should be an A， let's just check。Yes， perfect。 It's an enough。 All right， now remember。

The program counter is supposed to hold。The address of the next thing。And it's still zero。

It shouldn't be zero。 We really should program counter enable。Clarlock pulse， okay there。Right。

 and so now it should be。1， perfect。Okay。So this what's the state of the system。 All right。

 The address register is holding a0。 The program counter has a 1。 A has 15。 Now what？ Well。

 I want the value from address1。To go into the B register。So how do I do that？ Well。

 I have to update the address register。So program counter。Out address in。Clock pulse。그。All right。

 and now I want Ram out。Be in now。Turns out， let me ask you a question， let me ask you。😡。

Can I do program enable right now？Program counter Enable， part of me。

If I enable the program counter right now， wow。Sending data from here to here。Program can enable。

And the program counter's ability to count is entirely independent from the data bus。

 meaning I could actually move the data from Ram。2 B， register B。

 and increment the program counter at the same time。 I can do that。 It's safe， which is cool。😊。

So let's just do that program counter enableable。个。All right。Walk pulse。Perfect。So as of now。

 we should have an F。And a four， perfect。So I could do something like。嗯。Let's say A you out。キききき。

And output register in。Clock pulse， and there we go。Fantastic。

Maybe I should have implemented a program count with， I don't know， whatever。19。

 so we did the exact same thing we did last time without needing。Any。嗯。Any input toggling。

 I didn't need to input any data。Data as in like operas， things that I'm going to apply addition to。

 I also didn't need to input any information regarding any memory address because it was already stored in the system。

Now， let's say， for the sake of an example。I want to do this again， but do subtraction。Okay。

All right， well。First of all， you might say， well， that's easy to do。Turn that on。And clock pulse。

There now it's 11， great， fine， fine。 But let's say， for example。It wasn't that easy。

 Let's say I have to go back。And get。Information from memory address zero。Right。

 memoryory address 0 contains F。 I want to put that into A。 I know it's already in A。

 but let's say we have to go back and do it again。All right。

 and I want to take the thing from memory address1 and put it into B。Again， it's there。

 but we're pretending it's not。😡，The problem right now is the program counter is。What， to。

Some'm kind of stuck。But。😡，You might remember that。The contents of memory address2 is a0。Okay。

So how about this？Okay let's turn these off。Let's say。

What is currently the contents of the address Reg1？Still a one。

 so let's take the contents of the program counter。



![](img/2ac3b7a95a06aa7962bc44abc79737d6_1.png)

Because by the way， if we go part of me and we look， that's the seven segment display patterns。

Where's the。嗯。Where's the output program counter， program counter？Gam 154。Like， I know it it pads it。

 but like， I added some zeros there just because。 so， you know， I put a zero in there intentionally。



![](img/2ac3b7a95a06aa7962bc44abc79737d6_3.png)

， so let's take the value of the program counter， which is2。So program counter out。

 I just register in。Clock pulse。It's now a two。So now let's do RA out。Program counter in。

What will the program counter now be？😡，Zero。We're looping。Program counter。0， perfect。Turn those off。

So now I can now say， okay， look， program counter zero。So program counter out address in。喂。It's0。5。

Ram out AN。And it's increment program counter。Lock pulse。Okay。

Address in program counter out because program counter should now be one， let's just verify。

And answer's a one， clock pulse， so address now is a1。We can then say。Ram out， be in。Fk pulses。

And then we can do whatever we want。The point is。Because I can update the value in the program counter。

😡，I can like loop。 In fact， I can do more than loop。

 I can really kind of jump anywhere I want in Ram。 I could have。

 if I wanted to jump to memory address， like。13， not very helpful in this particular example。

 but I can jump around， but clearly we can like loop。

 I was able to go back and get the data already passed over。Which is pretty cool。And you might say。

 well， how come this is outputting 11， You didn't do the subtraction yet。 Yeah。

 I know I did it before， and I lasheded it into the output register and the output register was latched。

 and it never changed， so it's still showing us 11。Any questions about what we just did？

I hope you really kind of see the big deal now。Is like， maybe you see， okay， yeah， great。

 He was able to do the programming， but now he didn't need to input the data， whatever。

 that's kind of a big deal。Before we eliminated adding like explicit data data。

 now we eliminated the need to add that like， like ancillary data， like the addresses， which， yeah。

 it's， it's data， but。It's data specific to how the it needs to know where it is in RA。

 it was more about the system as opposed to what data I'm actually doing addition on。

Hopefully you can kind of see that。But we're really trying to alienate ourselves from the system as much as possible here。

The system is becoming more and more self contained， and this is a pretty big deal。

But like we were talking before， we are still missing a very big key aspect of any computer that we're used to working with。

That like in our context， at least where we are writing programs， and we say。

 run in your computer and go。goeses and does everything。

At no point in any of your programs that you've written so far where you've ever hit run I'm talking like。

 let's say Python， you hit run and it starts doing its thing other than you adding like input if it as for input。

 you're not going and manipulating any control signals or anything like nonsense like that we have to be doing here。

It's because the manipulation of those control signals is how the computer actually does its thing。

 But there's no intelligence yet on。Having the computer manipulate its own control signals， right。

 we had to do it intelligently。But systematically， there was a pattern。

 Everything we wanted to do has a very systematic strategy。There's an order。

Of how we want to manipulate the control signals。Like it's the same every time you want to move something from Ram to register。

 okay， how do you do that， we'll get the address， Ill put from Ram into the register。

The control signals are the same every time。 It's the data that's different， right。If you say。

Go load data from some register。😡，Sorry， go load data from some memory address into register A。

You need to know the memory address。But that came from like the program counter。😡。

The control signals are get the information from the program counter into the address register。

Ram to a。The control logic was the same。😡，So we're getting really close to finding some patterns we can really start to take advantage of。

Any questions about any of that？What am I saying here， okay， we can load it into memory。Okay。

 whatever this program。So I do mention here， so a moment ago I just said， hey。

 when we're moving data from RA to the register， I can also enable the program counter at the exact same time。

Right？Could I have done it even earlier？Could I have said。Move the data。From。The program counter。

Let's just go here。Can I move the data from the program counter here？😡，Into the address register。

And also increment the program counter at the same time。Take a moment and think about that。

 maybe we can。Think about that for a second。Is the question clear？😡，Rise your if you think it's fine。

Raise your hand if you think it's not fine。Raise your hand if you think。I don't know。

 it's kind of in the And when I mean， I don't know， I don't mean like， I don't know， I mean，ooh。

 I can see why， maybe。Yeah。that's what you mean。 Okay， it wasn't okay。

 So let's think about the potential issue here。 Okay， so we've got。Data is here。😡，Okay。

When I set the control signal。For the program counter out this signal。Turns into whatever this is。

 So let's say it's a 0。 Okay， so this becomes a 0， which means there's a 0 right here。

 A 0 is waiting right here。And as soon as there's a clock pulse， it gets latched in。The instant。Okay。

But as soon as there's a clock pulse here。CN will also count。So the question is。Is it possible？

To have this count。Thereby changing this from a0 to a1。Before。This。Increments or before this latches。

 right？If everything is perfectly synchronized， it should be safe。But。In reality。

 there are physical limitations to all of this。There is a delay。

 Now I'm talking on the order of like nanoseconds。Fractions of fractions of fractions of fractions of seconds。

But there is a delay。But like with the delay from this incrementing to go through here and out here all the way down here back to here。

 could that ever， And the point here is。Maybe I don't know。Could it be a problem， I don't know。

It's something to be aware of， maybe it's fine， maybe it's not。

But I think we can see like the point I'm making here is we should see that。This could be a problem。

Let's see what happens in practice could I say。Program counter out。

Addre in and program counter enable。 Okay， so right now， program counter out is 0。Right。

There's a zero here。Okay， that's still a zero。There's a zero right here when I clock pulse。

 if everything worked fine。This should store zero， not a one。This should be a one。 And in fact。

 this whole signal line should be a one because output and enable is still on here。

So this should become a1， but this should become a zero。😡，It already is a zero。

 but the point is it shouldn't turn into a1。😡，Because if it does turn into a one， that means somehow。

 despite the synchronization of the system。If it does turn into a1。

 that means this somehow became a 0 to01 and that value of a1 was able to get here before this actually latched in。

Let's see。 What do we think， Who thinks it's going be safe。Why。Give me a better answer than。

 I don't know， it just feels like it。Well， let's see。喂。Let's go turn everything off。

So if it worked here， this should become a one， this is a one。Yeah， it's a one， good， this is his Z。

 great。The big question is， what value is on this line right here。

 Raise your hand if you think it's going to be a zero， really high。Come on， commit。

I don't want to put a hand up or not， you know， either commit or not。Oh， wait， this should be Z。

 Z yeah and。0。Yeah， right， na。Now。Its right now。Right， you'd think so。

 but the point I'm making here now， actually I got to double check what I say in my note。

Do I say in practice， it may be problematic。 So like， it may be now， really， really。

 really in practice， would it be a problem， There would have to be some really crazy。Delays。

In this latching。Because there's going to be delays in latching。

 But if somehow the delay of having a value go in here， there's a register in here。

 and counter in there， So there's actually a lot of components in there。 sorry。

 a register and an adder。 So the delay of latching into the program counter's register。

And going through the counter， I guess really， the delay of going through the count。 wow。

 the value is already there。 So the delay of going through。

The program counters register to increment。Through the output driver。

 through the signal line to the input of the。Addres register。If that delay somehow was less。😡，Then。

The delay it takes to latch into the address register。You probably need a new address register。ok。

But these types of considerations like。Anyone in here like overclocked your computer？Right。

If you ever do something like that， But， you know， there's a limit。 Why can't you just crank it。

 Why there's physical limitations that are all related to the same idea of like， well。

Because like when you're going at like。Let's see here real quick。呃。Delay in。Tariffs， nice delay in。嗯。

In French， there we go。整个天。What do I want to look up delay in transistors？



![](img/2ac3b7a95a06aa7962bc44abc79737d6_5.png)

Well， yeah， but how， how long。It's going to be like nanoseconds， okay。Howo。How many nano。

And the second， right， times 10 to the 9， times 10 to the 9。 Okay， so that's。That's like a billion。

 right。Billion， so 0，0，0，0，0，0，0，0，0。That it's a billion， right？Right， how many like。

 what's like the， the frequency of your computer， Like who knows like。

 who can ballpark the frequency of the computer that they're running right now。3。5。Gahertz， right。

 so 3。5。呃。This should be an uppercase G， but whatever。In an age， but whatever。 So how many will okay。

 how much。How much is a giga？1 thousand。A million， I think omega is a million， isn't it， kilo。

 mega giga， right？That's a billion。Right， so that means you're having。3。5，0，0，0，0，0，00，0。

 things happening a second。Right？Right？Yeah。Htz means per second， right？You're going to have 3。

5 billion things happening a second。You might be wondering why gig look at that。You see， you see。

The transistors can only move so fast， having this go any faster。

Like we are hitting the limitations of the clock speeds because。Of how fast。The physical。

 solid state matter we use for our transistors and crap to work。Like we。

 we can't go faster because otherwise the delays are just， it's too slow， right？

 imagine like saying like， okay， signal go high。 Okay， well。

 the time it takes for the signal to go high， right， this might be like 05 nanoseconds or something。

 okay。But if I say， okay， go high， but in less than point， I say go low， well。

 this signal hasn't even changed like this signal can't get processed before we're changing the signal。

These delays actually create a bit of a problem。And it's related to this type of stuff， okay？

So you have to be very careful about synchronization。😊，So I don't know about you。

 I think that's kind of neat。 right， It kind of gives you a sense of what these limitations are look。

 there's a lot more to it than this， right， I'm just giving you a very1 thousand0 foot view of it。

But we're going to have problems。Any questions about any of that， happy， sad。

You overclock it too much and your transistors can't keep up your。

Your computer that's overclocked ain't going to work right。

 You're going to have a lot of problems with it。Things get corrupted and just instructions can't get run。



![](img/2ac3b7a95a06aa7962bc44abc79737d6_7.png)

All right。So there's that warning。So other another way to kind of protect against that situation。

 which really wouldn't happen in digital。But we could protect against it by， well。

 just don't increment it at the same time。 Don't increment the program counter at the same time that you're trying to get the data out of it。

 That might make things a little safer。All right。What's interesting is that no data need to be input into the system at runtime。

 this addition happened without needing to manipulate data input toggles。

 all the data the system needed was contained in the system。

 although the control signal still needed to be manipulated manually。All right。

Instructions and microcodes， here we go， you ready， strap yourselves in。Here we go。

 It's now time to start talking about。How do we make instructions for this computer。

 We executed the instructions。 but how do we tell the computer like， okay， go add。Now do it。

Instead of us going like this signal， the signal clock pulse， the signal， the signal。

 the signal clock pulse， how can we just say add and then have it do it？

That's what we're working towards。And working towards this is the。We got a long way to go。Okay。

We have to talk about instructions， control logic， and then we can start to actually do programs。

 So we've got a couple of topics to go through before we can really even see what this means。

 So strap yourselves in。Okay。Ram， so far， we only used it to control data。

Computation has been performed on the system， though。But。Ram only ever stored data， no instructions。

 We were carefully manipulating those control signals to do very specific operations。

 but those control signals were。Like to me， I find it kind of easy。

 you want to get data from Rammon to register A， how do you do it？Output RA。

Put it into A right like it's pretty straightforward。There is a systematic。

Clear way and how to do everything。 It's going to be the same every time we want to do it。

 the control logic。So we were able to do things like reading and writing to RamM。

 performing arithmetic， outputting values， looping。There we go。

We could have had more fun with the program counter example。

 I could have outputted the data from the AU to memory address， zero， whatever。

 we could have done a lot of different things， right。

 we still could have played around without ever toggling any inputs。But we did all these things。

 right？So now that we realize this， it becomes possible for us to say like， well。Okay。

 we were able to read and write from RA。Perform arithmetic， you know， I did addition。

 I did subtraction。We output values to the output register， we did some looping。

If these are all things we can do， like what else can we do with our system？

We can start to think what set of well definedfined instructions we might want our system to be able to do。

 We've done some。 What else can we do， What all might we want to do。Now。

 let's talk a little bit about the constraints of our system。As we go。

 we are working towards making a T complete computer。

 which is a fancy way to say that like we could do anything with this thing， okay it could play doom。

😊，Although ours can't， not because it is computationally lacking， but because。We have 16 bytes of RA。

 and I think you need a little bit more than that for doom， okay？

So our limitation is not based on like at this stage。

 we have a computational limitation that we're going to work towards fixing as we go。😡，But。

The limitation of the computer is going to be the fact that we have an eight bit bus。16 bytes of RA。

 like that's our constraints。The designers of the computer。U， in this particular case。

 we get to decide what instructions we want to include， what can our system perform？

But what are our limitations， We have an eight bit bus。

And only  four bits of those 8 bits can be used to address RA， meaning we have 16 bys。Right。

You can try to make it sound fancy by saying， well， what's 16 times8？ho can tell me？

1 we could be like， oh it's 128 bits， sounds better， but it's still only 16 bytes of RA。

So the system careful functionality。 It is limited to the fact that it's an 8 B system Ram is byte addressable。

 Actually， that's not really。 that's a good thing。 We like having Bte addressable Ram。

 We love the ability to be able to get one B of information at a time。

 But the point is we have an 8 B wide bus。 So the information on the bus can only ever be 8 Bs wide。

😊，This information includes data。And instructions。So I have eight bits that can represent data any value between 0 and 255 or negative 128 to 127。

But that also includes what the instructions can be。 Instructions have to fit into 8 bits。Now。

 what the instructions are and how the systems deals with them we'll talk about shortly For now。

 consider that for our system， individual individual instructions。Will be made up of two parts。

 This is how we're going to do it。 We could do it in other ways。 Like。

 raise your hand if you if you finished， or at least。Almost maybe kind of finished assignment three。

So for those of you that have， and for those of you that will in the next week or so。

When I when you say like think of what I。You had three bits。For an operator。Right。3 Bs for a source。

3 Bs for another source and 3 Bs for a destination， right， We had like O P。A。

Be in like a destination， right？That bit pattern， that is 1，2，3，4，5，6，79， is 12 bits long。Actually。

 that's like an instruction that could be like add。

The contents of some register to another register and starting in another register。

 right That's a 12 bit instruction that has several parts， an operator。An A， a B and a destination。

What we're going to be doing for our ESP system is much simpler。😡。

We're going to have an operator and an opera end。It's only going to have two parts。The operator。

 which specifies an operation。Now I want to try to be careful that when I say instruction。

 I mean operator and opera together。😡，The operaand is part of instruction and the operator is part of the instruction。

So the operator would specify an operation， something like add。啊。Load output。Jump， halt， whatever。

So the operator says what we're going to do and the opera end is effectively like an argument。

For that operation， right？Load what？Output， what？The opera end is where we specify cool。

 So you can think of it as simply like， well， this is a function。And this is its argument。

But our functions are only going to have。Like a very special like one argument each。

Where in this example in the assignment， you would have like an operation followed by three arguments。

 which was kind of neat， ours far simpler。But。In spite of its simplicity。Like。

 you can go in out there and find instruction sets for popular real processors that are going to be more like our ESAP system or more like that system。

 but it's all kind of。One's not necessarily more powerful than the other computationally speaking。

 In fact， they aren't。 They will be computationally。Both capable of doing the same thing。

 you can play doom on both。All right。For example， imagine an instruction where we want to say load data from a RA address into Reg A。

So the operator could be like low data into Reg A。The upper end is the RA address。

What data from where， so load the content register load the contents of memory address 15 into Reggitry A？

😡，Great。That would mean for the system to go， okay。

 we need to somehow take the value of the opera brand and put into the the address register output from Ram to the A register。

 Like， you know， like， that's what that would mean。So yeah， we need a way to encode。

An operator and an opera brand。But we have  eight bits。

So we only have eight bits to somehow encode two different pieces of information。

We need to decide how many bits for each part。And the decision has huge implications for the system。

Should I have two bits for the operator， if I do， I can only have four operations。😡。

Because each bit pattern needs to uniquely identify an operation。😡，Five，3， I can have eight， five，4。

 I can have 16。55， I could have 32 instructions。Operations。But as I add more instructions。

 I reduce the amount of room I have for my operaand。😡，Now。

 we already kind of painted ourselves into a corner where look， our we have。😡。

Four bits to specify a RA address。We should have four bits for the opera end， right。

 load the contents of address， whatever。😡，So we'll have four bits for our opera end by the design of the system。

😡，Which leaves us with four bits for the instructions。😡。

What I mean is we can only have 16 unique instructions for our system。

 but what those instructions are and how they do what they got to do to do what they got to do is entirely up to us。

 we are inventing it。It's common， especially in technical fields like this。

 where when you learn these things for the first time。

It's common to think that this information was handed down by the gods on stone plates or something。

Where you're like， this is the way it is， but you got to remember someone somewhere invented this stuff。

We are inventing this stuff for our system， so we get to invent what instructions do we want？😡。

And we get to say how those instructions happen on the system。

 assuming the system is capable of doing it。😡，WeAs of now。

 we can't have an instruction for multiplication and we'll see why in a second because our system just can't multiply。

In hardware， at least。We'll be able to multiply in software， but that's a problem for later。So。

If we have the most。You'll also notice if we go to the ESAP system what we designed。

 it was always the least significant four bits that was coming from the program counter and also going to the address register。

 so the least significant four bits will be the opera end。

And the most significant four bits will be the operator。So we have 16 unique operators。

 and for each operator we could have 16 unique opera。

 This is perfect because we have 16 unique memory addresses。 It's perfect。

 It's almost like this design is kind of intentional。So this is the idea with eight bits。

 I've got four for the operator and four for the opera end。😡，That's how we're going to do it。

We haven't talked about what those operations are going to be， what the instructions are going to be。

 how we're going to do them， that's fine right now we're just thinking within the system。

 what can't like how could we make this work？That's what we're evaluating。

So like I was saying we could have three bits for the operator or five bits for the operator like we have all these options that we could do and these are always like tradeoffs。

 We always like， okay， we could have more of this， but less of this， more of that， but more。

And like what's better， that's entirely up to us， we are inventing it， Does it serve our needs？

Do we want more or less flexibility with the number of operators at the cost benefit of how much address space we have。

 for example。As previously mentioned， more details to come though on how we are actually going to encode the instructions。

 what these instructions are， and so on and so on and so on。

The reason that it's open is there's no real。Set we again， we get to invent it。

 so we'll get to inventing what we want in a moment。 We just need to understand our constraints。😡。

There's also this idea of microcodes。 Have I talked about microcodes before？I think I brought it up。

 but it was really quick and with no context， so it probably wouldn't have stuck。🤢。

You will notice that like look。😡，When we were doing some of the operations like。Load the value。

Like you will notice that。Doing like one unit of work unit。And the number of clock cycles。

 like one unit of work。We really get to define what one unit of work is， okay？😡，If I were to say。

I trying to think of a good example。I suppose what I mean is。When we。Think of all those tables。

 think of all the times we hit running the simulator and we were moving things around。😡。

In order to be like， I want to add two numbers together。 you saw that there were。A lot of。Like Mike。

 a lot of clock cycles were required to do that， right， we had to configure the control logic， pulse。

 configure it again， pulse there。 Now our data is where we want it， right， It took several steps。Now。

 when I say unit of work， we could say a unit of work is。😡。

Move data from the program counter to the address Reg， we could say that。That is a very low。

 that's very low， low， low， low level。We are defining instructions and instructions are a way to add another layer of abstraction to our system。

 we want to interface with our system at the level of instructions。

Now what should those instructions be， again， we are defining this。

But do I want my instructions to be？At a very high level where I've got these crazy functions that do a lot of low levelvel things。

 or do we want our instructions to be very low level to mean one very basic unit of work。

 or do we want it to be somewhere in between where it's like load the value at a specific memory address into register A right What happens Well we need to get the value of the memory address that we want to load into the address register。

Then we need to get the value from the address register into the RA。

 which it does that automatically for the little address bus and then the contents from RA to the A register。

 that's a reasonable unit of work。Sending something specifically to the address register。

 we could make that a unit of work， we could make that an instruction。

 but that's very low level and by making things more low level。You know。

Like that's going to make our code very verbose。😡，Which is fine， but you know。

The point I'm trying to make here is when we're starting to define instructions。

 how specific or general do we want our instructions to be， We have a decision to make。

 We can be like， write an instruction to。U。I'm having a hard time trying to come up with an example because of how simple our system is。

You know， we could write an instruction to be like add 15 and 4 together。

 and immediately we're going to say like， okay， well that's not very general， you're right。

Always those two numbers that's stupid and the same way that we're defining functions in like Python。

 right？You want them to be general， but you want them to be sophisticated enough that when I go and I write a function。

 I want it to do several steps。😡，I could do each step individually， but， you know。

 kind of the point of writing a function is that you kind of abstract several instructions。 Now。

 look， when we're talking about making the instructions for our architecture。

We're not talking about writing functions yet。 We're talking about like the lowest level of thing。

 like what our instructions is going to be， But our instructions can be as simple as move these bits around。

Or they could be like。Get the contents from this memory address， which requires several steps。

 or we can make it more complicated That might require more steps。But then we less lose flexibility。

It's another balancing game。All of this to say is。If we have an instruction。

 like move the contents from some specific memory address to register A。

I have to put that memory address into the address register。That takes one clock， pulse。

Then I have to output from the RA address that the address register has and put into the A register。

That's another clock pulse。 that took multiple steps。And those individual steps。

And of those control patterns， those are called microcodes。The instruction would be like the code。😡。

But under that instruction， there are actually a couple of steps involved。

Those are called microcodes。Any questions about that？



![](img/2ac3b7a95a06aa7962bc44abc79737d6_9.png)

All right， we'll pick up here on Tuesday。