# 【全集】圣弗朗西斯泽维尔大学-计算机组成原理-中英字幕-1080P-p03-Lecture-3---布尔代数--BV1iNwQzZEff_p3-

Okay， this is what we were talking about last time， Booleions and Boolean operators。

 and we talked about not which you all should be very familiar with and which you should probably already be very familiar with and or which you should also be very familiar with。

 and we also did take a moment to like emphasize the fact。



![](img/99e581bf4e936b3e18337bc23afe317b_1.png)

![](img/99e581bf4e936b3e18337bc23afe317b_2.png)

That you like， remember how we talked a little bit。 I mean， I kind of picked on you。

 but like we emphasized the whole like short circuit and and short circuit or， meaning， you know。

 if you know that like， if it's like false and I don't really care what's on the other side of that operator。

 if it's false and anything， I know the answer' is false。 So we did hit that a little bit。



![](img/99e581bf4e936b3e18337bc23afe317b_4.png)

But something I want to make sure I'm hitting really hard right now。



![](img/99e581bf4e936b3e18337bc23afe317b_6.png)

嗯。That I didn't last time， and I want to make sure this is very clear。😡，And or not， okay？

I'm explaining this to you right now and you're like， yeah。Aha， I've known this for a while now。

 It's not too crazy。 And yeah， okay， good。This is and or not is like what we it's complete。

How do I word this？And we're going to talk a little bit about some more fun stuff right now。

 but with and or and not。Like these three logical operators。We can even do it with less。

 we can do it with one。You can do it with not and， which is， I know。

 just I know it sounds like I said the same thing， but it's different。With these three things。

 we're going to build a whole computer with these three logical operators。

 we can build a computer at an abstract level。 Obviously， you're like， well。

 how do I physically Yeah， okay， yeah， we're going to get there。But and or not with and or in not。

 we can make。There's nothing else that your computers do。😡，Beyond and or and not， functionally。

 there's nothing else it can do。Everything you do is some massive combination of these things。😡。

But that's it， that's what this is all about and or and not， okay？



![](img/99e581bf4e936b3e18337bc23afe317b_8.png)

There are additional boolean operators that we often talk about， maybe I shouldn't say often。

 but we talk about and the reason we talk about them is they are common enough that we'll refer to them。

As。Like their own thing， but in reality， something like exclusive or， which I'll explain in a moment。

 can be made up of like you can make exclusive or with end or not， right。

 like you put those together in a combination， you can make exclusive or。

 but we often like to talk about exclusive or as if it's its own thing just because it' know it's common enough that we refer to it as this thing。

 but really it's actually a more abstract。functionunction。Or operator operation。So exclusive or。

 it's a binary operator operates on two opera to produce a single value。

 given Boolean values A and B return true if either are true， false otherwise， but like。

It's similar to or。But maybe I could reword that to be better because I say either are true。

 And I suppose it's somewhat ambiguous。 If either are true， like it can't be， yeah。

Stay with the line。1九。One of them is true， but not both of them， yeah。One is true。

 but it can never be both true， right， And this is actually a funny thing because usually like you remember doing truth sables。

诶。B， right？And if we do like A or B。Okay， we got0，0，0，1，1，0，1，1。 remember doing truth tables。

 If you didn't do truth tables yet， well， we're doing a truth table。

And let's think about the different combinations， but we're doing or。And we see a 0 and a 0。 Well。

 that's 0，0，1，1，1，0，1，1，1，1。 but it's always funny every time like I'm teaching 1，61， let's say。

 and I'm introducing or。😊，Always， there's some people in the room that are like， really。

 shouldn't it only really be？And that's right， there is actually kind of some ambiguity with language in English about like。

 okay， should it really include， so what we do to make it more specific？To be precise。

 we say or and then exclusive or。😡，We've got 0，1，1，0。 That's exclusive r。 okay， one is true。

 but not both or not neither。All right。So students， when they're learning or for the first time。

 sometimes they're like， h， what does it actually mean in terms of like what would it do， this is or。

 this is exclusive or， all right？😡，Yeah， happy sad， cool， cool。When looking at this。never mind。

 We'll come back to it。 We'll get to there。not or。Is another really common one that we'll talk about。

 We talk about it as if it's its own operation， but really at the end of the day。

 it's not an ore or it's or followed by a not。So not or。Would be like1，0，0，0。Not A or B， right。

 it's like two operations， it's like doing or and then nodding it。

 basically inverting all the outputs。😡，But we often talk about it as if it's its own operation。

 like we kind of like do the two and one， even though yeah， it's the two， but you know。

 we do the two and one。Sometimes denoted like this， it's like this， functionally complete。

With not or。You can actually implement not and and or， and if you can implement not and and or。

 you can implement anything， meaning with this one operation， which is really two operations。

With this one operation， you can actually build a full working computer， similarly with N， not and。

 it's the same thing as and， but you invert the output。



![](img/99e581bf4e936b3e18337bc23afe317b_10.png)

Common enough that we。We act as if it's its own single thing。

 even though really it's like made up of the two。 Now， when I say it's made up of the two。

 it it really comes from like my approach to it。 If we start from the position of and or and not。

 I can be like， well， I can make not and with and and not。

 right But if I start from the position of not and is the only thing that exists。

 which is the only thing that really needs to exist， then I can go and implement not and and or。

It's really from which way am I approaching it？😡，If we think of this as a single thing。

 then we can build and with several applications of not and。

We'll see what we mean by this once we start playing around with logicgic gates。

This is also functionally complete， in fact。It is common when fabricating like chips for your computer。

 like circuits。Because it's easier to make like one configuration。

Often what you see on the chips is just a bunch of Nans configured。 like you don't see orgate。

 You don't see an Nand gate。 You don't see a not gate。 You just see Nan gates configured in a way to。

Build everything because it's easier to only make one type of gate and then configure them however you want。

😡，I really want to go back to the point I said we're like， well， not and， really it's two operations。

 it's only two operations if I'm coming from the starting position of it's not。😡，And it's and。

 similarly with or， if it's not and it's or， you put those together， You get N or nor。

But that only makes sense if I'm starting from the three， not and and or。😡，I can start with， like。

 pretend。Nothing else exists， and we just start with not and with not and I can generate everything else。

😡。

![](img/99e581bf4e936b3e18337bc23afe317b_12.png)

We'll see an example of that。 So here's not and。Here's not or， and here is exclusive or。

In that fancy， like set diagram type representation。



![](img/99e581bf4e936b3e18337bc23afe317b_14.png)

Truth tables， now I already showed you this。This is a nice standard structured visualization of all possible values for like these logical expressions。

 What's nice about truth tables is you can prove things about it because you can generate like an exhaustive proof。

 You can generate all possible combinations。😊，of how these operators would work， therefore。

 thereby like proving things about these operations and like what you would get by applying operations in a certain way。

 because you generate an exhaustive proof， like there's no ambiguity about what you would get。



![](img/99e581bf4e936b3e18337bc23afe317b_16.png)

So here is a truth table， but instead of using zeros and ones， I'm using false and trues， okay？

So if I start with A and B， you'll notice with two different values。

 two different like variable values， let's call A and B variables。

 what values can they take on true or false？😡，How many combinations of two values do I have？Four。

 right， were going to have false， false， false， true， true， false， true， true。

If I had three variables， how many combinations would I have？Come on quick。 if I had four， how many。

Fide5， How many。 How could you know so fast because you just double it every time。 Oh my God。

This is going to be a big pattern。We see， okay， you just double every time， yeah， and go figure。

Anyways。So if we start with A and B， false， false。 Well， if we do not A。

 I really don't care about what the value of B is。 So not A。 Well， if a is false， we get true。

 and then okay， the not one's kind of silly because it only needs。The A value。 So what's not false。

What's not false？What's not true， what's not true。That's that line。 And then and well。False， false。

 false， true。 It's only true if both A and B are true or it's only false when neither are true。



![](img/99e581bf4e936b3e18337bc23afe317b_18.png)

And then we have exclusiveor。Not and and not or。 So there are the truth tables。

 That is how these operations work。Questions about any of this。Do note that if I use 0 or1。

 you should not be asking a question like， wait， what is he， It's the same。 It true falls 0，1 on off。

 high low。 It's all the same。In general， mostly for brevity， I'm going to be using zeros and ones。

 maybe everyone's while use it true or false， whatever， but zeros and ones。



![](img/99e581bf4e936b3e18337bc23afe317b_20.png)

Empty columns， oh yeah， the empty columns here just for I just provided them for visual clarity。

 they have no functional meaning in any way。 they're just to kind of like add separation right。

 Here are the variables。Or the values the operarans can take。

Here are the first three that we talked about。 and here's the next three we talked about。

 I just kind of like added those these columns for visual clarity。 That's all。

I've done a lot of stuff like that in this course where you might start to think。

 does that have meaning most like if you ever have a question， let me know。



![](img/99e581bf4e936b3e18337bc23afe317b_22.png)

Because sometimes it's really just for visual clarity。

Like something you definitely will see is like if I'm writing。Like。

Sometimes if I'm writing like 8 bits， I've got like 0，0，1，0，0，1，1，1，1，2，3，4，5，6。

7 Sometimes like I will write it in a way where it's like 0，0，1，0，0，1，1，1。

 like I'll add like a little bit of a space there。Alright， just for the sake of like， okay， okay。

 or sometimes like， if it's 16， I might break them in groups of 8 or something。 right。

 It's really just for visual clarity doesnn't have any meaning。Hey。

 can anyone tell me really quick what value this is in Hex， Come on， quickly， Come on。F。Well。

 what value is this？😡，7， and what value is this。Oh， it's 27 in Hex。Come on。

 remember it's just you break it down into groups of four。

 and this trick only works if it's like even if the basis are even powers of one another。Com on。

 you should have had that。I'm teasing you， of course。Yeah， okay。So building out the true tables。

 so notice that。Not and and not or。They are again， this is starting from the position that let's start with。

 like the axioms we have are not and and or。 that's what we're starting with。Tly。

 we don't need to start there， but let's say they are。 We can look at those and say。

 well those are like compound operations， they're made up of two operators。

 not and or depending on which one we're doing。So these columns are inverse of the basic operators of the tray that literally not those columns。

 so consider a more complex compound expression。Like， what do we have？A and not B or not C。

There's nothing wrong with that。 Now， if you ask me what is the purpose of this expression。

 what is the functional meaning of this expression beyond what it literally is。

 there is none at this stage。 It's just， I'm just saying， imagine I have this operation。

 How would I do it， Well， often what you're going to want to do。😡，4。

Convincing yourself and providing a like。An exhaustive proof。You can give me。

Like we can show you all possible combinations of those three variables now。😡，What do we have。

 Like what do we get right？ So if you were to try to what I'm saying is if I'm trying to do this all in one shot。

 don't。😡，You're going to mess that up， don't。 And it's also like if you skip steps。

 yourre like remember the whole message like how much of 161 and 162 was。Computer code is for humans。

 not for computers， make your code， make your work as clear as possible if you give your code to someone and they have to go like what is this like what this doesn't make you messed up。

 your code should be painfully obvious。😡，If you can write the code in one line of code。

 if you can solve your problem in one complex line of code， or four very simple。

 easy to understand lines of code， do it in four， simple。

 easy to understand lines of code because it's easier to understand。

 we show all our work so there's no offenses or butts about what's going on here。😡。

So how many rows do I have， well， there should be eight？One，2， three， four，5，6， seven，8， good，0，0，0。

0，0，1，01，0，0，1，1，1，0，0，1，0，1，1，1，0，1，1，1 perfect。So what do we get？😡，Well。I know that。

 I need to know。I got to know what not B is， so I can end it with A。

 and I need to know what not C is。And what the result of this is， so I can generate that full thing。

 Like， let's break it down into its parts。 Well， what's not B。 Well， that'll be easy。If b is 0。

 it should be 1，1，0，0，1，1，0，0， 1，1，0，0，11 perfect， looks good to me。What's not C，10，10，10，10， okay。

 cool。So now that I know what not B is， and I already know what A is。😡，How could I generate A and B。

 Well， I go。 All right， Well， that's。0， zero，0，0，1，1，0，0。Was that right， Good， And I'm looking at。

 okay， this column and this column and I'm performing and。So I'm doing one step at a time。😡。

And then finally， the last one， and again， again， again。

 these blank columns have no meaning other than like visual separation。What are we doing here。

 Well we take this column and that column and we or it so we should have 1，0，1，0，1，1，1，0。

 looks good to me。 Co。 Take your time， build it out， don't skip steps。 if you skip steps。

 not only will you potentially make mistakes。 It's far easier to make mistakes。

 but it's also less clear to anyone else looking at what you're doing。

 which is far more important than you realize。And again， you generate like here it is， why。

 because that's literally every possible combination as you can see， it's an exhaustive proof。

 there's no like you were if someone saysPro it better， you can't， there's no other way to show it。

 it's just that's what it is。Here's a little activity for the fun of it。

 this is not a lecture lecture activity， this is just a do this， build this out， take a few minutes。

 do it right now and we'll talk about it。😡，It only has two variables， so you only need four columns。

But do it。I'll give you like four minutes to do it， it shouldn't take you too long。

There should be a review of discrete math， you're right。Wild。

 but who here has taken discrete math already， Who here has not taken it。Oh。All right。

 I guess you know more than I thought， wonderful， good to know you're already pros at this。

Whod you have for discreteet Stephen？Is he the only one these days， yeah。

I wish they taught discrete in high school。My high school used to。

 there used to be a class back in my day。There were more math options for like grade 12。

And one of them was， like。Geometry and discrete math was one of them， which was pretty cool。嗯。

Who hear's got an answer for the last column， who hear will in like 30 more seconds？

Take the 30 seconds。Compare with your neighbor to make sure you're all right。呵。

So who is bold enough to tell me what these four numbers are in order？1，1，1，0。Anyone else get that。

hu， could that have been simplified？To what you have。Not a or not B or。A and no。いてな。Okay。

But what operation was that last column in the end？It was not end， right？That's interesting。Okay。

 properties of logical operators。

![](img/99e581bf4e936b3e18337bc23afe317b_24.png)

So there are like when I say。Algebraic properties。 There's a lot of algebraic properties that we know are true for like regular integers。

 right， Like if you add 0 to something， you always get the same number back。 right。

 These are like some of these properties， right。There is like the identity for operators right。

 What's the identity for addition on like into 0 plus 0 does nothing For multiplication， it's times1。

 right， If you multiply something by one， it stays the same。 There's a lot of things like this。

And here's a bunch of them。So the identity for or is。Or false anything or false will give you back。

Like a or false will always be whatever A is。😡，Because an or false has no impact。

False or false is always false， true， or false is always true。

 so the or false is kind of like meaningless there。And in a similar way and true。

A and true will always give you back A。Itempotdents for or is well。

 a or a is always A for n and A and A is always A。The annihilator。For or is true。

 you ore anything with true， you always get true， you lose whatever， you annihilate whatever a was。

 maybe it was true， maybe it was false， whatever it is you don't know。Basically， what I mean here is。

😡，I don't care what A is， I know I always get back A。😡，If I'm using the annihilator。

I cannot tell you what A was。 I cannot。 This is not a one with like。

I can't tell you what value was a。😡，You would never know， you could never know。They have a 50。

50 shot， right？Is that clear？TheN1 is and false associivity。

This is kind of like you know how like1 plus two plus like1 plus2。😡。

Plus 3 is the same as 2 plus 3 plus1， right the order doesn't really matter。😡，Same with ands。

 the order doesn't really matter。 And this is kind of important because remember how last time I was talking about how sometimes we talk about like。

A tur like a。A three input and。But really it's just two ans。 it's because of the associivity。

 the order doesn't matter。嗯。Communicivity order of where the operators are don't matter。Or sorry。

 where the operas are don't matter。Complementation， a or not A is always false。 A， sorry。

 A and part of me， A and not A is always false。 And similarly for or。 But， you know。

 the opposite A or not， A is always true。 And all of these should be obvious to you。

 And if they're not obvious， they can be if you put a little thought into it， right。

And you can convince yourself by drawing up the truth table and like let's do a quick convincing of ourse。

 right Let's start with A。Well，0，1， right， not a1，0。If I and these。

No matter how I and these two things together， I always get back false。😡。

No matter how I ore these things together， I always get back true， Why do I always get false。

 one of them must be false， and if I end anything with false， I get false。😡。

As we can see from the annihilator。And also， aid can't be too。And well。

 it can't be because A is not a yeah。Right。When you get to the more complex properties。

 they are often built with the less complex properties。😡。



![](img/99e581bf4e936b3e18337bc23afe317b_26.png)

Double negation， not， not A， well， that's just like inverting it twice， not not A is a。😡，Right。呃。

Disttrietributivity，h my goodness， Distributivity of or over and。 Well。

 if you have something like A or B and C， that's the same thing as doing A or B and A or C。

If you don't believe me， draw out the truth table， you will convince yourself， again。

 you will generate an exhaustive proof eliminating all ambiguity。😡。

That's one thing that's really nice about Boolean operators and when doing this Boolean algebra。

 because there's only two possible values， right？Dributivity over。On。Do I wear。The first one。

 we have A and B， and C。A， B， A， A， B，8 where show me the left hand side。

 the left hand side you should have。A and your。This is the right hand side。 Oh， you mean this one。

 Yeah， nope， the next one。That should be that。 Yes， you want to fix it。No， all right。Absorption。

A or A and B， you get A back。Absorption 2， A and A or B， you get A back。Take a moment。

 think about this one， convince yourself。Does that make sense？

If you can't convince yourself like intuitively。Very quickly。Just draw it out。

 I might have this drawn out below， do I？

![](img/99e581bf4e936b3e18337bc23afe317b_28.png)

Absorption， okay， you know what， I go over that in a moment。啊。And then de Morgans， these are big。

 important ones。 Have you heard of de Morgangans before， I'm seeing a lot of people nod， good， good。

 It's an important one。 De Morgangan's1， not A and or sorry。

 not A or not B is the same thing as not A And B。And de Morgans will actually be part of the magic for how we get from like a universal set of like not and and how you can generate everything from that。

And to Morgans too， same idea just flip。The mortgage is a cool one。



![](img/99e581bf4e936b3e18337bc23afe317b_30.png)

So if the absorption laws are unclear， consider the corresponding distributive and item potent laws。

 for example， below is the first absorption law。😡，A。Or A And B。 right now。

 I'm saying look at the distributive in item potent ones。😡。



![](img/99e581bf4e936b3e18337bc23afe317b_32.png)

Distributive。Okay。If we apply the distributive distributivity of。Or okay， so that gives us。

A or B and A or C。 Now here， where's just a。 So it'll be A and B or a。No， A or A。

 I'm getting tongue tied here。My goodness。If we applied disreivity，lib。A or a and A or B， right？

That's just a， right， We know that。And A or B， Okay， well， that's where we go。 Well。

 now we've actually just kind of like ended up back at。The， well， okay， let's carry on。

 So if a is false。Given the annihilator law， the expression evaluates to false。Right。

Parddon did I say or， just I figure I am because I'm getting them all wrong today。

What is written is probably more correct than what I'm saying right now。 if a is false。

 given the and annihillate a law， the expression evaluates to false， false and like whatever， right。

 false and whatever it's false。If it is true。Given the identity law。

The expression evaluates to the result of that， right？True， like what I'm saying is if this is true。

I don't， this part doesn't。 I don't care， right， I don't care about true and because whatever the result of that is。

 it's going to depend for and。 it depends on what the result of this is。Okay。And well， if A is true。

 I just said， right， given the annihilated law results in true， therefore。

 the whole expression evaluates to true。This is a long hand wavy way of saying when in doubt。One。

 in doubt， draw out the full truth tables and you will convince yourself。

 And if you look at all of those properties， those algebra breakic properties along the way。

You can kind of see how they feed into each other。 Sometimes it's not like one necessary there might not even be a directionality in how they feed into each other。

 They might be kind of like cyclical， but you'll convince yourself， as you go。

And here's the truth table for that。Right。Now， the Morgans law， you've already learned this。

 but being aware of what time it is， I'm going to wrap up right now。

 Does anyone have any final questions before we end for today。Okay。

 I'll try to remember to fix that issue。 If you send me an email， I'll definitely fix it。

 Send me the email。 Ially， you submit a pull request and fix it。 Well， it'll take two seconds。

 Maybe I should do that at the beginning of next class。 Take5。

5 minutes to show you how I'll really quick to make fix all the typos because there's gonna be a lot。



![](img/99e581bf4e936b3e18337bc23afe317b_34.png)

All right。