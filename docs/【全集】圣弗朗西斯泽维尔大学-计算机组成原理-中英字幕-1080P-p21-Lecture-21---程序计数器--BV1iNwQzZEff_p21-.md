# 【全集】圣弗朗西斯泽维尔大学-计算机组成原理-中英字幕-1080P-p21-Lecture-21---程序计数器--BV1iNwQzZEff_p21-

Okay， so。This is where we left off， right， the system so far， we have you know。

 ability to add data to the system。

![](img/6adf0051981abd500deefb6e6908666f_1.png)

Our two registers， our little ALU， which is a very simple ALU。

 It's basically an adder where we can make it also a subtractor。

Our address register in Ram so we can store information。 We can add stuff。

 and we get output information， which is nice。 I mean， obviously， before down here。😊。



![](img/6adf0051981abd500deefb6e6908666f_3.png)

We were outputting information。Kind of like the spirit of what these two things are is a little different。

 this was more of like let's observe what's on the bus。Right。

 because this is always showing what's currently on the bus。 And it's just therefore。I don't know。

 we can see how it's changing， right， You look at this and you're like， what number is that go。

 and you're like， oh I don't know。But output register。 Well， that's like。

 what is the computer actually like intending to be outputting。

 So that's what the output register is doing。

![](img/6adf0051981abd500deefb6e6908666f_5.png)

So we've come quite a ways。

![](img/6adf0051981abd500deefb6e6908666f_7.png)

So right now。Okay， we can clearly see。 And obviously， in that last image， let me go back real quick。



![](img/6adf0051981abd500deefb6e6908666f_9.png)

Somehow back， how do I do this？What's the hot key for back these days？Whatever。

All the control signals down here。Sometimes you'll hear me say like control logic。

 Sometimes you'll hear me say control signals， same idea， okay。



![](img/6adf0051981abd500deefb6e6908666f_11.png)

I think there is like a nuanced difference， but it's not too important for us right now。

So the control signals。Okay。By turning these on and off。Hitting the clock， things will happen。

And it's great in all that we have the ability to。

![](img/6adf0051981abd500deefb6e6908666f_13.png)

Like manipulate these signals， manuallyly。Paulse the clock， and things happen。 We move data around。

 we do addition subtraction， we move data around again。 we output data great。

But we know that when we're using a computer like the computers we have。Like obviously。

 we write instructions and then the system goes and execute these instructions automatically。Right。

 we say， go add these two numbers。 You didn't have to go say， add the numbers by going like， okay。

Clock。You didn't do that， that's ridiculous。

![](img/6adf0051981abd500deefb6e6908666f_15.png)

So we clearly need a way to work towards being able to give instructions to this system to have it go do things automatically。



![](img/6adf0051981abd500deefb6e6908666f_17.png)

Where the system has the ability to manipulate itself。AndThat's a big key thing。

 And that's kind of what we talked about near the end of the last semester。 Our last lecture was。

Like with the power to like manipulate like self reference gives you the ability to like manipulate yourself。

 But it also creates kind of like those little conundrums of paradoxes。

 I don't know if you'd call that a problem。 But， you know， with that， like with the like。

It's like this necessity。 It's， it's this really like interesting thing to me， where。

In order to have。This self reference to be able to do things like really interesting and solve complex problems。

 And they create these complex systems where self reference， you know， we have self reference。

 like you and I have like， we have self reference as well。

This this is a very important feature of these sophisticated complex systems。

 which is a really good thing。But。😡，With that， we necessarily introduced the problem of creating things like the paradoxes。

Maybe calling the paradox is a problem isn't really fair， I don't know but。Like， oh， sophisticated。

 complex systems， good。But as soon as we get that， we also introduce paradoxes。

 So that's kind of interesting。 I always found that a really interesting phenomenon。😊。

And I want to make sure it's clear that I'm not talking about like computers。 I'm talking about like。

Within our universe and the set of rules that exist within our universe。Like。

We introduced the self reference。But with this amazing power， we introduced this like evil beast。

 these paradoxes that has to come with it。Like they exist， it's interesting。



![](img/6adf0051981abd500deefb6e6908666f_19.png)

Anyway its back to computers。Okay， so we need。We need a way to write instructions for our computer。

And we need a way to keep track of the instructions。 We need to， you know， you know， like。

 we want the instructions to execute one at a time。 And so there's this idea of a program counter。

That we're going to need。And the program counter is a very simple。Module on the computer。

What it does is it knows。Let me hit pause。Eventually。Let me hit pause again。

 Ram is going to be filled with data and instructions， right。

I've shown you examples where the contents of Ram was data， right， Like I showed you like。

 where I hit run， and I went and put like 15 and 4， right。

 And I loaded 15 into the register 4 into the register， Right， That's the data。

 But we also want to be able to like put instructions in Ram。 We want to be able to store like， okay。

 go add these two numbers together。 I want to， I want to put that into Ram。

 And the computer can go and be like， oh， the first instruction is go add these two numbers or something。

😊，So I need a way to put instructions in RA。And each instruction is going to be stored sequentially。

 That's how， you know， that kind of makes sense。 Run line 0， then line 1， then line 2。

 and then line 3 and so on。 Okay， or in this case， it would be address 0，1，2， and so on。

So the program counter is going to be a module in the computer。

Where we can say the value in this module， it's going to be a register。

The value there is the address of the next instruction to be run。

 Not you might want to call the current。 the next it's kind of like an edge case。

 we'll discuss that in a moment。 but it's always going to store the value of the next instruction to be run。

And then after we get that next instruction。And we say， okay， we need to， let's say we start at 0。

 Go， go run。 The program counter contains the value 0 because that's the next instruction to be run。

 The first one。We go load it up， what should the program counter do？Program counter。

 What should it do， What do you think。It's your increment account。So what comes after zero？😡。

It should just。Turn into a one perfect。 So now it's got， well。

 the computer's going and doing its thing to execute instruction 0。It's going to be like， well。

 I should also become like one， because that's where the next instruction is going to be。

So this is the idea of what we want the program counter to be， but。You know， like。

We also want the ability like， look， if we want to get。

The value out out of the program counter to go， okay。

 well what the value what's the address of the next instruction？Z。

I need to get information from the program counter。Turns out， and we're going to see why as we go。

 But it turns out it's going to be very important that we have the ability to put information into the program counter。

So if the system is like my next instruction is like address7。😡，And then the system itself goes。

 actually。Your next instruction should be。Address zero。We have the ability to change。

 The system has the ability to update where its next instruction actually is。 We'll see why shortly。

 But here's a spoiler， like loops。 right， You want to repeat the same chunk of code， a loop。Now。

Has anyone ever heard of this idea called a go to？So in some of these older programming languages。

Instead of like having like a formal loop， you could be like go to line yada yada， right。

 And then there's like this long history of like， why this is a stupid idea。

Well you should never use GoTos。And people have used these ideas of go to is why like the continue keyword should never be used。

 even though continue or having breaks。嗯。yeah， having breaks or having like early return。

 people have used this argument in that case。 But， that's actually a bad argument。

 So don't fall into that。 But long story short， people will like never use go tos。 Well， turns out。

We don't really have that option when it comes to how we're going to be programming our system。

 we don't have the sophistication to do anything beyond effectively a go to but。

I'm getting ahead of ourselves。 Okay， long story short。

 program counter needs to store this instruction of the next。Or the value of the next instruction。

 the address， value of the next instruction。Allright， so as of now only data was stored in RA。

 however， RAM will eventually store instructions in addition to data。

 although instructions are technically data。And really， at the end of the day。The information in。

 it's even worse than that。 The information in Ram is just low voltages and high voltages to be interpreted however one wants。

 But more on that later。These instructions are going to be retrieved from RA one at a time。

 so the system can execute that instruction。Now， you may have also noticed， though。

 that like when we added those two numbers together， there was several steps involved， right。

 They took several clock cycles。We didn't just say， okay， go add。

 We had to like put data in the registers， output from the ALU。 you know。

 like there were a couple of steps involved， but okay。

The program counter is a component that keeps track of the memory address of the next instruction to。

To be performed， it effectively keeps track of like the line of the program to be run next。

 Although line， like the address， the memory address。

 But if we think of the memory addresses as like lines of code。



![](img/6adf0051981abd500deefb6e6908666f_21.png)

Any questions before we get going？

![](img/6adf0051981abd500deefb6e6908666f_23.png)

Okay， it has several important function。 It keeps tracking the memory address for the next instruction to be run。

 incrementing memory run。 It increments the memory address stored。 Okay， so we know where it is。

And it also have the ability to be like， okay， well， if I just ran line zero。

 I should now be one should be the next value to run。But we have to be careful， like I just said。

 we saw that some instructions actually take several clock cycles to perform。



![](img/6adf0051981abd500deefb6e6908666f_25.png)

Right。I really mean like what we just saw。

![](img/6adf0051981abd500deefb6e6908666f_27.png)

Like here was adding 15 and4， right？I inputed to a。Okay， so。That might not be the best example。

Whatever here， I'm just loading value from the data in line。😡。

But the point is there's I had three clock pulses。嗯。To add two numbers together and output it。 right。

 now， we actually could have a conversation and be like， well， actually， how many instruct， like。

 what should an instruction be， Add to numbers should adding also include outputting or should adding and then outputting be to instruct。

 Theres， this is a question we have to determine for ourselves later。But the point is。

 like this basic like。Like adding two numbers together and output putting the result。😡。

Is some unit of work that we achieved that may or may not。

 We may or may not want to be an instruction to tell the computer。

 go add these numbers and output it。Should that be one instruction， two I don't know， but point is。

Either way。There's one， two， three clock pulses。Right？The program counter。

We can't have it increment every clock pulse， because if this was like， okay。

 go add two numbers and output。 The result is one instruction。

We want the program counter to increment by one， but if it incremented every clock cycle。

 it would increment by three。So we have to be careful。

 we can't have the program counter increment every clock pulse。We need to have very deliberate。

Timing when we increment our program counter。Is that clear？



![](img/6adf0051981abd500deefb6e6908666f_29.png)

All right。Instructions often take several clock cycles to complete。

 Thus there needs to be a way to control when the program counter increments。

 We're going to do this very intentionally， and we need to output its current value。

 and we also need to be able to set a value to a specific memory address。

 This is going to be very important for things like loops and conditions。

A very important feature of the system。

![](img/6adf0051981abd500deefb6e6908666f_31.png)

This would be another example of the system has the ability to manipulate itself。



![](img/6adf0051981abd500deefb6e6908666f_33.png)

Allright， so storing and incrementing values。 Okay， well， here's a very simple design。

 What do we have。 Well， I've got my clock， whatever。😊。

I've got a program counter E program counter enable。I've got to register。And I've got， what。

 what is this。 So you look at this configuration。 What do we got here， Well。

 I've got a program counter。 Okay， sorry， pardon me， I've got， a register。

 So it's going to store value。 I can get data from here， and， you know。But what is this going to do。

 Well， this will take whatever values in the register。Add one to it plus a zero carry。

And it outputs its value back into the register。😡，With this design。😡，Every clock pulse。

Let's assume it starts at 0。 So after one clock pulse， Well， remember。

 this is the only thing that's sequential here。 When I say sequential to remind you what I mean is it's the only thing in here that effectively like what it means is it needs a clock pulse。

 Okay， remember the flip flops to things how the registers work。

 We need a clock pulse is to make the data like go in and latch。 An adder was not sequential。

 The adder can like always work。 It doesn't need a clock pulse in order to work。

So this store is zero， zeros in here， this is outputting one。 If I were to hit run on this。

 there's before any clock pulse happens， this store is zero。This is storing a one。

Now if program counter enable is low， I can clock pulse all I want。

 this is never going to change because this never updates， that means this never changes。

 that means 0 plus1 is always still one。But as soon as I enable that every clock pulse。

 this is going to go okay you're 1， 2，  three，4，  five，6， seven， right？It's a very simple design。

Obviously， this is not our program counter， but I have a feeling something like this is gonna to be used very you know。

 easily for our needs。

![](img/6adf0051981abd500deefb6e6908666f_35.png)

![](img/6adf0051981abd500deefb6e6908666f_36.png)

Alright， so storing the value can be achieved with a register。 Obviously。

 an incrementing a value can be achieved with an adder where we always add one and a0 carry to some input with the above configuration。

 The adder is always adding one to the stored value in the register being output by Q。However。

 even though the value of at the registered D's input is always Q plus1。

 it only updates when enabled when the program counter is high， like I just said。



![](img/6adf0051981abd500deefb6e6908666f_38.png)

This design provides control over when we increment， so what do we achieve here。

 We achieve the ability to store information。😡。

![](img/6adf0051981abd500deefb6e6908666f_40.png)

Sorry， to store information， but we can't like set it。But it start's assuming it starts at zero。

 We have the ability to like hold on to the program countervalue。 We have the ability to increment。

And we have the ability control when it really increments。



![](img/6adf0051981abd500deefb6e6908666f_42.png)

So there's a lot there。😡，We've got a lot。Now we need a way to control when the program counter outputs。

 Okay， we've got data stored in there， but I want to retrieve data from the program counter。

So that's not too bad。 Now， where do we want output from。 We got to be careful。

 You might be tempted to put the output over here， but no， no。

 we don't want to output here because that's not the value in the program。

 This is the value in the program counter。 This is the value in the program counter plus1。

 If I want the value in the program counter。😡，I need this right so this is what I want to observe。

 this is what I want to get。😡，But in order to actually control the output。

 we'll simply use a driver or in your case， a transistor。Where when this is off， this will be Z。

 nothing's being output。😡，When this is on， whatever values in here gets output。Cool cool。



![](img/6adf0051981abd500deefb6e6908666f_44.png)

So now we've added the ability to control when we output。



![](img/6adf0051981abd500deefb6e6908666f_46.png)

To control the output， use a driver like the previous designs。

 know that the counter's Q is the output， the output of the adder is for updating the state of the counter。

 Yes， okay， so now when do we want to control inputs。 Well， we've added a level of complexity here。

But it's not too bad。 What do we still have from before， We have our register。Our adder。

 it loops back in， but we've got a multiple。 more on that in a second。

 And we have the ability control output。 But what's new here。 Well， what's new is。I've。

Got the ability to input data。I also have， I've kind of like rejigged this layout here where I have program counter input。

And program counter enable。I'll give you 30 seconds to look at this and try to make it make sense to yourself。

So what's going on， Well， okay， we've got an or gate for the enable。

We have two possible inputs to the register。That's controlled with this program counter N。

So like what's going on。 Well， okay， look， let's focus first on。Program counter N。

The program counter n is0。😡，This orgate。As a zero here。

 so its state what the registers state really will depend on program counter enable。😡。

If program counter n is zero。And if it's zero， which of these two lines are we going to get。

 what we're going to get the top line？Which is。The plus one value。So if this is a zero。

And this is a zero。This will become what？Assuming it's enabled。 and there's a clock pulse。

If this is a one。Then I don't care if program counter is enabled。But if this is a one。

We take from the data input line。And that gets mapped。To the register。

Then because this is one data and this is one， because this is' an or gate。 And if that's one。

 you know， it's one。That gets enabled。And then on the clock pulse， whatever stored in here。

Gets put in here。And then regardless of this is a 0 or a1。😡，For simplicity， assume this is a zero。

 just when this is one。😡，This is enabled。And it just feeds in。From there。It counts。

So that's the design， not overly complex。😡，It's not， I wouldn't say it's trivial， that's for sure。

 but that's the design。I always kind of find it fun。We want some function， you know。

 when we're writing code， right， we're all experienced writing code， when you're writing code。

 what of the functionality do I want， You write the code to make that functionality， right here。

 it's like， well， what functionality do I want， Well。

 what's the physical arrangement of things of the components to get what I want。

 Like it's like we're programming， But in a very different way。But we are。

Any questions about this design？

![](img/6adf0051981abd500deefb6e6908666f_48.png)

Cool， so， okay， in addition to incrementing， the program cutter must be able to store specific input data。

 Therefore， the counters register must be able to store one of two potential values。

 the value from the adder containing the incremented value or the data from elsewhere。

multixor can be used to control which signal we want。 A program counter in controls the multiplexer。

 but also when we enable it。

![](img/6adf0051981abd500deefb6e6908666f_50.png)

![](img/6adf0051981abd500deefb6e6908666f_51.png)

Yeah， and either program counter I or PC E are high。

 the program counter will be enabled in this particular configuration。

 What would happen if they're both high。

![](img/6adf0051981abd500deefb6e6908666f_53.png)

It's not a trick question。Let me rephrase the question。

 does it really make sense to have them both high at the same time？I mean， not really， right。

 you could make maybe someone could continuously try to make an argument and then you'd be like。

 okay， fine， fair， but really， it doesn't make a lot of sense to me。

Because program kind enables more about like hookquet increment。Where input is read from the input。

 if they're both high， this is enabled， but if they're both high， that means this is high。

 which means we're reading from here， meaning we ignore whatever this is anyways。

 so if they're both high， it means read the input program counterinable is effectively kind of like useless in that particular case。

 you might say， well should we change the design such that you can't ever have them。😡。

Be my guess to try to figure that out。 But I， I don't think you're gonna get any value out of it。

 Just the system that would be like， it's not even like it's an invalid state。

 Like it's valid in the sense that， well， what would that mean。

 Well we want to enable the program counter and input。When we input。

 we necessarily are enabling the program counter to enable the register。

So it's not so much that it's invalid， but it's also kind of like a。

Like this state supersedes this state kind of？Yeah。All right。



![](img/6adf0051981abd500deefb6e6908666f_55.png)

So if either the program counter I or able or how the program counters register must be enabled。

 And then how would we actually add this to the data bus to our like our system。 Remember。

 this is kind of like our general design for like， imagine we have the data bus。

 It's isolated from the rest of the Eap system right now。 But this is the idea。 How would we add it。

 Well， that's how it's the same design that we just saw， except the fact that the data in。😊。



![](img/6adf0051981abd500deefb6e6908666f_57.png)

It's from here。But。What's going on here。 Well， one sec。 And then the data out from here。 Okay。

 it's coming here。 But what's going on here， well。

![](img/6adf0051981abd500deefb6e6908666f_59.png)

Do I explain it down here？

![](img/6adf0051981abd500deefb6e6908666f_61.png)

Okay， so you might remember that Ram。Has 16 memory addresses， right？

 So how many bits do I need to uniquely identify 16 unique values。4our。

The program counter is used to keep track of a memory address。I only need four bits。

The database bus is 8 B。 I only need4。So I want my program counter to only store four bits。😡。

But the data bus has8。 I can't put 8 bits into four。

 So what do I do Well here I just cheese it and just do a splitter and ignore the most significant four bits。

 I keep track of the least significant four bits。 If you're saying why is the least significant four and not the most significant because by the design of how we added it to the。

😡，嗯。Maybe I do I have it open。

![](img/6adf0051981abd500deefb6e6908666f_63.png)

y。Because by this design here。

![](img/6adf0051981abd500deefb6e6908666f_65.png)

We kept the。It was the least significant four that are used to index Ram。 right。

 So that's what we're keeping。

![](img/6adf0051981abd500deefb6e6908666f_67.png)

You'll notice that this is like this。 and this one is that way。 Just be aware it's different。

 It doesn't matter。 It was just a setting。 It was for design purposes。 If I put it down below。

 it would make it go wider， I didn't like it being wider。 I know I'm being picky， but whatever。



![](img/6adf0051981abd500deefb6e6908666f_69.png)

My pickinginess made this so much harder to design because I'd design it and be like， oh。

 I need to move where this is at this point， which means I need to go back and change everything from weeks。

 it's the whole thing。😡。

![](img/6adf0051981abd500deefb6e6908666f_71.png)

Alright， so that's why we're keeping the bottom4。 But then this also poses a similar problem on the output from the register。

 putting back onto the data bus in that it。I have 4 bits， but I'm trying to put 4 Bs onto 8。

 I can't do that。 So how do I do that Well I'll use a merger with the bottom 4 Bs plus 0，0，0，0。

 Just merge that。 And then there we go，8 B driver。Happy， sad here。You might say。

 why not put this merger back on this side， I don't know。 I feel like。

The drivers like the like this really is right here part of the data bus。The driver， to me。

 is like the boundary of like the program counter not。 So I figured， like， put all the crap。There。

 it just makes more sense to me。 Did it really matter， no。But it makes more sense like that to me。

So any questions about this general idea？In fact， this is an example of。

One of the designs that I decided to change later， and I had to go back and change the system。

 like all of the images and everything of such a pain of the butt， because I decided。Well。

 give me a moment。 you'll see。All right， so due to the EAP system design。

 we only need four bits to index RA。Therefore， we need some mechanism to interface between the two different bit lengths。

 the eight bit length versus the four bit length。So we use a splitter and a merger。Now。

 it turns out there is a counter component。In digital。So that whole design。

Can be abstracted into that little guy right there。And that's what I mean， right。

 I originally had this in the ESAP design。

![](img/6adf0051981abd500deefb6e6908666f_73.png)

![](img/6adf0051981abd500deefb6e6908666f_74.png)

But I decided to replace it with like an abstraction because that's kind of the spirit of this whole course。

 right， is just abstract， abstract， abstract， abstract， abstract。 right， Yeah， Yeah， So there we go。

😊，That is what we're going to use in our design。This is， there's two different。

 if I remember correctly， there's two， maybe there's more。

 but there's at least two different counter components in digital。One is one with presets。

 basically you can like load in values， which is what we want， right？



![](img/6adf0051981abd500deefb6e6908666f_76.png)

okay。This component includes several inputs not required for the ESap systems designed， though。

 the clear input， which resets the counter to 0， is not needed。 The direction input。

 which controls the counter direction， does not need to be manipulated。

 We always want the counter to count up。 We don't need it to count backwards。



![](img/6adf0051981abd500deefb6e6908666f_78.png)

![](img/6adf0051981abd500deefb6e6908666f_79.png)

So some of these things here， we don't need。 We just kind of like hard。

 We just kind of like tie them to values that they just need to be set to， right like。Oh， direction。

 you can change that。 I need it to always be0 or one。

 just tie it to a constant zero and you just set it and forget it。 It's nice。Physically。

 you would say you would tie it down or tie it up to like if it needs to be one。

 you tie it to like a high voltage。 if you need it to be a zero， you tie it to a low voltage。

 That's all。Or pull it up， pull it I can't remember， because it's pull it resistor。



![](img/6adf0051981abd500deefb6e6908666f_81.png)

I might be getting my wording wrong， but you get the idea。So here's how I would design it。 right。

 There we go。 To be clear， this clear thing here， there's a clear input。

 that could be handy a lot of times。To like reset the system or something。

 But our system doesn't have like a reset。 We just turned it off and on。 So we don't need to like。

Physically build a reset configuration。 If you've ever been to my office。

 you'll see a breadboard in the back behind me。That's a computer based on a similar design。

 but it's physically built on a breadboard。And on that one， because I don't have the ability to like。

Like reset things， I had to build like a circuit to clear everything。

Because like I've been saying several times before， in reality with all these components， if you。

 if're like， well just turn the power off to the system and put the power back on。

 But when you do that， all the values and all the registers with all the transistors are just set to arbitrary values。

 They don't start at 0。But I want them to start at  zero。 So I need something to be like， okay， zero。

 And that's how that works。Where with this， I don't need to do that。 I just turn it on。

 Everything's0。 It's an idealized scenario， which is good。All right， so what have we got， Well。

 it's the exact same design， I just took out all those different components put in the counter。

 enable output。That is， oh no， that's enable out， so there's the output， output overflow。

 we ignore the overflow doesn't matter， that would be like a carryout right if it was an adder。

Carry out， enable， enable， clock， clock direction。And clear are set to 0。 We never want to clear。

 We never want to change the direction。 The direction these。

 these values are set and forget N is the n。 And then L D， that's load。Load。Program counterend， yeah。

and then output right there。 PC output， cool。It's the exact same idea。

 We just abstracted all those components into this little box， right here。



![](img/6adf0051981abd500deefb6e6908666f_83.png)

Nice， right？

![](img/6adf0051981abd500deefb6e6908666f_85.png)

So how would we add this to the system？Well， there， just like that。I just threw it in right there。I。

If I just copy and pasted it all in。 And that's what's nice about this design， right， I like。

 I can just， I can take this。 I can go here。 I can。😊。



![](img/6adf0051981abd500deefb6e6908666f_87.png)

What I literally did when I built this is I took my design， and I opened up this file。 I selected。

 I copied， I pasted it and just connected the dots。 And that was it simple as that。😊。



![](img/6adf0051981abd500deefb6e6908666f_89.png)

There we go。 There we go。 I added it to the design。

 I added the control signals because the program counter has three different component control signals。



![](img/6adf0051981abd500deefb6e6908666f_91.png)

I moved them down here。 and like I've mentioned before the order， you might say。

 why are they over there？Well， it's so the lines look nice。



![](img/6adf0051981abd500deefb6e6908666f_93.png)

Right。M。With the amount of time I I spent making these lines look nice and how much going back and reorganizing things and changing a lot。

You better appreciate this， okay， that's all I'm saying。



![](img/6adf0051981abd500deefb6e6908666f_95.png)

![](img/6adf0051981abd500deefb6e6908666f_96.png)

So as with the previous module， the control signals are moved to the bottom。

The order of the control signals from left to right is not important， although it is。

 if you want a nice design， the current order was selected full visual。 Yeah， O， again。

 as with the previous modules， the placement of the program counter is not important。

 What is important is how it's connected， But I put it there。 So it aligns with。



![](img/6adf0051981abd500deefb6e6908666f_98.png)

This overview image that we were using。 So it's the exact same design。

 We just out of the program counter and the program counter was， like， up here。Right， cool。

And before talking about the program counter， if you you put input and output。

 you may not have thought， why do we need input。 Well， again。

 for to enable things like looping and whatnot。

![](img/6adf0051981abd500deefb6e6908666f_100.png)

All right， well。Okay。So。In the previous topic， we added 15 and4 together， right？So。

In order to do that。I had to manipulate the data inlines。To specify memory addresses。Right。

And then I'd specify memory address。 Then I'd say， okay， output from Ram to the A register。

 And then I'd go reconfigure the， the lines。嗯。To say memory address 1。

 I'll put the value from memory address 1 to the B register。Right。Right， you， you remember how I。

 I had to go and manipulate at the top。 I， I did data input。For the memory values。

You might also remember that I said in last class that like。

Isn't it neat that because I put all the data I needed？Into this system before I hit run。

I didn't need to load data in when it was running。But we kind of did because the address values needed to be loaded in。

 Like， we had to manipulate it。 But， you know， the address values。Their data。😡，But they aren't。 do。

 do you know what I mean， right， Like， what was my program doing， What was my computer doing？

 It was adding 15 and 4。What was the data 15 and 4？The memory addresses are data。😡。

But they really are。Data that is not important for。The what we're doing。

 It's important for the how we're doing it in the sense that like， well。

 I need the memory address to get data out of Ram and to put into the address register。But if if。

If you knew nothing of the design。😡，And I， I was able to like。

 hit run on this program and you watched the output。 You wouldn't think about the memory addresses。

 I might not be explaining this well。 but the point I'm making is。😊，The address values their data。

But they're like， like an ancillary data。 I don't know how else to describe。

 It's like data that corresponds to how the system is running。 It's data that was needed in。

In addition to the control logic。To do its thing。But what was I doing， I was adding 15 and 4。

I needed to know the data wasnt memorymor address just here Memmo address just1， right。

But that was important for like， specifying it and， you know， the control logic。

 That was important for like。The steps。That I was executing， not the the what I was executing。

 maybe it's not clear， but I'll try to make it clear with the next example。What we're gonna do。

 like before I'm going to preload data into Ram。 But remember how like before when I preloaded data into Ram。

 I hit run and then I went to Ram。 and then I I manipulated the values。 right。

 remember how I did that。 Well， this time， what I'm going to do is I'm going to actually。

Preload data into Ram。With a hex file instead。We've already loaded data into hex files like we did hex files into digital。

 like we did with the output register， but we can do it for Ram as well。 So here's what I'm going do。

 I'm going create a hex file。

![](img/6adf0051981abd500deefb6e6908666f_102.png)

![](img/6adf0051981abd500deefb6e6908666f_103.png)

First， actually let me open up。Here， program counter okay。There okay cool actually here。

 let me make sure。Yeah。啊。Yeah， okay。 that's what I did。 alright。Before we do that。

 let's make sure let's play with the actual program counter for a second to convince ourselves it does what we want it to do。

R。Okay， we can see。There's a one on， this line here， Q out， it starts with a zero。One。

 because 0 plus1 yet， but this is a zero。 and this， well。

 I guess this is a zero on it because there's a zero on the data bus。Let's change that to be Z。Okay。

 so if none of these signals are there。I can spam clock and nothing changes perfect， right？

So far so good program counter out， we now see a zero on the data bus。I can spam， nothing changes。

I can enable now and that it should now start counting， right？Perfect。Perfect。😊。

But notice it'll only count to 15。15，0， because it's only a4 bit。Register with a four bit。

Counter here。Right， yeah， happy sad。So now let's turn that off， turn that off。

 And let's put in a value。Well， actually， for fun， let's do this。

There let's load this value into the program counter。Well， what is this value well。It's F。5。

 which okay， it's it's F 5。But what value will actually be loaded to the program counter if I were to do this？

5， why。 Well， because the top four bits are entirely ignored。So let's do program counter n。

What does that do， Well， okay， it goes in through this。

 So the output of the R is still one because it's an or， and this is one。

But the multiplexer signal is now not the one from the adder， but from the data bus。

So whatever values here， F5， which if we go over here？Is5。This is 5。What's in here， it's still zero。

 but once I clock pulse， oh， we left clock high，Did it go on the up or down。

 so it goes on the up boom there and now it should be five。There。Kuo。

Remember that the data latches only latched on the high clock pulse。

 If it was already high and it went low， nothing changes。 It has to go high。So there we go。 Cool。

 So now we read the data in。Let's turn that off。 Oop， it incremented， though。Oh， that was fun。Oh， no。

 it didn't。 That's still a6。 This is still a 5。 Okay， cool。Turn these off。Okay， output。

 what should we see， Well， we should see the five。And now it counts again。Yeah， a program counter。

If we were to go and load up this thing here。It should work the exact same way， right， enable。Nope。

 nope。O put。Counts should count to 15。There we go， cool。And then turn that off， turn that off。

AndLet's put some value。Their input。Thrown these back to Zad。Yeah， perfect， we see eight。And then。

 enable。There we go。 perfectfect。 It works the exact same way we want it to。 happy， perfect。

 isn't it nice to just see a component where we go like， okay， it's a counter。😊，ni。Alright。

 so back to here。Okay， so。What I want to do is。Allect。2。Why do I have two additional zeros？Well。

 we'll find out。If I don't， okay。This is a hex file， right？I have 15，4，0， zero now。

If I were to load this into RA。Ram has 16 memory addresses， but there's only four values here。

So even though I have zero specified here。Digital is gonna go like， okay， but。Yeah， that's right。

I al right，6，1，2，3，4，5，6，7，8，9，10，1112，13，14，15。There。

Like digital would fill those other Ram addresses with 0。 No data is the same as 0。 Okay。

 it's nothing。But for our needs， we'll go back to。To here， okay。

This first line here is required again， it's not my fault。 it's not digital's fault。 it's just。

Conventions and the rules around this type of file， the hex file。 It's just got some data。

 I'm hard coding it here。If we go to digital， So you might remember here with like the lookup table。

 you would go like， okay， what's the data edit， And you can see like file load。Well。

 we want to do the same idea with Ram， but unfortunately。Ram。We can't。We can't do that。

 but there's something here called program memory。So I can't specify what data to load in the Ram right in here。

 But what I have to do is go to like view edit。Circuit specific settings。Advanced， and yeah， here。

Preload program memory at startup。Because this is a different type of thing， the lookup data。

 lookup tables， it's different than like， well， what's the program？Now。

 the program that we're loading into RAM。It's just data， but it's the program， okay？

And what program will I specify。There， its path is， there its path is right here。



![](img/6adf0051981abd500deefb6e6908666f_105.png)

So I specified the one。Okay。So when I hit run and I right click on this。

 that data is actually already in there， followed by a bunch of zeros。Because again。

 there was only four， there was an F a 4， a0 a 0。 And you're like， well。

 where's the next 12 zeros coming from again， digital's like， okay， I just pad it with zeros。Okay。

So with this， we now have data in Ram， but。What I don't want to do is I。I really hate。

Toggling those things。 It's a pain in the butt。My data is in here。

 and the data that I want first is that address 0， but the program counter starts at 0。

 The data I want next is that address 1， but I could increment the program counter。

 So I think I can actually do the exact same computation。

I can do the exact same computation of adding 15 and 4 together。

Without having to specify memory addresses up here anymore。I should be able to do it by just saying。

 okay， give me the value from the program counter， increment the program counter。Someた。

I think we can do that。But we don't have time for it today。But that's what we'll start off next time。

 Do we have any questions？Today's Thursday， so tomorrow is Friday， we'll do it tomorrow。

 all it'll be a great conclusion to the week。All right。



![](img/6adf0051981abd500deefb6e6908666f_107.png)

Cool， I'll see' all later。