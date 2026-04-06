# 【全集】圣弗朗西斯泽维尔大学-计算机组成原理-中英字幕-1080P-p11-Lecture-11---寄存器与随机存取存储器--BV1iNwQzZEff_p11-

Alrighty。Well， this is where we left off last time we really stopped with the idea of a D latch or the D flip flop actually。

 and remember that the D flip flop was great in that whatever signal was coming in on the data line would get latched in would get stored。

In that design。Every clock pulse， but the issue there was that。Well， what if we don't want？

Usually what happens is we have a data bus， which is a one giant。Signal。

 one giant collection of signals， one for each bit。

That is the main thing that transfers information around the system and like everything's hooked up to this bus。

 if data is being sent to somewhere， it's coming from the bus。

 if data is being sent from something to somewhere else。

 it's going to the bus and the bus is what transfers it around。

So there's all this data on the bus all the time， but we might not want the data from the bus to be put into the register。

😡，But the way the D flipflop is designed is whatever data is there， every time there's a clock pulse。

It gets latched in。 We don't want that to happen。 We want a little bit more control。 So what we do。

Is something like this？Now I'm actually not 100% clear on why this is the design。

 but this is a design for a register。😡，What we're doing is this is the D flip flop， okay？😡，But。

Notice that it's output， it's okay， it's output， it's output。

 I'm ignoring Q not because we don't really care right now。

But you'll notice that its output is being fed back in to this， what is this called？Who remembers？

A multixer， select one of these signals to send there。So it's a multiplexer。

It's a multiplexer with an enable bit， it can either be0 or one。😡，When it's zero disabled。Really。

 it's a select bit， right， but I'm thinking this is like an enable for this design here。

When it's not enabled。😡，The data that gets latched in。Will be itself。

We just reload itself into there。😡，When it's high， meaning we are enabling it。

The data from the data line。Goes in this and gets latched in。

 So either we restore what values is in there。Or we overwrite whatever values in there with whatever is coming from D。

哥。Now， why is it that we need this looping system here， right？ Well。

 I'm sure we could come up with another design for this system。But you could say， well。

 either store the data that's on here， right， or if I disable。Like。Why could I not？

Do something along the lines of。Here we go。Like， imagine I have this D。Flip flop D。



![](img/3b0d0716ef40a48848a86c94d2499057_1.png)

Clock。Q， okay。Why do this whole looping thing and not just have like an and gate with like an enable signal。

 the D signal， and then whatever the clock is coming from。😡，Why not do something like this right。

 why go through this whole rig ofmarole of looping whatever's in there back into the thing？😡。



![](img/3b0d0716ef40a48848a86c94d2499057_3.png)

If I can just set this to zero， we disable whatever that data bit is。😡，But remember。

 why is this important because every time the clock pulse， it stores whatever's here？

So if we disable the data bit， disabling it is setting it to zero。😡，And every time that clock pulses。

 this would get set to zero。

![](img/3b0d0716ef40a48848a86c94d2499057_5.png)

So we have no way to really disable the input， all we can do because this latch is always going to read something。

 it must read something。😡。

![](img/3b0d0716ef40a48848a86c94d2499057_7.png)

A zero or01。If we want it to store whatever's there， we actually just restore itself。

Because the clock pulse， it's going to store whatever's there， if we disable the data， well。

 that's a zero， and then we store a zero。😡，No good， we need that funny looping thing。

 we need that feedback。Any questions about that？We need it because if we just had a way to disable this。

 disabling the data would mean setting it to zero。😡。

How would I know if it's disabled or if the data line was 0， either way。

 we're overriding whatever is going in there。

![](img/3b0d0716ef40a48848a86c94d2499057_9.png)

We need that looping thing。All right。This type of structure is called a deep flip flop with enable and can be used as a register。

 so this is like our basic unit of storing a bit。The two data lines are D。

 the actual data line and Q， whatever was stored in there。

 the multixture in front selects via the enable， the enable signal is acting like the selector bit for which of the two signals to feed back into the register。

The value of Q is relatched into D flip up。When enable is low， the multipator select the Q line。

 the data， the value of D is ignored， the value of Q。

 whatever it is will be relatched into the D flipflop on a clock pulse。

 the value stored and the register is effectively unchanged。You overrite it with itself。



![](img/3b0d0716ef40a48848a86c94d2499057_11.png)

When an is high， the multipleture selects the D line， the value of Q is ignored， the value of D。

 whatever it is is latched into the D flip flop， make sense， happy， sad。哥。Okay。

 one may wonder why you go through the trouble using。In this case， the was low。

 No clock pulse would flip flop high。 Oh， yeah， we could also maybe dis。Yeah。

 the other solution then would be， we kind of talked about this before， the other solution。

 you could say， okay， well， instead of having the enable activator deactivate the data line。

Why not have it activate or deactivate the clock signal If it latches every time there's a clock pulse。

 Why not have it deactivate the clock pulse。 Well， we've already talked about this in general。

You could do this but really leave。The clock signal alone。

 do not mess with it as soon as you add an end gate。

 you add some amount of delay and you want everything to be synchronized as much as possible。

 never screw with this clock signal， leave it pure。



![](img/3b0d0716ef40a48848a86c94d2499057_13.png)

Okay， and this is what I'm saying here。 In practice， it can work。 It could delay the clock signal。

 which can cause problems。 Usually， it's a good idea to leave the clock signal alone。

So what if you want to store more than one bit， that's easy， just string these together。😡。



![](img/3b0d0716ef40a48848a86c94d2499057_15.png)

Right， so here's a8 bit。 right， What am I doing， Well。

 I've got one clock signal coming in that's connected to each of these registers。First of all。

 appreciate the fact that this is this。No internet， apparently， Lu。



![](img/3b0d0716ef40a48848a86c94d2499057_17.png)

See if we can fix that。Action needed， oh no， it's going to make me sign into some nonsense， right？



![](img/3b0d0716ef40a48848a86c94d2499057_19.png)

Well， we'll find out。 Appreci the fact that this is clearly just a copy and paste of this general design。

 right， Nothing here is weird。Just note the clock signal is connected。

 it's the same clock signal connected to each one。The enable signal is connected to all of the multiplexs。

 They are all tied to the exact same enable signal。

 It's only the respective data lines that are different。Cool， right。

 so now I could go along and set all these data bits。To bake one bite。

And then enable and clock pulse， and it'll latch all of that information at once。

What's nice about these designs is they scale really nicely。 You just copy， paste， paste， paste。

 paste， paste， paste。😊。

![](img/3b0d0716ef40a48848a86c94d2499057_21.png)

A register symbol， so whenever you want to go and you want to implement a register。

 something like this。

![](img/3b0d0716ef40a48848a86c94d2499057_23.png)

You could go and implement something like this all you want， but in general。

 we're going to create another layer of abstraction and create a register symbol。

 a register symbol really means this， which of course we know that this really means。😡。



![](img/3b0d0716ef40a48848a86c94d2499057_25.png)

That D flipflop， right， which was， well， in the previous topic。

 but I don't want to hit next because we're going to mess up。So， yeah。

So this is another layer of abstraction， this can mean in a whole register。

 you'll notice that it's got the enable signal， it's got a clock， it's got the data and a queue。

 we don't actually have a queue not anymore because usually when it's being used as a register。

 we just don't really care。You could， if you really wanted it and know okay。

 if you can figure it out， you can just invert the output to have Q not， but in general。

 we don't really care。

![](img/3b0d0716ef40a48848a86c94d2499057_27.png)

Now what's nice about the register is you can go in。And say。

You're going to actually store 8 bits of information so we can have one register store。

 not just one bit，8 bits， or more if we really wanted， you could scale this to。

 I imagine there's some limit inside of digital， I'm not sure what it is。

 but I can actually have this store instead of one bit8， which is nice。😡。



![](img/3b0d0716ef40a48848a86c94d2499057_29.png)

Now to do that， though。Let's go here。Let's just really quickly memory， probably under register， hey。

 every we go。Wellow。In order to， if you're like， well， how do I have？Input here， like。

 how would I do this， if this because this is a 1 bit input， right， How do I do that， Well。

 you can do it with something like a， there's a couple of options。

You could do it with a splitter merger where we can have eight of these。Merge into one8 signal line。

Oh man， this is tough with。See if I can get it going。

Some of you were getting really good with the track pads， but not me。

And then we would want this to be how many input signal，1，1， one， one， one， one， one， one。

And you can do。 And then because the spacing is weird， you have a couple of options here。

 You can increase the spacing on here。 spreading。 you can make it too to make it fit nicely if you really want。

 or here， what I like to do is go down and make it the small shape。Also。

 I think I showed you this before， but I'll show it to you again if I call this like D0。

 check this out。If I go here and I paste， it'll automatically。Add numbers。

Whi is kind of nice that it'll automatically increment， there's a setting in digital。

 I think if you go up into edit settings where you can toggle this on and off。

 like we're automatically increment labels。But。It's a pretty nice little feature there。

 So you don't have to go in and change all the labels。Comes in handy。Yeah。So there we go。

 how come that one figured it out anyways？You get the idea。 So here's how I can do eight inputs。

 Similarlyly， I can do。821，111，1111 right and then that's how I could do the outputs Another thing you could actually do is you can actually go here。

 check this out。嗯。Wop。Let's just get rid of this。I'm going to show you because I think it's cool and it's worth knowing。

So if I go here and say this is eight data bits。You can actually go here and change this to be eight。

All right， now that then makes you wonder， well， how on earth do I？Oh，8 B。

 I need to change this to be 8 B as well， no。When I do this， you're going to be like， well， how do I。

 as soon as you go to do like toggle this， you don't get to toggle it anymore because it's 8 bits。

 you click it and it's like， well what do you want the？What do you want it to be？And I can go like。

 I think I can， yeah。

![](img/3b0d0716ef40a48848a86c94d2499057_31.png)

Right。And then it's not enabled， so no data gets stored， I now enable it， clock pulse， Hza 55， right？



![](img/3b0d0716ef40a48848a86c94d2499057_33.png)

Now， also notice like 55。 remember， here's just a reminder of how nice going from binary to hex。

 First of all， OX， that means this is a hex number。O， if it was 0 B， that means binary as like a tag。

 usually to be like， okay this is a binary number。Usually when we're type writing maths syntax。

 if I say 11 base two like that， that means it's a binary number in a computer with like ASCI characters we usually do0 B11。

 that would mean the binary number 11。😡，OX means X。Remember。

The magic of converting between powers of two or powers of the base to another one is what is this binary number？

4 plus 1，5。5 groups of four Bs correspond to 1 hex digit。 If I had a 1，1，1，1， that's 15 in binary。

 that would be F in hex， which is pretty cool。 That's a nice， quick and dirty。

 That's why we love hex。 is it's， it's an easy way to like briefly describe a binary number where it's easy for us to convert in our head。

 It's easier to convert。 I think quickly hex to binary than decimal to binary。

 And it's easy to go from like decimal to hex。 I kind of if it's a small enough number So it's a way to convert a little easier。

 right， We can represent 8 bits here with two to hex digits， which is nice。😊，By the way， pretty neat。

Anyways， so there you go。 This is a nice， easy way to have multiple。Signals coming on， a signal line。

 a single line。

![](img/3b0d0716ef40a48848a86c94d2499057_35.png)

Cool， so。There's the idea of Ram。No。

![](img/3b0d0716ef40a48848a86c94d2499057_37.png)

Going back to thinking of these as one bit registers。

 I know I just showed you how we can make them go to like8 bit registers。

 but let's go back to thinking these are one bit registers if we revisit this idea that we had here。



![](img/3b0d0716ef40a48848a86c94d2499057_39.png)

Okay。Where okay， how are we controlling this， Well， remember this is RA right。

 each of these is a one bit magical thing that can store one bit of information。

 We know what these are now， but this is going back before we knew what these were What do we got going on。

 Well， this row corresponds to four bits。 So it it's a nipbble4 bits。 that's like one4 bit word。

 This is another four bit word， another four， another four bit。 This can store 16 bits。

 but really it's four groups of four bits。So if I want to select the first row will my address line。

😡，This is a decoder， right？ I put in the number like the address line will be 0，0，0，0。

 Well that would go and activate this one， and it could activate this row。

 Every other row signal will be 0， right Because remember with the decoder。

 only one of the output signals will ever be high。 Which one the one we select。😊。

Here to be the address line。😡，Similarly for the output right。

 which ones outputting well notice that based on this design。

 all of the registers are outputting always okay， they're always outputting their value so whatever is stored in this bit column。

 let's say this is the least significant bit so0，1，2，3。😡，Whatever stored in like bit three。😡。

And row 0 is here， here， here， here， I don't know what these are。😡，I don't care what they are。

But there is some value here， each row， bit3 is always being put to this。Multiplexexor。Bit 2， bit 1。

 bit0。But which one do I actually want to output， well， the one I select on the address line？😡，哥。Coう。

Is that clear？😡，Have any questions， thoughts， concerns， comments， anything？



![](img/3b0d0716ef40a48848a86c94d2499057_41.png)

4 by four block of RA， there are four bit memory addresses。

 a decoder is used to select which memory address is active。

Notice how the decoded lines activates all bits within a memory address。

 multiplexs are used to relay the store data out of the selected memory address notice that there is a multiplex feature of the four bits yeah。

 so now we know that D flip flops would work， here's how we can modify this design with something that we actually know exists。

Right so each of these。Is a register， a one bit register， I could achieve this same。

 I could simplify this design by having this be like a four bit register to correspond to the whole row。

 but for the sake of learning about RA， we have a four by four array of registers。



![](img/3b0d0716ef40a48848a86c94d2499057_43.png)

What's going on here， Well， we've got our clock and our clock signal， let's look at what's going on。

 The clock signal is going into each of these。 All of these are connected to the exact same clock。

 That clock signal is unadulterated everywhere。When I originally designed this。

 I used the enable to deactivate the clock， and then I felt really bad about myself。

 so I fixed it because that's bad， right， we don't do that。So here's the idea。

 also we have the data lines coming in。Right。Notice。

The data line feeds into every register of this row， But which one。

 which row do I actually want to store that data into？ Well。

 that comes from this decoder from the address lines。 Which one is being activated。

 Notice that this line is being ended with an enable signal， This is a write enable。

 We want to write to Ram， I know this can kind of sound， Okay， wait， writing， Are't we reading well。

It's all relative， right， if I'm putting memory data into RA， I'm writing to RA。😡。

I know it might feel like， hold on know we're reading from somewhere into RAM， yeah。

 it's all relative right， so this is RAM， I want to write to RAM， I want to put data into RAM。

 I turn on write andable。😡，It activates this and gate。

 meaning whatever value is on here gets relayed。 Remember， an gates are like a great like that。

 This is a one， whatever value this is gets relayed。 Is it a one， Well it'll be a1。 If it's a 0。

 It's a 0。 Remember， that's the annihilator， right， of an and。True and whatever is whatever。Anyways。

 only one of these will be high， though。 So only one of these signals will be high。

 assuming right and able is high。So which of these is actually being enabled？And the enable。

 all bits in the same row will be enabled at the at the same time， all registers。

 pardon me in the same row will always be enabled at the same time， so that's putting data into。😡，哥。

Now， how are we doing the output？ Well， the same idea。

 we have the address lines going in to these multiplexors。 remember。

 every single bit in this column is always outputting to this output bit。

 It's always whatever is in here is always here， here is always here， here is always here。

 here is always here， but only one of them will ever be sent out。😡，All right， which one。

 the one that is specified on the address line？But I don't always want to be outputting from Ram。

 I don't want to be reading from Ram。 I want to have control。

 When am I actually going to read from Ram when I want to get data out of Ram。One of these。

 because it's a multiplexor。😡，One of these is always going to be relayed out。😡，Whether it's 0001。

 I don't know， some data is always going to be output。On this line here and this line here。

 On this line here， On this line here， meaning， no matter what one of these rows of data is always being output。

 but I don't want that to be the case。 I need to be able to control whether or not I'm actually outputting stuff。

So what I have here is a brand new concept， similar a new concept， we kind of talked about it before。

 but it's a new idea。 we have this thing here， sometimes they're called drivers。

 sometimes they're called buffers， sometimes they have different names。

 but it's basically I can turn on or off whatevers on here。Okay。When the enable signal is low。

 whatever value is here is not output to here。😡，Whatever value is here is not output to here。

Whatever value is here is not output to here and here。

 So this basically is turn turn on the signals or off the signals， but。We've got a problem。What is？

Look。The data here is either a zero or a one right。

 so let's take a moment and think about what's going on。 We've got this fancy thing here。

 it's controlled。😡，The data here is x x is either a0 or a1。Right？If this is off。

 what should be output of here？😡，Zero。But that's valid data。 remember。

 and remember that really that means connecting to ground。

So what is not like don't output whatever this is， but what if this is a zero。

 we're going to output a zero。It's a weird new idea that will become clear very， very， very shortly。

 But the trick is we add a secret special。Third state。It's not a zero， it's not a one， it's neither。

Does anyone happen to know what this magical third state is called？ We did talk about it before。

 but I know some students that took digital。 What do you call it High impedance。😊。

Sometimes also called a Z state。High impedance， meaning it's not a zero， it's not a one。

 it's nothing。😡，And do you remember going back when we looked at that an gate， I made。

 I made a point to be like， hey， look at that signal line between the two transistors。

 It's not dark green。 It's not bright green。 It's gray。That means there's no signal。

 it's a high impeded state， Basically there's a lot of resistivity in there， there' nothing。

 it's not a zero， it's not a 1， it's not connected to0， it's not connected to  one。

 there's nothing there。😡。

![](img/3b0d0716ef40a48848a86c94d2499057_45.png)

， no signal can travel from here to here， whether it's a zero， whether it's a 1 meaning。😡。

If I turn this on and this is a zero， that means this was connected to ground。

 meaning this signal is ultimately connected to ground。If this was a one。

That means this signal is connected to some high voltage source。Some voltage source。

But if this is off， I want it to be connected to neither ground or a voltage source。

 I want it to be connected to nothing。 That's the idea。😡。

And this is where this concept of try state logic comes in。If we go here， let's open that Discd。

4 by four Ram。Cool， perfect。 Let's run this。 So see， look。😊。



![](img/3b0d0716ef40a48848a86c94d2499057_47.png)

See， they're all gray。How come I can't scroll there？They're gray， they're not dark green。

They're not bright green。 They're gray。 You'll notice that all of the input signal lines are dark green。

 but we're not outputting dark green。 We're outputting gray。If we go here。Let's enable read， meaning。

 again， read means output， like we're reading from RA， and now oh， they're dark green。

This is enabled。We output whatever was in here。It's neat。 In fact， you will even notice， who。No。

What is going on？There we go。And here we are。If you go here。

 you can even turn these into is three state input where you can have an input be 01。



![](img/3b0d0716ef40a48848a86c94d2499057_49.png)

High impedance， which is neat， it's important， very important。Otherwise。

 our circuits won't work if we can't have this high impeded state。So it's kind of neat。

When we start talking about the bus a little bit more， this will become a little bit more obvious。

 I believe we've talked about this general idea a few times。

 I've hinted at it and sprinkled it throughout， but we're working towards a more concrete explanation of what's going on。



![](img/3b0d0716ef40a48848a86c94d2499057_51.png)

Still no internet， huh？Let's try a Jerome。 What do you think。

 is anyone else having an issue connecting or is it just me， I had we。

 I had to trust a certificate again this morning， I don't trust anything。All right。

 so there we go so this is the idea， this before we had the idea。

 what would RAM look like if we had this magic way of storing data， what could it look like。

 well now we have this magic way of storing data with that register。Alright。

 so the above figure is a modified version of the same idea here。

 One bit registers are used to store the data。 C signals is included。

 control inputs for the memory address are added。 control inputs for the input data。

 along with outputs are included。 The design also includes control over what data is right into Ram and red from Ram Cool。

 controlling rights。 Now， this is what basically what I just said。

 when using a decoder to select a memory address， one of the decoded signals is always going to be high。

This creates a problem as one of the memory address says， sorry。

 I li this is talking about writing data to RA。 This is talking about the fact that we need these a gates。

 okay。This creates a problem as one of the memory addresses would be written to at every clock cycle。

 even if not intended， thus there needs to be a way to have more control over when data is written in memory。

 one possible way is to have a right enable signal toggle the clock again， don't do this。

This can work， but you'd be evil。An alternative is to have a right enable signal control if the decoded signals are not active are active or not。

 this can be achieved by and an enable signal with each decoded signal below is the figure showing that general idea。

 So here's that idea， right。I have 0，0 selected。 That means this signal is high。

 but right enable is not actually high， meaning that  one and 0 is 0。Now。I actually。

Maybe a week or so ago， I was looking at this design and I realized I was unhappy with it because I could have simplified this。

 I think。Maybe simplify isn't the right idea， and maybe this design really is a good design for us at this stage。

😡。

![](img/3b0d0716ef40a48848a86c94d2499057_53.png)

But can anybody look at what we're doing here？And think what we already know。

 it's not really a trick question， but based on what we already know。

 how could you redesign this to eliminate the an gates？The idea is when this is zero。

I want whatever the selected signal to be is0。😡，When this is one。

I want whatever the selected signal be to be。😡，To be。A one。What could I changed， Any ideas？

A multiplexer。Very close。 remember， a multiplexer takes multiple signals and maps it to one。



![](img/3b0d0716ef40a48848a86c94d2499057_55.png)

I really want。A D multiplexer。What I could do is remember a D multier。As a decoder。

 except it relays whatever the input signal here is to the selected output。Signal， line。

So imagine I put the right enable here and it fed into this。😡，If it was zero and we selected zero。

 zero would be output， if it was one and we selected zero， one would be the output。

Thereby eliminating the need for the an gates， but then we would need a D multixor。What's better。

 I don't know。Here I need one end gate for each signal line。😡，But I would only need one D。

 I don't know。 It's a design decision。 What's better。 I don't know。 Both would work just fine。

 We're getting the same functionality。And isn't it， by the way。

 I feel like it's important to emphasize right now how。You know。

 when you're writing code to solve a problem， you have design decisions to make。

It'The exact same thing here。We have design decisions to make。

 but we're programming in a very different way。 We're programming with these gates and these designs like multiplexs。

 decoders and and gates and registers。 We're programming。Like physically with components。

 which I think is pretty cool， but it's the same idea。



![](img/3b0d0716ef40a48848a86c94d2499057_57.png)

All right， so controlling reads。Similar to the decoder。

 multiplexs will always be outputting the selected signal， however。

 it is desirable to have control when we are actually going to output or read from RA。Here。

 a problem arises， typically several computer components share a collection of signal lines to transfer data around。

 this is that idea of a bus。The bus is discussed later in a subsequent topic。Therefore。

 it's important that only specific components are reading and writing to the bus at a single time。

 otherwise the signals on the bus could become corrupted and lose meaning， right？

Like if this was outputting， oh， there's a zero， the Databu has some important value on it a1。

And I output a  zero， I'm now trying to output a zero in a 1 to the same signal line。

We got a problem， right， No good。 That's why we want that high impedance thing。 I've got a one here。

 and I'm about putting nothing。 Nothing is being attached to that signal。When component the instead。

 if the component connected the signal to the ground， thereby remember， yeah。

 remember when we output it0， we're actually connecting something to ground。

 meaning if there was a one there， it gets sunk to ground and we've created a short circuit。

 we got a problem。In other words， we need a way to output a 0 a1 and nothing。



![](img/3b0d0716ef40a48848a86c94d2499057_59.png)

This is where this idea of a driver or a buffer that's got a number of different words。

 what do they call it in？And here are components。Wirers， a driver， okay， cool。A driver。



![](img/3b0d0716ef40a48848a86c94d2499057_61.png)

A driver is a component， it can act as a switch。But instead of an on off， it's。On。

Or it's whatever the signal is。😡，Or nothing。呃。So yeah， when it's on。

 it relays whatever the signal is to the output， when it's off or not active。

 it's the high impeded state or high Z state， this effectively means it outputs nothing。

 so this facilitates try state logic， 01 and Z， we use the letter Z to mean nothing。



![](img/3b0d0716ef40a48848a86c94d2499057_63.png)

That's Zed state。Therefore， drivers are ideal tool for controlling when Ram is reading is being read from like this。

 right， So here we have a 1，0，1，0， but。

![](img/3b0d0716ef40a48848a86c94d2499057_65.png)

The drivers are not activated， meaning we're not outputting what Ram's like trying to output。Cool。

 I think that's pretty cool。Ram symbol， so we just learned about the register symbol。

 Well now we've got Ram signal or symbols right another layer of abstraction。

 We just went from like and gates to SR latches to D latches to D flip flops to registers and now we're at Ram。

 we just blitz through storing data by adding layers of abstraction， which is good。 We like this。

Digit provides several variations of RA， most of which are not going to be used in this course。😡。



![](img/3b0d0716ef40a48848a86c94d2499057_67.png)

If we go into here components， memory， there's a lot going on here， we've got register RAM， RoM。

 dual port， counter， counter with presets counter， random number generator， EROM。

 don't worry about those RA， separate ports， block RA， bidirectional。

 there's a lot register file and there's a pretty cool one in here too。Oh， come on。Graphic Ram。

 there's a way to do graphics， which some of you I saw were playing around with in the first lab when it would go look at the existing ones right。

 you would just make all those colors anyways， what's cool about that is you could treat RAM is this like array of data and it outputs the values in that array of data to like some like visual representation。

 which is pretty neat。Doing so kind of hides a little bit of like， well， okay。

 what would the circuitry be to go from what's stored in RA？To what's being displayed。

 And there is some circuitry that we would typically have to design。

 but that kind of like hides it from us， which is nice because it gets quite complicated。

 Now we're talking about like video Ram V Ram， which like your GPUs have， right。

 And that's how you store the data and what's being stored and displayed anyways。😊。



![](img/3b0d0716ef40a48848a86c94d2499057_69.png)

过。But the two big ones。Oh， oh， why do I have uppercase in the lowercase， Oh， that's so annoying。

All right， Digital provides several variations of RAM。

 most of which will not likely be used in this course。

 but two that will likely be used will be RAM with separate data ports and RAM with shared data port。



![](img/3b0d0716ef40a48848a86c94d2499057_71.png)

Okay。These are the two designs。 Now， you might be like， when do I like， okay， so they're different。

 Not really one just kind of like。You'll see what I mean， right， Oh， I don't show you。So one。

We have data in and data out。😡，That would be more along the lines of what we saw right here。

Like this， right， did in。Did it out。But。If you consider the fact that。

This is typically what we would have， we would have some bus， and here we have Ram Ram。Right。

 data in， data out， right？Now， if you've been paying attention， you might go like。What do I care。

 I mean， this is the same signal line as it's all the same signal line。 like they're separated， but。

They're not。If data outputted some value x， that means x goes everywhere， right？😡。

The next would be back on the data N right Now remember。

 we're controlling when we're reading and when we're writing。

But when I'm reading from RA and outputting the value x， x is going to be on this signal line。😡。

is that clear？What I mean is。Is there？When I'm reading， read whatever value is here。

 when I'm writing write write whatever I went well。If I'm reading from Ram output to here。

 if I'm writing to Ram input from here， it doesn't really matter。 It's the same signal line。😡。

Because I could draw it， if it was like this， I could also just say like， well。

Like it doesn't really matter where I connect the output to as long as it's the same line。Right？

So the only value you really have。Is， you know， sometimes it's nice to have that visual clarity inputs。

 outputs。 But at the end of the day， it doesn't matter。 It's the same thing。 Yeah。

 did you somebody have their hand up。So here we go RAM with separate data port and RAM with shared data port。

 RAM with separate data ports has independent input and output lines。

 even though they're not really independent， data can only be written to RAM through the DN。

 data can be read from RAM through D out。

![](img/3b0d0716ef40a48848a86c94d2499057_73.png)

Ram with shared data ports， shared input and output lines data is written to and read from RAM through the single data line。

The Ram design discussed above the lines more with the separate data ports。

 but we can modify this by just。Like think to this， right？We can have these lines go back to here。😡。

Right。And it really wouldn't matter。또뜯다 됐다 됐다다。So the style of RA we've discussed here is real RAM。

This is Ram， how I'm not giving you some like cheesy design， this is like Ram。

But this is a special type of Ram called static Ram。 It's very high quality。

 This is the Ram you want。But it's expensive， it's very expensive。😡。

Whenever data is latched in alignment will remain there until power is removed from the circuit。

 no question asked， that's it。But in modern computer Ram， we often find D Ram， dynamic Ram。

 You could get static Ram for your computers and' will work just fine。 It's the same thing。

 And static Ram is objectively better。😊，Until you consider cost。We use static dynamic Ram。

 The details are nuanced。 we're not going to get into it。

 but instead of using a form of latching the data， we use a transistor and a capacitor。

 So the capacitor briefly capacitors are little electronic components。

 you'll see them drawn like this。Two parallel lines。Depending on the type of capacitor。

 there could be variations， right， It doesn't really matter。

 It's important that the lines are the same。 Otherwise you can have like a。Like a power cell。

 that's usually what that means， but anyways。capacitors。

 and what's nice about a capacitor is when you apply a charge， it holds the charge very briefly。

So if you apply a charge to a capacitor， the capacitor charges up and it holds that charge。

And if you turn power off to the system， the chargeip will dissipate， but it takes a second。

A very brief second， but it doesn't when you turn off the circuit。

There will still be a charge because of the capacitors， you know how like when like you。

 turn it off and on again， right you know how when you turn it off and on again， how you turn it off。

 you gotta wait a second， you can't just go off on。

 Well it's because there's a lot of capacitors and charge is stored in your computer that when you turn it off。

 power we're still there for a brief moment that's why you always wait a second。

 make sure everything dissipates。 Turn it back on there you go capacitors。 They're a great way to。

 there're also a great way to be like a lowpa filter。

 but let's not worry about that too much anyways， they store charge very briefly。

 So we can use these capacitors to store bits of information。

 but the problem is they only store the information very briefly。

 So there needs to be some circuitry and logic where we have this like system that goes through and recharges all the capacitors really fast and it's constantly scanning Ram。

啊。Anyways。ButSo like this Ram， this is the static Ram。 This is real deal， right， This is awesome。

 But in practice， we use a cheaper and just fine Ram called dynamic Ram in practice。

 But static Ram is like nice stuff。😊，Cool， do we have any questions about RA？All right。

No because we don't have Internet， let's do an activity really quick。Draw me。Draw me。诶。

A one bit register。Using a D， you can use the abstract idea of a D latch。In your one bit register。

And you have to have it handed in me by。Before 1020。By the way。

 last time people didn't get perfect because you didn't label things， if you don't label things。

 I don't know what's an S， I don't know what's an R。Here， I won't know what enable CQ。

 I'm not guessing， I can't make a guess for you， so make sure you know， and straight lines， no。

 not straight lines。😡，Don't forget your Dave student number and don't hand in anything for anybody else。

I mean。Draw me a 1 bit register， I don't care where this design comes from。

 just draw me a1 bit register。잘。By the way， I'm only going to say this to everybody because I always see this happen。

I just see people are sitting there and then they turn their head to look at that screen。

 but remember， no matter where you're sitting in this class， if you look straight ahead。

 there will be another screen。So you don't need to crank your neck。Right。



![](img/3b0d0716ef40a48848a86c94d2499057_75.png)

I guess I'll stop recording now too， no need for this。

