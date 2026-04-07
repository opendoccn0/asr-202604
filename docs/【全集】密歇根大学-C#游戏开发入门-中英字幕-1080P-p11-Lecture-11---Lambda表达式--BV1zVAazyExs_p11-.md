# 【全集】密歇根大学-C#游戏开发入门-中英字幕-1080P-p11-Lecture-11---Lambda表达式--BV1zVAazyExs_p11-

![](img/cbfcd160ef5e32b699cb580488c5cbc6_0.png)

All right， let's go look at some other new stuff here， so we did some error handling that was fun。

 let me just go back to the menu here。Delegates we come back to delegates and events。

 let's do Lambda， we'll come back to those。So we've looked at some of these short syntaxes here。

 these are expression backed methods。We've done those before。Instead of having to。

Count the number of times something shows up here。We can give it an expression back method。So count。

 then will be numbers。Given nmon2 equals0。So it sort of is taking an if statement and throwing it in line gets a little funny looking's our。

We can figure out if we're even or not， here's our arithmetic。And we don't even need to。

Add separate functions here。 So this is the beauty of it that saves us a lot of time because I don't need to write different functions to do things。

 I can do it all in line， if it's quick logic。Here。So in this case， count takes some stuff。

 so the count function。Can take another function here。Take some ins， returns bulloleing。

It's going to go through and tell me what the count is。

For whatever that count function happens to be。If it's true， right if I get that boing back。

I'll give back a true and I'm going to count it。So being able to count。It says， sure。

 here's your expression， it's sort of an anonymous function， so it defines it in place here。

Which is really fun。So you can have parameters， if you want parameters， they just go in parentheses。

If you want no parameters， you get。Nothing。没。收。You can infer types sometimes， right， so integers。

 right？We know it's an n because we're going to divide by n， we can do strings。

Now adding two strings together as little silly， but we can catnate strings， you can also like say。

 hey， you're going to give me some parameters but I'm going to ignore them。

 so it's a common syntax to use the underscore to ignore things。So。



![](img/cbfcd160ef5e32b699cb580488c5cbc6_2.png)

None of this was super fun， but let's go back to our project， I closed it。

 let's go back to the poker project。What was this one， back to pokeker？So if I wanted to say like。

 hey， let's count the number of times something shows up here。And I go to my poker hand class。

And one of the things I might want to do is figure out how many aces I have or how many cards I have right so maybe one of the things we do when we compare right while we're tiebreak remember in yatszi we set up the like number of occurrences of dice I said how many times that each die number show up we get to something like that so we could have a list of int for this is I don't know face counts。

A new list of eventss， and then I'm going to have 13 of them right equals new。0，0，0。Zero。

 zero and dis gracious。One， two， three， four， five，6。7even。8ight，9，10，11，12，13。New。した？O。

So I'm going to have this space count here and I want to go through and count。

The number of times each face shows up。Right， so we probably would have done it the only day with loop。

 right， I could say， for。Card， card。In cardss。For each sorry for each card in cards。

I can get the face value out of the card， so my face counts。At the index of the car dot face。

Remember that's an enum here。And I want that as a integer value， so it was it two。Something me。

 like as an int。Maybe can cast it doesn it。Sa hey， I want them as an integer when I add one to it。

So get the face E。Turn it back into an integer for me and add one to that face count。

So it goes through my list here and I add them in， but I've got a little loop here that does it。

A different way I can count it right using some of these eums here。

 I can take my cards and I can use this count cards。There's my count， so cards do count here。嗯。

I can give it。Some sort of function here that takes a card and gives me back a booleing。

This will return the number of times， how many elements in the sequences specified。

 satisfied this condition， this predicate condition here。

 so we can give it another something to evaluate here。This is a function of cardniable。

 so if we wanted， we could write our own function that does it。



![](img/cbfcd160ef5e32b699cb580488c5cbc6_4.png)

You could write a whole function to。That fits this card count and give it something that fits here。



![](img/cbfcd160ef5e32b699cb580488c5cbc6_6.png)

So has a function， or we can use the anonymous Lambda stuff。



![](img/cbfcd160ef5e32b699cb580488c5cbc6_8.png)

So to do that， I give it an anonymous method， so Lambda is just a shorthand way to write a method。

Without writing out the whole method。So all this one does is say， okay， my variable is going to be n。

 so I'm going to give you back a booleing if you give me an integer N， so in our case。

 I'll give you back a booleing if you give me a card。



![](img/cbfcd160ef5e32b699cb580488c5cbc6_10.png)

， so we're going to count this one here。So I'm going to say。This is， sorry。

 I got to matchsh the right syntax here。So weve got cards。Yeah。Partts。Goodness， gracious。Cd。Yeah。

Function。So， I don't know， card。One lowercase。Car up face。I can say equals， I don't honestly。

Card that they stopped。We can count how many ACces we have。You check the card face。

If it equals an ACce。Shu。

![](img/cbfcd160ef5e32b699cb580488c5cbc6_12.png)

What am I doing wrong here， this is the syntax always bothered me， sorry， counting the cards。



![](img/cbfcd160ef5e32b699cb580488c5cbc6_14.png)

Don count。I'm messing it up here。No，None of those are helpful。Currentearns。I'm losing it， I'm sorry。

 I' a little tired。Could use a privacy study。No we we have the。PC。Oh， before current count。

Given our yes， thank you。 That's right。 It's not it already knows it's a type card。

I don't need to talk the tape again。So card， lowercase card。啊。Face。Goodness， gracious。

We'll get the right syntax here so I can count how many times。

The card face showss open the makes now this is not super useful for us。

 I don't really care specifically how many ACces I might just loop through and get my face counts this way。

But instead of having to do a loop through every card and say， hey it doesn't imagine ace。

 it essentially is doing this piece here。Inside。So it's going to count it if this part is true。

I have to get something that returns a booleing for a given card。



![](img/cbfcd160ef5e32b699cb580488c5cbc6_16.png)

And we can do any sort of crazy logic in there that we want， like some of these， hey。

 is it between 100 and 1000？Anything you want to throw in here， we could put like that。



![](img/cbfcd160ef5e32b699cb580488c5cbc6_18.png)

Keep doing the wrong one side that I want to click that logo instead the other one。

So we just get an anonymous method here。You could give it an actual function。

 you could define the function like encode code like we normally do and hand up the function。

We could do that too， the lambmbda just lets us do it in line。

So is we start chaining all these things together， so we get these crazy looking really long syntax things here。

 So I think that first example we had。

![](img/cbfcd160ef5e32b699cb580488c5cbc6_20.png)

We're looking our flush tie breaks here。They said， okay。

 let us group by right to do where was it in here？This one， so it's okay order by descending。

 the order by descending function here， this method says， okay， tell me what it is。 So we said okay。

 what we're going to order by is the card dot value So for every card get the value out and that's what we're using to order by。

So we can use that syntax here， so instead of having to write a function。

 a sort descending given a card， we can hand that to the Lambda notation here。

Just lets us write it's an anonymous function。An anonymous method， we got to do it in line。



![](img/cbfcd160ef5e32b699cb580488c5cbc6_22.png)

So it saves a little time here。So using all of these is kind of fun。

 you can do all sorts of fun things there's like a group by。Well。

 we want to group by so I could group by how do I know what card I want to pick out here。

 I want to group these， Maybe I want to group by。Card。Card down face。So I can group them by。

My card face。And it puts them all together now， and now I have an ennumerable of a grouping。

And then they're grouped by the face here， so you can get this really long chain of。

 hey let me group them by the face and if you get the list back out here。

 you can do all this essentially in one line if you try hard enough。



![](img/cbfcd160ef5e32b699cb580488c5cbc6_24.png)

At some point， it gets kind of hard to read。 Well let's see。

 let's see if it'll give it something here。 So how do we。We count。Many times each base value。

Shows up in our list of cards。I think it'll probably give us a long expression here。That's the hope。

And so we can read it， we can go ahead and use it because we know sort of what it's doing at this point。

 right， but if we look at what it gives us and we have no clue what's happening， that's no good。呃。No。

 okay， it just doesn't it does it the hard way。So it makes a dictionary count here， well that's fun。

Adds all the cards， adds more cards as needed。Loops through each key value pair。

 count face values of the cards。Nope， that one just gives us a o to cards。

 that one wass not very exciting here。See if we can make it do it。He。This is fun。

That's a little messy looking， so we can I put in the visual studio， maybe let's do that。



![](img/cbfcd160ef5e32b699cb580488c5cbc6_26.png)

It's really back over here。From Chapbo。收。Takes our cards， right， that's going to be cards。

 our capital C cards， cards do， that's going to be face， right for ours or purposes。

So it's going to group the cards by their face value。Then it's going to go select for a given group。

It's going to make a new something here， given a face value is the group key。

 and the count is the group count。Because what we get when we get a group by is we get a grouping。

I grouping then must have these values for key。So group is the grouping so we can count on the grouping。

 so all sorts of it's just an interface。Make that eye grouping so we could look at that interface if we care what it is。

 so we get the key out and then it's going to order them by。The face value。It's optional。

 but you see you just chain these things all together here so we've got a Lambda expression with another lambda expression with another Lambda expression and you just stick all of these things one after another after another and you're like。

 hey， I wrote one line of code instead of a loop and then another loop and then another loop。はい。

You can do it the same way without it， but people really love using Li。Eventually。

 it kind of feels fun that you can do all these things in one line here。

Sometimes it's not very fun when you have to look through and see what's all happening here。

I had one guy I worked with who。I had a 13 line long length statement here。I was just so sad。

He was really impressed like， hey， look how cool this was and like grouping things together。

It was just gross at that point。But it gives us the shortcuts， right？Instead of doing it this way。

 right， So this will be an I ordered ennumerable of a where that's a new type here。Sure。

 so we're going to get the face value and then the count of that face value。

So we don't have zeros if they're not exist， we just have what values do exist here。

And then we can loop through and we can get the face value and we get the count of those face values。

And council right line is not super handy here。 Maybe we want to take our label right。

 that's in the compared to。 That's probably not where we want it here。 Let's put this in。Here is our。

I wanted an two string Dey。Excuse me， we put it in our form。

 maybe we do that in our code somewhere here。So we did the label here， let me do another one。好了逼。

Hand dot cards。There we go， let me add one more label here to our form。Make a label。Or this is our。

Let me call this。Face counts label。Okay，And then when this code runs。

 we'll take our face count label。Please count。Label text plus equals。没有。

Maybe when it equals to start。All right， we'll set it to blank to start here， so we'll set it。

Otherwise， we just append this thing forever， right if you'd ever only keep adding to it and then we want some new lines in here too。

 right so。这是。Environment。 new line。Let's give that a run。So we can back out。So there's one， two， one。

5，  one，6， one9， 110。Seems like it matches  two，5， six，9，10。Hey， now we have two fours。

 four and four。Hey， two tons， we have a two pair right So using this sort of。

Now I've got this really funky looking expression here。I could do something with it。

 so if I have this face counts。喂。Then I can do other silly things in poker hand as I'm comparing rank in here。

I can say this is now just cards。If my face value counts。Face value counts。Dot。そ的。

How do we look through those hand， What do we have in here， go back and look。If the。

Every face value count。And I wanted the count of it here。什。Face value counts。Dot。

We can count of that， right， so count， I don't know， this is a count。Count dot。

 and I've got two things either the count， count dot count。

 maybe we should call that like the group face count， how about that。So for a given face count。Here。

If the count of the face count is equal to a  two。Somewhere in here， then I have a pair。Y子。

AMy not enough parentheses？Count face count。 face count equals 2。Oh， if the。Not the count， sorry。

 if contains， there we go。No。Shoot。All right， so this count would give me how many pairs I do have。

If that one equals two。I can return， this is going to be two pair。This is my hand rank。

 and all that's in compared to。退快点。They're saying， hey。

 count all of my counts here that have a count of two。If I have two counts of two， I have two pairs。

Looks pretty ridiculous， right， but we could throw all these together in these long statements here for fun。

And then once I have my pairs， then I can look at， hey， give me the first pair。

 see if that one's higher or not， give me the second pair， see if that one's higher or not。

 and give me the last card。so give me the face count where I only had one。

 so let's go through all this。 all right， if I've got a two pair here。I have two pairs。

 let's compare the first。Two pair to the other two pair so I know our hand ranks must be the same because we're not separate。

 we haven't even figured this out yet， right， but we'll get to that eventually so when we're time breaking。

 get mine and get theirs。So I've sorted by face value。は。So in that list here then。

 right when we looked at our form， we had the smallest pair first and then the largest pair next。

In our group here。So maybe we want to loop through， we can say four。嗯。Face count。Sure in。

Face value counts。For each oh we goodness。So as I'm looping through these ones here。

 then right through each face count， I need to find my face count and the other' face count。

 so I probably need the other' face count as well here。This will be other dot cards。

This is the other。Face value counts。So take the others cards， do this exact exact same thing。

 and group them all together here。So we're going to compare my face count to their face count。

And let's do these， can we do descending， I don't know if that probably doesn't matter。

So we need to find the higher pair。Here。Well， we only really have two that should be a pair at this point。

Right so if I want to。Not have to deal with the third card。

 we can do more of this link nonsense here。Right， I'm going to say， hey， let's do that first。

 So let's grab the。Pairers first， so I want to say here's a bar for payers。

Will be my face value counts。And I can select and say， hey， I want to grab the， I don't know。

 face counts。Where what is going to be true， what will tell me which ones I want here。

 So I' wantm to grab just the ones where something matches， where my face count is to。

And then I want to order by。And I can order this by， oh goodness gracious。The wrong key。

 too many keys here。That one。Face value。No order by。 this my face value count。Discount。Pcount dot。

I've lost my。Select。I'm not getting it back。Select。Oh， then all' sorry， we got to select this way。

We don't want to select， sorry， this will give you a new something out here。 We want where。

Face counts 2。Order by。Thanks Val。And we want to order by descending。Order by。Or by descending？

The suggestions here are not working for me well。So I'm going to order mine。

Where the face count is to？So that will limit the ones that I have to where I have the count being to and then it's going to order them descending。

 so whatever's left after that， I'm going to sort and reverse order because I want the first one first and the next one next。

Or we could just order by， we're just having some thumb of this。

 so this will be my pairs and we repeat it for the other pairs。Love other pairs。

This will be the other。Face value count。哎。Now， I can compare if my pairs。Now I've got the first one。

 right dot。呃。Pears。Oh innumerable goodness， right， I need the first one pairs not first。That。

Face value。I's equal to the other' first face value。So grab the first thing that's in here。

 So Inumerable is a little weird。 It's not actually a list as I ordered a numerable。

 You only get so many things on it here。 So like pairs dot。 I only get。A couple options。

Here there is no like， hey， I want to get something at a given index because it's only innumerable so you can only loop over it individually in a for loop or hey when I got the first one out。

 the next one out。Got some options。So we've grab the first one， if it matches。

 then I need to compare the next one。All right。We do that so if they match。

This has getting really ugly looking， right？That's all right， we're just having fun。

You're having fun， right， it's fun。Who knew you could get code that looks so pretty like this？

So if the first match。Well then I want to look at the next one here。I can't really loop。

Through the I could do two different loops， it gets a little weird as I'm going through。

 I let check hey， if my pairs dot now there is no second。But you can say。

 I want to take so many here。I could take the values out。 So this might be easier。

 So to getting first。 let's do that。 So it's。Let's do so。

If I don't want it to be an I ordered innumerable， if I want it to be something that's workable。

 there's a two list option。 So we're going to take all these two list。

 This will make life a little easier for us。Now if I have two lists here。I can say payers at zero。

Face value。I like this better， zero， the face value。So if they match。And the next one's matcher。

 anyway we want to compare these or we can loop through， we can do a little four loop。Right。

 maybe the for loop the for。Index is zero。Index is less than pairs。 count index plus plus。

And then if my pair is at the index。Index is less than the other pairs。At the index。

Return negative  one， I must be less than。 oh， sorry， pairs that in the next face。

Face value compared to their face value。So compare the two phase values if I'm less than。

 return the negative one。If I'm not less then， right else if， if I'm greater than。Greater than。

I turn a positive one。If I've gone through my first pair and my second pair， and they match。

And I haven't returned something yet， I can return zero。 We're both two pairs。Oh。

 we can't even return zero yet， we need to now compare the last card。We had a last card， All right。

 let's go back to our face counts。This will be really ugly， but now we can say return。

 we'll do it on one line because everyone loves doing stuff on one line。

So we'll take our face counts。Where。My face count。Please count that count。OfFace count。Face counts。

No， face value count。 Sorry， face value counts。 F value counts。Face count dot。呃。

Count is equal to one。And want that one？I'm going to grab just the one where it's equal to one。

Because I know there should only be one left， so I'm going to take that one and I'm going to think it's。

First， maybe the first one that we get here。It's face value。Minus the other one。그래서 그이 있고。M be。

 might separate other face value count。All right， we need to put a bunch of notes in here， right。

 because this doesn't make any sense yet。You sort of see where this is going， right。

 So in your face value counts， grab the one that there's a single above because I know I had two pairs。

 So there was two， two， and one。Had to be。 That's the only option there is。

 So grab the first one that matches。 In remember this is this innumerable thing。

 If I wanted that like two list， I could grab index 0。 should do that two list and take index 0 out。

Sp value， does that look better than first？ turn it into a list。

 we have the first item out of the list。So we're going to limit get just base value counts。

Where count is one。And compare that face value。To the other， face value。Right， this one limits fine。

Just the。Face value counts。count of2。All， those are the pairs。

You need do all sorts of fun stuff here。Do you think this is easier than doing loops？ね。Maybe。I mean。

 like having to count all the face values here would not have been too bad， right when we had here。

I would just gl through this and find the twos。And I could go backwardros through them and find two。

 maybe。I don't know if we've done anything better here with Link。😡，But， it looks fun。

It looks fancier， right？With this face count list。Because we're in order of our faces。

 because we took the enums here， we would just go backwards and find the first two。And say， hey。

 if we found the two here and that one's not a two。I must be bigger。That sort of thing。

 so we'd have to do some other kind of logic to repeat that with this face count。

Versus getting all these face counts out this way。Also linked stuff is lots of fun。

 but it's just anonymous methods， it's just creating a method that gives you back a true or false。

Essentially and you can throw them in all sorts of things you can count， you can order， you can wear。

Any of these things here， these are all just extension methods that。Give you something。

The select is a little weird because this creates like this where it says a is an anonymous class essentially here。

 so we made this new keyword that says" hey， make a new class。Where you have a face and account。

So I don't need to write code that will help me track a face value in account as its own separate object。

We're just now doing this sort of by name， so because I called it face value and because I called it count。

 I can get face value and count everywhere else here， they only exist because of this new keyword。

So the new keyword。Greatates and anonymous。Class。The attributes。As named。

And you can have as many attributes as you want in here。You can say apple， and give it a value here。

So if I just kinda separate。Apple equals Apple。Now all of my face counts now have an apple。

I don't know why， but we could， so anywhere I had face counts right and say face count。 Apple。

It exists because I defined it here in my new function。It's really powerful。

 So it just saves us the typing of let me define a class and create instances of that class it's just。

Shortcuts。We could do it that way， we could make our own， hey。

 here's a face count class that has attributes for the face key in the count。That's the hard way。



![](img/cbfcd160ef5e32b699cb580488c5cbc6_28.png)

It just gives us lot of shortcuts。 So a lot of times we'll see this weird stuff come out of the chat bo。

 This is why it's super helpful to understand what it's doing。

Now we got lucky the first time it didn't until we asked for it it didn't do that but when we asked for it it gave us this fun nonsense that groups and selects and orders and does a lot of those things for us so we just kind of work through that chain of okay this thing happens first and then this thing happens here and then this thing happens here。



![](img/cbfcd160ef5e32b699cb580488c5cbc6_30.png)

We throw them all together。So the wear clause here is super handy for filtering lists。

Anything that we have is innumerable， you can do a wear on。It said， okay， here's a big list。

 I want where something is true。And we give it some sort of expression here， this lambda。

 this anonymous expression here， this anonymous function that will go and tell me yes true or false。

 and I can now limit。My counts here， pretty quick。So I'm like。

If we had this face value counts as something here， right， we can have a。Public booleying。

I don't know， is for of a kind？And pretty quick in here， we can get our face value counts。

Essentially this， I don't even need to order by descending right。

 I just want this I don't actually want Apple in here， sorry， take that back out。

I just want this piece here。My for a kind then。In return。Cards， grouped like card face。呃。Select。

Key in the account。Grouply account。到。What to lists， maybe。Or let's do the select and then dot where。

Hold this down to the next line。Fun， you can click those， it's really annoying。

Where I was at face count。Facecountgroup。 count。Equals4。Thats。I't want two lists。到了。Count。This one。

So group them together， right group by the card face， get the groupings out。Here， where the group is。

4。don't even really need to turn that into its own select， I think we can just say where here。

 so group by the card。Those was group by groupby you give me the grouping。

So I could just need the group count。Let's skip the slide， so I think we can say we're group。 count。

Group。 count is four。嗯。And it count。 I'll shoot。I broke it no。I guess we got to group it together。

 I thought we could just use group。Oh， the count function。 Okay， count function。 there we go。

Roof out count。Equals 4。So grouping together， if the group count is four。

And we turn that into a list。 we count that size of the list， if that equals  one。

 otherwise it's zero， right if I don't have a four of a kind， and this is just true false。

This is kind of nice to have as a one liner right， but you can also if you had this card face counts as a value somewhere。

 we could see if this one contains the value for。You don't have to do all of that each individual time or。

 so maybe every time we added the card， we could change this here， right， as cards change。

Maybe want to go and compute that sometimes or figure out the cart banks。Right。

So the other option we had right there was our face counts， we can return face counts。

That contains four。Is that easier than this one？Both always work。All right， we had no fun。



![](img/cbfcd160ef5e32b699cb580488c5cbc6_32.png)

All right， so next week then we got a couple things still we're going to talk about。

Delegates and events。So these are delegates， we'll get more into what that actually means it might make a little more sense if we talk about delegates。

 events are super fun。How graphical user interface applications are event based as things get clicked on。

 things happen， we can use our own events to make stuff happen when things change。

 which is really fun and then we'll talk about threading。

And a little bit of ASnc programming next week， yeah。That he wants to。Your daughter go specifically？

P。If you want it， go for it， if you don't like it， don't like it， that's fine。



![](img/cbfcd160ef5e32b699cb580488c5cbc6_34.png)

Yeah， just。We can do a lot of this stuff with it， that's all。

 but you don't have to and this it gets pretty messy looking。

And that's okay right there's lots of different ways to go out of here we're just trying to play with some of these things here so using this link syntax。

This is going to take a while because it's super weird looking to start。But it's here's the item。

 here's what I want out of it here with this little name。

 so we've done the expression backed properties， it's essentially an expression backed method。Let's。

 here's the thing， here's my method， but it's just in a little bit of code here。

So just like we could take a property and they could be an expression。

 like the rectangle area was just length times width。It just looked like it was a property。

 same idea here。We're just giving at the expression。 Here's the code that runs。

 instead of a function。Let me just say from curly Graces。So lots of fun stuff。

 people love link code and C sharpp， we'll see it all the time anytime we're dealing with collections of things which a lot of times we are because we're working with bunches of values at a time here。

 especially when we start working at databases， so if we come back from break and we work with databases。

 all this link stuff will be super handy。And we'll use all this link stuff when we work with databases。

 and this makes life really easy for us， we don't have to know anything about databases or SQL to work with databases。

 it's really fun。So we'll get there。All right， it's been a long night， thanks。If you got questions。

 let me know we've got some time， so don't sweat it。

 but do get started at some point rather than later。



![](img/cbfcd160ef5e32b699cb580488c5cbc6_36.png)

For that project， right？We got until the 14th。Let me come back。Right。See you folks next week。



![](img/cbfcd160ef5e32b699cb580488c5cbc6_38.png)