# 【全集】密歇根大学-C#游戏开发入门-中英字幕-1080P-p02-Lecture-2---C#入门--BV1zVAazyExs_p2-

![](img/60540582cab1dde6b733b6c1b0d4c6fb_0.png)

后。All right， so the first 14 chapters of the Play's Guide here。



![](img/60540582cab1dde6b733b6c1b0d4c6fb_2.png)

Go through the basics of C sharpp， like you've never done C sharpp before。

 so let's talk about what C sharpp is and different things。Definitely worth flipping through。

 grabbing the door for me。 It's just a little loud。What is C sharpp。

 what is thatnet getting the ID using Visual Studio， those sorts of things， your first project。

 so it takes you through all the basics here。Really quick to flip through。

 you don't have to read it all I promise。Comments skip that chapter。

 we don't need comments they're worthless here。Variables。

Work the same way they do in C+ cells we'll look at all that in a minute different types in C++ or C sharpp so basic math stuff that we'll pick up here as we go using console instead of C and out we use a console class it has all that stuff built in for us using ifLs relational things。

 bullolean operators， those sorts of things the conditional operator our turnernary expression this is the easiest way I find people who cheat is they give me turnernary expressions that's the stupid question mark and then a colonman。

No one ever writes those in CIS 150 unless you make them so when I get code with those in and I'm like you didn't write this and' like no。

 I didn't so anyway switches， a lot of things are going to be very similar so we're just going to breeze through this is what it looks like in C sharpp I don't need to teach it to you I just want to show you here's an example real quick and you can go look in the book for more。

Is that question Okay， sorry arrays work basically the same way， but they're better。

 they have more things we can get。 We can actually find out the size of an array without having to do the size of and divide by things right Who knew you could like build it in your language and make it easy to use we'll get into methods and then briefly memory management in C sharpp just real brief at the end here looking at the stack and the heap and clean up here because it's a managed language。

 It generally does a very good job of this for us which is really nice So they wouldn' to use auto pointers and see+ at all。

I thought you raised your hand I was gonna to be excited。

 So the idea with an auto pointer is it knows when it goes out of scope and cleans up after itself you see us we figured out how to do this。

 we just don't show you for some reason， I don't know why so you don't need to make sure we're deleting things and delocating the memory so can to be freed up here similar sort of idea when your object goes out of scope C sharpp thetnet runtime says cab system we can have the memory back we're not using it anymore works out pretty well So we'll get through all of that tonight and then we'll talk about our first project or first game。



![](img/60540582cab1dde6b733b6c1b0d4c6fb_4.png)

Games probably the wrong word here， but it amuses me to call it a game again we'll get there。

 don't worry too much about it and then next week。Not from the textbook。

 because I want to spend a little bit of time showing you the different graphical user interface applications。

 That's one of the other fun things C sharpp does really well is we get a nice little drag and drop interface for building interfaces。

 We don't have to do everything at a little black box here because。😊。

Most of the time users in the real world don't type into the black box They click on buttons and they type things into forms and they have dropdowns and all sorts of fun stuff there so we'll look at some of those fun bells and whistles I'll show off Mauui for fun supposedly works crossplatform on mobile and Mac and all sorts of good stuff。

 it's a bit of a pain。 it's gotten a little bit better and then we'll talk about Zamel a little bit and we'll come back to ZamL later Yeahre talking about likeHM or Yeah yeah that's all wind formss sort of stuff。

Yeah， so and then we'll pick back up into the object oriented piece part of C sharpp here writing classes and doing that fun stuff。

 so this takes about three weeks to get through but this object oriented section here。

 there's a lot of stuff here that we're going to look at。



![](img/60540582cab1dde6b733b6c1b0d4c6fb_6.png)

Depends how much you've done before， but you should have done theheritance before。

 you've probably talked about polymorphism before， those shouldn't be new terms。

 those sorts of things， we're going to look at how they work in seaSp。

 how we can use them Inters are fantastic Seahart builders love writing interfaces for things。

They're great。 It's a good way of designing。 I think it's still a good way of designing things。

 Other people argue they're silly， but that's fine。 You can have arguments with people。

 Any software engineer you want to starts arguments and look at some other cool things。

 Strs and records and generics。 how we do generics and C sharpharp is interesting。

 And then a couple useful built ins here。 Some other classes that are just part of the C sharpp library we can use。

 You can do random things you can do day and time。 Day and time turns out to be one of the hardest things to do well in coding because date and time is such a weird relative concept。

😊，And then you have leap years and you have leap seconds and you have all sorts of nonsense whether like daylight savings time。

 so you might think there's only1 2 a in a day， turns out there's not right when we have daylight savings time。

 sometimes there's two， sometimes there's none。A you like。So Bill use the libraries。

 they've handled all that for you， which is the nice piece here。

And then we'll get into the advanced topics a couple weeks after that so the advanced topics not quite as much time。

 we don't need to go super deep on these， but we'll look at some of these other things here。

 delegates events， Lambdas these are all really cool things。

 we'll look at files pattern matching is not super exciting operate overloading you can do that in C sharpp 2 So basically anything you've done in SQL stuff you can do in C sharpp but we get more bells and whistles which is great because it's a nice language query expressions is going to look super weird。

 but we'll spend time with this， this will help us later on when we get to working with databases Our language looks a little bit like SQL if you in database class before SQL means something to you if not it's okay we'll get there and we touch on we don't do a whole lot with asynchronous programming there's a joke here。



![](img/60540582cab1dde6b733b6c1b0d4c6fb_8.png)

![](img/60540582cab1dde6b733b6c1b0d4c6fb_9.png)

So code， this was apparently。At someone's office somewhere。 Where is it， this one here。



![](img/60540582cab1dde6b733b6c1b0d4c6fb_11.png)

Okay come on。 Why is it so small？You must be this tall to write multi threaded code。Oh my goodness。

 guys。I been on my laptop screen this whole time， that's fantastic。I am so smart。

This is what I get for fliping away。 Okay， yeah， I was showing things the whole time。

 That was the table of contents of the book。 So you didn't miss a whole lot of interesting stuff。

 but this is the joke。 Multi threaded code is super powerful。

Some can be rather complex and it can really screw things up if you do it wrong。Great。

 and there's really cool thing we can do inCharp that make it a little bit easier for us to use our games at the end will actually be multithreaded。

 but because the library takes care of all for us， we don't have to do anything special to make it multithreaded。

 it just is， and we're really happy。

![](img/60540582cab1dde6b733b6c1b0d4c6fb_13.png)

Multi thread stuff is fantastic， so that's what that one is。



![](img/60540582cab1dde6b733b6c1b0d4c6fb_15.png)

All right， back to this was the table of contents I was going through。 So sorry。

 it took me of the recording though， because I was recording my screen。 So if you're really bored。

 I want to go back， you can see the。Table of contents that you missed anyway onafe code you can do some weird stuff that is actually outside of the managed runtime can really crazy things there's a fun thing if you join the Discord server I just posted recently in the interesting stuff channel some guy who likes doing minimized programming。

For fun， I don't know why has a program that is less than two kilobytes that's an executable that will run。

 and it's a essentially a little 3D style maze that you go through， including graphics。

Less than 2 kiloBte because he went through all these steps of how I can get this smaller and smaller and smaller and smaller。

 super cool。 And if you're into that sort of thing， great。

 if you don't care and you just like make your programs do fun stuff， that's cool too。 There's just。

😊，Wild amounts of things you can do， there's also a competition going on。

Of who can read a large file， the fastest was just。Read定。This Java competition。

I think this was it here。No， so it was on Twitter or X nowadays。5ello。

I I'll find you a link for I might have even posted it here。

 They're like how fast can you get this much data processed out。

 it's a bunch of temperature data and average it essentially and you can do it in it was like a multi gig file。

 they're getting it down into less than three seconds in Java and they're like hey we can do it in C sharpharp too because people like hey C sharpp sucks and everyone likes to bash on it for some reason and the Charp folks are like yeah。

 we can do it too So that's really cool So if you like that sort of stuff if you like competitive programming fast things there's stuff out there for you as well。



![](img/60540582cab1dde6b733b6c1b0d4c6fb_17.png)

AllThat was a fun， I go down rabbit holes all the time， I apologize， we'll figure it out here。



![](img/60540582cab1dde6b733b6c1b0d4c6fb_19.png)

Yeah and then the last little bit we don't get into this is if you'd like to do the last little couple things here that' just fine。

 I assume you know how to debug assume you'll understand compiler errors these sort of things if you're not super strong out go check it out it's like got 30 bucks for the book definitely well worth it here he does a nice job of it right so。



![](img/60540582cab1dde6b733b6c1b0d4c6fb_21.png)

Let's see if we can't play with some of these things。 So making variables right。

 we have doubles right doubles or doubles。 they're pretty easy， you know， some number here。



![](img/60540582cab1dde6b733b6c1b0d4c6fb_23.png)

No 4。2 sure， I have an int， no some other number。Is。One sure。RightWhat's it that like？No。

Visual Studio is amazing here， It's telling me I just made a variable one I'm not using it。

S it down I haven't got there yet if you like keyboard shortcuts CW and then tab will type out for you console right line This is your C out essentially again or you can copypy paste or you can type it all at yourself if you like whatever way you'd like to get these things right I'm gonna use all sorts of shortcuts here so I can output my sum number and I can console right some other number here and then those warnings go away when I run the program might get 4。

2 and one and hello world nothing's super exciting when I've got variables they work the same way strings we have as well you don't need to ask to use strings you don't need to include a string library because C sharp is like everyone uses strings you should always have strings。



![](img/60540582cab1dde6b733b6c1b0d4c6fb_25.png)

![](img/60540582cab1dde6b733b6c1b0d4c6fb_26.png)

Yeah。Yeah sure， why not， so you know， name here is。Mき。

S me call on on that side there we go and then again you know come the right line it's suggesting name look at that it's so helpful' like you probably want to write your name yeah I do and we get our name out。

And those sorts of things， so you can't do weird things like I can't do name times。

 some other number here， right？Or bad arithmetic doesn't work。

 unlike Javascript which lets you do this。 Python lets you do this。

 C sharpp gets really confused because it's a normal kind of language。

 You don't get this sort of thing。 It's like， hey， operator star cannot be applied to operaans of type string and end。

 And these sort of compiler messages， you're probably used to saying in C++ when you do dumb things It tells you did a dumb thing。

 Or when you tried to do something clever， it could just gets confused。 That's all。So if you want。

 you can concatenate these things together here。 So name plus some other number， though。

 when you have a string and you use the plus sign， right， you get concatenation。

 you get stick something on the end here。 Please， right。

 It's not actually addition because I knows it's a string。 You can't add strings together。

 That doesn't make any sense， but you can concatenate a string in something here。

 So I might print that。 I should get。

![](img/60540582cab1dde6b733b6c1b0d4c6fb_28.png)

Eric1， right It took the integer and automatically assumed if you want to add that or concate it to a string。

 I probably should make it a string for you。 And it turns into a string for me。

 So it does a lot of things behind the scenes for us， which is nice。 O if you're not used to it。

 you might be confused。 Like， why can I add an integer in a string what we're not adding Yeah。



![](img/60540582cab1dde6b733b6c1b0d4c6fb_30.png)

Yeah yeah， so if or you just， you know， if I want to quote here。

 you can add in new lines if you wanted， write your backslash end for new lines。

 I've been told the better way to do this instead of backslash ends is environment do new line because environment do new line will be specific to Macland where you get backslash ends or backslash Rs or windows you get one or the other and。

I don't know why we have different returns， but sometimes you have a carriage return and a new line。

 and sometimes you just have a new line。 So this is supposedly better。Better than。Back slash N。

 hit this vibrant new line。Sure and look occasionally I'll put comments in I hate comments I've got a really bad habit from industry where we think comments are stupid because if you have to add comments。

Our rainbow and unicorn world is your code is bad， and you could write cleaner code that's more obvious to what it means。

 There are really good times to use comments， And sometimes things are just nuts And you have to add a comment。

But the default should be you don't need comments because you can read your code。

Even if it's not always 100% true， but the exception should be。

 I have to add a comment here only in really special cases。

 and you can make really long variable names。 Some people tell me really long variable names are dumb and obnoxious because you have to type a lot。

I've never typed my variable names out， right you just type a couple letters like some other their number and you up and down then hit tab and it types it for you right if you're typing your variable names out。

 you've done it wrong。Let the tool work for you。So those sorts of shortcuts yeah。

 so now we should get a new line here when we print out Erchskin one。

 but we've essentially concatened those together so it turned it into a string forest us behind the scenes。



![](img/60540582cab1dde6b733b6c1b0d4c6fb_32.png)

![](img/60540582cab1dde6b733b6c1b0d4c6fb_33.png)

Other silly things here， so maybe we have， I don't know， I can infer a number of credits。

27 credits or something， and mean they have an int number。Of credits required。没异。

Prior for degree is 60 here。 actually， no， this is。I have nine doctoral credits， and I needed 60。

 So if you want here。Because putting things into strings is so common。 We have a shortcut。 right。

 We love shortcut。 So console right line， when you make a string here。

 you can use this dollar sign and you get string interpolation。

 So fancy word for it will interpolate variables and throw them into your string for you。

 So I can say Eric has。 And then use curly braces because no one ever prints curly braces in strings。

 So they said， hey， this character probably means this here。 That's fine。

 So this will be my number of credits。In curly races here。

 and notice it's highlighted unlike the string color， we give it a visual cue。

 this is my variable here。No credits。Out of and then my screen I'm zoomed in a little bit here。

 generally you don't want to go too far off to the right here。

 so I'll just bump that down one here out of number of credits required。

Number of credits required for degree and use your arrows and tab for all to complete here fantastic so this here is going to give me string interpolation。

Terpoulation。That's probably spelled right。 That's with the dollar sign So you can throw variables right into your string and C sharpp says okay I'll turn it into a string for you。

 you don't have to do any conversionversions， you don't have to do concatenations with plus signs because plus signs are hard for people to read that sort of thing you get to see here's the string。

 here's what I'm substituting in and we run that we can see hey now I have nine credits out of 60 w you only get five years to finish which sucks So even like if you get an extra year like if you don't finish in time you're out of luck really academia is a really weird place so。



![](img/60540582cab1dde6b733b6c1b0d4c6fb_35.png)

![](img/60540582cab1dde6b733b6c1b0d4c6fb_36.png)

Okay， but we're dealing with the system we're in， so we'll figure it out。

So I can to string interpolation， I can have variables， no。These are types， these are built in types。

 these are technically known as primitives notice they' lowercase in this dark blue。

 they're the primitive types my basic types， my booles， my integers， my doubles。

 string is technically considered a primitive type。

 there are also class versions of these right so if I want to do something fun I can say integer dot no integer。

I not get move me into your class。 double right， double short， doubles here。

 So double has double dot。 The double class here gives me all sorts of cool things I can do with doubles。

 right， double dot pi。 if I want the value of pi here。I can go get that back out。

So we have these wrappers around our primitive types for the class types that give us extra functionality。

 all the cool things classes can do like have functions and methods and have values The regular doubles don't do that for us so you might see that occasionally we can write that if we want we'll just console the right line our value of pi。

Can't wait for highday。And if I have my dollar sign， right， we can throw that in。



![](img/60540582cab1dde6b733b6c1b0d4c6fb_38.png)

Here we can print out pi， I think it's like 15 digits we get or something， right。

I don't know how many that is probably close to 15 sizing it works the same way。

 right I think this is eight bytes or something like that。

They don't care too much right we're not going to use millions and millions and millions of these things。

 so I don't care if it takes up more memory because my machine has billions of bytes。

We're going to be lazy because we have really powerful machines nowadays。

 we don't really care that much about memory Later， you can go care about it。

 and it's important and those sorts of things。 but for now。



![](img/60540582cab1dde6b733b6c1b0d4c6fb_40.png)

Doesn't really matter right， So here's my pi value here。

 Let's see so some other things we can do with variable names。

 Did you ever work with auto variables and C++。Let we show you auto。No， okay。

 so auto is like hey C plus， you figure out what kind of variable it is in C sharp， it's called var。

 so I can say hey var， this is some integer equals 2。 and now var says， hey。

 figure out what type you are based on what I'm assigning If you're assigning an integer you're probably an integer。

If I hover over some integer now， it knows it's an int。 I see this little int helper type here。

 If I change that to 2。0， now， some integer is technically a double。

 which we've done a bad thing because not my variable name is wrong。 But this idea。

 it will change based on what you assign it。If I manually put in here， int some integer equals 2。0。

Now we get our compile errors， right， that says can't implicitly convert double to endt。

 it doesn't fit。Right， no good here。 But if we went the other direction， he said， hey。

 double some integer equals2 C sharp is like sure。Two fits as a double。It's 2。0。 I'm okay with that。

 So again， it will auto fit in larger types， but it won't auto fit in smaller types。

 if you use explicit variables， if you just use var， it figures it out for you。 And use say hey v。

 you know， last name。He's Chnasky， know what my last name is here and it knows， hey。

 last name is now a string。Yeah。Can you change the type later want like assign it to something No。

 so once it's been assigned， I can't now go say like last name equals two right this will error because。

It's technically a compile time shortcut， so when it compiles。

 it assigns the type based on this line here， the rest of the program it's fixed at compile time。So。

 we can't go change it so it's not like Python where you can start changing your variable types。

 so it is still strongly typed。Var is just the shortcut for hey compiler you know what it is because you have the thing on the right hand side so a lot of people like using Var everywhere because it saves them three characters of typing Sure that's fine Later on we start working with like crazy interface types and these really big things Var is really helpful because you don't need an inumerable of type students or all sorts of nonsense things for lists of type things and it's really helpful。



![](img/60540582cab1dde6b733b6c1b0d4c6fb_42.png)

So workshop pretty well for us， so that's our types here。

 let's see I jumps too far ahead you got excited。

![](img/60540582cab1dde6b733b6c1b0d4c6fb_44.png)

あ。Types， yeah， text flow points， bo， you get bo as well， parse methods。

 parse parse methods are helpful so if you want to get input。



![](img/60540582cab1dde6b733b6c1b0d4c6fb_46.png)

From the user， we don't have C。 What was cool about C is if you said C and the variable was an integer。

 it would read an integer or try and then crash if it didn't work right when we use console。

 So the console class to get some input here is were we're going to write， you know， please enter。

We want to hear how many。I'm really hungry， so I really want to eat something。

 so what do I want to eat？Serving is。Oh。Salad you want？I don't really want salad。

 but I'm supposed to eat salad， it's good for my diabetes， so I'm going to pretend like I want salad。

Okay， and all that integer for servings servings sale。 This is making me depressed。

 even just putting it here。 But that's okay。 Now， again， I don't need to give it a value。

 I don't have to initialize it。 I can just declare it like we didn't C plus plus。 Here's a variable。

I'll go assign it later， right， So to assign it now， I can say servings of salad is equal to console。

Dot readline。Read line， goodness， gracious， too much tap。

So right now it's upset with me because console Readline returns a string。

Everything we do with console for reading stuff is string based。 I can't say， hey。

 you should know that it's an integer。 Give me an integer。 That's the one downside。

 You'd think it'd be a little smarter here， but by default， everything's a string where with C N。

 you could say C variable。 and you'd get that type。 if it could， right。

 It did some implicit parsing for you or converting for you， which was nice。

 So we have to do the manual parsing here。 So if I want this as an integer， it's integer parsin。嗯，有。

Int that person。Oh into that parts， there we go， In that parts， this is weird sure。

Goodness council Readline。Counsil that。I think I'm trying to type too fast here。

 and might have had a little bit too much coffee， believe it or not。 I'm a little bit jittery。

 which is good。 It's really good。 Yeah， Yeah， we haven't talked about exceptions yet。

 So I was gonna skip the tripparse until we got there。 Yeah。

 so trying something and handling an exception。 Hopefully you've talked about exceptions before is better so you don't crash。

Nothing pisses people off more than having their program crash I don't know why we just have no patience anymore。

 but I still get upset when my apps crash and like I know things are hard sometimes， but yeah。

 so if you don't give it an hint your bad stuff happens。It's okay， all。

 and then we can console right line。go eat your。Sering， oh， I need my dollar sign here。

So you love salad。そで。Of salad， sure，'s that's super exciting here， right。

 but then we should get some infos here。

![](img/60540582cab1dde6b733b6c1b0d4c6fb_48.png)

So it's just waiting here， does like we need to see it。

 it just sits and wait for you to type something in right so if I want four servings of salad。

Now it says， go eat your force areszo salad。

![](img/60540582cab1dde6b733b6c1b0d4c6fb_50.png)

Very exciting here and what is it not like Readline？

Possible null rep yeah if if you don't give it something bad stuff can happen null handling is a little bit awkward we'll get more into that later so right it's just a warning it's not an error so we can just ignore it and run it anyway yeah I just ask why。

啲关。Tererninary expert。Ohy， they're great， if you like them， go for it。

I makeYeah so generally I find people are confused by turnout expressions because I get confused by them because I just never remember you do the colon first or the question work first and then if I have to stop and think about it I'm like I could have just done the F else。

Sure， if you do them enough， you just know， hey， I do my question mark first， life is good。

 someone Twitter is a weird place， but there's a really good tech presence on Twitter or X。

Do we care it's called X I don't know if anyone cares anymore they there was a debate on whether or not you can use nested turninaries and they're like。

 hey， I like this code it's like five different terneraries after each other and I'm like this just makes me feel awful and I want to throw up on it and a lot people are like this is amazing I love it。

They're more efficient though to with runtime。So it'll compile to the same thing in C sharpp for us right that the compiler takes care of all those things for us because it is F else。

 it doesn't the same thing。All right so。We can start reading values out and doing something with those values。

 right， we can do arithmetic here， those sorts of things。If you want doubles， right double parse。

 double or doublet parse， we can convert to doubles， those sorts of things are pretty easy。

 read line。So turning strings into values is useful if you want to do arithmetic。

If you don't need to do arithmetic， leave it as a string。

Now that's not going to hurt anything is a string， the only thing you're doing is spitting it back out。

 but if you want to do some arithmetic and figure out how many servings of salad you've had in the day to make sure you fit your food pyramid and that you'll make your nutritionist happy。

 then you can do arithmetic here with that sort of thing。

Again just depends on what we're doing with it here， so we've got our types， we've got converts。

 we've got parse。

![](img/60540582cab1dde6b733b6c1b0d4c6fb_52.png)

Those are handy， math gets to be fun。

![](img/60540582cab1dde6b733b6c1b0d4c6fb_54.png)

In C sharpp， so you might have done before， so if we console rate line 5 divided by2。

You' all know what5 divided by2 is I don't need this double one here， I'll kind of that one out。



![](img/60540582cab1dde6b733b6c1b0d4c6fb_56.png)

Now let's go eat some salad， you remember five， five divided five by two， everyone knows that one？

It's two， right？Obviously。It's integer division if you take an integer， divide an integer。

 C sharprp says you must want an integer。Right， so you don't get a double unless you have one of the opera ends as a double。

 right， So if you're doing basic arithmeticical integers。

 sometimes you get really weird stuff if you're not careful， right， so just be wary。



![](img/60540582cab1dde6b733b6c1b0d4c6fb_58.png)

Sture divided by integer equals integer。Go， I don't know， bye bye， dust in the place。Sure。

 that sort of thing。We can do that， but again， if you wanted like 5。0 divided by  two。

 now we can actually figure out what the actual number is， right？



![](img/60540582cab1dde6b733b6c1b0d4c6fb_60.png)

这就。This is not super exciting， sorry 2。5 yay， but now we get a double result because one of the two opera hands was a double here so we can do that。



![](img/60540582cab1dde6b733b6c1b0d4c6fb_62.png)

![](img/60540582cab1dde6b733b6c1b0d4c6fb_63.png)

嗯。Order of operations， I really shouldn't have to tell people who've gotten through at least CalC2 how order of operations work。



![](img/60540582cab1dde6b733b6c1b0d4c6fb_65.png)

But every time I'm surprised by someone who doesn't understand how order of operations work and it hurts my head right so when you say。

 hey I want five divided by2 plus 3 times5 minus2 or where do they I think I have the times in here right。

 I think it was this one， something like this， maybe we'll do plus5 minus2。

I've legitimately had people tell me before that you should do two times three first。

 because when you say Pdos parentheses， exponents， multiplication， division， addition， subtraction。

 multiplication comes before division。And I just want to cry。

 right we all understand multiplication and division have the same level of precedentnce。

 but when you speak， something has to come first。Okay。

 I don't need to spend a lot of time on this good you folks are great， so yes。

 left to right based on your order of precedence， if you want to multiply first。

 add your stupid parentheses。It's not hard， right parentheses go first， okay， then exponents。

 then multiplication and division， say it really fast to help the dumb people。

 then addition of subtraction。Right leftft to right works the same way you'd expect it to a math class now you get those silly things like hey no one can solve this here。

 what is5 x divided by two times three or some nonsense like this and I blame math teachers because5 x。

Really means five times x， the multiplication sign is implicit there。

Just because it's touching doesn't mean it has a higher level of precedence。

So I'm probably doing this wrong， was two divided by 5 x or something like this times 3。They're like。

 oh， you have to do five times x first because it's touching。No。

 you don't do 5 x first because it's touching， right it's2 divided by 5 times x times 3， right？

Just because it touches， there's no parentheses there if you want 5 x。

 put it in their stupid parentheses， right？Okay， that's enough time to spend on this， it's not hard。

 sorry。

![](img/60540582cab1dde6b733b6c1b0d4c6fb_67.png)

Iritates me， a lot of things irritate me， I apologize。

Your combined assignment operators are shortcuts here for if you're changing the value of the variable plus equals minus equals divide equals times equals。

 they work the same way， they've done before plus plus minus minus your increments and decrements work the same way。

 you can also pre- increment or prederement， which someone once told me was faster and I just didn't care。

 it's not worth my time to change my plus pluses to plus plus values。



![](img/60540582cab1dde6b733b6c1b0d4c6fb_69.png)

Doesn't matter int max value is really fun if you don't know what the max value is here， right？

Please， please， please。Use parentheses if you want them。So。We can say， hey。

 what is the in maxax value here or the min value， what is the largest value。

 what is the smallest value we could have here？Because it's really not worth remembering here。

I typed a。The inputput string A was not in correct format。I meant to type1 and I hit A。

 so I crashed it， know I'm sad。

![](img/60540582cab1dde6b733b6c1b0d4c6fb_71.png)

One， there we go。2 billion sum odd right， the same thing with C+ plus same next values the same size values here。

 no surprises there， but we have these nice little constants for them essentially if you want them here Now other fun things you can do like 5。

0 divided by 0。

![](img/60540582cab1dde6b733b6c1b0d4c6fb_73.png)

![](img/60540582cab1dde6b733b6c1b0d4c6fb_74.png)

That's an infinity sign， how pretty is that， it doesn't crash。It knows 5 divided by  zeros infinity。

Sure， okay， weird stuff will happen if you divide by zero， but it won't crash。



![](img/60540582cab1dde6b733b6c1b0d4c6fb_76.png)

Sometimes you want it to crash and it doesn't on you， so it's a little awkward here。

 but five divided by zero now right if we do integer division。Oneon't even compile。OK。

Can't do this one， can do this one。I don't know why just you'll run into weird stuff like that。

 And that's okay。 things happen。 So you you also can sometimes get positive infinities and negative infinities。

 If you're dividing negative numbers by 0， you get negative infinities。

 you can get naan or not a number depending on what you're doing here。



![](img/60540582cab1dde6b733b6c1b0d4c6fb_78.png)

That's okay， right weird stuff will happen， that's fine。

 not too big of a deal if you like casting values， you can do the static or regular。

Not even explicit casting， say， hey， take this value， turn them into an int， please。

When you think a double turn in it， it just waxs the decimal place， works the same way。

Other fun things we've got the math class or math F class。

 you can do PO and square root and sine and cosine and all sorts of math things here。

 if you like math stuff。Some people really like math stuff， some people don't。

 my brother's best friend in college， he's older， he's the reason I got into computers he he's seven years older than me。

 his best friend got his masters and his entire thesis was on how to draw curves efficiently。

 turns out he got a job with AutoCAD go figure。They like drawing a lot of curves when you do engineering modeling。

And doing them right and efficiently makes your program faster and makes your designs better and those sort of things。

 so he still apparently draws curves for a living， just a very weird specialty， like I do curves。

Okay， I didn't know there's a thing。Sure， operators。I think we're good on this one here。妈妈。

Your unary operators plus and minus。You can attach a plus or a minus to things。

It won't give you comm errors if you say you plus two。It's still just two， it's positive too。

 so again， weird stuff can happen updating our values， I and think we're good there types。

Overflows rounding， yeah， adding weird stuff right to in max value。 I think we've done that one。

 Did you do that one before in C++ and you see what kind of garbage you get。



![](img/60540582cab1dde6b733b6c1b0d4c6fb_80.png)

Next value。Plus one。Oh， it's no big， it's too big。Overflows at compile time in checked mode。

Likes to check these things for it。 You can actually turn this off and you can say。

 please don't check this。 Let me do a dumb thing。 I don't recommend it， right。

 but occasionally you might have a value here， like here's a in4 max value entered。Cons。readline。

 sorry。能。そだ。Though thought there was a shortcut， not remember what it is right now。Please， enter。

I want to be able to copy paste this thing， so ins。 max value。

I'll tell them enter that and then I'll take。Max value here。And I have to convert it into that parse。

Of this thing here， sure， all right， so now I can have this as a variable and I can overflow it because at compile time。

 it doesn't know that I'm planning to do a dumb thing。

You never plan on your users doing dumb we probably should plan on other users doing dumb things and make sure we're robust and can handle errors well here because users do the weirdest thing Po guy。

 he got his account locked out because he kept trying to log in over and over and over and over and over we had no idea what wass happening turns out his cat walked across his keyboard we got this poor guy's image his computer reimaged because we were like did you log in him bunch he's like no they're like IT was like you probably have a virus we should reload your computer。



![](img/60540582cab1dde6b733b6c1b0d4c6fb_82.png)

Because this cat walked on his keyboard we were like， it tripped our alerts here， you know。

 he logged in a bunch。All right， so here please enter this value， I'm just going to copy and paste。

I add one to it。 I get the negative。 Again， we've overflowed。 we've done a bad thing here。

 Not great ways to deal with this。 right， You can do your usual tricks and check to see if your values。

Now all of a sudden very， very， very low， you've probably done some weird arithmetic or you just be lazy and use longs。

 you had the long integer types or you had long lungs at some point if you really wanted them a C++ because。



![](img/60540582cab1dde6b733b6c1b0d4c6fb_84.png)

Long wasn't long enough， you need to do long sorts of crazy things， so sure you can use longs， right？

Long in j here and then we'll say hey， this is a long value here， now we can add one to it。Sure。

 right not super interesting here， but again， if you wanted to know what long was。

 you you've got a me and you've got a max， we can see what the max long value is here because that's fun。

This is a really big number if I remember， right？

![](img/60540582cab1dde6b733b6c1b0d4c6fb_86.png)

This is not the kind of thing I keep in my head。One。

 we can copy paste this in and plus one should actually work now because it's long， okay。So， like。9。

There's thousands。There's millions， there's billions， there's trillions， there's quadrillions。

 nine centillion。 is that the right for five？Yeah， sorry you just holler at me。

 I'm staring my screen here so parses for converting so when we use console reline we only ever get strings back out so you got to do arithmetic。

 we have to convert them to numeric types Y， yeah no worries so sure。

 if you have more than9 centillion of something in your code。



![](img/60540582cab1dde6b733b6c1b0d4c6fb_88.png)

I don't know what you're doing。Go for it， have fun。

A fun story if you like fun stories because who doesn't love fun stories。

 right it's really boring to do only code the entire time。

 I believe it was the NasSdaq Stock Exchange， I think is Nasdaq。

Maybe one of the big stock exchanges here， because stocks are traded in fractional amounts of pennies。

They decided that it's more efficient to store whole numbers of fractional pennies and it's true。

 dealing with integers， computers can do math much better and much faster than dealing with floating point numbers。

 and if you remember anything from dealing with floating point numbers。

 occasionally it screws up and you lose a zilient of something。

If you lose a zalient with someone's stock， they get pretty pised at you。Right，I mean， so sure。

 that's a bad thing。 So they're like， hey， we should do integers here。

 So they multiplied everything by 10000 right to get 4 extra to zeros because they have up to the。

한0터도 팬니？Of dollars。Hundreds of。Dollars was their unit of measure as an integer and Berkshire Hathaway stock thanks to got。

 what's that old guy's name， the investor， Warren Buffett， never split。

 So their share price was ridiculously high， and it overflowed。

In the integer value that could be stored in the application and in the database。

 So they had to change the software because Warren Buffett refused to split his stock because he wanted Brkshire Hathaway stock to be worth a ridiculous amount of money。

 because the guys。Because you can when you're rich， you can do whatever you want。Mostly， not， okay。

You understand that was an exaggeration。Only slavery。



![](img/60540582cab1dde6b733b6c1b0d4c6fb_90.png)

Yeah， what was his stock price anyway？W stock， it's like the eight。



![](img/60540582cab1dde6b733b6c1b0d4c6fb_92.png)

500，000 now， yeah so like in the last five years or so， right I went from 300，000 to 500，000。

 I'm pretty sure they have an A yeah。Yeah， different stock classes。

 finance is fascinating and you can make a lot of money doing finance work too， which is fun。

Back in 1992， you could have gotten it for a bargain of 8400 a share。That's 30。40 years though。No。

 30 years worth the return， I don't know if that's actually a good amount here over that many years due to inflation。

 it's decent here， but inflation sucks and eats away your earnings。

That's a whole other story and we can talk about that in another time。All right。

 overflows right we did some of that math class， great math do power for doing powers right the exponent operator doesn't work right you can't do two to the two to the five。



![](img/60540582cab1dde6b733b6c1b0d4c6fb_94.png)

![](img/60540582cab1dde6b733b6c1b0d4c6fb_95.png)

It's not going to do what you expect it to do here。就这个。5，7。



![](img/60540582cab1dde6b733b6c1b0d4c6fb_97.png)

It doesn't do exponents， so the carrot operator here is actually doing this is a bit wise operation。

 I think I never touched this sucker because it's obnoxious I think that's it。



![](img/60540582cab1dde6b733b6c1b0d4c6fb_99.png)

sea sharp。

![](img/60540582cab1dde6b733b6c1b0d4c6fb_101.png)

Operator， what is that doing， I think it's a bit wise。What does it do， Thank you Sta overflow。

Here's the duplicate。It is a bit wise Xor。If you haven't taken 3，10 yet， that means nothing。

 If you have， you probably forgot what it means， that's okay， right。

No one cares a couple people care， I'm really glad a couple people care。

I'm trying to be a little bit funny， I'm not a very funny person I apologize here。

 if you like those sorts of things I'm not meaning to insult to it all。

 I promise I'm just trying to be silly because otherwise it's a really， really。

 really long night okay。

![](img/60540582cab1dde6b733b6c1b0d4c6fb_103.png)

All right。So we got our Biwise ore operator there。

![](img/60540582cab1dde6b733b6c1b0d4c6fb_105.png)

Is it a little bit less exor？Operator。中结了。Fun fact， though， if you like C sharpp and。

I think the guy who still teaches 310， it's language agnostic。

 you can use whatever language you want， doing projects for 310 and C sharpharp。It's amazing。

 so good because there's so many good shortcuts here。

 doing it in C++ sucks when you have to do those projects。

 So just an option for you out there you know Ascroprof。

 but way easier to do all that stuff in C sharpp。Way easier I promise。So。



![](img/60540582cab1dde6b733b6c1b0d4c6fb_107.png)

Let's see。 I think we got through all the variables we wanted here。 More math stuff。 That's fine。

 Con， Yeah， other crazy things you can do。 You can change colors。 You can make it beep。 beep is fun。

 Why not make it beep。 I'm changing colors is keep， where's the beep here。 Cons will not beep。

 and you can give it frequencies and durations。😊，Why not， this is fun。

 so we'll make the console beep here， make the computer screen at us。



![](img/60540582cab1dde6b733b6c1b0d4c6fb_109.png)

I probably should say I copy past of that， but it was not interesting piece of code。Oh I not hear it。



![](img/60540582cab1dde6b733b6c1b0d4c6fb_111.png)

And volume look really high。

![](img/60540582cab1dde6b733b6c1b0d4c6fb_113.png)

Should work。I might just not be hearing it。I'm not hearing it， usually it beeps。

 it might be my laptop or something。

![](img/60540582cab1dde6b733b6c1b0d4c6fb_115.png)

Your mileage might vary making your program beep at your user。



![](img/60540582cab1dde6b733b6c1b0d4c6fb_117.png)

It's cute， no one really cares， but sure it's out there and it's built into the library because who doesn't put this in their console library？

 they do fun things here。Escaping right you can escape characters of the backslash just like you can in C+ plus your backslash backslash character is the escape character if you want an actual backslash you do backslash backslash that's all fine well good here if you don't like backslashing things if you don't like escaping things you can use the app sign which is the verbatim string literal here so when I console write things and say I like to use a lot of backslashes。



![](img/60540582cab1dde6b733b6c1b0d4c6fb_119.png)

Because they are fun and throwing a bunch of backslashes around here。Right。

Weird things happen because they're not escape characters I like， I don't know what this thing is。

 but if you put on that sign here。第一。String literal verbatim。

Forbatum that probably spelled that right， it's like， oh， okay。

 you want literally every car you put in here， I won't try and do anything with it。是。😡，Go for。

 I don't know why you want to do that， but you can got options。



![](img/60540582cab1dde6b733b6c1b0d4c6fb_121.png)

That one's fine， the string interpolation， I love doing string interpolation because having to concatenate things at the plus sign is obnoxious。

😊，Especially when you have to end your sentences with periods because you want your program to look professional everyone ends with periods we always enter our sentences that way。

 you text message in full proper English right you don't abbreviate anything。

 a friend of mine sends every text ends with a period in full sentences。

I think he does it to annoy people on purpose， but it annoys me for somebody like man。

 why are you doing this he' I just like doing it so sure go for it。Different pannings and alignings。

 all that the formatting you can do for standard standard output formatting you can do。

 go look it up， just go Google， how do I left align things or write align things or add padding。

 it's not worth memorizing any of that stuff。All right， if else stuff， fantastic。



![](img/60540582cab1dde6b733b6c1b0d4c6fb_123.png)

Okay moving on right that was probably way longer for a variable intro than we needed。

 but there's lots of like fun things that happen in C sharpp you might not expect so a little bit of stuff here。

Okay， so hey， if my 10 is greater than。7。Else， do something else， right？よし。Otherwise we'll say no。

I don't know why。Borring ifel stuff here。Now， right away， it's warning me， hey。

This never gets here at compile time。 it knows this code will never run。 right。

 We didn't ask for variables here。 Probably should ask them for like， if number of。Servings of salad。

 servings of salad， right， serving of salad is greater than seven prints。Whoa， Nelly。

That's too much Otherwise good job。 if you eat more than7 servings of salad in a day。

 you're going to mean it for a bad time。嗯。It's just too much fiber， it's bad for you。

 believe it or not everything in moderation， even the good stuff in moderation。

 so great so we can do this if else super boring。It works the same way you don't technically need your curly races if it's a single line here。

 if I see this， I will make fun of you because。It's not hard to put in the curly braces。

 It's better practice to put in the curly braces， in my opinion， and of course I'm right， obviously。

 years ago， you're all probably too young to remember the Safari browser had an SSL vulnerability that if you went out to a secure website。

 it actually could be broken into and your connection could be broken into because one of the fine developers Apple decided they didn't need to use curly braces。

Literally， it was the lack of curly races that caused this SSL vulnerability they had to patch with this urgent hot fix out here to make sure you could have secure browsing on safari。

And I still tell the story 15， 20 years later because you should use cur races。

It's not hard to use clearly race as I promise we'll just agree to always use them and life will be good here if you don't。

 it's okay you're not going to lose points here。Back when I took my very first programming class in college。

 I had done a little bit on my own as a kid because my brothers into it here。

 like I knew a couple things and I wasn't super sharp or anything， I really like video games instead。

 I was like， I want to do video games for a living。

Ts up writing video games is really hard and the industry kind of abuses you and it sucks and you work really long hours。

 occasionally you make good money and make good games and you gain name gets in the credits and the industry is getting better for everyone who was in game design the industry recognizes it's the problem We're trying to get better。

 And there's good places out there who take care of their people and then it's not all the C project rec that works you 80 hours a week to meet the stupid deadline to launch a game that fails and everyone gets pissed off at cyberpunk because it was released basically as a beta we're not all there。

 But anyway， So my program did everything I was supposed to do for my assignments here。

 but I didn't get an A on it because I didn't have a comment that the Prof wanted。I was like。

It worked。 It did all the things here， but you didn't have the comments you're supposed to add。

 So I swore back in 2004 I an old person that if I ever had a chance to teach。

 I didn't know I wanted to teach at that point， I wanted to be I T manager， make a bunch of money。

 be like the CIO in charge of things because I thought that'd be fun。

Asking other people to do work for you really sucks。I found it that I did not enjoy that。

 I didn't find it personally fulfilling to please ask other people to do work。Management is hard。

 people are messy right you know you're a mess， I' a mess maybe you're not a mess good for you but having a team of messes work all together to try and get the same thing done or get things done is really hard so bless the managers for having good people skills doing that sort of stuff and dealing with that it was not fun for me So when I decided I was gonna teach is if I ever teach I will not take points off if the code works if it works it works I don't care if it's a hot mess I don't care it's spaghetti code if it works it works。

 you get points and I've stuck to it ever since I will never ask you for comments。Okay。

I won't even take points off if you don't have curly graces if you don't follow style guidelines。

 I don't care right if it works， it works， I'll just make fun of you and then it's fine you can just ignore me because Eric's a crazy old guy。

 That's all right， No worries， but curly braces。Just always use them life is better with clearly races okay and again。

 it types them for you when you type in the first one， it types in the ending one。

 it's not even hard to add them here。All right so get our Fs。

 those are worked the exact same way here， you can nest them， you can have if。

 if if if if if you can have your logical operators， your ands and your oars。

 now what's fun with ans and Os， where did that go here relation operators？



![](img/60540582cab1dde6b733b6c1b0d4c6fb_125.png)

![](img/60540582cab1dde6b733b6c1b0d4c6fb_126.png)

Buls。Oh， we should talk about booles here， too。 So if you have a boolean value， right， so booleing。

Too much salad。Is equal to， we'll say servings of salad greater than7 okay I can say now this is already true or false and you can use a booleing inside of the F because it's true or false。

 I can say if too much salad here。No。I've typed more things。 I've done a little bit more work here。

 but now you know that this means too much salad。we've added a little bit of context to our code here by doing this。

 But oftentimes when people use Booles and if statements， they say， hey， if this thing is true。

And I just roll my eyes at you because。Already， if it's true， it runs。 You don't need to say。

 does true equal true。RightYou've done more work than you need to。 So again， again。

 you'll see those sorts of things that's fine， but maybe if too much salad and then we can say now you can use your and and amberand amberand operators for ands if you want。

 or you can use the word。I can use word Android I' true， Can I use word true， is it not working？

really thought they work。 and I apologize， and， I understand to go for it。Would be your operator。

Well I don't want to check for is is usually the identity， right？



![](img/60540582cab1dde6b733b6c1b0d4c6fb_128.png)

I thought it。So sure。And。是6。And or not。

![](img/60540582cab1dde6b733b6c1b0d4c6fb_130.png)

Can't。😔，All right， we can't do it。 Yeah， I thought end。



![](img/60540582cab1dde6b733b6c1b0d4c6fb_132.png)

Okay， you can't， I thought you could。My bad， I'm hallucinating here。

The double ampersand is lichenzeth a short circuit operator。 So if the first thing is false。

 it never evaluates the next thing。It works the same way， saves you some time here。

 sure that Andrew is a little silly here， but we can come back to those later I guess。

So too much salad， I don't have any other variables right now。And how about name equals。Yeah。Tranky。

Okay， this is our Chsky's limit。 So if you had too much salad and you're me。

 then we'll tell you Monelli。If you want to eat7 servings of salad。

 go for it I'm only going to tell you w， Elie if it's me right because I gotta war myself because I I get forgetful here so we can add things together if we want here。

 Now this should work， I think because I think name is Eric Chsky right So we'll say how many servings of salads。

 do 8 servings of salad here。

![](img/60540582cab1dde6b733b6c1b0d4c6fb_134.png)

![](img/60540582cab1dde6b733b6c1b0d4c6fb_135.png)

We get w Netly， like you we'd expect。 pretty exciting here。 That worked。 Now。

 comparing strings with equal signs。A little bit awkward， it generally works for us here。

 but it's not the preferred method for comparing strings， generally you want to say dot equals。Here。

 we going to say， hey， does this string equal another string here using the equals。Method。

 the cool thing about the equals method is you can give it other things here。

 you can give it these string comparison types right so if you care about casing great。

 we can deal with casing， your equal sign will deal with casing right uppercase letters aren't the same as lower case letters。

 but if I want a string comparison string comparison dot。Ordial ignore case。

 there's all sorts of these different ones here， I don't even remember which one is which。

 but if you want to ignore casing， the dot equals method will ignore casing for you。Now。

 if your name is uppercase E Eric or lowercase E Eric Chsky。

 it will still do the same thing for you here， So the equals method string equals method。中？

Ignore case。Super handy here because having to lowercase everything before comparing is a little bit tedious sometimes and we want to save time so if you're asking the user enter something。

 who knows if they entered uppercase lowercase， right？Just compare it with。Or ignorere case。

 I think it's oral。 There's another one here that ignores case。

 I forget exactly what all these ones are， but ignore case。Yeah。

 you can do ordinal invariant current culture and I don't even know what all these other ones are here。

 invariant culture。Culture sensitive sort rules。That means something。

We can go Google if we want here， an Ordinal is the basic。

 just use your general character sort thing here。

![](img/60540582cab1dde6b733b6c1b0d4c6fb_137.png)

对。Ans ors not。

![](img/60540582cab1dde6b733b6c1b0d4c6fb_139.png)

Good there， my goodness says 810 already， goodness and then conditional your turnernary operator right。

 question mark。Ifive something colon the other thing。Some people love these go for it。

 I generally don't like these things because they confuse me and I don't like to get confused very often so I go for it so score is greater than 70。

First I should zoom that in here， sorry， you passed， colon is the else you failed。

Failing a less than 70 is a little bit rough。 technically Ds are passing marks but you can't get too many Ds because your GP is too low to pass right iss that ring a bell for people I think you need to keep a 2。

0 to pass or graduate， but a D plus will get you through the class to the next one unless it has a specific prere of C or better for those sorts of things here and it's probably too late for all of you folks。

 but tell your friends if you take calculus at community college and transfer the credit C or better transfers and the GP doesn't transfer when you apply for internships your transcript you show them from you and Dearborn doesn't show the C's you got in math and they like hey。

 Ford says hey you have a35 or better great。Because4 is stupid， and if you don't have a 3。

5 or better， they won't look at your resume for an internship。

 even if it's the math class that you're not even going to do any math anyway。

Because they have to have some sort of filter here so tell your friends transfer your community college credit later。

 help out the next class behind you but transfer credit is fantastic。

 I also do work for OCC so I do get paid to teach classes there。Probably a little self serving there。

 but anyway， transfer credit is fantastic。All right。

 switches basically work the same way that you can switch off of something now switching。

 you can do more switching in C sharprk right so if you want to switch off of a string。

 we'll say I think we had last name right， we can say last name。



![](img/60540582cab1dde6b733b6c1b0d4c6fb_141.png)

Here。This way， right。 So we have case for Ternsky。Cohen。this is not the right syntax here Oh yeah。

 we can't fall that's fine， we can print。Your。My relative。and then break because switches use brakes。

 I will generally never use switches because I don't like takingping the word break。I don't know why。

 but generally don't do that and then you might have another case for， I don't know。

Maybe if you're a Smith。We council right line you are related to 2 billion people。

Here everyone is a Smith。Or something like that。 and then maybe we'll have our default case here。

Unknown relatives。Isn't it default， is it not？Where are you break。ness I should look it up。

 there we go， here here's our switch。It worked basically the same way。

 but you can switch off with strings now， which is fun。 You can switch off with vintagetegers。

 you can switch off the charges， you can switch off with whatever you want here。

 Those are lots of fun here。 if you like switches。

![](img/60540582cab1dde6b733b6c1b0d4c6fb_143.png)

That's fine。Okay， I think switches was good， should we take another break and then just like five minutes。

 it's been like another hour。It's up to you folks。All right vote for break。Vote for no break。

I got more for no break， so we'll just keep going here， sorry， you guys lost the vote。All right。

 switches great。A switch expression。Is a newer syntax thing and looks a little weird here。

 but you can avoid all the brake statements， which is why I hate switches if you use your switch expressions here。

 the underscore becomes your default here in this case。Sure。

 and you could sort of like I'm going to return a value here or assign something。

 it's sort of a almost like a ternary， but it's a switch with end number of cases here。

 think of it that way here you'll see some crazy stuff and that's fine。Yeah， loops， all right。

 loops are super easy。 do loops， Y loops， for loops the exact same thing They work the exact same way as they do。

 you can use brakes， you can use continues I don't like them but sure。

 but they work the same way as on C++ I don't think we you can to do anything interesting with loops。

 That's fine。 Ned loops or5 arrays。

![](img/60540582cab1dde6b733b6c1b0d4c6fb_145.png)

We get a couple extra pieces of syntax here when we deal with the arrays。嗯。

So if we want a bunch of scores， right， so its。Int array of scores。Equals new in sure。

 and I'm going to put five scores in here， why not？I could go through and set。

 look at the scores of zero， scores of one scores。 come on， scores。Scores of two， there we go。

It thinking about it here， come Vi studio。Scores3， and we can set all our scores like this right。

 using a ray based notation。 This is nothing new here。 scores of4。Great。

 now we can consult some values if you know what your five values are。

 you can save a little bit time here and we can have this is a int array faster scores using the array initializer in syntax。

I give it all the values in the set of cur races。here's the five values here。

 I don't have to deal anything with index notation yet， it sets it up with some values here。

 this is fun so we can have scores set up this way。And when you loop。

 right we can say for int index is0 again don't use I I as a terrible variable name and please when you do nested loop。

 don't use I and J because I get confused really easily because they look very similar here。

 know use a better variable name， please， So index is less than I can say faster scores do length here length is a property。

That you can use。Of an array。 you don't need to do any sort of arithmetic yourself。

 So length tells you how many items are in any array。 it's not a function call a method call。

 There's no parentheses here。 It's just dot length。 It's it's like essentially a constant property。

 I think is what it is yeah。This is a den here where you can add it。No。

 so a arrays fixed in size as well， just like in C++ so we'll look at some dynamic sizing things later like the vector。

 we've got those same sorts of things in C sharpp we can use if you like dynamic ones。

 which are great。So we can just I don't know， enter the value。W4 index。Index my dollar sign。Right。

 and then we can say my faster scores at index of the index variable will equal into that parse of my console。

Nope， console。read line。Readedline parentheses， come on， type ahead。き望？

So now we can go get a bunch of values back out， so I start them all zeros and I go add some values。

Sure， why not？But you using the length use。Aray variable link。

Property to loop these don't have to be constants which are nice when you pass rays to methods or functions you can go get this property back out。

 you don't have to pass constants around like we had to do in C++ they're just much nicer to use which is cool for each loop you did for each loops in C++ right there little enhanced read only loops essentially same sort of syntax in something in your array works the same way for us here。



![](img/60540582cab1dde6b733b6c1b0d4c6fb_147.png)

![](img/60540582cab1dde6b733b6c1b0d4c6fb_148.png)

So if we go on to print that out， we say for each。Wch。Means value in don faster scores， sure。

You can print out the value。Right。Goes one value at a time we don't need to use index notation。

 remember when you modify them， they won't stay modified this this is the read only sort of loop here because we're not actually accessing it where it exists in memory when we do this assignment to value we're assigning here。

 which is fun。

![](img/60540582cab1dde6b733b6c1b0d4c6fb_150.png)

All right， makingking arrays， experience notation， setting values， defaults。Lounds。Yeah。

 this will crash on us here right if a rate index out of bounds notation， if we say， hey。

 it want faster scores index of 10。

![](img/60540582cab1dde6b733b6c1b0d4c6fb_152.png)

Equals 10， this one won't work for， so if we don't have it the next time here。

 this one should crash pretty quick。

![](img/60540582cab1dde6b733b6c1b0d4c6fb_154.png)

1。1，1，1，1。 There we go。 Now crashes。 Index was outside the bounds of the array。



![](img/60540582cab1dde6b733b6c1b0d4c6fb_156.png)

Like you'd expect it will crash and won't let you do bad things with C++。

 you could get an index value that's out of bounds and a lot of times'll be likeHere's a garbage value。

I'd actually rather crash right if I try and do a bad thing to stop because worst things could happen if I get bad values then just stop running here。

 that sort of thing。Will hard trash。Inval indexes right that's why again。

 we liked vectors as well because vectors make sure we actually crashed if you try to get a bad index right they add a little bit of protection there。



![](img/60540582cab1dde6b733b6c1b0d4c6fb_158.png)

You can do this crazy indexing so if you want the。Last index of something you don't need to do length minus1。

 you can do carrot1。I don't know why， but there's shortcuts for everything here so you might see people do this sort of thing。

 you can do ranges， Rs are actually really fun。 you essentially take a slice of an array Hey。

 I want from zero to three give me those values I'm going to put in a different array or do something with a slice of those values here which is really fun The initializer is great。

more examples of the arrays loops， arrays of arrays， right two dimensional arrays。

 those sorts of things that work the same way here。 If you want to use your initializer syntax right。

 we're again saying， hey， here's the first one， here's the second one， here's the next one。

 I think that's all the same。All right， and then methods we're almost done。 This is chapter 13。

 we got to get to 14 and then talk about the assignment。 We'll make it by 845。It's going to be good。

 you are all very excited， I appreciate you hanging out still your troopers。



![](img/60540582cab1dde6b733b6c1b0d4c6fb_160.png)

， methods work basically the same way。 Now， without the top level statements here。

 I don't need threatening into numers。 I don't know why those probably got added at some point here。

 We can write our own methods here。If we have the one with。The explicit top level statements。

 instead of the implicit ones like we're working in here。You'd have to put them outside of Maine。

Just like good in C+， right， if you want to write other functions。

 you don't put functions inside of functions。 Now it gets weird here because。

Were technically already inside of a function。But if we start writing things that look like function。

 C plus C sharp is like， oh， this looks like a function。

 you don't want that inside of another function because that doesn't make any sense。

So we get a little bit of that magic happening as well for us so if I want a void print。

Something here。We don't need any arguments here perfectly fine。I'll council write mine， let me out。

Of here I can use my print something function。From the rest of my code over here。

You don't have to define functions at the top because when C sharpp compiles itself。

 it actually looks at the whole file。 And it's not stupid like， oh， I got to line 3。

 I didn't read the entire file yet。 I have no idea what this function is。 It's like， hey。

 I'm gonna to the entire file。 I'll find the function first。

 It does a little bit of indexing behind the scenes， which is nice。

 So we can print something If you're want to do this a bunch of times right now for int。

Scram is zero， Scream is less than five。 Sure， why not Scre plus plus， I love want to give me code。

Sre plus plus。We'll print something。And we can run that。If we want it， right， call functions ahead。

 We don't need to have function headers。 right， You just define they're all in line functions here。

 We don't need to separate things out。 The compiler does a bunch of cool things for us。

 And almost all the time， it's really good。😊，And we don't need to do any of those crazy optimizations where we have header files that don't compile if they haven't changed and we can link the things behind the scenes like we did with C++ to keep the object files around and don't recompile them to save us a few seconds here and there。

It's just gonna do it for us because it's really smart， which is fun。 So we can write functions。

 You can have functions at return values， right， Here's a string for， I don't know。 favorite color。

 Get favorite color。 Why not favorite。😊，Color。And right now I'm just going to return blue because it'll always be blue but that's easy。

 we don't even need to ask the user anything because I'm the user。So I can get their favorite color。

 And if I want to use that somewhere else here， I can do a console right line and say Eric's favorite color is。

 I will do our little interpolation。 And in the interpolation， I can call a function here。

 doesnn't have to be a variable。 You can interpolate functions that return things。

Right because this will give you back a string eventually I can take the string I got back and throw it in here。

 or if I' favorite number I could take an integer like you put things inside of things inside of things inside of things。

 it' fun。So we run that one。

![](img/60540582cab1dde6b733b6c1b0d4c6fb_162.png)

关个你。1，1，1， one， maybe out of here bunch。 Eric Sch Col is blue。 What we'd expect to have happen right。

 I think little surprise is I should write the new code at the top。

 I probably should have been committing stuff to for a while here。

 So I've got my programme so here's a commit。

![](img/60540582cab1dde6b733b6c1b0d4c6fb_164.png)

Why not。Well come in and push。That way we can look at at the very end of what it looks like when it's a little bit different。

哎。So functions great， if you want functions that take arguments easy enough to do here。

 so we'll call this one a void， say hello， and then string is name。

And then we can console the right line。Conunsil right line。什么？CW。Why is it not。Console。

 do right line， I my shortcut。Dollar sign。Hi there。没吗。Very exciting， you pass an argument。

 we've defined this as a parameter。Technically， they're different right when you give it a value。

 you're giving it an argument， when you define it in the function of parameter。

 most people don't care。 we call them the same thing a function arguments of parameters and a big deal here。

 But now I can also like say hello。I can give it my name， say hello。

 give my variable for name and life is good。Okay， now。When you have variables with the same name。

 weird stuff happens， right so I have this name variable。

From up above here that I called name way up here at line 9。

 right I also now have a function that takes an argument for name here and I'm printing name。

This name is the parameter name， not the variable name that's up above。

 So when you deal with scope and the resolution of variables。

 right we're looking at the smallest scope first。So it will look in the function for something with that name first。

 if it doesn't find it there， then it will look outside to find the next variable works the same way。

 right， So if you use the same name for things。It doesn't matter。

 right it's going to use the argument we gave it here， maybe we should be okay doing that here。

All right， so we can do one of the take values now the other cool thing。

 did you guys do default arguments and C++？No，m pretty sure we do those。

It's a little late to remember all the things we do in in C is 200 this point right now。

 But you can say if you don't want to give me a name， right。

 the probably the common way you've seen of doing this is we'll have another method called say hello that takes no arguments。

 And to do this one， we'll call they say hello method given no name。We can overload our methods。

Here with different lists of parameters now。This is a little bit confused here。

 that's okay because we don't do it this way in C sharpp。

 you might have seen that you could do it this way in C+ plus So in C sharpp。

 instead of doing all that extra work， we can just say， hey the default value for name is no name。

When I define a variable， I can give it a default value if you want to give it a name。

 we give it a name if we don't want to give it a name。

 we can call essentially the overloaded version of that function that takes no arguments here。

So instead of having to do a bunch of overloading here。Overloading。we can use defaults。

Now the weird thing that happens here is if you want to use defaults and you have lots of variables the order really matters right typically when we call and we give arguments to functions。

 they go in order right it's based on the position their positional arguments。

 the first thing is the first thing， the second thing is the second thing the third thing the third thing so if you want a add three numbers together because why not so in first in second and in third here。

If want to add three numbers， and we'll just console right。Right line， first plus second plus third。

Super exciting arimetic here， I can't give first to default without giving defaults to second and third。

Because how would the compiler know that you didn't want to give a value to first。

 but you wanted the value for second and third？What if you really wanted to give a value to first and second。

 but not third so positional default arguments have to go at the end of the list here。

First might be required， I mean then maybe second could be equal to0 and maybe third equals 0 here。

 So the default arguments。F fail use。To be the last ones。

The last ones in your list because it's all based on if I give it one value， it's first。

 if I give it two values， it's first and second， if I give it three values， it's first， second。

 third。Because that's the way it matches them by position here， we do these things here。

 we have three numbers。

![](img/60540582cab1dde6b733b6c1b0d4c6fb_166.png)

So you can do those， let's see our。妈。Expression bodied methods are super fun here。

They don't make a whole lot of sense until we start doing stuff with classes here。

 but you can do an expression bodied method。To say I want to save a little bit of typing here。

 so the idea with that whereas the example here， I just want to copy paste because we're running low one time。

Returns， yeah， that's fine， overloading， fine。Expressions here， here we go。

 so we can replace this code here。

![](img/60540582cab1dde6b733b6c1b0d4c6fb_168.png)

Three numbers， let's say with expression。So instead of giving it。This thing here。

 we give it an arrow。I don't know why someone came up with this， it's okay。

 me me just enter down a little bit here and we'll sit kind this gracious we'll say。First。

 plus second， plus third。So a lot of this is like the essentially the implicit， oh this is a voice。

 right， this is an interior here。So it's implicitly giving you the curly braces and saying I'll return this value so if it's just a straight expression。

 here's like a one liner， essentially you can do it as a one liner without curly braces。

 save a little of time， we'll do a lot of this later on with the more advanced code you'll see these expression backed methods。

The fancy and fun does the exact same thing if you use the curly braces and sayRe all them together here。

Does the same table will make the same here instead of printing will return。Here we go。对。

Does the same thing as this one here。 It just looks a little different。 That's all here。

 maybe maybe we'll narrow that one down or enter that one down a little bit again too。

 so white space is hard。

![](img/60540582cab1dde6b733b6c1b0d4c6fb_170.png)

You might submit me expression bodied methods here sort fun recursion again works the same way right we can wait on memory manage。

 we don't have to do that right now were to get to the design we've got 15 minutes here I promised you a game this is one of the favorite games we play here in America this is pay your taxes right or go to jail。



![](img/60540582cab1dde6b733b6c1b0d4c6fb_172.png)

You have to guess the amount of money you owe the IRS， otherwise you go to jail。

Now they give you a formula for it。😡，So you don't really have to guess， guess here。

 but we have to follow the formula and get the right number and give them the right amount of money。

 otherwise we go to jail， this is a very popular game here in the States and the tax return companies make a lot of money off of this game because people are scared of going to federal prison for cheat the IRS。

It's just probably pretty reasonable here， right no one wants to do that sort of thing here。

 so what we're going to do is we're going to build a federal income tax calculator。



![](img/60540582cab1dde6b733b6c1b0d4c6fb_174.png)

To help you win the game by paying the right amount of taxes and not going to jail。

 that's how you win， essentially you don't go to jail。When you're rich， you don't go to jail anyway。

 so that's how you win too， right？Even if you don't pay your taxes because your tax department and your tax lawyers and your I don't know what they call these people nowadays tell you so a fun fact here。

 tax avoidance， perfectly legal， celebrated， we think people who do tax avoidance are amazing people and we celebrate them because we're weird tax evasion is illegal and you go to jail for So avoidance is I'm following the letter of the law exactly and hiding as much as I can in all these different things that we have special laws for because lobbyists work for rich people and we write special laws for rich people。

You can do tax avoidance。Fantastic and we're like， hey， you paid no taxes， good job。

 you must be really smart even with your millions of dollars。Okay。Sure， that's weird。

 but tax evasion is not following the letter of the law and not paying the right amount of taxes now you go to jail。

So contact there。 So there's this website here。 My goodness， it is。Tax brackets。Money chip。

 I get money chip。There is。So this one is probably the best explanation of how taxes work。

This is the weirdest thing， and I'm going to tell you a story about a student I' not going to tell you his name here。

 but I spent I like this assignment here because it's a practical game we can play here。

 everyone pays taxes who works， which will probably be all of you I assume because you want to go to school to make a lot of money here。

He told me his dad is a software engineer and it doesn't work this way。I emailed him the IRS file。

 here's the code from the IRS， I've never heard back from the kid。Never talk to me again。

So don't tell me your daddy said I'm wrong， please。It's just embarrassing for you。

I'm not always right。This one I know how it works at least okay so for tax brackets。

 the way our tax system works is a progressive tax system for the way it's supposed to work this is only for earned income。

 not capital gains again because rich people get to lobby to write tax code special for them so capital gains are taxed differently at lower rates than your earned income here which most of us have earned income because we don't have capital money we've invested to get capital gains。

Or you're not an executive who gets paid with capital stuff so you don't actually have a salary or you just get a bunch of stock。

 sorry。This stuff is。Notuts， apologies anyway， so as you earn your income。

 the more you earn the higher percentage you pay in taxes on it。

 but it's progressive so if you earn $50，000，You would say you're in the 22% tax bracket。

 that does not mean you paid $22% of $50000， right。

 Any and everybody pays 10% of their first $11000 they earn。After deductions。

 which standard deductions is a whole other thing。 We'll get to that Dory。

 So you pay 10% of every dollar。 Now， when your employer withholds taxes out of your paycheck。

 because we don't want people to have to write their own checks to the IRS because they get upset seeing how much money they have to pay all the time。

 We make employers do it for you。 And you just never see the money。 You're like， hey。

 I never noticed I pay taxes。 I just don't make a lot of money。 And no one looks at their pay stubs。

 anyway， they will estimate the amount of taxes you will owe because they say you're probably going make this much money in the year。

 They don't take 10 cents of every dollar out of the first $11000 you make， they say， hey。

 you make $50000 a year。 I'm going put it through my formula here。

 This will be 10% of 1100012% of every dollar between 1100040444725。 So that works out to be。

These numbers are wrong here， but the top of the bracket minus the start of the bracket times the percentage。

You already paid 10% on the first 11，00， you're not taxed again on that 11，000。

 you're taxed on the difference between $44，0，11，000 youre 33 some odd，000， right？So you pay 12% of。

44725， minus 11，000。You'll pay $4，047 that is the most amount of money you will ever pay at the 12% rate。

If you earned more than $44725 in adjusted gross income。

 thanks to the standard deduction or itemized deductions， if you have a lot of itemized deductions。

 again， things like owning a house gives you an itemized deduction if you have a mortgage because the federal government likes to use tax policy to incentivize certain behaviors and homeowner。

 if you have enough money to buy a home， you get tax advantages for doing that。

 because if you're poor， you're screwed。Anyway， so tax rates right， you don't pay the full amount。

 you pay at that bracket level of that， so if you land somewhere in the middle， land somewhere at 50。

000， you take 50，000 minus44，725。50，000 minus 44，725。You earned $5275 at the 22% bracket。 Now。

 you multiply that by 。22。 You'll pay $1160 in income tax at that bracket level， right。

 We add that together with the。4047 here right and we add that together with 10% of $11。

000 is 1100 right so if you earn $50，000 in adjusted gross income after deductions。

 you will pay $6307 in taxes right that number divided by 50000 is an effective rate of 12。65%。

This is why when they talk about some CEOes pay less in taxes than their secretary。

 because they look at their effective tax rate， right， Most CEOes don't make a lot of salary。

 They make most of their money in capital gains because they can do that to game the system and they pay less money in capital gains tax thanks to crazy laws that people rope and lobbied for。

 right？ So even if someone makes a million， They're not paying 37% of a million。

So no one will ever be at the 37% effective tax rate。

Because they've paid lower amounts at their lower income， even if you make a billion dollars。

 like when Eli must pays taxes， he doesn't pay 300% of all of it。 It gets pretty close。

 but it allows its capital gains and all that other nonsense。 So it's much lower。

 But if you had a big salary。That sort of thing。 So we calculate these things based on the bracket that it's earned in。

 okay。So what we're going to do we're going to ask the user to hey enter the value from your W2 at the end of the year you're get a W2 from your employer that has already been sent to the IRS because IRS knows how much you should owe taxes you just have to guess and figure it out yourself。

It's a fun game， right？Yeah， why not。 So you'll ask the user， hey。

 enter the value from your W2 and we're gonna loop and let them enter multiple of them because we all have to work multiple jobs to feed ourselves because we don't make enough money at a single job anymore。

 So you might have three or four different W2s。 So I'm just gonna keep entering values until I'm done。

 So some sort of loop that lets you enter values until you're done。

 You might have heard of like sententinel values or maybe ask them how many W2s do you have and enter a number and you loop that fixed number of times。

 whatever approach you like， go for it。 I should be putting this in canvas as I go here。

 I'm sorry let me do this。I'm going to write all this down here。

This is Project zero you're a normal person， you start counting at zero， right？Yeah。

 we're programmers， we're normal， normal， normal people。give me one second。

 I' got to give you a link here for GitHub， so this link will give you a new GitHub repository that is private here。

 works really well since C 297 winter。2024。Al right， skip。There's one set for that link。

New assignment。So this is CIS 287， winter 2024。Project zero。And。I have a template here。

 This is my C++ template。 It's not actually C++。 It's gett the idea with a source control tool is you only want to put source code in there。

 you don't want to put executables in there because executables change every time you build it And if you can build it。

 you don't need it in there because you can go click the build button So there's a special file called get ignore in these repositories let's say don't add this kind of file to my repository。

 it's just junk at this point because I don't need it。

 So all these things like in the bin and debug directories and release directories and object directories。

 it ignores So using the template gives you this ignore。

 if you make your own repository don't have it ignore when you go to add a bunch of stuff you' like here's your executable。

 here's your object file， Here's your release files。

 here's your DLL files and you're like I do have all this stuff。



![](img/60540582cab1dde6b733b6c1b0d4c6fb_176.png)

![](img/60540582cab1dde6b733b6c1b0d4c6fb_177.png)

All we really care about is the code。So here's our link for the assignment here so when you click this link。

 it will ask you。Mary hit that open here this please。Smith， the euro。To your repository。

So all you're going to give me when you click this link here。

 it's going to bring you up a website and say， hey， do you want to accept the assignment。

 The very first time I might say do you want to authorize Github classrooms to use your Gitthub account。

 Yes， the first time saying yes， and accept。And then it says it'll take a few minutes。

 It takes like two seconds。 You can refresh the page。 Now you get a URL。

 This is the private repository created for you that I have access to and you have access to。

 Please use this one。 Don't go make your own。Right，If you make it private。

 you'll have to go add me and that's a bunch of extra work。 If you make it public。

 people will cheat off of you， and then you'll fail and you'll be sad。 So just click the link。

 It makes a repository for you。 So get a copy of it on your computer。

 you need the Github desktop client and you click on code， open the Gitthub desktop。

 If it's not download it， it'll say， please download。 If it is downloaded， it'll say， okay， great。

 Do you want to clone this repository。

![](img/60540582cab1dde6b733b6c1b0d4c6fb_179.png)

This is the step to get a copy of that folder on your computer， it's just a folder。

 so it's going to make a folder named CIS 297， Winter 2024， Project 0 your username here。

So mine goes in documents， GitHub， I don't care if it's in your OneD。

 I don't if it's on your H drive， I don't care if it's on a flash， wherever you want to put it。

 go for it say clone。Now I've got a copy of that folder so I can say show an Explorr。

 I' can go copy my path here， and I'm going to make a new project in Vi Studio in that folder。



![](img/60540582cab1dde6b733b6c1b0d4c6fb_181.png)

If you make something in that folder， it will show up in GitHub， and Gitthub will say， hey。

 I see something here， so change your path to the thing you just copied。

Right if you see Cs 297 winner 2024， project0 dash your username， you got the right one。 Okay。

 life should be pretty good， so here's project 0。We'll go next， and create。

Now the Gi client will say， hey， I see some new stuff， I see a CS file， project file solution file。

 I got it in the right spot if you don't see anything here， you didn't put it in the right folder。

That's how you know， You can always go move it later。

 You can cut and paste things into this folder if you want， That's fine。

 Visual Studio likes to put stuff in like a repos folder in your documents repos folder。

You just have to go move it， it's not hard in visual Studio studio。

 you can right click on it and say show an explorer。And it will show you where it is。 From here。

 you can go cut and paste out if you want here。 it's in the right folder already。 So life is good。



![](img/60540582cab1dde6b733b6c1b0d4c6fb_183.png)

Allい。So all you're gonna to do is turn in the URL else when you're done。

 here's the URL you should see your code here， I haven't committed anything yet so there's no code yet right but if you see your code on Github co I can see your code on github。

 co it works out pretty well assuming you've used the right link and it has Chsky in it if your link doesn't have Chsky in it you probably have the wrong repository because it's not in my organization that's all and this part will be the last 10 minutes of the video if you want to go back and watch this last 10 minutes again it's okay。



![](img/60540582cab1dde6b733b6c1b0d4c6fb_185.png)

It's not bad。For this part， the Gitthub part， We to work together。 You're not touching code， right。

 You're just moving code around， putting in places， talk to each other about it。

 help each other out screen share， go for it， I don't care。

 just don't write the code together that that sort of thing。



![](img/60540582cab1dde6b733b6c1b0d4c6fb_187.png)

So create a tax avoidance。Game。That helps the user。

Calculates the minimum amount of taxes owed for 2023。



![](img/60540582cab1dde6b733b6c1b0d4c6fb_189.png)

Okay， I'll link this one here。 This site's easier。 The IRS website is weird when it looks at I tax brackets。

 it doesn't make as much sense here。 And that's why I don't give you the IRS link。



![](img/60540582cab1dde6b733b6c1b0d4c6fb_191.png)

Like it's like all the way hidden down here， why， wow， I think even a big nose。

 the IRS website like sucks for this。Where I。gov， here's the newsroom。Here you go。Yeah。

 this is this is useful， right so use the money chipite， it's just life is easier here okay。

So we're going to ask the user to enter X number of W2 incomes。Right that idea。

 En them until you're done or tell me how many W2s you have， total them up， right。

 and then calculate。G income。All of the WfuU incomes added together is your gross income。Roson come。

So of W2。Incomes we're not even pretending to deal with 1099 incomes if you're a contractor where you have to pay extra social Security tax。

 which is separate from income tax， by the way， the whole other thing here we got lots of different taxes。

 not just income tax either so gross income then we're gonna to ask the user to enter deductions until they are done again X number or just keep entering them for deductions that's things like donations to charities 5013 registered nonprofits if you give them money you can deduct that off of the taxes that you've owed because the federal government says hey 5013 nonprofits do good things for people we should incentivize giving to them because that's a more efficient way than making the government give money to nonprofits to do social service sort of things so every donation you have to a 5013 you can essentially deduct here and if you get enough itemized deductions it's more than your standard deduction and you pay less taxes。

Thankfully the standard deduction is pretty big， so for all of you folks well bet you're using the standard deduction because it's like 12。

000 or something like that。Right， standard。Production。Tduction， come on。What is it $13850。

 So the first $13850 of earned income that you have on W2s， you can deduct right away。 again。

 the tax system is progressive on purpose。 So this makes it a little bit easier to be poor and not pay taxes So no one pays taxes on the first $13850 worth of income。

 So if you don't make very much money。 you pay nothing in income tax。

 You'll still pay Social security tax， still pay Medicare tax。

 still pay state taxes although other sorts of good stuff。

 still pay property taxes if you own property， still pay sales tax on things。

 all the other nonsense stuff。 I sound a little bit libertarian， I apologize。It's okay。

 I'm not crazy。Probably anyway， so the standard deduction， so if you're itemized deductions。

If the itemized。Proedductions are greater than the standard。Proedduction， use that value。

 otherwise use the standard。这点吃。13850 I don't know why to put that in quote， so that's weird。

And again this is for individual taxes here， there are other brackets for married taxes there's actually a marriage penalty at some point these numbers are doubled and at some point they're not doubled so if you and your spouse both work and you make a lot of money here somewhere in this range or so it's no longer doubled right if I remember right so。

231000 to yeah， so 231000 is double here。 but if you make more than 6，3，9。

3 combined with your income， you start getting into the 37% bracket earlier。 Now。

 I'm sure you feel bad for people making $700000 a year combined income。But again。

 it feels weird that it's a penalty for people who are married filing their Texas together because they both have really good paying jobs rather than two single people not having to pay like if it was two different single people filing singularly。

 they'd be over a million dollars worth of income before they hit the 37% bracket。It's weird。

 tax policy is insane and that's why there's a whole industry around it here。Okay。

 so we do that and then we calculate the amount of taxes owed at each bracket。So tell me taxes owed。

That's the 10% bracket， tell me the taxes owed。I have the 12% bracket and on and on and on。

 don't tell me the total， I want to know each individual bracket amount because we're going to break this out and be really explicit and throw it in someone's face if this is't much you paid。

Right， because we get to do that。 It's our fun game here， right， then we're going to also display。

Total taxes owed。And then we'll display total taxes。As percentage of adjusted gross income。

 so I sorry I missed that step here so adjusted。Gross income is equal to your gross income。

Minus your deductions。喂。So if you made 13150 or less you pay nothing。

 we'll tell you you owe $0 or$10%，$0， $2%，$0 at $0 at 0 if you made $10 million。

 you take off $13000 of that unless you're itemizing and have more and you're itemized。

 you paid a lot of every bracket the max at every bracket and then the X amount of money left at the big one the 37% bracket here So let's percentage of adjusted gross income and then we'll also display the total taxes as percentage of gross income So without the deductions。

 what percentages of all the income you earned before that because these numbers are all different and they're all fun and people will use them in different ways when they write news articles about how much money people paid in taxes and they won't tell you very much very explicitly。

 hey， I'm using this particular number because it makes my news story look better。I am crazy。

 I apologize， but here's your fun game， your very first one you get to write， okay？

This will probably take half an hour here。 It's not hard。 It's just a quick little formula。

 Take the number of amount of money that you have。 go by bracket by bracket by bracket。 right。

 If you made more than this， you pay 35% of the difference。

 If you made somewhere in between this one， you pay 35% of that。

 If you made somewhere in between here，32%， right， If you work your way from top down。

life is really easy because if you made more than 11000 you paid the max for that bracket。

 If you made more than 400， you paid the 12% of that bracket。

 If you made more than 95000 you paid the X of it。 So it's just a bunch of e elses。

It's all it is here。 When I do it， it's probably 30 lines of code or so we're done。 It's not bad。

 two little prompts for income， two little loops for income， one for deductions。

 one to calculate total。 I just go if else through each bracket here。 Here's the top of the bracket。

 Here's the bottom of the bracket and we're done。 If you're spending a lot of time on this stop It's not worth it this is just an exercise was to use some C sharpp code here。

 Use a little bit different syntax， do some prompts We're dealing with the arithmetics。

 We have to do conversions use the par stuff。 go from there I'm sorry I ran over My apologies。

 If you got questions， let me know。Again， it's not worth a lot of points and if you don't get it all done。

 it's really not the end of the world because later projects are worth more。

 this is like 10 points total for doing this sort of thing。 don't sweat it Okay next week y。



![](img/60540582cab1dde6b733b6c1b0d4c6fb_193.png)

This is the only one we'll have a single week core。

