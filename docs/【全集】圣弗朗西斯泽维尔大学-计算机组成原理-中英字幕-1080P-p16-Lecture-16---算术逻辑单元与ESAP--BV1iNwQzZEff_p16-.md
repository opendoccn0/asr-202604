# 【全集】圣弗朗西斯泽维尔大学-计算机组成原理-中英字幕-1080P-p16-Lecture-16---算术逻辑单元与ESAP--BV1iNwQzZEff_p16-

All right， so。We were talking about ALUs， and I even showed like ALUs are far more gentle than what we're going to do。

 Our ALU is only going to do addition and subtraction。

But we even looked at like this ALU that came with digital。

 it's not built in like a regular component， but it is a custom circuit that you can import into your circuits。

And all it is is a series of these operators a subtract and or exclusive or， not negation。

 and they don't even know what these are， it's hard to see。

But a bunch of operations that depending on the input string。Would specify。Which of these AB。

 which of these is actually being mapped to the output？So it's pretty cool。 It's a simple design。

 Now， of course， each of these has its own design inside， right， add， subtract and or like， you know。

 we know that these all kind of have their own configurations。

 But this is the general idea of the A L U。😊，Our ALU is going to be simpler。Anyways， this is。

 this is like digital's A U。 If you import it。 Again， it's not a component。 Like。

 you can't go find it up here， component。There's no A U in here。

You'd have to import it some other way there ALU， hey， it worked this time， okay， cool。

And it has that symbol， which is a custom symbol that you can do in digital， which is pretty cool。

 Anyways， because otherwise， if you import some other arbitrary。Custom。Well。

 it'll just be a box by default， but the AU， they added a custom little symbol for it， which is nice。

All right。Designing a sophisticated AU is not difficult。

 It's basically just a series of the operations and then a multiplexer， right， That's it。아。And。

Ours integrating one into our larger architecture is going to be a challenge because of the design that we're going to use。

We're going to be building a working computational system。 It's going to be functionally complete。

 It's going to have everything， but it's going to be limited in some of its。

And there will be some limitations， none of which are like computational limitations。

 but some constraints， and these constraints will make it difficult with our current iteration to have this general purpose ALU。

 So we're gonna to have a very specific， simple version of an ALU that can do add and subtract okay。

嗯。Even with the simple ALU though， our computer will be Tring complete and for those of you that don't know what it means。

 that's just a fancy way of saying like it can run doom。

 it can do anything any other computer can do， although ours is going to be constrained by the fact that it's going to be8 bit as opposed to 64 bit or something。

Okay， one may have noticed that the AOU is effectively a function that takes him， oh。

 this is just me talking about。I'll read through this because I did talk about a little bit last time。

 Take input to produce an output， however， one may also notice the function may have side effects changing the system status flags in your computer science courses there's been a strong emphasis avoiding side effects and writing peer functions。

 which is this seems to violate yeah for better or worse， under the hood。

 the common model design architecture for computers are very stateful。This。

These designs are very stateful。 They are。So side effects are going to be a thing， but fortunately。

 we really don't we don't have to go far off of our layers of abstraction to be able to start pretending things can be more pure and not stateful。

All right。The eater simple as possible architecture。

 If you go into Google and you type simple as possible architecture， you will find。Here。

You will find this。Okay， it is a computer architecture design that is designed to be as simple as possible。

There are technically simpler ones， depending on your definition of simple。

 but this is our simple as possible design。 And it was created by。Mulvinno and Brown。

This is going to be what we're working towards。😡，However。

We're going to be working towards a slightly modified version， not very much modified。

 but a slightly modified version based on the work of Ben Eer。

 Ben Eer has this YouTube series where they build like this。

 like computer that we're going to kind of be working as well。

The the thing we're working towards is not going to be an exact copy of like Ben Eer's version of the simplest possible design。

 but it's gonna be close enough that we're gonna to call this the the eater simple as possible architecture。

 Allright， So at this stage， we've learned about all these components。

 And we started putting these components together into these like modules， like a Ram module。

 registers， this adder， right， all of these different things。

 Now we want to start putting them together in a coherent system。

And we're gonna want a bit of a roadmap to do that。 We're not reinventing the wheel。

 We are going to be learning about how these computers work with a roadmap。

 And the roadmap is going to be this simple as possible or either simple as possible design or Eap。

 okay。呃。Yeah， so this is the idea。All right， we've got this common bus。

And all of these different components， all of these different modules are going to be connected to the bus so they can communicate with one another。

 but we saw with all those little signals like we did with the RA and the register by controlling when we activate and deactivate certain modules。

 like output from this module and input to this module， we can move data around。😡。

We're just going to scale that idea up with additional modules。😡。

But what are we going to have on this system， Well， we're going to have a clock。

 That is the thing that synchronizes the whole computer。

 Everything that happens sequentially in the computer is going to be synchronized with the clock。

 There's going to be a lot of components within the computer that aren't sequential。

 They're just combinational circuits like a basic adder。 But nevertheless。

 there's going to be a general synchronization with everything going on in the system。

 And that's what the clock is。😊，We also have RAM。But we also have this thing called a memory address register。

Now we know what a register is。But what's up with this memory address register。 Well。

 we'll see that in a moment。 Basically， the information on the bus is always changing。

 It's very transient， right。So if I want to remember in our design how we had those separate signal lines for address。

Those two little signal lines， and we call that the address bus， and then we had the data bus。

 and our design， it's actually going to be a common bus。But if I want to specify a memory address。

 like memory address too from this database bus。And put it into Ram and tell， okay。

 output from memory address too， well， we got a problem because we're reading from the bus。

 memory address too， and we're trying to output information to the bus。

So a simple solution of that is create a register to isolate that from the bus。

 put the memory address in here， now we know the memory address and now we can output to the bus more on this in a moment。

 but that's the purpose of that， we've got this instruction register。

This is going to be something we're working towards。

 This is one of the later things we're gonna be talking about。 But an instruction register is， well。

 our computer is going to we want to be able to program our computer to say， like。

 add these two numbers together。 for example， So I want to be able to put that instruction somewhere。

 That's what this is going be。 And this is the control signals that's going to be controlling when and every module is on and off and outputting and putting and everything。

 This is something we're going be working towards。 This is one of the more complex aspects that we're building towards。

😊，Over here is the program counter， very simple module。

 all it does is count with clock cycles sometimes。😡，Basically。Think of Ram。

 We store our programs in Ram， and our data。But we want to start running our program。

 We probably start running our program at memory address。 In our example。

 it's going to be starting at memory address 0。And then after we're done executing memory address 0。

 we need to go to the next memory address。 So now it's one， and then two， and then three and so on。

 That keeps track of where we are in our program。 Interestingly。

 it actually keeps track of the next instruction in Ram。 but that's later。Register A， Reg B。

 we have two registers， A and B。These are， these are just things that like， they're like our hands。

 We have Ram， and then we could put information in our hands that we're like， actively working with。

We have our adder， well ALU， we're calling it the ALU， but it's really just the adder。And subtractor。

 where based on the values in these registers， we can add them together。

And we have an output register。This is going to be a way to display information。😡。

We're going to use seven segment displays。 Does anyone know what that is。You all know。

 if you don't know what it is， you do know what it is。 That's these things。嗯。

We're going to use these to like output information， but what information do we want to output while。

 whatever we put into this output register， more on this later。Right now。

 I just kind of threw you into the deep end of like this is our roadmap。😡，And like， okay， well。

 that's a lot of information。 Yeah， I know it's our roadmap and all we've really talked about so far is this。

Registers and like our adder。Okay。In fact， we already kind of had a design where we had RA。😡。

A bus and a single register。That's what you did on the test even right。

 what would the signals be to move data around？So the design is simple to follow and understand。

 while still being touring complete。 Further， it's a straightforward to add to its scales really nicely。

 And it will also serve as the basis of， of going deeper in architecture complexity。

 So the A L U will serve as the starting point。😊，For our Eap computer。

 we already kind of had some form of bus and what not， like I would say with the register and Ram。

 But we're going to revisit that。 We're going start with the A L U。😊，And here's the design。



![](img/081207a802c6cbc4e40a91391fe57ee1_1.png)

嗯。

![](img/081207a802c6cbc4e40a91391fe57ee1_3.png)

Let's just open it here。Nope。There。Can you see that reasonably well， it's kind of hard to see。

I think it'll be fine。So what do we have？Oh， okay， we've got our Tela。

 We've got a clock and the clock is hooked up to everything。 That's synchronous。Which is， okay。

 the register's sequential logic。 The adder actually doesn't need a clock thing just because it's always adding whatever the inputs are。

So there's only really two things here that have the clock。

 you'll notice that the clock signal goes down， that's just for like visual clarity。

 it's just a clock signal。We have a bus， this is our data bus， data 0 through7。Combined on one line。

 and down here we've got outputs for no other reason of just observing the outputs。

We have two registers。😡，O。The data can come in from the register。

The clock goes to the register that goes for A and B。

And you'll notice that the registers have an input enable。 Oh， no， input enable， an output enable。

 We're using just a driver to turn output on or off。 But remember， the drivers are great in that。😊。

It can allow a signal or high impedance， right， remember that was important。

And these signals are hooked up to some control lines here， AI， A O， A in， A out。

Figure that makes good sense。Be in， be out， and then here。We've got。The adder， now。

What's neat about this design， I don't know if needss the right word。

 but what I think is neat about this design is。These registers。The output enable is here。

 but you'll notice that the signal going to the adder。😡，Is before the driver， meaning。

 remember how their registers are always outputting the data of their storing？😡，Whatever Q is。

 it's always there。 It's always outputting。 So at any given time。

 the adder actually always has the sum。Of A and B， it always does。

 because a is always outputting its value， the driver blocks it from going this way。

 but the A can go into B。😡，Or sorry， into the adder， and then B a similarly， I mean。

 it could be this negated thing。ThereBut with this design。

 the adder is always calculating the sum of the A register and the B register。😡，However。

 we control whether so this right here is always the sum。

 but we are using a driver to turn on and off when we really want output from the ALU。唞。

I think that's pretty cool。And then finally we've got the subtract line that's we already saw it。

 right， we use the XR as an inverter and whenever sub is high。

 we also include one on the carry bitden。Ferttues complement。Pretty neat。

Any questions about this general design here？There's a lot。

 but every single component we've explored before， and if you take your time。

 I know this can make perfect sense。We've got ways to put data in。Register， register。

 this is always calculating the sum but we may or may not want to actually output it to the data line or like to the bus。

 and we've got our control signals here。So for fun。What do we want to add together？😡。

Give me a number。10， perfect。 So let's run。 How do I put 10 into register A well。

Let's put 10 on there， so we put 10 on the data bus。Now， if I just run the clock。

 nothing is going happen because I need to enable A N。Right？There。Now， it should be in there。

 In fact， if we zoom in。Yeah。Did a goodlash in there， okay， whatever。So this value， yes。

 you could see interestingly。This line here， which is。From A。It's an A， which is 10。Now。

 why is it saying， oh， now， oh， here's an interesting thing， you might say， well， hold on。

 there's an A on this line and that's coming from here。😡，No， the egg is from here， it just a can't。

Go that way。Right？Now， what value do we want to put into B？😡，Pardon 11。 That's easy。Now。

 we don't want to A enable。 We want B enable。Perfect。😊，Okay， now I'm going to turn these off。

Off as in putting them in the Z state， that high impedance state。 Okay， oh， let's。Turn B off。

 Okay great now。Everything's fine， everything's latchched， I can spam the clock。

 nothing's going to happen because information has been latched in and the A and B are not reading from the bus。

So what do we see here？The data here is Z。 The data here is Z， but the data out of a should be 10。

And we could even see that A and B， it's really convenient that the values 10 and 11 label the registers that they're coming from。

 That's to be clear， purely coincidental， just a fun little quirk。

 The fact that this is a is not because it's from the a register。

 but it's because the a register is storing the value 10， which in Hex is 10。Similarly for B。

 you know， it's kind of funny， right。So don't， don't get it twisted there。 It's not labeling itself。

 okay。Now， that means the value here should be。1，5 in hex， right， So what is 1，5 in Hex。 Well。

 that's 16 plus 5，21 is 10 plus 11，21， yep。If you're wondering how to wait， how did I know what。

 because I hovered over here and it said， O X that tells me this is a hex number， I've got a1 and a5。

 if I have a one there， that means 16。And then a five that just means5， so 16 plus 5 is 21， right？给我。

All right。Now， what do I want to do？ Well， okay， we clearly see that A And B are 10 and。

11 respectively， but for the fun of it， let's just go down here and do A out。We see 10 right。

 notice we didn't need a clock pulse for the output to go there， no。

The clock pulse only mattered when laching the data in， not from one outputting from a register。

This is good in the sense that like I want to make sure the data from wherever it's coming from is ready to be latched in。

😡，On the next clock pulse， right？And then， okay， if that's there， B out， we see 11。 Co。

 Should I do A out and B out at the same time。No， everyone no， no， Yeah， that will crash this。

 This is bad。 We don't want to do that。 So we'll turn that off。 But let's output the A L U。

 What do we see， Well， that's 16 plus 4 plus 1。Which is of course， 21。

 then if we follow that trick of hex， we look at four bits at a time， 0，0，0，1， that's a 1，0，1，01。

 that's a 5，1，5 hex。 there we go， cool。Now， for the fun of it， let's turn on sub。😡，Whoa。

 we see everything turn on。Does that make sense？Well，10-11 is negative 1。

 What's negative1 in two's complement。All one。Even if we weren't thinking in's compliment and we were thinking。

 no， this isn' this is unsigned。This is unsigned like well， remember。In the the way binary works。

 right， if I have like imagine I'm counting in binary， let's just do 4 bits for fun。😊，Right。0，0，0，0。

0，0，0，1，0，0，1，0，0，0，1，1。 Eventually， I get to like 1，1，1，0，1，1，1，1。 What comes after 1，1，1，1。I mean。

 lower this for you， what comes after 1，1，1，1？0，0。1，0，0，0，0。 But， of course， that doesn't exist。 So。

 you know。So if I'm at 0，0，0，1， what comes before 0，0，0，0，0，0，1，0，0，0，0， what comes before 0，0，0，0？1。

1，1，1。 so like it's still like an overflow issue。But backwards。Right。

Because the overflow goes in one way， but it also goes the other way。 also conveniently。

 twos complement is two complement。Cool， cool， cool。 So we did the subtraction。

 and we suddenly get negative one， which makes perfect sense。😊，Cool， right。

 I think that's pretty cool。So， great。Any questions about that？How about this， let's do the sum。😡。

What if。Lets see if I can get this working stop。 Okay， so I'm going to put。Wen。Into。Nou。B。Okay。

Perfect。And then I'm going to put。Nothing on the bus。All right， but。I'm going to output the sum。

 What is a plus B right now， Well， a is0 because I restarted it right and it's going to be nice instead of it zero。

😡，Let's， let's make sure that's actually true。Let's A out。Nothing there B out should be one。

 perfectf。 We've got 0 and one。 What's a plus B。It's not a trick question。One， thank you。

So let's output the ALU。😡，But we're going to input it back into A。Okay。So the AU。

And I'm just going to spam。 Watch what's going to happen。What am I doing？I'm just incrementing， yeah。

I'm saying。you remember doing this on your calculator be like。

 counting right plus one equalss equals equals equals， right， That's all we're doing。Is I'm okay。

 I've got zero here， one here， output the sum but put it back into a。

 which immediately always gets fed back into the ALU， and we just output it， output it， output it。

 output it， output it。Pretty cool。I mean， we could play the same game。

And make it count by whatever we want。 here， I'm having it count by。Count by ones。 But， you know。

 we can count by twos。 We can count by whatever we want， right， Pretty neat。Right。Let's keep going。

 Oh， we're getting there。Oh， halfway there， right， How do I know I'm halfway there？

Cause one more bit doubles the number。 So let's press clock 100 and100。20， thank you。Oh。

 we're going to do this。You're here with me for the ride， I'm committed。

And what should happen once we get to。All right， we're three quarters of the way there。Oh。

 we're getting there。My arms is starting to hurt， though。I'm missing it。Now what's going to happen？

In fact， shoot， I can't modify it。When来。Okay， I'm going to pause it， what's going to happen？

A back to zero， right， but what would be coming out of here？The carry bit。

 there'd be a one there because we overflowed。I should have added a little output signal here just so we could observe it for the fun of it。

Any questions about what we were doing there？Again， you could start to see， okay。

 in the previous example， where we were moving data around。

 we were just shuffling data around between RA and a register。😡。

Now we're sure we move data around from the input into some registers and from the ALU to a register fine。

 but now we're performing an operation。😡，We're doing arithmetic， Sure it's simple。

 but we're now like we're doing computation now。😡，And we were doing the computation by just controlling these signals。

说。Let's just go backwards， though。Anyway。Anyways， it's cool。 I it's pretty neat。



![](img/081207a802c6cbc4e40a91391fe57ee1_5.png)

我。No。😔。

![](img/081207a802c6cbc4e40a91391fe57ee1_7.png)

All right， I think we covered everything here。How does this compare to the ESAP system， well。

 we've got the Data bus here in orange。Orange， we've got the clock， red， red。

 then we've got the register over here， the register is above and below into the ALU。

 I just put the registers together。In the A L U。 But that's the， that's what we've got。

 We're missing several chunks， but we're working our way there。But that's what we got。ok。

It's possible to see how the ALU fits in the whole ESAP architecture with the AluU。

 Several components of the whole system are present， register A， B， AU， Data bus， and the clock。Cool。

 cool。 Further， the A L U does include the start of the control bus for the system。 Yeah， so the bus。

 Yeah， or the control bus being like this right here。😊。

Here we're not this doesn't show the control bus okay。

 the control bus is like how all those control signals， but it's pretty straightforward like okay。

 Ram has an input output。 ALU has really only an output， register has an input output， input output。

ok。Oh the layout of register B and the A you are swapped。

 A U is below both registers in the digital design， But between the register and the overview。

 this is irrelevant。 there's no meaning to this。 Okay， like， don't think like， oh。

 why did he do that。 I did that just because I wanted the registers to be next to each other other than that。

 I'm trying really hard to be following this design。

 I actually spent a lot of time thinking about how to lay out the system。 originallyiginally。

 I was gonna have all of this on that side。So like we'd have like the data bus and then the control bus could have been over here and then all the components over there。

 but that became really difficult to manage because it just got too tall and it just it wasn't going to work。

 So we're going we're going to follow this design pretty well。Okay， as long as the inputs it out。

 Yeah， so where they are doesn't really matter as long as everything's connected correctly。

There's one slight difference， which yes so。You'll notice here is a difference I did intentionally。

 This is an example of the where I'm breaking from the the Eap design。

 not only the simplest possible design， but even the Ben eater design where they do it this way。

 You'll notice that the a register can read and write to the bus。

But the B register can only read from the bus。😡，Okay。In our design。

We're going to be able to read and write to register B。Okay， now you might think like， well。

 why would I not want to be able to write back to the bus？We already have Ram。

And if you really need a position， like the registers are like a nice and easy place to move data around。

😡，But we can use other Ram addresses to do the same thing， Right。

 because if you even think back to the Ram design， it was just a series of registers stacked on top of each other。

 So we already have a bunch of registers。 So one more registered input output， whatever。Here。

 the B register in this design is really acting as not even its own register， but like the AL U。

Where whatever， like if I have some value in here， I would say add to it。 and I would。

 I would add to it by inputting into the B register。

 but I would have no need to like get information out of the B register。Not overly important。

 having an understanding of what this is requires a little bit more knowledge。

 but at the end of the day， there is a difference。 Our design。

 we can read and write to the B register because it was trivial for us to add it。

Like if I'm building this physically， this requires additional components to be able to read and write。

In digital。I just。Click the mouse twice， right， like it's easy。 so it doesn't really matter to me。

And it doesn't add any extra complexity for us， and it gives us a little bit more flexibility in terms of when it comes to programming the system。

But once we get there， you'll see there's always these trade offs。Okay， adding， okay。

 executing arithmetic。 We already did this， right， load 15 into a 4 into B。呃。

And here's me showing the table for like， how I did that， right， Well。

 if I wanted to store the value now。Why am I showing D and Hex。

 There's not enough room horizontally to have a， a column for each of the D bits。

 So this is a brevity thing， which is usually why people are using hex in these cases anyways， So。

 you know。So I want to put F， that was 15。And 4， So I put 15 on the D。呃。And。Clock pulse。 Later。

 eventually， I don't even include the clock pulse kind of like on the test， right。

 Just assume each rows a clock pulse。Put4 into the B register their clock pulse。 and then output。

 Well， that should be Z output from the A L U here。 we don't even need a clock pulse， actually。

 because again， there's no clock pulse to output， it just， if you put output high at outputs。

 So that's why it's0。 But it doesn't really matter so much。

 whether that was 0 a clock pulse whatever。 effectively， you functionally the same thing。 But。

 you know， for correctness， it's a 0 here because it doesn't actually matter。

And here's how you would see it， right， put that there。Put that the four。Into the B。

I think I have a GIF here somewhere。Yeah， check this out。 I spent so much on this。



![](img/081207a802c6cbc4e40a91391fe57ee1_9.png)

Y'all better appreciate it。Appreci it。ap yes， clap。 everybody。 Thank you。 Yes， I know。 All right。

 there we go。😊，Anyways， I realized this GIF， we just did this in digital， right。

 so this serves more for later when you're reviewing。



![](img/081207a802c6cbc4e40a91391fe57ee1_11.png)

嗯。So I want to make sure I'm not missing anything important here。

There's no need for an final clock pulse to output from the A L U right， to provide another example。

 consider the problem of 15-4。 What would I need to do。 Well， these are the steps， right。

 This is like the pseudocode load 15 into a 4 into B。

 set the abstracttraction control signal output from the A L U store the result into the register A output from register A。

I didn't need to store it back in the registry， but whatever I am， just so it's saved somewhere。

Because otherwise， the value on the A U disappears until as soon as register A changes。

 some of these things can happen at the same time， like three and 4 can happen at the same time。总。

Think that each instruction is necessary like each step is necessarily one clock cycle。

These two things can happen on the same clock cycle。 We're doing subtraction and then output， right。

 that happens at the same time。After executing yet， there we go。

 And here's one warning because I got tripped up on this， too。

 Be mindful of the current state of the system。 Consider what happens when output puttinging the difference from the A L U to register A before and after the clock pulse。

 So what am I doing 15-4， that should be 11， right。😊，And so， that's 10。

11 but then I do a clock pulse and store something into register A。

And the control signals are set the same。 And suddenly， we see the value like。

 I just calculated 15-4， and I stored it into 8 clock pulse。 And suddenly。

 the A L U is now saying like， no， no， you've got 7。

The reason I have seven is because the ALU is still outputting。The value 14 was saved into a。

 so it's like we did minus4 minus4。😡，But I didn't care like， if I don't care about that second -4。

 well， then I just stop outputting from the A L U。 So you could be like， whoa， whoa。

 we just did it twice。 What happened， Nope， we didn't。 It's just by virtue of。 I put。

 I put 11 into here。 and then immediately， the A U is like， oh， well，11-4 is 7。

So we're seeing it do it twice， even though we didn't really want it， but at the end of the day。

 the value we actually cared about is still safely stored in Reg A。In this example。Okay。

Any questions about any of that。Any questions， thoughts， concerns， comments， anything？All right。

 let's do an activity。Let's following how this table is created。 Okay。

 so use this general design of the table。I'm going to write down。呃。Star。Result。Of。9 minus3 in a。

I don't mean just store 6 in a I mean。Put 9 into a。3 into B。

 perform the calculation and store it back into a。 That's what I want you to do。

 And you have to have it handed in by 1120。If the question is unclear， ask， ask， ask。



![](img/081207a802c6cbc4e40a91391fe57ee1_13.png)