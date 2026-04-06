# 【全集】圣弗朗西斯泽维尔大学-计算机组成原理-中英字幕-1080P-p26-Lecture-26---机器码编程--BV1iNwQzZEff_p26-

Okay， we are going， okay。

![](img/2241bbe416d6fa88584ad98e3e9e96ff_1.png)

So just very quickly reviewing what we did last time because it was a pretty big deal。

We had the instruction register and the instruction register you know， from there。

 we could put a value back onto the bus。 that would be like the opera end。

Often it references a memory address， but it could also reference a。啊。It could also reference。Like。

 it could also be like a piece of data。嗯。but then the K gray we have the instruction right here。

's hanging out。 it's four bits of that operator or it's four bits of the instruction。

 the operator part。 But of course， each operator actually has several parts to it。

 like we were talking about full control logic for load to a from Ram is fetch fetch and then address out sorry。

 address in instruction out and Ram out a in right。

 point being each instruction actually takes several steps。 So what do we do， Well。

 like each instruction。 Yeah， like a lot of them do。 Although like， for example， load direct。嗯。

Only actually takes three， the two fetch and then instruction register to A。

 because this is the data。 We don't need that step of getting anything from Ram。

 which is kind of interesting。 So the various instructions do take a varying number of steps。

So we can address this by one， including a counter that will only ever count to four。

 really to three，0，1，2，3。And each instruction will be okay， this instruction and then the four steps。

 this instruction， the four steps of that instruction。

 And we're going to get that information from the lookup table。 So 1，2，3，4。

 that's the four bits of the instructions operator。And these two are， well， which step of it。

 So even though this is a6 input lookup table， we can kind of think of it as like。And like really。

 it's just six bits are coming in， but really those bits are kind of grouped in different ways。

 This is the operator， and this is like which step of the operator。 So these one specify an operator。

 these ones specify a specific step。So we can kind of do all of this with。

 with much more fancy like logic and hardware。 All we could do is a lookup table。

 And we had this same kind of idea where the idea is like the input bits have different like meaning。

 And we can kind of think of how the table's broken down in a special way。

 but it's all like abstract。 It's all mental like math that we're doing here to say like， okay。

 how the tables broken down At the end of the day， It's a lookup table is a lookup table is a lookup table。

 It's just input output。 It's a map。 That's it。 But we are like logically breaking it down is like。

 okay， well， this specifies a。😊，This specifies an instruction。

And then like if we're doing instruction 0，0，0，1， then we're doing this step， this step， this step。

 this step， right， like that's how we're thinking about it。Also。

I said last time the order of these operators， the fact that load a from Ram and load a direct are 1 and 2 is not really that meaningful。

 I grouped them logically， the only two I really had in mind。 Like， I wanted the loads together。

 the saves together， the arithmetic operators together。

 But why didn't I do arithmetic before the loads。 It didn't really matter。

The only one that that like I really cared about。 and I didn't even really care because it doesn't really matter。

 but to me， I wanted no op to be 0。Becauseuse it means like nothing in the same way。

 like 0 means nothing。 So， you know，0，0， No nothing， No， no up， whatever。 That's the idea。

And then also， I guess， similarly， halt is 1111。F， does it really matter。 No， It know。

 it's kind of made sense to me to make it that， but it didn't really matter in the end。

So this is the general idea， and I think I said there's 17 outputs。 Yeah。

 each one corresponds to a specific like control signal for the different modules on the computer。

The order of them do not really matter， all that matters is that this one in this bid position goes to the instruction register in。

 why because I put it there， but it doesn't really matter。😡，So we generated a lookup table。

 we did this with a series of constants， each constant corresponds to like which bit in this whole bit string would need to be on for that control signal and I put a big emphasis on this last time。

 the fact that this is the number，This one is the number 1，0， okay，1，2，4。

 The fact that piece program counter out is4 does not really matter。

 All that like what really matters is the bit position。 Which bit do I want on。

The integer value that this binary number represents， I really don't care。

 I care in the sense that it's directly affected by what the bit pattern is。😡，But really。

 the bit pattern is what I care about。And if I want like one instruction because I have 17 Bs。

 if I want one instruction for like program counter out and address register in。

I would just or these bit patterns together， and it would have the two in this case。

 the two bits that correspond based on whatever their bit patterns are。

 but of course I use constants here precisely so I don't need to remember which bit it is。😡。

I want program counter out to be- I want the bit pattern， so of 00，00，1。

 00 or whatever one it needs to be。😡，And the address register。

 whatever bit pattern that is you arm together， there will be 17 bits and only two of them will be on。

 the rest will be zeros。Okay， okay， okay， okay。 And you know。

 I also made a point that this will give you a number。

 You or the program counter out or address register will give you a number。 Again。

 I don't care about what that number really is。Python does because that's how it's like， it's saved。

 I guess in Python。 But really end end， it's the bit patterns that matter。

So 16 instructions start with the same two。 Yeah， and notice that these these two groups here。

 it's the fetch cycle。And we also did talk a little bit about the peculiarity how like。

Each like if I'm。Starting。Like I always start with No op fetch。

 even though I might not actually be trying to do No opP as the first instruction。😡。

The fetch is actually the previous instructions。 No op that it runs。 It's all the same。

 so it doesn't matter， but it's an interesting peculiarity there。And then in the end。

 we save this to a file。And we would get something that looks like this。 And here。

 I've got a fancy G I F。

![](img/2241bbe416d6fa88584ad98e3e9e96ff_3.png)

Zoom out。And we can see I'm doing load a 0 step。 That's the bit pattern。 That's the bit pattern。

 That's the bit pattern。 That's the bit pattern。 So this will be fetch step 1。Fetch step two。

 instruction register to address register， Ram to A。That's what we're seeing， right。

 so the instruction is in here， it's saved in。And this little counter here。

Is what's keeping track of what the microcode is， It's the microcode counter。Ne， right？

So now it becomes a matter of。Adding this to the ESAP design。😡，And all we have to do is look。

 we already added the instruction register。 So all we have to do is add the counter。

 this lookup table。And then connect every single one of these signals。Two。

 the corresponding control signals。then we're all set， everything's hooked up。



![](img/2241bbe416d6fa88584ad98e3e9e96ff_5.png)

So this is what it would look like。I can go here and there it is。There we go。We have。Oh， end。

 end the lookup table if we open it up。I would have had said， like， file load。

The hex file we generated from the Python script。And if you're like， what Python script？This one。

 the one it's a very simple script， it's just the ones where we define the instructions。

And you might say that can't be all the instructions it is。Because there's one， two， three， four。

 that's no up。This is the hex pattern for the four microcode steps of。Load。A from Ram。

 you'll notice that each like these are always going to be the same。

 It's because these two columns are the fetch。 So we have 4，4，4，4，4，4，4，4，4，4，4，4，4，4，4，4。

 So that should be 64 total things。Right， 16 times 4 or 4 times 16。Guo。So there we go。

So now all we need to do is， okay， we put an instruction in here。

 and then the microcode counter will be synchronized with the clock。

 and the instruction will get executed because the control signals are hooked up。Hopefully。Probably。

 right， That's what we hope， at least。And how do we get the instruction into， who。

How do we get the instruction and the instruction register？All right。

 we have fetch each no matter what fetch is going to happen。😡，The program counter starts to0， OK。

 hold on。😡，When I turn this on， what's going to happen？What do we have in RAM？呃嗯。Perfect。

 we have nothing in RA。now if I start clicking。I'm going to hit the clock pulse。 What should happen。

 Well， a bunch of no ops are going to happen。Here's why。Fettch starts。 Why does fetch start。

 Because no matter what whatever is in the instruction register。

 it's gonna be a no op because whenever we turn it on， it's no op。

 But even if this was physically designed， I turn it on and a random instruction is in here。

 which it would be in practice。The first two steps that the microcode counter will have will always do fetch。

So we're going to fetch， let's fetch program counterout， that should start it to zero。😡。

Put it into there。 zero is there， Ramm out， whatever is an address，0 goes into the instruction。

Then steps 2 and 3。Ftch。😡，Steps 2 and 3， whatever that means。

 it's a no op So nothing's going to happen。 In fact， you'll see， look。Look。It's kind of hard to see。

 but already I hit run this line and this line are on。 You can see why。 Well。

 they better be program counterout， which。It is， we follow this up。Program counter out。

 and I' just register in。Are enabled， but whatever。So if I start hitting run。

A whole bunch of nothing's going to happen。By the way， oh， oh， and I didn't show you this yet。

 Remember how I said we have that halt instruction， and we need a way to control whether or not。

The clock can actually have an effect on the， the system that's trivially achieved with a knot。

 I guess a knot and an and， right。If halt is on。I want this to be off。

 and then zero and whatever clock is is zero。 So the clock effectively is nothing。 If halt is off。

That is on and on and whatever clock is is whatever clock is。

 these are those basic Boolean principles。So either way， okay， I'm going to start spamming this。

We'll see the control signals change。 It's just gonna be fetched， nothing， nothing， fetch， nothing。

 nothing， fetch， nothing， nothing， because we've got a bunch of。Nothing in there。But。

It is executing the program。 It's just the program is nothing。Now， by the way， I can go here。

 right click。 I can start a real time clock and hit run。

 And what's nice about this is I don't need to press it anymore。And you can specify the frequency。

 I have1 Htz for those of you that don't remember， one Htz is once per second。

Or Htz is it per second。It's an interesting unit。If youre like that's too slow， Sure， we could do。10。

 and then。There we go， cool。Pretty neat， though。Alright， so， okay， including the control logic。

 There we go。 This， I discussed the halt signal。

![](img/2241bbe416d6fa88584ad98e3e9e96ff_7.png)

But if we now look at the whole system， like we've got everything。We've got the clock。

 we've got the RA and address， instruction register， control logic， control signals， the output。

 the two registers and the ALU and the program counter。So we've got like everything。

Any questions about what we're seeing here？Oops， okayki doki。

So now we can actually start programming this thing。Now we were running programs on this before。

 but it was a very manual process。 we had to go and manipulate all of those control signals ourselves。

 clock pulse， right， So now the system should be able to manipulate its own。So what do we want to do。

 Okay， so to start simple as a demonstration of how we actually program this thing。 Well。

 first and foremost， so look。The system has a way to manipulate its own control logic。

 We've given the system an ability。To control itself。

Which is always a very important thing with anything interesting。And with this。

 the program can be executed like the system can。Execute its program entirely on its own。

 We just have to give it the program， and then it can actually execute and run the program on its own now。

 so we can write instructions into Ram and hit run。😊。

And the system should be able to do all of the instructions that we told it how to do。

Now it can only ever do the instructions that we gave it。😡，What I mean is。

There were constraints within the system about what we could do。

And's like I don't have hardware to multiply， for example。😡，Now we could do that programmatically。

 like in software。But。The system does have constraints and remember when we talked about things like output register。

 how did that work， Well we output from the data from a specific RA address。

 Why not always from the A register entirely up to us so we can write instructions that we've defined。

 But the point is our system has constraints and can have certain instructions programmed are certain instructions defined for the system。

And then we made decisions on what those instructions were， and we have 16。

 really we only have 13 because we left three no ops。Now we can write those instructions。😡。

Let's take a pause and review。 We started。What nine weeks ago with what is a transistor？Actually。

 I don't even think we did that。 I think we talked about true and false， right。

 Then we talked about transistors， Then we configured them， and we made logic gates。 And from those。

 we made things like mal our latches and multiplexs and decoders and de multixs and programmable logic arrays。

 adders。Ram。Counters。Output registers， we learn how lookup tables can be a nice way to cheese the hardware。

 which is really nice。😡，You put all this stuff together。

 we have a system that should be programmable， but everything。

 every design decision that was made was made， nothing about what we did other than like a transistor is a thing。

😡，Obviously， I showed you。 here's how to make an end gate。

 but you could have made it slightly differently。 Here's how to make a decoder。

 You could have made it slightly differently。 I'm just showing you designs that we've done。

 But once we get like abstract enough， we really do have design decisions that we could make。

Why not use a a driver buffer instead of a multiplexer。 whatever， it's a design decision。

Like in any program you write， the more like， like， think back to 1，61。

 When I say write a program to。Do a linear search， right。

 chances are everyone's linear search is going to look effectively exactly the same and it should。

 right？But by the time we're done 1，62。 And I say， do the Huffman codes。

 everyone's solution is probably going to look quite different because as things get more complex。

 you have a lot more flexibility and tools at your disposalpo disposal to solve those problems。

 It's the same thing here。 But with hardware。 So we made a lot of design decisions。

 And we also made a lot of decisions about。😊，What the hardware can do？

What instructions can exist and what instructions do exist and how they work。

 We made these decisions。We could change these things if we wanted， but we made these decisions。

 And now we are at the moment， we can actually write instructions to have the system run itself。

So let's do a very simple program， something like output the result of 31 plus 32。

And I'll put the result of 31-32。 Why these two values， it doesn't really matter。 I just picked them。

 Okay， They're easy to identify。 I don't know。 I like it。

So in a language like Python or in other similarly high level programming languages。

 you would write something as simple as this。 print 31 plus 32， print 31 minus-32。 Easy Pasy， right？

 Well， we don't have Python。In order to write a language like Python。😡，And have it run on hardware。

 there's a lot of steps in between。😡，When I say hardware too， I mean like the ESAP system hardware。😡。

But really， what do I mean is like the transistors， right， There's。

 But I say there's a lot of steps between Python and the hardware。 Yeah， Python and the CPU。

 But there's already like。How many of you before the semester thought？Like。

What are the transistors configured like in my CPU？You probably never really thought of that。

 You probably still don't think that because who gives a shit， right， Like， it doesn't matter。

 That's not how I interact with I interact with my CPU。Not even like at the machine code level。

 which we are going to be doing right here。 we interact with it like through Goies。 or， you know。

 we're computer science people。 we write programs， but that's how you interact with your hardware。

There's a lot in between。We're going to be writing machine code。

 We're going to be writing the zeros and ones。For the instructions and the data that we want to execute。

 now， we're also going do it in hex because it's slightly easier， but it's still machine code。

 It's  zeros and ones effectively， low voltages and high voltages。

 If I want to say load from a load into a from Ram the value at address 15。

 I would need to tell the computer instruction 1，0，0，0，1，1，1，1，1。That's how I do that。

But that's not how you write it in Python， you don't say that crap， you say， just do that。😡，Now。

 I also just said load into a the value at address 15。

 presumably the value to address 15 is something like 31。Are we done yet， no。

 there's a lot more steps involved。And this is a simple program。

 and it's deliberately picked because it's a simple program。 Look how simple it is， right Obviously。

 the underlying steps that the processor has to run to do this must be small。

 And although that's true， you'll see there's several steps involved。So。Our system is obviously。

 we can't interface with it like this， but we can still solve this problem。 We can write。

 we can make a program that can do this。 Our system can compute this easy， peas。

There's going to be more steps， though， So the process of coming up with a program for our system is exactly the same as you do in other languages。

 it's just at well the level of abstraction， what tools you have available with for you in that language。

😡，We break the problem down into solvable steps that we can do when at a time。

The solvable steps and flexibility we have in Python is quite high。😡，With us。

 we have 13 instructions，16，13， whatever。So for this arithmetic problem。

 here's like a pseudocode breakdown。Of a solution to the problem， load 31 into register A。

 load 32 to register B， perform Ed， say the result to Ram， output the result。Load 31 into A 32 and B。

 although this really is not necessary as 32 is already already in there， but whatever。

 let's put it there for to make it explicit， right。

 It's always nice to have your code be as clear and intentional as possible。😊，Perform subtraction。

 save the result， output the result， halt。That's how we do it。right。

 so these two steps down to something like that。Now。So 31 and 32 have to come from somewhere， though。

 right？And we are saving things to Ram。 So we， you know， we need Ram for that。And to be clear。

 I want to make sure my point is clear when I load 31 into A and 32 into B。Yeah。A。B。31。32， right？

Online 3， I say perform edition。 Well， what does that do， Well， that should give me 63， right。

But where does it go， well， based on how we made addition？And remember。

 we didn't need to make it like this。 We could make。 We could make additions， save the result to Ram。

 whatever， but we didn't。 We say overwrite the value in A。So that becomes 63。We save the result。

 Okay， Now， if I want to do 31 minus-32， I got a problem because 63 is in a。

 So I have to put 31 back in here。And although here on line 7， I'm saying load 32 in Reg B。

 it's already there。😡，So that step's kind of useless， but I'm including it because again。

 I want to make it as intentional as possible。So now it's a matter of converting these instructions into the machine code。

Now， loading data into the registers。 So we've got two options for how to load data into registers。

 We've got load A from Ram， load B from Ram and load A and B directly。

But because the values 31 and 32 require more than four bits to represent。They must come from RAM。😡。

The load a direct， we can load values in there， but the values can only be between 0 and 15。

Unfortunately， well， for better or worse。I want to load 31 and 32， and I can't do it。😡。

So I'm going to store those values in RA and load the data in。嗯。Therefore。

 the operator would be something like。Load A。0，0，01， and low B。0，01，1。

 these are the load A and B from RA。Now here I'm showing it what it would be in binary and what it would be in hex because again。

a little easier to write that， I guess。No。The whole benefit of load， the load directs is。

Whenever you're loading data from RA， the instruction takes up one RA address and the data takes up one Ram address。

 So that instruction kind of like implicitly requires two memory addresses。We only have 16。

So weve got to be careful。Load a direct eliminates that problem in that。

One Ram address for the instruction。 And that's it。 We don't need that secondary。

Memory address just store the data。 But again， it's constrained。 So， you know， there's pros and cons。

 So this at the end of the day。This instruction actually does take two memory addresses because 31 and 32 must be stored somewhere。

 Is that clear。Cool。So where to store 31 and 32。 Now， realistically。

 it does not matter where the numbers are stored in Ram as long as the addresses are available。

There are some interesting designs that I'll finish this point， then I'll come back to it。

 So in a v Neyman architecture based system， which this is。

Where we have shared data and instruction RAM， RA and data。

 our instructions and data are stored in the same chunk of RA。嗯。

Even though they share the same like Ram chip， it's still very common for people to like。

 still like logically and technically physically separate the data and instructions。For example。

 if I start writing， look， my program starts at addressure 0，1，2， E F， right？

So I've got some instruction， some instruction， some instruction， some instruction。

 maybe I have a halt here。A short little program。But I have data。

 I could store the data right after the instructions。Can you not see there we go。

I could store the data right after my block of instructions。 entirely fine。

 There's nothing wrong with that， but it's common。 I definitely do it。

 It's common to store data like。Like at the bottom， for example， to keep it separated。So。We have RA。

Yeah， instructions and data are。Separated。Or sorry， instructions and data share the same RA but。

We still like to separate them。 It's nice to keep things separate。

 it helps eliminate potential problems， which we will see shortly。Yeah。So， anyways。So in our example。

 we're going to use E to store 31 and F to store 32 Y， because like I just said， you know。

 it's at the end of Ram makes sense。 So the instructions。

For our program would be something like this， and I'm going to write the program in a hex file。😡。

So if you remember， we need this funny little line at the top of every hackx file， fine whatever。

 it is what it is。And then what's the first instruction， Well， it's going to be a hex number 1 E。

One is load into A right from RA。What's RA address E Now what's not shown here is at the bottom of this hex file would be the number 31。

😡，And 32。By the way， could this is a hex file， I could have wrote like 0 B0，0，0，1，1，110。

RightI could have written the bit pattern here。 Maybe I should have， I don't know， but I don't know。

 I like the hex here。 It's a little nicer， I think。

What's also kind of nice is because we have like four bits for the instruction and four bits for the data。

And we have eight bits。 so like in a text， so we'd have two hex digits for the eight bits。

 and it's kind of nice instruction data， instruction data。Or I guess operator operaand。

 operator operaran to be far more precise。😡，So these are the two instructions。 The data is missing。

 but they would be down here， let's say。So， okay， what did I say here， No。

 because the perbs are in hex format， we need that。 And also， I could have put them in binary。 Yeah。

 like I just said， cool。Here， the hex numbers are used for brevity and simplicity， right？

I don't know， maybe you like maybe you like this better if you do， by all means have added it。

I don't know。 I， I just like that little better。 Raise your hand if you prefer the hex。

Raise your hand if you prefer the binary。Well， two eats their own。Neither of you are right。

 and neither of you are wrong。 It's the same thing， right， It's just an encoding。

 And then you need to decode。So now what do we need to do？We've got the value of a， 31 into A。

 32 into B。Now I want to do add， how does add work， well it takes the value stored in A。

 the value stored in B and puts it back into A。Why， because that's what we told it to do。

 that's how we designed the system， at least that's how the control logic was set up。

So we want to add A and B together。ADAB， right？嗯。The reason it's A B and not BA。😡。

I actually spent a lot of time。 I spent far too long， by the way。

 thinking about what these little four letter tags are， they're just tags， right， they're。

 it's just like a simple little way to mean that， right？When I say 0，1，1，1， or 7， that means add。

 right， But again， I'm using four little characters here to represent it。LDAR is loaded to A from RA。

 LDD loaded into a direct， for example。ADAB。So originally I had。I have like add B。😡，I think。

 and the reason I had add B is like， la， I always know what always goes was into A because A is like this idea of an accumulator。

 Did I talk about accumulators yet。Accumulators are like a special name given to certain types of registers and different architectures。

 by the way， again， I cannot stress this enough。 This is a design。 The EepP system is a design。

 You can make it work however you want。 This is not like oh computers work the same way。

 Every decision we made to design our system we could have made a different decision have it worked slightly differently。

 It's entirely up to us。 I'm showing you a design to show you how we go from zeros and ones transistors to get to programming this system。

😊，Certain instructions will have something like an idea。

 certain systems will have a register with that is called like an accumulator and really what that means is it's a register where like parts of or the result of some operation just automatically gets stored so A in this case is like an accumulator。

😡，A And B starts back into A Y， because it is， it's an accumulator， right。

 So because a was this like accumulator， I said add B， right， and where would it go into a。

 Because that it goes in the accumulator。 That's where it would always go。

 Subtract would be like sub B， S U B， B。Why， so it would take the value from B。

 take it away from A Y， because it's the accumulator。 And I， the idea also was like。

 I could have had like a C register。 And I could say， like add C。 And that would， you know。

 mess with a。But then I was like， I don't know。 Maybe I'll change it。 So I' change it to A， D B， A。

 So it was like like add B to A， right， because A is the accumulator。And then I finally landed on AB。

Which for addition， might not make much of a difference for you。

 but it kind of might make a difference from you for subtraction because if I say like S U A B。

 you might say， like， well am I subtracting A from B or B from A， how does it work， So I don't know。

 I kind of did it with like the order。 I would say like a minus B。

 But also because it is an accumulator。 I kind of have the idea of like a plus equals B。

 So like that's kind of like the idea of what I'm doing。

 Just to give you the method to the madness At the end of the day， it didn't matter。

 It's just a label。 It's just like a little tag there。 That's all。

But just to give you a sense of why did I do it that way， It was arbitrary ish。All right， so add A B。

 that's the instructions operator pattern。It takes no operaand， its value is ignored。

 so really technically。I could put any four bit value after that instruction。

 and it would be entirely ignored by the system。The value would go into the instruction register。

And then it never goes anywhere。 It just sits there until it gets overwritten， right。

 So the instruction could be like。7even，0，7，1， 7，2， 7，3， 7，4， 7，5。

 whatever that second hex digit is is entirely ignored it has no impact on the system whatsoever。

But in the spirit of making our code as clean and intentional as possible。If there's nothing。

 make it， make it a 0， right， I think we can all agree that that's probably a good decision， right。

Functionally， the difference between saying like。S，1。7， a and 7，0。're。

 they're functionally the exact same thing。 They mean nothing different， but。I don't know。

 it's more clear if it's a zero。 is that also clear to you？So that puts the result into a。

 then what do I want to do， I want to save a， why do I want to save a well。

 if you remember the output instruction took an operaand。

 which was the memory address of the value to output。😡，Remember。

 we spent a lot of time talking about this。 How should output work， Should output。

Always output the value in the A register。We could have done that。

 but we didn't make that instruction， right， We made output take a memory address。

 and then it goes in like fetches the it goes and retrieves the data from that memory address and puts in the output register。

 I could have said just like outputs always whatever is an A。I could have。

Thereby entirely eliminating the requirement to save A。I could have saved an instruction。

I could have saved a memory address if we changed。What our instructions are。Good。

 but is that a good decision or a bad decision overall in the generalizability of our system。

 I don't know。Maybe， I don't know。So okay， say a。So the operator hex digigit is 5。 Y。

 because that's what we made it。Cause it was halt，0， A， load， A， load A， load B， load B， save A。

 save B。 So yeah，0，1，2，3，4，5 was save A 6 would be save B。嗯 응。Any Ram address。 Okay， it， the opera。

 we need an opera。 Where are we saving it。 Well， a Ram address， Which Ram address should we use。

 Well， really anywhere we could use。 Ily， it's not Ram that's important， right， We don't want to say。

 go to memory address like。For and overwrite it with this value because I don't know。

 there's probably an instruction in memory address 4， right。

 we don't want to overwrite an instruction with something。

We know we're gonna need to retrieve a from Ram。 So we don't want to override the value where the 31 partdon me。

 We know we need to get 31 back from Ram。So we don't want to store it an E because we don't want to overwrite that data。

 So we have to be aware where are we saving it， Where are we going save it。

 Let's put it in memory address C。Okay，Now you might say why not D， Well。

 that's what I'm going to put the result of subtraction。Right， so again。What do we have。

 we have like load。Lo。Add。Save。Right？That's what we're doing。I also down here I have 31， 32， right。

 that's where the data is right so far so good， Ki load A O X E。Load B， O， X， And that's R， R， right。

 O， X， F。save。 And I said O， X， C， A， right， Yeah， yeah。You're following right。

 where do I want to put C？Should I put it right here over the next instruction？

Because think about it， right， We want to like， save a immediately after。

 I'm going want to output something。 So like output。What we just saved， right？Right。Is that clear。

 I save it， and I want to output the result of calculating the sum。 So I should get 63， right。

Imagine I said， okay， save a into memory address， 0，1，2，3，4。😡，And we overwrote this whole thing。

 This is a big pattern， right， Sa in Rim。 Imagine I said， oh yeah， I put it in four。

And I put the result of 63。 whatever the bit pattern of 63 is right here。Would that be a good thing？

Probably not。 We overwr an instruction with data。Our polar system is going to fetch the number 63 and try to decode it as an instruction。

Oh， what is， what is that even， What is 63 in binary。呃。So 63， so that would be okay。Yeah。

 it's one less than 64。 So it would be。How many？ What is， okay，1，2，4，8，16，32。That should be it。

 right？And what does that mean？Oh my gosh。That's actually amazing。What does that instruction mean？

Come on， you haven't memorized all the binary patterns yet。All the machine code patterns。

What does that mean？Pardon。3 F， which is actually load B from memory address。

 That's actually just conveniently and magically the instruct this。

 it would actually be the same pattern as that instruction， which is kind of crazy。

 What What a funny little world that is。😊，How about that。 Now， it would still mess up， right。

 I didn't want to loads the value 32 into memory address B again。 I wanted to output this。

 So we would still overwrite this。 So it would still be a bad thing to do。 It's just。

 it's amusing that that happened to be the same bit pattern。Of that， right， what are the odds， right。

I guess about one and 2，56， I don't know。So， that's kind of amusing。But I guess the point is。

Instruction data。They're bit patterns。 What do they mean？

Depends on what they're encoding and how we decode it。 At the end of the day。

 it's just zeros and ones。That was data。This is an instruction， but they have the same bit pattern。😡。

That's interesting。All right， back to this stuff。So next， we want to output。 We have two outputs。

 We have out U and out S。 Remember， out U is as soon the data is unsigned and out S is the data is signed。

 Now， in this particular case， it wouldn't matter。Because 63 is small enough。

It's not big enough such that the two's complement number would be different， right。

 So the bit pattern for 63 is the same， whether it's two complement or not。

 whether it's signed or unsigned。 So at the end of the day。

 I could have picked either of these things。I know it's an unsigned number。 So I'll go with this。

 right， because whatever， again， intentionality。 What does it mean。So we'll use out U。

 So that would be the hex value D。 And what do we want to output C， right， Y C。

 because that's where I said， we'll actually hear。Okay， we have like， okay，0，1，2，3，4。5，6， Okay， F， E。

DC。Right， I put the value of 63。Here。I skipped D。I'm going to put， the difference stored there。

So I want to output C63。So now the machine code would look something like the， yeah。

 the machine code would look something like this so far。 This， again。

 is ignoring the data that I would have to add， but。No value。 I would not write 63 online。

Whatever that corresponds for C， right， because that was calculated at runtime。This is the program。😡。

At like before runtime， it's static。Ram will change once the system is running。

 So only the 31 and 32 would be down here。 I don't write 63。 The system should write it on its own。

So we have a from E， B from F， add， save output。😡，Now how do we do subtraction well， okay？

We have to put 31 back into a， so we opt to do load A again。32 back going to be it's already there。

 so I don't really care， but let's do it anyways。But now we don't want to do addition。

 We want to do subtraction。 So do subtraction A B。SU A B， no operaand。 But again。

 we'll use the zero because it's just cleaner that way。Save the result。

 this time I'm going to save to memory address D。So， this should be。31 minus-32。

 that should be negative1 or 255。Right， because to compliment。 is it signed， unsigned， whatever。

 The bit pattern would be 1，1，1，1，1，1，1，1， right， right， right， right， If you're unclear about this。

Go review to's compliment。I know that it should be negative one。 So in my mind。

 I'm thinking negative one。By the end of the day， the bit pattern is the same。

It's my job as the programmer， though， to know what my data is。 The system doesn't really know。

So when I want to output this value negative 1， I better specify that I'm outputting a signed number。

😡，Otherwise。It's going to assume or it will not assume。 Otherwise， if I say it's unsigned，' 255。

Cause the bit pattern is the same， but it's my job as the programmer。To keep track of that。

And then once we output that， we halt。So here's the full program。😡，Load from E， load B from F， add。

 save output， load， load， subtract， save output， halt。F 0， again， it doesn't take an opera brand。

 Any instruction that doesn't take an opera brand。 Just give it a 0。 It's nice to that way。

 Then I've got a couple of zeros here to pad it out，1，2，3。And then 1 f， that's 31，2，0。

 that's 32 and hex。I can't stress this enough。 This is C。 This is D， right？

 Why didn't I put 30 or 63 and negative 1 in here， Because I， that's what I'm calculating。

 That will get saved to Ram at runtime。I'm to that's the point of the program。😡，Alright。

 since each line corresponds， one address， each line should be filled。

 So we actually have a bit of a peculiarity here。 Now， it's， you know， digital。

 if you load this up with blank lines， I'm pretty sure it assumes there's zeros。

But I want them to be zeros， I'm going to add the zeros， okay？嗯。And interestingly enough。

 zeros are no up。Right， so 0，0，0，0 is nothing， right， So that's kind of like what I mean。

 why 0 was noop。 It just kind of makes sense， right， Just leave it alone。 Now， you might be like。

 well， who really cares。 We have a halt， These lines could never get hey， yeah， you're， you're right。

 But you know， nothing。 It's， it's 0， No op。 It's nothing there。Therefore。

 the contents of these ram addresseses don't really matter， point being。

 I could make these whatever the hell I want。😡，It doesn't matter， though， because halt gets hit。

 The program stops these。We'll never get touched。Who wants to see this run on the system？

Put your hands up， come on this is what it's all been about。 This is what we've been working towards。

 So now whenever we're loading data into RA， we have to load it in a funny way。

 You can't annoyingly you can't like right click and be like load。

 you have to say edit circuit specific settings， advanced preload program memory Ed startup and then you select the file。

😡，Desktop， yeah， site。Topics， control logic， a subtract output， great。 Okay， okay， Okay。

 so let's turn the realtime clock off so we can， you know， see， see what happens When I hit run。

 if I right click on this， I should。 Yes， perfect。That's's that's our program Okay。

 that hex file I loaded in was the one I just showed you， right， load， load， add， save output， load。

 load， subtract， save output， halt， nothing， 31，32， right？😡，We agree。So if I start。

Running like what's gonna happen。 I'm spamming through this because we're running out of time。

 But oh，63。 And look， look。it's there now。哦。F F is there。 That's negative 1。 And you're like。

 why are is 63 still there because we haven't run the instruction this one yet。Negative one。And halt。

Ck does nothing now。Right。Now， for the sake of one more little bit of fun， let's put it out of one。

Run。You'll see that。It actually takes a few seconds here， right， Like， look。

 it's running these instructions。 Each clock cycle， you know， we're getting one a second。

 So this could take several seconds。 Each instruction takes four seconds effectively。

 And how many instructions that I have like about a dozen or something， right。😊，Well， finally。

 we get 63。I'm impatient， though，'s。25。Guo。Now， I might be in trouble if it ran too fast。

 I would never see the 63， but whatever。I hope。I hope this keeps you up at night about thinking about how amazing this is。

 right， we just， we built this from transistors and now we wrote a program for it。 That's wild。



![](img/2241bbe416d6fa88584ad98e3e9e96ff_9.png)

All right， I'll see you all later。