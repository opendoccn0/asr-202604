# 【全集】圣弗朗西斯泽维尔大学-计算机组成原理-中英字幕-1080P-p04-Lecture-4---德摩根定律与晶体管--BV1iNwQzZEff_p4-

All right， we're going， okay。One thing I'll just emphasize here that I didn't really emphasize very well last time was。

These rules。Are just like names for。Observations， like if with boolean logic。

 if what we're starting with are the possible values of true and false。

And the three operators and or in not。That's like the base level。

This is one level above the base level where we go like，huh。If I combine。

 if I like I noticed this property of those like five things， three operators， two values。

I can observe that this is always the case。 This is always the case。 This is always the case。

 It's the first layer。😡，Above the basics of the five basic things。😡。

So this is like our first level of abstraction in Boolean logic。These are important。

It's often good to just be aware of these things because。Like things like like。

The identity should be pretty obvious， the annihilator should be really obvious because that's what we were talking about with that like short circuit aid and short circuit or。

 right？😡，False， and it's always false。 I don't care。 That's the annihilator property。

 That's just like a statement of fact that， like， oh， yeah， we， we know this。

 So even though it's not one of the five basic things。It's still so common。

 and it's built like one level above the five basic things that we just like we。

 we know it as a statement of fact， even though it's not like one of the basic like starting places。

 Does that make sense。Other things like dis and associivity are really important。

The orderness doesn't matter。 A or B is equal to B or A。 It's all the same。

 These are things that like， will just like know and get used to。 Some of them admittedly。

 like I forget， like distributivity， sometimes I'll like kind of miss that one absorption， sometimes。

But like these will come up when we're building circuits。

This is the first layer of abstraction above。The the five basic things。

We're going to be doing a lot more than that because we're going to be building things like RA and ALUs and the whole working computer。

 which is going to be several layers above this。But this is like the first layer of like， oh。

 here are some other statements that aren't true like by。The basic starting place。

 but are obviously true from the basic starting place。Right？What I mean is like。

 true is true because it is defined as true。 Fse is false。

 because it's defined as false and is the way it is because it's defined that way。

 These things are just said that way because they are handed down on tablets from the gods， right。

 That's just it's the way it is。Then we go like， but if we kind of put them together this way。

 this is also true， right， Why， Well， based on our starting point， Is that clear。

 I hope that's clear。All right。Okay， de Morgans。I've numbered them here。

 There's actually there's no like first and second。 It's not like， oh， the one is this one。

 two is this one。 It's just de Morganorgan's is like both of them。 I just numbered them here。

 by the way。

![](img/4404ae441ce0209c13632f39cf5ac9fc_1.png)

They're particularly interesting in the content I mean all of these are very interesting in the context of computer architecture。

 that's actually kind of a nonsense statement。But。We like them because of where they come up when we fiber like Noor and Nan。

 nor is not or and Nand is not N。😡，The Morgan's laws are as follows， not A and。

 not B is the same thing as not。A and B。Not AN， not B is the same thing， not A or B。This is true。

 If you don't believe me， like you convince yourself with the truth tables。



![](img/4404ae441ce0209c13632f39cf5ac9fc_3.png)

嗯。Okay， consider， like， if you look at the right hand side of both of those things。

The top one is not ant。Okay。It is。The bottom one is not or。😡，So not only can man and。

Be made with not man。But also it not and or。Right， so look。The top one is not ant。

 I can do an ant and I can do a not to make not ant， right？But with not an I don't even need an ant。

Because if these are equivalent。I can not an A， not a B。😡，And or together。And I get like and。

 I get not and。But do you see how I can， I can perform not and without even an ant？嗯。Why。

 as per this equality here， which we can convince ourselves with the truth tables？So。

 that's interesting。I can do not and without an hand。I would just need an ore and a knot。

One does not even need an ant to create an ant。 in fact， given only not and or we can create ant。

 like I'm saying here， right？What's this all saying， if we have not A or not B and we not it。

 well that's equal to not， not， this is the Morgans and then not not， well that's end， right？😡，Tuo。

That's the fact that I have not， I can use not and I can use or。😡。

So if I' not an A and not an A or them， and I'm not the result of that。😡，I get。A and b。

That's what I get。If you're not 100% convinced of this， convince yourself of it。

 what you can do with truth tables and just taking some time to think about it。Speaking of。

 there we go。主。Any questions about this， please ask now。Is that a question or an niche？



![](img/4404ae441ce0209c13632f39cf5ac9fc_5.png)

It was an itch， okay。Alright， so de Morganorgans may not be immediately obvious。

 but think about what it means。 So visualizations， I think， help a lot here。

Because consider the first law， again， there's no such thing as a first。

 Not A or not B is equal to not A N B。

![](img/4404ae441ce0209c13632f39cf5ac9fc_7.png)

This is like with the sets， the union and intersection。

 which we already kind of saw was the same thing as and or not， right。So， if we have。Like， think。

A and B， not okay， so A and B would only be the yellow area， but if we not it， that's the blue area。

 right？😡，Right？Now。Not A， well， if this is a， what's not a， everything？😡，Right， and what's not B？

Everything but the B， but if we have everything but the A。Which include everything but not A。

 which is all of this space outside of A， which includes the stuff inside of B。😡，Right。

And everything that's not B， which is everything outside of the B circle。

 including the stuff inside A。 If we intersect those things， that's everything， then。

 then that's what's not in the middle， though。Like we can see visually that they actually mean the same thing。

I'm seeing blank faces， so it's hard for me to tell if this makes sense。Let's take a moment。

Whings wrong。Let's see if I can draw this。 first of all， I think the right hand side。Is more obvious。

 right？ ignore the， like， what is the intersection of A And B and A And B， Well。

 that's the middle part。 right， So to be clear， the yellow is what's not included， really。

 and the blue is what is included in the final bit。

So A and B is only where these two circles overlap。😡，And then what's not that。Everything else。

 you flip it。 That part should be obvious， Okay， now。If we have。诶。And we have B。

 let's say they're not intersecting at all。😡，And this is in some。Space， okay。

 if I were to say what's a， Well， that's everything in the circle and nothing that's outside the circle。

Right？If we not that。Okay， that's everything outside the circle， including this crap inside a bead。

And not the stuff in the circle。Similarly。For B， well， B is everything in the circle。Not be。

Is everything。Outside the circle。Right。If we were to do the。Interse or part of me。

 if we were to union these two things。We get everything。

Maybe this would be clear if I did it with like numbers。Let's say we have the numbers one， two。

 three， four， five， I don't know how this is going to go while one of the rules of teaching has never come up with an example on the slide。

And that's what I'm doing So if I have the numbers in set A。

 I'm going to do it where there's an inter。ok。If a， this is our universe， these five numbers。If a。

Is equal to1，2，3。And B is equal to 3，4。5。Okay。Well， not a。This is not really like just go with meker。

 not a would be four and five。Right。Not B would be one and two。Okay， if we union these things。

 we get。Four， five， one， and two。Right， what's excluded， the only thing that was in the middle。

 Oh my gosh， that's the same thing is not。😡，好悔啦好。I love that work pretty well。



![](img/4404ae441ce0209c13632f39cf5ac9fc_9.png)

Okay， yeah， this is just me explaining it all。

![](img/4404ae441ce0209c13632f39cf5ac9fc_11.png)

And then the other de Morgangans would follow similarly。



![](img/4404ae441ce0209c13632f39cf5ac9fc_13.png)

Cool。

![](img/4404ae441ce0209c13632f39cf5ac9fc_15.png)

Similar with the first slide， it's easy to see how the figure not or okay。

 So let's see not the union of those things。 So the union of A and B。



![](img/4404ae441ce0209c13632f39cf5ac9fc_17.png)

Is everything in A and B and between them？Not that would be everything outside of it。😡，Okay。

 so how is that not a end？Not be。Let's think about this。 So not A would be everything outside of a。

 including B。Not be。Would be everything。The intersection。 So it has to be in both。

Why is my brain not working？Do I have this wrong， let's convince herself this is right。

To make sure this is not wrong。And we'll use these same examples here。So not a。Not be。

This is an example where we have。Everything that's not in yeah。

 so what's the intersection of not A and not B in this example？😡，Nothing。right。

Let me let's say our universe has these numbers in it。几。Whats。The intersection of the， well。

 it's nothing， it's whatever's left over， right？Whatever' is not any of this。Okay， let me。

Let's redo this to make it clear， okay we've got one， two， three。3，4， five。So what's not a four。

 five， six7，8 nine？😡，S， seven， eight， nine。And this is what was it one， two？6，7，8，9。

Where do they intersect？If we like。We're like word when we and what do we get， well。

 that's the 6789 that's everything that wasn't in either。It was the same thing as not。

The intersection， not the union of both of them。Happy sad。



![](img/4404ae441ce0209c13632f39cf5ac9fc_19.png)

Cool。All right， awesome。啊，对对对。Okay， any questions， Anything else on this topic before we carry on。

 because we're about to start taking these。Ideas。And seeing how we can turn these ideas。

Like into something we can do physically。

![](img/4404ae441ce0209c13632f39cf5ac9fc_21.png)

All right， cool。All right。When we're talking and or。Not true， false。

 These are all very abstract things。 They're just ideas， like the number。

What is the number one right， Well， what is that really， Well， it could represent a quantity。Right。

It could， but it's not like。It's not like a real thing， it's this idea。So if I were to say。

 look go implement this， you're like， well what does that mean right So these are all abstract ideas but we could start to implement these things and we're going to start doing this with transistors if someone asks you。

What's your top five？Most important inventions of all time， this better be on that list。

The transistor。All it is。Is a switch。It's just a switch。

When talking about electricity and semiconductors， things can get rather nuanced and complex。

 I warned you of this like a week ago。I'm not going to get into all of the nuance of electricity。

 There's far more。You could always play， We could always play the game of getting more precise and more accurate when we're talking about electricity because things get kind of weird。

 But we're going to talk about it at a high enough level。

 using analogies that if you really want to pick them apart， you can。

But they will be absolutely sufficient for our needs。

This is just me hedging against the asshole that goes like， actually。

 the waterfall example doesn't work because shut up。 I don't care。 We know it works for us， though。



![](img/4404ae441ce0209c13632f39cf5ac9fc_23.png)

Okay， as such， certain analogies and ideas will be used that are technically inaccurate but are sufficient for our needs。

 They have literally just set cool。 So symbols。We're going to use digital， that simulation software。

There are a number of symbols that we use to represent important， common and components。😡。

When talking about like electrical circuits， and we need to understand some of these。

We're going to very quickly get more abstract， more abstract， more abstract。

 but these are important things for you to be aware of。Digital uses some。There are conventions。

 There's I don't remember the names of them。 ones like an IEE1， one some other one。

 My understanding is。Like I was always used to the one convention。

 but like it really kind of comes down to like chances are if you're in Europe you're using one convention if you're in North America using a different convention。

 I'm used to the North American one digital uses the European one that's not really going to become a problem or anything。

 but whatever Some of these symbols that we will see will kind of be like specific to digital。

But digital uses common。Symbols for all of the common things。

So we need to be a little bit familiar with some of these things。

So you may be familiar with some of these components。

 some things to note certain components have different symbols， depending on their context。

 and some components have different symbols in different regions of the world。 when using digital。

What's serious。When we see an up arrow like this。That means。Some charge。

We have some like some voltage charges coming from like that line。Okay。And then。

A single horizontal line represents ground， something with no charge， neutral。

So in this example that we have there， the up arrow， we have some charge。And the ground arrow。嗯あ嗯。

The ground arrow or sorry， the line means ground。 So here we could kind of think of it as。

 let's say you have a tap of water。Tur on the tap， the water flows and it goes down the sink。

That's it。 This is a very silly circuit。 Nothing really is going to happen here。

 just electric sp straight to ground。 Any charge will just get sunk right to ground。

Electricity flows。From the charge。Do。No， it doesn't， it does， it doesn't， whatever。

 but we think of it like that， okay？😡，So， yeah， a positive charge up there connected directly to ground horizontal line。

 This is not a particularly useful circuit in practice。 Never do a circuit like this。

 Who could tell me why you would never do something like this。What's the current in this circuit？

It's it's going to be darn close to infinite。 and things get hot。 So you don't do this in practice。

 In fact， if you try to do this in digital。Maybe it won't， I don't know。

 but I might guess is it'll be like if you hit run， it'll be like， nope， no， no。

I can't even compute that。A single horizontal line is common within computer architecture and is a symbol found in digital。

 but there are other common symbols for ground that some of you may be familiar with。

Like signal ground is a down arrow。 Earth ground is these like broken lines。

 Chassis ground is like that like， I don't know， Trident type thing。 I don't know。

 These are other common symbols that you may be familiar with。 Not important for us right now。

 We're using this one。ok。That means ground。If you ever see something like connected directly to this。

 this means like zero voltage。If something was connected to ground and we're thinking in the terms of like true or false。

We would see that and be like， that's a zero， that's a false， that's a zero。This would be a what。

Okay。What that voltage is doesn't matter。 It's a one for our needs， okay。

Were connecting true directly to ground doesn't really make a lot。Whatever。In the above example。

 a voltage source was connected directly to the ground， don't do this， current would be too high。

 you'd burn things like your fingers， your circuits， start a fire， whatever。A resistor， for example。

 could be added to the circuit to。To limit current。If it's used strictly to limit current。

 we call them like current limiting resistors where just it has some resistance to slow it down。Okay。

Because。Voltage equals。Current over no， current equals voltage over resistance， right？

I equals V over R。 What's the voltage。 I don't care。 Should that be 0， No， No， no， no。

 We want it to be something。 So this doesn't approach infinity。Oh sorry。

 this doesn't approach affinity。So we would have a current limiting resistor in digital。

 it's using that square box to represent a resistor。In fact， well， whatever。

Raise your hand if you've seen that， if that's not the symbol you're used to for a resistor。

You're probably used to this， right？Right， yeah， that's me， too。

 That's like what you would really see in North America。 It's not really a North American thing。

 but it kind of is de facto a North American thing。

Or at least North America could be other places of the world too。 Yeah。

 saw tooooth symbols commonly used like that， yeah。This right here。

I might talk about a little bit later this particular configuration just because of how it's set up how the resistor is actually connected directly to Alerarrow。

 and we can tell that because there's a line like this is one component。

 we call this a pullup resistor。Meaning。It doesn't matter。 That'll come up shortly。 in North America。

 Situde symbol is used to represent a resistor， but elsewhere in the world it's typically a box like in the above figure。

 did it was not made in North America， it was made by a German guy， I think。

And so we get the not North American one。 I looked in to see if there was a way for me to like。

 if there was like an option to change it just because， you know， I like this the saw tooooth。

It's what I was used to， I figured it'd be what you were used to if you've seen set stuff like this before。

 but I couldn't， I even considered submitting a pull request to add it。

 but it was way too complicated and I was like， I forget it。

Left typical symbol we see in North America， right， typical outside of North America。

 of the commonly one of the commonly seen symbols for transistors are actually only for specific but very common type of transistor called a bipolar junction transistor。

Okay。That would be。Some variation of。What am I about to draw here， let's see do I have it。Yes。

 so a variation of that。 Sometimes you shoot in a circle， too， or you've got something like this。

Sometimes you see it like in a circle like this， that's like， oh， that's a transistor。Right。

And then you'd have like an arrow this way or that way， depending on some detail about it， not too。

 too important for us right now。Raise your hand if you've seen a symbol kind of like that before。

Yeah。Now， it's funny because even though you're used to that。

 that's actually not the type of transistors。 like， yeah， you would commonly see it。

 it's a transistor。 fine， great， yeah， transistor。 We're gonna to be talking a lot about transistors。

嗯。But。Usually when dealing with this type of stuff today， we're using a different type of transistor。

 which actually uses a different symbol。It wouldn't be weird if we saw these symbols everywhere still。

 but for you know correctness and what's in digital， we use the symbol for a mossF。

 which is a metal oxide semiconductor field effect transistor， la la lah。

So we use the Moss fitt symbol， which is going to be something that looks more like this。

 not like this。Okay， so left symbol for a bipolar junction transistor right is a Mosfet transistor。

 And because we typically would be using Mosfet transistors。

 that's what we're going to be using here。They perform the same function。But， you know。

 different symbol。And then it comes down to like how they're built in other details。歌。个。Now。

 transistors。One of the most important inventions or discoveries。

 depending on how you want to think of it。In human history。

They got a Nobel Prize in physics and 56 for it for creating the first transistor。

 and the transistors are semiconductor devices。Which is a basically to say like it's not strictly a conductor or an insulator。

😡，诶。The conductor is something like a wire or something that can allow electricity to flow really easily。

 an insulator is something that just stops electricity from flowing。

So a semiconductors in between somehow， and you might think to yourself， well， okay in between。

 I mean， if it's if we've got like some rating system。

 some way to quantify like on a scale from conductor to insulator。

 like and you're saying it's in between somewhere well isn't everything up Well what's neat about a semiconductor is we have an ability to control？

How well it insulates and how well it conducts。 Basically， we have like an on off switch。

You turn it on。 It's suddenly a conductor。 You turn it off。 It's suddenly an insulator。

 It's just a switch。 Basically， in terms of what its function is。



![](img/4404ae441ce0209c13632f39cf5ac9fc_25.png)

How it's physically built is outside of the scope of this course。 I think it's really cool。

 You can watch two videos from Ben Eer who I've ripped off a lot of the course content and like I've a lot of his stuff has inspired this particular course。

 but he has two videos that talk about semiconductors and transistors if you're interested and he does a really good job of giving you the intuition。

 but it is outside the scope of this course。Transistors perform very simple tasks， very simple tasks。

 But when you put them together in clever configurations。You get。Everything we have today。

They are very important you interact with。Billions upon， billions upon billion transistors every day。

 whether you realize it or not， our everyday lives are made up of transistors like crazy。

 You just don't see them。啊。We use them for student amplification or for switches， for this course。

 the focus will be on their ability to be used as a switch。😡，As already discussed。

 there are several kinds of transistors， but we focus on mossF here。



![](img/4404ae441ce0209c13632f39cf5ac9fc_27.png)

![](img/4404ae441ce0209c13632f39cf5ac9fc_28.png)

Three to-， okay， we got this late model here， F。There are three。Like。

Wirrees that connect to the transistor。The B label there， that's the body of the transistor。

 but S G and D S is for source， D is for drain and G is for gate。ok。



![](img/4404ae441ce0209c13632f39cf5ac9fc_30.png)

These names are pretty good。Alright， within context of digital circuit is common to refer to signals as zeros and ones。

 The0 and ones do not signify a specific voltage， but instead0 means a relatively low voltage and one means a relatively high voltage。

 I think I said this a moment ago。 But just to remind you。

0 and 1 doesn't mean like0vols in one voltage。 No， no， it just means a voltage， no voltage。 a charge。

 no charge。 true， false， okay。It's important to remember that。



![](img/4404ae441ce0209c13632f39cf5ac9fc_32.png)

So below is an image of an end channel Mot。There's an N channel and a P channel。

 I'll talk about above。An end channel Mosfet。Is one where， okay。

 the transistor acts as a switch for a signal to travel from the source to the drain。 Good name。

 right？If here's our transistor， we can think of it， S goes in。Out is the dream。

We have a source of water and we have a drain for the water to go out of， okay？And out。Okay。

And then we have the gate。 that's the thing that can control whether or not we allow the water to flow。

 the electricity to flow， okay？😡，With this type of transistor， this is important N channel。

 with an end channel transistor， the switch is closed。😡，On。So water is allowed to flow。

 electricity is allowed to flow when a charge is applied to the gate。😡，几。If I have。A one here。

 I'm pretty sure I have examples down here。Perfect。Here we go。 Here's the transistor。

 This is the end channel。Yeah。I have a one here。A zero here。I have a zero here。Okay。

 whatever it's here， I don't care what's there。😡，But if this is zero。Whatever is there can't flow。

If I have put one here and a one here， what should I have here？Or what。Yeah不要造。If it's a 0，0。

 we have a0， if it's a 0， it's a1， well， the zero goes。 Okay now really。I can all lied， by the way。

 because there is an idea that will come up a little later in the course。But there is an idea of。

Like we talk about Boolean logic。 It's true or false， but there's actually within circuits。

 There's actually this like secret third state。Zero1。And neither。

We usually call that like a high impeded state。But really， depending on how this was configured。

There might be like nothing here。Or if it's connected to ground。

 it'll be a zero because while ground is0。But you'll， we'll see。

Any questions about what we just talked about？Just literally think of it as a light switch。Okay。If。

Let's say the power's out。Okay there's no power， you have a light bulb down here， there's no power。😡。

And you flick your switch， is anything going to happen， no？We're allowing the charge to flow。

 but there is no charge。The power's not off。Right？I turn the switch， it works。Okay， that's the idea。

 that's all it is。So I know I just went hand wy about how important this transistor is。

 it's a remarkably simple concept。But I mean， what was good about the transistors is how we were to implement them。

Anyways， but this and what we can do with all these little switches。Any questions， questions。

 questions， yes。no， it would be like I might have a button to turn on。 We'll see it in one moment。

Other questions， Good question。 And I know I know what you're asking。 this does get kind of weird。

 but I know where your brain is going， and that's good。

All right what do I say in channel also over there's a switch。

 the switch is on when a positive charge is applied to the gate terminal allowing the signal to travel from the source to the drain of no positive charges applied to the gate。

 then the switch is off， not allowing any signal to pass。P channel is the opposite。

 is like the inverse of an N channel。P is， and we draw it like this。 The notes here N channel。

 the arrows going in。And the thing comes into the bottom。P at the top arrow comes up。

P is like the opposite。嗯。It turns on when no positive charge is applied。Okay。So if this is zero。

 if the charge on gate is zero， it can flow。😡，So it does the opposite。 Now you might be like P and N。

 It feels like those names are different。 It's because it's talking about like the doping of the semiconductor and in order to like undo like the effect of the doping。

 we apply the opposite。 It's a whole thing。 Don't worry too much about the name For the most part。

 we're only really going to worry about N channel， you could use P channel。

 but as soon as you start mixing them， everyone gets confused。So just stick with N。

 And I think ends more up。 like， to me， using N is a little bit more intuitive。When a charge is on。

 it's on， right， right， makes sense。Okay， for the most part， N channels will be used。

 like I just said， cool。Questions， anything。 I'm surprised there's no questions。

 but at the same time， I guess。You're smarter than I expected， which is great。So I don't know。Okay。

So below is a circuit with an end channel MosFt， so here's the circuit。Okay。

Below is a circuit with an end channel mos spec acting as a switch on some signal that is always on。

 Why is it always on， becauseuse I've connected it to a voltage source。All right。

There are several components to note the N channel MoFt， this thing。Voltage source。 Well。

 that's the voltage source。 There we go。A current limiting resistor in ground。

That resistor must be there。IIf I were to connect this just to ground， digital would say no， no no。

 I'll show you an example of that shortly， it would say no no。

 we need this current limiting resistor， and I'll kind of explain why we need it in a moment intuitively。



![](img/4404ae441ce0209c13632f39cf5ac9fc_34.png)

Agg a toggleable square button connecting to the gate called switch A。 So this is a button。

 I can toggle it on and off on and off if it's on， there's a one， if it's off， there's a zero。好。

So it's interesting here， I'm using like a voltage source to signify on。

 I'm using ground to signify off。And I'm using a switch to switch between on off， on off， on off。

 it's like a nice handy way to do pen of them， right？

A circle to read the circuit output labeled switch， oh。Okay。

So you can think of this as like a light bulb。Okay。

 I want to be able to like turn that light on and off。With the use of this switch button。

Now you might remember from La1， we achieved this by connecting this little toggleable button directly to an output。

 right， you should remember that from lab one。😡，Right， on off， on off。 So you might say。

Why all the extra steps？If you want to like be able to toggle something on or off。

 why connect it to the transistor and all this nonsense， Well we'll see in a moment。啊。So yeah。

 this circle that allows us to easily observe the signal at some point in the circuit。

 These are called outputs within digital。 and this little box up here called test。

 These are unit tests。 You can actually write unit tests that are just basically truth tables that confirm that the circuit acts according to the truth table。



![](img/4404ae441ce0209c13632f39cf5ac9fc_36.png)

嗯。And we will discuss these in more detail later。Any questions about what we see here。

 I'm going to build this。 and we're going to。Play around with it for a moment。

 But do we have any questions about what we see here。



![](img/4404ae441ce0209c13632f39cf5ac9fc_38.png)

。Yeah， let's just build it。I'm going to really wish I brought him most today。

 I'm guessing I should probably just bring him most for this。As otherwise。Yeah， it's a big paint。乐。

Thereの。So components。So where's switches。 So the transistors are there。 I want an end channel。I want。

Output。I want。Input。Actually， here， let's get rid of this for quickly。RSo this is what I meant。Like。

 this is what we didn't have on off， on off， on， off， on off， right， shouldn't shock you， whatever。

 So why did I do all that extra crap with the transistor。 Well， we're getting there。It's important。

 trust me。Okay， so components。呃。From here。Yao。What do I need。Wires pulled down。G bolt their source。

I think this is basically it without the tests， okay。There we go， cool。 All right， there we go。Happy。

 you should be， but again you're like， well。Like what was the whole point of adding this transistor。

 you're making it on and off？One thing to note is that。This part of the circuit。

Is kind of isolated from this part。The charge that turned this on is from here。Not from here。Okay。

 that's important， and it's going to become very important very soon。

 hopefully it'll be clear to you。But this here， yes。

 it's not independent in the sense that like this controls the transistor。

 but like think of it like a switch on the wall， me toggling that switch。Yes。

 I'm affecting the charge that may or may not be flowing。No part of me， like I'm not turning on。

The light。The electricity is making the light turn on。

 I just controlled whether or not the electricity flowed or not。

 I know it might sound like I'm splitting hairs， but there is a difference。 Let's be clear。Okay。

So that isolation there。 Now， the reason we need that pull down resistor。 So here。

 let me show you what happens if I don't do it。And we just go straight to ground。 first of all。

 at least I'm pretty sure。And me need to get rid of this。Let me show you what if I hit run on this。

Oh， it's actually happy。 Okay， great， So it's fine now， but as soon as I toggle that switch。Yeah。

 all right。Short circuit。 we're connecting directly。 It's unhappy。 Yeah， we this is bad。

 This is really bad。 We don't want to do this。 Okay， so what do we do。

We do the pull down resistor Okay， so now we don't have infinite current。

 but the reason this is important is。Let's think about what's going on。

Ands this is an important step， So pay attention。 We got plenty of time to cover this。

Theres no charge here， right， whatever。Right now。This part of the circuit and this part of the circuit are entirely isolated。

Okay， the switch is not closed。So they don't touch each other。There's a voltage source here。

 meaning everything connected to this voltage source has a positive charge。😡。

Everything up here is the one。This is connected to ground through a resistor that's just current limiting。

😡，Through a resistor， but this is connected to ground。

 meaning the charge on this wire is zero because it's connected to ground。😡，ok。

This half is connected directly to ground， it's a zero。 this half is connected， I say directly。

 it's throughcur limiting resistor， but that's just， it's still ground。So ground。

 everything over here is zero。😡，Up， everything up here is a voltage source。

 everything up here is a one。Okay， now。Two parts， there are two parts about what I want to be clear here。

😡，Think about what would happen。If thisIST is connected directly to ground。

 where does the charge want to go？Took ground。So， imagine。If I allow the current to go。

It doesn't want to go this way。It wants to go。Right to ground。Okay。

 it wants to go straight to ground。All right。So we add this resistor。Imagine。

That pull down resistor is like having。Like if I had a sink， that's wide open。

And I turn on the water， the water is going to go straight down the sink。Okay。

 assumings it's a sufficiently good sink and it's not going to like backlog， right？

The current limiting resistor is a way。For me to kind of like slow down the water。

 such like it's going to go down the sink。But the water might actually back up a little bit。

 It's still falling down， it's going down， it's getting pulled down to zero。 it's draining。😡。

But it's like slowing down the charge enough that like。You can think of it like this。

 this is not how it works， but you can think of it like this Char is going down。

 all the electrons are going down， but they get slowed down a little bit and they start to build up and then goof up that way。

 okay where if this was connected directly to ground。

 they would never build up theyd go right down to ground。😡，But instead， they go down。

 they get slowed down and off， it backs up， and then it flows that way。

That's not actually how it works。But we can think of it like that。

 and that's going to be just fine for us understanding what's happening。So， when I hit run。

When I do this， what's going on？ Well， now。All of this turns into a one。 Why， well。

 the chart between ground and this resistor， even though it's one component。

 we could think of them as two。 They're one component in digital， though。😡。

The charge between ground and this resistor is zero。

But the resistor was able to back up enough charge that all of this became charged。😡，To be a one。

So there still is a zero here。But it's separated off by this current limiting resistor。图。

I turned it off， we disconnect the source， all the charge that was here gets pulled down to zero。

 maybe it takes a fraction of a second， but it does。讲。ho who。When I turn off。I've got that sink。

 right， and I kind of like put some paper towel in the bottom of the sink and I turn it on， right？😡。

The water goes down into the sink and it can overflow the sides of the sink。

 The overflowing is like what I'm getting here， and you can look at the sink and be like， wow。

 it's full of water。😡，There's a charge there。If I remove the wadding。It gets right back down， right。

 or no， let's not say I remove the one。 The waddinging still there。 The wadding is this resistor。

If I turn off the tap。The water will stop entering the basin。

And it'll eventually start to drain through the little wadding I put in the bottom of the drain。

 it will， it'll be slow， but it will。And eventually it'll go down to zero。

That's the intuition I want you to have。Okay， so the wadding is the resistor。

 The drain is actually ground。I turn it on， I turn on the tap so the water can flow turning on the tap is like me turning this on。

Water flows eventually built up and overflows the side， overflowing the side is theres output。😡。

I turn off the tap， eventually the water drains slowly， but it won't be overflowing it。😡。

It gets pulled down to empty。好。可。If hold on， I should be able to open。Discard just for the sake of。

Where shoot。 Where was。No， yes。site。Topics。诶。Transistors gates。

 Boolean opera transistor S switch open。 So here's the circuit。 Id like I have the screenshot up。

 This is the one actually from there。 It's the same that we just were playing with， right。

For those of you that are interested， if I go I can right click edit。And this is the。

 it's like a truth table where you it's like tab separated table。

The components need to be labeled for it to work， so we have switch A underscore means like subscript。

 switch A， switch out。If it's  zero， zero， if it's one， it's one。

That's all right if I toggle this circuit and make this a one and I don't see someone wrong so that you generally can define these unit tests on the functionality that you care about based on like truth tables。

 which is pretty。😡，Fre and handy。And if your circuit doesn't follow the truth table。

 then something's wrong， so you can have nice unit tests for all of your circuits。



![](img/4404ae441ce0209c13632f39cf5ac9fc_40.png)

Okay， transistor is a switch。 It's off， whatever。 when a positive， Okay， So what do I say。

 I want to make sure， okay， when no positive charge。

Is applied to the gate the transistor does not allow a signal to pass。

 The output of this current circuit is the state is therefore zero right， So yeah。

 now before like notice again。With this configuration， this is always on。

Remember the example were like， well， maybe this is0， zero， maybe this is a one fine， fair enough。

 and then this will allow whatever that charge is， but in this example， this was always one。😡。

Because it's connected directly to up， which means always one。😡，Okay， well， any last questions？



![](img/4404ae441ce0209c13632f39cf5ac9fc_42.png)

All right， we'll end here。