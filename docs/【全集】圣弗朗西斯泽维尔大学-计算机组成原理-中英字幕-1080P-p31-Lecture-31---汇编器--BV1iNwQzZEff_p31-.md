# 【全集】圣弗朗西斯泽维尔大学-计算机组成原理-中英字幕-1080P-p31-Lecture-31---汇编器--BV1iNwQzZEff_p31-

Okay， so。Last time we were doing the programming with conditional jumps。 This is what we were doing。

 This was， check if it's like less than 10， right， if the value is less than 10 output of1 or a 0。

 I can't remember what I said， but let's see what the code says。 We start with。

 let's make sure the audio working， yeah。😊，1 f load the value from F。Okay， what value is an F。Five。

 I put a five here。😡，If I wanted to test a different value， I would go and change whatever this is。

 I can make this whatever I want。 This is like a variable value。 I just put in a5 for an example。

 If you remember in the previous example， this was like question marks， right。

 I just can't do that for an actual concrete example。Can you see that enough enough？ Is that better。

 Okay， there you go。For a， that's loaded to B direct the value A10，8， that' subtract。 Of course。

 there's no operaand。 It's just subtract。 So what's the difference between。This value and 10。

If it's negative， we know that the number is less than 10。So I say that's JMP significant。

 it checks that leading bit。If it's high， in this case， it would mean it's negative。So if it's high。

 we're jumping to six， zero， one， two， three， four， five， six right here。And that says output。

 or send to the output register the contents in E， which is a what。😡，F0 halt。If this didn't trip。

This acts as a no op if that significant bit is not high。😡，We do this， we skip， we don't go anywhere。

 we just carry on， it's a noob。弟弟。Send to the output register of the value and。15， zero。好t。

 that's it。This now checks it。 Now， of course， you're looking at this and youre left going like。

 yeah， okay， but okay， let's make this a little nicer， right。What could this look like， All right。

 well， let's explain each final code， load the value from address 15 to register A。

 load the value 10 to register B， calculate the difference。Jump to address 6。

 if the significant bit sign flag is high， output the contents of register 13， that say address 13。

Not register address， my mistake， output'll the contents of address 13。

 output the contents of address 14 and halt after。If you remember。

We also talked about how some people don't like having two halts。

And that's entirely fine if you're one of those people， there's an easy solution here。

 you just have like a jump always to that halt and then you only have one halt， same difference。

 but whatever。Not like you save any Ram in this particular case。

 but it does eliminate having two halts。그。Yay， look at that。 So now， like we were saying。

 we now have， albeit limited by the fact that there's only 16 B。

Our system is computationally complete。We can loop， we can do branching。We can do， like， everything。

If we had more。All that we could do is more of the same。😡，If we had more than 16 bys of Ram。

 if we had a bigger boss， whatever。I could add additional hardware as well。 maybe new instructions。

 There's like we could add more， but the point is， computationally speaking。

 there's no like core thing that this can't do That something else could。

 You could say we don't have multiplication hardware。 You're right， but we could do it in software。

We don't have division hardware。 You're right， but we could do it in software。

 Like all of these types of things。 It's， it's sufficient to be as computationally powerful as like this thing。

 But again， limitations are really the amount of Ram we have。 We got like the clock speed， too。

 I suppose， right， but that's just clock speed。 really the the big thing is， is the amount of Ram。

 If we had more Ram。😊，I think the next big thing， like if we had more time this semester and I had more RamM。

 I think the next topic would be the call stack。Right，You all know。

 you should all know what the stack is， right， I'm not talking about like the abstract data type stack。

 I'm talking about the stack that your system has， which you would have learned about in 162。

 And maybe I even briefly talk about in 161。But in 1，62， you would have learned about the stack。

 If you've ever run a debugger， raise your hand。 if you've ever run the debugger in like Java or Python or something。

 right， And then I'll make the left hand side。 Do I have like。

I don't have one open on the left hand side。 if you're using like intelligentj or some other jet brains thing。

 you'll， you'll always see like when you're using the debugger， can you often see the call stack。

 which is like this function called this function that call this function that called this function。

 This is where we're paused。 Thats the stack。 We could implement such a thing。

 So we could create like functions in our code and in our， in our machine code and everything。

 So we could create a system stack as well。 We're not gonna do that here。 That is a， that is not。

That is not a the fact that we don't have a stack like that with the system as a consequence of only having 16 bytes。

嗯。Is not a limiting factor in the sense of like computationally what it can do。

 It's just that the system stack， we all know that like having things like functions makes writing code easier。

 But you don't need functions， but imagine doing all your stuff without functions。 right。

 That'd be painful。So like a stack is something we could have implemented。

 I think that's where I would have gone next。 But we don't have that right now。

So any questions about what we've done so far， Oh， not that。Okay， we have a complete system。Now。

We started with binary。RightThen we learned about transistors。

And we worked all the way through various components， sequential combinational logic， registers， RAM。

 adders。Program counters， output displays， lookup tables for programmable logic。

 all of this we built， we built， we built， we built， we built。

 we built to make this system that we are programming with machine code。

The whole point of this class is how the hell do these things work？😡。

And where we've learned most of that。But there's still a gap。😡，Because when you write code。😡。

Like how many of you have written machine code before this class？A little bit， what were you doing？

mess around you were messing around。Other than this guy right here。嗯。No one， right？So。

Because when you're writing code， you write code like in Java or Python or some other high level language。

 Now， when you look at a language like Java or Python， that's actually a very。

 very high level language。 Okay， because， you know， traditionally， okay， we've got machine code。😊。

When you write in something like C， for example， have you raise your hand if you've ever written a in C。

 regular old C， Okay， so for those of you that have， C is a traditional， you know， you， you write it。

 It's very similar to like the syntax like Java and Python， very similar syntax。 those are like C。

 like C， like inspired a lot of the most popular syntax we we use。😊，That code is compiled。😡。

Into machine code。Okay， so all of the lines of code， you're write， your four loops， your variables。

 your if statements， all of that gets compiled to machine code。 And in fact。

 if you ever wrote like a simple hello world program in C and you compiled it。

 you can actually look at your machine code。 You can look at it for your processor。

 which is pretty cool。😊，There's also some settings for your compilers and see where you could actually assemble it to something called or compile it to something called assembly。

 which we're about to talk about。Assembly。Let me draw like this is not going to be accurate。

 but it gives you the right idea。 we have machine code。I'll call it M for machine code。 Okay。

 and what we like to do。As we have this thing called assembly。

Which makes writing machine code a lot easier。 Now， easier is a relative word than it's， you know。

 in the eye of the beholder。 But it's really not that sophisticated relative to the machine code。

 It's effectively a bunch of mnemonic tags。 And you already made a cheap one in the last lab。

 where you just like a find and replace， right， to make coding and assembly easier， which we。

 you know， we'll see here really shortly。😊，But then we have something like C， which is compiled。😡。

Okay。So there's a lot of steps to go from something like a for loop to what's the underlying machine code。

 where' going from assembly to machine code is fairly。 they're like adjacent to each other。

 they're the same thing。 There's really not much going on there， but it does help。But of course。

 even though it makes things easier， we prefer languages like C higher level languages because it makes programming even easier。

 Now， on top of that， we have languages like Java， for example。Which when you compile it。

 it doesn't compile it to the machine code， really what it is。

 it has this virtual computer and it compiles it to the bytecode that runs on this virtual computer that runs on this。

 and this can be changed it depending on your it's a whole thing。

So they definitely are a lot more sophisticated now， don't get me wrong。

But the abstract idea of we go from high level language to something that runs on your system is like the compilation process。

But there is this like， in between step that we just skip over。

 But you can set settings on C to compile straight to assembly。

 And you can look at the actual assembly。Which is pretty neat。嗯。Also， compilers are sophisticated。

 they do things like it'll like optimize your code and everything as well， which is really nice。

 but anyways。So。We're going to go here。😡，If we were to take the next level， like look。

 the whole point of this course is how do these things work。

 And I hope you get a sense of how they work now， in fact， you better understand how they work now。😡。

嗯。In order to go from。That from like bits。Transistors。To hear。And to go from like compiler。

 we can have a whole course on compiler construction。 Okay， so that。

 that one last gap is something we ain't gonna to hit right here。 I'm sorry。 Maybe one day。

 I don't know， but it ain't happening。But we can talk about assembly。😡。

To bring it one more layer of abstraction up from how we interact with our hardware。

 instead of doing the hex codes， the binary effectively， the machine code。

 we can program an assembly another layer of abstraction higher。 They're very， very similar。

 but it is another layer of abstraction。 So we're abstracting as close as we can to how we are used to interacting with our computers when we write code。

 Okay， okay， so。😊，With the ability to make decisions the Eap system is complete。 However。

 it's not particularly easy as it's programmed with machine code。 It's not that bad。

 We have 16 instructions， We can remember it all。 But at the end of the day。

 there's some like extra like brain power required to be like， I want to load。 Okay。

 do I want one or two。 if that's， you know， like， you got to think about it。

 And we all know that like。Whenever you're writing code to solve problems。

 solving problems with code in and of itself is already a tricky task， right。

 Wing programs is already challenging enough。 So let's make the programming experience as easy as like。

 let's eliminate all the pain and suffering about programming。

To make the programming experience go that much better， would you agree that's a good idea， right。

 Programming is hard enough as it is thinking about these things。

But let's make the whole experience of programming better。And if you're like， I don't know。

 I don't buy a， single program in For Tram。RightBecause the whole point is we've made programming languages better and better and better and better。

 I have the beholder again， but easier to work with to make writing programs easier。

 because it' just it's better that way。 We like it that way。

This is a big goal of like programming languages。 How can we make。The experience better。

Machine code is also like， it's prone to errors and requires memorizing bit patterns or hex codes fine。

 right， And like an error is harder to see if， if it's because you misrememered that like a3 and a4 Oh。

 a three was actually load A direct and4 was load B from right。

 Like its there's so much more complexity。 If you're memorizing machine code。 So。😊。

We want to improve the way programming is done。 So instead of writing bit patterns or hex numbers。

 we're going to use mnemonics。Instead， little tags， in fact。

 we're going to use the little tags that we've been using to refer to these instructions already。

And we're also going do some other quality of life features in our assembly system。

 things like separating op code mnemonics from their operas。

 Also how we interact with like literal values could be a little nicer。

 how we deal with negative numbers can be a little nicer。 So we're going do a couple little things。

 There are a couple of features of your typical assembly language we're not going to include here just because it's a little overkill for our needs because we only have 16 bytes。

 but were you know， we're gonna to include a number of the big features that a typical assembly language has。

So an assembler is like a program that assembles。 It doesn't compile。

 It assembles your assembly language to machine code。

Assembly language is very low level programming language。 It's basically machine code plus plus。

 okay， it's often referred to just as assembly。 assembly is strongly tied to the specific system design in the underlying hardware and its respective machine language。

 For example， the instruction set for the A RM processor。

 right Anyone here have like a raspberry pie or anything。 Yeah， well， this is what。



![](img/16840d5bb1038066231d149098e8178c_1.png)

Well， that， like changed startss using an arm processor， right。

 And you can go learn all about the assembly language for the arm processor。

 So you don't are they now， yeah。Wild，'s why yeah。The， it's a cool instruction set。

 So if you wanted to start programming。😊，For a different processor you would one。

 you don't really need it's good to have like a general idea of like what the hard the underlying hardware is。

 And you can find like a high level schematic。 itll be like program counter this。

 this like kind of like that design that we always saw， right。

 Where like program counter A you and whatnot， But you would look at your instructions set。

 which option， like what instructions you have available。

 what registers you you have available and how a couple of those instructions work。

 And then you're good to go。 You can program in like in a different instruction set and you can use an assembly language like the ARM one。

 Now， there's a couple of different like settings for it。😊，If you wanted， you could do X 86 as well。

 right， now you can't unless you have like an emulator， but if you wanted to do arm， you can't。

 but he could right so like it depends on what your underlying processor and hardware can run。

This is another pain about like assembly code。 Like， if I write code in Java。

 I want it to work on everyone's computer， not for yours。

 because you have an arm processor or yours because you have an X 86。 That's a nightmare。 Well。

 that's where like all this crap comes into play， right， It kind of manages that stuff for you， but。

😊，Anyway， I was actually at a bit of a predicament because。I was like， well。

 if I run out of content to go through this semester， I， I could go deeper into assembly language。

 we learned everything， but now we're gonna program an assembly。

 But what assembly language should we use， X 86， Well， that one。

 like everyone would have access to except you， I guess。😊，The， but the problem with that is， is like。

 it's a。It's a， that is。That's a big boy right there。 right， Yeah， that's entirely unnecessary。

's it's good。 Don't get me wrong。 But there's a lot of like funny things about it。

 Arm is nice and clean， and it's getting， gaining popularity。 It's really good。😊，But again。

 like you could run it natively， but the other ones， you'd need like emulators to do it。

 which is fine。 But now it's kind of a pain in the ass。

 And people are trying to get emulators running。 And it's a whole thing。

 So I didn't really know what to do。 There's， there's a popular learning one called L C 3。

 little Comp 3， which is actually pretty nice。 It's the one I learned on。 But it's still kicking。😊。

Anyways， and it's really popular so much so that people wrote like C compilers for this like instruction set。

 that's just entirely bullshit designed for teaching。 But， you know， geeks are geeks， right。

 they'll do that type of stuff。 Anyways， here's the arm processor。 Here's some like。



![](img/16840d5bb1038066231d149098e8178c_3.png)

What registers there are， right， Here's an example of like how to add and anyways。

 you can go through it if you really care。Alright， so an assembler is a tool to convert assembly language to machine code。

 So we have like assembly language or assembly。 and then we have an assembler。

An assembler assembles the assembly to machine code。😡，When compared to machine code。

 it really does give a more like human centric way of programming。

But if any of you are sitting there going like when you look at the assembly and the machine code and you're like。

 but it's exactly the same。 Yep， but you'll have to admit it's a little nicer。

So assembly is effectively machine code， but with just a couple of nice features。😡。

It has many benefits over programming in machine code。

 but the two key features are the mnemonics from referencing specific instructions， for example。

 lower in the value 5 in register A instead of the machine code 0，0，1，0，0，1，0，1。

Or like whatever the hex value of that is， you could write like L D A D 5。Lad a direct。5。😡。

Like what's nicer， this or this。😡，Obviously， this is nicer， obviously， right。

 And if you say this is nicer， shut up。 I know it's not。 We all know it's not。

 You're not impressing anybody。 This is annoying。😡，The mnemonic would mean the same thing。

 it literally is like a find and replace。You don't even need to write an asmbler。

 You could go to a Noadd+ plus and press control R。😡。

And use find and replace for the bit patterns in the， in the tags。 and it'll work fine， fine， but。

It's nice。It's easy to remember and like mentally par。 So not only is it like nicer to write。Like。

 you gotta think this is a two way street。 Like when you're writing code and you're like。

 I want to load， okay， I know load， that's5hi。 Okay， so I need to like you， you could do that。

 but it's also not just about writing the code。 It's about reading the code， right。

 When you read the code and you see load for oh， that's load a Direct 5。All right。

 it's a little nicer。Another big key feature that we're not going to include。

Only because we have such little amount of Ram。 It's kind of overca maybe there's an argument to include this。

 I just， I didn't bother What we could do is we have like labels or symbolic representations for memory addresses。

 So instead of saying， like， jump to memory address， like 17， which I know we don't have one。

 but let's say we did。 jump to memory address 17， I could go in my assembly to like the line where that would be。

 And I would say like this is where I want to jump to。And then above， I would say like jump to。

 this is where I want to jump to。 And thetr would go like， well， that's memory address fair。

 and it's okay， just it's still another find and replace effectively。 It'， it's a little nicer。

So yeah memory addresses could be labeled and referenced by their labeled。

 this would make referencing memory addresses for jumps and loading from RAM a little easier， nicer。

 but again， that's overkill it removes the need to remember specific memory addresses and also like it gives like some power to yours to move things around but anyways。

 it also removes the need to constantly update addresses when lines are added or removed。

 raiseise your hand if you're done in the assignment。Like when writing the assignment。

 do you ever write a line and you're like jump to this memory address。

 and then you inserted a line like below or above and then you had to go and update where it was。

 right？Like if I say like jump。To like seven。Right， and then down here is 7。

 But then like I insert two lines here。 This would need to be updated to 9。 But if I forget。

 it's it's a whole to do， that would eliminate the need for that， which is， of course， nice。Okay。

 an assemblyr would take the assembly language and translate it or assemble it to the corresponding machine code。

 It's just like a find and replace。 It replaces the mneics with the op code bit patterns and translates literals to their binary or hex values or whatever。

😊，It would replace all labels with the assembly with the corresponding memory addresses as well。

 So that's like the core thing here。Typically， each statement in assembly has like a one to one mapping。

With a statement of machine code， typically， there could be some funny little things depending on the instructions that are whatnot。

 but for our assembler that we're going to build。It's going to have a one to one mapping。

 And despite its simplicity， it definitely improves programming experience and allows for a small amount of abstraction。

 right， So here's an example of that。😊，🤧う哎呀。This is the program for。

Is it less than or greater than 10， right？Here's like what the assembly could look like。

Load A from Ram， the address F。Load B， direct the value 10， Subtract A B。

 jump 6 if the difference the S out U D halt out。E好， right。 But what's the machine code。

 That's the machine code。Right， one thing you might notice here is like， I've got 0，1，5。 right。

 Why do I have 0。 Well， This is what I want to output if it's not less than 10。

 This is what I want to output if it is less than 10。 And this is the value I care about。

And these are all no ops because' there's nothing there， right。

 that's just like that's unused RA and the machine code， it's all the same。

And it's just kind of funny that the0 and the0 are the same。 But that's just， you know。

 it's about the intentionality。 That's kind of a nice single assembly is you could be like。

 I didn't need to put a 0 here。 I could have put a no op。

 It wouldn't have made a difference in terms of the machine code。😊，Yes， but， you know。

 it's about like intentionality。This is what I want to output。 This is what I want to output。

 you know， depending on the case， this is the value I care about， right。So yeah， basically。

I have this asssembler， this takes my assembly language， it assembles it to the machine code。😡。

Pretty straightforward stuff， right， right， right。 Any questions about this idea。

Would you agree that it at least gives us although the smallest bit？

It does give us just the little bit of the ability to abstract a little bit better。 right。

 We've got one more layer of abstraction。 This is the last one we're really going to hit the semester。

😊，So let's make an asmbler。To make programming a little easier for our system。

 we're going to make an asssembler for this ESAP system。All an asmbler is。

 is a program that will translate the assembly to the machine code。 It's a program。 Okay。

 now it would have been amusing if we could somehow make an asble like make a program for the ESap system to assemble code for the ESAP we're not gonna。

 no， we're not going to do that， right， That's just too much。 That would be cool， though。

 that would be really cool if we could， but we're not going to do that。😊。

So the ESAP assembler will only implement the mnemonics and interpret various literal value encodings。

It will not make use of the labeled memory addresses just because that's just too much。

Thenemonics make writing programs much easier。 It will also make interpreting reading programs easier as well。

 right， Like we just said， load a from Ram 15 is a little nicer than that， right， right。😊。

So what are the mnemonics， the ones we already talked about？😡，No up， load A from RA， load A， direct。

 load B from RA， load B direct， save A， save B， add A and B， subtract A and B， jump always。Jump Z。

 jump S， jump C out， unsigned， out signed and halt。Those are the tags we're already used to。

 Let's use those tags。So the assmbbller would translate literal values。To from various bases as well。

 So here's a nice little thing about our assembler。I could write as a programmer。 I could write this。

 this or this to mean 10。 That's what I'm gonna allow it to do。 Now， as far as the Eap system wants。

 it wants the machine code for 10， So like， you know， we were always using hex。

 So like it would translate it to 10。 But so our asmbr would have to go like， okay， well。

 is this a base 2 number， a base 10 number or base 16 number and then no and process it accordingly。

 But why， well， it just gives the programmer a little bit more flexibility and intentionality in their code。

 Like if we go up here。You can see in this example here I said load A from Ram OXF。

 and then here I said load B direct 10。😡，I could have said， O X A。That's fine。

 But why did I do it that way， I don't know。I mean。

 I did it that way because I felt like referencing memory addresses has made sense， heckx。

And like this。I don't know。 Then again， I don't know why I didn't do jump S like O X 6。 I don't know。

 Maybe I should have done hex there。 That makes a little bit more sense。

 But the the literal value 10， I don't know。 I just thought decimal， right。

 These are all the literals I care about。 long story short。 It just。

 it gives me flexibility as the programmer。 I can do it however I want， which is nice。😊，Okay。

 there's the doubles。 Neative numbers will also be handed。 The assembly will convert the two， the。

 the numbers to a two's complement number， which， by the way。Is stupid in Python。Python is weird。

 So we're gonna to see some code。 I wrote the assembler in Python， which runs on X 86。 Well。

 which runs on its byte code。 It's a whole thing， but。In Python。

 it doesn't store negative numbers the correct way。 It does it。 It's own way because it's Python。

 Therefore， you will see some really weird code where you're like， that's how I have to， yep， I know。

 just deal with it。 It's Python's fault。 It's not anyone else's fault except Python。

 If this was another language like Java， I'm sure this would be easier。

 but because it's Python converting to two。 It's a weird。 It basically it uses a signed bit。Right。

 that's what that's what it does。 becauseuse everything in in Pythons they can object。 So integers。

 like even though， oh it's a primitive type， it's not。

 So it's stores that always has an unsigned integer， but it has a signed bit。

Which so then if you want to convert that to two complement， it's such a to do。

 You'll see it's not that bad。 I'm just warning you that you're gonna see some。 it's， it's peculiar。

Cause I spent， I spent so long wondering， like， why is this not working， I just said。

 give me the bit pattern。 I know this is a signed number Python。 Give me the bit pattern。

 And none of my codes， none of my code worked It made no sense。

 And it was because I discovered later， that Python is stupid。So， anyways。

Our assmbler will also do a little bit of error checking for us。 You know。

 we'll do some like check if the program will actually fit in Ram。 if you try to write 17 B。

 will't let you。 It'll do some basic syntax。 It'll check opera brandss if they're missing or if the values are in the correct range。

 We'll do some basic error checking， not necessary， but it's a nice feature to have。

And since it's just a program， any program， any programming language to make an asmbler will work。

 So we'll use Python， which maybe in retrospect， was a bad idea， I don't know。

So here is a discussion of a script I wrote in Python that acts as the asmbler。

 and we'll talk a little bit about it so you can see。

The script is by no means the only way one could or should make an assembler it's just to show you of what it could look like。

 okay it facilitates the additional layer abstracttraction。

 so this is that box right that takes the assembly to the machine code okay。

We're going to start with a couple of constants。 You'll notice operators。 That's a dictionary from。

Tag to bit pattern， tag to bit pattern， tag to bit pattern。 Okay， it's just a dictionary。 Basically。

 this will serve as define and replace。I've got this set。

 it's just the number of it's the instructions that take an operaand。😡，Basically。

 if your instruction is in here， we need an operaand， if it's not in here。

 we don't need an opera end。validid syntax。 Here's a bunch of regular expressions。

 If you don't like regular expressions， don't worry too much。 it just says like basically。

 if you see this， if every line in your assembly that you get，If it doesn't match one of these。

 it's not valid。😡，Okay。And this is basically like， okay， oh， low be direct。 Okay， And then we've got。

 okay， it's a number and the number can be like this or like this or like Anyways。

 that's just basically what it's doing。So there's some constants to just help make programming a little easier。

😡，We'll also have a couple of functions I did。 Originally。

 there was more of an explanation in the in the topic about each of these things。

 but I figured it was perhaps a little overkill。Here's a function。 parse number。

 It's gonna take a number， but remember everything it reads in and Python is gonna be a string。

 We need to take a string and convert it。 So what we're gonna do。 Basically， this is， this is，'。

 it's kind of cheesy。 And this is very unsafe to do because whenever you say eval。

 This means take the string and evaluate it like it's like a line of code。 So you could like。😊。

Like right？Like。Noaughty code in your assembly language。

 And then Eval would like run it and it could cause problems on your system。

 So it's a very like it can be very unsafe， but don't worry。We'll do our， our redx checks first。

 So like if if there's any naughty code， we， we would never get to that。 But anyways。

 just for those of you that know， I know this is bad， but whatever。 basically。

 take that string and run it。What's nice about this， if it's the string 10。

 have you ever run the line of code in Python that says like 10 and you hit run。

 what do you get back？10， that's it， right。Let me。

![](img/16840d5bb1038066231d149098e8178c_5.png)

嗯。Who。See， if I run the line of code 10， what do I get？Yeah。You get 10 back， right， Yeah。

 if you say eval 10， well， that's just silly。 Evalate this just， oh， it's eval。It must be a string。

 perfect， perfect。Nir。RightBut what's cool about this is I can say O B10。It gives me the two。

 It evaluates it as like that。 So this will actually do the conversion for me of the basiss。

 which is really nice。Excus me，16。 I think you can also do like， oh， oh。Yes。😊。

Doesone know what that is？Yeah， you should be able to know because 10 and whatever base always gives you。

 yeah。😡，Now， our system is not going to be designed to work with base aid。 It's entirely unnecessary。

 but you know。Y O，oct， actt。There might be others pardon。OcProbleocta。



![](img/16840d5bb1038066231d149098e8178c_7.png)

What is base 8 called？

![](img/16840d5bb1038066231d149098e8178c_9.png)

O斗。O都。Fair enough， yeah， I buy it。Anyways， it could do that， but could also do like。No， I need。Right。

 so now like I evaluated that string。 now， if I could put a whole really bad program in there that will get run。

 but anyways， we won't do that because we're a good programmer or we're nice。



![](img/16840d5bb1038066231d149098e8178c_11.png)

In the Python way to。Of course， to do a fork bomb and yeah， we could。

 so we're not going to do that though。So we evaluate it and convert it to an integer。

 remember though。When Java or Python or any language is storing an integer and you're like。

 it's a 10。 That's a 1 and a 0。 Well， not really。 It's storing this abstract value of 10 that it encodes some way。

When I want to write it out， I have to like tell it how to encode that value， right。

 So don't get too hung up on the fact that， like， well， that'll store the number1，0。

Or like if you put in A， and you're like， well， that's storing it as the number 10， Yes， but 10 is a。

 right， don't worry too much about the encoding。And by the way， because of how this works。

 because of our regular expression strings， it'll only ever accept text binary or regular decimal values。

 Okay， so Ot， even though like that could work。 It's not gonna。 We're not gonna bother with it。

 So this is an easy way to just， I don't care what base the number is， get the number。 okay。

Otherwise， I can't parse that opera brand， right， cool， Great， awesome。😊，And other。

Verify number and fixed negative， this has a long explanation because I'm mad about Python's negatives。

Basically， all right， what let me see， it's been a while。 okay， if number is less than zero and。

The length of the binary version of the number plus1 is greater than max bits plus 2， or honestly。

 I can't remember right now， I don't know what this is doing。

Or if the number greater than equal to 0 on the length of bh， bh b。

 this is basically saying if the number that you gave。If the number is less than zero。And。

The number of bits we have。Is more than the number of bits sorry。

 the number of bits that that number requires to represent is more than the number of bits we have plus 2。

 The plus 2 is there， because when you ask the length of a binary number， it includes the 0 B。

So that's what the plus2 is， by the way。It's actually weirder than that。

 because I think it might also include like a negative sign。 It's a whole thing。

If the number is greater than 0 and the length of it。The， okay， yeah。 it's the， it's the same idea。

 the number， the plus one， number plus one。 Why have some plus 1。 I can't remember what that is。 I。

 it's probably explained in here。 Na numbers are represented max bits -1。

 but require plus one for the negative sign。 Yes， okay， that's stupid， negative sign。anyways。

 this basically checks。Is the number that you want to represent？I have eight bits。Well。

 the number that you want to represent， like does that number fit？In 8 Bs。

 if you give me the number  a million， this is going go no no， it don't fit。 Okay。

 It checks for positive and negatives。This would also work for the four bit operas too。

 like low direct。Okay， cool。 And then if the number is less than 0， what are we doing， We are doing。

😊，Two to the power of max bits minus1。😡，To get a bit string。Of。

Y minus-1 max bits -12 to the power of 8。Yes， so we get。Yes， perfect。So that'll get us 1，1，1，1，1，1，1。

1。 If this is8 to the power of 8， minus-1 will give us all ones。Right？Two to the power of 8 is 256。😡。

I want 255，1，1，1，1，1，1，1，1， I've got all ones。This is the stupid thing I have to do to make Python give me a twos complement number。

 Okay， so I get all ones， and then I exclusive or it with the number times negative one。😡。

I multiply the number by negative one。 So I I you know， if the number is like negative 7。

 I make it 7。I exclusive or it with that。 Remember what exclusive or does If it's all ones and you're exclusive oring it。

 what does exclusive or do。Come on， we did this on an assignment， we did it in labs。It it， it。

 it bit inverts。 it acts as like a bit inverter， right？ Think of it like this。

 the positive and then doing how we make Well， what we're doing is you exclusive or it and add one。

 That's two complement。 You bit flip， add one， to complement。

 We're just like forcing it to do twos complement。😊，This part right here， taking it。

 So what we do is we go， okay，1，1，1，1，1，1，1，1， right， First， if I have exclusive or。This is a one。

 That's the， this is the the 255 here， right，2，55。 That's what this is here。

Why did I need to do this this forces， because Java or Python will try to store？Integers。

In an arbitrarily large number of bits。 So like， you know how it's like， oh， in， in C。

 we have 64 B to store our integer。 Well， what if you want to store a 65 B number， Well。

 you need to use like a long or whatever， right。Python doesn't have that limitation。

 It could store hilariously large numbers because it just arbitrarily like can have more bits。

 So in order to force it to have a certain number of bits。You do， like， you。

 you like do a boolean operator on something with the number of bits you want。 So I do this。

 If I have one and a 0，1 exclusive or0， what do I get。1。😡，If I have a one。I get a 0， right。

 So exclusiveor is acting as like a bit flip。So we get the right number of bits。

All ones exclusive orbit it with the number times negative one because。

If the number is like negative7。This is what it wants to do， right， Like Pythons say oh。

 it's a negative of 7， right。That's what I like things。 It's really weird。 That's a zero。Okay。

 so what I do is I say， okay， just whatever exclusive or it， these are get paded。

 whatever you bit flip， 1，1，1，1，0，0，0，0， you add 1，1，1，1，1，0，0，0。

1 that better be positive or negative 7。😡，Right， ands compliment。 I really hope it is， if not。

 I don't know what I'm doing， but it does work。 Trust me。Quest，Yeah。You just。

It' the number less zero。Convert it to the two complement and then do the check of whether it's too many bits。

那没别。Oh， maybe try it。

![](img/16840d5bb1038066231d149098e8178c_13.png)

![](img/16840d5bb1038066231d149098e8178c_14.png)

Yeah， perfect。 Yes， good。 It's， it's7。 Okay， anyways。Yeah， and we'll pick up here。On Friday。Okay。

