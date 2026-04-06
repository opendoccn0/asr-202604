# 【全集】圣弗朗西斯泽维尔大学-计算机组成原理-中英字幕-1080P-p17-Lecture-17---地址寄存器与随机存取存储器--BV1iNwQzZEff_p17-

Okay， here we go。Or good， yes。So there we go。 You have the G I F cool。 And remember， by the way。

 like this design is on the Github page。 You can download it and play with it yourself。 by all means。

 like you're encouraged to do so。😊，We did play with it ourselves as well in class last time we were manipulating the control signals。

 but the big takeaway here is okay， yeah， we've got data input in the clock right like yeah。

 we're toggling those things but like once we've put the data in like the A and the B register。

 we were able to like do the addition and store it back in a just by manipulating the control signals and all the control signals are're doing are telling like one component to input and another component to output and variations of that right by turning by activating and deactivating inputs and outputs of the different like modules in the system。

 we're moving data around in number crunching， which is pretty cool。



![](img/a8776c14bacd92e078aa26fef6940e29_1.png)

啊，好。And then， yes， we ended on this warning。 I'm remembering now。 we ended on this warning about。

If I have。If I'm doing like 15 minus5， for example。The ALU right here。Is going to be， let me。

 let's ignore the signals for a second。 Let's go up to here。 Oh， and by the way。

 this was also what I was saying。 like this is the program。To do that arithmetic。

 where here I'm adding， I guess I'm adding 15 and4。Okay。So let's say here。😡，We're right here， okay？

Let's say I have 15 in here， four in here， and remember， a is always outputting。5， it's just this。

 okay， the signal breaks。But because this is always outpitting 15。

But the driver here controls whether or not this actually gets to the bus。

 buts there's always a 15 on that queue in this example， similarly here。

 there's a4 there at that Q being output， but it's blocked by the driver。

 which is what we want because we're controlling access to the bus， very important。

But you'll notice that again at branches and the branches are always going into the adder。

 and the adder is a nonsequential circuit， meaning it doesn't require like clock cycles to do its thing。

 you input， you output because remember， it was just a series of basic logic gates， ends。

 ors x ors and right to do the addition。So whatever inputs are here。

 it automatically without a clock cycle， the output right here is going to be F plus 4。

 which is 15 plus 19 right So there's always a 19 here in this example。

 right No it doesn't I don't need to wait for a clock cycle。 There's always a 19。

 but we're not outputting anything to the bus in the same way。Here， right？Until this is activated。

 nothing gets output to the bus。 I realized here we could see that it is。

 but that's just the picture。There now we don't need to be worried about what data is on there right so there's a 15 here and that's always being fed into here。

4 here always being fed into here。 There's a 19 right here。

 but we're controlling whether or not something is being output here。 So right now， 15。4。19。

If I were to output the adder to the bus。And put it into A。Okay。Immediately， if A becomes 19。Q is 19。

 meaning 19 is put back into here。😡，Right？So you might be worried like， well， wait a minute。😡。

It's always taking。Like， okay， this was outputting 19。 But if we have 19 plus 4， that's going to be。

22。So immediately after a clock cycle， this is outputting 19， there's still a 14 here。I。

That turns into 19。 immediately， this turns into 22 because 19， which we put into a plus 4 is 22。

 right？So this is outputting 22 on the database。 And you might be thinking like， well， hold on。 The。

 The edition should have been 19。 It was。Because the 19 was safely stored in the A register。😡。

And if you're like， well， is it possible that like， okay， well we stored that to the A register。

 but on the clock pulse， what if the 19 went here and that got stored into the A register， No。

 because because of the flipflop。It'll only ever store on that clock pulse， the instant。

That clock changes。 That's when the register stores。 It's not like when the clock is high。

 it can store whatever value is on the bus。 No， it's that instant。

That's the whole point of the flipflop， so yes， this will be outputting 22。

 but as soon like realistically if I was doing addition， I would stop outputting from the adder。

And A would be still storing 19， and B would still have four。 Was that clear。Happy sad， yes， no。

Are you happy。Why didn't you say something before， You maybe look like a fool。 She，19 plus 4 is。

 in fact，23。 everybody。 You're right。Gee， if you， if you were sitting there going like。

 what am I missing， How was it 22， No， you were right， I was wrong。 I'm sorry， everybody。

 I can I can usually do arithmetic on my own。Good catch。 Good catch。Cheish。

 now it's gonna be on YouTube。 Oh man， everyone's gonna make fun of me。I think we'll be okay， good。

 Okay， I think other questions or anything about that。 That was just a warning。

 Be aware of what stored where， when it is and the intentionality of what we're doing， right。Like。

 oh， suddenly it's 23， not 22。 Sudden it's 23。 Well， yeah。

 but that's just because we just happened to store the result back into a。 That's all。Alright。

 next topic。 Co address， register and Ram。 Well， look， we already know。

the Ram is going to look like we already built RA， but we never incorporated our RA into our system。

😡，And in general， we know that RAM， we've already talked about RA RamM stores instructions and data for the computer。

 although instructions really are just data， but that's the whole thing。

 the values in RAM are also temporary， RA in general is not designed for long-term storage in your typical computer that you're using you have other devices on your computers designed for longterm storage。

 so RAM is not designed for longterm storage， it's designed to hold whatever like the computers currently doing。

Our system is going to be using Ram only。 and although RAM was discussed earlier yet。

 it wasn't ever incorporated into this system。 So we're going to need to make a Ram module for our system。

 We already know what RamM looks like。 We're not going to go rebuild Ram。

 We're going to use that Ram component that we already looked at in digital。

So as previously discussed。Memory stores， data where we can index the like， we。

 we think of it like this， right。Here is a 16。A bit， I no， sorry， a4 bit。嗯。Ram。

 so that means there's a total of 16 individual memory addresses， Ram addresses。Our design。

Is going to be。Each row in this like table， we're going to think of RA as like a table where each row is。

0，1，2，3，4，5，6，7，8， and so on right Each row can store one byte okay makes sense。

 so we have four bits for a memory address。But each address can specify one whole bitete。

The number of bits that we can use to address and the number of bits stored in that address do not need to be the same at all。

It's common for all of the systems that we use today to be byte addressable， meaning you can。

 if you want index individual values at the resolution of an individual byte，8 bits。You might say。

Well， why not address individual bits。 Well， that's crazy。Right， a bite is a nice， good chunk。

 And there's historical reasons for why 8 bits。 But， it's outside the scope of this course。Alright。

The number of unique memory addresses is called the address space。

 Each location store some amount of data。 That amount is called like the addressability byte addressable。

 The amount of data in a memory location is independent from the number of memory addresses。

 Most computers are byte addressable。 Like I just said， meaning， yeah， this is not a requirement。

 however， you do not need to have a byte addressable computer。

 You can have a bit addressable if you want。 That's just， again， like I said， that's just crazy。

The total amount of data storeorable is the size of the address space times the address ability。

 so if I have 16 memory addresses。And each addressdrus can store one bite。

That's very simple multiplication， though， how many， how much data can I store？Well， okay。

 you stop talking bits， bits， you're crazy。 How many bytes， if I have 16 addresses。

 each address can store one byte， but I have 16 of them。How many bys？1 Yeahy， very good。 Yes。

 very simple。 Now， of course， if you wanted to know how many bits， Okay， well， what's 16 times 8。😊。

There you go， I'll assume you're correct， but my ability to do arithmetic today is。Who knows。

All right， any questions？Okay， in the above example， a total of 16 unique memory address exists。

 Each row is， each is represented as a row。 The memory address is included on the left。

 And here I'm showing like ABC， the E F G， the the fact that that's an A， it's a B。

 It's entirely irrelevant。 It's just each character is just some data。 That is one by。😊。

Each address is represented as a row， each memory location yet。😊，So this means in this example。

 there is an address space of 16 locations 0，0，0，0 through 1，1，1，1。 If you like binary。

 or if you like hackx， we would say0 through F。

![](img/a8776c14bacd92e078aa26fef6940e29_3.png)

Go， happy， sad。Awesome。All right， with an addresszure space of 16。

 a total of four bits would be required to index each individual thing。

The data stored in each 16 address for 16 letters， like I just said， Okay， whatever， we've。

 weve covered this in the current Eap system being built， the address。

 bus and the data bus are going to be shared。If we go back。Let me go back real quick here。

If I go back to here。No。😔，Maybe it was here。The bus， yeah。Remember here。

 so we have this is like what I called like the address bus。And this was the Data bus。

They were as far as we could tell based on this design， they were entirely separate。 Okay， fine。 Oh。

 and we've got like the control bus， which is just， it's the control logic signal lines。

So they were entirely separate。 But in our design， we're actually going have a shared address bus and data bus。

But the date bus is 8 bits， but the address is only going to need four of those eight bits because we need four bits for the 16 memory address locations cool。

 cool。

![](img/a8776c14bacd92e078aa26fef6940e29_5.png)

Alright， okay， the reason for this is due to okay， okay， okay， however。

 even though the database bus has a total of 8 B， only 4 B will be used to index memory。 Now。

 in general， when I teach courses， I like to go for a much more like discovery based strategy where we kind of like discover why things go the。

 the way they go as we go。For this class， at least for like this first iteration of the class。

 I've had to take a little bit more of a like dictatorial approach where it's like this is the way it's going to be because this is the way it's going to be。

 and let's work towards it。So you know， bear with me on that， but the design we are working towards。

 yes， there's an eight bit address， our memory。Data bus。

That means all the data that can be moved around on the bus can be8 bits wide。

But only four of those bits will be used to address memory。With four bits。

 we can only have 16 memory addresses。 So you might be thinking， well， if we just did the 8 bits。

 can we can have two to the8，256 memory addresses， which is way better than 16。😊，16 is rather small。

 right， but 256。 Well， look still small， but a heck of a lot better than 16。You're right， however。

 due to the design that we're working towards the architecture of the simple the eat simplest possible design。

 are we're only going to use four bits。 and this is going to be due to some of like the architecture's physical limitations and how we're going to design instructions。

 which we're going to see at a weaker two or something right but there's method to the madness。

 but right now it's a bit of a mystery and I know Im sorry。Any questions about that comment？Okay。

 so okay， the reason for this is due to how program instructions will be encoded。

4 Bs are for the instruction and four for the opera。 Basically， remember。We have8 bits。

 If I have data member and also Ram stores data and instructions。

 Now I could have data that is a bits。 that is like 1，1，1，1，1，1，1，1。 Oh， well， that's255， right。

 That's a data 255。 But if we are encoding like an instruction。

 usually our instructions has like an operator and an operaand。

 Basically like a function call with an argument。RightSo if I were to say like add。

 maybe add's bit pattern is like 1，0，1，0。 Don't ask me why it would be 10，1，0。

 It doesn't matter right now， but this is， this means add， and what do I want to add。

 I want to add the number one。Right。That's why based on that。

 or maybe I want to say like load into register A， maybe load is 0011 again。

 I made that up right now that doesn't necessarily mean load， what do I want to load。

 I want to load memory address 111，1 into register A。😡。

RightSo only four bits can be used to address to index Ram because four bits are used for the instructions like the operaand。

 the operator and four for the operaand。If I have four bits for instructions。

 how many possible instructions could I have？Come on， you better know this。 Let's go， Come on。16。

And if you're like， how did you know that？You're in trouble。I can't help you anymore。Now。

 to be clear。We are here。We don't start talking about instructions until here。

 which might be a week or two away， right， so let's not worry too too much Now。

 I just kind of jumped ahead to give you it。A sneak peek to justify why4 bits for RA。

This is purely a design decision。 We could redesign it entirely differently to get a different thing。

And still achieve the same， like computation。 But in a different design。

 But we're keeping this relatively simple， Sim doesn't mean trivial。

 And it doesn't mean not interesting。 It just means。Not complicated， right， So that's what we want。

Okay， so details on how instructions are encoded will be talked later。 So with 4 Bs。

 a total of 16 unique memory locations can be indexed。

 the system will store 1 B in each memory address， like most systems。

 A total of 8 B will be stored in each。 This means the system can store up to 16 B of data in Ram。

 So interestingly。😊，So many of you in here are too young to remember。

This amazing thing that happened at one point in time。 So until the late 200s， early 2010s。😊。

A typical computer was 32 B。 It had a 32 B address space。 Okay， raise your hand。

 if you're old enough to remember those good old days。 I do。One other person。 Yeah， there we go。

 Cool。 So2 to the 32。 Okay， that means。😊，What is2 to the power of 32。

 Someone typed that in real quick to their Google。Oh，4 billion， something， something， something。

 something something。 Okay， cool。So that means now you could get clever with your engineering。

 but that means effectively that。You could only your computer。

Based on the physical design of how Ram was。If it only had 32 bits to index RAM。

You could only have that many unique memory addresses。 And if it's bitete addressable。

 that's how many bys we got。 Now， you might say， okay，4 billion， that's a lot。 That's  four gigs。

Okay， I remember getting my first computer that like the first computer I bought。 And I had two gigs。

 I remember my dad being like， well， the one that you bought by default came with like one gig。

 My dad was like， get two， right， I was like， oh， baby， this is gonna be wild， right， like two gigs。

 Wow， right？ I mean， this was， and that was in like 2006。 I think I bought that in my first computer。

 So anyways， they're good all days。😊，Now， how many gigabytes of Ram do you have today in your computers？

You have 16， It's pathetic。 Who can beat 16。 I have 64 on PC Well，re okay， see。

 that's what we're talking。 Now we're talking。 Yeah， can anyone beat 64。No。Alright， well。

 way to show off。 Well done。 That's a lot， right， Well， of course，4 is a lot less than 64。

 but the old design just it couldn't index those things， right。

 So that's why there was the shift to like 64 B， which actually created some issues with like the CPU architecture and the instruction set。

 yada， yada， yada， there was a bit of a， it was a bit of it to do at the time。

 But it was pretty exciting because like， well， now that limitation was gone， right。

 It's pretty cool。 So with 64 B， you could get a lot more。😊，Memory addresses， which is fantastic。

Cool， I neat a little history lesson there。Does anyone else remember that that glorious time。

 Do you ever remember seeing like system 32 on your computer and like program files 32，64。

 what's up with that， It was based on how the programs were。

 I don't know if you really see that anymore these days， everything's probably migrated to 64。

 but a couple of years back， Mac just said， Sc it。😊，If it's not 64 bit。

 it ain't' on it on this anymore。 I'm pretty sure they just cut it off where Windows was still a little bit more forgiving。

Anyways。Cool， address register。Any questions about that little history lesson？I thought it was cool。

So having memory addresses and data share a bus poses a problem for the system。

Because the values on the bus are transient， they are designed to be transient。

 The value I have on the bus is only supposed to be there temporarily。

 right So imagine here's my goal。I've got data in RAM。Okay。

 I want to output the value stored in memory address2。😡，From Ram。Okay。

We have a shared address and data bus， so if I've got a bus， and I need to go to my RAM module， RAM。

Right？I need to input into this address。😡，Two， okay。

But then I need to output whatever's in address to， but there's a value on that bus。

So like I can't be like， okay， get this and then immediately turn it off and then Ram's going to be like。

 well I don't what address， like we need to be able to tell Ram what address from the bus。😡。

And then put information onto the bus， but there's information on the bus。

 which is that memory address that I need。😡，And what it happens if we try to put two pieces of information on the bus at the same time。

It ain't going to work。We're going to create a short circuit and we're going to be very unhappy。

So we got a bit of a problem， but fortunately， there is a hilariously simple solution to this problem。

A register。What we can do is take the data from the bus， put it into a register。

And then output the data onto the bus。😡，It requires an additional step because we know every time you want to store something in a register。

 you need a clock pulse。😡，So it's a sequential thing。 So it needs to be synchronized in some way。

 But， I mean， this solves the problem of。Having a collision on the bus。嗯。

So the values on the bus are always changing， but the index memory location may need to be static for some time。

 right so。Like something like this。 Now， again。This is saying this is8 bits。

 this is a splitter to take zero to the zero to seven bits。😡，Here's the0 through four。

 so the least significant four and the most significant four。

 the most significant four completely ignored for that address。

 So if I were to try to put information onto here and then output information like it ain't going to work。

If I were to run this and try to do it， it's going to crash。

 so a not particularly useful configuration of RA component。Of a Ram， that should be a lowercase A。

With a shared address and database bus。So。Yeah， mind the split。 Okay， remember only 4 B。 Yeah， okay。

 it's possible， for example， to store the value 4 in memory。 So okay， like， here's the problem。

 I'm saying， like， imagine I want to store the value  for in address， too。Okay。

 so tell Ram to go to address  too。Okay， and you'd look at this and be like， well， that's easy。

 You turn this togg on。 Great。 It's address， you know。And now put the data for in Well， there's over。

I can't， I need two pieces of information to be on the bus。

So the solution is add a register just like this， okay？Take a moment。

 look at this design and make it make sense to you。😡，Here， let's just do this。Oh， don't look。

 spoiler。Memory。All right， I was hoping we'd have the one where it wouldn't work， but of course。

 the one where it wouldn't work， hopefully it's obvious why it won't work。

Go back and think of the example。I want to put the value。

 I want to put some value in index or an address 2。 Okay。

 so I address to turn that on to address the two。 Now address 2 is there。

 I need to put data on the data line。 What data do I want to put in there。Technically。

 this could work but with only one value。The only way I could load value into RA。

 what value could be loaded into RA， each memory location with this design？😡，Yeah， that's just it。

 right？If I put zero on the bus， we're indexing address zero， I could clock pulse and say， yeah。

 Ram in。But the only value that can be on the data bus is the memory address right now。

I put in a one，1，1， a two， toot， and so on， right， not very useful， okay。

So we have this design where I can。Latch in an address。Then change the data on the bus。

 But meanwhile， this is still always outputting the address that we just stored in the address register。

 So this is called。An address， register， how many bits can be stored in this register？Four， why。

 well because that's the design that we just made， right， I could make it more if I wanted more in。

 but our design we're going to have for。So what do we want， let's put an address2， clock pulse， boom。

 oh wait， I need to enable the address register， there we go， and now if we hover here we can see。

 yep， the value 2 is there， that's good。Actually， now， let's put it address just 3。 Forge that。

 Let's do three。 There we go。 Okay， cool。Cool， and we can just， we can keep， keep paulsing this。

 There's nothing like we here。 Let's turn this to。there's still a three in there。 Good。

 What data do we want to put in addresss 3， Someone yell at some data that can fit in 8 bits。

That I can easily know the bit pattern for。32。What's that。This one。One， two， four， eight，16，2。

 you should be impressed。Ram in。Clock pulse。Perfect， there we go now let's turn off。ThereOkay。

 and we can ram out。 Well， we see。2 x or like hex 20， thats。Two，16s， 32。诶。Okay， cool。Good。

 but now let's。Man， this is kind of annoying。呃。Let's go to address 0， so clock pulse。There we go。

All right Ram out， now， what should be stored in addressure 0？It's gonna to be zero。 Now。

 your shrug was actually interesting because really， when you turn on a computer。

 Ram is always kind of like whatever， right， there's no zeros there。

 It's just it's just the transistors are always just kind of like arbitrarily set right。

 So unless I go and intentionally set it to anything。 usually you have garbage in your Ram。

Now here it does- if I right click this， actually we can see。What's in RA。

 which is kind of nice so we can see what values are there It starts all at zeros。

 Now if you're looking at this being like that's not a zero， yeah。

 we just change that to 32 right So yeah there we go cool。嗯。Here， let's put。

Let's put something in address 0。 Let's see if it changes in real time。Oh no， we want Rammen。

look at that。 It changed。 Look at that。I was afraid I'd have to like close it and reopen it like it would be static。

 but that's kind of neat。 cool， cool。Ne， so this solves the problem of like。This is a very common。

 simple， straightforward solution to a problem of like， oh。

 we need two different sets of data on the database。😡。

 just isolate one piece of data and you're good to go。Yeah。

 this is a very common thing that we're going to see done several times in different scenarios as we go in the course。

 we have specialized register registers to hold on to data， even if it's like temporary。

The A register， okay， RA is。its design is that it's transient and nothing's really supposed to be there forever。

Registers are even more temporary。😡，But， you know， you put something in register A and you hold on to it for as long as you need。

 but things like the address register， things like these other variation。

 like these other registers that we will see。 We're gonna see an instruction register。

 we're gonna to see no but register。 There's a bunch more。 Those are even more transient。

 Those are always changing。 They're really just temporary holding spots for whatever whatever memory address we want to be looking at。

 that type of thing。okay。So with this configuration， there is now a small but isolated address bus。

 So there is technically an address bus now。It's this。Right。

 from the address register all the way down to Ram， which is what？The tiniest way， but it's there。我。

To return to the previous examples problem， now it would be really easy to load the value 4 into address 2。

 right， We did 32 in address2， but whatever。So how could we include this RA thing we're going to call these things like modules okay so we have the A register。

 the B register， like the the ALU module， this right here we'll call like the address RA module Yeah the address register and RAM are separate components but we're going to talk about them as their own kind of like unit because they're so overwhelmingly interconnected。

😡，So here's how we could design it into the system， boom， there we go， I put it over here。

If you're like， well， hold on， you had it on the right hand。

 side it doesn't matter where we put it really， I I'd liked it over here more。 So there we've got。

The address and Ram。Just to make sure everything's there， eight bits to here。

 but we split so only the bottom four bits goes to the data clock is connected to the clock which is also connected to the RAs clock。

 we've got some control signals here for storing data in RAM so RAM in， RA out and the data line。

 it's bidirectional， meaning if we're storing data， whatever data is on this get stored in RAM。

 if we're outputting data， whatever data is in here gets put out to there。

We're using the bidirectional version。 We could have used the。The two data ports。

 but we're using the one data port。Then I put all the control signals down here just to have them in a nice spot there。

 So these were the control signals we had before。 A， B， A U， if we're doing subtraction。

But now we have Ram out， Ram in and address register。😡，Okay， cool。

And we can still have our little output lines here to see whatever's on the bus。That's the idea。

 there's our design。Pretty cool， right？So notice that the RAM module was added to the left side。

 this is a design style decision。 It's not important where it's placed。

 The motivation for putting it here is it actually it corresponds exactly with how so this is like the simple as possible design architecture。

And it had it over here， so I put it。Over there， right below the clock because the clock's right there。

 cool。So it's just to follow that。 I actually spent a lot of time thinking about that as like how we were going lay it out。

 Originally， I thought what I could do is have。嗯。Originally what I was going to do is have everything on this side。

But the problem with that is the computer group way too long。And I couldn't generate pick。

 It wouldn't fit on the screen well， right， our screens are widescreen， not， you know。

 So it really didn't fit well。 Unfortunately， what I liked about doing it all on one side， though。

 is I could have the data bus all on one side。And what was neat was all the control signals were also on the other side。

Where here I have to kind of split the control signals to both sides， not a big deal。

 but it is what it is。Just to give you an idea of why it's being designed this way。

So now imagine I want to do some arithmetic， but we're going to make use of RAM。

The example we're going to use is going to be a， I mean。

 it's a little contrived because I'm going to input data into RA and then retrieve data from RA and put it into the registers to do addition。

 you might say just go directly from input to the registers yeah but。That's not as fun， right。

 we added a new RA component， let's use the new RAM component。

 so let's say I want to do 15 plus 4 minus7。😡，Okay。So。For demonstration purposes。

 the high level program to be executed on the system will be this idea。 Lo the data into Ram。

 So we want to load 15，4 and 7 into Ram。Then calculate the sum of 15 and4 and save the result to RA。

Then calculate the difference between the calculated sum and7 and save the result to RA。😡。

That's what we want to do， okay？Now。Think about what that means， right。I need to store data。😡。

So I'm going to input data here。And I want to store it into ramp。

 but I need to specify the addresses。Which we're going to specify with this too。

Then I want to address Ram to put the data from RA into A， data from RA into B。😡。

Calculate the sum and output it into RA， but we need to specify the RA address。Then from RA。

 put the sum into A。😡，Put7 into B from RA。Calculate the difference and store it in ramp。

It sounds like a lot of steps， but the steps are so straightforward。

 Just move data from here to there there to there there to there。 we're just moving data around。

 It's just swapping data while being very careful of what our control signals are set to。

Any last questions before you wrap up for the day？All right， I'll see y' all later。



![](img/a8776c14bacd92e078aa26fef6940e29_7.png)