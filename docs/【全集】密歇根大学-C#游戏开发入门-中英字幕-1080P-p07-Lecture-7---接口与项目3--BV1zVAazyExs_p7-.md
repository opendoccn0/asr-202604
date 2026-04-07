# 【全集】密歇根大学-C#游戏开发入门-中英字幕-1080P-p07-Lecture-7---接口与项目3--BV1zVAazyExs_p7-

![](img/d9bd5b647ffe015a21ce0c3100699041_0.png)

The placebo effect is strong for sure， definitely strong。 All right。

 should move on with some new stuff and then we'll talk about the next project。



![](img/d9bd5b647ffe015a21ce0c3100699041_2.png)

Are I all just like broken and tired and done？It's sad。 It's sad。 It's okay。

 Howt we just talk about interfaces。And some testing that we didn't get to yet。

And we'll talk about the project。 These other ones are fun。 You can look at them。

 a trust you can read。You guys got to college， you probably read by no。嗯。Probably a skill you have。

 stop this lamp okay。It was so bright， I should have turn off earlier， I've had a headache now。

So interfaces are tons of fun。Veryry widely used in C sharpp an interface for lack of a definition here is a pure abstract class。

 which you might be familiar with with C sharp C++ remember on C++ you can write。



![](img/d9bd5b647ffe015a21ce0c3100699041_4.png)

Abstract functions。where you have a function that doesn't have a definition， you say it equals zero。

 it's an abstract function， and then you can have a class full of abstract functions a pure abstract class where it says here's just a bunch of functions I will have。

ItDoesn't seem super useful once we start talking about polymorphism and inheritance and I can treat my classes as tight they inherit。

We see that hey， these are actually really cool， so what we get is essentially a contract， we say。

 hey， if I implement this interface， if I am this interface type with inheritance and polymorphism。

 I will have all of these methods。You can use me as this type here and I'll take care of the details when I write a class that implements an interface that inherits from this pure abstract class。

 I'll do all these things。So it's super useful， we can do lots of fun stuff with it here。

 we're going to do a silly example first。Because thatll be useful for our testing here now if we wanted to test our yati dice class here。

Right all this logic we did for getting the scorecard out， right。

 this is essentially the meat and potatoes of what we wanted the test。

 Can I calculate these things correctly。We don't have a good way to do that because all of the scores are based off of our dice。

And our dice are all based off of random values。Right when I roll， I get some random values。

That's the only way it works， it's either zero or have some values。

 I don't have access to dice values to change that。

Right so there's not a good way to programmatically test this without。

Rolling a whole bunch of times and throwing them away and rolling up a whole bunch of times and throwing them away until they get the values I want。

 we could do that that sounds awful and that is awful， we shouldn't do it that way。

 So what we can do is because yatszi dice is dependent on random It has a dependency on this class called random。

We're going to do this cool。And we call a design pattern that says we're going to do dependency inversion。

We're going to invert the dependency， so instead of being dependent on random。

 I'm going to give it a random to use。So instead of it generating its old random。

 I will give it an instance of random for it to use。So if I give it a random random here。

 I can say my random equals random。Right。I that random equals random？This could work for us。

 now I can give it random， but random is still random。Doesn't work for what we want it to do here。😡。

So what we can do is we can generate an interface， we can write an interface that has a method for next that we're going to use here。

So I can say hey， give me an I randomom here， and this doesn't exist yet。

 so we're to go write to class for it here， so we're going to generate an interface I randomom in a new file。

So interfaces in C sharpp almost always start with a capital I because this is what we like to do we're very convention based people。

 so what we need is an method for next that takes a start and in for end start value and value。

And does it really end not inclusive？Because I'm obnoxious with my variable names。

 right this is what it does。So now my yatszi dice。Works except for this we need to change this attribute here where did to go here。

 our code is a little bit messy here， but this is I random now。

So in interface random or i random here called random， if you pass into diotzi dice。

 it will go work here and this next function works because there is a function in the interface called next that takes two integers。

 start that。Now what doesn't work yet now is our code because now I can't make new dice every time right when I try and make new dice here。

 it says I can't make dice， I don't have a constructor here， I need to give it random。

I have to give it something that implements this interface now I can't give it the class random here。

我 can。No， doesn't like it right random doesn't。Implement the interface。can't convert。

It doesn't work here。And that's okay， we'll get there。

What we can do is we can make another class here。It starts to get silly， but it's okay。

 I promise it'll be okay。We'll call this actually random。

Or maybe it might be better to call random wrapper。Rpper probably a little more conventional here。

 I'll make this a public class random wrapper and we say hey。

 we will implement the I random interface looks just like inheritance。

 we say I am this type here what's cool with interfaces is you can implement a gazillion interfaces but you can only inherit from one class。

So you can implement 50 different interfaces if you want。

 you say I'll match these 50 different contracts， I'll fulfill them， I will have these methods。

 but you can only inherit from one base class， one superclass。

Unlike C++ where you can mix a match and do all sorts of crazy things， that gets messy。

But here that says， okay， well， you said you did， but you don't。

You said you'd implement this interface， but you don't have the method。

 you don't look like you do yet， so we can click our little button and say implement。That was great。

 okay。I don't really want to throw a not an implemented exception， but it works here。

What I'd rather do is give you a new random value so we can make a private attribute private。Random。

 random。And then we can make a constructor randomdon， nope randomdon， please， there we go。

 make a public random wrapper。Say random equals a new random。嗯。Some parentheses。Okay。

 so now when I go to get the next value， I'll take my random dot next。

 given the start and end inclusive。Andll return that。A whole bunch of work here。

 I wrote a class that uses random because I want to match this random interface here。

We haven't done anything useful yet， but now what's useful is now when I want to go add tests here。

Now we can actually add some tests。So if I go and I say， what is it？scrollcro down here。Go to。

Create unit test， here we go， as make unit test here， sure， that's fine。

 we'll probably do what we want it to do here。We talked about tests， right？Yeah， we did。 Okay， Okay。

 so you're not not going crazy yet， So now I can do my G possible scores test here now in my test class。

 I can go add。A new file here。This is not random。Not random can implement the ir random interface。

And it says， oh， no， you't， you don't implement that。 it said， oh， yeah， sure we do me implement。

Well， now with not random。What I want to give not random when I create an instance of not random is a list of numbers。

I want to give you the list of values。Now this one can store values as when they have a list of integer for values。

And I said， my values equals your values。If only is's that easy to change people's values， right。

 here's your values。Thats a bad joke， sorry anyway。

 so and now we probably have what an int for current value index。Tns at zero。

And when I want the next number， I'm going to give it my values at the current value index。

First plus。没什么事没。I match the interface when you ask for a next number， give me a start and end。

 I'll give you an integer back。That's all the interface said we were going to do。

When you ask for the next number， I give it in back。Right。

The random raper actually gives you a random or pseudoor random right based on the random glass。

My not random doesn't give you a random value。But now when I want to test my Yatzi scorecard。

 I can use my not random class that implements this interface。And my dice are happy， right。

 So when I only make some dice here， so I'm going to arrange。I'm going to act。

 and I'm going to insert。So to things I need to test with， I need a not random。Values equals new。

 not random。And I'm going to give it a list of events here， so I want  one，2， three，4，5。Three， four。

 where's the comma keya？Com on。呃 new。Thisment。呃， not that。New estimate。Right。

Now we can make dice here， so y to dice。Dice equals newya dice。Nel see dice。N see dice。

Given my values。The Yazi Dce constructor。So it's， okay， if you give me something。

That implements I random。I'm good to go。I'll use it。It has a function， it has a method for next。

And should give me something。Right？So I can make my dice。And I can roll my dice。

The values for the five dice should be 1， two， three，4，5。Because that's what I gave it here。

To my not random class that implements the I random interface that has a X method。

A whole bunch of nonsense here， but we made an interface。That hasn' a method for next。

We have one that actually wraps random here that we use in our code。So in our code。

When we create this set of dice here in our form， right， what do we do that in our form code？

We gave it， not new random， we can give it new random wrapper。Random wrapper。

And it will use random stuff so in my actual production code that I ship。

 I'll use random numbers when people play my game they get the random numbers when I'm testing。

I don't want random numbers because I can't test random。We're not very well at least。

 but that's a little hard to test。嗯。So now we can act and we can assert， so I have it first value。

Is one。Second value， i'm sorry not not one here， I'll have my expected I'll have。嗯。I don't know。

 we can do a list of them here。たけ。Vals。Do this。Equals this one here。And with the expected values。

 and I'll have an actual。First value。They start Taiwan1 value。And actual second value。

Here's my Icetopt I2 value。And on and on and on， we would do more of these and eventually then we can assert。

 we can say。St equals。Aert are equal my actual first value and' sorry my expected first value。

Expected values of zero。Sure， first and mix。Same with a second。Noll cando that one。 Here we go。

Soo many weird spaces here， sorry。One matches my second。no， no， no， you do all five。Eventually。

 this one's not very exciting， but this should show that when we give it  one， two， three，4 five。

 we should get one and two is our first values。In the past， okay？

Test text Now yet this is not really what we want to test。

 we're not testing this piece of it here what we're testing is our scores。

So I should have a bunch of expected scores in here。So for this role here。

My inin't expected one's score should be one， I expected two score should be two。Right， two score。

Three score。Or score。Expected five score。And six is score， right， should be one， two， three， four。

 five， and zero because I don't have a six。I't any any of these of end。Actual ones score。They start。

Probably on my actual my expected scores in here them then， so I got these scorecard。Scores。

 actual scores， maybe actual。Scores is my dice do get possible scores really I guess that's what we're testing in here right。

 we probably put it in here。And it does my actual scores then of one score。

Equal my expected one score。Right and go through to check the twos， the threes， the fours。

 the fives and the sixs。Two， score， three score。Mes。Scorre。For score。5 score。Here the six score。

Right， expected ones and twos。3s。And fors， oh goodness， you got too much there。It's a bad copy mixed。

Effect to five score and sixes。Why is it red？Should be red。2。So this is what we're testing。

 we're testing a get possible score， so we've tested the uppers here， to's run our test again here。

Now people obvious just want to run oops。That's fine。Run the test。In the past。

So we got out the score。 So if I give it1，2， so I say， when you call for the next random number。

 give it 1，2，3，4，5 in that order。It work。So that I can test all my other things here as well。

 right I can do。I should get zeros for full house for three of a kind。

 I can insert all those are zeros if I wanted。Again。

 testing all the negatives is a little bit obnoxious versus just testing the positives。

We still get 100% code coverage， but we could still have bugs， right， I could have a false positive。

If I get correct positives， but I get false positives， I have bugs。

 but I haven't really tested for that， Ca we didn't want to test。 Was it all 252。 or was it here。



![](img/d9bd5b647ffe015a21ce0c3100699041_6.png)

![](img/d9bd5b647ffe015a21ce0c3100699041_7.png)

Or if you say 252 possibilities or something like that， I don't want to do all 252 possibilities。

I think you've lost some return at that point， if you're spending too much time in testing all 252 combinations。

 that feels bad。Right。It might be nice。ButThat's a bit exhaustive。If we go there。

 so the other things we can test and then right， maybe we give it a solicit test upper。Section。

Maybe we do another test here。For the lower section or test specifically how about what three of the kind maybe？

Pre a kind。 So if I have 1，1，1。F and five， I just haven't expected。Three of a kind is 912， right？

we have a kind here。I expected three of the kind score。Sure， that one should run。

For fewer passes air passed。I you okay so far， so this is one way we could test。

If we don't want to make our dice。Have public sense。

Which is probably a good thing to not have public sex here。Right。

So what that lets me do is my code that I wrote。Only has working pseudo randomena numbers。

Because when I create an instance of yati dice。In my form class here， or my code go form F7。

I give it the random rapper that I wrote。So in my code， I control what gets sent here。Right， great。

In my test here now， I have garbage test code and when you package things for deployment。

Right now when you do debug， everything goes to that debug folder， right。

 but you can set up a build process in your build setup here。You're somewhere in here。

 configurations。When you do deploys。Of releases here， you can exclude certain projects， you can say。

 when I build a package for release and actually build an execute while I want to ship my customer。

Don't include any of the test stuff。 Not only does it take up extra bits and space。

They don't need the test code， the more code you'll give them， the more they can look at。

Because C sharpharp code runs， if it compiles to that intermediate language that runs in the dotnet runtime。

 you can decompile C sharpharp code。So the more code I give them， the more they'd decompile。

 the more nasty stuff they could find in my code。

![](img/d9bd5b647ffe015a21ce0c3100699041_9.png)

Right so doing this is a very silly way to use an interface， but it's a very common thing to do。

 turns out it's so common that there's libraries that automate this stuff for you here。

 So there's this cool library C chart mock， I think it's mock setup。



![](img/d9bd5b647ffe015a21ce0c3100699041_11.png)

Here。Why。Thanks， okay， sure。嗯。So knock。That of was Mark。Y MOQ， do I spell wrong， No MOQ。VQ。

Mock tutorial。Let's see if there's good tutorial。Rip tutorial。com。Sure。

 so you can download this library for mock here。And then when you go to test something。

 we haven't really looked at what these things do。 yet， we haven't got to land of stuff。

 but you can give it an interface and you can say， when you call this thing， give this back。

Without having to write another actual class that wraps all of it。

So let's you save a little bit of time， energy and effort so you need the interface and the actual implementation。

 you don't have to write the fake one and go through all that。 you can mock stuff which is fun。

 So like hey here's I'm going to mock this thing here when I want this property I'll give you back here's the value。

I go bake my test client to test it here， I can go set up my value。

 and I can check did I get what I expected？Which is lots of fun。It's kind of cool。

 So this is a very common practice to do this and do this with tests and to do this dependency inversion。

 say if my class depends on something。

![](img/d9bd5b647ffe015a21ce0c3100699041_13.png)

I can pass it in instead of have it created here。

![](img/d9bd5b647ffe015a21ce0c3100699041_15.png)

There's all sorts of other cool stuff you can do in C sharpp dependency。很能 see。Injection。

So with dependency injection here。Instead of having to even pass it here。

You can go and get the values back out， here's our example here。So。When you create your project。

 you can add something here and say， hey， the eye message writer you're looking for。

 use my message writer class。Go for it。 And then when you want to go get that one here。

You can go get that out of your dependency injection service。There's all sorts of crazy stuff here。

 but it's okay。One of the great things like， if I want to do logging differently。

 I can give it a bunch of different loggers。 I could have a logger that spits out stuff out to the console because someone's looking at it。

 I can have a logger that writes to a database。 I can have a logger that sends stuff out somewhere anywhere I once。

 So I can have different logging implementations here。

So I can give it one particular logging implementation here。

 and I can just go get that logger back out。With my dependency injection。

 there's some better examples in here， like get the service here。

Get me whichever one you've injected here。 I'll just go grab it， which is fun。

 So you might add the console message。 You might add the logging message。

 You might do something else here。 We can add a bunch。

 So we can look at those more fun examples later。 But this all sets the stage for all this really cool stuff we can do。

 because it's a very common practice that saves us time。

 energy and effort to do it faster without having to do all the hard stuff。 a hard way。😊。



![](img/d9bd5b647ffe015a21ce0c3100699041_17.png)

![](img/d9bd5b647ffe015a21ce0c3100699041_18.png)

Right。So like we did with the getting out the random values。

 you didn't have to use any of this crazy null checking stuff。

You didn't have to use any of the methods。This is one option and using some of that cool syntactical sugar。

Right。Made the code a little cleaner here， where was all of our。And scorecard right， we said， hey。

If it's not， if it is an allll give me zero， otherwise give me the value right。

 we could have done it the longer way， but we get some shortcuts here with our syntax。

 we get some shortcuts with our tools here to give us a little bit of speed。Make this faster for us。

Which is really fun， like the upper bonus didn't， we didn't have to write it in one line here。

This comes out a little bit faster if you're doing it enough that you can do in one line here and it's cute。

Again， it's not better because it's less linesd of code。Let just。Is it readable， great。

 the whole goal is we get nice readable code。RightBecause codes for people。

 C sharp happens to be able to read it， too。 And that's kind of important。

 It can read it and understand it。 But we got a write code that people can read and that people can understand。

 And your people， too， right on people， your people we're all people。We're a happy family。

Sing the Barney song， no， okay。Do you have scarves from Barney， too， or I just me as an old person。

 an older millennial？No， okay， that's fine。Let's learn my nightmares。Right。

 we didn't need to use noables here。 We could have had other values like， hey， has they。

 have they been scored or not， We could have tracked more pieces of iteration。

 We're just sort of using the fact that they can be null or not。

 and that null could represent something。 Just different ways of storing stuff。

OkaySo interfaces are lots of fun and then they let us use polymorphic behavior because I can say hey。

 I want an interface that does this， I don't care what the implementation is。

 so his example in the book is actually really cool when he goes through and checks out his interface here says his interface is a level builder。

😊。

![](img/d9bd5b647ffe015a21ce0c3100699041_20.png)

It will give you back a level here for a given level number。So if you're building a game。

That game might want something that is a level builder to build his levels on。

 It doesn't care what it looks like so that I can write different implementations for this interface。

 I can have， hey， here's a fantasy level that you're going to play on。

 And it gives you all sorts of interesting fantasy things， fantasyanty characters and whatnot。

 or maybe on a scifi version。 Maybe I want go Warham or 40 K。 Let's go scifi， right。

 I'll build a scifi level builder that implements when I give you back levels。 There scifi themed。😊。

Or maybe we'll do like a mafia style， it was it 1920s style level builder。

 we'll give back a bunch of gangsters with their Tommymmy guns。We can build that theme out。

 So if you have an interface， here's the contract I said I'll give you a level。

It doesn't control what kind of level it gives you so you can write different implementations。

 but the code behind the scenes on how you play the game is still the same。 Hey。

 give me the level that you generated， and I'll spit out the description of the player here。

 All right， here's the monsters that you find。 Here's the weapon that you have available to you。

 Here's whatever we put inside of level。 we can generate on the on the fly。

So my actual level builder then that implements the level interface。We'll give you a number。

And we can implement this however we want it with different types of level builders。

 so it gives us flexibility over what we actually implement by saying。

 I'll figure that part out later。And I want to have a bunch of different types of this， eventually。

You get all sorts of fun design patterns and build factories that build things and that sort of stuff here as you go。

 but like level might okay this is terrain sure and there's a height and a width here。

 we got different terrain types for this game here。Well， this one sounds like it's ktan almost。

 we have deserts and forests， mountains。We're going to get our ore and wood and sheep。Right。Kan fans。

 anyone。Is that old now， Katon's fun， you'd only lose so many times up before you just get crushed？

So you put on interfaces， okay， now this one has terrain at certain types and now we've got a level here。

So interfaces give us some flexibility。In not having specific implementation behind the scenes。

 And we can change it up。 So testing is one common use for that as well。



![](img/d9bd5b647ffe015a21ce0c3100699041_22.png)

We do it managing our dependencies and putting wrappers our own dependencies， it gets crazy。

 It's okay。All right， we got talk about the next project， you're super excited， right？



![](img/d9bd5b647ffe015a21ce0c3100699041_24.png)

Everyone's very excited。Is someone like poker？Fana poker， Texas Holham in particular。O。

It's not so bad， I promise。It's fun， Texas hold them is a lot of fun。My brother。

 he's the reason I got into computers because I like computers。So sharp templates。あ。There to go。

 oh goodness。Can't take my own last name here。There is。So。If we。

Look at building a Texas Holham game in an object oriented approach。 Life gets really easy。

Because we don't have to do as much work because it sounds like a lot of work to figure all this stuff out。

 But I promise you， it's not so bad。 So we'll go through and I'll build out some interfaces next week to get you started here。

 I want to。runningunning out of time， I thought I had more time， but that's okay， where's Canvas。

So we can take a little more time on this if we want here。

 and I don't think we'll have to have it in two weeks。So we can have some thumb with this one。

So we have a little bit of time to play with it here。 So let's do。Project 3， Texas Hol them。

So we've got break and then we've got the midterm。Can we have it do the week of the midterm？

Is that okay？I mean， I'm not even going to be here。 Actually， We can go out to the 14th if we want。

I feel like if I set the date that far out， though， no one's going to start until the midterm。

 and then I'm not actually helping you。Is this bad， is this okay？

Would you rather have it do in two weeks？I'm sorry。So we've got。Two more weeks worth of content。

 and then we've got the break， and then we've got the midterm。Right。Let me take a look here again。



![](img/d9bd5b647ffe015a21ce0c3100699041_26.png)

Oh， I've got it in the website， why I got it right here。Yeah， so we've got 229 is break。

And then the midterms 37， so we're not。We'll have two aa class。

 I'm going to give you some starter code next week we'll look at some advanced features and give you some starter code for a poker hand。

Poker hand is the base that you use in Texas Holham。

 but what's fun about Texas Holham is you have seven possible cards and you're going to find your best possible poker hand。

It turns out there's 21 combinations you can make， there's 21 possible hands you can get given seven cards。

 so seven combination 5 is 21。That's in my head because I like this one I do this one a lot because poker is interesting。

Right。Yeah， we can do more time is more time helpful？I mean， I'm not like a lover。

But is there nothing like else for us to do over the next month and a half？

Is it really a month and a half， mean so that'll be the next project and then once we get the databases。

 we'll do a database project。So ideally， this was going to be due the 20 seconds you had nothing to do of a break。

 but I feel bad like making you rush forward and then making you have nothing to do over break。

 So if you want nothing do over a break， do in the next two weeks。Is that fair， so we'll do that。



![](img/d9bd5b647ffe015a21ce0c3100699041_28.png)

And this will be 20 points here。The URL of your。Poossory。All right。

 so if you want to work in pairs again， fantastic。If you want to make it a trio， I'm open to that。

 I'm okay with trios， it's probably better as a pair， like if you start splitting things too far。

 it gets tricky to work on and coordinating here。So we'll do that and then if you just close your eyes for a second here and pretend I'm not copy pasting。

 life will be better， you'll feel better about it， I'll feel better about it。

 but it's a fun assignment。So we're go Texas hold them here， I had 30 points last time， okay。

All right。Wherey to go here。Okay， so up to three if you want， I'm okay with that。

 so we're going to play a one versus one Texas Holham game why this link is so annoying。Tas hold了。

Okay， so with Texas hold them。It's a poker variant。Here。All sorts of fun stuff here。It gets trickier。

 we're only playing one versus one， so don't worry about the blind thing。

 we don' have to worry about any of that。 we don't need any of that crazy thing。

 we're just playing one versus one so。The way that cards work。

If you haven't my poker before is you have set types of hands that do better than others。Right， so。

The worst possible hand you can have is a high card。

Just the highest card will win whoever has the highest card if you don't have any of the other types。

 you can have a high card hand right and aces are high。

Is the easiest way to track this here the next hand you could have is a pair right two of the same card or two pairs or three of a kind or straight or flush or full house or four of a kind or straight flush。

Some people like to add in here oil flush， but that's still just a straight flush。

 it just happens to bece Queen Ace King Queen Jack1。Mis。 King Queen jack， yeah。

 it's just the five highest cards， it's still just a straight flush， okay？

So those are the hands you can have。But with Texas Holham。

 what happens is you'll get five shared cards on the board and you have two cards。

 so each player has two cards and there's five cards eventually show up on the board。

 There's a sequence we'll do for this。 and we can talk about that。 But at the end。

 when you finally are ready to see who wins。 You've got two cards， They've got two cards。

 There's five shared cards。 you make the best possible hand， you can make out of your seven cards。

 They make the best possible hand they can make out of their seven cards。

It's possible you make the same best hand。 If the five cards in the middle make the best hand。

 you both have the same best hand。 It's a tie。That's fine。You might have a better hand。

 given your combination7 combination 5 than their7 combination5， you might have a better hand。

 so we'll see who wins Okay， so you make your best possible hand， see who wins。Okay。

That's how that one works。 So we're going to start with。$100。And figure out how much money they have。

 right so both players have $100。We're going to start with our two cards。

 so we're going to skip a couple things。You just start with two cards。

 you get your two before you bent， we're changing the beting rules because the blind stuff is a little bit obnoxious so the players can bet。

Player 1 bets first， the first round， and then player 2 bets first。

 the second round and alternating on and on and on and on。 Okay， you can bet or you can check。

A check is just a no bet andll say I don't want to bet anything and so what that is if the player bets。

 the second player can call or they can fold if they call they also bet the same amount of money。

And the next step will happen if they fold， they give up and they。

Player who bet gets all the money in the pot。没。If the other player checks。

 you just go to the next card right away。If the player calls， you put three cards on the table。

 and you have three shared cards。And then there's another round of betting。

And then a fourth card is put on the table。 another round of bedding。

 and a fifth card is put in the center。 the last round of bedding。Then if there's a call。

 you figure out who wins。Even your poker hands。Okay。

So we're going to implement this interface called I comparable for a given poker hand。

 So I comparable is an interface that's used。

![](img/d9bd5b647ffe015a21ce0c3100699041_30.png)

To compare things， so if we write a class。Let's start a new project here。So here's Texas Oldderman。

So if I write a class for poker hand。I have a new class call a poker hand。

The eye comparable interface。Given poker hand says。

 I will compare myself to another poker hand and tell you。An integer。

A positive number means I'm greater， a0 means I'm equal， and a negative number means I'm less than。

Positive。Is greater。Positive and greater。Zero is equal and negative is less than。

So what you can do if you have something that is comparable here。Not this one of my form oh goodness。

 any form code sure， why up？I can make a list of poker hand。Hes a new list poker hand。

 I can take my list and I can add。And you poke your hands， and if it's comparable， I can sort it。

Without a crashing。So sort will sort them using the comparable interface。

This is how sort works in C sharp so if your class implements comparable life is good。

 if it doesn't implement comparable， it's no good， I won't sort here so if I come at this out real quick。

Let me give it a run。Oh， did it sort？I don't know if it actually sorted here or not sorts。dad。

That's fine won't so if we have the sort in here， it'll sort like we'd expect。

What we want to do so we can compare two hands。If I give it two different poker hands and I get back。

 player one's hand is great than the player's two hand。Player one must have won。

Their hands are greater， So we're going to implement this I comparable to compare to that does all the work of finding out which hand is better than the other。

 evaluating a hand。

![](img/d9bd5b647ffe015a21ce0c3100699041_32.png)

Check all the ranks， so poker hand needs a way to figure out what rank it is and compare to another poker hand。

That's just five card poker hands。That's easy。And we'll work through that， I can give you this one。

 it's okay， we don't have to do that this is not the interesting piece here right then what you're going to do is we're going to excuse me。

And in the class for hold them hand。Holdham hand has two cards here and it needs to have the five shared cards。

So each player has their own hold em hand and they share the shared cards。

That will give them seven hand seven cards， so you get 21 possible poker hands and you find the best possible poker hand。

From there。So where they。So you have to generate all 21 poker hands and find the best one of those。

To see which one wins。It's not as bad as it's sounds， I promise。可。

So if we implement I comparablear with Pker hand， we can put all 21 on the list and then just sort。

When you sort a list， you'll get the smallest at the front， the biggest at the back。

Or you can just loop through and compare each of them yourselves。To see which one wins。

We go and grab where do I grab that from here？So we get 10 points we' doing object oriented design。

 we do this here。Some it won't be as bad， I promise， won't be as bad。do。3。10 points for that one。

They hold them hand class。For five points， am Texas。P hand glass。可。

So if we make poker hand comparable， oh， that's why this garbage here。I't do that when I copy paste。

It's like I shouldn't copy paste， it's so fun， though poker's fun。2。So the poker hand class。

 if that's I comparablear and compare poker hands。When we write a hold em hand class。

 we can make Hol em hand comparable to another Hol em hand。

Can we figure out which one is better as well。So eventually if we wanted to make this an end player game。

 we could see who had the best hand that way instead of just one versus one。

Does that part make sense， so if we follow our object going to design。

 I thought I'd get rid of that garbage。嗯。Des，So if everything is comparable。

 it's really easy to see who wins， so the hard part is to figure out how we compare them。

 but if we not compare poker hands，Comparing hold them hands is actually pretty easy。

 we generate all 21， we figure out which one is the best because these ones already compare themselves。

And I compare myself given my best possible poker hand。We'll talk more about it next week。

 so don't sweat it too much。And life will be good。OkayWe'll have some fun here。

 do some images because images are fun with this one if you want if you don't want images that's okay you can do it in text it's not the end of the world I'll show you how we can do some images next week as well I thought we'd have more time today but I ran out of time it's kind of fun to do images and then it looks really pretty okay。



![](img/d9bd5b647ffe015a21ce0c3100699041_34.png)

Right。It's been fun， I will see you next week。

![](img/d9bd5b647ffe015a21ce0c3100699041_36.png)