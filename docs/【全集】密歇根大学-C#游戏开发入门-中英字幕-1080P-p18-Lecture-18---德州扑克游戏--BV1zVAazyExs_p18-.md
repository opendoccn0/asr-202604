# 【全集】密歇根大学-C#游戏开发入门-中英字幕-1080P-p18-Lecture-18---德州扑克游戏--BV1zVAazyExs_p18-

![](img/1e97eb832ff272c44cb012e8767b6762_0.png)

All right。 Well， H Thursday。 We're back。 We were laughing about George R。 R。

 Martin using do space word processor without spell check。 Now， this is 10 years ago。

 I don't know if he's。Probably still using it， I would imagine， I mean， if you're old in chromimogyy。

 you're going to stay old in chromimogyy is' probably my bet here so and he still hasn't published the last book。

Oh， so my weird theory here is。No one liked the ending of Game of Thrones， the show。 So he's like。

 crap， I can't publish this， no one will like it。 They'll yell at me。

So I don't know what he's going to do。 I think he's just going to never publish it， but I don't know。

 anyway。 So we're going to talk about Texas Holer。Hopefully this went well。Once we get to this point。

 I want to show you as just a fun piece here that。If we can calculate who wins。

 we can relatively quickly。 I'm gonna to guess like 30 or so lines of code。 I would， you know。

 we can actually measure it later。 create a computer AI that will。

Generate its actual odds of winning at each phase here。 So we don't need to say， hey， player。

 do want a better call。 We can play against a computer that says， hey。

 maybe if we've got a 50% chance of winning or better， I should call。

 Otherwise I might want to fold or whatever sort of we want to do that。

 we can generate odds all along the way is just more combinations So at the last point here。

 we're just calculating all the possible poker hands out of 7 cards。 We said that's 21。 So 7， C 5。

21 combinations of hands here。 we're going to compare。 So to do that at further steps along the way。

 there's just more possibilities we're gonna have。😊，Where if you know what two cards are。

 you know there's 50 left in the deck so out of those 50 how many hands can you make for your opponent so 50 C2 is whatever that happens to be here and then once I have those different combinations of opponents hands I can generate all the possible five card hands that are left turns out the number is a little bit big at some point but thanks to math we all love math right you're in computer science I think you have to love math or suffer through it at least because。

Some time ago， someone decided that you needed to take a lot of math to be go to computer science。

 which I still。I guess from the computer science， research， academic side of things。

 it's useful from a strictly software engineering programmer I want to be a developer make computers go beeppoo boop。

 you probably don't need a lot of the math， but again that's my bias coming out here so kind of depends on what industry you work in。

To tell him about my brother's friend in school， got his entire master's degree and how to draw curves efficiently。

 and that works for AutoCD。Like an entire master's thesis on how to draw a curve， I'm like。

 I don't know how you stayed awake for that， but you know that's okay。

m sure it's and enables good stuff right， I think we all benefit from advanced engineering。

Software that engineers use。 So cool things。 Anyway， so Texas hold them。

 So we got through some not a whole lot here， right， but some。

 So the idea was we started a poker hand that was going to be comparable to another poker hand。

 This is the core of the entire thing because everything needs to compare down to the poker hand so that when I generate all my 21 possible poker hands from a hold of hand that has two cards and five shared cards。

 I can find out what is my best possible poker hand。😊。



![](img/1e97eb832ff272c44cb012e8767b6762_2.png)

Once I know what my best possible five card poker hand is as I hold em hand。

 I can compare myself to another seven card or two card with five chart cards。

 hold them hand that will generate its 21 possible best possible hands。

Possible hands and find the best possible one of those so my best hand of 21 gets compared to their best hand of 21 and we compare that We don't actually compare my two cards to their two cards ever。

Because you you can't you don't know who's going to be better until you have your best possible five card poker hand。

 So we are going to abuse this eye comparable everywhere。

 So everything will be I comparable as we go so I can compare these things together。

So I know we left a couple fixed me， we never really finished any of this stuff here。

 we got a couple ideas here。It was you know， a good start。

 hopefully and you know between you playing with this a little bit more and then playing with at EPT。

 I'm hopeful this was not the hard part of getting hand rank， I that that a fair assessment。Maybe。

 okay， so people are laughing that that's okay。 Sure， you know， that's okay。 So like we would say。

 hey， you know if。啊。M。I don't know get hand rank。Oh no。

 that's not a good if is straight flush or is straight。And is flush。

 we return ranked out straight flush。Something like this。 And you just kind of work your way on down。

 And then then we can just add these as properties or some methods if we want， you know， for。

Sure this trade is flush， these sorts of things here we could just add more methods in here。

 that's just a true or false is it one of these things where you just work your way down from the top。

 you want the best hand first because if you start the bottom right you're going to match your worst hand。

I think that was pretty straightforward so we could add these ones in here so and if you want to make them public fine。

 they're probably better as private， it doesn't super matter too much here if someone figures out what your hand rank is。

Hiding more of the details makes it easier to use。 So when someone says， hey， poker hand dot。

 they don't get 50 different。 is it this rank， iss it this or9 different， is it this rank。

 Is it this rank， is it this rank， Is it this rank。

 It's probably not very useful when you have a get hand rank function you want them to use。

 So youre to know the hand rank is you don't need to check nine different booles。

 they can just get the rank back out。 So again， that's probably better It's private。

 but doesn't matter too much one way or the other here。 So you make another private bo is flush。

This one's going to be easier to tackle here， I'll leave this straight to later here。Excuse me。

 but we want to look at all of the cards。And look at all of these suits here。

 so if we kind of cheat and take some of this link nonsense here， youd say hey。

 let's group them by the suit。And then if the count equals  one。If we have one group。

 they're all the same suit。That's one way to go about it here again。

 lots of different ways we can go about this here， but I think we can just say group by。

2 list count equals1。 So if I group them all together by suit， if there's only one's group。

They must be a flush。 I don't care what the suit is。 It doesn't really matter。

 That's a flush here right And this sort of thing you can do crazy things at link if you want。

 you can do them the loopway。 I'm actually partial to the loopway usually。

 but often now you're gonna to get this nonsense link stuff We can just figure that out as well。

 whichever approach you like now the fun thing like you can go to Chay Bt and。



![](img/1e97eb832ff272c44cb012e8767b6762_4.png)

MGPT is actually super helpful tool。 I know some people。

Don't like when students use it and it drives me crazy because when I showed you the developer survey right there's like 85% of developers are using some sort of AI at some point somewhere it is not super specific and I don't know what they're using or what it is here。

 but know can you explain。This is doing。And give it this。

And it's actually probably going to give me a decent answer。

 I've played to that a couple times it's been a little while here and I use some of there's a couple different varieties of AI tools you can use as well it's not always this one here。

Let's see。Maybe。Hey， link。Written and C sharpp cards collection。

 which I assume is a collection of card objects where each card has lease a face property。

ChatTPT is so cute， like I don't know， I like that it sounds like a person that amuses me。

What is for accountability collection？Card face。Group to list。Concrete count。

 its not actually methodical it a property。Check to see if exactly one for a kind of the cards collection。

 if there is it would have value true， but like this is actually halfway decent。

 so if it gives you nonsense， you don't know what it is， ask it。

What does this nonsense mean you know， it's a relatively friendly now。

 I complain to my kids all the time when they yell at the echo dot。

It's like my one daughter just gets so upset when he doesn't listen to or she has't a strong accent still from Ukraine。

 So it it's gotten better over the years， but it still doesn't hear all the time。

 And she just gets so piss off at it。 yellall yell at it。 I'm like， no， you have to be nice。

 And most of the time， when I talk to it and understands me because I have the advantage of not having it。

 or I have a Michigan accent。😔，I pretend I'd like I don't have an accent but we have our Midwest accent here。

 but I always talk to it and I say please at the end I'm like you have to be nice we' gotta say please and if she stops to think for a second and remembers to say please she talks a little slower and it always hears her so she thinks when she says please it always does it better for and it just doesn't like her。

Is that cruel， but okay， maybe it is？Orous actism。He've been looking into prompt engineering and he says for specific reach out GBT。

 actually when you say please to it， it's less likely to do you。It in just a choice。

It's there for you just really bossy。It' has been very direct direct with Chad GBT as a very literal bot here。

Or could you please do this？But that's sort of the idea。

 So we'll go through and we'll get all the hand ranks and we'll figure out what's happening with all these ones here。

 Now， I don't want to spend tons of time doing all of that。 I that okay。

 if we skip some of them and not put all of them in。 It is straight。 So let's do that。 So let's。



![](img/1e97eb832ff272c44cb012e8767b6762_6.png)

![](img/1e97eb832ff272c44cb012e8767b6762_7.png)

Similar。Method or I't know， short method that checks。Or a hand with a。Street。

We'll see what it gives us。Right。GPT 4 turbo， here we go。This means something to smart people。

So this one's better than the open AI one that's free， which is still the 35 right。

 you can pay for four from Open AI， there's lots of different ones。Hey， public bull head straight。

 given a list of card， okay， we don't need the list of cards because we have cards， but that's fine。



![](img/1e97eb832ff272c44cb012e8767b6762_9.png)

Right， okay， so let's do straight。And again， this is academia。

 right we're going to cite our source here。Generally， I want like the whole conversation here。

 but GT。Prot。AllI'll give it the first one。All this is。Tump one。Ooh。

 I probably should have done a comment block here， hand， that should be a block。Star。What did I do。O。

 sure。Okay。😊，We can fix this。T。Promp 1。I gracious。

![](img/1e97eb832ff272c44cb012e8767b6762_11.png)

I need a word star or something， this is Pro one。

![](img/1e97eb832ff272c44cb012e8767b6762_13.png)

Sure。That's probably close， all right， have I signed my source？You wouldn't fill me。

 I appreciate that。I always did hate that in school， like I don't know。

 I always worry about that but。I feel like adding a code comment is pretty easy。 So， al right。

 so history， we don't need to get the list of cards。 We already have our list of cards， right。

 So that is our。嗯。Cards， yeah， it's just cards。And then this is Car dot， was like going to be face。

 right？We to buy the nu value， sure to list。Secential cards is one when it is equal to that minus-1。

 I have two sequential cards， if it's three， if it's greater than equal to5， I have true。

He said counter values are not consecutive。Okay， so we're only checking to see if we have five。

 feel like there's other ways to do this， but sure， that's probably fine。If not return false。

 all right， so now we have a straight flush， so this is I don't know， is straight， has straight。

 is it better called has straight。We should rename these then， so let's go refactor to rename。

Hats flush。I like that。Okay， has rate has flush， has four of a kind， let's rename that one too。

Ass for a kind。And this one is after that one， right。Straight。 They should look at a ranks here。

 I put them in the right order。 Yeah， straight flush and then four of a kind， right， and then。

You don't need an else， right， because if you return function's done， so the else is， you know。

 that's okay。Return ranked up for a kind。And then if。Now this one was， is it a flush first。

 no a full house， full house first？So we had a function in here， right to get。

Just the for of a kind out。Here， we could do a similar thing to see if we have a three of a kind。

 Now this feels like a lot of work here， right， I'm going to leave that commented out here。

 Can I do easy okay。Now， if the only thing that's going to be different is I'm going to return。

 check for a three versus a4。 You're thinking to yourself， don't have the same quote twice。

 Tell me right， You feel bad about it。 Yeah， great。 It's good thinking。 So this is has， I don't know。

 end of a kind。Pent。And。I usuallyually I hate N， I don't know。Number of occurrences， number。Of currs。

 how's that？Is that sound right， number of occurrences and we just say， hey。

 it contains number of occurrences。And I can use this now has n of a kind。Sure。

 so has n of a kind4 for of a kind has n of a kind3 and。Has none of a kind， too。That's a collapse。

I Del house。And I've done this several times over the last couple years， so like。

This is quick for me because I've already spent the time thinking about these things。Okay。

 so then we got our full house。 and we're going to do our flush， if has flush。Has flush。Return。

Ranked up flush。Right， and then if。Ha a straight。Turn ranked up straight。OhJust straight。

 there we go， then we got a three of a kind。Yes。Has an of a kind。3。You can return。

Ranked out three of the kind。OkayNow two pair actually gets a little trickier because this one needs to be special。

 we need to check that we have two different occurrences here。

We could maybe turn this into has that of a kind of have a default of one。

 and then you can optionally pass it does it have two of those things。

That feels like a bit of a stretch， but why not？ That sounds like fun， doesn't it， Right。

 So people have an int for。There were occurrences and then number of repeats are。I don't know不。

Repeating preferences， repeating。currences and we'll default that to one so that the rest of my function calls still work。

 but now I can pass this to two so I can check hey if it's two， I need to do a different thing。

So if my number of repeat occurrences does not equal one。Sure， why not。

 so how about if it does equal one， we'll do this thing。Otherwise。

 right I can do this nonsense leak thing here， right？I can do。Number of occurrences， to list。Twice。

I can cheat and just use that link code I had already say， okay， how many times on a group by face？

Do I get？Two of them right do I have two of them group that I face matching this number of occurrence Now。

 if you give it three or four or five， it just won't work you'll never get true， which is okay。

 this will only ever work if I'm asking for how many pairs do I have essentially。Right。Or really。

 that's the number of repeating recurrences if I want here。You got some options。

So now we can check that again here so we can say if。Has any of a kind。For two and two。

Return two pair。And then if has N of a kind two。Theter pair。Otherwise， return high card。

I think we're done， we didn't do tieres yet， but we can get the rank out。

Now the harder part was when we were maybe not the harder part。

 but if we're going to compare hands now。If they don't match。

I'm sorry if they do match rank now we need to go in tiebreak and figure out， okay。

 well what am I doing here and how do I tie break these things。

 So I think we did a couple of them or this all do this do all of them I'm trying to remember here because the tiebreak。

A little bit differently。I feel like。And we looked at these， So for。For a kind。

 you check the for of a kind first， and then you look at the fifth card if you both have the same for because you could both have the same for a kind in the five shared cards always the highest fifth card。

Again，' we'll just leave that as it to do is that okay I I can be mad at me for that again probably just a little bit more chat ED stuff would get us through here if we ask the right questions right but for now I think that's okay now I don't actually know if this will work though right we don't really I mean I wrote some code it probably works here。

We should probably write some tests。Should we just do like two， it's two enough， I think you did two。

 right， okay if we do two。Okay， cool， so let's go out a test here or add a project here。

 so let's add a test project。Test C sharp， there we go， make sure I get the right one here。

Test poker。Why not。是。It's probably fine。Okay， so we want to test tor。Com on， other nows。 Okay。

 so I just want to test a couple hands here。 So let's test which ones you want to do like straight flush should give me straight and flush I should test a full house and maybe a two pair。

So's do test straight flush。Let's do a test so we need to arrange。Need to act。We need to assert。

In this suggested a convention other people might do it different ways。

 I Im very fond of this one because if everyone does it this way， then I know what to expect。

But you can write unit tests any way you want， right。

 there's no rule that means that you have to go like this。

 And some people write some really gnarly looking， you know。

100 lines of code with theerpts everywhere。 And they're confusing。

 That's why I don't like to do that。 But again， it's okay。 It'll work。

 So we need to set up some cards， right， So I'll have my hand。It supposed to be a list of type card。

No。孩儿。What card， there we go， cards。Equals。M。 Cars， we got to add our import here。呃。

Install packet and strike on net。 look at that once like use strike right away。That's fun。

 credit card attribute and strippe， we're going to start charging people real money。

Feel like that might be bad。 That's okay。 So we want to using。No， poker， right？同ker。My goodness。No。

 no。What do they do wrong here， It's got it here。 They got poker hand。 Is it not public。

 It is internal public。Clt over hand， all right。嗯。Less accessible than。あ。So I have an enum in here。

 that's the wrong thing here， I think I probably do。Whered it go？原文章还有。Public new rank， public。

 public， public。I feel like that should be fine， right it's all public now。

Less successful than property。Can I just build it anyway， me just try clean。有。Let me call on it。

ep let me call it。List of card。When do I do wrong here。Super confused。This one。

 speaking public class card。So in the wrongs one， okay， that's why he was yelling at me。

 it was less accessible， yes， okay。How can I do it？Add reference to poker， there we go， using okay。

If we do this the right way， it should be a little happier now。Are you kidding？All right。

 that's fine， so I want a new card to give in。It hard。Given hard do。I reference to poker。

 I did add reference to poker。Add reference to poker。Let me just go ahead and build this one here。

Depenencies， that's what I。 Okay， I got added the dependency projects。Poker。What's wrong with this？

It should't have added it for me， okay， let's remove it here。I hadd a dependency。

 add a project reference to poker。 This， this magic just usually works。

 This is frustrating when the magic doesn't work。Why。 you got a little warning sign why。

 I get a warning sign。It killinging。We've work on unit test。All right， I'm sad。

Everything's public here， right， public？How does this one build？All right， that one builds。

 we try cleaning。Pker card。Oh， wrong version。Cannot be referenced by project the targets。Dotnet core。

 version 7。Did I do the wrong verse？Error reading contents of。Assembly version。

Are the wrong use version6 or something？This says version 7。Right。Version 7， version 7。别的。What。Okay。

 that's real bad。 hangy on， let's just remove this。不。Build this one。看到了。All right， hang on。

 let's go to， let's see what I changed here， let's go back to GitHub。Can always undo if we need to。

 right。But this changed， how did it change to five？Did I do that？And I thought I picked seven， okay。

 so let'm going to discard this one here。And change that one back。

OkayAnd then those should go away and then we can build。Okay， build successful。

 and we undid whatever nonsense we did there。And let's go add a test project again。H a test project。

All that is to test the code that probably works。But that's important， right， It's important。

 Test Por。Emers。That' book already exists。S Explorer。后者。No。

It's called's in the same stupid folder or poker test， test poker delete。Go away。Great。2。

Vis of type card。Cards equals。Can I add my import？Ma reference to poker。Using Cor？All right。

 I'm going to give up for now， I will figure this out later， I'm super frustrated。はい。It hates me。

 it hates me， I made it public。All right， I'll think of that way， we'll do your unit test later。

 forget you。Just go delete。And delete test poker again。Test pokeker， all right。

 we'll come back to that。Assume it works right now let's go back and make some hands right or so now we have poker hand now we need to make hold them hand。

 so let's go out a new class。And new item here for hold em hand。Now hold a hand。

 make this public here again。Has。Two private cards and the shared cards。Right。

 so you can either make a list， you can just have card one and card two。

 which everywhere way you like here， so we'll just say public card。Card one， public card。Pt two。

Probably fine， and then maybe a public list of card or shared cards。Right。

 and then let's make a constructor， so public hold them hand。Given card one and card two。

And maybe even the list of shared cards， right？Maybe we give a list of share card， Maybe we don't。

I don't know。 We got some options。 I guess we'll default it to empty。

 So we'll take card one equals card1。And card2 equals card2。

And then our shared cards equals a new list cards， I'll start empty sure we can go add cards to it if we want because it's public we'll have access that's probably a little bit improper we probably want some good functions around here。

It'll get the job done for now， right？They had to leave public for now。你看。

So I'm going to add some cardsbs here。 So hold em hand needs to be able to compare itself to another hold em hand。

 So I'm going to steal this I comparable bit here。 we're going to implement that interface where we compare itself to another hold em hand。

Excuse me。So it says， no， you don't do this see， let's go implemented here。No， we don't just yet。

Well we can。 So for now， when we want to compare to， I need to get my best possible poker hand。

 so I need a way to get my best possible poker hands。 I'll have a public poker hand。

Method that returns a poker hand for get best poker hand best。Pokerham。Now this one。

 if we have seven cards in the list， we need to get out all 21 combinations here。

 there's lots of different ways to do it here。I'm going to make five nested lists or loops here。

 that's the way that makes the most sense to me， I'm sure we could give up with some other stuff here。

 but that's okay， excuse me。So have a list of type card。List of type card， this will all cards。

Equals new list of card， and we're going to give it a couple of values here。

 so we're going to give it。The part one， we're going to give it card two and we're going to give it the shared cards。

 I don't think I can do that actually kind。No。Start with those。List of all cards。No， don't need new。

哎。No。Card one。Hard to。一个。什么？All current。Why。Foratting， no。

Can only use initialized expressions to assign to array types， tra a new expression instead， so new。

List of type card。O。是。Sorry， I'm forgetting what shortcuts we can use what we can't。

 and they it'll take all cards。And I want to add range of my shared cards。

 so add range will add all of those to this one， so now I have a list of all the cards。

 I have all seven cards。No four hints。First card index is zero。

First card index is less than now this I'm going to cheat a little bit here because I know it can only be01 or two。

 I'm going to say less than three first start index+ plus going I haveve done this several times here。

 but if you think about it for a second here。

![](img/1e97eb832ff272c44cb012e8767b6762_15.png)

If you have seven cards。

![](img/1e97eb832ff272c44cb012e8767b6762_17.png)

We have 0，1，2，3，4，5， and6。 the index is 0，1，2，3，4，5，6， right。If I want five cards at a time。

The first three leave me four left， so the first car will only ever be 0，1 or 2。

From starting from there now， the next card is the next card， so its second card can be one， two。

 or three。Those three， the third card can be 2，3 or 4， the fourth card can be 3，4 or 5。

 and the fifth card is4，5 or6。 So each one of these is one of these three cards I'm going to put in a bunch of loops here。

 So of all the possible combinations here that I can get right I'm going to have。come down here。

 right， the first one be01，2， three，4， and then moves on so0，1，2， three，5。

I don't why I tab over there， that was weird， nope， don't tab， sorry，01。24，0，0，1，2，3，5，0，1，2，3，6。

 And then the next number moves。 I'll have 0，1，2，4，5，0，1，2，4，6。 And then the next number moves 0，1，2。

5，6。And then the third number estimate was 01，3，4，5，0，1，3，4，6，0，1，3，5，6。And then the next numberOOs。

 so0，1，4，5，6。And then the second number moves， so0， two， three， four。

 and five and the last number moves zero， two， three， four， and6。

And then the third number has to move with 0，2，3，5 and 6。

 And then the third number estimate to was 0，2，4，5，6。Now my second number has to move again0，3，4，5，6。

 Now my first number moves， right so all of these were combinations of my first card being  zero。

Right， and I have。同呃。Oh goodness， why doesn't I count rows， one， two， three， can I put this。

 I'll just put this in like VS code。

![](img/1e97eb832ff272c44cb012e8767b6762_19.png)

Because that one have line counts for me， line counts are so much nicer。There we go。

 That's 15 possible combinations。Where's my zoom。That's ugly gl sure， right， and now I have one， two。

 three， four， five， one， two， three， four， six。One， two， three， five， six， one， two， four， five， six。

 one， three， four， five， six。Those are all the possible combinations when the first card is index one。

喂。This one moves。 this one moves， and this one moves， this one moves， and this one moves。

 and there's one last one in 2，3，4，5，6。 none of them can move。

ThatThat's the last one of this here altogether then is all 21 possible combinations。

5 loops will do this for me， or I could just get them all out by index。 if you want to type it all。

 I go for it。 We'll do the same thing here。 But five nested loops right will do that for me。

 So then for the second card index starts at the first card index plus one。

And it goes to second card index is less than three， I'm sorry， less than four。

 because I want to go one， two， and three。And then second card index plus plus。And then my four int。

Third card index。Equals the second card index plus one。Third card index is less than five。

 third card index。Plus plus you got to be careful copy pasting here because this will screw you up real hard and this one's going to be hard to catch。

For。And fourth card index。card index is third card index plus1。Fourth card index。No， goodness。

 Fourth card ended。Int missed an int。 That's why it's red。Fourth card index is less than6。

 fourth card index plus plus。パスパス。And then four hint。Fifth card index。

Eals the fourth card index plus one。The fifth card index is less than7， right。

 and then my fifth card index plus plus。All right， all the way down here now， I've got。Right。

 what am I missing here， missing one。No。だけ。喂。Oh， I closed one there。It'sGoodness。Okay。可以。

Where's my format？And是。Vance document format。 What is it here， format document。E And D。

 control E And D， there we go。 Okay， anyway， so five nested loops， right。

 we're going to get all the possible combinations here。

I want to make a hand so I can make a list of poker hands if I wanted or。

If you want to go about it a different way， you know the very first hand is the rest one until you know otherwise。

 right， when you count numbers， one of the very first things we did is if I give you a list of numbers。

 how do you find the biggest one？ Well， the first number is the biggest until you find a bigger one。

 So my first hand will be the best one until I find a better one or I put them all on a list。

 either way should be fine。 technically putting them all in a list would be a little bit of a waste of memory for purposes we don't really care。

 So we'll go about the easy way， we'll take a list of type poker hand。是不。All hands。

Equals new list of O hand， and I'll say my all hands。Equals a new poker hand。Poook her hand given。

 Oh， shoot。 Well， okay， so then all cards dot， I want to take the cards property， right。New oh。

 poker handle no， what do I need here， poker hand？Oh， no， this is new hand， poker hand。

Hand is a new poker hand。And our poker hand constructor。Didn't take any values。

 So we have to go set the cards ourselves。 for sure why not。 So hand。Dot cards。Dot add range。一份。Now。

 have to get all of these values back out or at least just do one at a time， I guess。

 let's just add my card， all cards。At， I don't know， element at。Oh my goodness， index。

Why can I not use a list here， is it element out？Why am I dumb？It's just square races， right。

 Square races。There we go of first card index。I want us to be like a vector that's fine。

Second card index， third card index。Fourth Gr index。Fifth card index。We'll go out all the five cards。

 not even a new poker hand。 This should give you all 21 possible hands now。

 then what I can do after I have all possible hands。There we go。I can sort it。

 I can take my all hands， that sort。Because poker hand is comparable， it will sort， it uses。

 it relies on the eye comparable， yeah。Get the accident， maybe yeah， can we do a dark map？

Max use the maximum value that nice。 Okay， yeah， I like that。Better than。でま？That's， I like Max。

 Yeah that's good。 And again， all this cool link stuff is just awesome。 this is an extension method。

 which is some of the fun stuff we looked at。 So get the backs hand and just return that right return the backs hand。

All hands do max。 now possibly an no reference， oh my goodness， the thought shouldn't be no though。

 right？Why would it be null？😔，Possible， no reference。No， no。Don't want to do that。 All right。

 I think it's fine。 I use as warning as it could be， but it shouldn't be。Okay， oh。

 because it started them yeah， whatever， it doesn't know for sure this will run， but that's okay。Now。

 this will not work very well if we don't have all of our cards。This will just。

It will fail here because I'm trying to get indexes that don't exist if I don't have five shared cards。

 so we should at some point， you know check。We're all five。

Shared cards and like throw an exception if don't have five shared cards or do something else or we can we've got lots of options right。

 but for now we just admit that it's bad right maybe that's to do。All。

 so I can get all the possible crs I can return the max hand。 So now to compare to。

 I'm going to return my gi best hand。Is。Dot compare 2。The other dont get best hand。

Why is that knowable， I don't want knowable？That's all I do is compare the hold of hands。

 then get my best hand， carry to their rest hand。Because。Fally compared to him poker hand works。

This will return greater than if I'm bigger。0 if I'm equal to less than if I'm negative So we're just doing compared to all the way down down the chain here。

All， E and D there we go。So that's sorted。 So that's our hold of hand。

Not actually too much more to it than this， right the hold hand class really is just to generate its possibilities。

And there's probably a different way we could have done this， but that's fine。

 and we compare just we already did the compare so we did the hard work here。

 I actually know what my best hand is。All right， so I get hold hand。

So now we can go through and so we've got new hand so we want to show my hand and then the other player's hand and we have options if you want to hide it and make it actually like look nice as a hot seat game。

 we can switch seats and then click turns and fact can used to play civilization on the same computer and have to sit in the same seat I'm that old yeah that's okay it was fun though。



![](img/1e97eb832ff272c44cb012e8767b6762_21.png)

All right。So what do we need so now we need to do the rest of the game piece logic so I think we have。

Game classes， then we need to figure out how to update the display separately from that。

 hold em hand as two cards， you calculate the best possible five card hand， give the shared cards。

 you implement I comparable to the other， hold em hand。Cool， we can do that。

 Poker hand has five cut hand' comparable compare poker hands。 We did that one first。

 We just did that one。 Now we' got to wire up our。😊，Buttons to do the rest of this here。

 right interact with we can have bets and we show the share cards and these sorts of things here。

 right？So we probably will have a player class。

![](img/1e97eb832ff272c44cb012e8767b6762_23.png)

we'll track how much money they have because we were supposed to have so much money here。

 so we might have any class for player。Right，P class for player。And they might have a public hintt。

For。I don't know。 Money。是。Maybe not make this a get set right property？It's probably fine again。

Just letting someone tell you how much money they have is probably bad in the real world。

 this is just a game here。Heres。And give themselves。Internet money。差吧。I don't know。Sure， we。

 we could have all sorts of other rules around how we set players money and give them money and。

 and make sure that they've actually paid us and you know。That's okay。

 Let's be what we want to do here。 So they're gonna have some money， and then。



![](img/1e97eb832ff272c44cb012e8767b6762_25.png)

Probably have a name， right playerer one， player two， What else do we need here for players。

 right start with $100 as pay their totals in the UI。Just better dollar round。There's some be。

 rotate the first player reach round。 first I can better check， and then you call or fold。

 If you check go to the next card。 Then we suppose the share cards on， more betting， fourth card。

 more betting， to car more bedding。 So it's something betting should be something that we can repeat。

Distinct from what's on the board。 right， Just call around for betting it should know who's the first player。

 you should know who the second player is。 We can turn buttons on， turn buttons off if we want。

 got some fun things。 right， So let's start with。

![](img/1e97eb832ff272c44cb012e8767b6762_27.png)

嗯。Skiip theres a hand， right， So we'll have a public。Hold of hand。Hold them hand， sure why not。

 we can get and set that。None， oh that's right， Okay， because we don't have a constructor。

 so this shouldn't。Should be not nu。Yeah， I guess we can just start hands every time we start right so we can have a public player constructor。

That says hold them hand is a new。Pold the hand。But hold hand needs two cards。Oh goodness。

 so you have to be able to await to deal cards to the player to do this。

That's can be a little bit annoying， we can either like give a deck of cards to the player。

 this feels a little bit obnoxious， so maybe we just make hold them hand be null。To start。

And we just deal with it。No literal and non noble reference。 I'm going to make it knowable。

Noble hold answer shirt， Why not？ So if we want to have a deck of cards。

 we can have a class for that and didnt we do deck， We didn't do deck already。Duck here。

So deck has then a。Pably。Didn't we do it？Let we do it in carner or something？

If did another program you might have dealt inside。And so you' out your former。Oh， that's right。

 yeah yeah。いかの？Yeah， okay， so we'll just steal this to make our deck， right？Probably。

 I mean you don't necessarily need a debt class， we can just manage with this， it's probably fine。や。

Yeah， I'm going to steal that for deck because I like that idea here。Yeah。😊，List of cards。Now。

 I probably want this to be private because。I don't want people messing with my list of cards sent this。

Again， it's a little silly， but that's okay， so we got a list of cards here and then we'll have a public card。

Draw card。Now I probably don't want cards of zero， but I could if I shuffle my deck。

 so cards not shuffle， isn't it？

![](img/1e97eb832ff272c44cb012e8767b6762_29.png)

Goodness， there's a shuffle in here somewhere right， sharp。

With the B AI is going to compileile that's going to do it a for me here， randomize a list。Alright。

 that seems obnoxious here。 So we'll cheat。 We'll do a different thing then。

 So instead of doing that， then let's make a random here。 So we want a private random。



![](img/1e97eb832ff272c44cb012e8767b6762_31.png)

Random， and we can initialize random。 new random。 So using a random number generator。

 now I can return。Cars dot move at。Random dot next。And I want from zero up to。

The max value that is not inclusive， so if I want the cards。 count。在 one。Goodness。

Cards that remove ats。Vvoid to poker card。Oh okay， so sorry remove， removes it can？啊。

have to get the value at there first。 Okay， so I'll get the value there first。

 So instead of returning。Get the card。Card equals。Cards at oh my goodness， three steps then。

This was shuffled a bit easier， stop。So we'll get in it for random card index。

Will be cards that next given the card count， then we can pick the card at the random card index and they can remove at the random card index。

Miing some semicoons here， right？Turn card。Goodness， gracious， so pick around a number。

 grab the card at that index， remove that index， and return it。

So I should just draw a card or deal card， maybe deal card。We'll call a deal card。

Then I can make a new deck and I can deal cards off of it。

 I probably won't run out given this is Hol them and I know there's only going to be nine cards ever that we're going to use。

Again， you know， it'll crash if I run out of cards anyway， so that's probably okay。Al right。

 so now in my。For here， let's go to the form code。 I want to make a new deck。 I don't need the ran。

We did that right here。I had the same code and I'm feeling bad now， that's okay。So make a hands。

 This is。We'll make a player， right， so we have player one。

Player playerer one equals a new player and player player two equals a new player at a deck deck equals a new deck。

 great player one dot cards， hold them hand， right？Card one equals deck dot deal card。

That's a function call。And player。2。Harard one。Back to card， card one。Ander repeat for Car2。Caroon。

 cartoon。That not like that might be no， I not know， right？It is nu。あ行。We may hold them hands silly。

So if it needs them in the constructor， we have to pass them in。Separately。All right。

 so it would be null because it's nice that it's warning me it's going to be null here。

 so I need to set them to a new hold them hands。 so this would be player one card。Hard。Ner one。

Theyre one card one。And a card， layer two， card one。啊。All right。Cart2 and cartoon。Allright。

 now I can set there， hold them hand。 So player1 do hold em hand equals a new hold em hand。

Given player 1。Card one and player two， player one， card two， there we go。

And player 2 to hold them hand equals a new hold em hand。Given the player two card one。

And player two， card two。2。And then hand label， this will eventually need to be the other player。

 but that's like player1 do。Hold a hand two string now hold a hand doesn't have a two string yet。

We didn't write that in here， so the Hol of hand should have a two string。That like string。ほら、たいて。

Pide string two string。One our turn。Forted string of。Part1。And part two。

You guys who do images are amazing that's more than I want to tackle right now Yeah when you're writing the code and ask that like blue like checker bar inside the screen that has to do with the code go。

Yes， well so this is modified and not saved。This is one command just can once since I' just been clicking through。

もす。To do what I'm saying， to commit that because I'm not on what I'm。If it's important or not。

 but I always playing the bars to that。So you can， so Visual Studio has integration with Gits。

 you can go to Git here and if you're logged in， you can go commit things individually from here。

 you can commit as much as you want or if you have Giub desktop。

And you just save your work and then just push there。

Yeah or you can go to the Gitub desktop and commit from here。

 so I love that you want to commit a lot， that's a really good habit， that's awesome。

I tend to ignore a lot of these colors sometimes they bother me and I pay attention to them。

 but these ones are like that's fine。 It's just a nice little visual cue。

 you haven't committed in a while like as this bar gets real blue， go' commit。Um that's all yeah。

 there's probably I think there's probably a shortcut here， right we could do a commit all and。嗯。

Something I'm sure there's。Shortcuts， we could look it up if you want。

 like something quick more than just a little bit of a control save but。嗯。All right。

 and then I don't need this face value count thing。

 I don't need any of those right because that was just our example code， this was all from ChatGBT。

 so let's go comment that out。Okay， so I have the hand label for the player。

 This is their first hand and maybe we had another label in here then for the other player。

 So let's go rename this one here。 So let's go。Every name I think I can do it right here right。

 this is oh， that's the face count label， where's my other label？Hand label， there it is。

 there's a hand label， so this will be about player one。And林mo。

And then I should probably add another label here for player two。Or something。

 let's go to our toolbox， grab another label。Somewhere over here， we'll call this the player two。

Fdly， well again， you eyes， I just I apologize they're going to be awful because。

This is not what we want to focus on right now。可以。And then go back to our code here。

 so that our player2。Player to hand label text is my。Player two， hold of hand， do two string。Awesome。

Now， I need a place to show the shared cards。 So I'm going to go back here to this one here。

 I'll call this the shared cards。 Maybe this will be my shared cards。Lvo。Okay。

 so if you rename it here， notice when I renamed that first label， the player one hand label。

 it renamed it inside my code。 Its like right click refactor to rename it'll。



![](img/1e97eb832ff272c44cb012e8767b6762_33.png)

It'll rename it everywhere for you， you don't want to go do that by hand， that's all。

So weve got that one， so then we should start some bedding right so I deal my cards when I click my new hand。

And then I probably want to turn that button off right the new hand button。That or enabled is false。

You can't click new hand now right until other things happen。

 So maybe then I want to go turn on some other buttons。

 So maybe we have a label for let's take a label。For。Is that the new label， I just grab that。

 all right， that is， this will be a current。Theylay are a label。Sure。And current player。

Sure went up and I'll put this somewhere，Again， we can fix this all later， it's okay。

 we just want to get this started。So then I want to set so my class probably used to know who the current player is because we'm going to be alternd this here。

 so I'm going to have a player current player。And then when this starts。

 I'll set current player player one。Current player。Equals player  one。Great。

 so now we have player one。So I'm going to take my current player label。Text。Currentt player label。

Next， we'll set it to。Current player。Now， there's a really fun thing you can do in Sea sharpp。

 I don't if we've looked at this yet。 I feel like it was like briefly mentioned one of the chapters。

 you can say name of。Player1， and it will give you the string representation of your variable name。

 It's not pretty， but it's a real quick way to say， hey player1。

Without having to type it in and change who it is your own our name of current player。

 right is it current player？That might not be yet shoot。YouMight just give me current player。

 let me see。that was gonna be so fun。Yeah， new hand。哦。Feel card is empty。 Do we not add the cards？Oh。

 I made the cards here， so I not have a local variable。Here we go。Try that one more time。Oh yeah。

 yeah， okay， some term players shoot， okay， we're close， we're close。If current player， all right。

 well I've have to build that work， I can't use my name up then， that's fine。

It was going to be fun so we can say， hey， if。Current player is equal to player one。

Then current player。Is。Ner one。Otherwise，' player two。Oops else， there we go。Here too。

Not great if we have lots of players， right this is not。

Maybe you have some sort of list of the checks or I don't know what whatever I wanted to do here。

 but now it should alternate。I should say player one， all right， player one。

 So player one has six o'clock and nice of diamonds， player two has five spades in Queen of hearts。

Well now what right now we have to do our betting so we need a button for betting。

 so we'll go back to our game here， well have our button for betting， go to our toolbox。

 have a button for be。こび。嗯。And then a button for check。Check。All right， so this is the check button。

This is the be button。So we can better check when we get have a new hand and then if we click bet。

 we probably need a place to have a show to pot too， don't we？So we'll add another label。

Here's the pot label。And let's give this the pot label。Oh， no， sorry， part。Someone out here。

All right， so when I do new hand， then we should take away some money from our players。

Probably don't actually want these to be set up every new hand because they have their amount of money。

 so I probably won。Player， player one， let's do that in here。

And then I want to actually create them in my constructor。Or my initial I。

 which is pretty much like the constructor， here for player。So now when the new hand button is click。

 the current player should alternate。So I can look and flip this。

When I'm saying who the current player is， I guess。I won't have to do that twice， that's fine。

 so if the current player is player one。I have to set it to something， don't I？

That's annoying what I want to do so if it's player one。So player one。Yeah， that's fine。

I don't I want to set current player， probably not now， I can do it。

 we'll set current player to player one， current player equals player one。

We'll figure out after we finish the hand we'll change who the player is， how about that。

So every time we have a new hand， we get a new deck， we deal some cards。

 we set up the players hold them hands， we should take away their money right so player1。 money。

Minus minus and layer two that money。Mus minus。

![](img/1e97eb832ff272c44cb012e8767b6762_35.png)

We're going to do both layers。That we said for the first one。Each player bets$1 each round。



![](img/1e97eb832ff272c44cb012e8767b6762_37.png)

You can be more if you want， and you can better check。There we go。

 So each about a dollar so that our pot， then we should probably track the pot so we should have an ink for pot。

0ero。What's that part up two。And then we can set the pot label。NotTex。好。O。Has a termpolated string。

And then we can turn on our button。 so maybe we initialize we take our bet button。Enable this false。

And the check button。Enable this false and maybe turn these guys on if we hit new hand。

We turn off the new hand button， we turn these ones on。So pleasure can do something。Let's see。

 now we show these good buttons that when I hit new hand， okay now we can better check。

So they don't do anything yet when our pot $2 great。

 so if we check then we're going to go right to the next round。Right。

 so somehow in here we need to check which round it is to do some round work。

 let's after seven already shoot。We were so close， we。Probably like 15 more minutes will be done。

 should we take it break now， spend an hour。Or you want to keep going until we're done？Keep going。

 all right， we'll keep going on。Al， so probably something that tracks around， right， So。

Round to zero And then when we hit new hands， we should set round equals0 again。

I should put these in the initial item， and I keep telling everyone to do that。It that pot is zero。

 round is zero。I don't need player here， player here， okay， now we actually use our initializer。

 should be a little happier here。嗯。Our constructor， so pops two for the new hand。

 we know what the pot is， and then our round is zero。 So now if we want to check here。

If they click on check， we just go to the next round， so we'll take our round plus plus。

And then we need to deal some share cards， so my share cards。

Probably need a list for those shared cards， right， so we'll probably have a list of cards。

Card for share cards。And then we'll make our shared cards。Itals a new list of cards。

 so it's empty to start， great。So if round is one or。I don't want less than two or I don't know。

 I'll say one， sure， that's fine， we're going to deal three cards。We'll take our shared cards。

Add I'm going to add our。Dck dot deal， oops， we not make deck。

That actually a class level variable too， so deck deck。呃。You should do that in。

I think making a new hand should be fine because we can't get anywhere else until we make a new hand which sets deck。

 you could initialize， I guess we'll initialize it to you just。Just for funies。

 but we I can do it every time you click new hand button。

 So she gives us a brand new set of cards here。So I can take my duck。Not deal card。

So we'll add three cards here for round one。Y card if round is two。Round is two。

 then we'll just deal one card。And if round is three。There's three， we'll deal one card。

 so this gets me all five shared cards right when I click check depending on what the round number was。

coolol， so this should progress essentially to the next round and really this is going to happen if they call。

 if the other player calls or a hit check。So for now， it's fine here。

 but eventually I'm going to move this to a place where I can either have the call button do it or the check button do it。

So both ways ought to work here， and then if I want。

 I can make this this button can actually do double duty， how about this is the check or call button。

So it'll start as check here。 and this will be the be or。I'm sorry。Be fold， maybe。Sure。

 we can make them do double duty or we could add two different buttons either way should be fine。

 so if we check then we just go to the next round。Great。

 so we should be able to get some shared cards that we need to set that shared cards label。

 So shared cards。Label text is shared cards。And then。4 for each。Card card and shared cards。

You share cards。We'll take our shared Car label text。

We're going to add to it then the card two string and probably a plus a space。 It like spaces。

 so we'll set it to share cards to be empty to start， and we'll just keep on app here。

 So we'll pen all three cards or four cards or five cards or nothing to start。

 So let's see if we can。Check， so we'll do a new hand。 We'll check。 We get some shared cards。

 We get another shared card。 Alright， it gets little maybe we should do new lines then instead of。

Instead of spaces because that gets a little long here。So King of Hearts， E of clubs。

 Queen of diamondmonds， King of clubs， and then nothing right。

 because we only said if his round is one， two or three。so I can click checking at all I want。

 it just won't do anything for me which is probably fine right so it essentially goes to the next round as soon as I check the next persons automatically going to call。

 nothing it needs to happen here， but if I bet now now the other player needs to respond so bet needs to have something happen。

So， I'm be。When I click on that here。So we're going to say， okay。

 now let's change our bet or call button text to this will be fold here， so I give an option to fold。

嗯。If the bet recall。Text is equal to that。Then we'll flip at the fold。Otherwise， we'll flip the back。

This feels a little silly to use the same one twice， but that's okay。

 we'll just have a little fun with that is' okay instead of having more buttons。

Or would you like different buttons？Same button。 Okay， we can reuse this button。

 So if we're betting then。AndNow we're going to flip this over to this we'll take my current player money minus minus they is be dollar。

 right we'll take our pot plus plus pot goes up a dollar。喂。Okay， so took them anyway。

 flipped it over， now it's up to the next player to decide what they want to do if they can either fold or they can call。

So if it's not bad， it must be fold， so if it's fold， we'll take our current player currents。No。

 goodness gracious。した？Currenturt player。The money。Forしこ the怕。So if the other person folds。

 the currentplay gets the money。没有。Sure， that was pretty quick and we'll set pot back to zero。

I guess later or maybe and then turn back on the new hand button。So your hand button enabled is true。

 turn these ones off。It's be true。 Turn these buttons off， false and false。哎。

So if this button turns to fold if it was bet， and then the other button should turn to call so my check。

Recall button text should turn back into call right because doesn't mean check or call。

And if it was full， I'm going to put them back to the way it was before it was checked。I don't know。

 It feels a little silly using the buttons， but that's okay。 We're just having fun with it。

So if they're betting， they bet a dollar and now it'll turn into folder call if it was folder call and they clicked foldold。

 current player gets the money。And we're going to turn on the new hand button and then go to the next hand。

Player folded， great， now we can deal a new hand。Okay， so that one's pretty good。

 So now our check button， this was if the text was checked， I guess that's a little bit ugly。

 but sure， you can say if。The check or call button。That text equals check。We'll do this thing。

Otherwise， most have about a call so that I'll take my。Other players money and take out a dollar。

 So if the current player is equal to player1。We'll take player two， money， minus minus， and pop++。

Otherwise， it goes to the。Por one money。Minus minus plus plus。

And then we should set the button back to。Then check。Because he called。So if they check。

 we just go to the next round if it turned into a call button。Let's call， take their money and go。

 I think probably should check to see if they have enough money。

 these sorts of things we could add in some checks here later。Does the player have enough money？

That's what to do。 we can tackle later when you run out of money。

 the game should just be over at some point。 So that gets a little tricky right when you're down to $0 and you have to make sure that they can only bet one for the hand and those sorts of thing。

 but that's okay。 So now we want that pot label to update and the player money label to update。

 Do we have， We don't have player money label anywhere do。 So we should add in。

bit what labels do we have here we've got the player hand label， so we have like player money labels。

 current player pot money， yeah， we can add some more labels， I guess。So we have player one label。

 player one， one money label。And I play our two money label。It copy paste。

 I paste is so slow sometimes here。 I don't know why。Not a player two money label。Money label， right？

All right， and then probably set those text to nothing。We're player one money。There was money。

And player two money。Okay， so then we probably need a place to update that and if we're going to do it in more than one place。

 right， whether or not we're。Changing their money here or not。

 we probably want to function for that so private。Up they declare money labels。There one money label。

Not text。Equal to。There one money。Per1。 money。And player two money， player two money。

Player2 money label， player2 money， Player two's money， player two's money。 cool。

 Let need update the money label at the end of each of these here and the end of each of these。

Regardless of it was。Whichever one here let's go ahead and do it， we't take their money labels。Oh。

 no errors。Semicolon， there we go， update the label， I this another semicolon， yep。This one' semico。

Oh probably should have done that in the constructor too then right you should update the money label。

Probably only do new hand， maybe new hand don't。Sure， we'll set that in here。

Just want to make sure it gets updated somewhere here。Sorry， why don't I pay enough money。

 don't they start with $100， They screwed it up。Oh， I didn't start with any money。 oops， so money。

Here's 100， there we go， she give our players some money。No， they have money to play with。

Okay not 100。Shouldt have taken the dollar out of each， right， my new hand？

Your hand should have taken player money out， right？Minus minus。Oh。

 is they updated the money labels first？I update the money label before I take away their money。

They still have all the money， that's just an order of operations here。

right now they have $99 a pots too and if I bet now player one lost a dollar because it's oh I should have updated the pot two。

 I should update a pot with player money label。We'll just call this update money labels。

And pot should be pot， there we go and put that in here。We'll update them all at once。Let's try to。

New hand， if I be a dollar， yeah， now power goes up to three， What do that。

 now I can fold or I can call so if I fold。Player gets the money， ta goes to 0。Looks okay。

 so if our new hand that fold， player wins a dollar， be fold， with player wins a dollar。

 be fold player wins a dollar。AsSince as we go okay so far， how about if I check？Oh。

 didn't change it。 Oh no， check just goes to the next round。 That's what we expected here， right。

 so that's fine， but if I call， ohll turn it back， So we need a little bit of logic around what round it is to figure out when we're done when we call on the third round。

Stuff should happen right， So let's go see where we doing our call。 So whenever we do our call。

That was。Check our call， right？嗯。If the round is three， right？We should just。

 we should say who wins and then turn on new hand， I guess。Round is equal to three。

Let's take our new hand button。An is true。And we'll take our button call buttons。

 turn those to false， or I turn those to false before。here。We'll set those defaults。

So if round was three， this is a round over。The sort of thing。

 this would be nice to have some sort of logic in like a round or a game， I don't know。

 some putting it in a class might be nice， it feels like we're putting a lot of logic in our buttons。

 it feels a little bit bad trying to get all the points for youI just interacts with it but。



![](img/1e97eb832ff272c44cb012e8767b6762_39.png)

![](img/1e97eb832ff272c44cb012e8767b6762_40.png)

I don't know， it's feel a little bit bad， but it's probably okay。So now once it's round three。

 then we have to say who wins， right， So we have to see which player wins。 So if the player one dot。

Pair to player one up。Hold them hand and we'll clear one to hold them hand。Comparare two。

Player two do hold them hand compare to， nope， I sorry just compared to that， hold them hand。

So if it's greater than one or greater than zero。Player one wins。

 so we should spit out somewhere the player one wins。But like a result label。

 I don't know what labels do we have now。Or would be a good place for that。 We can make a new label。

 or。Pin in the pot label。 People put in the pot label。

Oh we don't update again though shoot we need a new label， we'll make a new label。Label。

This is the round over label about that。We'll set the text of nothing here。

And then we'll set our round over label。How over labelbel thatt text to。Pyer one wins。mens。

Oh goodness wins。Exlamation mark。I want to be excited Elsif。They compare to and it's less than。0ero。

That's player two wins， right？So if player  one wins， then。Pear1 do money。Plus equal to pot。

 pot equals  zero。Otherwise， it's player  two wins， right， and then player 2。Pear two。

 dot money plus equal to pot。And then the pop equals zero again， sure， player one wins。

 player two wins， they get the money who wins。Otherwise they tie， it is possible to be a tie。😊。

If it's a tie。Then。They both get their money back， right， so we'll take player one money。

Plus equals a upon divided by 2。And the player too money。

Pot divided by two particles goes back to zero。They should have they get their money back because we're only betting a dollar here。

 this one's pretty easy for us to figure there。Okay， so that is only on the third。Round here。Now。

 that's when we call。So maybe this should be。If we called them into round three or we checked a third time。

 because both of these things should happen we do our last check。

So let's take this and go extract as a method here， this is round over。

Okay so we can say round over then in either case， whether or not we checked or we calleded。

So if we checked and it was round three， oh， it should be round four then right else？

If round equals 4。Then the rounds over and if you check the very last time then the rounds over at round four。

也是。Was zero became one， so round should go up when we call as well too， right not just when we check。

So， if we。口。Where did that go in here， So this is。R。That were。Goodness thats this one。 no。

 not round over。 It's this one here， right， This is check button So goes check。 It goes up。

 Otherwise， it was a call。So I guess if either way， then we should increase the round。

Whether or not it was a check or it was a call， both ways should increase the round number。

Whether or not it was a call button or a check button， it should go to the next round。Right。And。

Actually， we want to deal the cards no matter what happened， right？So。It's just if it's a check。

 then。We don't charge anything if it's not a check。

So I think this is just just going to happen at any time here， no matter what。

 And then this is if my call button。Check or call button。text equals call。So if it was a call。

 then I have to charge the money， if it was a check， I just advance。No matter what。嗯。

I going have to charge the money first， right， let me see。Before I say the round is over。

 we should set those。So if it was a call， do that。And then if the round was four。

Make to be round over。Let we can go do。Those all have round is0， round is one， round is two。

 round is  three。We increase it first， so the first time when we have no cards， it'll be one。

 we'll add three cards， it'll be two， we'll have the fourth card， it'll be three。

 we have the fifth cards， it'll be four when it's done I think it's four。We'll figure out。

 we'll see if that works or not for round over。We'll update our money label， see it goes。

We'll do new hand。 So if I just check three times 1，2，3， I have all five cards。

 the next time I check now， we should to see who wins。Oh， oops， I forgot to add the cards。

It'd be useful if I added the cards so in our form here。Yeah。

 come on when I go add them to the shared cards， I also want to go add them to the。

Hold them hand shared cards。哎。Or if I want to cheat here， I can say， hey， my shared cards。

 so we should say shared cards。Clear， clear the shared cards。And then have to make the hold of hands。

I can say player one。Do hold them hand， dot shared cards。Here's the shared cards。

I can make two lists pointing to the same location and memory。Sort of cheesy。

 but it shouldn't work now right because they're both lists again， this feels a little bad。

It was bad， but。Any copies？And don't think wet I don't think we want three different copies。

 I think we want them to use the same reference here， we just want to make sure they don't。

Don't change them， right？Your hand， check， check， check， check。Oh okay。

 object not set to instance of value， the other is definitely a hand。Get best poker hand。

 is that not giving me something back？Get must poker hand。Here to。WasRo over， what's not？

Get best poker hand return null， oh， okay， get best poker hand。How did they return a k null。

 poke your hand？And。I never added the hand to the hands。All hands up and the hand。

So if I have a list of hands now I can probably figure out which one is the best one here。

 let's try that。Your hand。Check， check， check， check， check。That label is' in the label。

 but it came out as a tie， it looks like here， let's see where is that label？The round over label。

Should make that like openness。I it like up here or something。And why don't we change this text here。

 we change this font to make it a little bit bigger because this is this one's important， right？

New hand， check， check， check， check， play one wins。Hey， new hand， oh。

 so new hand should clear that then right， so new hand should take our。I over label that text。

Set it to blank。RightaiWe we start a new hand？New hand， check， check， check， check a tie。 Okay。

 so a tennis spades and a nine of clubs versus an80 clubs and a tennis clubs with 2，9，8，3，4。Two，9，8。

 three， four。10 and 10，9。 This should have a pair of nines， right。嗯。

I guess we should say what our best hand is， that'd be nice？Let sure what our best hand is。

Best possible。 Okay， because we return the hand。 We should go to do that。 So let's do that。

 So let's take our。Round over label， where are we setting that， so on the round over。On round over。

Take the round over， text。And that we willll take our round over label。Text， I'll add in。

A new line and player one hand。Is。Layer one， hold them hand get best possible hand。

And then we can add in player two's hand as well。Player two's hand get best possible poker hand for player two。

 Sure's try that。So you can figure out what our hands actually were here or what our game thought our hands were。

that overwrode our first thing here。A three of a kind and a two pair player one wins， okay？

That worked out。 I's going to move that other label now。 Wheres our。



![](img/1e97eb832ff272c44cb012e8767b6762_42.png)

Player one hand label。Per one hand labels move that down to like over here or something right。

 player one hand label and。Your two hand label。Was was probably close。New hand， oh no。

 they're on top of each other。Let me just move that down a little。は。这里。

So knowing when I don't have text there， I'm sorry。 so two pair of flush。Player two wins， okay。

 that was good， new hands。It must have been the tie when they tie I probably screwed up。

 they both have two pair。So they have seven and 10， five and 10， the pair is 10。Kings and tens。Okay。

 we never finished the tie break， right， Ten the clubbes to hearts Jackie King， Jackhart， oh yeah。

 no， that would be a tie。We'll do some checks here another tie with a single pair， two of hearts。

 a of spades， so I don't think we finished our pair logic， right？This is a pair of jacks。

 no pair of8s， yeah， pair of8s， So this one should have been better but again we didn't finish the logic。

 so that's probably okay。They are two ends with two pair versus this two pair。

We have a higher pair we might have figured out the pair thing I don't remember we didn't finish all the logic here player one wins。

 let's try betting and I can call I can bet， I can call。

 I can bet I can call bet and call and we finished our call seems okay。

 player two wins with two pair So I think we're pretty close here now。



![](img/1e97eb832ff272c44cb012e8767b6762_44.png)

What do you think do we get most of everything？Mostly working。F todos。How does it feel？

That close to what we got and then do images， a lot of folks do images which is awesome， super fun。

 looks much better than mine and that's great So when we come back for a break。

 I'll show you how we can turn this into generating odds。This should be fun。

 and then we can talk about databases， which is even more fun， promise with lots of fun。



![](img/1e97eb832ff272c44cb012e8767b6762_46.png)

We take a break。All rightI'll just pause the video and we can do it in two separate segments again。



![](img/1e97eb832ff272c44cb012e8767b6762_48.png)