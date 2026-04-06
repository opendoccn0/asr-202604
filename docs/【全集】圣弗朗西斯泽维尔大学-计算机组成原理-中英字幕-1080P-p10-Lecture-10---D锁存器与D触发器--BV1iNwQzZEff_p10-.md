# 【全集】圣弗朗西斯泽维尔大学-计算机组成原理-中英字幕-1080P-p10-Lecture-10---D锁存器与D触发器--BV1iNwQzZEff_p10-

This is where we left off。When the circuit turns on for the first time and all the inputs are 0。

 what's the state of Q and Q not going to be。 Remember。

 we talked about that and how we couldn't really tell if。

If everything happened at the exact same time in this beautiful， ideal scenario。

It would constantly like forever just switch states。Forever， right。

 but we know that in practice one set of transistors and the other set of transistors。

 things will happen at a slight different time， therefore one set Q or Q n will get set first and as soon as they're out of sync it's stable。

Or it will become stable。So that's what we explored。Okay， now the Dlatch。

The SR latch can be modified very slightly to eliminate the ability for both set and reset to be high at the same time。

 Remember how I was showing you up here。 Okay， there was the。A here。 These should both be one。

 But this is like the undefined state， right， There's no。

 we don't want to set and reset at the same time。 What would that even mean。

 There's no utility in that。 So how does it even behave in the circuitry。 Well。

 it kind of gives us some nonsense output where somehow Q is 0 and not Q is also 0。 It was nonsense。

 right。So we can fix this very simply。By taking an SR latch。😡，And connecting the inputs。

 but having it be not the other， you either set or not set now you will note though。

 that this then loses the ability to give it nothing。😡，Right？With this design， SNR must be。

The opposite of one another， no matter what。Where here we did kind of like the state of neither high。

Because then I just left everything alone。But all right we'll have to come back to that later。

 so that's a little bit of what we're losing。But here。We've got a new design where SNR still exist。

 but it's connected to one input。If this is high， if we want to set， set reset will be low。

If this is0， set is0， but reset is high， which think back to how the SR latch worked， remember。

When S is high， we want Q to be high。 When R is high， we want it to be set to 0。 When this is high。

 we get like one in Q。 when this is low。0，0，0 switches to a1， r is high， it resets the output。😡。

It's like the data， do we want the data to be a one on？The data stored in Q to be a1。

Or zero on or off。 That's the idea。 This is called a D latch。

So let me make sure I didn't miss in here。 SR Lach can be modified to eliminate the ability for both set and reset to be had the same time。

 make a set that only one could be active at time， this can be achieved by having a single input split into two signals。

One is fed。 one of the two parts of the split signal is fed into the SR latch。

 the other part is inverted before being fed into the SR latch。That's it。So there。

 any questions about what we're seeing here？It's clear， happy。All right。

 the above figure shows an SR Lachman， you modified the D means data， so this is a D latch。

 a data latch。Do we want to set it to a0， Do we want to set it to a 1， if it's a0， R is set high。

 which means we reset the output Q to be zero。One， it's a one。Reset is zero， set is high。

 and so Q is1。With a configuration though， it's not possible to have SNR both behind the same time or at least the inputs that were SNR yeah whatever。

 unfortunately， but we also lose the ability to have SNR both being low at the same time which did have value for us right that was like a leave it alone state I'm doing neither。

Right？This state where they're both zero is called like the quiet state of an SR latch。

 it's just we're doing nothing with it， which is ideal。 We want to be able to leave it alone。

So we can fix this problem by adding a new little feature， but before we talk about that。

 do we have last chance， any questions about this Dlatch？So to be clear。

We've eliminated that nonsense state of both being high， but we've also eliminated the quiet state。

 the ability to have it do nothing。we can read that functionality。

 we can read the functionality of leave it alone， do nothing。

 but we're going to do it in a slightly different way than having both inputs be zero。😡，I mean。

 it effectively is kind of having both inputs be0 kind of， but you'll see。😡，So to store the data。

 the data latch needs a way to enter the quiet state。

 So what I mean store is I want to be able to set the Q value to high or low。

Let's go back to the SR Latch。If I set it， Q becomes1。😡，And if I want to store that data forever。

I just set SNR to zero。😡，And Q will remain one。It's stored。

The only way to store the data here is to set data to like， if I want to set Q high。

 I have to set data high。😡，And leave data high。I'm not really storing anything。

 that's just if D is on， Q is on。If this is off， Q is off， I've stored nothing。

 I've effectively come up with like a relay of what's the output of this with a lot of extra steps。

 so a waste of time， I'm not storing anything， so I need a way to have it go back to its like quiet state。

😡，Where I can set it and then forget what this is， and that doesn't change。That's what I want。

 is my objective clear？😡，So how do I do this？We just add and enable， another toggle， okay？😡。

In other words， there needs to be， okay， In other words。

 there needs to be a way to allow S and R to be 0 at the same time。

 allow S to be one and R being 0 or vice versa and disallow the ability to be right。 Okay。

 going back to what we really want。 This can be achieved with an enable。

Input that can deactivate the Nor'RS inputs。If the enable is on， relay the value of SNR to the NorRS。

 if the enable is off， do nothing。So here， look at this circuit， take a moment。

 I'm going to give you 30 seconds， look at it and understand what it's doing。If it isn't obvious。

 the part that's new is this part。😡，With the ans and the enable。This part's the same。

 skipping the ans， and this is the SR latch。But it's this enable in the an gates that's new。

 So take a moment， look at it and make it make sense。哦。Okay， for a moment。

 I want to check something here。Open。A D latch。 Okay， perfect。

 So I want to be clear about what I mean about not being able to store data。

Notice how whatever this is。😡，I can't set it high and then leave it alone by toggling like， no。😡。

D and Q are just。There's， they're connected。 There's no way to。If I took like a probe and said。

 what's the value of Q？😡，It's always the same as D。 No matter what， I can't set a value。

 put it in a queue and then carry on elsewhere because this。It's just extra steps of what D is。

 it's nonsense。So D with a enable。 So what's going on here。So again， first。

 recognize that this part here is an SR latch。This part， like the r and the S with the data。

 data going straight to S， ignore the an gate for a second。😡。

And the inverted going to the reset part。Okay， that's the D latch， but what's going on here。

 we've got this enable。And Gates。With a separate input to them。Like this， a design like this。

 this is such a common design to basically turn on or off whatever this is。😡，Okay。

 think back to the multiplexer。😡，Whatever the signal is。If I select it， it's like enabled。😡。

Just if that's not clear， don't think too hard， let's go simple。 I don't care whatever D is。😡。

If an is zero。False and， whatever is what。If enable is high。True and whatever is， whatever。

So this could be high or low， it doesn't matter。😡，Either if this is on。

 whatever the value is here is relayed， if it's a  zero， it's a0， if it's a1， if it's a1。

 and if this is a one， this would be a0， if this is a0， this would be a 1。Okay， that's the idea。

So this now gives us。The quiet state。But we don't have a quiet like we didn't really ever get a quiet state by having like R and S be set to zero。

 I mean， we kind of did by these an gates though， like the two inputs to this part of the SR latch are zero now。

😡，So we've allowed the circuit to have a quiet state。😡，And completely eliminated the ability to have。

 who。Both high at the same time， which is great。So if enable is low and Q is high， but remember。

 what's the state going to be， it kind of a roll of the dice， right， So Q is high。

 it doesn't matter what's going on here。 Q doesn't change。If I turn on enable able， well。

 it's immediately going to go low because this is0。And the zero gets stored。

Let's hit pause for a second。We talked about SR Latch， think about the data Latch。

 I want to store whatever value is on D。😡，Okay。I'd。Do was low when it was enabled？😡，Q never changes。

I enable， I set Dhi， I disable。Q never changes。If I leave it high and I do this。

 while Q is just going to keep changing。This is what we wanted。

 and there's no way to get to that weird， undefined state of set and reset high at the same time and Q and Q not being zero at the same time。

 which made no sense。So now we have a data latch。With a enable or sorry， a D flip flop。

 part of me is not a latch。😡，A D flip flop， no。Latch， it's not a flip flop yet。 My goodness。

 A D latch with enable enable。 Great。 We now have the ability to store data。Which is really cool。

Any questions about what we're seeing right here？Yeah。SR lack。

They're going to have a lot of use cases in like circuit design in general， but where we're headed。

I mean， yes， in the sense that it's right here。RightBut like as a functional unit， yeah， they've got。

 they're there。 And in fact， if we go here component。Flip flops。Okay， flip flop。

Is a little different。 We're going to talk about flip flops。Soon， but there's a。They call it an R S。

 It's S R。 I you might remember I said set reset， reset set， whatever you want to call it。 Yeah。

 there you go。 And there's a D， A T。 I don't even know what that is， A JK。

's that's kind of a cool one。Anyways。Yeah。Any other questions or anything？All right。

 so now D flip flops。So。😡，Raise your hand if you've ever heard。

So I like to teach my courses in a way where we like。Discover everything as we go。

And that's still the goal with this course， it's not sometimes it's a little tricky because we kind of know where we're going。

😡，Like we know stuff about how computers work， right？

And so I'm assuming most of you have heard about like a clock， and I don't mean like a clock。

 I mean like a computer clock or something， right？Like oh the frequency of my computer is like2 gigahHtz or something right like you've heard this before right So what does that mean？

Everything in your computer。That needs to be synchronized， is synchronized with a clock。

 There is something in your computer that very predictably and periodically goes like。

Everything happening in your computer happens at this speed。 okay， like data gets there， then there。

 then there， number crunch， there， move to there， stored in Ram， put over there。

 Everything happens at this frequency along with this clock。 some parts of the computer。

 which aren't dependent on being synchronized or whatever find。

 but a lot of what we do is synchronized based on a clock。Like I can have。If I go back here。Okay。

 enable disabledable， right， let's say I'm enabling this。😡，It's enabled and data is changing on here。

 okay？But。Like the data coming in， this is a signal line that's connected to who knows what。😡。

All right。Can you see that。YeahOkay。I really don't want。Anything like there's an enable。

There is a data line。But really， if I have any data that I want to get in there。

It's like I want like a second enable line。😡，That is。Like on a clock pulse。But like a clock pulse。

So here's a clock pulse， high low， high low， high low， high low。But。😡，Like。It's interesting， right？

Like if I have' an enabled， though。And data is here。And I want to get it set。And then。

Like the data here changes。I'm okay。I'm trying to come up with a good example to explain this and it's a little tricky。

Imagine the clock signal was hooked up to enable when the clock is high。

 I want to be able to store the data， okay？Right so clock signal goes hi， I store the data。

And we got to wait a moment。For the clock go low。Right？Look。

 our clock speeds and our computer are like on the order of billions of ticks a second， right。

 like it's a lot。 but let's say this is like one second， one second， one second， one second。 Okay。

 let's say it's a one second thing， right。When this signal is high and that's an enable。

 I can't ever change what's on this signal line because this signal line might be hooked up to who knows what。

Okay。I can't change what values is in there when this signal is high。Because if I do。

 it's going to change the signal there。😡，So really what I want to do is have the ability to store data。

😡，But I only want like。That storing， I don't want that storing to happen any moment while this enable is high。

I want to have it happen at the instant。😡，There's a clock pulse。😡，Such that like。

Enable is high for like the tiniest bit of time where okay， data set。😡，因为我。😡，Like when I say。

 I mean enable disable really quickly， it gets stuck in there。😡，That's really what I want。

 But a clock pulse is like low， high， low， high， low， high。 But really， the moment I go high。

 I want it to latch in there。That's the goal here。😡。

And it's a great way to synchronize what on earth is going on inside the computer。All right。

 so a clock is a device within a computer used to synchronize most of the components performing operations。

 some components don't really need a synchronization， some of them definitely do。

 It produces a periodic waveform at a constant frequency， jumping from low to high to low to high。

 etcter。For those of you， raise， be honest if I say。One hurts。

Raise your hand if you know what that means。Okay， so we'll explain it。A hertz is a unit that means。

Per second， That's it。So if you have something that's like one。Htz are one per second。

 We have one thing happening per second。One clock pulse， one cycle per second。

If you have something that's like a kilohertz， that's 1000， a megaher， that's a million， a gigahertz。

 that's a billion。 So if your computers running at like 1 gigahertz，You're getting。A billion。

Cyclees per second， that's what that means。FYi。It's an interesting unit because you know。

 everything's always like a。speed is like meters per second or something， right？

So there's always like a unit divided by something。

 but it hurttz is always like the thing per second。 It's kind of neat anyways。

Doesn't matter named after somebody named hurttz， I'm guessing， I don't know。Alright。

 so typically one wants to synchronize when the data is stored in latches with the clock cycle。

 a simple solution to this is to use a clock signal as the enable signal for the Dlatch。

 like I was just saying， however， the Dlatch with enable will change the value stored whenever the enable is high。

So what I mean is like I showed you， let's restart this。ok。Data is changing， data is changing。

 data is changing， data is changing。Enable goes high， datas changing， data is changing。

 data is changing， data is changing， enable goes low。

 datas changing like I'm think of that enable as the clock signal。Okay， and you know what？For fun。

 let me show， me， let me do something wild here for you。 Check this。 So。

 We can go to here components， I O clock。😊，If I right click this。

 I can make it a real time clock happening at once a second， so watch。So it literally is a clock。

Really what I want to achieve here is not when the clock is high， do I want it to be enabled。

 really what I want is the instant and only for that instant that the clock goes high。

 do I want it to actually be enabled。😡，Okay， that's really what I want to achieve。😡，All right。

One solution to this problem is to combine two D latches in series。

 but carefully control when the D latch is enabled， so。This。Design right here。😡。

Although what do I have， What do I yeah。So。I think it's probably best if I give you。Another。

30 seconds a minute to look at this and think about what's going on。But before I do that。

Let's point out that what we see right here。This is a dlodge with a enable。Okay。This is a D latch。

With enable。But notice that the enable is hooked up to a clock。And notice that。

The clock signal is inverted on this one。😡，And go straight to that one。 So we've got there。

 So take a moment and think about what this would do。

 and another hint I'll give you is try not to think like， okay。

 when this is there and that angle gate and this and this， And then if it flips to that。

 don't do that， that's a waste of your time， Think more abstractly。

 we've learned about what a dlatch is withable， think okay based on how a delach with able works。

 what would happen here。Take a minute。Okay。Let's ignore this one for a second。

This is an enable signal。Comes to here， set， reset。 It's just the D from the data latch。 Okay。

 so pretend there's like data here。That detoggle we had before。When the signal goes high。

 whatever value is here。Gets latched in to the Q。 We could ignore Q not here。

 It doesn't really matter。 In fact， we ignored Q not here because it didn't really matter。

 We could ignore that right， if the value here was a0 and that clock enables it， we get the0 in Q。

 If it's a 1， we get a1 in Q。 Okay， that part's not really new。😡，But we've got this thing here。Now。

The value。So this is only ever enabled when that one isn't。😡，Because the clock is like this。

 Okay so let's say the clock signal is low， meaning this latch is enabled。This D can be flipping。😡。

To whatever。And then suddenly， that clock signal changes such that this one gets deactivated。

 But the value that was last here。Gets latched in。And this one gets enabled and the value from here。

😡，Actually get set。Let's。D Lage， D flip flop。 Here we go there。Let's have fun。So， first of all。Okay。

 here。When you load up a clock component by default， it's just something that you click to cycle。

You might be like， well， what's the difference between that and an input。

 Nothing really in this like state， but you can go here and change to a real time clock and you can set its frequency to whatever。

 I know there's a drop down list， but you can set it to like crazy numbers if you want。All right。

 cool。Here we go。I can keep doing this。I guess I'm doing it too fast。

 such' that the things that going to change。Let's go back to this here。To make it real time flock。

Okay， so。Clock is low。Whatever data is。The state of Q， think of this as a whole thing right now。

 The state of Q doesn't change。Right？But let's set， okay， we'll set it to 0。

We enable this and look whatever value is here。What come on。There。There， boom， the zero went there。

 but again， look， the clock is enabled。That enable signal is high。😡，Q can never change。And in fact。

 the state here like。Why can Q never change Because the value of this latch can never change The value being output by this latch can never change。

 Why can the value of this latch never change， and when I say this latch。

 I mean the input to this one， the output of this one right so this line here is0， Why is it zero。

 Why can it never change when I do this， because the whole thing is disabled because it's not clock。

😡，Cool， I think this is pretty cool。This is a common design for a flip flop。

 It's called a flip flop because it goes with the clock， fliplip， flop， flip flop。

There are other designs that can work。嗯。You can do things called like edge detection circuits。

 where you really do look for that instant。Like， you can build circuitry pretty simply。 It's just a。

 you've taken， you took electronics， right， far to ask you， I'm putting you on the spot。

 If you don't know， it's entirely fine and reasonable that you don't know。

 But what kind of circuit would I use for edge detection。

It would be a filter effectively in R C circuit。 That's all it would be a resistor capacitor。

 You would do a filter to checkuck for like a， like a very quick pulse。

 And you would let a high frequency change through effectively。 anyways， Does't matter at all。

 I just wanted to。To put them on the spot， to be mean。

 where you basically build circuitry that where the enable will really only be high for like this tiniest instant here。

 And depending on which capacity or and resistor you use。

 you could actually specify like you could find like a time。

Duration to align with your clock speed of your circuitry。 so you could build a really simple like。

Circuit like this。I might have it backwards。 I can't remember Anyways。

 you would build a very simple circuit with a capacitor and a resistor。

 These might need to be like that。 I can't remember。 Anyways， it doesn't matter。

 You can design flip flops other ways， but this is a design， a common design that uses nice。

 like solid state circuitry。 I will warn you， though。Does anyone know what this design is called？😡。

Do you know。Yeah， it's got like a bit of an antiquated name， let's say。

 so'm the only reason I'm giving you a heads up。If you go and you're like reading and you're like。

Oh my。 Yeah， that's what they called it。 And so we're kind of， you know。There you go， anyways。

This is our flip flop。Cool， I think it's pretty cool。

And you might say that feels like a lot of steps， kind of。Right？We've got a delatch and a delatch。

 but you know。A couple of gates， oh， it's pretty clever to me。The whole point。

 the whole reason this works is。😡，When this one。Is disabled， this is the cu we really care about。😡。

When the clock is low。This latch， this D latch is disabled。

 meaning the value of this can never change。😡，But the value of this can change a bajillion times。

 I don't care。😡，But the moment this goes high， which it is now， this latch gets deactivated。

 meaning the value here can't change anymore， and the value here is what leads into this circuit。

 the Dvalue， meaning it can change， but it can only ever change based on what this was。

 not what this currently is， and this could be flashing a vzillion times it doesn't matter。

I think that's pretty cool。Questions， thoughts， concerns， comments， anything？This right here， yeah。

No， it's entirely。😡，There is， but one could be。No。There could be value in it for what you're building。

It's just， it's interesting that whatever you might say， well， there's no utility to having that。

 Yeah， you're right， if there isn't for what you're needing it， then you don't have it but。

It is interesting to note that the output of this gate right here is always going to be the opposite of this。

 And if you need to know what the inverted output is， then it's good to have now。😡。

When thinking of circuitry。Depending on what you're designing。Remember， when this is a0。

 it sunk to ground。 So what you if you really wanted your circuitry。

 if this was like Q not and this is Q。Okay。Maybe you have like a voltage source and an LED or something。

 okay。Right？So when Q is high。Like， okay， there's data in there and this LED would go off。

Because we have。Something connected to ground。Through a high voltage sources， like basically。

 you connect this little light bulb to ground， thereby enabling it。So suddenly。

 I'm getting utility out of having something connected to ground。😡，If that feels contrived。

I am using it as an example， but this wouldn't be that crazy of something to do。

So often there is utility and having like， okay， whatever。

 and you could say like but you could just redesign your circuit， yeah， probably。

 I could use a not gate if I really wanted it。😡，Yeah， but then I need another gate， you know？

But for our needs， no， we don't really care about the QO for us right here。

 but good question either way。To be clear， the question was this。Do I care， No。

 and why don't I really care here， Because if I really did care？If I know Q， I know Q not， right。

 right？😡，All right。And the above figure C is labeled for the clock signal。

 which is serving as an enable for the D latches。 Notice how the clock input is inverted before being fed into the first D latch。

 but not before the second。 only one will be enabled at a time。

 One is always going to be in the quiet state。And this is just explaining what we just talked about。

 but I'll read through just in case I missed something important。

 the first D latches active we can store whatever is on the D input。

When the clocks swing middle is low， the D input can toggle several times。

 which would change the first D latches output。The second D latchched in the quiet state。

 meaning that the output value does not change。Based on the output of the first one， in other words。

 the value of D does not affect the value of Q and not Q。When the clock signal transitions to high。

 the first D latch enters the quad state， meaning that the last value of D was latched in。

The second D latch becomes active， latching the value being output by the first Dlatch at this time。

 D can change。But will not impact the stored value on the first as the first D latch is disabled and thereby not allowing it to affect Q Q with this configuration。

 the value of D can never directly alter the value of Q and not Q。

 It has to like go through that first D latch。Pretty cool， right？

Now here is a D flip flop signal in digital。It's got a data input， a clock。A queue and a Q not。

That's it。This is a Dlatch。This Dlatch is our most basic。Circuitry for storing data。

14 people here right now。Yeah， so this can store one bit of information， right？

Now we talked earlier this week。What if you want to store like eight bits？

Oh just take eight of these things and chain them together。

You can only have one bit on one signal line at a time。😡，So if I want8 bits。

 I need eight signal lines。And I could just have eight signal lines going into eight of these guys。

 and we're all set。The triangle at the clock。Oh yeah呃。By the way， as per convention。

 a little triangle like this， that means clock， and you're like， but it's already labeled with the C。

 yeah。But it means a clock。Which I think is kind of neat。Sometimes in designs。

 depending on what you have。 So by the way， this right here， if you go look at a。



![](img/f8a9756d687fde6044b4a0a3a8b03506_1.png)

D latch。No， D flip flop。

![](img/f8a9756d687fde6044b4a0a3a8b03506_3.png)

Images。This right here is a common design， and here's like an SR latch。呃。Here look at that。

 here's a D flip flop this is cool， here's a D flip flop with that I was right about the configuration of the capacitor and resistor。

 you should be really impressed， by the way。Here's a flip flop that uses like that edge detection。

 edge trigger D flop， which is pretty cool， not overly important。

 I don't even think we can add capacitors to our designs in digital and that's fine。

 That would be a high pass filter only high frequency changes could ever go through That's all I'm not going to explain why it makes perfect sense but let's not worry about it It's because no let's not worry about it。

But this right here， when it comes to a symbol， I lost it。Whatever。Whatever， whatever。

 Sometimes the the symbol is a little bit more。Elongated。And then Q and not Q。

 It's common to not have clock even labeled with the C。

 It's just a little triangle means it's a clock。 So you might see something like that。Yeah。

Anyone ask questions about this little Dlatch， this Dlatch is magical。It stores data for us。

 It is our basic unit of memory。That's it Now I will say when it comes to how the memory on our computers that like we use every day。

 like our desktops， that uses something called like dynamic RA。Like DRAM。

And this is like static Ram now static RAM is like so DRAM has some limitations and it works in a very interesting way。

 basically it uses a lot of capacitors that's like scanned to give like a charge or not a charge to update there's a lot of weird functionality going on in DRAM。

 but DRAM is like a hack。That's like inexpensive。 This type of RamM is like better。

 but far more expensive to implement。 You can get static Ram。

 but it's like really expensive and kind of unnecessary。 We've got like another way to do it today。

 That's like like we're kind of like cheesing it a little bit。 but it works great for us。

 And it's way way less expensive。 But this is Ram。Cool， this is like， yeah。

 and it's not like we have a new better way to do it， it's not really better， it's just cheaper。😡。

That's走。That's our latch without an able with an able flipflop cool， we covered them all nice。

Allright， registers and Ram。 So deep flip flos allow one to store a single bit of information。

 However， they always update what's stored on every clock pulse in many cases。

 one wants just a little bit more control， like at the end of the day， if I go back here。

We still have like look， a moment ago， we looked at the D latch， not the flipfl， the latch。

 which had an enable， which had and a disabled， when we disabled it， nothing changed。😡，This one。呃。La。

This one。It's going to change depending on， wow， I'm getting really unlucky。 There we go。

 Like the clock is always changing， meaning it's up like。It's still now reacting to the value on D。

I still want a way to be like， okay。😡，But what if I want it all to be in the quiet state。

 meaning just completely ignore D， right before we looked at the clock。

 I had that enable thing when it was set low， it didn't matter what D was。 nothing changed。

 but now clock is there。 and clock is half the time high， half the time low。

 meaning it's enabled half the time。 I still want away to say disable everything。😡。

There are a lot of ways to do this。I could effectively do like this angate thing with the D again。

 right？😡，Where whatever the D is， but I can end it with another enable signal， That's fine。

 You might say， well， do that same thing with the clock， right， put an end gate here with the clock。

 And when that signal is low， the clock is ignored entirely。 And when it's high。

 we listen to whatever the clock is， you could do that。 But as a very important rule to follow。

 never mess with the clock signal， never， ever or at least avoid， avoid， avoid。😡。

Putting your clock signal through any additional circuitry。

You want your clock to get to every thing that requires the clock as unadulterated as possible。

Because every time you add like a gate here。😡，Imagine there was a gate here。

 and that gate takes a nanosecond。To change its state， suddenly that clock signal。

It's a little bit out of sync。Right？You might say it's a nanosecond， well， look。

 when your computers running up5 gigahertz。😡，Kind of matters， right。

 suddenly things can get a little out of whack。So we got to be careful。So just right now。

 this is going to be worn to you several times。Don't mess with your clock signal。

 Don't disable your clock signal。 There is like one rule you can disable your clock signal if you're disabling your clock to your whole circuit to be like。

 okay， you are off now otherwise don't mess with the clock signal。

 otherwise things can get out of sync if you're to do that in digital， it would be fine。

 it's an idealized situation， it doesn't really matter。

 but you know don't mess with your clock signal。😡，Anyways， yeah， anyways， in many cases。

 one wants even more control over when the data is stored like we have。😊，Registers。There。

A register is effectively。Like I said， there are several ways we can go about doing it。

But this is how we're going to do it。What we're going to do is say。This is， what is this？

Is it a multiplex area， multiplex area？So this is our select pin。 It's a bit。 we have a one bit。

 a two signal，1 bit selector。When enable is low。😡，This signal is fed into the register。😡。

When the enable is high， this signal is fed into the register。 Well， this is the data one。

 So what's the other one， Well， it's itself， It's being fed back into itself。



![](img/f8a9756d687fde6044b4a0a3a8b03506_5.png)

That's going to be the design， but we're going to stop here and we'll pick up here whenever the next class is。

