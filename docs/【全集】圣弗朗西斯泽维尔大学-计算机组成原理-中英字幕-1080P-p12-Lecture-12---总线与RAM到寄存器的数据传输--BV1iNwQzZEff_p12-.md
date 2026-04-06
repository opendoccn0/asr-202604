# 【全集】圣弗朗西斯泽维尔大学-计算机组成原理-中英字幕-1080P-p12-Lecture-12---总线与RAM到寄存器的数据传输--BV1iNwQzZEff_p12-

Yeah， this is here， this is where we ended last time。we were talking about the drivers。

 of course you played with the drivers in the lab yesterday。So you should be good， right， Remember。

 the driver is like basically a switch。 Do I allow the signal through or not， That's it。

 If it doesn't， then。You don't get a zero， remember a zero is。

Not the same thing as the absence of a one。Okay， a zero。Is not a one。And a1 is not a zero。

 but there's that high impeded state， which is neither。Okay。That's important。

And then we talked with the Rams。symbol here that we were going to play with。

There's two versions that ultimately act the exact same way， DN。This one has two data lines。

 one is for input， ones for output。 This one can only read input if it's coming in from this line。

 this one can only output to that line where this one can read or write on that line。

 depending on the state of like。Whether I'm storing or I'm I don't know loading。

 load from I don't know， whatever that is。Depending on what the control lines are， okay。

And you can say， wow， they act they're so different， but they're not really because you can hook。

 like these two things are often hooked up to the exact same one line in the end。

 and if they are hooked up， like let me show you what I mean。memory。Separate ports。 often。

 they're hooked up in something that looks effectively like this。You know， and this。

 this lines going who， who cares。 It doesn't really matter， right， You're like， oh， okay， in and out。

 but。I mean， we could of just drawn the box here and then， oh， there's only one data line。 right。

 It doesn't really matter。 It's just， am I reading or writing that's controlled by the store or L D。

 Let's have a look。 What does LD say。If the input is high。

 the output is active and the data is visible I'm guessing it's like load from Ram and store into Ram。

 I'm guessing that's what that is， but I don't really know。Hey， cool。아得得得。All right， now。

These concepts aren't going to be entirely new。 We've talked about this a little bit。

 and we played around with this in lab as well。So there's this idea of a bus that is。

And there's different types of buses。But there's this idea of a bus where。Some common signal。Is used？

To transfer data around the system。So we've been talking about RAM and we also talked about a register effectively。

 right， we talked about the registers， which when you kind of like stack the registers， you get RA。

 but you know RAM and registers， but we could have RA， imagine we've got this like giant signal line。

Like this， and you're going to have all these different components。Coming off of this。Signal line。

And these components need to maybe receive data or output data。Like ram。And we might have a register。

Which we will see an example of just that in a moment。

 but there's other components of the system that are going to need to move data from this component to that component。

 and then that component to this component， and that component is going to move data around。

And the signal lines， the wires connecting all this is called the bus。

But there are different types of buses， they all kind of do the same general thing。

But and often people will just say bus and based on the context you'll know what we're talking about specifically。

 but we've got a data bus， that's the bus that transfers data around。

 and we can also have something called an address bus， which is sometimes a separate bus。

 sometimes it's the same physical bus。But the address bus transmits memory addresses around the system and a control bus。

 this is a series of signals that are used to control which components are outputting and inputting and whatnot。

We're going to see a concrete example of this very shortly。So as discussed before。

 we have this tri state logic， we use these drivers to control the output of RAM and to review this again briefly。

嗯。If the driver is like on， it relays whatever the input signal is。 If that input signal is a one。

 we output a 1。 If it's a0， we output a 0。 Okay， but if that input。

 if the control line for that buffer is off， it doesn't output anything。 It outputs Z。

Which is not outputting anything， but we can think of it as， oh， it's a Z state。

For a shared signal line like a bus， this is extremely important because if this。Is outputting data？

And this is outputting data， we've got a problem。Here， can you see that？

If this is outputting data and this is outputting data， we've got a problem。

Only one thing should be writing。To the bus at any given time， putting data onto the bus at any time。

 only one。We kind of talked about this before because imagine this was outputting a1。

 which means connect to some voltage source。And this is outputting a zero。

 that means connect to ground now've got。A voltage source connected directly to ground effectively。

 that doesn't make any sense， right So we need to be very careful about when components are actually putting data onto the bus and a driver is a great way to deal with that。

For a shared signal line like a bus， it's important to only have one component output at a time。

 Outting 0 is not the same as outputting nothing。 Remember， that's an important thing。

 Like like we've said several times already today。 Outting a0。 par of me， I've got a。Okay。

 I've got to keep an eye on my phone because I might get a phone call that I might need to actually take。

 so I apologize for that。If I do， someone remind me to take the mic off。

 otherwise you'll hear me talking about my furnace on the video。All right。Yeah。

 so outputting is zero is not the same thing as outputting nothing。😡，Z is like nothing。

 Ze is connect to ground。 It's a different thing。So in other words。

 if two components are connected to the same output line， if one component's outputting zero。

 it's connected to ground， the other it's connected to one， we've got a problem。

And then like there would be no voltage on the line because it's connected directly to ground。

 which creates like a short circuit。 and that's a problem。 We could think of an analogy， right。

 So this is a sink。 Okay， think of this as like a top down sink。Okay。You know what I mean。

 like these are the drains， these are the faucets。Okay。So we've got a long sink。Okay。

 each of these faucet drains would be like a connection to like this is for RA。

 These are not like different These are not different bits。 Okay。

 that's not what we're thinking here。 This would be like， okay。

 this is maybe RA is outputting information， water would be coming out of that faucet。

 If Ram is reading information。 Water would be like that drain would be open and the data could flow into that drain。

 Okay， cool。😊，And maybe this is register， maybe this is like some mechanism to add information。

 this is some place we could put data to output it。

 there are all these different components we're going to learn about。

But we have all these components connected to the bus， the sink is the bus。If。🤢，I want。

To put data onto the data bus。if RA is outputting data and this is like some output register where it can like output like display data。

I want this faucet on。And this faucet， this drain open。Okay。All of the other ones。

 all of the other components。If we add water， we're going to have a problem， right。

 because only I want only the data from。Ram， from this component to go to that output register。😡。

If we like。All the other components， the faucet should be off and the drain should be closed。

 it's doing nothing。Okay， that's the idea。Okay the sink represents some shared signal line that several components can connect to。

 the components' connection to the signal line are represented by the faucets and corresponding drains。

If a component is outputting a signal to the shared line。

 the faucet will be either on or the drain will be open。When the output is one。

 that's like the faucet is on and water is being added to the sink。And when the output is zero。

 the drain will be opened， allowing any residual water to drain from the sink。

All the components will be left alone， Zeb with neither the faucet or the drain open， okay。

 like we were just saying。If one component connects， I'm sorry， okay， cool low。

The presence or absence of water in the sink means that the signal is high or low， respectively。

 consider what would happen in the analogy if one tried to use 0 to mean nothing。

 all the drains were open， right。If0 meant nothing， the drains would be open。

 And as soon as you turn on a tap， like that water disappears， it's gone， right， No good。

This would be a problem since the sink should have water in it。

The water that we want to go specifically to whatever component。

I thinkMaybe I got that analogy wrong， I may have told that story wrong。

I think I did forget everything I just said， let's start again。if this。

 I got it wrong where I was saying's oh， it's outputting information， no。

 this would be like if this component is outputting a one， the drain the sink is。😡，The faucet is on。

 If it's outputting is 0， the drain is on。 That's not what it is。 It's not input output。

 Both are states of what data is it putting onto the bus。 If I want to put data onto the bus。

I'd turn on the faucet。Okay。So then the water can fill up。

If I want to make sure there's no data on this line， what do I do， I open the drain。

 like if I want to output a zero， meaning that there's like there's zero， there's no water there。

 I open the drains。Now there's no water in there。Okay。If I want。To output data from here。Okay， but。

I leave all of these other things as like， oh， I'm outputting nothing。 Let's open the drain。

0 means nothing， which it doesn't， right， That's the problem。Then no water would ever fill up。

 like whatever signal is being that I really want。Can't be there。

think I made I think the analogy just didn't land now because I messed it up the first time。

The point the real question I have is， do you understand the general idea of the Z state？

 we are outputting a0， we are outputting a1， or we are outputting nothing。Okay。

We're thinking the openness of the drain。Requires the tap is on no， no。If this is Ram。

 do I want to output put a 1， If I want to output put a 1， I turn the tap on。

 Do I want to output put a 0， I want to sink that line， meaning I open the dream。That's what I'm。

 that's what it is。Let's if that didn't， if you're left going like， wait， what， yeah。

 I mess the analogy up the first time。 and now it's conflicting。 it doesn't matter。

 All that matters is that we understand that the Z state is this like third state。

And we know why it's important because zero is not the absence of a one。Zero is。Connected to ground。

Connect to voltage source， connect to ground。Or nothing， no sigma， okay？

And it was visually represented as like a gray line。

 It's very important that we don't ever try to put multiple outputs onto the bus at the exact same time。

That's the key thing here， because if we do， we're going to have a problem。So。Lets， I can click this。

Back。

![](img/276a6204481ba0cb69a1cda616e54b58_1.png)

Here is a design。 have a look at this， let's just do that。Okay。What do we have going on Actually no。

 I'm going to give you 30 seconds look at this， try to make sense of what's going on。

 and then we're going to talk about it。 I'll give you that you are absolutely capable of understanding what's happening here。

😡，All right。So。First， over here。Is what in fact， maybe I even have pictures a follow up picture。



![](img/276a6204481ba0cb69a1cda616e54b58_3.png)

Yes， so。Alright， alright。Here。Is what I'm going to call my data bus。All right。I can toggle。

These buttons。However， these buttons are actually try state buttons。 I can either put a one on it。

 a zero on it or nothing。 That's going to be very important。

And I'll show you examples of why it's important as we go。 So this is a data bus。 Okay。

 I can put data onto the signal line， and then this is a four to one merger。And then down here。

 all I have is just like the， the opposite， right， a one to 4。 And then I'm just showing the output。

 right， So if I go here and toggle these things。These will light up accordingly， okay。Yeah。

But there's more components here， and these components can output put information to this line as well。

 Me those could be。 we could have this in a state where all of these are off in a Z state。

And these could still be on depending on what data is in here。We'll see examples of this as we go。

So this right here is like our data bus。Here， this is a RA component with a single data line。

This is a register。And the register has a driver here to control when it's actually outputting。

 because if you remember back to when we were playing with registers。

 registers were always outputting their data。Whatever data was stored， it was always outputting it。

 so we want a little bit more control over when the register is actually outputting the data。

 so we just throw a little driver on there and we can turn it on or off。We've got a clock signal。

Down like this， it's connected to the clock on the components that need a clock。Both of them。

And then， we have。Two control lines here for RA in。

 when do I want to put data into RA and then RAM out， when do I want to output data from RA？

Similarly for the register， I've got control over when I want to put data into the register。

 when I want to output data from the register to the bus。Okay。And then finally up here， we've got。

Two signal lines。To control which memory address in RA I actually want to read or write to。😡，To from。

 right？So。We've got a bunch of different like components here now connected to the same thing。

 Up until now， we've only looked at like。You know， we built some like logic circuits where we controlled inputs and outputs。

 we built registers， latches， and RA， but we were always dealing with individual components。

Individual components。Now I want to control multiple components at the same time and have them interact with one another。

😡，I have four data lines。And two input lines。Can anyone tell me would the shape of this Ram be？A box。

 Yeah， sure。 but like maybe my question's unclear， remember how。

How much data can be stored in each memory address based on what you see here， what would you guess？

In total， yeah。So row， each memory address can store how many bits， for， y。😡。

It's a pretty good guess based on the design of this， right。

 because I could only put like four pieces of data in there， four bits。

And then how many rows are there。 Well， here I've got four。 Why。

 well because I only have two address lines and I can only address  four unique things，0，1，2，3。

 right The fact that it's 4 by4， that does not need to be even。 This could have been4 by 8。

 This could have been 8 by4。 Well， yeah， and so on and so on and so on。

 but I've just got it 4 by4 for simplicity。Keep seeing emails popping and I'm freaking out。All right。

 so。Yes。I guess kind of， but I've never really heard it referred to as a bus， it's just the clock。

 but I guess it kind of is because all the components should be hooked up to that same thing。

 but it's only ever like the clock。🤢，But I suppose yeah， that's an interesting observation。

 It kind of is like a bus， right This is a line that carries the clock signal。

 so it's like the clock bus kind of。😊，don， and the data is only ever going to go in one direction。

 So if there's no like reading or writing， we're not going to output information back to the clock。

Anyways。Any other questions about what we see here？Based on， okay， what do we have done here？

Let's see。😔。

![](img/276a6204481ba0cb69a1cda616e54b58_5.png)

All right， above is a RA component connected to a registered component via data bus with this configuration data can be input into the system via the input buttons。

 the memory address， the memory address， the memory address， the RA components。The memory address。

 the RA component is referencing is controlled by the address input buttons。

 that does make grammatical sense。Finally， the components are controlled by turning on off their inputs and outputs via those like little control signals。

F。Notice how the register only has an input enable on the component itself。

 And we had to actually add this driver to create that like output enable entirely fine， right。

 You can think of these two components as like。😊，One logical unit together， right， input。

 output and output is controlled by the separate driver。

here how the component signal lines are connected is important， not the actual physical layout。

 What I mean by this is the fact that Ram is up here and the register is down here and the data lines are over there。

 and the control signals are over here。That's entirely up。

 We can move these things around that doesn't really matter。

 All that matters is that they're hooked up this way， okay。I just thought this was a nice layout。

the the。Okay， the location， okay， within the layout are three physical separate buses。The data bus。

The green area。The address bus， which is only ever connected to one component here。

 but this could be different。And then we have got this like the control bus。

 which there's only four lines here， but this really is like the control bus， okay？

These are the control signals， control lines， control， control control。Address， memory addresses。

 memory addresses， memory addresses， and data， data， data， data， okay。

So what are we hear for transferring data between components。 Yeah。

 that's what the database is in this configuration。 There are four data lines。

 but more could be added。 the fact that I have four。

 It's arbitrary data could be input in the system through the buttons。

 The data buttons are try state and the output of the button can also be seen at any given time。

 These， of course， are not necessary。 they're just there for us so we can see okay what data is actually on the bus。

 You' will notice that within digital when you run this。Like if I have。The pattern。Like 10，10。

 that's 10， right，8，9，10， right？You would usually see on digital like OX。0， a or something。

 So like that means 10。 It's a nice way to represent it， but I just。

I think it's nice to see like the bit patterns。 So I like adding the little the output circles there。

So here。There go， the address bus controls which memory address Ram is currently looking at。

 this is for both reading and writing。If I want to write to memory address one。These should be 01。

And if I want to write， that means I want ramen。If I want to。A read from Ram。Output from RA。

And I want to output memory address too， I would say OK10。Output。Okay。This just says， okay。

 what row are we looking at， what memory address are we looking at？And then this controls。

 are we going in or out， That's what that's doing。Here， there's no address line。

 a register is just to register。😡，Okay。How many bits can be stored in this register？

It's not a trick question。Based on this layout， what would you guess， it's fine if you don't know。

 I just thought， you know， you should be able to guess。 It's not a trick question。

The answer is simple， how many bits can be stored on that register？4our。

How would you know four well assuming this is a correct configuration， y4。

 well if there's four data bits on this one line。A better store for。

If it didn't and I tried to hit run， digital would be like， mismatch， you said there'd be whatever。

 but there's so many and whatnot。 and then the control bus controls when individual components are reading from or writing to the bus。

 here each label IRO to specifyify input output。The way I like to do it is like input is into the component and out from the component。

Some people like it could get confusing because it's all relative， right， If I'm thinking of the bus。

 input outputs different， right， am I inputting to the bus， Well that would be outputting from Ram。

 So it's a relative designation。 But by convention， I will be like the I and O。

 I'm gonna follow is like。😊，From the perspective of the component， all right。

So how would we load data in NeRA？😡，Consider how we would do this。 Well。

 we're going to need to manipulate a couple of things。

We're going to need to manipulate the address lines， right？ Which address do I want to store it into。

 I'm going to want to manipulate the data lines somehow I've got those buttons。

 So like what data do I want to put in there？ I can control that line And if I want to put data into Ram I need to control the control signal。

 So there's a lot going on。😡，But I can do that by manipulating those signals。😡，Okay。In fact。No。

 we'll revisit what I was about to say。 So probably the best explanation with an example。

 let's add the value 0，0，01 to memory address 0。And then we're going to put the data 1000 to memory address1。

😡，ok。Why am I doing address0 and address 1 doesn't really matter Why am I inputting the values 1 and8 doesn't really matter。

 I'm just doing that so how would I do that Well， Here's how I would do it。😡，Is I would configure。

Here's a convention we're going to follow。I'm surprised this is actually like this。U。

Each row will correspond to like one clock cycle， okay？I include the C pulse， but in general。

 each row corresponds to a clock cycle， this is going to be important。

So how would I want to configure all the bits， Well， I want to do RA in RM in。

 I know in the picture was labeled RAM in but。😡，There's only so much horizontal space， right。

 So deal with it。 Same with the register R G for register。 Hopefully you can figure that one out。

 So we want Ramm in to be high Ramm out better below the register better below the register better below address line should be 0。

0 because I just conveniently want to write to memory address 0 and 0 and the data I want to put into memory address 0 is 0。

0，0，1。 Now， nothing will happen on the system until the clock pulses。 Alright， but again。

 each row corresponds to a single clock pulse。 So if this is a configuration。

Then that data would be loaded in there。😡，Similarly。

 if I want to then write the data 10008 to memory address 1， what would I do well ra in again。

 ra out 0， rid 0，0， address line 01， and the data should be 1000 okay？😡，Cool， and then again。

Now it actually gets stored， all of these bits would need to be configured this way when the clock pulse happens。

 it gets stored。It's pretty cool。In fact， look。Look at this， it's just zeros and ones。

 I'm talking about control lines。That are just low voltages and high voltages， right on or off。

But at the end of the day， we're representing on and off with zeros and ones。😡，At this moment。

 I want there to be a bit of a click for you about like， oh。

 everything in a computer is zeros and ones， how does that work？😡，Like just like this。

 that's what's happening。Some of those zeros and ones are data。😡，Some of them were address lines。

 which is just data。😡，And then the control signals， which is also just data。

But they're depending on what we want that data to be doing， yeah。

That's what's happening inside the computer。 By the way， by doing this。

 we are programming this system， we are， I'm not being obnoxious with my terminology。

 that's what we're doing。😡，So here's like showing how I would configure it， right， okay， on， off。

 off， off， off， off， off， off， off， on。😡，And then similarly， same here， but change it to 1 and 100，0。

Cool， right， I think that's pretty cool。So if one wants to now verify， okay。

 did we store that information？What do you think we would do？

Now what we would do is we don't want to read or like part of me， we don't want to write to Ram。

 we want to read from it。The registers we leave alone。

 which memory address 00 and what should the data lines be Z I don't want to put data onto the bus。

So I set it to Z， I don't want it to be a0， I don't want to set it to a1。

 I want to let it to a high state。😡，Because the values that I put on here is information I'm putting onto that signal line。

 I don't want to put information on that signal line， I want Ram to。😡，Okay。

So how would that configure like that？And I think this is better with an example， so let's open。嗯。No。

 don't look at that。No noはまです。One of these must be that design。4 by four Ramage。Nou。

Maybe it's in the different。Oh， I think it's under my bus。No。Now， layout。Ram register， okay， yeah。

 there we go， cool。So。Okay， what do we want to put into， let's have some， I know I said 1，0，0。

0 and whatever， but what data should we put into memorymo addressra 0？Somebody tell me。

 just give me a bit pattern。6。No bit pattern。0。O。0，1，0，1， so that's five， right？By the way。

 if you didn't notice， if you shift bits to the left。That's called a bit shift。

 you double the number。10，10 is 10。Why does it double Well consider if you move every bit over one。

 you double its value。 And if you do it to every bit， you double the value。

 Like if I had the number 24 and I doubled each digit to 48。 Why doubled the number。

's that's the same idea， right。Now here we're doing it with。The place， because it's binary。

 But anyways， we're doubling the numbers。 It's kind of neat。 Anyways。 So where。

 what memory address do we want to store this into， Let's do 0。 So Ram in。Clock pulse there。

Oh and here's what I mean， see how there's a five there。It's because the number five is there。

So let's now put。1，0，1，0。Into memory address。One，Now you'll notice that I've left Ram in high。

 that won't matter until the clock pulse， okay， so like I want to leave it high。

 so I'll leave it high。嗯。Clock pulse， there we go。And then what do we want to put an address to？

I don't know， let's put in215， okay。Addres 2， clock pulse。In address 4 or3。There， we'll do。

What number is that，9， right？Clock pulse， cool。 So now turn that off。呃。Now， one thing that's neat。

 though， by the way， is Ram in， even when Ramms in。

 nothing will get stored into RAm until the clock pulse Ram out's a little different Ram out will output to the bus。

Before any clock pulse。 And that actually makes sense because like， imagine that。We want to。

 we will do this in a moment。 We want data to go from Ram to the register。

The register will read on the clock pulse。So the data has to be there already。😡。

And how will it be there already while the Ram can output like before the clock pulse？

So now I'm not going to do it right now because I would crash this run here。😡。

So let's go back to zero， these are not tri state because that won't really matter。These are have 0。

0，0，0 on the bus。 The number 0 is on the bus， the bit pattern 0，0，0，0。If I output from RA right now。

 if I click this button I would。Crash it because I am outputting a zero or inputting output。

 whatever。 I'm putting the number 0 on to here from here。😡，And I'm trying to put。

 what did we put in here，5 in memory address 0 was 5。 I would also be trying to put 0，1，0，1。

It would get malmeed up。 So what do I have to do， It's important that I put this into the Z state。

There。We can see it's the Z state cool。Now when I hit output。We see 0101。Gool。

Now what can I do with this Well， oh here， and we can also just go have fun here like， okay。

 there we， there's that one。There's that one， and then there's that one。

 right that's all the data we stored。But now I want to put some data from- okay。

 what have we done so far， we put data into RA。😡，And now we've gone data Outoram。😡。

But for the fun of it， let's put data from RA into the register。😡。

Not from me to the data lines to the register， but let's go from， okay。

 we went me to RAM and then RA to the register， so what memory address do we want to put into the register？

😡，You've got four to pick from。Zero， now come on。You picked the wrong one。3， okay。Okay。

 we're going to output， now how do I put that into the register， what we input into the register？

So the data on this here is9。😡，So nine is hanging out right here， right here。On the bus。

 I clock pulse。Now。Presumably， it's saved in there。 Well， let's check。 turn that off。Turn that off。

This won't matter。 The state of this has no effect on this。 Okay， let's output。If we did this right。

 what should be output9？Cool， let's go， yeah。We are doing this by toggling these switches。

 these toggles。😡，But these are just zeros and ones。

And zeros are ones are what I'm throwing around here。So this can manipulate zeros and ones。

 and we're manipulating this with zeros and ones。Ptty cool。

Fly there was a way to get itself to control itself， right， wouldnn't that be cool？

Hold on to your hats， we'll get there in a couple of weeks。Anyways， okay， out， cool。Now let's say。

 okay， we had nine sort of memory address 3， let's go and put that nine in a memory address one。

 let's just overwrite what was in memory address  one， okay， just for fun。So we want memorymo just1。

😡，That's still Z。 We want to output from here。 So the number9 is there。

 and we're going input into memory address 1， the number 9。 What was in memory address 1。

 I think it was the number。 No， it was 10。0 had five， didn't it， Yeah， Yeah， I think one had 10。

 right， I did 1，0，1，0。Okay， you know what， No， let's find out。 Let's find out real quick。

Memory I just one， yes， head 10， hey。So we're going to output from here， input to Ram clock。Okay。

 stop， stop。Now what's okay。Based on this， zero should have five， right？One should now have。9。Yep。

4 should have 9 and two should still have 15。 Co。 Co， Look at that。 So with the register， we。

 we have this like temporary spot like this hand。 So now with the Ram and the register。

 I can like move data around。It's pretty cool again， all controlled with these zeros and ones。

We programmed this little circuit。There's no automated process here， we had to click that clock。

 but by following those bit patterns， what should those signals be， clock pulse。

 we're able to go and like manipulate what's happening here， which is pretty cool。Now。

 what would happen if- so this is outputting data？😡，If I click this， we're going to have a problem。

Okay。Bong。Why more than one output is active on a wire causing a short circuit。

That's what would happen， that's the importance of that Zed state。😡，Or just。

Not only the importance of the Z state。Well， yes， that clearly shows the importance of the Z state why we need to control when this is actually outputting。

But that's what would happen if we tried to do it， right Similarlyly， unless we can rerun it。

 if I tried to output to here。And yeah， there we go。Now you might say， how come it wasn't unhappy。

 it was just conveniently that these were all zero， so there was no conflict。

We just got really lucky， right here？Like， how come it's not crashing。 They're all。

 Everything is outputted。 like data is getting added to the bus from the register。From Ram。

And from here。What's going on， Well， I don't really know。

 but my guess is digital will only discover that there's a problem。When the signals don't match。

 everything that is being added to the bus is zeros everywhere。

It only notices something's wrong when like， whoa， something doesn't match。Which makes sense。

 I suppose。And isn't it nice， it's like， hey， red， very good problem。All right。

 lets you know which one was the problem。So any questions about what we just observed？😡，The ciric。

 the sort。The short circuit here happened when you， I think9 was on it though。

 and I think when you turned register on， I think output from register， I think it was also。

Let's find out。 let's for fun， right， Let's put。Just one into Ram zero clock， okay？Now。

So here it looks like it's。Yeah。So I。Was it not， I can't quite remember of the register。

Something exactly。Let's put nine into there ra in clock。Let's put it into the register as well。Clock。

And now let's output。O put seems happy with 9。 There must have been a conflict somewhere。 Either way。

 it looks like it's only going to discover the short circuit。Wen。

Like there's a different difference in the signal， right。

 Like if everything's output putting one and everything's one on that line， I guess it's safe。

 right because I guess at that point there wasn't a short circuit created， right， but anyways。Cool。

 any questions about any of this？I think that's pretty cool。Now we are like， look。

 everything we've done up until this point。Was computer science？😡，But I feel it's like at this stage。

It's a little bit more obvious how like， oh yeah， by manipulating these things。

 we can control how the data is moving around。 It becomes a little bit more clear。

 at least more close。We're still several layers of abstraction away from like what we're used to programming。

 right don't get me wrong。😡，But I mean， this is as close as we've gotten so far。😡，Where we're headed。

 by the way， is we're going to make a fully functional turning complete。😡。

Eight bit computer that we can program。😡，And ideally， I don't know if we're going to get there。

 I think we will， we're going to also build an assembler for it。

OkayWhat's cool about this is every piece of code you've written。

 let's talk like a traditional language like C。 Okay， Newer languages have like a virtual machine。

 So there's a little extra layer there。 but let's ignore that for a moment。 Let's say it's C， okay。

With C， you go back a long time ago and you want to program a computer。

 you are setting switches high and low。😡，Kind of like this and you hit run。Now。

 that's a pain in the ass。So people started going like， okay， if I want to add that would be okay。

 the pattern，0，1，01 means add， why don't worry about it。

 and that would depend on the architecture of your system right， but like okay。

 that means a and then what do I want to add Well， this bit pattern and that bit pattern That's kind of a pain So people created assemmbbllerers and assemmbbllerers are。

Like slightly nicer where instead of saying 01，01 to add， you would say， okay。

 add an add really is like a find and replace like your assemmbler is doing like a find and replace。

 find the pattern add and replace it with 0101 right That's all it's doing。

 but it's definitely a lot nicer to look at than like bit patterns。

 So that's an assembler would take those like tags and turn it into machine code the zeros and ones。

Then the layer of abstraction after that was like。Programming languages like C。

Where C could take more of a high level language。😡，And turn it into like the zeros and ones。 In fact。

 interestingly enough， there's tags for are there's like options for your C compiler to say assemble this to or sorry。

 compile this to assembly。So you can compile it and then look at the assembly code。

And then the assembly actually is turned into the zeros and ones。Now。

 you are used to working at a high level language。 Some people call like， see a mid level language。

 It's a high level language。 Okay， assembly is like a low level language。

C high level it they call it mid because like， oh， okay。

 you can get a little bit more control over it。 so okay it's less high than it's nonsense。

 So we are going to work towards the assembly level in this course。

Everything that you've been doing up into this point has been at the compiler level where you write code and it gets compiled that runs on your machines。

 We're building the machine， and we're gonna to write our own assembly for it， which is really cool。

😊，Anyways， we're working on our way towards there， Any last questions？All right。

 I'll see you all later。

![](img/276a6204481ba0cb69a1cda616e54b58_7.png)