# 【全集】圣弗朗西斯泽维尔大学-计算机组成原理-中英字幕-1080P-p01-Lecture-1---数制--BV1iNwQzZEff_p1-

So。There is only。Really one required special resource for the course you've all seen it in the lab yesterday。

 it's digital。And digital is that simulator that we use to simulate the digital circuitcus we're going to be playing with。

Like I was saying yesterday in lab， it's an idealized I start recording。Yes。

 it's an idealized simulator in that it。In that， it won't。It doesn't include。

Some of the physical limitations that we would have in real life。But it。But it's。

That's not to say like。That's by design。 We don't want those limitations that we would have in real life。

 Theyre pain that we have to deal with as a consequence of how we build things like transistors。

 It's a property of the wires。That cause these weird issues in real life。

 but in digital we don't have to deal with those things， which is nice。

 There will be some things that digital does do as in terms of like a limitation in terms of like delays for how long transistors take to like flip or something。

 but that's kind of important for this type of stuff。In general， though。

 it's a very idealized simulator in a very good way。 We like that。

 It's not like it was implemented lazily。 It was implemented going like， yeah。

 we don't want these limitations。 We want to have like the theoretical build of all that stuff。

And here is a screenshot of part of a working Tring complete computer， it's just a screenshot。嗯。This。

 like our goal this semester is we are going to be working towards building an 8 bit computer and。

We aren't going to build our computer like this， like we were talking yesterday。

 this is actually using IC chips， although they're represented a little bit differently。

 but these boxes are like integrated circuit chips which have things like registers in them or and gates and stuff that we are going to be learning about。

For us， though， we're going to be explicitly putting in like the registers and you'll see we're going to have a better representation of the computer as we go。

 I was doing this kind of like a verbose way deliberately as if it was being physically built。

 but we're going to be taking advantage of all the tools and abstraction we have within digital in a nice way。

This course does have several recommended supplementary resources。

None of them are required but will give you a lot of additional practice and if you were to go through these resources。

 like you're going to be an expert in this content pretty quickly。AtThe end of each topic。

 although this isn't true yet， a lot of them are only the early topics have this。

 Can I get you to move your bag only because I know I'm going to trip over it。

I can't stand still when I lecture， so I need to pace。TheWhat was I saying yeah。

 at the end of each topic I might have like some recommended readings or like things to do。

 maybe watch a YouTube video or something that gives a little bit more detail on something to come or something we just talked about。

That's only there as of right now， like that's the plan for the course in the end。😡，As of right now。

 only the first few topics have that right now， if you go later in the course， you're like TBBD， TBD。

 TBD， Yeah I know。It's just， I have it like that for now。And okay。

 this course content is all available on GitHub like I already showed you if you go to that link。

Right here。All of this is all of the course content I have for the course， if it will load。

And it's basically a giant folder stored on GitHub that contains everything you need for generating all the course content。

 This includes things like some of the digital files that we're playing around with and all of like the source for generating some there's some scripts in there。

 but all the stuff for generating the actual website it's all here。😡。



![](img/db74341b9e59341955d4db68d00c1ff9_1.png)

![](img/db74341b9e59341955d4db68d00c1ff9_2.png)

It's entirely possible if you see a typo， you can go edit the typo and submit something on Github to fix the typo。

 If you think something can be explained better， I would encourage you to explain it and put it on Github。

 and then we can incorporate into the course。 Like Im， I very much encourage this。😊。

There is like a little readme down here， just have a look at the readme。But yeah。The textbook。

 part of me， the textbook。Is introductiontro computing systems from bits and gates to C and C plus plus and beyond this textbook。

 The contents of this course won't cover the entirety of the textbook。

 There's gonna to be a bunch of content in this course that's like outside what's in the textbook。

 but the textbook starts with like where we're starting in the course。

 but ends with like programming in C and C plus+ We're not going to get to there intentionally。

 we're not going to get to there。 So the textbook is like very like it's got a lot more content than we would need。

 But overall， it's pretty good textbook。There's also a there's this guy named Ben Eter。

He's got a series like he's got a lot of YouTube videos with a shockingly large number of views for content like this。

 Like we're talking like millions， which is weird because it's like millions of people are watching videos on how to build computers like this。

 And yeah， they are。 He's got a playlist on building a full 8 bit computer on breadboards。

 which is like the one I have in my office。 If you， if you ever see it。Here's a picture of it。

 But you can watch his videos。 I mean， it would take time to go through the videos。

 but he is phenomenal。 He's really good at explaining things。

 And it's just kind of cool to see him talk about these things， which is really neat。

 And here is a picture of like the breadboard computer I have in my， in my office。 technically。

 this computers not complete。 It's not Turing complete yet。 I have like one last thing I have to do。

😊，And I've just， it's been sitting there on my to do list for like two years。

 And I maybe three years now，4 man， that was like 2020。Yeah， I should probably finish it。

 but anyways， it's a breadboard computer and it can do a lot of stuff。

 It's just not turning complete yet， which is a whole thing。

Raise your hand if you know what Tring Comp means。😡，Yeah， that's fine。

 you don't have to at this stage， it's fine。It's not。

It there it has a limitation in what it can compute that， like your computers don't have。Now。

 when I say limitation， obviously this computer is limited in that like， it's built on breadboards。

 Those are called breadboards， by the way。Those little boards with holes in them。It's built on that。

 And it's only 8 bit。' an 8 bit bus。 These are all things we're gonna be learning about this course。

 So obviously， it's constrained in that way。 But when it is turningcomple。

 it technically can compute。Within its constraints of like bit size。

Like the stuff that it could compute is like the same that like your computers can compute。

 although it's constrained to only 8 bits。 there's what that means might be hard to understand at this stage。

 And that's fine。 And that's something we're gonna to work towards。All right， and here's a weird one。

😊，Another piece ofary information or supplementary resource I would recommend for this game is a game you can buy on steam called Turing Complete。

And you actually start with things like what we're talking about。 you don't start with transistors。

 In this game， you start immediately with logic gates。

 but we're going to be covering logic gates pretty soon in the course。

And you work to building a far more complex computer than we're going to build in our course in our simulator。

 And this is a game。 It's a fun game that you can play。😊。

It's annoyingly not as cheap as you would want it to be。 It's not expensive。

 But I remember being like， really， I think I can't remember how much it is。

 Someone look it up on steam real quick。 Actually， it might be linked right here。Let's see。

The Internets being really slow today。Do you see you're looking it up？See if you can beat me。

Probably well， cause I don't know what's going on here。we'll see。Like。

 I'm legitimately recommending you buy this game when you play it。 If you do。

 you'll be a wizard in this course。

![](img/db74341b9e59341955d4db68d00c1ff9_4.png)

Alright， what do we have。It's a 23。I'm annoyed if this was like 8 bucks， you'd be a fool not to bite。

 but I get it， you look it's 23 and you're like，h。It's pretty good。 I。

 I had a blast with it and you'll learn so much。 You'll learn way more stuff than like what we will cover。

 But it's a phenomenal game。 And if you do buy it and you work through it。

 like this course will be a singe for you， I bet。😊。

We will be covering some of the nuance that this game won't get into because some of the nuances kind of like。

It doesn't fit well into a game。But， yeah。Yeah， and you do incrementally work towards building a touring complete computer。

 In fact， you actually make。Different terrain complete computers。 You make one。

 and then you make a more advanced one with a little bit more bells and whistles on it。

 technicalically， it's not more powerful than the other one， of course。😀Ha。😊，Like two seconds ago。

 I closed it。嗯。What was I saying yeah。And you， like。

 you start programming it with like assembly code。 And like， you end up like making a game in it。

 And that runs on your simulated computer。 It's pretty cool。😊，Okay。All right。

 any questions at all about anything。 This is all still like intro stuff。Because you're too late。

Or this is it。 This is the one day people are allowed to be late。

 Next time I'm closing the door and you're not getting in。When the class starts， it starts。

 that's it。So。Yeah， Turing completes good game。 Yeah， so any， any questions about any of this。

It's just intro stuff。Okay， so I lied to you yesterday。

I said that we were gonna be covering the transistors and why it needs to be。

 those gates need to be connected to like power。 I lied。 You'll see that in a couple of topics。 I。

 I jumped the gun。 I thought we were hitting it earlier than we are。



![](img/db74341b9e59341955d4db68d00c1ff9_6.png)

For next time， a couple of things， get your computer set up for the course。Like， like that， like。

 get digital and whatnot。 I recommend starting to watch like like go watch that YouTube video。

 I don't know how long it is， but it's not too long。 Pretty good YouTube video。If you get that game。

 play that level。You'll have fun。 It's the first one。 You'll have fun。And if you play it。

 you might have a hard time not playing the next one， but maybe don't jump too hard。

 otherwise the course will get boring。And read chapter one of your text。

 That would be like my recommendation。Going forward。Any questions？It's fine if you have no questions。

 but。In general， you got to be asking questions， right because it gets so boring just talking that you。

 If you have a question， ask a question， of course。 Oh， there we go。 If you have a question。

 ask a question。 And chances are， if I'm explaining something and it's unclear to you。

 ask the question because it's probably unclear to everybody else in the room， too。

 So be the hero everybody needs。

![](img/db74341b9e59341955d4db68d00c1ff9_8.png)

And ask me so I can explain it better。 And like I was telling you last time， I like。

 this is brand new content I've made。😊，So if something's unclear。

 you got to let me know by asking for more clarity。

 and then that lets me know how to improve the content。😡。

Just smiling and nodding doesn't do anybody any good。 Okay， it doesn't do you any good。

 It doesn't do any other student any good， And it doesn't do me any good。

 And it doesn't do future students any good。 Ask， ask， ask， ask， ask， ask。 Okay。

 I know that last thing was like intro。 There was no real content there。 But I'm just in general。

 Okay， cool。😊，Any questions？Alright。

![](img/db74341b9e59341955d4db68d00c1ff9_10.png)

All right。First， we're going to talk a little bit about numbers， but。

I want to make sure- so first of all， raise your hand if you know how to count to 10。Great。

 you know what's funny unless you've had me before， though。

 where I've kind of gone over this with you。Despite knowing how to count to 10。

 you might not really know what you're doing when you're counting to 10。It's a weird thing。

Because of course， you know how to count。But you probably haven't really thought about what you're doing。

 In fact， when you learned to count， you probably learned in a way where you just memorized what to do。

 and you never really learned about the underlying process that was going on with counting。

Which sounds ridiculous。But we're going to talk about it。 And we're going to see that counting。

Regardless of what number base you're in， which is what we're talking about。

 I'm going to explain this， works the same way。😡，Just we have different limitations or less limitations。

 depending on how you want to look at it。Another thing I want to emphasize is in this topic。

 we're going to be working towards binary。😡，But， you know， binaries，01，0，1，0，1。

 Oh that means the number， whatever， right， But we got to be very careful， very， very， very， very。

 very careful。 And I'm warning you this。Because I know you're going to fall for it。

 despite me warning you。And it's a weird idea。The pattern， 01，01， who can tell me what it means。😡，No。

 you're wrong。If that came off too rude， that was not my intention。

So tell me why you said it was a five。10，0 is four binary。See， you see， see， you， you， you。

 you fell for the classic mistake。 The the leading zeroes don't matter。

So let let me show you what I mean， right。If you don't know binary， that's fine， okay， 01，01。

 and you said， well， that's four。Five， part of me。I know why you said that， but you're wrong。

And the reason is， I never said that was a binary number。I said， tell me what the pattern means。

It's a pattern， that's all it is。That is an encoding。😡，Presumably。

 it's an encoding of information in the same way， like if I write this。

And if it feels like what I'm about to do， if the explanation that is to follow sounds like I'm trying really hard to be like philosophical。

 I'm not， this is an important concept and I'm not like like yo dude， that's not what this is。😡。

What is that。Three letters， correct。But does it have a meaning？非得。you know what。

 you're raising a very good point。Now， that's the point I'm trying to make here， 0，1，0，1。

 What does it mean， I don't know。 That is an encoding of information， presumably。😡。

In order to decode that information， think of it like a function， right， I've got info。

Can you see that really reasonably well back there， yeah。It goes into something。

And it gives me an encoding。This would we call like an encoder。😡。

It takes some information and puts it， it changes it somehow and encodes it somehow。

This is the word cat。😡，I encoded it。Like， what does it mean， Well， it means a cat。Right？All right。

 little Pat。I don't know。です。It' making it worse， whatever。 It's a cat， right， What is that。

 That's a cat。 that I've， I've encoded。's， I don't know what that is。 Let's just leave it alone。

You know， they have their little triangle noses， right， tails thing the back。There you go， thank you。

So maybe it looks like a mouse， let's pretend it's a cat。They both like， well， what does this mean。

 Well， it's a picture of a cat。 It's a cat。 What is this。 Well， it's， it's a cat， right， Like。

 they're both like encodings of cats。 But I use like a different encoding。 One is a word to mean cat。

 One is a picture to mean cat。But I've encoded information in my head when I'm thinking of a cat。

 What do I， I mean， look， we can play this game for a while。 What am I picturing。

 I'm picturing a cat， Okay， really， I just have like signals in my brain that mean cat。 But like。

 I've got something。 And I want to communicate this idea to you。 So how do I do it， Well。

 I can encode that information。😊，I have information in my head， I'm thinking of a cat。

 and I want everyone in this room to think of a cat。 so how can I do that Well。

 I have information in my brain。😡，And I want to put that information into your brains。

 So how do I do it， I encode that information through sound cat， you hear it， you decode it。

 you think cat。 and now you're thinking of a cat。 Okay， There was an encoding of information。

 It changed its like shape。😡，It got to you and you unchanged the shape back to cat。Okay。

I encoded it with sound。 I encoded it with a picture。 I encoded it with letters。 Okay。

 you have a question。 I to add on。 I guess it also sort of depends。

On the fact that we also have the common knowledgeable。 Yes， you have a pro， you have an a bit like。

 you can decode it， right， It's possible that someone that doesn't know English。

 they'd be like cat I， right， And that Well， that's a decoding issue。 really， that's it。

But I've encoded information three different ways。But， like。Maybe this is an acronym。

Maybe CAT T stands for something， right？Meaning， this encoding might have different meanings。

 depending on how I'm to decode it。Okay， what information did I encode？

And how do I decode that information， What information is this and how do I decode it。

 You said it's the number 4。5， I keep doing that。 Why' you doing， right。

 We're going learn why it's 5。 if it's not clear to you， that's fine。But it's an encoding。0，1，0，1。

 yeah。If it's a number， if that isn' a representation of a number， it's 5。But it might not mean that。

So disasociate。These patterns from numbers。😡，Now。Despite that， what I just said。

It is very common for me to say， think of the binary pattern five。😡，Right？And you're like， okay。

 well， that's 01，01， right？But I might not really mean that， like， okay， that means the number 5。

 I just say5 as an easy way to say。What the pattern is。We'll see as we go。

 The point I'm making is that's not necessarily number。 it's just a pattern。

 And what does that pattern mean， it depends。Okay。That's the point I'm making。And if you're like。

 okay， yeah， great， big hand wavy， all meaning， what is the meaning of things， Yeah。

 that's what I'm talking about right now。Because that's going to be a common thing。

 And the best part is， when we're designing our computer， we get to invent the meaning of things。

Which is pretty cool。Anyways。Deimal。You're used to using decimal base 10 numbers。 Okay。

 How many different symbols do we have in base 10， I'll give you a hint。 base 10。 How many，10。

 Why you're like， well， there's only 9。 No， no， don't forget，0。0 is important。We have zero， one， two。

 three， four，5， six，7， eight nine， 10 different things， right？What's neat about integers。

 if you didn't know this， is they have an intrinsic ordering to them。When I say intrinsic。

 I mean it's like a property of themselves。😡，There's an ordering， zero comes before one。

 which comes before two， which comes before3 and so on， right there's an order。😡。

And you all know this order。 You've all known this order since you were this tall， right。

 There's nothing to maybe a little Who cares somewhere around here。you will all know this ordering。😡。

And。Usually if we're using these symbols to represent integers。😡，We know what they mean。

The symbol 5 means。5。😡，Now， is that a quantity， maybe is it a abstract number， maybe whatever。

 it means five， right， Okay， usually it means five。 It could mean something else。

 but it usually means five if we're talking about integers， right， right， right， right。And so like。

 they convey like a magnitude。So far so good。And this magnitude does obviously correspond to the ordering。

Okay， cool。It's funny。 You've all known this for a long time， but you don't really。You know。

 mathematicians obsessed with like overly andally defining things。

 but no one explained it that like counting to you when you were four like this， right。

 you just kind of learned how to count， and that's fine。

But it's important to think about these things。So how do we count in base 10？Now。

 for those of you that have had me before， you've probably seen me do this。

Lets let's start counting in base 10。 We have 10 different symbols。 Where do we start。

 Let's start at 0。Okay， what comes after one？sh what comes after zero？1。What comes after one？认为。

And three means three， right， four， what's4？5，6，7，8，9。And like eight means eight， nines mean9。But。

I'm out of symbols。There's no more symbols， I only have 10 symbols， 0，1，2，3，4，5，6，7，8，9。

But I got more integers I want to represent， I want to represent in the number 10。

 I don't have a symbol for the number 10。So what do I do， Well， we all know that 10 is 1，0。

We all know that。But what happened？Well， first， remember， with integers。

 there's always leading zeroes。 leading zeroes have， they mean nothing。 but like， you know。

 they exist， right， There's there's like a place there。 How many。And and think about it too， right。

 with base 10， it's always like， well， how many ones do I have， How many1s do I have。

 how many 1 hundred0s do I have？ So if I have like 1，1，1， I have 1，100 plus 1，10 plus1，1， right？

 That's how it works。So when I have the number like three， how many tens do I have zero？😡。

So there's an infinite number of leading zeroes。So what do I do， how do I get to 10？😡。

Whenever you run out as symbols， you restart。Right？But。We go to the next place and we increment。

So what comes after0，1？1，0。1， one， we increment and so on。Eventually， I get to。Like 19， what do I do。

 Well， I wrap back to the zero， and I increment this to two。And this follows that idea of like， well。

 like， think of going from 9 to 10。 I have01s。And 9 ones， I， I now have 1，10 and 0，1s。 That's 10。

This is the pattern。Eventually I get to 99， what do I do， I reset。Oh， I reset oh， increment。

That's how we count。And， you know。I know you know this。

 but you probably don't think about it like this。 But the reason I know you know this is like。

You know， addition is just fancy counting， right？诶。Usually when we start to like define like usually。

 you can start defining。Basic arithmetic。With the axiom of like， we have to start with like， okay。

 we can count。And if you can count。Well， if I say like four plus5， that means like。

Count five times from4。Right plus means it's like a。Like an operator for counting multiple times。

 Multiplication， it means like do addition multiple times and so on， right。

And like if I were to say like six plus seven， right， then you go， okay， well， six。Plus 7， that's 13。

 right，3。 Car the one that that's what we just did， right， We just like carried。So this counting。

 you've been doing it forever。 You just don't think about it。

 But that's how counting works when base 10。 And it's base 10 because we have 10 symbols。Z through9。

 zero is a very important symbol。But yeah， and it's a positional number system。

 meaning where the number is。Relative in the context of the whole number has a very important meaning。

Any questions about what I just did， It might be weird。 Like， obviously， what I showed you。

 you all know， but you may not have ever thought about it like this， but that's what we're doing。

Okay。So we're counting in base 10。0，1，2，3，4，9。 How do we get to 10 well。Loop back。

 increment the next number， right， However， there's only 10 unique symbols。

 This means it's not possible to count past 9 with the symbols alone。

 So this is where symbol position comes in。Position， I'm just reviewing what we just did。

 but I'm not I't want to rush through it。 I want to make sure we're hitting it。 So first。

 consider that each number has an infinite number of zeros in front of it。 Why this is。

 will be discussed later。 Well， we just kind of talked about it， right， like。And the number 4。

 how many millions are there。 Well， there's there's no millions in the number 4。 There's no 100000。

No 100 thousands， no 100， no thousands， no hundreds。

RightSo the number four doesn't need these numbers。

 but they exist because really there's nothing there。Just if we don't write them， if we。

 and this would work for binary too or any other number system， if we don't write a leading0。

 it's presumed to be0， right， Like if there's， if I don't write the digit out front， it's just。

 then it's the zero。So consider the below table where only seven of the leading zeros are included。

Yeah。So yeah， so here we have like eight digits， right？Thus。

 these numbers will each have a total of 8 symbols。

 Each of these symbols numerals in this context is called a digit。

 and digit comes from the Latin called digitous， meaning fingers or toes， which is funny。😊。

Of which we usually have 10， humans are obsessed with base 10。

I don't know if it's because we have 10 fingers， but I think it's because we have 10 fingers。 right。

 We really like this， right。So there we go。 cool， cool， cool， cool。To count past nine。

 we need to introduce a new rule。 there's no more symbols。 What do we do。

 You reset the symbol to zero in the current position。

Change to the change to the subsequent symbol in the next position， so。Like 8，9。

 And then what do we do。 Okay， Re to 0， change the subsequent symbol， right，1819。

 reset to 0 change the subsequent in the next position and so on。 Co， cool， cool。

 That's how we count。 I know。 Second year university。 and you're learning how to count。😊。

And it just keeps this pattern goes forever。Okay， it's as simple as that。So consider the number 101。

 although this number contains two ones。They have a different meaning。Because of their position。

So 101- 101。We have 1，100。Do you remember being like？Grade2 in having those little cubes。

Do you remember that where you'd have one all about the grid？M yeah， if you don't remember。

 I'm going to try to draw。 you know what， it's funny。 I didn't think of this until right now。

And I just got like projected back to grade two， and I'm like， whohoa，呃。Of 10 yellow， we yours。

 yellow， mine were yellow。 It depends We start with like wooden ones。

 But then we got like plastic horn ones。Yeah， these things。 Yeah， yeah yeah。So yeah， this is amazing。

 This is exactly what I was envisioning in my head。😊，Right，So you have these little cubes。

 individual cubes。 And then you have groups of 10。So how many groups of 10 do I have if I have three groups of 10？

And four ones。That's 34。Right。Yeah。It's funny though， because you're gonna be like， yeah， obviously。

 but but this only makes sense like this is only so obvious because it's base 10。

 you've been using base 10 since you've been this big and you've been learning it your whole life right so you're like。

 well 34，3 tons and obviously it's 34。 but these same patterns are applied to number different number bases and it's going to throw you off despite it being exactly the same。

You're just used to base 10。 And that's great and all。 But yeah， you have a question。

 substitute teacher one day。 And I think he attempted to explain to us 2。 and it didn't work。😊，Yeah。

 okay， so although the number contains two ones， 101。

Those ones have entirely different meanings based on where they are in that number。 Do a agree。

 right。This number one。And this number one， they have different significance。Okay， names。

What where am I going with this？Each of these positions has a name from left to right。

From left to right， I think I mean， right to left。Yeah， yeah， I mean， from right to left。

 there's a typo someone can fix on Gitthub real quick if they're feeling bold。

First digit is the one's digit。Times 10 to the zero。Right， there you go， cool。

The second digit is the1s digit times 10 to the 1。If you have a one in that position。

 like you get a 10， and this is painfully obvious to you， right， tens， hundred thousands。

10 thousands， hundred thousands， millions，10 millions and so on and so on and so on。

 We know this cool。As a consequence of the counting pattern。

 each position corresponds to a value that is the base raised to some power。If I have a one。

If I have a one， one， one， one， one。That's six different ones， they all have a different meaning。

This has the meaning， okay， zero，1，2， three，4，5。 can you see that reasonably well over there？

one in this position has the meaning。One， I mean， this could be the number two。

 doesn't really matter。 It's 2 times 10 to like the zero。Let's do it。One， two， three， four， five。

 six。A six here means six times because it six is how many of ones are in there， I have six ones。

10 to the power of 0。This would be。I'm going to write it right to left because I'm not going have。

 I'm going to mess it up。 So I have one。Times 10 to the 5 plus。

Two times 10 to the4 plus 3 times 10 to the。3。What yeah。Plus four times 10。To the two。

Plus5 times 10 to the1。Plus，6 times 10 to the zero。Okay。That's what that means。 If you're like。

 but why is it like two times， Well， it's like。How many ones like I have two。10 to the fours， right。

 So just two times that many。Someone want to open up a calculator and type this in and tell me what you get。

You don't need to， right， You're like， okay， it's obviously 123453。 Why， well， that's all， that's。

That's 100000 plus。20000 plus。3000 plus 400 plus 50 plus 6。Which is obviously 123456。 Great。

 but that's like how we can go from。The meaning of the number。Base 10， when I see 1， two， three。

  four， five，6， oh， that means 123。Because it's in base time。

 And we all know that this is how it all works。 But the meaning。Im right now， I'm reminding you。

 don't forget about that whole meaning rant。 Okay， cool。Okay。

 as a consequence of the counting pattern， each position corresponds to the value that it's raised to。

 the number 1，2，3，1 times 10 to the two。 yada， yada， yada。 We just did that bigger。

 Think of it like with money， right。嗯。It may feel strange to think about the number 123 like this。

 but this is what you do all the time this is how base 10 numbers are encoded This is how you deal with money and denominations right well here's an example with 100s。

 tens and two how much money do I have while I have $1，100，21s and $3。Great。哥。😮，Cool。At this stage。

 none like none of this should be scaring you。 if it is， come talk to me。

It's just thinking about base 10。 But all I'm trying to do is really emphasize。

 what are we even doing。When we're talking about base 10 numbers。

 that's really what I'm trying to hit here。Okay， consequence of finite digits。With integers。

 there are a finite number or sorry， there is an infinite number of leading zeros， right。

 They go on forever。Now I only showed you eight， though。😡，Because， you。

 I don't have room for an infinite number of zeros。 I just drew  eight。

This means that because I only drew eight， because I have a finite amount of space to represent these numbers on the screen。

 I am limited， right， there's a constraint。😡，So the largest number I could represent with eight digits is 99999999。

 999999，999， that's the biggest number I can represent with eight。Digits。Obviously。

 there are numbers bigger than this。But if I'm constrained to only eight spots。

 that's the biggest number I could represent。 Do you agree with that statement。Guo。

What would happen just as an exercise， like a thought exercise right now， Let's say I have。9，9，9，9，9。

9，9，9。 and I have a sheet of paper that's this big。I， I can't put a number。

 I can't put just I can't fit another number on there。 That's why I only have eight spots， right， I。

 I'm limited。But I want to， you know， we're counting， right。

 if we follow that pattern of counting that I said we could imply forever infinitely。Well。

 how does this work， Okay， we add0，0，0，0，0，0，0，0，1。 Oh I missed the page。So I mean。

 that one doesn't really。It's not really there。So what number comes after 99，999，999？Obviously。

 we know it's 100 million。But if I don't have that ninth position。What came after？Zero， apparently。

 as far as this page is concerned， it's zero。As far as anyone that looks at this paper。It's zero。

 which is kind of funny。 But that's only a consequence of how we are limp。

 Like there is a finite amount of space we have。Someone's got to draw the line somewhere because。

In theory， there's an infinite number， but let's get real。

 We are limited by things in our physical spaces， right， right。Base two。Before I jump to base2。

 does anyone have any questions about what I just ranted about。

 It's important that you have a reasonably good understanding of what I'm talking about。

 I don't expect anything to be wildly out of left field for you。

 But if there's anything that's just not quite right， do ask now before we carry on。Perfect。

 I had a good feeling about you bunch。I knew you could count。All right， binary。Base 2。Now。

All of the rules。That we've learned。Apply here， nothing is changing except for one little detail。

So we only have two symbols。Instead of 10。Zero through nine。

We're only going to play with two symbols。Zero and one。But we can do all of the same stuff。

Deimal is a number that we use or sorry， is that that's the system we use in everyday life。

 And what's wild is。You go back a couple thousand years in different places of the planet。

 they use different number bases。You go back to the Sumerians， they're using like base 64， no。

 base 60。Base 60。That's wild， right， that's crazy。And it's their fault。

That circles are all based around 60， by the way， in 60 minutes at an hour and all that It blames the Sumers。

 right。360 degrees in a circle。 What's up Yeah， it's the Sumerian's fault。So it's funny though。

 that to them， they'd look at base 10 and be like， what are you doing， that's stupid。

 B 60 is way better。There are bases that are arguably better for basic athmetic。 I mean。

60s phenomenal。 It's got a lot of different like nice factor。

 There's a lot of reasons why 60 is really nice。 Tens actually kind of terrible for like mathematic。

 like how were representing numbers a lot of times， But we like it。 and we're stuck with it。

So there we go。mmm。So decimals， the typical way we encode our numbers in everyday life。But base 10。

 it's only an encoding of information。 right， When I have the number up 123。That has a meaning。

 like a magnitude meaning， right。If I write it as 1，2，3， I've encoded it as 1，2，3 in B 10。

 It's an encoding， but that's only an encoding。Other bases could be used。We could use base two。

 instead of 10 symbols， like I said， we only have two，0 and1。0 means 0， just like base 10。

And one means one， just like base 10。Remember， the symbol and its meaning are different。Right。Like。

 how many markers am I holding in my hand， Like one， there's a quantity there，1，1。

 I represent that idea as a one， but there's no like digit one in my hand。 Like that's。

 that's a stupid thing， right， anyways， Just remember， these are different things。

 The symbol and the meaning。😡，So these symbols have an ordering and a magnitude。

 like with the decimal numbers， and the position matters just like in base 10。

 the value of one depends on the meaning of the value of one depends on where it is。

And there are an infinite number of leading zeros。1 is equal to 0，0，0，0，0，0，0，1 and 0，0，0，0，1， right。

 Like that there's an infinite number of leading zeros。 All of those same rules apply。In decimal。

We call them digits。In binary， we call them bits。They're called bits because they actually， this。

 it's kind of hard to tell really what it is。 It seems like there's some like maybe apocryphal stories。

 It's hard to say。 But bit actually means binary information， digit。I know a lot of people say like。

 it means binary digit。 actually， it means binary information digit or information digit。

 but whatever。 I know who cares， but。The more you know。

And the counting rules are the same increment to the next symbol， if there are no symbols。

 reset to zero and increment the next thing。So let's count binary。Z， that means zero。

 what comes after zero？1。Okay， what comes after one， two， two， oh， right， we don't have a two。

So what do we do？😡，We reset this to the first digit， the first like symbol， zero。

 go to the next one and increment。😡，2。Right？What happens， reset， what happens， Re， What happens， Re。

 increment the next one， one。0， one， two， three， four， five， six， seven， eight。Cool， right？

I think that's cool。 It follows the exact same pattern。Let's do it again。On this side， this time。

 slower。If you leave today and you don't understand this。

 you're going to have a bad time in this course。So make sure we understand it。

And here's why it shouldn't be difficult。 Look， if it's difficult， ask for clarity， obviously。

 if something's not clear， I'm explaining it poorly。The rule is the same as decimal。

 though it's just we only have two symbols。 so if anything， it's easier。

What comes after the symbol zero？Help me。Okay， what comes after the symbol， but I have one。

What comes after the one symbol， one？We don't have one， so we got to reset to zero。😡。

But what do we do， increment the next number， and what was that， well， that was a zero。

 remember the are zeros here。So we increment that0 to be a， what comes after0？Great。

 what comes after zero？What comes after one？yeah， we0。Oh， shit。What comes after one。

But remember there's leading zero， so what do we do that zero？Increment it。That's the pattern。

 It's the exact same pattern as base 10， but we only have two symbols。Questions， thoughts， concerns。

 comments， observations， yes。like nodometer。Yeah， yes， yes， yeah， but I mean。

 an odometer would be base 10， but that's yeah that。Exactly an what a beautiful。

 I should add that to the course content， it's like an odometer， right？😡，Think of like， okay。

They're young。So maybe they're used to digital odometerters， but think of the dial odometer。

 who's driven in a car from the 90s， right like yeah。Like this， right， these ones where they spin。

 right， There you go， like an old school ordometer。Right。Cool， yeah， happy， sad。Yeah。Allright。 Yeah。

 yeah， Okay， countering rules are the same increment to the symbol。 If there's no more symbols。

 reset to 0， increment the symbol in the next position，0，1，2，3，4，5， and so on。With 8 Bs。

The largest possible number I could represent because remember before with with 8 digits。

 I could represent 99，999999999。With binary， the biggest number I could actually represent is 255。

I could represent all numbers between 0 and 2，55。Like base 10。

 the specific bit position carries different values。

These values always are always the base to some power。

 And although these bit positions don't really go by specific names。

 they can be named like the digits， the ones， the twos， the fours， the8s， the 16s，32s and 64s。

 They all go up by a power of two。In base 10， they all went up by a power of 10。 Here。

 they're going up by a power of  two。 So if're like， oh， that's cool， it's always doubling。 Yeah。

 before they are always going up by 1s。😊，We'll review here tomorrow。



![](img/db74341b9e59341955d4db68d00c1ff9_12.png)

I'll see you all later。