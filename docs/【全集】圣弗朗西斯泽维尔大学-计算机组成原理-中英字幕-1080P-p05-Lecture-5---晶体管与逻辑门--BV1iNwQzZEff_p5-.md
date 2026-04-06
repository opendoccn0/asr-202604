# 【全集】圣弗朗西斯泽维尔大学-计算机组成原理-中英字幕-1080P-p05-Lecture-5---晶体管与逻辑门--BV1iNwQzZEff_p5-

Okay， now we're really recording。Okay， so this is like where we left off， right？

A couple of things here to note。Like yes， I know in the lab。

 we did something where we connected an input toggle switch directly to an output。

 which when you turned it on， it turned on， when you turned it off， it turned off。

And that's effectively what this configuration is doing as well， but it feels like， well。

 there's a lot of extra steps， why？You'll see， it'll hopefully become very clear shortly why we're thinking about it like this。

😡，But。The key thing here is this part of the circuit and this part of the circuit are entirely separate。

I know that this part has an impact on this part， whether or not this is on or off。

 changes the state of this thing， but like if there's a charge here。

The charge on this line never goes anywhere down here。 It would be whatever is up here。This part。

And this part。Separate。Also， with this particular configuration， the value up here is always on。

 it's always one， and down here it's always zero。Well， really down here， it's always zero。

 And then when I turn this on， then the charge can go down， right。

 And we talked a little bit about like the necessity of that pull down resistor。

 how it's kind of like if we put some like wadding in the in the drain of a sink。You turn on the tap。

 The water still wants to flow down the drain， but it can overflow。

 The overflowing outside of the basin would be like。

The charge going down here and backing up and then flowing out to here。

But as soon as we turn off the faucet， the water will eventually just drain back down to0。

It happens really fast with like electricity。 but that's like the idea there。

Any questions about this。 I know it feels like it feels like we're just like， okay。

 you want to turn it on and off and you're using all of this stuff to do that。 Yeah， we'll see。

Really， it's to keep the inputs and the outputs separated。😡，Okay。All right。When it's not on。

 we could see in digital， like it visualizes this as like a bright green。When we turned it on。

 though， and even it even shows like kind of like the state of this transistor。

 it's like an open switch。And then when we turn it on and there is a charge。

 the state of the transistor changes such that it's a closed switch， Pret neat， right？And then。

We get the current out there。Questions， thoughts， concerns， or does this make perfect sense， this is。

 yeah， obviously I get it。All right。2。Now on to Log gateates。

With clever configurations of that basic idea of switches byguring like adding a few more and configuring them。

We can start to perform the logical operations that we care about specifically。

 I mean we can do all the ones we've defined so far。

 but you know we're going to start with our and or or and our not。

 and we're going to build these with these transistors just in clever configurations now warning。

There are more complex configurations that we could use to generate the gates we're about to talk about。

And if you use the textbook for the class， you will see these more complex configurations。

When I say more complex， I don't mean like they're overwhelmingly bad， no， no。There's more to them。

And you definitely are capable of understanding what they're doing just by looking at them and taking a moment to think。

 you'll figure it out。But we're not going to use these more complex configurations。

 The reason that the textbook uses them is because in practice。

 due to the physical limitations of how all of this stuff works， they kind of have to like。

 engineer these。These designs in such a way to make sure it works in reality。

But digital is working in an idealized world where some of these limitations don't exist。

 So we don't need to over engineerineer it。 We could， We could， but we don't need to。

 And so I'm not going to because it's just。It doesn't。 I。

 I don't feel it adds anything to the underlying idea of what we're doing， because like。

By using these simpler configurations， what do I say here， by using the simpler configurations。

 we're not losing anything。Because one， the abstract ideas are the same。😡，Okay。

The more complex configurations are only necessary because the physical properties are semiconductors。

 and for the most part， we're also not really going to be directly interacting with transistors in this course。

 only for this early part of the semester， are we going to be doing that。So。Yeah。

 we really don't need them， and if you're thinking like， okay。

The point of the course is how we can build computers with these basic Boolean operators。

Not how we build them with our physical things that are constrained by our physical reality。

That makes sense。 So we're not worried too much about that。

So we get we get to deal with like the simpler configurations。 And when I say simpler， I mean。

 like these are the idealized ones。 like this is what you would want to build。

 but we can't do it just this way because of reasons。 So we add this other stuff to it。

 We're going to be focusing on the ones that are like really the spirit of what we would want， okay。

Okay。All right， okay， just as a convention， I'm going to try to follow this， I might break it。

Going forward， words for Boolean operators and logic gates will be stylized to help designate what I'm like referring to。

 because sometimes it can be confusing if I'm saying like and and and or and or， you know。

 like it can be weird。So。I'm going to change type setting for words when referring to mathematical Booleying operators。

 so I'll be talking about like stylized and see how it's like emphasized like AND。

But when referring to logic gates， the word will be stylized like this and okay。In general。

 they like mean the same thing。 But you know， it'll help， I think， are we talking about a logic gate。

 Are we talking about a Boolean operation， or are we just using the regular old word and。Okay。

All right， and gates。Well before the end gate， let's think about what does and mean。 All right。

 I have two variables here that can take it on the value 0 is or1。

 so here's the four possible combinations of those values。Of A and B and what is and well。

 if we see 00， I should get a0。0，1， I should get a0，1，0， I should get a0 and one， one。

 I should get a1， so only when they're both on。Should I get a one？Okay。Now， before we jump down。

 take a moment and think about what we just saw with the transistors of switches。Okay， think of。

 take a moment and think， imagine。This a is a switch that can have a state 0 or 1。😡。

B is a switch that has a state0 or 1， only when they're both on。Should I see。Any output。

So think what should that look like？😡，All right， too many late people。

 this is the last warning you get， you show up more than five minutes late。

 you're getting show the door， you're not coming in here， okay？So。

Only when they're both on should I see some output。 So think about what we just saw。

 I'm going to go back to the original image。😡，Obviously， this is where， okay。

 I only have one switch like an A。 But imagine I had two switches。 What could I design。

That looks something kind of like this， using more transistors， obviously more inputs and whatnot。

 How could I design something like this to perform that operation that end。Take a moment and think。

Seriously， just think about it because I'm bet， you could figure this one out。Here's the thing。

 it's probably simpler than you think。Raise your hand if you have an idea。Two people really。

 I thought maybe more you would。 You're thinking too hard， probably。how about this？

Raise your hand if you're like， yeah， that's totally what I was thinking。Two people。

 two and a half people。Two and two hals people， okay。Right look at this and make it make sense。

 I do not think that anything here is making you take a logical leap。Is making you take a leap。

You definitely can understand this。😡，Like imagine I have water here。And they're both off。

any chart will water get down here？No。Imagine， in fact。

 let's think about this in terms of that short circuiting or that annihilator property。

 remember that annihilator， algebraic property？About like。With and。False and。I don't care it's false。

If this is off。Do I care if this is on or off， No， I mean， you could even see it like physically。

Right？So there's a charge here， it wants to go down here， think of it like water， waters up here。

 but this valve isn't open， the switch isn't on， so the water's just stuck， it won't flow。

I turned one of them on。Okay， water gets to here， but if this is still off。😡，It's stuck。

If this is off and this is on while it's still stuck up here。😡，But only when they're both on。

 only when both valves are opened， will the water go down， build up and then flow out。Right？

This should be very obvious to you， if not， we're going to have a hard time。Okay， I know you like。

 oh， transistors are a new idea。Just think of them as the more abstract idea of it's a switch。佢。

All right。So what do I say here with two transistors in series。

 this is what we call it when you put things in series， or like in the same line。Okay。

 they're in a series。Both need to be on for the signal to travel through to the output。

 series means one after the other along the same conductor， conductor， meaning wire。

In a series circuit， the signal can only travel along a single conductor。

If either the switches or both are off， the signal obviously cannot possibly travel to the output。

 both need to be on， right？This beautifully corresponds with and。Do we agree？Good。

 and we call this circuit。In and gate。Now， one thing to note here that is， I think。

 an important observation。 It might not be obvious why it's important right now。

But it is an important observation。😡，Notice that and like I said before。😡，These signals。

Are isolated from these signals。From this signal on this side， okay。

When I have an and gate and I have like， okay， input， input。😡，And there's an output。

The charge of this output。Is not from these charges。

 it's caused by those charges because those charges turn on the gates。But ultimately。

 the charge that gets outputted came from up here。😡，Okay。Similarly， if these gates are off。

 the fact that there's no charge here has nothing to do with the fact that there's no charge on here。

 I mean it does in the sense that the gates are off。But it's the fact that it's connected to ground。

 It's sunk to ground on this side， through the pulldown resistor。Okay。

The transistors are like the charges on the gate part of the transistor are isolated from the charge from the source to the drain。

Cool， happy， sad， angry， yes。If there's no power from the source。The two。And it would still be。

 It would allow whatever charges up here could be a 0 to pass through。 I mean， whatever。

 if there was no charge up here， you're absolutely right。A lot of people tend to like think。

I'll come back to this very， very shortly。Okay， okay。AYes， and I did mention this last time。

 but I'll mention it again， you'll notice that in many most of the circuits I show you and provide to you。

 there will be a test component。And it allows us to create unit tests for the circus to help ensure correctness。

 although the unit tests get more complex and express of a simple form of unit tests for digital art truth tables。

 most of them are going to be effectively truth tables。Below is unit test for the end circuit。

 which is a true table defining how the circuit should behave。By how Booleian and works。

So like if I right clicked on this test。I'd get a box like this and I can say like edit。

 and this is the truth table and A。Like it works on the labels， if I don't have a labeled input。

 it ignores it。And B。And， and O， A， B， and O for out， whatever。 You'll notice like underscore A。

 that's common math like。That means like subscript， right， and that's how， I mean， look。

See it's like test underscore and underscore test and lower that's that， right， So it's kind of neat。

Anyways， so what's this true table。 Well， if they're both off0，0， we should get a 0，0，1。

 we should get a 0，1，0， we should get a 0。 If they're both on， we should get a one， right。

 So these circuits will。They're， they're tested。 right， If I design the circuit wrong。

 but I know how it's supposed to operate as defined by the unit test。And I run the circuit。

 and the circuit doesn't match the unit test。 Something's wrong。

 Maybe I made a mistake with my unit test， or maybe there's a bug in my circuit。

 I found a huge bug yesterday。Oh man， in my big circuit design for the whole computer that we're working towards。

 and now I have to go back and fix everything。 it's going to be a nightmare。

But it's because I didn't test well enough。Foolish me。So be aware that's what these are。

 and you'll see them and you should look at them， and you should write them for yourself anyways。

Okay。Booolean operators are used so extensively that we're going to form。An abstraction level， okay。

If I'm drawing。If I want to draw for a circuit diagram， the and gate， I'm not drawing this。

 I'm not going to draw that。😡，Because， okay， look， it's not that complicated。😡。

But when we're building like digital circuits like this， we might be drawing a lot of an gates。

So I'm not going to want to draw all of that。😡，Instead， what I draw is。That。

It's got inputs and an output。 that means and。If I see0，0， I get a0。1，0，0，1， I get a0 if I see 1，1。

 I get a one。So this is our first layer of abstraction。😡，On the like circuitry side。

And it's just these two transistors in series。 That's what it is physically。

But we're going to draw it like this because that just saves us a lot of time。Okay。

Boleing operators are used extensively within computer architecture。

 we have special symbol for them below our two images for the symbol， for an an gate。

 the first images， it's just the an gate symbol， and this here shows you like how I would configure it to match what we just saw okay。

Notice。So what's included here？😡，The and A， the and B and the output。

 So the two inputs and the output。 So the symbol must mean everything else。

It must mean like all this stuff。😡，This is in this symbol， I don't see anything connected to ground。

 That's fine。 I don't see anything connected to a charge。 That's fine。 We know they're there。

 but it doesn't matter for our needs。And often students， when learning this stuff for the first time。

 they lose sense that like if this is on and this is on。

 if I have a charge coming in and a charge coming in and they're both on。

And I have a charge going out。It might feel like。Okay， so like these charges go out here， no。

 they don't， these charges controlled whether a charge that， you know kind of did really。

Come from somewhere else， goes out。This is not like。If you don't understand this。

 you're in big trouble， but it's important because it does come up。

And we'll see examples of this soon about why it's important。😡。

But note that the charge that comes out of this， although is ultimately like caused by this。

 like this impacts whether or not the charge comes out。

 the actual source of that charge is from somewhere else。Okay。We don't draw the that and that。

 And it's funny because I think you asked me like yesterday。

 like are they always connected to ground。 No， we very quickly stopped drawing ground。Okay。Cool。

 so this part here， to be clear， this part here。Is the match to like this？Okay。These are equivalent。

Any questions about what we see here for and？All right， like I said。

 this is the first major layer of abstraction that will be seen through the course instead of thinking of logic gates in terms of their whole schematics with transistors。

 they represented it as a single symbol because obviously I'm not going to draw everything out。

You can think of this as like this is now。If we're writing code， this is a function。

That means the transistors。But we've like now created a layer of abstraction with a function。Okay。

Okay。We now， like and I want to make sure you have an appreciation for what we just did。

We have created。I'm willing to bet you can guess we're about to learn how to make or and how to make not。

 right， but we just。Implemented physically， we could physically implement。

 I realize this is images on a screen and we're doing in a simulator。

 but this is all based on what we do in real life。 we can physically implement and。😡，Orgate。Well。

Here is what the or truth table looks like， 0，0， we get a 0。

 but if either of them are on and both of them are on， we get the one output。😡，Now。

Here was the an gate。😡，I'm going to give you a minute。Think。Long and hard。If that's the an gate。

How could I make an orig gate？Right。Going back to the truth table too。

How could I configure transistors， We're talking about transistors again。

I know we just took a level up， but now we go to or， we start back with transistors。

 think with transistors， how could I configure them to do or？😡，Just think about。

 I don't want an answer right now。 Just take a moment and think。Raise your hand if you have an idea。

 you don't， I'm not asking if you have an idea that your 100% insure is correct。 I'm asking。

 do you have an idea， be bold， Raise your hand， Come on， come on。Everybody， except you two。 Come on。

 You've got an idea。 You have no idea。Well。Is this what you kind of thought？So， so， yeah。

 maybe close enough。Yeah， no， okay， when I say to be clear， what I ask is like。

 is this what you want， the actual like physical， exact layouts don't matter。

 What matters is I have a transistor， I have like a breaking line。

And there's a transistor in each controlled by switch each。That's what's important here。

 The fact that it was designed and drawn exactly like this， it's not important。 Okay。

 What's important is that it breaks。And we have the transistors in separate lines。

If the previous circuit。Was called a series。 if things were in series。

 Does anyone know what we call this？Parallel。Raise your hand if youre like， yeah。

 I heard that word before， Yeah， these are it's parallel， they're in parallel。

Let's think about that intuition again。I've got water， both of these switches are off。

Can water flow down to here？No， meaning that this is zero because it gets pulled down through the sink。

 There's a sink。No waters on。 If there was any water left in the sink， It's drained out slowly。

 There's nothing in that sink。If I turn either of these taps on。If this one gets turned on all right。

 the water goes down there and then fills up and goes。If this one's off， but this one's on。

 all right， the water flows this way fills up and then goes。If both of them are on， whatever。

 it doesn't matter they go。😡，That's or。This configuration。

When talking about circuits series and parallel， they're like the flip side of each other， right。

 So it's there's almost like this like natural。Like aesthetic。 I don't know how else to describe it。

 It's almost like you've got this and operation。 And it's almost like， there's like。

 almost like a beauty for lack a better term of how or like， you know， the other one。😊，And an or or。

Is like that other design I don't know， there's something about it to me that's just kind of nice。

So that's or A， B in the output。You might think， well， if both are on is more going to float， no。

's just， it doesn't matter， it's on or it's off whatever。😡，그。

There's still a maximum throughput we can have because of the diameter of the pipes， whatever。😡。

Questions about this， thoughts， concerns。Again。The charges on here。

 although impact whether or not the stuff can flow from the source to the drain。

The actual charge from the outputs ultimately from there。😡，By the way， when drawing this。

 like it would have been entirely possible to not have these connect right here。

 I could have had two separate lines that go to the power。 it doesn't really matter。

 I just had the one。Yeah。Did two separate wines。ExNo， it would not。 They would still。

 they're both usually what it， no， it wouldn't be exclusive or exclusive or is a little bit more。

Annoying， but I'll make you do it on an assignment or something， so you'll have fun on that。No， I。

 it， it wouldn't be。 You would assume that the charges would be the same on them anyways。

 And often you would even assume that， okay， I drew them separately。

 But let's assume they all come from the same source。 It's just kind of like a design thing。

 interestingest question， though。Other questions？So now is the time to ask。

Like when you look at this， I hope this like this is the simple。

 this is like the lowest level of simple， when I say simple， I don't mean trivial。😡。

Don't get it twisted。 Okay， simpleple is not the opposite。 S is like the opposite of complex。

 but again， complex doesn't necessarily mean like challenging or it's just like it it's complex。

 but there might be a lot of order to it。So it's simple， not necessarily trivial。

 but there's nothing wild going on here，😡，Be any different if you have the output。Before they too。

The two wire kind of。Before they met up here， No， I wouldn't know because it would still flow out that way。

 It It wouldn't interesting question。 I'm going to restate this question because it is an interesting question I drew the output like here。

But what happens if what if I actually connected it to here？😡，Right？Would that matter， no？😡。

Because as far as it's concerned right here， although it branches， this is all one conductor。

 it's all like the same if there's the charge of like five volts here。

 it'll also be here and here and here， assuming no resistance， but the charge should be the same。

 the charge would be different on this side of the resistor。

But the charge on this side is it's the same no matter where it is。Interesting question， though。

 very interesting question。You could also just one sec。

 You could also like think of it like the water example， too。

 if this was over here and the water was coming down here and it just kept filling up。

 it would eventually like fill up both sides and go out。I mean。

 unless there was like a vacuum where the water or the air pressure couldn't go and let's assume no let's not bend this analogy too hard。

 yeah。你 one是。No， they don't， that's entirely I like that's all that matters is that wherever this is。

Hopefully that's clear to people all that matters is wherever this switch is。

It could be over there for all eye care as long as its wire comes and connects to here， I'm happy。

Yeah， and digital will be happy as well。 Good question， though， these are things that you kind of。

You'll kind of figure out once you play with digital what's required and what's not。

 but good question。Any of these circuits？If you've forked the repo。They're already in here。

 but you can go download these circuits directly from the GitHub page。

 like I'll show you in one moment。嗯。Where's lot logic？1，2 d is to functional note。Transistors， gates。

 transistors。Operations with。 Okay， maybe this is what I want。 Yes， okay， it's all in one。

So here we go， here's our， oh no， don't look at the other one。No， no， no， Don't look。Don't spoil it。

Oh no， come on。嗯。So for fun。Let's move it over here。And。Move this one there。It's fine， yeah， cool。

And if we go to the Gitthub page。Which is linked right at the mean， right at the top。Its a website。



![](img/3c62d5b9eab47be25e4694d568ea9443_1.png)

This is the GitHub repo， this is the repo that builds this whole course。If you go into like， okay。

 site。And this is the same file system， like file folder layout I had that I was just navigating。

 by the way， it's not the same， it's the same thing it's because I'm navigating it just in my browser versus in this browser。

Topics， and that was transistors gates。And。Bllian operators with transistors， this is， I mean。

 if I click on it， it's just going to be a bunch of like markdown that doesn't make sense。

 but if you open this up in digital you would see what we just saw so they're all available there there's a lot of these things that you could just get from the course website。

By the way， assignment1 will be out soon I'm going to try to get it up today。

 If not I'll have it out for you on Monday。 The first assignments not going to be like as I haven't made it yet。

 but I I don't envision the first assignment to be a big one。Raise your hand if you've had me before。

Okay， so this， if you've had me before， you know how。

I like big assignments right that take you at least like 10 hours to do， right？

I I'm sorry to disappoint you。 I think that these assignments probably won't take you nearly that long。

 I don't know， I'm wrong。 This is the first time I'm teaching the course like this。

 I could be way off。 I just， I don't think they're going to be like that。嗯。But do note like。

Oh and because of it， for this first assignment， I usually like to give people two weeks for assignments。

 but because of the scale of these assignments， I'm probably going to give you one week for this one。

 but we'll see。I have to get it made first to really know what it is。

What else do I want to say about it？啊啊。On some of them， I might be like， okay。

Make and with transistors。 Yeah， you can go download it from the course website and implement。 But。

 you know。There's like five components。 Just build it。 Okay， what else this first assignment stuff。

 you could have like two main parts。 One part's gonna be more of like a。

One part's going to be in digital。 The other part's not going to be in digital。

 It's going to be things like playing around with Booleing our binary numbers a little bit。

 All your submissions， though， need to be like。Done on a computer。

 so no like handwritten submissions。And they need to be submitted as PDFs。So if you're like。

 but I don't I use Microsoft Word， that's fine。 Sa it as a PDF。 You can do that。

 And if you can't print it as a PDF， fine， you can do that。Also。

 you have to use proper math type setting， though， too。 if you don't know how to do that。

 take two minutes and figure it out。 and you'll do yourself a favor by doing that。

 You'll do yourself a favor in that。 It'll get marked if you do。 You won't， if you don't。

 And also because it's just。It'll be handy for you in general。But these details will come out later。

 I haven't made the assignment yet really， I'm only getting some ideas down at this stage。 Anyways。

 back to course content， Any questions about that real quick。



![](img/3c62d5b9eab47be25e4694d568ea9443_3.png)

Alright， here。All right， and what would not look like， oh wait， hold on， and then so there's R。

And they're in parallel。I just want to make sure I'm not missing anything with two transistors in parallel either would need to be on for the signal to travel through either or both。

Parallel meaning transistors are separated， and they're like in parallel。

 they're going beside each other。 They don't literally need to be parallel fine， but you know。

 the fact is they're not in series， not in series is parallel。In parallel circuits。

 the see can travel on each of the separate lines， and below is the symbol we draw for or。Okay。

This is and。That's or。Okay。I know that one looks nicer whatever， just good enough， okay。

 what matters is this part。😡，The shape of this。Okay。Okay， okay。Now。Both and an or。Had two inputs。

 right， So when we think of the transistors。How the transistors are laid out。We had two inputs。

 but not is a unary operator， it works on one input。😡，So I only really have one switch。

One toggle on off， on off， right？So。IfWe think of not。If a is0， not a is1。 If a is1， not a is0。

 right， So there's no two。 I only have one。But how on earth？Could I do？Not。

With transistors in the same way。Like I did or and end， but how can I do that with transistors？

Take a few seconds。 I'll give you a minute and think， think about it。Try to get an idea down。

 if you want to sketch it on paper by all means you don't have to hand it or anything and just think about it。

You may have saw it already in the example I showed， but whatever， there are a couple of ways。Well。

 first and foremost， how many ways are there to solve a problem？Come on。

 I'm looking for a precise answer。Pdon and infinite， right， So okay， fun， fair enough， fun。 Now。

 some of those are going to be better than others。 Like those ans and or's that I showed you are fairly。

 Those are nice， simple， clean ones， right， but we could do it other ways。😊，With not。

 I would say there's two like obvious ways to do not， obvious is you know in the eye of the beholder。

 but one of which I'm going to say we really don't want to use， we could。

 but we're not going to for our purposes now， but take a moment， think about it。I mean。

 right now to raise your hand if you've got an idea。😡，Okay， take a moment and think。

 oh I want everyone to have an idea in their head， you don't need to be right。

 I want you to be right， you don't need to be， but think how could that look？😡。

So raise your hand now if you're like， okay， I've got an idea。Now。

 one way we could do this is remember how I was talking about N and P channel transistors。Where N。

 that's the one we've been using， where if you have a charge， it allows the stuff to flow。😡。

So why don't we just switch it to the other one， The P channel， where if I don't have a charge。

 then it flows。 And if I do have a charge， it turns off。 And that's entirely fine。

 Raise your hand if you're like， that's what I was thinking。 Okay， good， good job， good job。 Now。

 we don't want to use that one， though。We can。 There's nothing wrong with it。

 but let's all stick with just N channel transistors， I like them a little better。

 so how can we do that？And this one。I'm going to warn you actually。

You might look at what I'm about to show you and think to yourself。😡，Yeah。

 that's kind of what I was expecting fine， whatever， or you might look at it and be like。

 that feels a little bit more complex than I anticipated。This is all new ideas。

 so you're both right in that case， but what does it look like， Well， here's how we can do it。

Take a moment and look at this and try to make sense。Like， what's going on？Because it is a weird one。

 because it's definitely like a little different from what we saw before。

Apparently the output is before the gate， what？Yeah。嗯。So what's going on here？When this gate is off。

 so first of all， that's another end channel transistor， meaning only when there's a positive charge。

 does this turn on？ButThink of it like this when this is off。The water can't flow。😡，嗯。

Backs up and flows that way。Right。But as soon as we turn it off， it's like we open the plug。

 we open the drain。And the water goes straight to ground。And because it's going straight to ground。

 it cannot back up and flow up， it just gets straight， it gets sunk straight to ground。

So it's kind of like pulling out the world from underneath and just falls。That's what's happening。O。

Now， this here is not using a pull down resistor， who wants to guess what we call that configuration。

 it's not pulled down。Pull up。why pull up， well， it's kind of the same idea， first of all。

 we need to have a resistor。But also。When this is closed。

This whole thing gets pulled up to be fully charged。But as soon as this is connected to ground。

 this connects to this。Meaning this becomes like one wire， there's a transistor there。

 but it's connected。 So this is one wire， and the whole charge on this side of the resistor gets sunk immediately to 0。

This on the other side of the transistor， it has the charge。😡，Okay。

Having a complete understanding of this resistor charge。It's not really， really， really， really。

 really， really， really important。 What is important is just being aware like， okay， it's connected。

 okay， the transistor the resistor kind of like blocks the charge。That's kind of a bad way to put it。

 But I think we're okay with that goal。So how do we draw？Okay okay。

 notice how the output on the is on the source end of the transistor。

 This is because the output should be one when the gate is off。 I just looked at the projector。

 and now I can't see anything。 Oh my goodness。This is because the output should be one when the gate is off。

 but as soon as the gate is on， the output becomes0。If it's unclear。

 think of this when the transistor is off， the signal from the voltage source through the resistor is connected to the output。

When the transistor is on， the output would be effectively directly connected to ground。

 sinking the signal to zero。Okay。And then I've got the example of a， if still unclear。

 consider a plugged sync with the faucet running that is overflowing。😡，Here， though。

 the plug in previous examples。When we were talking about and and ore， the sink was never plugged。

 We had like padding in the drain。 that was the pulled down resistor。

 Now think the paddings in the faucet， okay。Weturn it on。And the sink fills up， you know， slowly。

 but it fills up。And it's overflowing to the output。But the rate in which the charge。

 like the water is filling up the sink， is not that high。I turn on the transistor。

 I open up the plug， I open the drain， open that valve， and the water can flow。

 and the rate in which the charge is coming through that transistor。😡。

Is too slow such that like the water still drains out of the sink。That's like the intuition there。

If someone removes the plug from the drain， the water can flow through the drain and stop overflowing。

 This would be like what happens when the transistors turned on。 And then here's the other。

 How could this configuration if we used a P channel instead of an n channel。

 Well we already kind of talked about that below is how we draw a knot gate。 Now。

 I will show you something that's kind of annoying。😊，Annoying is not the right word， but。

If we were to show like a knot gate。Here's not for some weird reason， and I don't know why。

The not gate。In digital。The default， if you go in here is the not wide shape， this is the wide shape。

 this is the normal thing here。Is this triangle？With the circle now。Really。😮，So okay。

 that's a not gate， right？😡，If this is0， the output of this is one。😡，But remember。

The source of the charge that's being output is not this。I mean， obviously， this is zero。

It's from some voltage source， some else， right， right， because remember， this is connected。

In some way itself， we just don't draw it。😡，For simplicity。Now， one thing to note here is。

Really you're like okay， this is a knot gate Well really， really， I mean， really but not really。

 but really but not really， it's the circle that's like the knot。

 the circle means not the triangle really means like a driver or a buffer or something and can they don't have any functional meaning a lot in some cases。

 but to draw a knot so things don't get like messed up we just throw it through some like driver with a zero whatever。

 it doesn't matter so much point is the circle is like not a lot of the times and we'll see that pop up as we go。

Any last questions before we wrap up for today？

![](img/3c62d5b9eab47be25e4694d568ea9443_5.png)

All right， I'll see you all later， have a wonderful weekend。

