# 【全集】圣弗朗西斯泽维尔大学-计算机组成原理-中英字幕-1080P-p28-Lecture-28---计数程序与条件判断--BV1iNwQzZEff_p28-

All right， what was the last thing？Oh yeah， this was me just saying that we could have saved data to any particular memory address。

 which could have then caused problems if we saved data to like an address of some instruction that is yet to run and that can create some trouble。

 which of course would be very bad。Alright， so let's make it， let's make another program。

 accounting program。 This is gonna be another simple little program。

That we're going to write machine code， and when I say machine code。

 I mean like the zeros and ones or of course， the hex， the same difference， right？

Let's make a program that would do this。 I just wanted to print。Z， one， two， three， four， five， six。

 forever。Now， of course， we know based on our system， what could our system actually count to？2，5，5。

 right， 255。 but what would happen after hitting 255？0，1，2， So it'll keep going。

 We know it'll keep going by virtue of just its design。But， you know， I want to make this program。

 This program will run forever。 There'll be no halt， right？ I mean， this， even in Python。

 this program doesn't end， right， It just goes。It'll count forever， and that's fine。

So I want to make this program。So。How do I do that？ Well， in Python。

 it would look something like that count 0 while true， you know， like loop always。

Print out the count， add one to the count。 So what would the instructions need to be for machine code。

Load  zero into register A， load1 into Reg B。Now。In order to output something。

 we have to save the value from register A。 Okay， so save the value， output the save value。

 perform the addition。Jump to instruction 3。 Re， repeat， repeat， repeat， repeat， repeat。

 repeat forever。 That's it。That's the program。Now， in this particular example。

Because0 and1 are small enough。 I could use those other load instructions that we have。

 I don't need to say load from Ram。 I could， but I could use the load D， load A， D and load B， D。

 load A， direct， load B direct。I could do that。And it saves RA addresses， right。

 because if I needed to load from RA， I need to have zero and1 saved somewhere。呃。I mean。

 we could get fancy and generate these things programmatically。 Okay。

 all Ram addresses that are empty are zero anyway， so we're not really losing anything。

 and then we can generate a one by adding one。 But now we're just working hard， anyways。

 load zero directly， load one directly， save， output， do addition， jump， save output， do addition。

 jump， save output， do addition， jump。There we go now。You even compare this to like the Python code。

 It's not even that far off。Right？Okay，0， the one。Print are these two steps。 And yeah。

 while true is up here。 But you know， I guess the jump is at the bottom。

 But you could we can actually see in this particular example how related they are。So。

 that's kind of nice。The current value of a is displayed by first saving it to Ram then outputting it as an unsigned integer。

If we did say output as a sine integer， what would this count to？But then what？

Then go to negative 128。I mean， you know what we'll do that in a second just to see how ridiculous it looks。

 but yeah。Addition adds the value in B1 to the current value stored in A。

 so like a plus equals B or more specifically a plus equals 1 since B is always one。

 that's kind of how I'm doing it。 and then finally the program must loop so a jump instruction is used to go to the address saving the value to a。

 and remember saving the value to a is like the first step to output。

So the complete machine code would look something like this。Two was low direct。What value04？

Is load direct into B？😡，1。5 F that is saved to memory address F。Save a to F output unsigned。

And if you're like， how does he know that because I remember them？And who here remembered them？

Who heres memorized all the instructions， some of them， maybe， yeah， well， Anyways， that's save。

 And the reason I know is I'm like， okay， well。Zero is halt， one is load RA， so this is， you know。

 and then three is load B from RA，4 must be direct。And then five and six were the saves。Okay。

7 is add。 I just know that。 And then the outputs， you're like D， how do you remember well。

 I remember F is halt and E was print signed and then D would therefore be anyways。

 I've memorized it just honestly like I've memorized it by like their physical layout in order。

 whatever。There is some memory work involved， nevertheless。

 Okay so save output add and then 9 jump to where address 2，0，1，2。 That's the save output ad。

 save output addd， save output addd。 and this will never end。It'll run forever。Again。

 we've saved here to address F。 and you might go down here and be like， well， there's no F in there。

 There' there's nothing there。 I know because we don't need to load any data from the get go。

 There's no program data here。 It'll get calculated。 The sum will be calculated。😡。

Programmatically and saved within the program， it's a runtime thing。

noticeice that the program has no halt， so what happens we already talked about this， right？

If we get to 2，55。 so 8 ones， we add one， we get the carry bit。

 the carry bit just kind of disappears。 It gets lost into oblivion。

 and we restart with the 8 bits we have， which is back to 0。Yeah。Since the program never halts。

 it could run forever， we won't let it。It would run until it's turned off by something external to the system。

 though， which is kind of like an interesting thing to note， I suppose， is it will run forever。

 but unless something external from the system messes with it。It'll run forever。

 The number of clock cycles this will take is infinite， so now we're thinking like。

 okay what's what's the resource cost of this well the number of clock cycles forever。

 it's never going to end， it'll run forever， the amount of RA， pretty simple right，61，2，3，4，5。

6 plus the F that we use at runtime。So one address used to store the data。Cool。

 any questions about that program， fairly straightforward？So， let's go。By the way。

 pay attention to how we're doing this because you're going to have to do it in the assignment right If we want to load a program into Ram。

 we have to go file circuit specific settings， advanced， This must be checked。 and then here we go。

 and we navigate to the one we want。 Fortunately， I'm already there。 I want to add subtract。

 what is what do I want， I want counting。Open。ok。😊，Turn that off， I hit run。That's the program。

 yet it's there， we're good。So。Now， let's do it my hand。 By the way， we were typing this in lab。

 So like， I can go here and click clock all I want。 But if you just press C。It'll do it。

 And I can hold C。Which kind of nice。Right。Should I stand here until he gets to 255？Yeah。

 you think it' not。How many clock cycles will this take like per cycle， though， let's think？One， two。

 three， four，56， seven， eight。 Well， these two actually only happen first。

Right getting A and B set up。Then。Okay，1，2，3，4，5，6，7，8，9，11 12，13，4， 15，16。One，2，3。

 four5 so 16 clock cycles per like cycle， except the first one will require 20 because  one， two，3，4。

5 oh no， 24， part of me。We'll start a real time clock， I don know， let's do 50 hertz。No。

 that'll be only like one a second。 Let's do 40，8，1，20。240。All right there we go。

 now we're counting here we go， this time I will let it go to 255 because why not it's always fun。

Make sure we're not crazy。Imagine it didn't。We'd be in big trouble。 And yeah， there we go。 Okay。

 we're good to go， awesome。😊，And then for the fun of it， let's stop now， actually， can I？Noo。Okay。

Hong。Hm， how do I want to do this？Let's go。Desktop。

What I'm going to do right now is I'm going to modify it。To not do the unsigned printing。

 let's do the signed just for fun。Tpics。Where are we programming？Counting。Is this right， no。

Is it under control logic？Counting output， yes。fei。😔，Alright。D， let's make this E。Save。Kinao。

Did it actually change it， It did， Okay， good。So we should see it to get to 127， and then。Yeah。

 there we go。 Cool。 And it goes to negative1 back to 0。 So we'll go negative 1 to 0。 So I guess。😊。

If we could have started this。At。LetsSo like if you look at it now。Nothing looks wrong， right。

 It goes from negative 128 to look it'll go to 0， and it counts up。So now we've just kind of shifted。

 except of course， it was weird because we started at zero。

We went zero to 127 and then look negative 128 back to zero。So it's like we started in the middle。

But like if we didn't know where we started。We would look at this and be like， well。

 it's still counting like forever。 it's not from zero to whatever。

 It's starting like it's going from this is the smallest number。

 but wouldn't it be nice to start at the smallest number。Yeah， okay。

 so let's modify our program to do that。So。I want to start from negative 127。Or no， maybe 128。

What is negative 128 binary？You're calculating it。Come on， that's easy，1，0，0，0，0，0，0， right？

That's negative 128。Let me put it this way， negative  one is all ones。So the other end of that。 But。

 you know， knowing the sign there we go， cool。 So we need to put this into a。

But I can't use load a direct， right， I can't put negative 1，28 in there。 In fact。

 I can't put any8 negative numbers into a with the direct load。 Remember， we talked about this。

 Who remembers why。Well， we'll pardon。 too long。 Yeah， that's really。 And we'll。

 we'll review it in a moment just because I think it's kind of important and fun to talk about。



![](img/beda6ddd90618865b0c071206ce5ea47_1.png)

Let's go modify this program。 So I want to start with。



![](img/beda6ddd90618865b0c071206ce5ea47_3.png)

So I want to actually load like1 E。You know， I don't like that。

 I'm I'm going to make this F and then we'll make these E's。

 So now we're going to save the data that we're calculating to here the second last memory address。

 but I'm going to load。So that would be like 8，0 be。No， yeah， that would be。1，2，4。

I missed the zero there， by the way。One， two， four it， yeah。Because this is 80， right？ Yeah， yeah。

 okay。So is it clear what I just did， I modified the program to load from memory address F that number into a。

We can still load one。Into。Into。B。But now we're also not saving F anymore。 we're saving the E。

 and we're also outputting the signed。Yeah， happy。Let'sSa this。And rerun。

So now we should start at negative 128。Looks good， cool， great。What if I wanted to count by twos？

That's pretty easy just。Go here and。Instead of adding a a one， let's make it， make it an odd number。

 Od numbers are more fun。 Let's count by threes。😊，I know we just counted by a odd number。

 but you let's count by threes。Okay。Yeah， it looks like it。 I mean， we're going pretty fast。

 but I I assume it's counting by threes because that's what the program says。Right， pretty cool。Oh。

 what if I want to count backwards？Okay， well， that's not too bad。 I can just say。Instead of adding。

 let's subtract。because I could add negative1， but again。

 I can't put a negative number with low direct。So let's just do subtraction。

Now we start at negative 128。But then immediately go to positive 1，27， which is kind of strange， but。

To fix that， maybe we start at a。I keep losing track of where I'm hiding it here there。

 So I guess instead of， instead of starting here， we could start at like 7。F。That would be 0，1，1，1，1。

1，1，1， right， Oh， wait， but is that。Yeah， that should be。 That should be it， yeah。That。

 that looks fine。 Yeah， there we go。 Co。 I don't know。 It's kind of fun， simple little program。

 But again， the system is running it on itself。 This is a pretty big deal。😊，Now， just as a reminder。

 the reason why we can't load direct a negative number is because the output from the instruction register can only be。

4 bits wide， right？ So if if I was like， oh， I want to output the number negative4。

 What is negative four in four bits，1，1，1，1。Okay， problem is， I put that on the bus。

 The bus immediately adds 0，0，0，0 to the front of it。 That is not negative 4， not negative  one。

 that's。15。Negative one with 8 Bs is 1，1，1，1，1，1，1，1。

 We've got these extra four ones that we would have needed。

 and we can't actually pad it with ones unless we really went on to add like some extra hardware to the system。

 which。Look we always have a trade off。Add more hardware to add this feature。 Do we really care。

 I can still add negative numbers。 Is it worth the pain and suffering of figuring out the hardware and the logic for that。

Maybe， maybe， not to me right now， that's for sure。But maybe in your case。

 it really does matter fine， but you know， it's always that trade off， right？

So any questions about any of this。No， everyone's happy。All right。Let's go back。

 I'm just going to go back and undo all those changes。Cool。Now。We can program the system。And。

Obviously， we have a。A giant， like limitation in that。We only have like really。

 the biggest limitation is that it's an 8 bit wide bus。 We only have 16 memory addresses。 It's。

 it's 16 B。 That's really not a lot。 Okay， so that is a significant limitation。

 but it has another limitation， another limitation that's not really a consequence of。

The the size of the bus。I could make this。I'm willing to bet if on the last assignment。

 I'm not going to say this， but if on the last assignment， I say， take our design and make it 16。

Instead of 8 Bs wide， make it 16 B wide。 You could do it。 It be kind of tedious， but you could do it。

 right。嗯。And if you were to do that， yeah， we would have a lot more Ram。 What's2 to the power of 16。

 right？ Well， that's a lot more so。Even if we were to do that。

 this system would have a huge limitation。And the limitation is。We can't make a decision。

Our program cannot make a decision。And without the ability to make a decision。

We ain't going to be touring complete。 We're not going to have like， it can't play doom in that case。

 okay。If it could make a decision， it could play doom if it had enough RA。

So and for those of you that don't raise your hand， if you don't know why I say it could play doom。

Okay， here's why It's a bit of a joke where like。Can I make this computer whatever it is？😡。

Play the game doom from like 1990， whatever。 right。

 And so people have like implemented doom in like Minecraft， for example， Okay， so it's。

 it's turned into like a bit of a joke。 And it's so much so that it's like a benchmark almost for like。

 is it turning complete， You can demonstrate it's， it's a fully capable computer。

 if you can make it play doom。 So maybe one day I'll have a version of this course where it can play doom。

😊，But right now， with 16 bytes of RAM， we're in trouble。All right， anyway。

 so that's why it's a bit of a joke， but it kind of makes the point that if it can play doom。

 it's a computer as far， most people would be satisfied to be like， it's a computer。If you Google。

 like， can it play doom， I'm sure you will find countless jokes about it online。All right。

It can't make a decision。 So like if I were to say， given some number， output one。

 if it's less than  zero or part of me， output one， if it's less than 10， otherwise0。😡，Okay。Like。If。

Number less than 10 is effectively what I want to be able to do here。😡。

I want to be able to have like， if statements。 Obviously， were programming the machine code。

 We can't write if， but I want bless you。 I want the。Ability to do the same thing。

 I want the ability to branch。We can't do that right now。 Our system does not have that ability。

So we're going to make it have that ability because that's really the big thing that's missing right now。

 I can't branch。 So， okay， let's consider for a moment before we start thinking。

 how do I make our system do that， Let's consider for a moment。Like。

 how close can we get to this with our， our system， Okay， so let's say。

I want to check if a value is less than 10。😡，Well。No， we've kind of played with this idea。

 by the way， in lab， right？But like if a value is less than 10， how would I do that？ Well， okay。

 let's load the value。Inter register A。And I want to know， is it less than 10。

 So I could check the difference， right， I could be like， this number -10。If a number minus10。

Is less than 0。What does that mean？It means it's less than 10， exactly。Okay， so we know like， okay。

 you know， we， we can do subtraction。Okay， so that's good。 And if I want to know like okay。

 is the number less than or equal to 10， well， I could check if it's 0 or less than 0， I guess right？

And if the number is not that， let's say the number is not negative。Then it must be greater than 10。

Let me put it this way。5-10， right， We know 5 is less than 10。 What's 5-10， negative 5。9 minus10。

 What's 9 minus-10， negative1 and I know 9 is in fact less than 10， 10 minus 10， well that's 0。

 and then like 11 minus 10， well that's1 and clearly 11 is greater than 10，10 is not less than 10。

 15 minus 10， well that's 5。 okay， clearly only for the negative numbers， I don't know。

 can you see that here。Well， only for the results that are negative are when these values are actually less than 10。

Degree， that's like what we're getting at here。What is the general idea of what a program would look like in our system to make this happen。

 Okay， so load value into register A， if the value in a。Is less than 10。

 I want to output one in then halt。Otherwise， I'll put zero and then halt。

 That's what I would like want my program to look like， right？😡，Load of value， is it less than 10。

 we magically find out。Outllput 1， halt， otherwise， output 0 halt。 That's the functionality we want。

 but we don't have that functionality yet， do we。So there is no way for our system to do this。😡。

But we do have like， we kind of do have a way to branch though， right？When I say branch。

 maybe branch isn't the right word， we have a way like， okay， what would branch mean in our RamM？

Imagine this was in RA。Like， okay， maybe this isn't like address  zero， address 1， address 2。

 address 3， address 4， address 5， address 6。If this case was not true。

 I don't want the program counter to go to like three， do I？😡，Or0，1，2， part of me。

 I don't want it to go to two。 I want the program counter to not do this next。 I want it to go like。

 do this next。😡，So we have to like jump around Ram and we already have an ability to jump， right？

We've got the jump operation， but the jump operation doesn't branch， though。 like it， it。

 it it jumps around Ram， but like it always does that。 It doesn't have an ability to make a decision。

 It's always going to do that jumping。But is there a way we can make it do the jump under certain conditions。

 That's what we want to do because if we could， if I could say，If this is not true， jump here， right。

 like I could do that。Or I could invert these and be like， if it is true， jump here， otherwise。

 whatever， it doesn't matter the order that we do these things。😡，But if some conditions true。

 then we want to jump。Then we would have a branch， basically go to like run like。In this case。

 it would say go to address 2 to run next or address 2，3，4。😡，To run next， Okay。

 that's like what I would say。 assuminguming this would be like 0，1，2，3，4，5。

 This otherwise wouldn't really be in Ram， I guess， but。Yeah。Do I have。Yeah。However。

 the current instruction does provide a way， therefore using the idea of a jump。

 the program can be reframed， so load value into register A， if register A's value is less than 10。

 jump to a part of RA containing the following instruction， otherwise do that。

That's like how we're reframing it， okay？😡，It's the same thing。 I just， you know。So here's like what。

We could have here。Right now here I've got my machine code。

 but I've also got parentheses describing what's going on kind of like comments。

 Now if you put this into digital， it's not going to work。

 it's going to be like I can't parse all that crap， Yeah， it's fine。

 I'm I'm doing this here for the sake of demonstration。

So the first thing is load data from address F into a。 What's an address， F， some data to check。

 I don't know what it is。 Obviously at runtime I enter or before runtime， I put a number in here。

 specific number to run。But this is what I want to check。😡，Okay so I load that into a。Then。Something。

Jump to address4 if less than 10。So0， one， two， three， four。DE that's output this one， that's a 1。

So this is like what I output if I， if it's not less than 10。

 and this is what I output if it is less than 10， okay。So these are just like data for outputting。

So if it is less than four， I'm going to jump somehow magically to here。😡，And then， halt。If it's not。

 I'm not going to jump output this value， the zero。😡，Halt。Do we see？Now。

 you might say you've got two halts here。 Should you only have one halt。

 and then you can do another jump fine。 It doesn't matter， right。 I'll show you what I mean here。

 I'll show you what I mean now， because I think it's kind of nice and fun to。

 to think about how these programs can change， especially for such simple things。😊，What is happening？

I did no such thing。So。There are people out there that would say。

 like you your program can like halt into two different areas， and that's not good。

 Those people aren't。They're not right， but they're not wrong。

 There's something to be said about having like a one exit location for your code。

 So what you could do in a situation like that is say， like what was jump always 9。 and then 0，1，2，3。

4，5。Yeah。So if you're one of those people， that's like， I don't like having two halts， fine， do that。

😡，You're not saving any Ram， we still need to jump to there， but know if you're one of those people。

There you go， I've satisfied， you， are you one of those people？Maybe sometimes。

To be clear about what I mean is before I had two halts。Basically， the program。

Like something we branch。And then， halt。I'll do like H for H， That's like the flow。

There are people out there that would be like， you shouldn't have two places where it could end。

So all I'm doing is。Shoot， where's my eraser？Effectively。I'm having it like come back with that jump。

Okay， is it clear what I mean， yeah， okay。二组。What's notad。All right， great， so problem solved。😊。

I mean， mythologically， we know what we would want， but。Our system can't do that。

 It's great in all to think of an instruction that can do that， but。If I were to say to you， okay。

 go make that instruction， our system doesn't have that ability。

 We don't have the hardware to do that。 Think about it， right， How can we make it jump。

 You look at the hardware。 It's just， there's nothing there。

 I can make this an exercise and you'll lose your minds because there's nothing there to do it。

 We're missing a key feature here。😡，So it's great to have like。

 this is what we want to be able to do。😡，Can we do it？ No， not yet。

All we have to do is add a little bit more hardware to our system。😡，And then we can do it。

 Now I'll warn you。It's not trivial。 It's not overly complex。 I want to be clear。

 but it's definitely not trivial。Okay。Any questions about the logic that we want to have？

And is it clear what I mean by the logic， like if we had the ability to jump。

 if I had a magic instruction that would be like jump if。Then we could do this。

We just need that like jump if。What would that even mean， how can we do it？😡，Now， of course。

If you've been doing the labs or the third assignment。You already kind of know， okay。

 we have an ability to check conditions。So like， there's clearly something there， yeah。

Now we're not going to do it with the comparator， we're going to keep it simple。So， unfortunately。

 the jump instruction available always jumps。 There's no condition， like I was saying， therefore。

Like， what are we going to do， we have room？We have three unused instructions， right？

We had 16 possible。 we only use 13。 So we have room。 We could add more instructions， but again。

Having the room to add the instruction is not the problem。

 The problem is the hardware doesn't exist to do this。So。What should the conditions be。

How should the system handle it？Okay， so we want to be able to do a jump on a condition。 Now。

 by the way， I think I probably do mention this as we go。Technically， okay。

What should the conditions be， How many different conditions can we check。

 Is it greater than less than equal to all these different things， right？

 There's a lot of things we could check now， technically speaking。All you really need。

Is the ability to check one condition。Not a special condition， just a condition。 And then suddenly。

 you're a a terrain complete computer。 Now， just because just because it is doesn't mean it's easy to use。

 So we're gonna add a variety of different conditions that we can check。😊。

That make it easier to program for。 But technically speaking， to make a turn complete computer。

 all we need is the ability to check like a condition。 And then we're good to go。 Alright， anyways。

 So having a， like， what should a condition be， Should I make an instruction that says， hey。

 if are you less than 10。No， that's stupid， right， That'd be like writing a fun like that。

 that's stupid。 It's too specific。 It might be very helpful in one very special case when you need to check them with values less than 10。

 No， you want to know is a value less than some arbitrary value or something， right。So。

What we'll do because we just， like， we just talked about it。 We just said， like， okay。

 if I could check if something is less than 0 or if I could check if something is 0。First of all。

If I can check if something is zero。I can check if two numbers are equal， right？😡，Why。

 if the difference between the two numbers is0？They're equal。😡，Right？

If a number is less than 10 or less than 10， if a number is less than 0， if it's negative。Well。

 if the difference is negative。That means something that tells us something， right。

 So we're not going to say， hey， is something less than 10。 No， we could say like， okay。

 is it less than 0。And we're also going to want another condition to check if it is zero。

And with these two conditions， we've got a lot of power now， technically， we only need one。

 but it's going to be nicer to have both。With that， yeah， like， here's what I would say。 Okay。

 value-10 is less than 0， Then value is less than 10， right， inequalities move things around。

 There you go。And the equals is nice。 So yeah， okay， here's what I say。

 I'll read it out because I want to make sure I don't miss something critical here。Tyly。

 the system only needs the ability to check one condition to be functionally complete。 For example。

 only having the ability to check if the value is 0。

 would be enough for a system like this to compute anything computable。 Now。

 what is computable and it's vague。 However， consider the number of steps required to check if a number is less than 10 with only the ability to check if some value is 0 versus ability to check more conditions like less than 0。

 okay。Only with zero， what I could do is be like， okay， keep。😡。

If I want to know if a number is less than 10 and I have the ability to check if a number is less than 0。

 how do I check it numberumber-10， Is it less than 0 or not， okay。

If I only have the ability to check equals， I'm kind of in trouble。What would that look like。

 I can still do it。But my program has to get a lot bigger。

Because I don't have a specific instruction to check for me。

 What I would do is I would keep subtracting one， and then check。

If the number is less than if it is 0 before like if I ever hit 0， right， do you see my， my point。

 So there would be a lot more。 And in fact， with more instructions。

Let me put it this way if the numbers are bigger。Look， subtraction is subtraction。

 right with the addd or how many clock cycles does it take to add two numbers together？

Don't even think of our system。 If you have an addd or how many clock cycles 0。

 It's a nonsequential circuit。 You put two numbers in。 It gives you the output。

 same with subtraction， right。So what's the computational complexity？Of the two number， it's just。

 it's a constant time thing to check if something， right。But if I had to like。

 loop and keep checking， Do I ever hit 0 while decrementing。嗯。

I fear I'm being unclear and I am conscious of time。If I say x minus 10。Okay。If that is less than 0。

That means x is less than 10， right？I can do this calculation like that。 Okay， cool。

 And then I guess I do the comparison， which happens in one step。 I guess floor。 somehow。

 we don't know what the comparison really looks like yet， but whatever。😊，If I had to say， okay。

Is x less than 10。 Okay， I need to loop。10 times， okay。And I'm going to subtract one every time。

 and check。If it's less than 0 or if it is 0， okay。If I ever hit 0 before I'm done looping 10 times。

Then it must ultimately become less than zero， meaning it is less than right， right， right， right。

 right， cool。But， of course， how many times does this have to run， Well， potentially 10 times。

 So this not only do I have to do it programmatically， it also takes longer。

 There's like computational complexity involved。😊，Wof。So hopefully。

 this is a clear example of how your decision of what instructions you have。

Can really affect what your programs look like and how good they are。Do you see like it's really。

 there's so many different dimensions on how to optimize your system。

 It's not just about optimizing code， it's about optimizing what instructions there are。

 what your hardware is and all of that stuff， which I think is pretty cool。All right， so therefore。

 to increase flexibility and ease of programming， several conditions will be included in our system。

 so we talked about two。Another condition that we're going to have is an overflow one， okay？

If if the overflow bit， if the carry bit is ever high after doing an operation。Will。We'll crash。

If the carry bits ever high， who have wheel halt， I don't know， we can stop。

 or maybe we I don't know do something else， start counting backwards， whatever。Okay， fun。All right。

So since the A， okay， since our system a bit， overflows may be common。

 we might want to check if we have an overflow because that might mean something， right。

 So therefore， three conditions will be included0。To check if some value is less than0。

 although really。This one's tricky because。Like， how can we check if a number is less than zero？

The sign bit， but it's not really a sign bit， but it kind of is a sign bit。

 And so if I give you this number。Is that number less than 0， I there。You tell me mean in。1，2，3，4，5。

6，7， no， that's just 255。Right， so。The problem is， is it an assigned or unsigned number。 So really。

 we don't actually have the you will see。 I， I will show you。

 I will hopefully make clear that so we're gonna check if a number is 0。

 if some value is less than 0， kinda。 and we'll check for， if an overflow happened。😊，Now。

 so like I was saying， though， if some value is less than 0。

 really all we can ever do is check the most significant bit。Right？

If the most significant bit is high， then we can make a decision if we're dealing with numbers that might be negative up。

 okay， great。 now we know now we're cooking， But otherwise， who knows what's going on。

 We just have to be careful。 What does it mean。So checking and overflow is a little trickier， though。

 than the other conditions， because。Like you can't just look at the number。Like。

 if I want to know if， if something is 0， I can look at it， right， If I want to know if something。

 if that' sign， if that most significant bit is high， how do I， I just look at it。

If I've given you a number and I say， like， hey， did an overflow happen， You're left going like。

 what， that has nothing。 I only have 8 Bs。So we need a little bit more hardware or something to check that。

 but we'll see that shortly。Yeah， and so like an overflow could only have happened if it was the result of some arithmetic here。

 whether it was addition or subtraction， right， That's the only way an overflow could happen。

 If I give you the number 2，55 and say， like， hey， was there an overflow， You're left going like。

I't know， so we would have to have known if some like operation caused it to happen， okay？Cool。

You might remember。This was the design of like this is like the high level idea of an ALU。

 This is the common symbol you see。Opper end， opera end， A B， some result。

 and it's got some like off code right， Like if you remember， based on the AUs you designed。

 if you give it different codes， maybe this AU is going to do addition， subtraction， multiplication。

 a barrel of something some operation who cares。 Maybe it's and or not whatever。

But I talked about these magical status things here， these side effects。

 these yucky things right here。That's what we're talking about right now。

If this operation just caused a carry bit to go， that's a status symbol or signal。Okay。

 that's what's going on。 I guess this A you could also get status in as well。

If if the last thing we just did caused an overflow， maybe it affects how this works。

It has the ability to affect itself。There's that weird pattern again。

 that shows up at anything interesting。 The ability for something to affect itself。So。

 that's pretty neat。In fact， like。With this， like， okay， it should be clear like， okay， if。

 if the last operation caused an overflow， that's a status signal。 We could save that information。

 Yes， it did。So now what？We could also do the same thing with the 0。

A negative or sign significant bit。If the last operation resulted in a 0。

 that could be another status signal。 And we could remember that。Or maybe if the sign the， the。

 the significant bit was high， I'll remember that。Then if that signals high， if I have a jump。

 I could be like， okay。😡，If this signal is high， that jump will do one thing or not。😡。

That's where we're going。If you go and look at the importable A U in digital， which， by the way。

 is not under the components thing。 You'd have to like import it another way。

 But if you go and you look at the A L U， this is like you could get this in digital。 And if you do。

 you will see A B。This is a carry in。Op code， which am I doing add and subtract， multip whatever？😡。

Why is the output zero negative carry， It's got three status signals。That it keeps track of。

That's what we're going to be working towards。😡，It's now just a matter of hardware to be able to。

Keep track of those signals。And then if those signals are high。😡。

My instructions have to work a little differently。😡，Any questions about that？



![](img/beda6ddd90618865b0c071206ce5ea47_5.png)

All right， we'll end here for today。