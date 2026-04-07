# 【全集】密歇根大学-C#游戏开发入门-中英字幕-1080P-p17-Lecture-17---扑克牌手牌与异常处理--BV1zVAazyExs_p17-

![](img/9832b4c3f637ce48ed90d1bed529770e_0.png)

All right， happyy Thursday， One housekeeping note， I did add the lab safety training link here。

 So if you'd like to get access to the game lab with your I D card with a badge in。

 you have to have completed the lab safety training because。Computer labs count as engineering labs。

 and some engineering labs have dangerous chemicals。We don't have any in our lab。

 but you still have to learn about them。It's not terrible， yeah。So I am part of the Game De club。

 sorry to a。To my president， you want to just send that same certificate to you。

If you send me the certificate， I can submit that with a request for access。

 and then you get access to the game lab。If you already have access， great， you don't need me。

 but if you don't have access， I need theer。 Y， Yeah， so take the quiz。

 you can go through a PowerPoint you click through。

 You can keep the PowerPoint open while you take the quiz， which I would strongly recommend because。

Please don't memorize any of this nonsense， take the quiz。

 you get an email PDF Cert I need that PDF certificate that has your name on it when I turn in the request for access and then you can badge into the game lab it is Dr。

 Bruce Maxim's lab， not my lab， please don't break anything because。If stuff starts getting broken。

He's less inclined to let me let people in。 So that's all just you know， be kind in there。

 Lots of cool stuff in there， which is fun。 and is a nice place to hang out on the ELB。

With good chairs， they got good chairs for sure， right。

A couple things todaym not I got to get home a little bit earlier my wife is not feeling well at home。

 you don't need any of the details， but I got to get home sooner rather than later so we won't go all the way till 845 I'm sure everyone's disappointed here。

So we'll get through some advanced topics I want to talk about the poker hand class I'm not going to do all of it here。

 but I want to show you some of the things we can do with it and how it gets to use that i comparablear interface and then next week we'll finish up the advanced topics we kicked the due date for this out until much later。

that's fine。If you get it done early then you actually get a break for spring recess and nothing done to do there if you don't。

 that's okay， there's also the midterm， this is not designed to be long right ideally I could sit and watch you take it but I don't want to do that because it's terribly at all so if you wait until that you'll have the midterm man the project to do。

It's up to you right so I'll let you make those choices there。 And then if you are working in groups。

 I think I got a couple of requests for shared repositories。 I set a couple of those up。

 Let me know you're you're also welcome to do it the old fashioned way and not have a shared repository and。

Share files however you want to。 I wouldn't recommend that， but you can， right。

 It'll still get the job done。And then come back in March and we'll move on to new stuff that we don't have a book for。

Blitz through 51 chapters of this book here。You know。

 one through 14 was really quick because it's like here's how you code stuff that you've already taken semesters of before。

 so the interesting stuff is like 15 to 51 there's still a lot of chapters， but that's。You know。

 pretty quick， hopefully again， let me know what you think about the book， I like it。

 I like that as's cheap and I think he does a nice job of it keeping it up to date because。

Other textbooks。They'll update new editions every year， but not actually change anything。

 and that always irritates me。 So I think I've got a little vendeta out against Pearson because they're just awful。

Thats okay。All right， so let me pull up a visual Studio here。



![](img/9832b4c3f637ce48ed90d1bed529770e_2.png)

And then。Make any project。Lets do。Should we do a form。 We should do a form。

 Forms are fun because we can do some of the cool new stuff and。😊，Talk about the class here as well。

 So make sure I put in the right folder， though。 So here will be。

So we'll just call this one poker for starting。

![](img/9832b4c3f637ce48ed90d1bed529770e_4.png)

And then we go grab a copy of the book here。

![](img/9832b4c3f637ce48ed90d1bed529770e_6.png)

There's got it， there it is。So lots of fun stuff in advanced things。Which is pretty cool。

We're not going to get super deep on all of these， I want you to know that they exist。

 I'll give you a little example here， Lambdas people love。People love using Lambdas。

 you'll see a lot of this in C sharpp this is what you'll usually get when you ask the chat bot for stuff。

 uses Lambdas。So definitely worth spending some time on that one。

 Events and delegates are really cool。 We'll go through a couple of the cool features。

 Hopefully tonight， If not next week we can get into those。

 We'll talk a little bit about asynchronous programming， Not too much there。 Again。

 asynchronous programming is rather difficult。 There's a whole joke about it。

 Someone have a picture on a wall。 Did I show you that before。 It says you must be this tall。

 very asynch code。😊，I always laugh at that one because I think it's funny。

We'll spend a little bit of time on that next week for sure。 We won't get to that tonight at all。

 So we'll probably spend some more time looking at events and delegates and Lambda expressions tonight。

 and'll at the pokegerham class， and then we'll save some of this later stuff later。

 later stuff for next week。 And then compiling。 That's just a fun piece。

 I'm not gonna spend any time on that。 And you can read it if you want。 It's really interesting。

 I'm glad people care about that sort of stuff。😊，I don't care how the compiler works。

 I'm just glad it works。But really smart people know how it works。

 they understand it and they make it do really fancy things and I love it。

 which is super cool apparently we have a whole class on compiler design or something like that。Sure。

 that's really neat。And then publishing， if you actually want to publish apps。

 a couple routes for that as well， which is a lot of fun。

 Microsoftcast wants everything to go through their store nowadays because they get a cut of I'm sure。

 I mean it's。F， you know，s an easy thing。 We'll we'll get there。 Allright。

 so let's start off here making a class because that's what we do here， right， Everything is classes。

 And again， I like one class per。 You don't have to do that。 That's what I like to do。

 That's what we're gonna to do here。 So I'm gonna make a card class to start here。



![](img/9832b4c3f637ce48ed90d1bed529770e_8.png)

So the card class。It really just has two things， it knows its face value right is an ace， a two。

 a three a four， or five all the way up through king， right and then what suit is it？

So you probably remember this idea of an enum from CIS 200 I think we covered it in 200 and enum is a nice way to put a name to something。

 so I've got a， you know there's a constrained set of possible values in Eum is a nice way to use those values without having like the integer 1 of the integer 2。

 the integer these magic numbers I can put a name to things and then there's an added benefit with enums is that they actually are stored as numbers we just don't have to do all that work ourselves so it's faster for the system to store them because storing something like a string if I wanted to store the string hearts for my suit takes up1。

2，3。I can't even spell like six characters right and each character is two bytes versus just one number。

It saves a little bit of space here， so it automatically does a little bit of that。

Optimization for us。So we can do that， that's fine， so we can write an enum here。For。Face。

So the different face values， right， we have two。3， four， five。Six， seven， eight。9，10， Jack。Queen。

 and I'm gonna put ace as the last value here。 technicalnically。

 aces are high and low in most poker gains。 forget that。 just， it's always high。

 Life will be easier this way。 Again， we're cutting some corners just because it saves time。

 If you can get this far。 I'm sure you can figure out how to also make account as high and low。

 But we don't don't need to bother。 Now， if I just hover over these things。

 you actually see it assigned them numbers already。 right F do 3 is a one F do 6 is a4。

Right phase do8， it just starting at 0 up through wherever we just assign them all values now。

 So A should be 12， right， from 0 to 12 is 13 values。There's 13 faces in the deck。 Sure。

 and then I might have an E no for suit。So we've got spades， parts。Clubs and diamonds。哎。

That's my name， that's my card。No。I might。Need to use these other places。

 They might just be in internal detail。 We'll figure that out later when we get there。

 So to make a card， then I'm going have a private early just an attribute。 Probably right so public。

Face， face。And public。Suit， suit。Suit with sets and against， right？and sets。 I can't use the same。

Yeah， set。Public， I can't type tonight。 My goodness。My hands are cold from walking outside。Lowercase。

 F， maybe lowercase。Itt I can't spell。All right。It's less accessible than the property， Okay。

 well let's make the property。All right， I now if for do my uppercase， I think I can do uppercase。

 right？No， can't。Thats， other case will be okay。It doesn't really follow our convention。

 but that's okay。No a constructor， how do I make a card， so public card？

Given a face and face and suit。 look at that suggesting you for me， I love it。 so I can make a card。

 given a face in a suit。It's really all the card does。Not too bad here。Now。

Cards should be comparable， though， because if I have a hand of cards， like when we did Ytzi。

 it's really nice to be able to figure out if you have a straight if they're in order。

If I don't have the comparable interface implemented， I can't sort my cards very easily。

 There's ways around it， but it's not easy。 So card。

 we probably want to implement that I comparable interface anytime you want to sort。You I comparable。

 It's one of the things we do in C sharpp。 It doesn't need the less than operator like C plus plus does for sorting algorithm。

And I only know that because we just did that in this TIS 200 class。

 I would not remember that otherwise， but we use I comparablears so we can say， hey。

 this implements i comparablear。Given a card。And that says， no， it doesn't。 And you say， yes。

 it does。 And And then you get some code。Now I have some code。

Weird that it wants a nullable card here， but sure。That's fine， So when we compare two cards to say。

 is this card less than equal to or greater than？In terms of poker。Do we care what the suit is？

Not really。 no， So all we really care about then is the face value。

 So I'm going to return my face minus。Other not face。And it might be null here。

That seems really obnoxious。What can we do here。I don't want。

Can use an expression bodydied method at， save some curly braces。There we go。

 oh let save some curly braces。You're probably not comparing to a null card。

 I'm not super concerned here it's just a green line， we should be okay。

So now I can compare my face minus their face。 If my face value is a 2， their face value is a 3。

 it'll be a negative number。 negative means I'm less than0 means we're equal to a positive number means you're greater of them。

 So just a quick arithmetic。 and it works out。😊，So don'm a fix， right？Or comparable。

 so let's have another class now， so now we can do poker hand。And this is the five card poker hand。

 right？So five part over hand。It needs to have a list of cards right so we're going to have a now making that public and accessible gets a little bit weird right if you give someone a list。

 they can go change your cards for now， we're just going to go with it。So we can say， hey。

 I want a list of type card。Call cardss。It's getting it set。This is not great。

 and we feel bad about it， but that's okay。怎么的？Where's my good。There it is。Spcing a superme。Feel bad。

Okay， we can come and fix that later。 I guess capital C cards。 There we go。

Is it warninging me about that？No， okay， so got to do a construct。 Sure， So we make a poker hand。

I need some cards。So I can either give it a bunch of cards or I can set cards to be an empty list。

And then I can start adding cards one at a time。Everyone want to go about this is okay。I think。

Just having a default constructor for now is probably fine。

 so we'll say cards equals a new list of cards。No， it exists， created an instance of it。

Okay so we can later we'll figure out how we add cards here。

 we can always change that when we want to。So poke your handness cards。It's not different I know。Now。

 if we're going to be able to compare poker hands and this is the big piece of this here and what we'm going to do some of it。

 we're I new all over here， this should be I comparablearable to a poker hand。

 I should be able to compare myself to another poker hand and say it my less than am I equal to or my greater than。

Right。So let's implement the interface。 so I'm not throwing an exception， right？

So now there's no like quick way of saying， hey， can I just subtract anything doesn't work like that。

 right？So something we need to do is figure out what our rank of our hand is essentially。

So this actually works out really nice because we I have another enum here， we can say rank。

Could be high card。Could be pair， could be two pair。To be three of a kind。



![](img/9832b4c3f637ce48ed90d1bed529770e_10.png)

Could be， oh my goodness， and I got to go look at pokeer hand。しかし。I don't actually remember。

 Royal Fsh is not a thing。 P of idiots hate when they do that。まして。Yes。

 but a straight flush just because you have ace high there's not such a thing as a royal flush。

 anyway， so high card， one pair， two pair， three of a kind， straight and flush。



![](img/9832b4c3f637ce48ed90d1bed529770e_12.png)

Straight flush。

![](img/9832b4c3f637ce48ed90d1bed529770e_14.png)

Full house for of a kind。

![](img/9832b4c3f637ce48ed90d1bed529770e_16.png)

More of a kind。 And then。Straight flush。What usually replay for house is worse than the straight of flesh？



![](img/9832b4c3f637ce48ed90d1bed529770e_18.png)

No， it's better， you're doing it wrong。Yes。And。Yeah。

 and we don't have five of the kinds because we're not dealing with jokers because we're just going to it because playing with jokers is a whole other level of obnoxious。

 especially trying to evaluate what kind of hand is what because that card then could be any of the other 48 remaining cards。

喂。Technically be the same I don't know， can you have two the same the whole thing gets weird with jokers just is a little more hassle than it's worth and we're not going to bother okay。



![](img/9832b4c3f637ce48ed90d1bed529770e_20.png)

So we have a bunch of handws then。So。At some point， I'll need to figure out what my hand rank is。

 So maybe we have a public method for that public。Rnk。Gip handring。I don't know how to do this yet。

 So for now， I'm just going to return high card。Raned that high card。And then we'll fix this later。

 right to do。テスに。Get handra。嗯。Oh， I have to make the union public here， there we go。

I have a public email I can use。Okay， so to compare to。The easy way to do this， right， we can say。

 hey， if my。Get hand rank。Is。Less than the other dot get hand rank。Hand rank。Or really。

 it does not equal。Right。If one of them is different， I have a clear winner。Right away。Right。

That was pretty quick。 I can just return， get handra。Minus other like hand rank。Right off the bat。

 So if I'm a high car and they're anything else， they're greater。

 I'm less than right If I'm further to the right， a higher number。 So again。

 we're sort of abusing the fact that Eums are integers， which is nice。

 this saves us a little bit of time here。 So if I'm a straight and there're anything to the left of me。

 a lower number， I'm greater， my number， minus their number will be a positive number。😊。

So we can compare- that works out well， the hard part here now is the tie breaks。

If we're the same rank。

![](img/9832b4c3f637ce48ed90d1bed529770e_22.png)

Now what do we do， because this gets a little tricky here， so for high card。

We look at all five of our cards。So we look at our first highest card。If those match。

 then we look at the next highest card， If those match， we look at the next highest card。

 If those match， we look at the next highest card， If those match， we look at the next highest card。

 if those match were the same。And we have to do them in that order。

 So being able to sort my hand of cards is really useful because if I sort it。

 my last card should be my highest card unless you sort descending and you can do that too。

 you know it's up to you any way you want to sort。

![](img/9832b4c3f637ce48ed90d1bed529770e_24.png)

So because cards are comparable， we can sort them really quick。

 We can take our cards list and sort them。Now， the other thing we might want to do and again。

 this is。If you don't have five cards， it's really hard to determine what hand you are。

We're probably always going to have five cards， but right now making this a public variable。

Get some sense， it means people can screw with my cards。So for now I can just you know。

It'll say to you。Not need。If we always have five cards。But for now we don't， so we can say if my。

Cars， do size or length。No， count。Thereair it is， Car count does not equal  five。We can throw。

Some sort of invalid error exception。What exception we want？应该。I don't know in valid state。

Some things outll be fun in here， right？What' sort error do we want？

Invalid how about an invalid argument。 No， where is that invalid enum argument exception。 That's。

For anyone？Orね。An argument exception， sure。That's not really。

 it says it's exception to throw one of the arguments provided the method is not valid。

That's probably fine， so we can throw a new one of these suckers。I say， oh， hey。

 bad stuff happened game over， right？Or。My other dot cards。 count does not equal 5。

If either one of the two handle don't have five cards。Can you do it。Right game over。

 So this is just our quick little safety check。 and probably shouldn't happen。

 especially if we're managing this a little bit better。 But just for now。

 this will make me feel a little better here。 So for tie breaking， right。

 you have to figure out different tie ranks， tie breaks。



![](img/9832b4c3f637ce48ed90d1bed529770e_26.png)

Because they tie break differently so for pairs。The pairs get evaluated。

 What is the rank of your pair， If those match， then you look at the other three cards in descending order。

That gets kind of screwy， right？Two pair。 you look at the higher pair。

 and then you look at the lower pair， and then you look at the fifth card。

 if you have to for three of a kind， who is the better three of a kind。

 If they're the same three of a kind， willll look at the fourth card in the fifth card。 or， you know。

 maybe they're a higher card， that sort of thing for straights。 That one's easy。

 It's just the high card。Because they're in order already。

So that was pretty quick to look at for flushes， it's the exact same as a high card。

The only thing of flesh is， we all have the same suit。

 So some of these we can share the logic of some of them we don't have to。

 like some of them won't share the logic。 Some of them do。Some of them share part of the logic。

 It's a little weird for full house， you compare the three of kind first。 If those are the same。

 then you compare the pair。 If those is the same you're equal。哎。For four of a kind。

 which four of a kind is higher， if not， then you check the fifth card for straight flush exact same way as a straight。

 which high card' is higher。So a couple different methods of tie breaking here that we can do eventually we'll return a number right for now I'm just going to return zero。



![](img/9832b4c3f637ce48ed90d1bed529770e_28.png)

And I'll leave that as to do。That break， each rank is a little。大しょ。Thatはい。Some of them are the same。

 some are different， so just as we're doing that and ask chatTT。

 it probably does a decent job of this sort of thing， right？Once we start talking about link。

 some of the things it does will make a little bit more sense now you can also ask it not to use link。

 which is nice too so if we go chat GT。

![](img/9832b4c3f637ce48ed90d1bed529770e_30.png)

So given a。We have to give it a bunch of details。 so it knows what we're doing。

 Otherwise it's going to look really weird， right， So a poker hand so N sharp。G a poker hand。

Clas with a list of card class。It has enum values， I don't know， sure。New values for。Suit。

 how do you。Hybreak。Or we'll say flush。We' see if the chat understands what I mean， it might not。

 it might。This was really slow earlier today。Our line was so slow。It was kind of sad。

I still thinking about it。All right， by the wait， what do you think this is a cool laptop bag I'm going to replace my backpack and want a messenger bag。

 it's got like a fake dragon scale look on the top。I feel like it those well through shoes。

Could these poor shoes I've worn out， beat up real bad here。No， no， it does not， which was sad。

 but it has straps for my battle map so I can bring that with me。I don't know。 That one look fun。

 Apparently， they don't have a lot of DND themed messssenger bags on Amazon， which is sad。

 to go to like some specialty store。 Hey， here we go。 Okay， so we got something here。So。If you want。

 you can tell Eums what the values they are， we don't want to do any of that extra work。

 but they did， sure， why not？This is probably more useful if you're like adding things up for Blackjack。

And you want to sum up the values of your cards and then things get screwed with jacks。

 beanss and kings because they're all values of 10， but that's another story card is suit， sure。

 poker hand list of cards， cool， assume there's more functionality determined。I love this。

He knows what we're going for， why is it？Is it because I have that open， okay。

 it gives me a little more space。So to compare flush hands。Sure， I be its own helper function， sort。

 what is this here when this is Li？We'll look at this in a little bit here。

 so this lets you sort descending by the card value。Right off the bat。

 so we don't even have to use the built to into sort。Sure， and it makes a new variable for it。

Excuse me， and it goes and checks them， gets the values out， gets the values are greater。

Then we must be higher， right starting with the first card， we started descending。

Otherwise we're less than if we've checked all five and we haven't returned yet， it's got to be zero。

And then hey， shows me some usage here。And how about can you？没办法。

See if we does it with a regular loop。Do like。Order by descending card card value。

 things a little weird。We'll look at that in just a minute。Sort cards and dissenting。

 it still did it， that's not。Cards that sort X Y。Well I feel like， okay， sure。

I think that's even worse。But that's okay。Okay right， how about。



![](img/9832b4c3f637ce48ed90d1bed529770e_32.png)

So we should probably sort them at some point in here， maybe after we get the hand ranks。

Aarge that sort。On their cards， that sort。This will just work because。We use our default comparer。

 The default comparer is I comparable。 the compare2 method。 That's why we write that I comparable。

 which is nice。 So we're comparable， cards are comparable。 we write， hold them hand。

 hold em hand will be comparable。 like everything will be comparable all the way down， right。你可。

So we got some cards。So somehow we have to get cards into the list of cards here。

Probably from a deck class or something like that that we manage we don't want any duplicates。

 no duplicates that would cause some trouble here。But should we show them somewhere。

 So if you want card。To be represented as a string， we can override the two string of function。呃。

 public。Override string。Two straight， here we go。So。How do I present Car is a string。

 what we can do our little formatted string here？And there's actually a really fun thing you can do in C sharpp。

To get the value of something。WithActually eniums do it as well， too， let's try so we go on。

So we want the face right？Is it two string？thinkYeah， I think the face will do it here face of。Suit。

I think this gives us so that the two string is implied because it's in our interpolated string here。

 so it should give us the name of the Eub here spelled out for us。

So work pretty nice and then for hand， if we want this one to return a string here。

 and can do a public override。String， two string。I want for every card。

I want to add them in together， right， So this kind of this kind of this kind of this。

 So I'm going to have five cards listed here。And then maybe even add in the hand rank。

 the hand rankke might be fun to show that as well， it's not really working yet but we could。

 so'll make a string for I don't like the result。Starts out as nothing and then for each card in cards。

I love when it suggest stuff for me， so we're adding the card two string probably also want to add into space here right so we got a little bit of room in between them here and then we'll take our results。

Plus， equals。My。Get handra。So I should have a bunch of spaces in between all my cards and a handwrke somewhere in here。

 and then I can return the result。Now this is a little bit bad adding to strings over and over and over with plus equals is technically。

 remember strings are immutable every time you add to it。

 you throw the old one away and make a new one， so I've made six different strings in memory here。

 essentially as we went。It's a little bit naughty， there's better ways to do it。

 we don't really care right now。Right。To stringing our hands is probably the least of our worries right now。

 but we could later from on it。It's I want form。 So now let's make a button here。

 Let's take a button。Here's a button， let's say。New hand。Sure， why not your hand？

And we'll call this the。New hand button。Okay，And then we need a label somewhere。I up here。

 we'll call this the hand label。And then probably take the text out。

 I don't need need text right now， so when I click new hand。I want to do something。 Well。

 let's make a new poker hand， so poker hand。And equals a new poker hand， sure。

 may I need to give it a bunch of cards。So if you had a deck class， that'd be really nice。

 we don't right now。 That's okay。 We can figure that out after。 But if I want to get all 52 cards。

 I can have a list of card。Cards equals new list of cards。And know。With enums。

 you can loop over enums。It's sort of a collection here， so I can say four face。No。

 that was not at peace。Is it maybe。Cardduct face， yeah， cardduct face。P in。Carduct face。あだ。

は goodnessす。In。AFace do。Values of or something like that。



![](img/9832b4c3f637ce48ed90d1bed529770e_34.png)

I don't remember。いけ。Loop over and you。

![](img/9832b4c3f637ce48ed90d1bed529770e_36.png)

Yeah， yeah，呃。Get values， you no not get values of hard do face， that sounds right。没。

Cardface is a type whichs not validin， given the type。It's a four each loop。

Doesn't like that good values。

![](img/9832b4c3f637ce48ed90d1bed529770e_38.png)

Of what what did the chatbo tell us？

![](img/9832b4c3f637ce48ed90d1bed529770e_40.png)

Type of。Okay， type of。Card face。是。Oh iron any echo basiss。All right， so now I can get each face。

Goodness， that's kind of kind of verbo， but that's okay。

 And we're going to do it again now for all the ranks。 So instead of face now， all the suits。し？Shoot。

For every face， I'm going to go through every suit。Do want we do suits first。

 Maybe we want to do suits first。 It doesn't really matter。 It's okay。 So we'll take cards。

 and we're gonna add。A new card given the face in the suit。Now I should have 52 cards and I'm done。

I'm listening to from the race， there we go。If I want to add five random cards here。

I I got a couple options I can shuffle it， right cards do， I thinks is it shuffle？

There's a something to hear the shuffle， I thought maybe there's not。没有。

There's like a random eye somewhere in here。It's probably easier to just not even bother with that so we can say we'll take my hand。

Cards， right？And we're going to add。And now we need to take cards and we want to remove。

At a given index。So remove that a given index， well， we can do random numbers pretty easily， right。

 random， random， those new random。So to remove at a given index， we can take random dot next。

Say from zero up to。Well， how many cards do I have cards that count？Where is it upset now， okay。

 let's see next。Cards is not null here。 can't convert from void to poker card。Oh， remove adss void。

'll shoot。It doesn't give me the card there， Okay， so remove that's the wrong one。

It's kind of like take， take it out。Wheres our。There's too many options here now。Could get my index。

Mo。All right， sure。 Okay， so we'll get the card first， I guess and then we'll do that。

 So we'll have an int for random index。Feel like this should be a better way to do this。

 but that's fine。This one here。And then we'll add the cards。At the random index。Random index。

And then we'll remove that from the cards， remove that。The random index。Take the car from there。

 pull it out of the deck。Sure， I'll probably get the job done， and I'm going to do that five times。

And。Card is zero， Card is less than5， card plus plus。Probably something like that。

I'll move that in here， whos off my eye。Now I have five random cards in here。

aitAnd I can take my label。Is that my hand label， hand label yep？Text。Equals hand two string。

 We wrote the two string method。 We overrode two string， which should just give us a bunch of cards。

 plus a rank。 Now， our ranks are always going to be nonsense， right。

 because we're always just returning。Hi， Car。We haven't done it yet， but that's okay。

 so you should tell us it's high guard。And every time we click the button， we should get a new hand。

And this is a kind of nice thing like a deck class could manage all that for us。

 and we don't have to do this by Sc， or maybe you just don't even have deck class， that's okay too。

Five spades， eight of hearts， four clubs， eight0 diamonds，1 of diamonds， high card。

10 different cards， different cards， different cards， different cards。



![](img/9832b4c3f637ce48ed90d1bed529770e_42.png)

Maybe we want to sort at some point。we can sort， so maybe should when we call two strings of that sort？

Har to that sort。How about that。Or maybe every time we add a card。

 we could sort we on lots of options。 But now we should get a ascending order。 So threes， fours。

 Queens， Kings As， Ain't not of bad hand。Three high yards。Right3，6，8，10， queen。是。

That seems like it's working so far。 Again， not great representation of our hand。

 But as they'll do the trick。 we don't have to use pictures if we don't want to。

 Pictures are nice and cute。We're going to start an easy， right， you're going to add pictures。

 make it look nice， go for it you do fun stuff with pictures。So now we don't need to。

It makes sense with our hand。And where we can go with it。那 fun。说的分。O。



![](img/9832b4c3f637ce48ed90d1bed529770e_44.png)

Alright， let's let's see that is not what I wanted。 Where's the。



![](img/9832b4c3f637ce48ed90d1bed529770e_46.png)

Here's cl。So bigger programs， some other fun stuff about it， we don't need to worry about that。

 you can go back and read it， one's okay。Should just click the next button。More about methods。

 fun stuff with methods we can do。I don't think we'll do much of this stuff。There's some methods。

You can have variable number of variables。Kind of crazy sounding。

 but you can have the method if I don't want to have an override for three options or four options or five options or six options or seven options。

I want to do the exact same thing every time we can have the method take parameterss。

As a string array， and you can just hand it either A or ABC， as many strings as you want。

 and itll get stuffed into an array for you automatically。Just a little time saver。

 that was kind of let me zoom in a little bit here， sorry， I got it was kind of tiny。嗯。

If you liked passing my references。You can pass it off by reference。Now， the primitive types。

Are passed by copy， our ins， our floats， our doubles， chas， those all get passed by copy。Objects。

Are already references。We don't need to pass those by reference， anything special。

 they already work like that， but if you want primitive types to be changeable。

 you can pass the reference to your primitive type if you want。

And there's also a fun little silly thing we can do with the out keyword。



![](img/9832b4c3f637ce48ed90d1bed529770e_48.png)

So the out keyword is our way around saying a method can only return one thing。

 you get one return statement and returns one thing。The out keyword lets you set values。

And then return something， so we kind of work around that。It's a little messy sometimes。

 but you can use that to give back more than one value at once。



![](img/9832b4c3f637ce48ed90d1bed529770e_50.png)

Just a little shortcut something like。Trying to set the x intercepts of a quadratic formula。

Because sometimes there's two intercepts， sometimes there's one intercepts。

 sometimes there's no intercepts。Things get a little funny。

So depending on how you want to write your function， you can turn a value of yes or no true or false。

 there are intercepts and you can output out the other variables。

You got some fun things we can do there。And sorry， he's trying to speed through this a little bit here。

 I' got to get back soon。You can。Essentially， unpack values。So。If you want to return two things。

You can unpack with a deconstruct method。 It takes multiple things， turns them into one。

Not too big of a deal， the static extension is really neat。

So static extensions lets you add functionality to a class。



![](img/9832b4c3f637ce48ed90d1bed529770e_52.png)

So it was really， and that's how all this link stuff we we're going to look at after this。

 So when I looked at cards。Where was it like？Hards done。

A bunch of these things are not actually in the list class itself。So this is an so distinct by。

 says extension， innumerable of card， innumerable card extinct distinct by card comma T key。

 the key type。This is an extension method。Comes from a different place， not the list class itself。

So you can write additional functions that look like they belong with。A different class。

Just to make our lives easier here， kind of let you break things out as we go。

 So the link library we include link gives us all these fun extensions。



![](img/9832b4c3f637ce48ed90d1bed529770e_54.png)

To any of our collections， which is really cool。嗯。Uses this weird this keyword。

Which is a little funny here。Let's go see if we've got a good example in here， so we've got。あ。

Where is it here？It's more else。I zoomed in too far now。Destructors extension methods。

So I can write an extension to alternating that every other character。

We're going to make a capital character。

![](img/9832b4c3f637ce48ed90d1bed529770e_56.png)

I don't know why you want to do that， but you can， so we can steal his code， which is great。

 we'll borrow his code。I'll throw that in here just for fun。So with a two alternating。

 given some sort of string here。What that lets you do now is when you have a string， I can say。

 result dot。To。Wherere to go。To alternating。She'll do it on a string。2。😔，Alternnating。看完了。



![](img/9832b4c3f637ce48ed90d1bed529770e_58.png)

No extension。We broke it， I't want。How do they do that， too alternating？

I must not have it defined in the right， oh， it's not in a static class， my bad， sorry。

 you have to have a static class， more funky words here。



![](img/9832b4c3f637ce48ed90d1bed529770e_60.png)

So it can't be in this class， we need to add one more class here。So this is string extensions。

That I can put in here now so we put that in here。这是Z。Static class。

 So remember the difference mean static。And non static means there's just defined once。

 don't you never make instances of this class。 So saying everything in this class will be a static method。

We're never going to have an instance of stringing extensions。They just exist。

And because this is static and the function is static and it accepts a string here， this string。

It's going to return the result。 We can work on it。 So now I should go to take my results。

To alternating。 There it goes。I think because it returns， I think I want to say result equals。

And it's not changing the right strings are immutable， so I could call the function。

 but it's not going to change my original string unless I reassign it here。

I know I should get a really ridiculous looking。

![](img/9832b4c3f637ce48ed90d1bed529770e_62.png)

Hand here， where every other letter is capital。 Oh， that looks terrible。It's real bad。Well。

 that's a fund strain extension。

![](img/9832b4c3f637ce48ed90d1bed529770e_64.png)

So。Not super useful for strings， we should save this is。P your guide。She give him some credit。

Not super useful here。But as we work with other types。

 if you want to add more functionality to things。We can start adding these static classes with static extensions。

 just some their tool in our toolkit。We had a bunch of these， What do we do with our。

Data access layer。 You didn't have to build it all once we had to in different things。

 when we talk about databases。It might be a little more fun to look at some of those things where the extensions make more sense。

 you have more features there。This stuff is not super interesting。All right。So I can do that one。

 I'm going to comment that out because that just looks awful， that okay， looks real bad。



![](img/9832b4c3f637ce48ed90d1bed529770e_66.png)

Wow， there it goes coloring。Right， I think that was it for that one here。They were hint， oh。

 we didn't even get to exceptions， yet， I forgot and talk about exceptions。

Did you do exceptions at all in 200？Maybe。I everyone know。Okay， so。

This is one of those things that it's a very object oriented approach to banned things happening。



![](img/9832b4c3f637ce48ed90d1bed529770e_68.png)

So usually when you call some code。Something happens。So I added this in here with our compareare two。

I'm going to throw an exception， so if I try and compare here。

What your initial approach probably feels like is you want to， before we had exceptions。

 you probably wanted to say like console that right line。And mine。Bad thing。Right。

That's probably the only thing we had previously， could we could spit out an error message somewhere。

Right。The problem with this is。It doesn't。If someone's not looking at the console doesn't do anything。

 and then the code will still run and bad stuff will happen。 this is not a good thing to do。

 So when we write classes that are self contained， wecapsulate all our details together here。

 If a bad thing is happening， the person who called the code has to do something about it。

 we can force them to do it with an exception， right because either the program crashes or they deal with it。

And I don't know about you， but there's not very many things that are more irritating than a program crashing。

It's really frustrating for some reason， which is sad。

 like I should probably have a little bit more patience。

 but it's so easy to not have your program crash nowadays， it just frustrates me。

So rating line is a bad thing。😊，Maybe we could like return zero， or I don't like that's the bad two。

 stops this off happening， but then we don't get a good comparison。

 So the only real way to make the calling code do something about it is to throw an exception。

Because they now either have to handle the exception or crash。Which is good， right。

 we want that to happen because if something exceptional is happening， a bad thing is happening。

There's nothing I can do to fix it inside the poker hand class if I don't have five cards。That's it。

 I just can't do this thing。So when we think about classes maintaining their integrity。

 making sure they only do what they're supposed to do and values stay within valid ranges。

 those sorts of things。We can use exceptions。 So other silly things。

 that's not even a very good like。When we had our shapes when we did all the inheritance stuff。

 if you tried to set the length of something to less than zero。We just said， oh。

 I'll just stick it to 0。That's not really great because someone might not pay attention or notice that we put it to zero。

If I really wanted to do something with it， we could force them to handle it by adding exception。

 let me go open that project because that one was fun，嗯。Close this one here， we'll come back to it。

It was our。Heritance， right where to the object orient fun？Is that one where we did that， Yeah。

 we had rectangle， polygon。Really any sideline here。

We didn't do energy sanity checking on length here。If you could have given me negative values。

 and my polygon would say， sure， that's fine。 I could have negative values。

 It's just not really good if our logic depends on this， right， so we can check it， we can say， hey。

 if the side length。Side。Length is less than 0。If0 might be valid。

 I guess you could be a two dimensional object in the pretend world。 I don't know。 but that's okay。

 We're gonna throw a new。嗯。argument。As a value。Invalid。Argument。Argument。Sure， argument exception。

Argument exception says， oh we're did to go， I thought tell me all about these here。Section。

Exception to Thrrone when one of the arguments provided to method is not valid。

 There's a whole library of exceptions。 You can use specific types。 if you want。

 you can make your own custom exceptions。Which are even more fun。It's just inheritance。

 you can inherit from an exception and be a custom version of it。

 And then now you have a new error type， new exception type。All sorts of fun there。

 But our purpose is， I like using the ones that are in the library already because it's less work for me。

You know，And then we could give it a message， hey invalid like。not be less than 0。

I don't know anything you want， you can give it any sort of message here and this will pop up so in our program where we're actually makingpe sorry。

 that was in our form right we were making some of these things I wanted to code。

So when I make some of these shapes here， if I were to set the side length。嗯。

To say negative four here。Oh goodness，I missed my semi one， there we go。So I' I to make a trapezoid。

Now I got， hey， there's an exception happening。In dial length and I be less than 0。 and I can see。

 hey， it happened from my set side length here， which happened from my click object here。

 and I can go through my stack trace here。And do something about it or just crash。Well。

 if I don't want to crash， right， So I think this is probably not a good one here。

 let's put it in where we do our。Did we get the values out of something？Did we have a form。

 what does our form have？Yeah， the length width， weren't we using those somewhere。

 we added the rectangle。Yeah， parts here， so if these were invalid， bad stuff would happen。

So if I don't want my program to crash when I give a bad values， I'm going to use a try block。

So if you're going to try something that might crash， you say try。

And I'm going to try this thing that might crash。 And if a bad thing happens， I say catch。

So Kech says。If someone throws an exception， I have to catch it to uses。Sportsball analogy here。

 right you throw something and someone has to catch it， if you don't catch it， if you drop the ball。

 program crashes。So。Because of the magic of polymorphism。You can catch just a generic exception。

 this is generally considered bad form。Because everything is an exception。

Everything inherits through exception， so we're catching every single possible bad thing that could happen here。

Which maybe it's a good thing， maybe it's a bad thing。So I want some sort of label， I don't know。

 polygon labelbel text。 and we'll set， hey， the E EX dot message。

 there's a message that's passed by the exception， and I'll take that message and do it。Right。

 and then I'm going to move my update polygon into the try block。 So if an exception happens。

Code stops running and jumps right to the catch block。Says I can't continue on。

 so the only time this ever runs is if this does not throw an exception。

Which is good So if things are working normally， keep going if something bad happens。

 jump to the catch block， do this instead。So when I go make a rectangle， I could have， hey。

 let's do like negative 2 and 5。And I get invalid length cannot be less than 0。

That's the custom message I gave my argument exception。If you want more info， there's a stack trace。

 you can give it here。The stack trace is the whole everything here。So if I say， hey， negative 2 and5。

I get just like what we had over here。 Hey， something bad happened。 Oh man。 it's super long here。

There we go， at line 29 at Line 23 at 13 and 61。Your users could care less about this， right。

 their eyes are going to roll in the back of their head when they see this。

This is really useful to give developers。 If I give this to someone and say， hey。

 your program crashed， here's the message。 Here's the stack trace。

 you know what line number to go look at。And you know what called it and what called it and what called it。

 This is super helpful to have so。You know， we talked a little bit。

 you can have different ways of logging。We talk about that yet。No I didn't get， okay。

 we'll get to that so this might be something you log somewhere for a developer to look at。

 not show the user。That sort of thing or like and an error pops up。 they're like， hey。

 send this message to your administrator。 You can have a button like， hey， copy this to clipboard。

 send this to your administrator。 You can have a button that says， hey。

 you want to report the error to somebody。Somebody probably gets those error reports somewhere。

 I'd imagine hopefully right when things crash， I know what Balddersgate crash is is like you want to send a report to the developers。

 I always click yes。I assume they're watching and they've patched often enough。

 they're probably fixing some of the bugs。 So this is the kind of thing theyll be included in that log message。

 the error report。You don't have to show the users。

 but we've got all that detail here so that's all captured in the exception， which is super cool。

 so probably just the message is good though， right？Now， the cool thing。

 because we're catching exception， not just invalid argument， if I say two and5。

I get the input string2 is not in correct format。Remember we talked briefly that this parse method will just crash。

 crashes real hard。When I hover over parse， notice it's giving more we never really looked at all this stuff against gives me。

 but it says， hey， exceptions， argument， no exception， format exception， overflow exception。

3 different kinds of exceptions could be generated by this parrse method。 So if you want。

 when you catch things， you can catch specific exceptions。 So we can say， hey。

 I want to catch an argument。 Noll exception。And do something different。

 Then you could also catch a different kind of exception here。 So if it if it's not an old exception。

Maybe now we give them the whole stack trace if it's argument noll we just give them the regular message。

You got all sorts of different choices here。So， if it's nu。Overflow or format。Sure， okay。



![](img/9832b4c3f637ce48ed90d1bed529770e_70.png)

Really thought it was giving me null， but that's okay。Wasn't an argumental exception。

 It must have been something else。 I think it was probably a format exception then。Sure。Oh。

 because we're always going to have text and it's just blank， that's what it was here。

 so let's do let's catch the next one here， let's catch a format exception。Ma exception。



![](img/9832b4c3f637ce48ed90d1bed529770e_72.png)

This might work a little better here。 There we go。 So now we get input string blank。

 empty quote was not in correct format。So， this was the。Format exception。

 because I always have a string value here。 It was display。 So it's never going to be null。

 We could pass it null if we tried hard enough。 But now if I give it like 2 and 5。

Two is not the correct format， right， that's my format error what about the negative 2。Well。

 it's not a format exception。 So I get the stack trace So when you catch exceptions。

 you want to catch the most specific one first， and then more general， more general， more general。

 more general， you can just catch exception， which will catch everything if you want at the end here。

 But that when you you have a little more finer tuned control over what happens where。



![](img/9832b4c3f637ce48ed90d1bed529770e_74.png)

はい。You can do that if you want。Thats that's one way of dealing another exception。

 So this is super cool， because now our classes can communicate and say， you tried to do a bad thing。

 I can't do that and make you do something about it。😊。

So it really lets them just stop the code from running， so if you give it a bad value。

 nothing happens at all， rather than I just set the length to zero。Just again。

 probably not the right solution， right that was our easy work around to say， oh if it's negative。

 we'll just put it to zero。Probably not ideal， so we've got the choices here。

 we've got the flexibility， so a lot of classes will throw exceptions。So now we looked at。

 do I still have that open， I had't never open。Let me close this one down and go back to poker。

When I look at poker hand。Because one of these will throw an exception might compare to。

I want the code here。So I haven't actually done the compare two yet， but I think。

We look at poker hand do compared to。Oh， it's not so it doesn't even have that it throws an exception in there yet。

 we're missing a little bit of that detail。That's okay， what does it want here？That's fine。

 we know it could throw an exception because that's we wrote in here。That stuff could happen。

So if we won， we could have a triedlock and say， okay， let's try this if it doesn't work。

 we haven't dealt the right number of cards or something weird happened here。Does that make sense？

All right， so。Let's see， oh， I guess 7 o'clock should take a break。For more new stuff all right。

 when we take 10， we'll come back， we'll talk about a couple other new things here。

 I want to get into the link and then we'll probably call tonight Does that sound good All right。

 awesome， let's take 10。

![](img/9832b4c3f637ce48ed90d1bed529770e_76.png)