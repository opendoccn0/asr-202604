# 【全集】圣弗朗西斯泽维尔大学-计算机组成原理-中英字幕-1080P-p32-Lecture-32---汇编器与汇编语言--BV1iNwQzZEff_p32-

Okay， here we are。 The special one。 So this is where we were last time we I talked about those constants。

 We talked about this parse number thing。😊，嗯。아따。Why we， we did this one。

 which has a weird two compliment thing。 And then later when I was walking back to my office。

 I answered the question you asked about， shouldn't we， couldnn't we just have done。

done this first without having to do that extra check and then I remembered why it was important to do it in this order and I can't remember anymore right now。

 so it doesn't matter， but I feel like it's important I just can't remember no I the number first but。

Well， because you need to know the number of bits。And， well。It could。

Depending on the actual underlying system。I thought of a reason I can't remember what it is now。

 but I'm pretty sure I answered it， but I'm not too worried about it right now。

 so the parse number verify syntax， this is just a method that effectively if we ever it's a very side effecty one。

 but welcome to exceptions。Basically， take a program line。😡。

And compare it to all of the things in the valid syntax。嗯。If it matches one of them， return。

 return the syntax， if it never matches any of them， though。

 we're going to raise an exception being like， we can't assemble this program。 That's all okay。

And then this is the main part of the oh this like now starts the main part of the script。

 So here's how I've got it like set up to start running。

 So those are just some like the constants and the helper functions。 Now， how does it go。 Well。

 this will take command line arguments。 Okay so either it's gonna to be2 or greater than three。

 Basically， if the number of command line arguments。 or it's wrong。 It's going raise an exception。

 It won't run。 Your as similarler can take one or two command line arguments。 if it takes one。

It's the name of the file to assemble。If it takes two， if you give it a second。

 it's the name of the file to assemble and the name that you want to call the output。

If you don't specify a name， that like second argument， if you don't specify a name。

 it just calls it a dot Hex。Because， okay。And there we go， here's some code on the usage。

 like if this isn't true， we raise the value error。

 but we print out a message on detailing how to use the asemmbr correctly。If you're saying like well。

 hold on， the AV count will be， it includes the name of the like the the file being run。

 So if you say like Python assembler， that actually counts as one of the command la like the name of the file is one。

 It's a funny little a little thing。So that's why if you like wait the counts don't make sense。

 it's fine。Theem takes one or two command line arguments， okay， and then with open file。

 read the file， we're doing some parsing here， we do some stripping for each line。

 we read the line anyways， we just read the file， strip out on any extra white space we don't need。

We check to make sure that the program is not bigger than 16， if it's bigger than 16。

 it won't fit into our RA so it crashes。And then after that， this is the main loop。Machine code。

 we're basically to make a list of all of the machine code lines。

We're going to take the program list， take the raw program line， IRA program， we're enumerating。

 we verify the syntax， verified program line。We split the program line because remember it's going to have operator operaand。

So we split it。If line at 0 is alpha， that means it's an instruction。😡，If it's not。

 it means it's like beta right So like if it was like the number 15 at the bottom。

 So if it's an instruction， get the operator line 0 from the operator dictionary。

If line 0 not has operaand， basically if this one doesn't require an operaand。

 opera end is zero added to0。Otherwise， if it's not， we're going to parse the number。

 verify number and fix negative。😡，And then machine code line， we take the operator bit shifted。

 this is what's happening either way。Okay， so if it has an operator。We're getting the operator。

 we take the operator， bit shift at4。Or with the operaandt， that's a machine code line。ok。😊。

If it's not alpha， it's data， I think I jumped the gun there。 If it's data， just parse the number。

 verify it， and we're good to go。 Mach code line， append to the machine code line。

If this part's unclear to you， so first of all， if it doesn't take an opera end。

 the opera end is set to  zero。😡，Okay。If it does， we just get it。

 and then if this part's throwing you off down here， consider the fact that like if。

Like the bit pattern for load a from Ram is 0010， right？And I if this one would take an operator。

 let's say the operator is 15。Oh。I need to make this is two， four bytes。

 I need to make it eight bytes， so how do I do that， I bitchship this to the left。😡，4， effectively。

Adding four bits。I do or。There's infinite number of leading zeros。 I do or on this。 I get 0，0，1，0，1。

1，1，1 there。 That's how I generated that machine code line。Appppenend it。 And then when I'm done。

 I just write， write it to a file。 That's the assembler。 It's a very simple little program。

 That's it。Now to run your assmbler， you would run it like okay， Python， asmbler。pyy to assemble。

 eAP and assemble dot Hex。Now I'm using the file extension ESAP for the ESAP。

 like the ESAP assemblyly language。You should all very well know by now that file extensions are entirely like they're not really that important。

 It's just a file extension。 They're usually there to help people or the operating system。

 So we can call it whatever we want。 you don't have to call these have you called text。

 whatever it'll parse it。 and I save it to a hex file again。

 it doesn't really matter if it's a hex file， digital will I think load it up anyways as long as it's formatted correctly。

 but I'm using the file extensions nicely here。Any questions about this assembler？

So now all I have to do is presumably if I have a text file or a text file that I've called do EAP。

And I I type in my assembly。I should be able to。Assemble it。And it'll generate that hex file。

Any questions about any of this， that's the asmbler。For the sake of。Demonstration。Let's go here。

Tpics。Programming。Let's go find my asmber。Here was my asmbler。And。😔，There's that。

 So I'll open these both up， I guess。So here's my asr。 We just talked about it。

 It's literally what we just saw。And here is。Eap script， okay。Or ESAP assembly。

 I suppose right I called it ESAP。 This is clearly an assembly。

 This is the program we already looked at right that check 10 right load to value。

 subtract or add 10 or put 10 into B do the subtraction and then jump to6 if it's you know anyways yeah yeah so。

If I were to run this， like， how do I run this Well， I would go。



![](img/896fb1373ed8046c479b24dc20fe591e_1.png)

I don't know if it'll work with Python too。Asmbler and check 10。 And in this case。

 I won't add that that second argument。 Okay， and if I don't， it'll just call it a do。Hex。

What did I do wrong。failed to run Python。How do I do I have to do dot EXE really？Noao。😔，th3。あり食べま。

I don't even have like Python set up on this word computer。 So I don't even know。嗰 then。

Just forgot some on。That's that。

![](img/896fb1373ed8046c479b24dc20fe591e_3.png)

All right， well， that's what I would have written， and then it would have run and then generated the hex file。

 which would have looked。I'll find it somewhere。It would have looked like that。

 It would have generated that。 There we go。 Co， cool。 I think that's cool。😊，And then finally。

 programming with assembly， like now look。The program we've already done the programming before。

 we just did in machine code。 Now we want to do it an assembly because it makes life just a little like that much easier。

 right， So with use of the asmbler， we can generate the machine code a little bit easier。😊。

You might say， but then we have to run the aser。 Yeah， I know， but deal with it。

So once the assembly language is written， it can be assembled in the machine code just by running the program。

 running the assembler， and then we can load the machine code into RA a little bit easier。

So we could revisit some problems， so consider the problems that we've already solved with machine code hex files instead of writing machine code。

 we can write the assembly and if hopefully we see that it's a little bit easier not only to write。

 but also to understand the program after like we can look at it so let's go back to one of those first programs we wrote 31 plus 32 and then 31 minus-32。

So on the left is the assembly。I've got 31 and 32 stored down here。So I load into A E， load into B。F。

I add them together， which overwrites A， I save A to D， so I guess there。I output it as an unsigned。

And then I load into A E again because we overwrote the 31 that was in A with the result of with 63。

 I guess， right？But then I do subtraction， save it to D， output D， but this time it's assigned。

There we go。A little bit easier to follow than this。Right？

I know we're probably familiar enough with the instruction set in the machine code Hex values by now that you can figure it out。

 but like give me a break， obviously this is a little easier to look at。

And all we had to do was write our simple little assembler that allowed us to use like the mnemonics。

Cool。And then counting， let's go to that counting forever problem。Like the above problem。

 it was already discussed machine code。 So how do we count。 Well， let's start with like okay。

 load into a 0， load into B1。 but yeah， save A to F。Output F， add A and B together， jump to two。

 save。Output add， save， output add， save， output add， save output add。 That's it。 There we go。

 This one doesn't have a halt。 It'll run forever， whatever。

And then what would the machine code look like， it looks like this。There you go。Pretty cool。

And then finally， check 10， we just did that， right？How do we check 10， Well， again。

 this is a little bit easier。嗯。Raise your hand if you have finished the assignment。

So if you finish the assignment， would do you think？When doing the division。

Do you think using assembly made it easier to do the division？Yes， good。

 I hoped that was the case because it should be， if not， you're crazy because obviously。

Keeping track of the hex values and looking at your code is a lot harder when you have to do additional mental translations。

Then if you're just looking at an instruction， that is more clear。All， so there's check 10。Now。

 what if we just say count to 10？Here's the tricky one。 Let's count to 10。We counted forever before。

 We also wrote code to do something special if we ever had a value that was less than 10。

 right or greater than 10， right， we did some special things。

 So maybe now let's combine those two ideas for a more sophisticated program。 Let's count to 10。😊。

Now， how do we do it？The problem combines two of the things looping forever and checking if a value is less than 10。

I want to be clear that if I explain this algorithm to you， this assembly and you're like。

 yeah it makes perfect sense。It's one thing for it to make sense。

 and it's another for you to come up with this in the first place。

For those of you that did the division， who here thought to themselves。Damn。

 that was kind of harder than you'd think。Yeah， right？I wasn't too bad。

 I don't think I hope not it wasn't too bad， but it definitely isn't trivial。

 So we did division and software。 like we wrote an algorithm to do division。But。

The constraints of assembly is like what makes it tricky。Having to keep track of things。

 maybe you need to save things to Ram， load things back and so on。

So all I mean is it's one thing for me to show you an algorithm and you' be like yeah it makes perfect sense。

 I understand assembly just fine， and it's an entirely other one to actually write the assembly。

Right？So let's do counting to 10， load into a0 load or no load。Yeah， I loaded into a0。

 Then I immediately save a for some interesting reason， whatever。

That's going to come up because of jumping， I believe， okay， we save A。Load into a again。 All right。

 perfect。 So we put in zero。 Okay， cool。呃。Load into B1， add them together。

 save overwrite what's an F。😡，Output it。Load into B10。😡，Do the difference。If。

The number is if the S is high， meaning the number was less than 10， we jump to2。Lad F。1 and B。

 add them together， overwrite it。Output it， do the difference check， do it。

 And then if we ever get to here and now we are not。Less than one， if a ever is equal to 10。

We just halt。 This is' a no up when we halt。 So this goes。Keeps looping and then it eventually stops。

There we go， and again， there's the machine code for that。That's been assembled by the assemblymb。

Cool。So notice that the count value must be preserved before the subtraction can happen。 Yeah。

 so this was big， right。I needed to save。What the current count was。

Before I could do the subtraction because if I did the subtraction I would obliterate what the current count value was right because the current count was an A I have to save it somewhere in RA。

 do the subtraction which obliterates whatever the count was。

 so I had to save it to RAM and then retrieve it from RA。Okay， yeah。You could say here。

 was it really necessary because this would start at zero？In practice， we don't know what's in RA。

 it's always good to make sure very intentionally what values are where。

it would only be the case of this being not necessary if we knew that that value would contain zero to start。

 but that's not really a safe thing to assume。Cool。Any questions about that one？Alright。

 notice the jump。 Okay， notice that when running the program。 it will appear to count 0 to 10， right。

 I said count 1 to 10。 It'll appear to count 0 to 10。

 This is just because the output register always starts with the 0 in it。 So， you know。

 it starts with that0。 the starting instructions could have been excluded。 Yeah， you know。

 we could have done that。 But again， because the simulator starts with zeros and Ram。

 it's kind of cheesy。 However， having clear and intentional code is preferred。 like I was saying。

 Any questions about any of that。 Any questions about any of all of this。Because if not， we're done。

There you go。 Well done。Well done。 You better clap yeah。



![](img/896fb1373ed8046c479b24dc20fe591e_5.png)

哈。