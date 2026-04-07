# 【全集】密歇根大学-基于C++编程的数据结构-中英字幕-1080P-p04-Lecture-4---数组与向量--BV1KfNFzrEtd_p4-

Awesome， sorry， missed you Thursday。Good meeting with the surgeon。 Of course。

 you took all the five minutes with me。 Like doctors tend to do for a full appointment。 was sure。

 I said， do things at all hurt。 Everything looks good。 So it's good to hear。

 And I'm starting to feel better。 So we're gonna get clock back up this week。

 we've got arrays and vectors。 You should have already done。😊。



![](img/438760ab0c05c1f55bc9c4cf91192229_1.png)

Most all of this， last time we're going to hit it again。

 and then I'm going to focus on two dimensional arrays and vectors because I think they're much more interesting。

 with rows and columns。They're not actually in rows and columns。

 but that's a nice way for us to visualize things as otherwise it starts to hurt our head。

 And then if we're feeling。Like， we want to have even more fun。 And maybe on Thursday。

 we'll get into three dimensional vectors and arrays where you have rows and columns and height。

 right， These sorts of things get to be a lot of fun。

 You can go 4 and 5 and 6 and 7 and n dimensional。 And I honestly。

 I don't even understand it after three， like fourth dimension just。😊，I can't do it。

 you can if you want， and if you get it great more power to you。At that point。

 there's got to be something better we can do and a little easier to do because having the track four dimensions is just crazy。

 But， and that's okay。 So it's all from chapterpter 9 of Zy bookss here， the Rain vector's bit。

So I'm going to assume you know a lot about them， is that。



![](img/438760ab0c05c1f55bc9c4cf91192229_3.png)

That's fair to assume or like， do you know nothing about them？Yeah， vectors in arrays。Okay。

 in the middle， all right， good， good。4 arrays and vectors now I probably should apologize。

 I think arrays are really obnoxious and you can shoot yourself in the foot with them and I just don't use them so everything I do will be with the vector。



![](img/438760ab0c05c1f55bc9c4cf91192229_5.png)

![](img/438760ab0c05c1f55bc9c4cf91192229_6.png)

Because they're better。 they're technically ever so slightly slower because there's additional stuff that has to happen behind the scenes for vectors to actually work here。

 So， sure， but for our purposes， this difference in speed does not matter we are not going to do anything anywhere near the scale where the speeds going to matter for us so we don't It doesn't matter。

Hder our namespace。Standard。And great。 So we're gonna include Yeah。

 how think of a change in speed is it if you have like a big program versus if you have a smaller。

If you're doing something a million or a billion times， it matters。

And if you're doing it 10000 times， no one cares。So it's got to be a really large amount of operations for really matter。

They' they're not very much different here， just because it's a class in the library。

 it has to do a few extra things every now and then， that's all。So we're going to include vector。

Here， now we worked with dynamic arrays and dynamic memory。 And that was lots of fun。

 And it was nice that it didn't have to be a。😊，Constant static compile time value。 That was nice。

 Ves didn't have to be that anyway， where we could push back to vectors。

 We could expand them as we wanted。That's the nice big benefit。

 They don't have to be stuck at a specific size here。 And that's why we really like vectors， so。

Let's go ahead and see if we can have a little bit of fun with our vectors here。

So I think what I want to do is make this into a class。

 so I want to make a class that lets us play Ti ta toe。That sound like fun。

 and then we'll track thetic ta toe board as a vector。 We'll go make a class for it。

 So we'll go add a header file。Again， I feel bad every time putting all of my code and header files。

 it's technically bad， but I'm just lazy。Don't shoot me。 It's it'll be fine。 If someone tells you。

 you have to do implementations in your CPP file to smile a no。

 It's not that much harder to put them in there。 It' just one extra step that I don't want to do。

 And then it makes testing harder for me。 So that okay， we'll call thistic ta toe。Here。

So when you do using your namespace standard， and you do include vector。就是。

And we'll have our classtict toe。On a private section。

 and we'll have no private section and level the public section。

So private section for Tiact toe needs to be the board so I need to track all nine spaces of this Tiact toe board。

Again， I like vectors。 we can use an array， but I like vectors here。

 so I'm going to make a vector of type vector of type cha。Right， so vector of vectors of characters。

 That's my two dimensions here。 right， so I'll have。Individual。嗯。Each row here。

 and then I'll have the rows like stacked up in their own vector。

We'll draw a picture in a second here so here's the board so that's our private board here。Now。

 what do we want to do with this。 Well， when I create an instance oftict toe。

 I want to make sure I have a board， and it should be empty here。

 So we don't need any arguments for it here， but we need a constructor that can go and give values to all of our attributes。

 The constructor's job is to give value values to your attributes。 How do you create the instance。

 Give it something meaningful some good values here。 So we'll make our board。 then。

 and we're going to push back a vector of type cha here。嗯。And we're going to do that three times。

 But each one of these， we really want to add three empty spaces to it。 like three empty characters。

 So maybe we actually wait on that one for a second here。 Maybe we'll make our row。

 So our vector up cha called the row。 And now you can initialize these。

 which is nice with the initializer。 So you don't have to go and push back three different times。

Have you've seen the vector initializer， you just give it your initial values。okay。

 so I've went and added the row and then I'm going to go add that row to my board。

 which is a vector of vector of chas right now that I have the vector of char。

 I can push that back onto the board。And we'll do this three times， right， so for。

I don't know in row number zero。No number is less than three。Rll number plus plus。

We'll go make that and then we'll push it back， we'll take my board， and we'll push back the road。没。

So make a vector of char， three empty spaces， and then add that to the vector of vector of chas。

 because that's what this one can store。Though it fits the type that the outer vector is。

 Its type here is a vector of cha。So now we've got an empty board。

So we probably want a way to print the board or return the board as a string。

 I generally like returning things as strings from classes。

Because not every program you're to write thankfully is going to use C and and C out right Most of the time we're not going to be doing stuff with the console input put and output in the real world。

 There are some cases we do， you know， and it's fantastic。

 but rarely do you folks ever use a program that opens up the black box and terminal and says。

 please type stuff in right。It just doesn't happen for most people， right。

If a class is tied to outputting stuff to the standard output， it's not portable。

 And that's one of those dreams of object directed programming。 is our code is reusable。

 It's portable。 I can take this amazing class I wrote and use it in a console application or I can use it in the graphical user interface application。

 I can use in a web application。 I can use it in the mobile application。

 I could do whatever I want with it。 But if you're tied to the standard output， you can't。Right。

 so that's why we like representing things as strings。

 So we'll make a function that returns a type string。 have to include string。Cute string。

 there we go。What do we want to call this？Display or something， I don't know。Is that probably okay？

That's fine So what we need to build the string then for the result then it's going to start off as a nothing to start and we need to start going and adding all of the pieces to it here so and I want to make it look pretty right because we like when things look pretty so the Tit toe board should be nicely divided right with our lines down between the columns and the lines between the rows here。

So we should want to make that work。 So we want to take our results。

 and I'm going to add to it here just append to it。 my board at row0。at column zero。

So give me the first row here。And then give me the first item in that row， the column0。

 right so we think of this as row， and then we think of this as column。It's not exactly like that。

 but it works out visualizing it pretty nicely if we stack them up we go to vector on top of the vector on top of the vector。

 we get rows， and we get columns。Look at that one and then we get a character right of maybe the pipe divider here。

 and then we want to append in the next one here。Ward at0 and then column1 and then aend in a pipe again。

And then append in board at two， still row 0 at 2。That works out nice， right。

 and then I want to do it again。Right but now I need to add that divider row， right。

 add my dashes across。 so' take my result plus equals。 And when it's just a bunch of dashes， right。

 So first one， second one third。Fifth， is it five， one， two， three， four， five。

 I think it's five characters here？Why I don't in， oh， but we forgot our new line， right。

 we also need the new line character plus。嗯。Oh my goodness。Plus an end， may I add an endline？No。

 okay， we got to add the backslash end character here， right？

Add our own new line character right you said an end line I think that'll add in better for us here。

 we'll have that one in plus an end line here and then we'll repeat again here。

 so but now we want row index 1 right give me the second row index1 because we always start counting by zero index1 index1。

 another one of these and then I want the third row here， which is index 2 index 2 in index 2。

So we have basically the same code a bunch of times， I feel a little bad about it here。

 we could use a loop。Sure， I don't know if it's actually saving any time to add a loop here versus a little bit of copy paste。

It's probably okay， right？And then when we're done， we're going to return that result。Okay。

 not the most efficient。 That's okay。 Don't， don't sweat it here。 It's， you know。

 one is it five times 5， it's 25 characters that be put together in a string。 It's probably okay。

 So you want to make our board and print it， right。

 Other things that we want to do with the Tit toe board then are。

You should be able to mark the board， and we probably also need to know whose turn it is。

RightBecause whoever's turn it is is the one who's marking。 So when we start here。

 we probably need a char for current player。And well， usually x's go first， right？

So you can technically initialize things in your declarations here that's really ugly in bad form。

 so don't do it， right put all of your initial values in the constructor。

 that's the construct's job you know assigning here to X is probably okay。

 but again it's just really ugly and bad form， so don't do it right so to say， hey。

 my current player equals X。Right current player X， we'll always start with x。And then， we have a。

Some sort of method， probably avoid void method， right， to mark the board。 We'll say mark board。

That probably needs to know what row and column they're market right I don't know how someone else will get this input。

 I know for our purposes we're going to use console based input we'll ask the user for the row in the column。

 but a graphical user interface might do something else。 A web application might do something else。

 your mobile app might do something else。But what our class needs to know is what row and column so you tell me the end row index and you tell me the end column index。

So if you tell me those two things， I'll go mark the board for you right。

 but I need to make sure it's valid。 right， You can't put a mark on top of someone else's mark so we can check and say。

 hey， if my row sorry board at the row index。At the column index。Does not equal an empty space。

 then we've got problems here， then we can throw I don't know， argument exception or some was it。

Exception。What do we use here？Inval。It's an invalid argument。Why can I not remember what we just did。

 we just did this what we' were using。You guys forgot to， okay， I don't feel as bad then。



![](img/438760ab0c05c1f55bc9c4cf91192229_8.png)

I'll just go look， what do we do here？不需要れ。Not in our class。

 right our class should throw and then it's up to members using it to go and deal with it here。

That's the exception of pointers， where was it hear？Just a header file， my goodness in oh， lowercase。

 invalid argument， Oh my goodness。

![](img/438760ab0c05c1f55bc9c4cf91192229_10.png)

Sure， okay， lowercase invalid argument。 Oh， we didn't that's right。 We didn't include it here。

 So we had to include。Standard exception or something， standard exceptions， there we go。

Now we'll get their invalid argument okay。I remembered。 I't looked it that out。 That's fine。

 So' throw throwing any valid argument here， location， around space， not empty or something。

That's no good here。If it's not empty， almost not empty。

 The other thing we should probably check for is to make sure these indexes are valid。

But our vector kind of does that for us， right， If you try and get at a bad vector location。

 it yells at you automatically。It'll still throw an exception。 It just won't be from our class。

 It'll be from vector。 That's probably okay。 If you wanted to be fancy， we could make a check here。

 So the exception comes from our class。It's perfectly fine。 It's still getting checked， right。

 because you can't give a vector in invalid index。 They'll yellall at you here， which is nice。

 So we go out a little note vector。Checks for valid index。We'll throw。Okay。

 so if we didn't throw now a lot of people here put the else because they start an if block。

 It's redundant。 You don't need to at that point here， right， because if you throw the code stops。

 game over， it doesn't get any farther here。 So if the else is redundant。

 save yourself two lines of code， three lines of code a little bit of typing here and just don't bother right。

 So let's say hey， my board at the row index。I have the column index。Colum index。

Is equal to the current player。Put the current player's mark in that location。

 now we need to change current player。Okay。Most everybody does it this way， we say， hey。

 if current player is equal to x。Then current player equals O。Else。

Current player equals x this how almost all of you would write this， right？

Is that that a pretty fair assumption。 Okay， you know how I know when people cheat。

When they write this garbage， they sayCurrent player。Equals x。Ifth current player。Equals O。Otherwise。

Otherwise X or something。No， otherwise oh。If you write this。

I'm like 99% sure you didn't do it yourself。 And you got it online from ChattPt or someone else online。

 right， ChattPt loves these awful ternary expressions。Loves them。

 I hate them because it's super confusing， like。What is happening here？

If you've done it enough here and you've been programming for lots of years and you're familiar with them you're like。

 oh， O， right， this is like my if block。 If it's true， I get the thing on the left。

 Otherwise I get the thing on the right， who comes up with this stupid syntax。 I hate it。

 I just hate it。 right。 I would much rather spend the time typing this out here than a ternary。

But again， you know， style preference， sure you could feel good that you used one line of code instead of six。

 but you know， sure， good job， you're fancy。I don't know。

 I would much rather have more readable code than something I have to spend 30 seconds looking at and trying to remember which one comes first。

 That's all right。Should we leave it because we're fancy？We can leave it because we're fancy。

 That was a control slash， by the way， to comment and oncom。 If you grab a bunch of lines of code。

 your control slash shortcut， we'll comment it all for you， right。嗯。This gets a lot here。

 that's okay。Just for fun。 So after the player goes， move to the next player right。

 we probably need a way for the game to tell the player。

 the person using the game class our Titko class whose turn is it right。

 So a char for I don't know whoses turn is it。Who， who's sort of apostrophe there。

 but we can't put the apostrophees in it。It just looks really weird。 I don't know。

 Well'll just say Git current player。 How about that gett current player。

 That sounds much more programmatic anyway， right， as a gi function here。

 So we'll just return current player。hey， it's X's turn。 It's always turn。 Sure， right。

 you mark the board。 We change the player。 mark the board。 We change the player。

 displayplay the results now。We don't have a way to know if the game is over or not， yet。

That's the next thing we need do to figure out is the game over。

 And that's probably a public function。 right， Our， our class should take care of that itself。

 That should be one of the details that our class knows is whether or not the game's over。 right？

 So we'll have a boooleing here。 right That's either true or false。 It's just a yes or no。

 games over or not here is game over。哎。So to figure out if the game is over。

 we have one of two things going happen either somebody won or it's a tie called a cat's game for some reason I have no idea why they call it that。

II kind of want to Google it now， but that's okay， we don't need to spend the time， right？

So either somebody one or we time。 So we can do that， right。

 we like to take big problems and break them down into smaller problems。 Let's do that。

 So we're going to return。 This is。I don't know， has winner。Or is tied？

We can have a has winter function。 that will be true。 Someone is one or not。

 and we can have it is tied function， whether not tied or not， right if either one of them is true。

The game's over。 If neither one of them is true， then there's still more game to play， right。

 so we can ore those together here。And says， oh， I don't have those functions。 That's okay。 Now。

 these are probably private functions。 because we have the is game over。

 If you want to make them public， it's not going hurt anything， right。

 Just thinking about what we want to give to the person using my class。

 We want to make this as easy for them as possible。

 If you give them three options and they like accidentally loop off as long as the game isn't tied keep playing。

 they screwed up。 So it might be better for us to assume people using our code are stupid。

what we should assume our users to be right because users will do the weirdest stuff to our code。

 we say， hey， enter a number and they type out the word 10。Nobody does that。

 Why would you do that and then crash my program， right， That sort of thing。

 So I think private is better for these。 Me it how to make them public doesn't really matter here。

 but we'll， we'll make them private for now。 So this is a booleing is tied here。

And this one's actually really easy。 We know the game is tied if there is not a single， empty space。

Technically， it could also be someone could have won at that point here。

 But because we know we can check both， we're probably safe to just， if there's not a space。

 we can assume the game is probably tied。 Is that that fair。Might technically be wrong here。

 Maybe we might able to check if there's a winner and if there's not a winner， then it， But again。

 it's fine here， assuming。There isn't a winner。What elsel's problem to check。That's fine， right。

 This is just our code。 It's our internal code we're helping with here anyway。

 So we're going to go through。 So we'll say for now this one here is a vector of char row called the row in the board using our little enhanced for loop。

 So for every row in the board。Here， let's go do that。 And then for every char。

 I don't know what space in the row。Let's go look。If the space is equal to a space。

Ope some parentheses here。 Sorry， if space is equal to a space， let me return false game over。

lowerowercase stuff false。 There we go。 We found an empty space。 You cannot be tied。Right。

Can't happen。 There's an empty space。Okay， so we can quit immediately if we've gone through every space in every row and we haven't returned false at the end of that。

 we can return true。 We must be tied because we're not not tied。没有。Okay， so that was pretty quick。

Loop over if you find a space， stop， game over， right？

They has winners a little bit more complicated here。So Booleing has winter here。Really。

 this one now is three different pieces。 right， You can win by row。

 you can win by column and you can win by diagonal， right， either diagonal here。

 So let's make a hard problem easier， right So we're going to return， has winner。By row。

Or has winner by column。Or has winner parentheses here？Has winter by diagonal。喂。

It's that one or that one or that one， if any one of them is a winner， sure， we are a winner， great。

We can break down into smaller problems anytime you can break it down into smaller steps， go for it。

Maybe at some point we want to stop， but I think this is a fair one to break up here because otherwise it's going to just be three different pieces here anyway。

So let's check by row first， so let's do a Booleing has winner by row。Okay。

 well this one now for every row here。We're essentially copy pasting now now we don't want if the cha is a space here。

 we're not checking that。We're going to go for every row in the board and then for every space in that row。

Well， really， we don't even need to look at every space in the row。

 what we want to look at then for every row is if my row at index zero does not equal a space。

Because if we're not a space， then I'm either an x or an no。And if I'm an x or an o。

 then do I match my neighbors So if I'm not a space。

And my row at index 0 is equal to the row at index 1。 Do I match the next column。Right and。

Do I match the last column row at zero equals？Row two。

If I'm not a space and the first match is the second and the first match is the third。

 I'm either all three x's or all three O's。I don't care if it's X or O。

 It really doesn't matter at that point。 I could if we wanted to return the X or return the O and be fancy here。

 But most people can look at the Tictic O board and know who won。

We're going to assume that level of intelligence from our people， which might be a stretch， again。

 users are stupid， but that's okay。 so if that is true， then we can return true， oops， return。True。

 we found a winner。If we've looked at every row and didn't return true， we can return false。

 We didn't have a winner。No winner by row。That part makes sense。

Now we get the same idea for columns here。So a column I'll just copy paste。

 but now it's not for every row in the board here。Right， we want。For。

Every column index says I want to check column 0 for row 0， row 1 and row2。

 I want to check column 1 for row 0， row 1 and row2。

 I want to check column 2 for row 0 row 1 and row 2， right so。

Gets to be a little bit more awkward here， but what we can do is we can go by index so we'll say for int column index。

Is zero？Column index is less than three column index。Plus， plus。Now。

 you might be tempted to have I's and Js for indexes of rows and indexes of columns。

Please don't do that。 It drives me absolutely bonkers， right， Just for me。 Please don't。

 I can have a really hard time telling difference between an I and a J and code here。

 They look so similar。 And when you've like been looking at code for 8 hours a day。

 just staring at your screen， things start to get fuzzy and blurry。

 And despite how much coffee you drink， you still just get really confused。嗯。

It iss just not worth confusing people when you know， we can type three more letters here。 And again。

 you never type this every time。 You let the computer type it for you。

 So it's not like I have to type six characters every or9 characters every single time，11，6 plus 5。

11 characters every time。 I type two letters in a tab。 It's not an any slower here。

 and it's just way more readable。 Is that that okay。All right， glad， good， all right。

 So now we're going to say， okay， if my board。At row0， at the column index。Is not a space， right？

 So always row 0 at the column index。 This will be row 0， column 0， row 0 column 1， row0 column 2。

 as we go through a loop here。 right If that one is not a space and。

My board row 0 at the column matches the board at row 1 at the column。 right。

 Does this row for your given column match this row for the given column here right and does。

That row at zero right row zero at the given column match row2 at the given column So it's just a little longer here。

 but we're using the two dimensional notation every time here for a given column index looping through three times。

Again， we could probably even avoid the loop if you just wanted to type it out three times。

 it's not too bad here for the next thing we're going to do， we're going to do another game。

It's much easier to use the loop， I promise because there's a lot more possibilities with Connect4 than there are for TikTo toe。

 is that okay？But now we have a winner by column， if we find a winner great。

 if we went through all three columns and didn't find a winner， return false， no one won by column。

The last one is has winter bi diagonal。 Now， this one again， is a little bit different here。

 So this is Boolean has winter by diagonal。没有。You could use loops。It would be fine。 I'm not going to。

 when we do go to connect 4， you'll want to use a loop。 But again， for our example。

 it's just easier not to hear， so。In either case， the center square。Has to not be a space， right。

1 one。Because both diagonals run right through the center right， So if we can look at1，1 first。

 so we can say， hey， if my board at one at one right， rowow 1 column 1 does not equal a space。

 That's the initial condition here， right and。Then now does this corner match the center and does this corner match the other corner？

So that's 0，0，1，1， and2，2， row，0， column 0， row  one， column1， row two， column 2。Right。

 that's our downward diagonal。 And we could break that up even further if you wanted。 at that point。

 it gets maybe a little bit silly。 It's probably nicer for connect 4。 But again。

 we'll get there later。 So board at 0，0。Is equal to board at 11。1。1， right。And again。

 I'm using the index notation on my vectors， you could use the dot at notation if you wanted here。

 both should work just fine。

![](img/438760ab0c05c1f55bc9c4cf91192229_12.png)

This one does give you the checking， doesn't it，ow， I don't remember that now。



![](img/438760ab0c05c1f55bc9c4cf91192229_14.png)

Does。Fs checking。I don't remember anymore。Let's see。Syntax is used。When using the operator。

Undefined behavior， but we like the square based notation。What。

This is not telling me what I wanted it to do here。All right， now I'm feeling lazy， okay， let's。



![](img/438760ab0c05c1f55bc9c4cf91192229_16.png)

Do you guys remember if it does or not？I don't remember at the moment。 I'll stop my head。

If it gives you the exception for out of bounds checking with the squareb notation。I thought it did。

 but now I don't remember。 we just do a vector。Event here， numbers。One， two， three。

Let see out numbers at three。And can we just run this one。I think maybe I can just run this one。



![](img/438760ab0c05c1f55bc9c4cf91192229_18.png)

I don't ever remember this。Hey， okay， it does fail， good， yeah， it crashes on us， that's good。

 that's what we wanted index out of range。

![](img/438760ab0c05c1f55bc9c4cf91192229_20.png)

For some reason， at one point I thought only the app function would do it。But it's undefined。

 So I guess they can implement it however they want。 So that was a fun rapidbbit trail。 I'm sorry。

Anyway， so does 0，0 match 1，1 and does board at 0，0。Match board at 2，2。喂。That was our check。

 do those three diagonal match here？Right， that one。Then we want this thing。喂。

Or the other thing it gets to be a little bit awkward here。

 but that's okay right so does that diagonal match here or does my other diagonal match here。

 So for the other diagonal， it's not 00， it's 0，2 first row last column right Does that one match the center and then does。

First roll last column match。Last row zero column， first column。So02 is first row over here。

1 ones the center， and then 02， top one over here doesnt match row2 column0 down here。

 so it's a diagonal up。So if it's not a space and。These ones match。Or these ones match。

 We have a winter diagonally。 right， That's a little long。 here maybe we'll bump that down one。

 try to make this look a little bit cleaner if we can that look a little bit cleaner。 Oh goodness。

 what do they do now。At this point here， where's my parenthesesis。 I've got this 1。

 I started that one here。 This one here needs another parenthesesis。

 And then we end the whole parenthesesis here。 Here we go。 So if you do this and say， hey。

 return true。Else return false， you've done a bad thing here。Right。

If the only thing you do is check to see if something's true， return true。Don't bother in the this。

 Just return it。Just say， hey， return that value because you've just said if it's true， return true。

 if it's false return like you've wasted some time here。Again， if you think it's more readable， fine。

 but I think this is relatively easy to get the point across here。

 right we're returning this one and this thing or this thing。

Either this diagonal is true or this diagonal is true， and the center is not this， right？

Then we should have Tactco。Now。You might want them to not be able to mark if there's a winner or it's tied。

 right we've got that option here so we could add that in here so we can say， hey， if has winner。

I'm sorry， is game over right if the game is over？はい。And they're trying to mark the board。

 How will we throw invalid argument exception。嗯。Aam is over。Maybe not a novelvaled argument。

 but that's okay again I just prefer this because it's nice and easy and I'm lazy。

 I don't want to have to go make a custom class for exceptions and do all that sorts of fancy things here。

It's a little bit lazy， I apologize。 But as we're throwing in exceptions。 I feel good。

 So if the game's over， tell them no， you can't play at all， stop， right， if the game's not over。

 Sure， is it not empty， Great， Okay， let's go market， Change the next player's turn here。 Okay。

 so essentially what we get then in over in our game here。We're going to include ourtict toe。

We can go make atic ta toe， so I don't know。Atictk toe。Game here， we go make our game， great。

 and then I can start playing the game。Game do is over， well， not is over， right。

 we want to keep on playing our game here。Let's go print out the boards。

 we're going to see out game display。Right， maybe need an extra end line。

 I think we ended with an end line anyway， but sure。

 we'll find out if we need an end line or not here。 So we'll show the word right。

 and then we'll say whose turn it is here so we can see out。Gamed by Gi current player。

Apostrophe S's turn。Aero N line。And line。There we go。 And then we'll have a probably an int for。Row。

And in column。Right， if you want to put them on one line， great。

 I just don't like lot variables on one line。 I don't know why's I just never gotten a habit of it so then we can see out enter a row index。

And a column index。To mark。Here， right？End line， and then we can see in row index， row and column。

At the same time， if it's this space this， it should work for us。

or this enter this but I think both ways should work with our CNn here。

 you seem be able to seen more than one variable at a time。啊，对。Yeah， shouldn should。I think so。

Maybe I'm remembering wrong。 We'll try it and see。 We'll find out。 right， And then we go mark it。

 So game dot mark board， given the row in the column。Here now this may or may not crash。 right。

 So here's now we're going to have to try block because I know my game might raise an exception here。

 We're going to try。This thing here， and then we're going to catch whether we have like an invalid argument exception。

Valid argument。EX or something， I only can see out the EX。1 here if there's an error。一。If not， great。

 we just keep on going。 Eventually， when the game's over， right。

 this loop stops and we just display one more time。

Maybe we even see out and we say game over or something。Gamme over。哎， and we stop。

Hopefully this works， we'll try it and see， right？

![](img/438760ab0c05c1f55bc9c4cf91192229_22.png)

我 find know。

![](img/438760ab0c05c1f55bc9c4cf91192229_24.png)

No。He， why do you have bees？How are they going to be an output？What did I do？Forward with a B。

All right， Well， let's find now。 Let's put a break point in in here and debug。 Not worries。Al。

 we're going to go display。 So we're going to look at what's happening here。

 So this is our this variable。 We have a board。 Oh， it's null。 I never， Okay。

 I never never instantiated it here。 Sorry， So we have to say my board is equal to vector。

A vector of type cha parenthey。Hopefully that ought to fixix it here， let's see。Now。

 we should have a board。No， really？嗯。I didn't do parentheses up here for Tt toe game， is that it？No。

Just game。

![](img/438760ab0c05c1f55bc9c4cf91192229_26.png)

I don't know。 but all right， I'll put a bright point in here。 What do I do， wrong，' find out。

 So we step into our code。 It should call the constructor cool。



![](img/438760ab0c05c1f55bc9c4cf91192229_28.png)

4 equals the vector。Okay， now board is a value。Make a row， push back the row， make a row。

 push back the row。Make a row， push back the row。Luke is done， current player gets X。

We're good to go， we get a row column。Well， not okay， so checking if the game is over。

 if game is over。So we step into here， so we have this is our board size3， great。

 If we have a winner over we're tied here we've got three spaces， it looks good。

 we've got three spaces， looks good， we got three spaces。 that looks good here。

 So we'll step into So it has winner says we have a winner by row winner by column has winner here。

 so we want to step into our next code next code So it has winner byte row。Not true。Not true。

 Not true， turning false。Good， that we're careful we'll step into the next one。

 Here's winner by column here， Not true。 Not true。Not true， returning false， good。

Step into their last one winner by theagonal。Step over that one， oh， this one's returning true。

If we do something wrong here？If it's not a space and。哦。I missed a set of parentheses here。 Goodness。

 okay。So you guys let me do a dumb thing， come on， you got to catch me。When you and and or together。

 there's an order of precedence。Remember which one goes first。

Hopefully by knowing we have a bug here， you can pick up which one are happening first here， right？

The end happened first。 So I handed these together。Which was false。 But then I said。

 or do these ones match。 yeah， they match because they're all spaces。

So I need one more set of parentheses here around the ore to force this one to be ord first。

 then the whole thing ended with it's not a space， right。Because this is going to be true。Right。

They're gonna to match when the board's empty because a space matches a space， matches a space here。

Right。Okay， now let's give it a try and I can take all my break points， hopefully。

Take on the break point， continue。

![](img/438760ab0c05c1f55bc9c4cf91192229_30.png)

Hey， hey， all right。 I still have bees， though。

![](img/438760ab0c05c1f55bc9c4cf91192229_32.png)

What's happening with that？ What's going wrong on my display， Why do I have bees。

I forgot that the display was broken。 What's wrong with the display。Board。In a space。

 how do I get a be character？哦。I think I need to add these as。Strings here， I it。

 I added there's a string。嗯。Remember how characters are stored as numeric values and their Uniicode value？

I think C++ was adding them together and giving me a numeric value。And saying， oh， yeah。

 space plus this character， plus this character adding a bunch of values together。

 I think that gave me the B。 So I think if I do strings here。It should be a little bit nicer。Oh。

 but I have to do it three times。 Oh， oh， it doesn't like my string。What。Oh goodness， plus。String。

Not like a string。我 comes。

![](img/438760ab0c05c1f55bc9c4cf91192229_34.png)

No， because I want to concatenate。 So do I need to be。I convert。It supposed to convert。

Charge a string。Now the pointer is what the char use string of S。



![](img/438760ab0c05c1f55bc9c4cf91192229_36.png)

String of。That's really obnoxious here。 Do I really have to do that？copes。It， has a character。

 So we say string of this。Sting of this， is that？No， it doesn't like string of that。



![](img/438760ab0c05c1f55bc9c4cf91192229_38.png)

Alright， this was supposed to be the easy part too， shoot，s see。It's not a pointer， though。All right。

 maybe this one came out better。I don't want to use a string stream。 No， it'snoxious。1 and C。

What was one。stringing assignment。

![](img/438760ab0c05c1f55bc9c4cf91192229_40.png)

String plus the C。哈。All of that seems really annoying here， so okay so string。One in this。Oh。

 it's telling it the size。 Okay， so if I tell you what size it is， it's one character。

That looks a little happier。 And then plus that is a string rate。Nothing so helpful。

Why did this one not have to get converted？Super confused here friends， but that's okay。

 We'll do a bunch of conversions and why not。I guess this is why it's bad to have a loop。

or not having the because I have to do this three times now。Right， right。Close enough。

 and I'll replace this one with that one， and I'll replace。No， too much。Just this line here。

And just this line here。 All right， and then we go to the next row。 So row 1， row 2。Row 1， row 2。

Row 1， row  two， All right， do we get them all， Hopefully we got them all。



![](img/438760ab0c05c1f55bc9c4cf91192229_42.png)

Let's try it again。Hey all right， now it looks pretty。O。ふ。

We're getting there because I'm play Tt toe， I'll let you go first if you beat me at Ttk toe。

 you get an automatic A in the class。超过周夫人。We you going to go Yeah， next first。So what row column，0。

0，0，0。 Okay， so my turn。 So if you go there， I think I need to go in the center。 Is that right。

 Sounds right，1，1。 Oh， come on。 I didn't put my o in。



![](img/438760ab0c05c1f55bc9c4cf91192229_44.png)

What did they do。 Okay， is my notation bad。 We'll come back to the game。 We'll fix it in a second。

 So my current player change must not have worked。 current player equals X if current player is O。

Otherwise， O， it should have changed it to O， right？Forget it here。

 I'll just go back to this one because this one ought to work here， right。

 should change current player。

![](img/438760ab0c05c1f55bc9c4cf91192229_46.png)

Let's try one more time。All right， so you went00， I went1，1， there we go。

 I don't know what was wrong with that ternary。22，22。Okay。

 so you want to go for one of these to have two ways to win。

 so I need to force you to go somewhere else， so if I go up here you'll have to go down here。

 so I'll go 01 and then you going to go where to block me。2，1，2，1， okay。

 so then I have to go block U so I'll be at row 2 column 0。

 you have to go block me at row 0 column 2。 I have to go block U at row 1 column2。

 and then you get the last space available， which is 1，0。Gamme over。 You didn't win， sorry。

Did you beat me， did you got three in a row， No， my kids will never play with me anymore。

My wife says I should let them win and I refuse to。

 and she thinks it's mean to like play with the six year old in Ti Taco and never let her win。

But that's real life， right？ Sometimes you just don't win it life。Now。

 she says maybe the six year old isn't ready for that lesson， and I should let them win sometimes。

 but I don't know。嗯。Now， you can never lose a Titk toe if you know what you're doing， that's fine。

 Connect4 is a different story。 So if you know what you're doing。

 you will always win as the first player in connect4 guaranteed it's a solved game。

 which makes it a whole lot less fun to play somebody to connect for if they know what they're doing。

 we so far。Two dimensional rows and columns， right？So you can imagine it like here's the row。

 here's your column， they're not actually stored like that。But it helps us visualize it here， right？

So if we had three dimensions， we'd have rows， we'd have columns and we'd have like height or the layers in between that gets to be lots of fun at one point you used to do like a 3D ma solver or one of the algorithms classes for fun。

That just hurts my head at this point here。 And it does not sound like a very interesting puzzle。

 I suppose it might be， but that's okay。So 2 d rows and columns， we used vectors， again。

 I just like vectors， I like having the safety check where it crashes if you give it a bad index。



![](img/438760ab0c05c1f55bc9c4cf91192229_48.png)

You could still use arrays and just do it by hand。Nothing wrong with that。 It would work for you。

 but you have to be more careful to make sure you're checking all your balances here。 Like for us。

 we just said， hey， I already know it's going to check for valid。 I don't have to deal with it。

 If you forget to do that， you could get garbage values and that screws all sorts of things up here。

 right？ So any time we're dealing with。A raise in vectors。

 You have to be very careful with your bounds。Because if you do the wrong thing， that stuff happened。

 And we saw that with our dynamic arrays。 too， if you try and read the next block of memory here。

 it lets you read it sometimes it doesn't automatically crash on you。 and you just read garbage。

And if you're reading garbage values and putting that into your program， bad stuff happens。

 So there's a relatively common security vulnerability。 that's called a buffer overflow。



![](img/438760ab0c05c1f55bc9c4cf91192229_50.png)

Attack that takes advantage of this sort of thing here。It's not exactly this， but。

In this theme of we're reading stuff in bad places or writing stuff in bad places here。When。

You can get some， something written in memory in a bad spot and makes someone read it。

You have a security vulnerability right， It is actually kind of amusing to me here the federal。

You c plus plus。See if you can find this one here。This was in 2024。They said， hey。



![](img/438760ab0c05c1f55bc9c4cf91192229_52.png)

Maybe people stop using C and C++。

![](img/438760ab0c05c1f55bc9c4cf91192229_54.png)

Because bad stuff like this happens and people introduce vulnerabilities if they're not being careful here。

I thought it was kind of amusing here。That's all maybe that's a little awkward to joke about or laugh at。

Sure， yeah， I'll can you cover that。By being very careful。

So every time you're dealing with indexes and array you have to check it like the idea is it's like a zero trust。

 I think is the technical term our security friends use is never trust your input。

 always go and validate yes， this is good before you do anything with it so it adds some additional work every single time and it's like secure programming making sure we're verifying everything first。



![](img/438760ab0c05c1f55bc9c4cf91192229_56.png)

Because it's really easy to be like， oh yeah， the user probably knows0，1 and  two。

 they're not going to type in one， two， and3 and give me a three in with an index out of bounds。

And then someone comes along like， what happens if I put in the three， Does it do bad things。

 And can I make a hole in your program， essentially， So yeah。

 just just being extra careful that managing your memory very specifically and very carefully gets to be a challenge。

 when we look at using dynamic memory and allocating new memory on the heap。

If we don't delete bad stuff can happen， we run into all sorts of fun things。

 having to deal manually with memory management。 that's why the idea was， hey。

 why don't you use a memory safe programming language。

 something that takes care of that for you here， which is nice and I actually prefer those sorts of languages。

 but that's okay it's not to be a video deal。 We don't do anything super crazy at this level where we're going to run into the issue but weird stuff can happen So。



![](img/438760ab0c05c1f55bc9c4cf91192229_58.png)

![](img/438760ab0c05c1f55bc9c4cf91192229_59.png)

I just thought it was funny。Maybe don't do that。That whole C++ thing， you know。

 that everything's built on， yeah。It's overrated。Okay， so raise back to。

 let's double check the Zybooks here， see where we're at。



![](img/438760ab0c05c1f55bc9c4cf91192229_61.png)

See if we missed anything here。

![](img/438760ab0c05c1f55bc9c4cf91192229_63.png)

So we've got vectors iterating through， oh yeah， so iterating through them can be lots of fun。

Going back and popping back right removing items off your vector is really fun。

 We can maybe look at that。 You can resize your vectors， right which is nice。

 You can have lots of vectors looping to compare swapping rays versus vectors， two vental arrays。

 character rays and sea strings。 I hate these things。In C， strings didn't really exist。

What they had was an array of characters， and they always had a null terminator at the end here。

 It was like a special character that said， hey， my string is done。 Stop looking for more characters。

Which is really awkward because if you didn't include that when you go try and read a string。

 it just keeps on reading and reads and reads and reads like I didn't find your null terminator。

 Where's the end of the string here。 And then it keeps reading into bad locations and memory So all sorts of ugly stuff in C when you get that sort of thing here。

 like， oh， hey， now there's something bad because we didn't read this There's I have to find the comic for you about it here。

 It's really funny。I thought it was really funny。 Maybe maybe you won't。 But。

 So dealing with strings is really not just converting between the two is annoying。

 but this sort of idea。 that's why there was that constructed of the toque pointer to a character array。

 If we're dealing with C strings， you can convert it to a regular string or a C plus plus string pretty quickly as we go。

 So that was good。嗯。C types， sure。The C string library， if you're dealing with C strings。

 you can do all sorts of things with the C string library， you can copy strings。

 you cancatenate strings together， those sorts of things。Sure， I hope you never have to touch them。

 Honestly， they're just a pain in the butt。 So if you do， go look come up。 It's just one extra step。

 you have to do one more careful thing when you're dealing with sea strings because they're treated very special。

 That's all with that one。All right， yeah， so for Thursday。

 we'll spend more time playing with our vectors using some of the other vector objects here。

 navigating around vectors using the iterator is kind of fun using our vectors that way。

 I don't have too much more today。Does everything make sense with the project and the video I posted？

For that I call it the rule of 3。 That's what the Zybo called it here。

 Like if we are using dynamic memory and we have a destructor。

 we also then need to deal with copy assignment operators or sorry copy constructors and copy assignment operators。

 We need to make sure we're dealing properly making those copies。 If we're using dynamic memories。

 we don't end up with two objects both pointed at the same location in memory。

Because then we don't actually have a copy， you have a shallow copy。

And then if you have a shallow copy， someone else changes theirs。 They've just changed yours。

 And now you're sad。 This is not a real copy。 so we'll be using those in the assignment for the project。

 right， so we make our。Clas year， I didn't have the rubric shoot， I'm sorry。

I think how did I break it up here？wasnn't a whole lot here。

 I think there like two points for fighting pet and then points for de points for copy instructor。

 points for copy Simon operator， I'll add that in for you。

Just kind of break it out because this was 10 points here。 So we have 10。 can go out here， right。

 so this is project 0。Here， these are all going to be one point each here。This will be trainer。

Trier class， private attributes。RightYou've got all your private attributes。

 right your point for that here then trainer class。Classs constructor。And then a trainer class。

Copy constructor。The trainer class。I'm going to copy that。We copy。Assignment operator。

And then our destructor。After。Here all are one each， right？And then we had our methods here。

So this is private attributes and Gi methods。So you should got to get those things we're not going in setting any of those。

 know want add experience points。Tiner class。Experience。Points。And then we had ad fighting pets。

Your class。And fighting that。And then we have the add more fighting cut storage。

 there we go train our class。Storage。I didn't put all in one word。

 sorry for that one and then the fighting cut class。没给你。And got thes。Butlic gets。Now， these ones。う。

If you want to set them fine， if you don't think you should be setting it， that's okay。

 I think it's fine as have gets and sets。 This one can just be really boring here。

 We don't really need to put a whole lot of constraints around this one here。 know。

 at some point you might limit the number between one and what do we have like 823 some 12 is it 1100。

 I forget now， we keep adding more Pokemon。 I mean fighting pets here。

 totally not ripped off of anything here。 Sure， if if you wanted to add some constraints we could we don't need to at that point。

 So those are 1。1。 So that should add up to the not do it right。Oh， that's only 9。 Okay。

 let it display they miss here。 class attributes， Deor having started operator methods。

 The add more storage， that should be worth two points here。

 right because that's a little bit trickier right where we're going through and copying from the old storage to the new storage and then delocating the old memory and assigning that one's add a little bit of extra bit to it there。

 So all right， So there's a rubric， there's 10 points for that one here。

 So essentially piece by piece by piece。If you get to next week and you don't have it all done。

That happens。 It's okay。 I mean， hopefully you get it all done。

 I love whenever it gets 100% on these。 right， It's all doable。 But if not focus on。

 here's one point， here's  one point， Here's one point。 Do the things you can for points。And。

Give me a solid try for things you don't know how to do it。

 I can at least give you partial points for trying。 right， Hey， I don't actually know how to do this。

 but'll I'll make one。 It just won't function properly。 I can give you partial points， right？

 That makes sense。Okay， so we'll work off of that。 Again， this one is due。That。

The fourth So next week， Three，30 PM。 So we have a little bit of time next week。

 I don't think we'll take up the whole time talking about vectors and some of the other fun things we can do with vectors。

 So have a little bit of extra time to work on that as well。 If you got questions， let me know。

 if not， we got lab tonight。 So we'll do some more 2D vector stuff for labs。

 We have a little bit of fun。 making connect for。 I think that's always lots of fun。

 we can go from there， okay。😊，All right， awesome。 Well。

 hopefully you can go find some food somewhere。 I don't know if anything's hot anymore。 but again。

 if you guys complain about that， they might listen， they don't care what I complain about it。

 So please let people know。 All right。 And thank you so much。



![](img/438760ab0c05c1f55bc9c4cf91192229_65.png)

![](img/438760ab0c05c1f55bc9c4cf91192229_66.png)