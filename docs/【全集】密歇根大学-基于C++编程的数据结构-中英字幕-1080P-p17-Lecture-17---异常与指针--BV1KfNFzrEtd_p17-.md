# 【全集】密歇根大学-基于C++编程的数据结构-中英字幕-1080P-p17-Lecture-17---异常与指针--BV1KfNFzrEtd_p17-

![](img/ca0731a6e5357153f1812b304e484111_0.png)

Alrighty。So happyapp Tuesday we are keeping warm here in the classroom released so we're gonna to talk about exceptions and pointers and project zero a little bit of a blitz today unfortunately I won't be able to make it Thursday for lecture I've got to do a follow up with the surgeon and that was the only time he had available for like four weeks and he's like well you got to see me soon so I won't be able to make it Thursday I might be able to post a video or something for you guys if you want some additional stuff I can do that I just won't be able to be here live so maybe I'll post a recording in Canva for you for Thursday because I don't know if we'll get through everything today that we want to。

Although we should able to get decently far so exceptions are going to be the way that we communicate with code that calls our code code that uses our code we don't want our classes to just print out errors that's not helpful people are just going to ignore them。

 One of the ideas with our object noise of programming is we've encapsulated all the details of our class in one nice neat little package and we're protecting the integrity of our class。

 if you try and do something that's not allowed we're going to tell you and the way to communicate that is with exceptions So we'll have to handle handle those and we'll start talking about pointers we're going to use pointers for our project。

 We can do lots of things with pointers here。It starts to get pretty interesting。

 Once we start using pointers， This is most everybody's least favorite topic in C plus plus。

 which is unfortunate。 It's important that we do it right。

 and this will help us avoid bad things happening So I'll show you you I was going to try and crash my computer。

 It shouldn't actually crash with the memory leak。 but it'll just start eating up all the memory and things will slow down and hopefully don't break anything。

 It should be fun。 So we'll do that。 And then next week'll get into arrays in vectors。

 You should have done these already from Cis 150， we'll spend a little bit more time。

 We'll get into two dimensional arrays in vectors because those are much more interesting。

 Sp some time with that。 as one of our projects will use 2D vectors or arrays。 if you like arrays。

 I just like vectors because they're easier。😊，S that's gonna be Em the whole time。

'm sorry I ran out of insulin because I'm stupid and didn't check this morning trying not to freeze this morning before I got here So' we got planned for today and then we got lab tonight we' do classes and exceptions and then probably the lab on the 28th we'll work on pointers specifically because we got into a little bit with our classes we'll bring in the exceptions tonight for our lab and we'll save pointers for the lab on the 28th as we go from there okay。



![](img/ca0731a6e5357153f1812b304e484111_2.png)

All right， awesome， so let me fire out Visual Studio here and we'll do a new project。



![](img/ca0731a6e5357153f1812b304e484111_4.png)

Don't need these ones。

![](img/ca0731a6e5357153f1812b304e484111_6.png)

Probably don't need my email either， right？All rightSo we do a new project。Again。

 I'm going to put it in my repository folder here， so here's week three， this will be exceptions。

and pointers。I can't spell， that's okay， you don't mind if it's spelled wrong， right？2。

I it's super large here， right， how's that look？And then using namespace standard as we're lazy。Okay。

 a little sea out。 Now we spent some time last week writing classes and actually kind of want to start there with the exceptions because I think that'll make like a little easier here so we can go and open that one go close this one down for a minute。

We'll come back to this one， so we'll look at our classes we wrote here， so we had our chair class。

 right？He said， okay。Well， what happens if you try and give me about height。A little gonna to do。

 Well。 now， this is our exceptions。 right。 So if you try and give me an invalid height。

 the options we had where I could return like a true or false。 Yes， this worked or no。

 it didn't work。But it doesn't make them do anything if they tell me， hey。

 your height's negative 10 and they return false。Okay， sure， they could just ignore it， right。

 So being more forceful is using an exception， making them handle it or crash。

 we've we ran into exceptions before Do we have our main over here right。

 didn't ask for any input Did it shoot where if you are trying to get some input and you give it。

 somebody doesn't expect it crashes we deal with those。 So what we want to do then is。

Throw an exception here。 So our else case， if this is not valid here， we can throw an exception。

 So we're going to say we want to throw。 This is an invalid argument or something。

 What is it exception。Developed argument。So we're going to throw an invalid argument exception。

 and you can even give it a message， I think if we do it right， I need new。

 I should have looked it up here， throw new。Invalent argument。



![](img/ca0731a6e5357153f1812b304e484111_8.png)

No， oh goodness。 All right， let'll go to the Zy books。 because that's fine。 I can't remember。



![](img/ca0731a6e5357153f1812b304e484111_10.png)

We'll go look up。Our exceptions。 What's the syntax here， throwing exceptions。What's the key word？



![](img/ca0731a6e5357153f1812b304e484111_12.png)

Just throw。 isn't what I did throw。In valid argument。Pike campaign negative。O。

Maybe I didn't have the message before， or I was just confused because those red lines are annoying。

 So we're just going to throw that exception。 So this means when I try and make my chair。

 it's just going to crash on me here。 So classes should throw exceptions。If you throw an exception。

 it's not your job to handle it。RightIt's the code that called your code。

 So who over called the set height and centimeters function needs to handle this exception with the try and catch block we're going to look at。

 So back over here， we try and make a share with like negative 50。 And we give this a run。

 It's going to crash on me here。

![](img/ca0731a6e5357153f1812b304e484111_14.png)

Ive run the wrong one。

![](img/ca0731a6e5357153f1812b304e484111_16.png)

It's my exception。Did it not run？I didn't call set height， did I。No。I， I just took it here。

 I didn't actually call the set height function。 So this one probably。

 we want to call set height then well call set height。To the height and centimeters。

Now we get our error checking， right， I't have to do that twice。Now we should crash。Hey。

 look at that。 We get an unhandled exception invalidvald argument at memory location。

 This is not super helpful here。 but we can see， hey， it comes in this call stack。 Hey。

 you weren't line 10 of main here， you went to your constructor here。

 And then this constructor called your set chair height here。 This is where you're crashing here。

 And the height you're trying to give it is negative 50。 That's where it's crashing。

 So we can see as we're running it here， it's crashing on us and we get this in debug mode。

 If we just go and run or executable。 We'd see it fail as well。

 We'd actually get that error message like in the output instead of it just pausing our program now。

😊，It's a little bit ugly to have our else checked down here and have the if over here。 Again。

 we're going going to try and be efficient here。 So what I really want is the。

 if it's less than or equal to 0 here。Or I guess maybe just less than we'll make it negative here。

 we'll throw our exception。And then what I can do is。Just have my next code。

I don't even need an else block is if you get to throw in an exception， your code stops。

 It doesn't run any further。 So now we've saved three lines of code。 We saved an else。

 we saved some curly braces， and we feel good about ourselves。😊。

Some of you might be tempted to even get rid of these curly races。 Please don't do that。

 right technicalically， it's fine。 It's just terrible。

 terrible practice to not have those curly races there。 Some people like it。

 And if you get out of the workplace and they say， don't put your curly races around single lines to smile a nod。

 But just know it's terrible years ago， when I was younger， this caused an issue in safari。

 and it broke the SS L encryption for websites because one of their devs didn't do curly races。

So I think they're just good。 I like curly braces。And if you don't cur the braces。

 justll go write Python， you don't have to use them at all。Otherwise words let's say， okay。

 if it's bad。Crash forhand it here。 And over here， we'll go and do something。 So if our code。

That's calling this code knows it could crash。 then we need to try and handle it here。

 So this sort of input's a little bit silly here。 so maybe we'll go and ask them for some more information here。

 so maybe we'll have。不鞋。Into the height。Eric's chair。And an then line。

 and then we'll have an int for height。We should probably say in centimeters， right？That's lowercase。

 isn't it height？And then we can see in the height。And we'll try and set the height。

'll take Eric's chair set height in centimeters， given the height。 And if I know this could crash。

I want to make sure that it doesn't crash my program because nothing annoys your users more than crashing。

 I don't know how many times apps on my phone crash and I just get pissed off with the developers like you should do better right。

 just don't crash It irritates people。 So to avoid that， let use the try block。 you say， hey。

 I want to try something that might crash here。 that might have an exception So something exceptional might happen here。

 So you Im going to try it。 And then you can have any other code you want in that tri block here。

 And then what we do is we have a catch block。 you say， hey， I want to catch something。

 So I want to catch an invalid argument here。We'll just call it the exception here or EX or something here。

Sure， I can just see out the exception if it happens here。

 It's not the most interesting exception to。 Now， what is it。Exception。So way to get the message out。

 what is it here， exception dot。

![](img/ca0731a6e5357153f1812b304e484111_18.png)

Why is it not showing me here？ That's all right。 Maybe we've got it in here。 Here's our try catch。

Handling exceptions， Does it print it out here， I don't remember。Really don't remember， try。

 catch okay。Yeah， it doesn't even do anything with it。 That's obox。Should have had a better。Yeah。

 there's an invalid argument。Yeah， okay， they never do anything with it。

 I thought there's a way to output。

![](img/ca0731a6e5357153f1812b304e484111_20.png)

します。好はれ。

![](img/ca0731a6e5357153f1812b304e484111_22.png)

そ。Let's just Google it see if we have any luck here。What does this one have？Drive class。

The throw exceptions of very layer messages。 That's what we wanted is handling。

Think this one's any good？That's the error message， you don't want that one。That's gross。

2 string stream of that。 Oh man。

![](img/ca0731a6e5357153f1812b304e484111_24.png)

None of these any good， there might not be a good way to do it then。That's just the catch。 Oh。

 E out what。 Okay， I thought there was an E。

![](img/ca0731a6e5357153f1812b304e484111_26.png)

你点问。腿拿太不大我。Why was I not showing you if it was showing guys I'm just dumb， I'm sorry。

 it's been a long day already。E do what or exception do what， whatever want to call this here， right。

 will give us that exception message here， which is nice。 And really， we can say， hey。

 this is a reference as well。 if you want to be fancy and you can either say it's a constant reference。

 we're not going to change it。It's not going to hurt anything one way or the other。

 but we're going to try it。 And if it's bad， go and do something。 right， Hey。

 you entered a bad height here。No。If we want the user to actually enter the height。

Just trying and catching means the code's going to keep on going after this。 So the catch box says。

 don't crash， do this instead。 and then keep going。

 So what we really need to do is some sort of loop in here to keep this going。 Now。

 some people like these loops， and they say， while true。Here。

 I'm not particularly fond of these and then in here they'll say break like hey， it worked。

 break out of the loop。I don't particularly like that。But it works。

 otherwise you have to have some sort of variable like successfully set the height and it starts off as false and while you've not successfully set the height。

 and that does seem a little silly to go through a lot of extra work here。So。Now， is a， it's okay。

 but it just keep on going saying， oh， it was no good and to the height， Oh， no good， keep on going。

 no good， keep on going until we eventually get to the break as if an exception happens。

The code stops running， jumps to the catch。So okay， something bad happened。

 let's go catch it and handle it from here。So we can give this a run and hopefully now we can see。

 hey， if I say negative 50 for a height can't be negative。

 that was the error message we gave it here in chair。



![](img/ca0731a6e5357153f1812b304e484111_28.png)

![](img/ca0731a6e5357153f1812b304e484111_29.png)

That's the what you're spinningitting back out here is that message when we throw it here。

 so if I give it something valid， it my output here， like 50 positive。

 it finishes we're able to get out of this because we broke our while loop here and we kept on going。

So this forces the person who's using your code to make sure that they're dealing with good values here。

Particularly important when you talk with users or have users input something because they give you the dumbest stuff sometimes right。

 They're like， oh， give me the height incentive of use and they give you a negative number or they give you like 10。

 You know， they type in 10。

![](img/ca0731a6e5357153f1812b304e484111_31.png)

![](img/ca0731a6e5357153f1812b304e484111_32.png)

We didn't even work here at that point， right， Like that was bad。

 We didn't even catch that because we only catch the invalid argument exception we didn't catch the invalid conversions。

 we had some other ones in here。

![](img/ca0731a6e5357153f1812b304e484111_34.png)

Over there's other error messages here， right？Lots of other ones， common exceptions we can run into。

 you can make custom exceptions。I never found it super exciting， I like invalid arguments。



![](img/ca0731a6e5357153f1812b304e484111_36.png)

Pretty helpful， to see our most of them forest us here。But we're going to try and catch。

The class code。Has the throw。If you do something bad， I can't set this attribute to this value。

 It's invalid based on what's true for my class here。 Whatever you've defined for our code。

 this is invalid。 I'm going to throw an exception。 Make whoever tried to make it that value。

 do something about it。Returning a true or false could work sometimes here。

 but it's not as forceful using exception forces them to handle it or crash the program。

 So lets them do that。 And then we can set up if we're using user input。

 we just have these loops right as long as it's not good， as long as it's not good。

 let's just keep on going these sorts of things here So we should be able to keep going and keep going and keep going。



![](img/ca0731a6e5357153f1812b304e484111_38.png)

So other fun things， did you go through this chapter at all in 150？

I think one person said they went through every chapter， and then most people are like， no。

 we skipped around a bunch， it' usually we skipped around a bunch here。

So we're catching if that one's fine， throwing exceptions。We did our throw。嗯。Yeah。

 catch runtime error， sure。So this one's looking for if values are bad。This is not super helpful。

To have all that in your tribe lock and then catch it down here。Because it's in the same code。

 I think this sort of putting your。Try and catches in the code itself here。

 It doesn't really add any value right you can just check this inside your code where we really get the value from exceptions is when classes call other classes。

 or code calls other classes。 when we build it into libraries and things are bad。

Then we get a deal with it right when you try and get an invalid index out of a vector。We get errors。

 it crashes on us， that's actually helpful because you know you couldn't go get that memory location right versus an array。

 all sorts of things。The other thing we can do because there are more kinds of exceptions is you can have more than one catch block。

 so the first one we caught was our invalid argument。

 then we could also catch these runtime errors here so you can have more than one catch you can be from least most specific to least specific because you can have this hierarchy of exceptions as for ours we'll to do our runtime error。



![](img/ca0731a6e5357153f1812b304e484111_40.png)

And then we'll see os。what， again。And hopefully now this works with our。



![](img/ca0731a6e5357153f1812b304e484111_42.png)

I think this will catch the 10。

![](img/ca0731a6e5357153f1812b304e484111_44.png)

No， what kind of error is that one where it's not catching it here？Goodness， See the height。

So just getting a zero， and don't remember what this one's doing here。

 let's put it in the debug mode。I'll try and get a height here。Often in valid height。Can0。So height。

 oh， just never get set。 Okay， we don't even get that exception trying to， to get it here。

 So if we're trying to convert， I think it would， it would crash on us here。

 We just get nothing Ca see ands fun like that。So that's not very useful right where we get our zero。

But sure， we did。

![](img/ca0731a6e5357153f1812b304e484111_46.png)

Al right， so we got runtime errors。 That one's fine。For examples of that。

 when we're dealing with file input output， did you do files in 150 work with like a basic text file。

 Okay we'll spend some more time doing files， where do we get to files when we do our streams， right？

Send it in here。Sa。We not do streams maybe we don't okay， I guess if you do 150 that's good。

 but you get other sort of errors when we're dealing with files we might want the tribe blocks for。

So you can catch hey， there's some sort of failure in my IO operations。

 that's a nice common place for our try blocks as well。嗯。And then user defined exceptions。

 if you want to make your own， again， you can， you can make your own types of exceptions。

It uses inheritance， which hopefully talked about briefly in 150。 we'll get into deeper as we go。

 That's going to be coming up here。 We don't get to that until。Week 5， will do inheritance week 5。

The order here is a little funky， I'm sorry， but you can make one that is an exception。

 which is a type of exception if you want。Again， if you want custom exceptions， go for it。

 most of the time we're probably fine without them here。

 so that's not super interesting so all right。Our number format， there we go。

 our number format exception tries to make it crash here。 That's we wanted to do right。

 where you have to try and catch it。All right。That was not very fun， you guys are bored， I'm sorry。



![](img/ca0731a6e5357153f1812b304e484111_48.png)

But they're very useful and we'll practice this in lab tonight。

 we'll make our class raise exceptions or throw exceptions when that stuff happens。

 and get a little of practice in that way we can go and deal with it somewhere else。All。

 the next thing we want to do is have lots of fun with pointers here。

 there's a lot to do with pointers。 Did you do these at all in 150。



![](img/ca0731a6e5357153f1812b304e484111_50.png)

One， yes， we really got to figure that out here so that everybody does the same stuff。

Makes it much harder than 200， but that's okay。😊。

![](img/ca0731a6e5357153f1812b304e484111_52.png)

The whole idea， let me go back to that other project now。 So me close this one down。

And I'll put up wait3。For pointers， I'm go commit this before I forget 200 in。There was exceptions。

Again， it gets cool because you can see hey， these lines of code changed， This one was removed。

 This one was at at the line level so you can see how your file evolves and Gi， which is fantastic。😊。

All right， so we'll go back here， we've got our project， so when we deal with pointers。

The whole idea of a pointer is the value that it stores is a memory location。

 It points to something else。It seems a little silly right when we like declare clear integers and they say I have an in for number it's 42。

Number。Is my name for where this 42 is being stored in memory。Right。When I use number。

 when C++ is running， it's going to go， hey， if I want to see out my number here。

It's going to go look up。And the line， there you go。

It's going to go look up what's stored at the memory location。So wherever this is。

 it's going to go store it。 So I've got my variable for number， then I'm storing information。

It seems like pointers don't do a whole lot more than that。

 but we can do some silly things with them。 So I can make a integer。

 and we use a star for the pointer。Call number。That wasn't warning me by here。Thank you。

 and the light bulb was helpful。If your pointers don't have a value to start with。

 I don't have a number to point at to start。 Oh， I should call this another number。 Sorry， another。

Number。The good habit， good practice to do is to start them at null pointer。

 So null pointer is just a special。Special value， meaning it's empty。If it's pointed at null。

 it's not looking at anything。 That's our special value we use everywhere。 So we can check to see。

 does my pointer have a value， is it null or not。So we can look for those sorts of things。

Then what we going to make pointers do is we get to point them at memory addresses。

 so the value of a pointer is the memory address that it's looking at。

Not the actual value start of memory。The silly thing is that value has to be stored in memory somewhere too。

It's this whole little cycle there， but don't worry too much about that。

So I've got my another number here。Then I want to give it the value of something。 I say， okay， hey。

 you need to have the value here。 So I want to use the value of number。

 And what I really want is it's memory at us。 So right now it's yelling at me saying。

You can't assign an int to a type of int star。You can't take this intoteger value and assign it to a pointer。

It points to an integer， but it doesn't store an integer。

 The value that it stores is a memory address。 So we have another special operator。

 We have the Ampersand。Sign。These mean the address of something。

 So the ampersand is the address of this variable。 Where does this variable live in memory now。

 So I can take， hey， store the value of this memory address for number。

And then when I go look up another number， I'll say， what value are you storing。

 what value are you pointed at， I can go get out the 42 out of memory here。

Very roundabout way of going about it here。 But that's okay。

 So we've got number then to get the particular value out of C out。Another number。

 if I just see out it here， I'm going to get the memory address because that's the value it stores。

 right So when I run this， I'm going to get hot garbage here。



![](img/ca0731a6e5357153f1812b304e484111_54.png)

0，0，0，0，0，2，9，9， whatever。 This is the memory address of where 42 is being stored in memory。

So we don't just out those values here because we get the memory address。



![](img/ca0731a6e5357153f1812b304e484111_56.png)

， this's just。Outputs。Great。A rest being stored。So if you want the value that it's pointed at。

 we have to go and de referenceence it。 which is another fun technical term here。 So we'll say， hey。

 I want another number， and I want the。Dereferenced value of that。 again， we use that star notation。

 we say， hey， take the thing that it's actually pointed at。 because I know this thing is a pointer。

 So the star has a lot of different purposes here。 So it indicates it's a pointing at an integer。

 And then in this case， it's saying actually go' look at the thing that you're pointed at。

 Give me the value that you're pointed at here。This will give you the。

The value pointer is point of at。So now you should be able to get the integer value back out here from that。

 which is nice。The other thing we get to do with pointers here then。

 so I can say I want the another number。Another number。

I want to take the dereferenced value of another number and I want to add one to it here。

So take the value that it's pointed at and manipulate the value it's pointed at here。

So now when I print out the number。

![](img/ca0731a6e5357153f1812b304e484111_58.png)

I should get plus one。哦。

![](img/ca0731a6e5357153f1812b304e484111_60.png)

I forgot my order of operations here， yeah here we go。Possibly incorrect order of operations。

 thanks visualual Studio。This one has a lower priority than the plus plus。

 So what I've actually done is that take the memory address and add something to it。

 then go see what integers there。And because there's not an actual inger there。

 I get garbage right out of memory。 So one more set of parentheses here will' force a get that value being stored here and then add one to it。

Now we get 43， which is fun。And then the other thing， because we're pointed at number。

 if I see out number again， numbers are going to have changed。



![](img/ca0731a6e5357153f1812b304e484111_62.png)

Because I change the value being stored at numbers location。

 number has that value and memory somewhere。 And I said， go change that value。

 So you can point at another value。 So now the pointer references the same value as number And I can go change number。

 I can say， hey， number equals。

![](img/ca0731a6e5357153f1812b304e484111_64.png)

77 and we go see out these ones here， the dereence value and the number value they're going to match。

Because we've changed what's stored in memory。That assignment operator says， hey。

 go change the value being stored wherever you're being stored in memory。And every time we run this。

 we're gonna to get a different address here。 right now it's F 8 D4， and I run it again。

 and I get now it's F A 3，4， and I run it again， and I get F B 84， whatever happens to be right。

 C+ plus says， hey， operating system， give me place to store an integer。 I need。 is it 8 B，8 B。



![](img/ca0731a6e5357153f1812b304e484111_66.png)

Co nights。Wow， it's not the kind of thing I remember， that's okay。

 some number of bytes of memory here， right？And your operating system says， sure。

 here you go have it， right， It deals with the memory management。 See does to says。

 to ask for it here。

![](img/ca0731a6e5357153f1812b304e484111_68.png)

So we can use pointers to reference the address of where something stored in memory。

ItDoesn't seem very useful， I know I get it， it's okay。So the star is the Yeah。

 the star says you're a pointer here and the star here says D reference， so point。

 give me the thing you're pointed at。有。So we can use those here。嗯。

The next thing we get to do is we get to finally do some interesting stuff on our computer and use a different portion of memory。

 So at this point， when everything runs， everything's being run in the stack。

 So our operating system keeps things for quick reference in the stack here right we looked at that call stack when the program crash is this one and this one and this one。

 there's only so much room in the stack。

![](img/ca0731a6e5357153f1812b304e484111_70.png)

So what we want to do eventually is get to the other location of the operating system。

 that's the heap of memory。 That's everything else here。

 I don't know how it decides you can ask the Windows folks or go ask your operating systems teacher later how the operating system decides what's stack and what's heap。

 but it does that for us。 So by using our pointer here。

 we can start getting at storing things in the heap。😊。



![](img/ca0731a6e5357153f1812b304e484111_72.png)

![](img/ca0731a6e5357153f1812b304e484111_73.png)

Which is nice because we're going to have more space for things when we do more interesting manipulations here as we go。

Let's see， so this is our's our arrays， those one are boring here。So this is dynamically allocated。

When we go and do this。 So what we get to do is use this new operator。

 and it'll dynamically allocate the memory at runtime based on， hey。

 operating system go allocate some space for me here so we can use that new keyword。



![](img/ca0731a6e5357153f1812b304e484111_75.png)

And then what we can do before when you used arrays， you had to tell it what size it was。

 maybe we said， hey， I have got an interray of numbers， we said， hey， this was like five numbers。

 right？Nope， on my backwards， I hate C++。I've got five integers here， right。

 but what we couldn't do is get some sort of input here right， We couldn't say I want you out。

Through the number of。Numbers I don't know， some nonsense here， right？Ohpe。

 that' should be full quotes。And then we can have like it per。Number equals something and C number。

 oh， geez， I already have number。Values， number of values， number of values。

 and then seeing in the number of values。valuesues so what you couldn't do is say， hey。

 I want an array of size number of values and it's like， oh。

 it can't be used because it's not a constant when the program's compiled。

 it doesn't know how much memory it means。It's unhappy。 See post gets cranky， So we can't do that。

 right， So this one is no good here。If we use dynamic memory。And use pointers。

 we can have it allocate at runtime where it doesn't know ahead of time， hey。

 is the user is going to type in5 or the user is going to type in 7000。

 it doesn't know how much space it's going to need， so we can say hey。

 I have an integer pointer called my values equals a new's with this new keywords what we're using here。

 this means we're going to allocate new memory an integer array of size number of values。

This creates a dynamic array。Of integers。Now we still use it the same way if so values at index0。

 we can assign something here， values at index1， we can assign something else。

 assuming we have a valid index here， right like if they tell me zero items。

 this is going to go badly。But this is probably fine for now right。

 we'll see how well this works for us。To 30， that's probably fine for now right。

 we'll assign a couple。

![](img/ca0731a6e5357153f1812b304e484111_77.png)

So when it goes and runs。In terms number values center， five values。

 we didn't actually have anything there， sorry that。



![](img/ca0731a6e5357153f1812b304e484111_79.png)

Borring。I was warning us and we might do a bad thing。

 we might overload because we don't know what size it is here。

 you should probably loop off the number of values here right this is probably a little bad here maybe we'll say for。

Inger index is equal to zero。Index is less than number of values。Of values。Index plus plus。

 and we'll take our。Values at the index and assign at the value of something here。

 right I don't know what we're want to give if we ask them。Enter value。Value number。 And then。

The index and an endline。And then maybe we have an int for the value。

And we see in the value and then we assign the value， sure。Let me go do that。

Now to get all the values back out， we've got a little bit of problem here， but we can do that。

 so we're going to say for。And index is 0。Conduct is less than I have number of values。

Not this is my values， right？嗯。Well， values is that dynamic array。

 but I don't have a good way to get the length of it here， so I still need those number of values。

 right， oh goodness and just the number of values。Next plus plus。And we're just going to see out the。

Values at the index and that line， so we'll get some values in and we'll spin them back out here and see how it goes for and now let's actually see if we can make it go badly for fun。



![](img/ca0731a6e5357153f1812b304e484111_81.png)

So five numbers， I don't know 10， 20， 30， 40 and 50。10， 2030， 40 50 garbage。



![](img/ca0731a6e5357153f1812b304e484111_83.png)

We said， hey。Give me a value at an invalident index and it didn't crash。

As we went up to the number of values。 remember， there's nothing at that index。

 the length of our array shouldn't have anything there， we did a bad thing。

Right and it even warns us as reading invalid value。

 how nice is that Viual Studio has gotten really smart here。

 So now when we fix our less than or equal design sign we shouldn't get hot garbage again， 10， 20。

 30， 40 and 50， we get our values back out Life is happier We did it well and it's not warning us now we did a bad thing。



![](img/ca0731a6e5357153f1812b304e484111_85.png)

![](img/ca0731a6e5357153f1812b304e484111_86.png)

So， but now we can make。An array that's allocated on the heap。Which is cool。

 So now we have more space to do this。 So let me do， let me put we got a number of values here。

 So let me run this in debug mode for a second and show you。 So over here in Visual Studio。

 you get some really cool tools that we don't really spend a lot of time looking at。

 but they're really fun。 So this is showing me how much memory is being used by my program right now。

 So about 788 kB。😊。

![](img/ca0731a6e5357153f1812b304e484111_88.png)

![](img/ca0731a6e5357153f1812b304e484111_89.png)

It's actually a lot of memory being used for not doing a whole lot of stuff。 but that's okay， right。

 this memory is pretty cheap。 So when we go and create this array here。

 it's going to allocate more memory。 We're going to see that jump real quick。

 So if I do a really big number， like a million。😊。

![](img/ca0731a6e5357153f1812b304e484111_91.png)

that might be 10 million， whatever here。 Now we see mygo jumped。 Now I'm using 421 MBs of memory。



![](img/ca0731a6e5357153f1812b304e484111_93.png)

![](img/ca0731a6e5357153f1812b304e484111_94.png)

Because I have whatever is that 10 million did I enter。 I did。 I should have counted theres。



![](img/ca0731a6e5357153f1812b304e484111_96.png)

3，3100 million， right， 100 million。Times 4 bytes per integer that sounds about right right for 421 megabytes now。

 so my program is using that much memory because we just told the operating system， hey。

 I need to place this store 100 million integers， please give me a chunk of memory。

And the operating system says， sure， here's 421 mega memory。Essentially。

 here's your space right we can go through now we're not going to enter 100 million values that's going to be terrible here right。

 one， two， three， four， five， on and on and on。

![](img/ca0731a6e5357153f1812b304e484111_98.png)

That's not very helpful here， but that's okay。

![](img/ca0731a6e5357153f1812b304e484111_100.png)

Excuse me。So we created that array here。Now。Because we're using dynamic memory。

 we have to do something with it。When I'm done with this memory and my program has other things to do。

 I need to free that memory up because we dynamically allocated it。

 we have to dynamically deallocate it and say， he adding system， I'm done with that chunk of memory。

 you can have it back。Right， yeah。So what happens if you don't do it dynamically does a stay in the memory Well remember we can't make something based off of a user input value without this。

 I can't make an array of size n where the user enters the N so we can't do it dynamically at all。

So when we're done， we're going to use this delete the delete keyword。

 we're going to delete my values。And then。Here， I think we had a star， no delete values。

Square braces to say， hey， delete the nope， the array， goodness。 All right。

 I got to go look it up here again。 I thought I could do this off a memory and turns out I can't。

 That's okay。

![](img/ca0731a6e5357153f1812b304e484111_102.png)

![](img/ca0731a6e5357153f1812b304e484111_103.png)

Shouldn't have to memorize stuff， Deleting the array。 delete then square braces because， of course。

 that makes sense。 Why not。Delete values。 This will go free the memory up here。

 So if I have another see out， you know。Enter something。MCN。I don't know value， sure。Number。

 oh let's see a number。坏了。Now when we're running our program。

 we're going to allocate a bunch of space here。

![](img/ca0731a6e5357153f1812b304e484111_105.png)

100 million， we see my memory should jump here。jumpedumped up to 421 megabytes。



![](img/ca0731a6e5357153f1812b304e484111_107.png)

Oh goodness， I don't want to those values here and let's not do these ones here for a second。

And we don't need to actually print them out either。

 Let we comment that out for a second and then comment these out for a second。

I to show this one running。

![](img/ca0731a6e5357153f1812b304e484111_109.png)

100 million。Great， we got a big chunk of memory being used。哦。



![](img/ca0731a6e5357153f1812b304e484111_111.png)

I deleted it first， it was only used for a second and then we deleted it and it's feedback back up now we're back to 420。

Whatever。It was 421。 Yeah， now we're back down to our smaller amount of memory。

 I should have done this one first here。Let's do it up here。And then one more time。

We'll do it twice so you can see it。

![](img/ca0731a6e5357153f1812b304e484111_113.png)

It's very exciting。 I promise。 All， So 100 million。Our memory jumps were're holding on to that。

 right is still being used。Our program is waiting for us to enter this first something here。

 so I enter 10 or whatever happens to be， and then we call delete， and we freed up the memory。

 we gave it back to the operating system， so my process isn't holding on it anymore。

So this is where I was saying you can shoot yourself on the foot with C++ if we do this and don't delete。



![](img/ca0731a6e5357153f1812b304e484111_115.png)

Bad things happen。 right， So if I don't delete this value， this values array here。

 if we just go and make a bunch of these here。 So we'll say， I don't know for inch。

Times is zero times is less than let's do like 100。Times plus plus。

If we do all of this 100 times here。And never let it go。

 We're going to have allocated and asked for 100 times that size of memory here。Let's do just。

 let's do a C here。 So we'll see N number for a second。嗯。I'm doing it the wrong direction， shoot。

And that way。Goodness。Wow， thank you， C++ Vi Studio， all right， so we'll see it jump each time here。

 oops spill errors， no， what do we do wrong here。Delete values， oh， because we didn't declare values。

Okay， so it's not let me delete it because it' not it's not in scope。

 right if you create it inside the set of cur braces， it only exists inside that set of curly braces。

So I'll pause on that for a second， we'll come back to that。So we'll see here。

So 100 million is waiting for me you to enter something。jumping up again。 Now I'm at 421。842， 1。

2 gigabytes。1。6 gig， 2。1 gig is jumping up and up and up， and if I check my task manager here。

I can see， hey。It's eating a lot of memory here。 Where's my memory here。

 my exceptions and pointers here。Right，93% of my systems memory is being used right now。

 so let's keep on going see if we can those are just rookie numbers， right， can we do better，94%。96%。

It's eating more and more and more。 So it's removing memory from some other things here。

At some point， if we keep going， I think it's going to stop。 I don't think it'll crash my computer。

 Yeah， So it， it puked on this right and had to give some of this back at some point。3，3 gig。

 four gig。4。95 gig what we got see if we can crash it， right？

Yeah so it's gotten a little bit smartest as now it's going back down。 It's like， oh。

 you've done a dumb thing。 We're gonna limit you。 It's harder to crash windows nowadays because they've gotten a little bit smarter about that。

 And like maybe we shouldn't let it do this。 So the find folks who write operating systems who are geniuses who care about this sort of technical stuff。

 make sure we don't shoot ourselves in the foot。 This used to crash your computer。And you know。

 obviously it's probably a bad idea here， but now we'll stop it。 So if you don't delete it。

 it doesn't let it go， even if we just go make a new one because C plus sauce is like， oh。

 you asked to the memory， here you go。 And until you give it back， it's not going to let it go。

So you got to be careful。With these， this is what makes a memory leak if you allocate memory and don't delete it。

It's called leaking memory。 You're holding on to something that you don't need。

Seems a little funny like leaking is kind of the wrong term you think of things would get less when you're leaking。

 but you're getting more somehow， I don't know why it's called a leap。

 but Chrome is terrible at this Chrome will just eat your memory all the time here。Yeah。

 so why don't you put the delete inside the scope of Yeah， so if we put it in here。

 then we can make it， delete it， make it， delete it， make it delete it all the time。

 and we'll just stay a flat 420 or so。 right yeah， so if you delete it when you're done with it。

 it's not going to leak。 So this is just showing if you don't delete it。 bad stuff happens。

 And now we don't always do like 100 million integers at a time。

That's kind of an extreme example just to make it stress a little bit here。

So that's allocating an array of values， yeah， so we want to move that delete up above here。

 so if you put it in here。Just make sure we it。Gives the memory。



![](img/ca0731a6e5357153f1812b304e484111_117.png)

To the operating system。So now will we run here。We'll see it should stay pretty flat as we go here。

 right， one， one， one， one。

![](img/ca0731a6e5357153f1812b304e484111_119.png)

Oh， I only did one I don' want to buy like 100 million again。



![](img/ca0731a6e5357153f1812b304e484111_121.png)

There we go， we're using a bunch of memory here。1，1，1，1。Oh， oh。

 shoot I did a billion right off the bat。 billion was probably wrong for that。 But yeah。

 so it's not increasing constantly because we're deleting it， allocating。

 deleting and allocated it as we go。 So gotta be a little bit careful that your users don't give you crazy values。

 but essentially it'll work okay for you here。 So we use the delete operator to delete that。

 The other thing is we have to do that for other pointers as well。 So I can make a single。😊。



![](img/ca0731a6e5357153f1812b304e484111_123.png)

![](img/ca0731a6e5357153f1812b304e484111_124.png)

Allocated pointer using the new keyword if I wanted。

 without using the array notation to allocate that pointer's memory on the heap rather than the stack。

嗯。嘘。Yeah， accessing the index is great。😊，Navigating it， sure， deleting it good， did that one。

Using null pointer that our nothing that's the one that's supposed to be at。

 so as long as it's not a null， we can keep on going。嗯。So that's I， Yeah， that one's fine。Rize， sure。

It's not super new。For no pointer， but at some point old code didn't have that and they just used zero。

But null is from sea， you get some really old crazy stuff here as we go。

The next thing you can do is you can change the size of an array。But not really。

 it's sort of a trick we're going to use。 So because we know what the size is。

 what we do is we go make a new one here。And we go add the value。So。

We're going to make another array， copy the old values into the new values。

 and then delete the old one， reassign the new one。



![](img/ca0731a6e5357153f1812b304e484111_126.png)

Because you can't go， so when you ask for an array， bunch of values。

 the operating system gives you a contiguous block of memory。

 but you have this much space in order so that this array notation works， right。Because it says， hey。

 where is the first value here， times the size of that， whatever you're storing times the index。

 So the value of values really is just a memory address。 It's where is the first one here。

 So if I where to see out values here。And an end， that's a memory address。Right。

And if we're to see out the dereenced value of values， I'd get the first item stored in there。

 So let's go back and put these ones in and let's do this one。 So let's go。

 hopefully we'll just do like five because otherwise that'll be silly here。



![](img/ca0731a6e5357153f1812b304e484111_128.png)

So let's go five values， one， oh， there we go， one， two， three， four， and five。

This is the memory address stored by the values pointer， which is pointing to a dynamic array。

The value stored there is the first value in the array， which is the value1。



![](img/ca0731a6e5357153f1812b304e484111_130.png)

喂。Seems a little silly， that's okay。 we can do that。

 The next thing we can do is I can take my pointer and move around that dynamic array。

Now changing values is probably not what we want to do here。

 so maybe we want to make another pointer in pointer， this is my don't know current value is values。

So say， hey make another pointer， give it the value of values here， it's another pointer。

Then I can go and loop through and go read those values back out so I can take my current value。

And I can add to it， and then I can see out the value pointed at by current value here。等在忙。

This is doing pointer arithmetic。Charithmetic。It's a little awkward here。

 we're going to just add one to the pointer， right， and then we'll get the next value here。



![](img/ca0731a6e5357153f1812b304e484111_132.png)

So I'll enter five numbers， I just have somebody to enter one， two， three， four， and five。

And we get two。We took the pointer right started at here。 and we said add one to it。 Well。

 adding one to a memory address。 when we know it's an address of an integer means go add that many bytes that the size of an integer is to that pointer。

 So I went and added， I think four bytes， right， So we can go and print back out the value of current value right before and after。

 So is。

![](img/ca0731a6e5357153f1812b304e484111_134.png)

We'll do current value。We should add some more here。 So this is。Current value current value。

That sounds awful here， I apologize。That's how it does value of current value， This is my pointer。

And then。Value current value pointer after plus plus right we'll see it go up probably by fourt lights if we did it right。



![](img/ca0731a6e5357153f1812b304e484111_136.png)

So five values， one， two， three，4， oops，  two， three，4， whatever。

 so here's the value and I in an added one yet added four bytes。

So from there then I got the next value pointed here。 I did 2，3，4，5， got out。

 I got an extra input it here because I'm silly but you can add to your pointer here。

To go move where it's pointing。

![](img/ca0731a6e5357153f1812b304e484111_138.png)

So if you want to， you can go and change the pointer itself rather than say。

 hey I want the pointer at a given index。Right。The pointer at an index says take your pointer。

 add the index number times the size of what you're storing here。

 so when I say see out my values apps I don't know three or twom sure we'll do that。Here， it says。

Take the pointer。Add。The index value times， size of。What it's storing。Right， and then give the value。

可有。That is at that memory address。So really， it's the same thing as saying， hey。

 I want to see out values。Plus， can I just say plus 2， I don't know if I can say plus2 or not。



![](img/ca0731a6e5357153f1812b304e484111_140.png)

We'll see if that actually works for us here。You might work。5。One， two， three， four， and five。

There's the memory address。Oh no， what do we get here， Yeah， So values plus2 shoot。

 that didn't give us the wrong one here。 That's the memory at。 We didn't dereence it。

 That's what we didn't do。

![](img/ca0731a6e5357153f1812b304e484111_142.png)

So I want what this dereenced。Reading invalid data。Values plus 2。



![](img/ca0731a6e5357153f1812b304e484111_144.png)

Dereenced。That one might do it。5ive values。1，2，3，4， and5。There we go。

 Now we get out that what we wanted。 So when you take that and add something to it。

 it's adding the size of that value and integer of that in memory to the memory address。

 And we said open then by the way， de referenceence it because you're a pointer。

 give me the thing you're pointed at。 So values index of  two is the same as de referenceenced values plus 2。



![](img/ca0731a6e5357153f1812b304e484111_146.png)

This is how our arrays actually work in memory that's why you need a contiguous block of memory so that index notation works and say。

 hey you want the 720 second thing， okay take4 bytes times 722， add the values boom。

 there's where you need to go look so you get instant access to all your values and memory there to make things really fast。

😊，And one of the things we're going to start looking at is how do we make things fast？

This fast is important， right？Or at least not being slow is important。

 maybe not quite as important as being fast， but not being slow is definitely good。是。

So we can do crazy things with pointers here， okay？



![](img/ca0731a6e5357153f1812b304e484111_148.png)

Oh， yeahre copying， right， So you copy。Make a new array。

 copy each value from the old array into the new one， I don't think we need to do this one。

 is that okay， because you got the example here。Upending one rate to another。

 just you have to resize them， right， and then use add all the values in here。

 that one's pretty registered for as well。In efficient way， so。

We don't want to have to resize our array every time we add something to it。

Because that means we have to do n copies。 right， If I have 7 things。

You don't want to have to copy 7 things to add the8 thing and then copy 8 things to add the ninth thing and then copy 9 things to add the 10th thing。

 Thiss can be very inefficient， right。So what we typically do is we just double in capacity。

 so'll say， okay， I might have some variable number of values here in my dynamic array。

 but I don't want to have to resize every time and pretend like we don't know about vectors。

For some reason， vectors are much better， but that's okay if we want to do this with the dynamic memory。

So we would。Alloccate， double the space that we need here and have extra spaces where we just need to track。

 hey， where is。The next open space right so this sleep hour size right knows。Where is my current？

Next phase here。As we're increasing this， so just make sure we can have room for things as we go。

To delete something in an array that has extra space， you just have to shift everything back one。

Right， you don't want to leave a gap in the middle because then the index notation is gonna be really funky。

 Like， hey， I have something0 index 1 index， but pretend remember that index 2 doesn't have anything。

 go to index screen。 Like that's not going work。 right， So to delete index 2。

 you just take everything from beyond then and shift by one。

I's still going to take a bunch of operations， right。

 you just go through and copy everything back one。As got their example。

 the next thing we do with pointers because that was fun and all。

 but the next thing we do with pointers is create instances of our classes as pointers。😊。

Because we want to be getting things stored on the heap right we don't have as much room on the stack here。

 We want to start doing things on the heap， So we're going to start using the new operator when dealing with our classes here so we can go make a silly class in here if we' add a little header file。



![](img/ca0731a6e5357153f1812b304e484111_150.png)

Make a little header file， header H， whatever， Sure， this will be class。 We did shapes。

 Do we do shapes already， we did chairs， Do we do shapes， then we didn't do any shapes。

 So we'll do how about rectangle。Class rectangle of our private section。

 we'll have our public section。All right， so a rectangle then should have an int for maybe yeah。

 probably an int is fine for length and an int for width here。And then it should have a constructor。

Al， so we're going have a rectangle constructor that takes an in for length and an in for width here。

And we'll go do something with that in a second， and then we'll probably have a set length and set width set length。

In length。And a set whip。Takes with。And to get my。Turns。Thiss link。And a， oops。

 Im forget all these are void set length。Vvoid set width and then end Ki length and end Ki width there we go。

 now those red lines will go away Kit width。Return this whip。All right， so to set the length。

 we want to make sure it's valid here。 So again， so we can say， hey， if the length is。Less than zero。

We're going to throw an invalid argument。I an argument。嗯。

You have to be less than zero or something like that on a length， it can be less than zero。Sure。

I've got to use namespace， right？Standard。嗯看应该回。Arguments。I doing something' wrong again， oh。

 and we can include our standard de。That happened automatically for me last time。

 I don't remember doing that。 clicking that button。 I don't know。 That's fine。

 Otherwise we set my this length。To the link。And the same with width， we'll just copy paste this。

 but change ship to width here。Withth， width， width and width。 so you can set the bits。

 then a constructor should probably use those right So we want to call set length and set width。

T the length and call set width。To the width here。Great， so now we have a class。

 we got rectangle now we can go and include that， so we're going to include。I want header H in it？

Header each file， sure。And then we going to do that， maybe up at the top， we can do it。

So before to make instances here， we had rectangle。 we said rectangle， I don't know， small rectangle。

Was two by three。Sure， so this will allocate it on the stack if we want to allocate this on the heap here we're going to use a pointer。

 so I'm going say hey I want a rectangle pointer called big rectangle。

And it's going to equal a new rectangle。 And we have to call this constructor。

 So notice there's like three things here in the In。 One constructor is length and width。

 Another constructor is a reference to a rectangle。

 and another one is a rectangle reference reference。 That one's really awkward here。

 We'll get to those later。 So length and width here。 So okay， this one maybe is 5 by 10。

So now I've allocated that on the heap and I have a pointer to wherever that is in memory here。

 then if I want to use my big rectangle I can use all these things。

 but notice I tried to do dot and it changed it on me here。

 the little arrow notation with small rectangle， I can say dot gi length here and I can do something with it because this is not a pointer so the dot notation works。

With pointers， you have to use arrow notation。I don't know why I didn't write C++。

 I apologize here so we can like see out length of small rectangle goal。Is this thing here。

And then that's a little long for this zoomed in screen， I'm sorry。

 so we'll bump that down one and they'll do the same thing for the big rectangle length of big rectangle。

 but now when I say big rectangle do gi length， it changes it to the arrow notation。

So when you're using pointers， you have to use arrows。Require。E rotation， yeah。

re in class you said this yeah exactly， so this is technically a pointer right if you hover over it says。

 hey it's a rectangle pointer。I don't know if you notice that in the little intelligence here so this is a rectangle pointer here。

 so we're using the same notation here to go get those values with the this pointer So if we're using pointers we have to use this arrow notation we'll get used to it thankfully Vis Studio lets you do dot and then it just translates it for you because it's like hey。

 yeah I know what you mean I got you。For that， then I think that's about it for our pointers here。

 and let's go make sure that works， right？We should get length。OhI put the arrows in in the quotes。

 that's fun。 That just looks dumb， okay。So we get our length back up so that worked OK for us here so we can make objects using pointers using that new keyword to allocate it on the heap here。



![](img/ca0731a6e5357153f1812b304e484111_152.png)

And then we got our instructor， which is great。Let's see what else do we want here。

 you have the arrow notation， the other thing you can， if you really like the dot notation。

 you can dereence your pointer。

![](img/ca0731a6e5357153f1812b304e484111_154.png)

So if you want， we can do it again here。嗯。You can dereference。Reference。Pointer。

If you really like do notation。So I can say， hey， big rectangle， dereference that。

Now the pointer doesn't work at all， and I have to say dot give length。

Because that makes a lot of sense。But hey， the thing that you're pointed at。

Give me the finger point of that， now I can use dot notation on the object。If you're a pointer。

 it's like， oh， hey， this essentially dereferences it for you with the arrow notation。

 the thing that you're pointed at call gi length， right so that's what the arrow is。

 it's the thing that you're pointed at。Go do that thing， that's all with that one here。

So you can use that notation if you think it's fun。



![](img/ca0731a6e5357153f1812b304e484111_156.png)

Let's see if we got that one cool deleting it then right we want to go delete that pointer when we're done here so eventually we can go delete our big rectangle right delete big rectangle。



![](img/ca0731a6e5357153f1812b304e484111_158.png)

It goes and frees up the memory。 We dynamically allocated it。 We need to free it up， right。Done。

It's dynamically。Elocated objects。Free the memory。When your program shuts down。

 it's going to free it up anyway， but it's a really bad habit to rely on the program closing because as we get more and more complex of our programs。

 they stay open longer and they do more things right So anytime we're done with an object。

 I'm going to make sure we go free it up right So go delete it here And then if we see out big rectangle here we should get something fun right this is before delete and after delete。



![](img/ca0731a6e5357153f1812b304e484111_160.png)

When you see at a pointer， you just get a memory address。His memory address。Well。

 that's a different memory I just now that we deleted， right？Sure。



![](img/ca0731a6e5357153f1812b304e484111_162.png)

If you want to be very nice about it here， it's warning， I' hey。Using uninitialized memory。

 it doesn't actually point to anything。 you went and deleted it here。

 we could then go take big rectangle and assign it roll pointer here。That's maybe a little bit nicer。

 and it should just be actual zero here。

![](img/ca0731a6e5357153f1812b304e484111_164.png)

Y， now we get an actual zero right delete just trashes it。

 I don't know why it starts with this one instead of0， but sure。

 right So it's a good habit to put them at null pointer because that's something we check for is。

 hey， if this pointer equals null pointer。

![](img/ca0731a6e5357153f1812b304e484111_166.png)

It's no good， you've deleted it， it's garbage， now we don't use it anymore， don't touch it。

It's a good habit。Set pointers。No。我知道了。Just a good thing to do and's like it's going to warn you here you did weird things。

 that's all。

![](img/ca0731a6e5357153f1812b304e484111_168.png)

All right， so we can delete them， here as we go。The next fun thing is arrays of objects。

So what if I want a bunch of。My rectangles， right， Well， we can do that。 We can say， hey。

 I want to create a array of those objects。喂。So here's an a pointer then equals a new array of that object。

Which is fun。 So we can go through and make lots of rectangles。 right。

 So this will be a rectangle pointer。😊。

![](img/ca0731a6e5357153f1812b304e484111_170.png)

Rectangle pointer， rectangles。Equals new rectangle， and I maybe we'll put five in here。Oh。

 when I was yell at this。 says no default constructor exists for class rectangle。

If you don't have a no argument constructor or a default constructor。

 it can't go make those objects in memory。As it doesn't know how to create them without default values。

 So one of the things we need to do then if you want to do that is you have to have a default constructor。

 Maybe we'll just use the optional parameters。 If you've done that with optional parameters， say。

 hey， if you don't give me a value， I'll be 0， these overloads。Okay。

 so maybe someone's seen it before。 That's good。 So it lets it be optional。 right。

 So we'll start at 0。 That's fine。 You can be 0 till you tell me otherwise。

 But now I can run my code， and I'll make five rectangles all with 0，0 length and width。😊，Right。

 then I can go do so rectangles index of0 dot get length。 it will be zero。For some reason。

 we don't use the arrow notation because we've already gotten the value pointed at by this。

 right remember this was like the same thing as saying， I want the de referenced rectangle。

Priectangles。Right。だ。Get Mike。Right，This index notation， wow， is that nice semicolon， is that all。

 Yeah， so remember， index of 0 is the same as this plus nothing plus0 de referenceenced。

 So that's why we don't use the arrows in the array。

Because it's kind of automatically dereencing it here。

 this is sort of off it's super confusing of why everyone hates C++， but that's okay。

 We'll get it eventually， it's not a big deal here。Right， so we could see out。Like。

Of recectangle index zero。Goodness， that side。I can't type today。And we'll do the same one here。

And maybe we'll add an head。And another headline。

![](img/ca0731a6e5357153f1812b304e484111_172.png)

So we made them they should all be zero， right？Because we didn't set anything yet。

 So either notation is going to work for you here， whichever one you want to do with this。

 So you have and made that array right when you're done with it， go delete it。

 Go delete your array of it here。

![](img/ca0731a6e5357153f1812b304e484111_174.png)

![](img/ca0731a6e5357153f1812b304e484111_175.png)

嗯。The next fun thing we can do is our classes can use dynamically allocated data。

 And that's what we're going to do for our project。

 our class will have a class that has a dynamic array of something else。

So we're using dynamic memory。Everywhere， which starts to give be a little crazy here。

 So the pointer holds that dynamically allocated the array address we need to know how much。

We have in there。 and we need to know the size currently help because we want to oversize it right if this is the kind of thing we're going to add and subtract from as we go。

 So in this case， they've got this activity here。Right。

 and that activity then has a pointer to the activities itself。

 So the activity tracker has a bunch of activities that you've tracked。

 So it's got to dynamically allocate。😊，Some number of。Locationations for this。

 this number of activities we're going to track。 Hey， okay。

 I did this exercise for this amount of time。 this exercise for this amount of time。

 I want to go add and subtract from it。 right， So give these great little。

 Did you do U M L at all in 1，50， I know I I barely touched it because I think it's dumb。

 but it's not dumb。 it's really useful here。 So it gives you a little picture of a class。😊。

And it's a very common format here。 So the top line is the name of the class。

 the middle line are its attributes， and the bottom section are all of its functions。Plus。

 means public， minus means private。So we a private attributes， we receive public functions。

 private functions， and it just gives you something you can show somebody to give them a picture of the class without all the details。

It' was super helpful。😊，I don't mean to trash it it's very useful。I didn't use it a lot in industry。

 but it's a very common tool。 Some companies really like having UML documentation。

 Other people think it's kind of silly， like some of us do。 But that's okay。

 So this is just a picture of what that looks like， right。

 It's just describing what that class will be。 and then。Depending on the tools you want。

 big companies like IBM sell really fancy tools that if you give it， UML will generate code for you。

Again， gets and sets are pretty basic。 They're really easy to generate anything hard。

 It doesn't generate well。 I mean， our chat bots can generate some stuff here。

 but you have to be a little careful with it， right， So the idea was， if we design it then UML。

 designers can do it， and then it'll generate code for you。 That's garbage code andre like， hey， ya。

 we've got a good code。But it never really panned out， so it didn't get widely adopted。

But go' learn all about that in your softwareft engineering tools class， that's some fun stuff。

So dynamically allocating the memory then says， hey， I want to allocate a new new array of that size。

 We're going to start with this many here， and we can go double when we need to。

 We can go double when we need to。 So going through and doing this。

 like following this example will help a lot with the next project that's similar thing what we're gonna do with this。

The last piece we have to get to shoot， I don't think we've got is this。

Our constructors here we're not quite there yet。If our classes are using dynamic memory。

 we have to do a couple things。 because we need want to make sure that we can take care of the things that we need to do。

 So rectangle is not a good class for that。 I'll probably end up putting that in the video for next week for Thursday。

 This I'll have the video where we look at how a class should dynamically allocate memory。

 And if we're dynamically allocateocating memory， we need to make sure that we can delete our class。

 So we've written constructors before。 the construct is this。

 you write something called a destructor。 Let says， hey， when you call delete on this object。



![](img/ca0731a6e5357153f1812b304e484111_177.png)

What happens， So if this class goes and allocates memory。

And we never call delete on the thing that this class did。 that memory is leaking。 right。

 We're never going to get rid of it。 So the destruct says when you delete this object。

Go run this code and then that code will go delete the dynamically allocated memory that that class created。

 right。Then we have to figure out how to copy them right so if I want a copy of a class here。

 if I just make a copy with attributes and you have a pointer attribute。

 the value of that pointer is that location in memory。

 So if I make two rectangles arell probably a bad example here。

 but if we made two activity trackers using their example here or activity trackers。



![](img/ca0731a6e5357153f1812b304e484111_179.png)

The value of activities。Is the memory address of where that array starts。

 So if you make a copy of it and you say， okay， think you've got this many capacity， this much size。

 And here's your pointer， you know， of two pointers pointed at the same memory and location。

 that's not actually a copy。 We call that a shallow copy。And so if you change one。

 you've changed to both the essentially remember we changed numbers。 We changed the number pointer。

 another number pointer。 they were both pointing at the same thing。

 So one of the things we can do is we can write code to let you copy objects and allocate new memory to copy them So it makes a new array。

 copies items from that array into the new array to actually make a new instance。

 So you have a new dynamic array。 So we'll look at that on Thursday as well。

 so let me show you the the project here。 So we go add this one in for project 0。

 So we'll get two weeks to work on this one here。 So this is our new project 0。Project 0 here。

 This is classes， pointers a dynamic memory。 Look at that。 I love that type ahead。

 It remembers how smart is that。 And I'm gonna go shamelessly copy paste because I already did this last time。

 Is that okay。😊，Shameless copy based。 Okay， you guys aren't too embarrassed for me。 Thank you。

 So can submit the your over your repository， Add， read me file。It'sThe output of your program。

So we're going to write two classes here， we're going to have a class for trainer。

Trainer has some information。 So trainer has a name。 It has a level。

 It has a number of experience points。 It has a max number of fighting pets。

 and it has a dynamic array of type fighting pets。 So your trainer will have some number of fighting pets here。

 We're going to include that destructor。 And we'll talk about the copy constructor。

 copy assignment operator。 How we make copies of it handling dynamic memory will do that the video Thursday for you for the trainer class。

😊，We need public methods for set and get name， right you can set your name， you can get your name。

 we'll have methods for set and get max number of fighting pets。Right？

We'll have git methods for level and experience points so you can't change these things directly right there's no set to change them This is some process we'll go change them right。

 if it's not appropriate to directly change it， we don't write code for it and then we have a method for add experience points。

If your experience points goes higher than the level times 1，000。

 you increase your level and reset your points to zero。

 and so as you add experience and your level 5，Five times a000。

 if you have more than 5000 experience points， you now go up to level six。

 congratulations trainer level up。Right， and then you go back to 0。

 We're gonna to have a method for add fighting pet。

 Add the fighting pet to your dynamic array of fighting pets in the next open slot。

 because we have some number of slots here in the dynamic array。 Now， in our case。

 we're not going to double because that's a lot of work here。 we don't want to bother with that。

 So we're just going to raise an exception if you have no more slots。 Hey， when we created this。

 you had room for five fighting pets。 you've added 5。 you get no more。

You're out you're out of room for fighting pets， right。

 Those little balls don't fit in your pocket anymore。 Fing pet balls。

 Def not ripped off of any any sort of other game out there or show out there。

And then we're going to add a method for add more fighting pet storage。

 So if we want to make more storage， this sort of thing probably happens with level ups， but again。

 don' don't worry about it right now。 nothing has to happen automatically。

 then we'll go make that array probably double the size or whatever it happens to be whatever that larger size should be and we can come up with it later。

 We copy the fighting pets into the new array and make sure we delete that previous array。

 don't let let any memory leak here fighting pets are just name。

 number and combat power add sets and gets in a constructor and whatever else you want for that one here。

 They're not very exciting， but' we have a dynamic array of those things here So this is projects projects group here。

So you're going to turn in the website URL for me here。So。This is whatever you come up with。

I'm not asking for you to actually add logic for people to play any sort of game with it we're just writing the classes for it here。

 but you want to make sure your code works， right？Any code worth writing is worth worth testing。

 make sure it works。 So try something and make sure all these things work here。 Whatever you got。

 go for it。 Turn on what you got here。 Okay， so this one will be 10 points。 again。

 the points only matter within the projects category。 Next project about worth like 15。

 one after that's like 20， is we get to build on all these things do more and more and more stuff here as we go。

 But this， this one gets us started。 okay。So this will be due two weeks from today。

 so that's the fourth at 3，30 PMm。Al right， I'll use the dropdown。 So at 3，30 pm。

 So the first thing I'll do in class two weeks from now is I'll go over my solution to the project。

 I'll show you how I would go and do it again， it'll probably take me not too long to do it。

 but I've been doing this for 20 years。 so don't feel bad。

 it's supposed to take you a while right If this takes you half an hour。

 I didn't give you a hard enough project。Right， let's be honest。

 right the minimum federal guideline is two hours of work outside for every credit inside。

 You're supposed to have8 hours a week of homework。Right acrossss the two weeks。

 plus the labs ideally be get done in person。 But those sorts of things here。

 So it's supposed to take a while。 If it's taken you more than 8 hours， reach out to me。

 hopefully sooner than that， right， Like if you're stuck on something。

 give it a good half hour an hour trying to solve it yourself。

 That's good problem solving skills here。 bang your head against the wall。 whatever you have to do。

 But after about an hour， reach out to me。 Most of the time I can get you unstuck in five minutes or less。

 like， oh， hey， maybe you missed the star here。 Maybe you're doing the wrong thing here。

 Whatever happened， you'll get you unsuck here， okay。Allright， so we got that to work on。

 We got lab tonight at 6。 We'll be working on classes and exceptions。

 And then next week's lab will do some more with a pointer practice and things I that okay。

 I don't want to jam too much into lab tonight。 got we got a little bit of time to work on it because we got two weeks for this one。

 okay。All right， awesome， I'll see you over in the HEC building in a little line。

Maybe we can get some nice cold dinner from the cafe， just close the hot food。



![](img/ca0731a6e5357153f1812b304e484111_181.png)

Try to be crazy。