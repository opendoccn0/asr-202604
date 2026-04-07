# 【全集】密歇根大学-基于C++编程的数据结构-中英字幕-1080P-p10-Lecture-10---递归-part1--BV1KfNFzrEtd_p10-

Alrighty well happy Thursday so we've got a little bit of stuff to go through here so let me pull up the syllabus again here so we got percursion we've got our next project we ran out of time on Tuesday to talk about it。



![](img/07ec375cf74861e50d36851d48130898_1.png)

And then talk about next week， so there's not actually a lot of stuff when it comes to templates that we have to talk about。

The template topic is big， but if you like look at the Zybooks because everybody's reading a ahead。

 right？It's okay I get it there's only two sections。

 so I think we can push some of recursion to Tuesday because recursion is a bit of a big topic and jam get in all today might not be all that great and then Tuesday we can do a lab on recursion。

😊，And then we can kind of bump the template stuff a little bit to the lab on the 11th I think thatll work out pretty well。

It's okay we'll make it work here and then we got the midterm coming up still after break you know the middle of March we're not there yet and we still have snow everywhere so we'll talk about recursion。

 we'll talk about the project to get started。 we'll hit recursion more next week and then we'll finish up templates we can probably start templates on Tuesday I don't know if it's gonna to take the rest of the time to talk about recursion but I want to show you a couple of cool recursion topics and we'll do some more advanced stuff and we'll practice in lab have some fun with it here before we get into templates so it should go pretty well and I think then we're still on track for 313 and 327s we got almost a whole months for the final project I think we're off by like two days if you want to on Tuesday I'll give it you on Tuesday but。

I doubt people will start early can I be honest I think I'll have some specific requirements it' will have to take you so much time out to show me work on so many days here。

 but I think it'll work out well with you know minus two days there so it should be pretty good so we're going to talk about recursion ideally you would have talked about this。

😊。

![](img/07ec375cf74861e50d36851d48130898_3.png)

A little bit in 150。 If you didn't touch it at all， that's okay。

 but hopefully you looked at it a quick little bit here。

 So the really quick basic definition of recursion is a function that calls itself。 That's it。

So at some point， this function calls itself and calls itself and it has to know when to stop so when we talk about recursion。

In order to know if we could solve the problem with recursion we have to be able to identify two things。

 you have to be able to identify if there's a base case。

 that's our technical term for the problem is solved。

 I know the answer there's no more recursion that has to happen that's our base case so you have to know when it's simple enough to solve。

Seems kind of straightforward， but again that can be a little complex in practice。

 but we'll look at a couple examples where we could define that and then the second piece which is the harder piece is can you take a problem that's not solved a complex problem and make it one step closer to the solution can you approach the base case here？

if we can do those two things， then it might be possible to solve with recursion Now recursion is cool and it's very useful for a limited set of things here。

 it's not a nail we're going to use for every single problem。 It's a very specialty kind of tool。

 But for those problems it's amazing。 So if you just imagine your file structure real quick Like if I go open this up here。

 open my folder and file explorer。😊，If I want to yeah， yes。Okay I didn't plug in oh man， okay。

 thank you， it's on the recording at least but yeah did not plug in the HDmic or because I'm stupid。

 thank you。She。Let's try this。Hey there we go， Okay。

 so my folder right if I wanted to write a program that said how many files are in this folder and it's subfolders。

是。Well， to do that， we have to look in the folder and find if there's a subfolder。

 look in that sub folderer， if there's a sub folder， look in that sub folder。

 if there's a sub folder， look in that sub folderer， there's a sub folder， look in that sub folderer。

Because we don't know how deep this is going to go。

 You can go folder after folder after folder after folder after。

 you can go nuts right like my path here is already one，2，3，4，5。

6 folders long now seven folders long right Sure， that's seven。

 not too bad here but recursion makes this easy because I don't need to know ahead of time I just keep on repeating。

If it's a folder。Open it and look for files， if you find a folder， open it and look for files。

 if you find a folder， open like the exact same process over and over and over again。

 eventually the base case is there's no more folders。

Right eventually someone got tired of saying new folder， new folder， new folder。

 new folder new folder right and we'll have run out I don't know how long it's going to take but that's a very easy thing that's solvable with recursion that is much harder to do without recursion because how do you keep a list of all you can keep a list of all the folders and then you have to like add stuff that you find inside of that one and you can do it is just much harder so recursion is a easy way to tackle some problems and our focus for this class is going be backtracking there's other kinds of recursion that are not just backtracking but backtracking is the focus it's a very practical。

 easy example for us to look at here for recursion but for the first one here we can have countdown。

Count down this is a pretty classic example here that takes an inch for I don't know number here so the first thing I want to do is identify a base case。

 So if number is zero。Then we're going to see how blaststock。And in that line， okay。

 if it's not zero， then we're going to see out the number。And then we're in a recurt。

 we're going to call cow down。Given the number， minus1。

and now it might make sense and I'm going to think about it now because I've done this before。

 but if you give this a negative number， are we ever going to reach our base case？No。

 we'll just run forever and that's not what we want here I think it actually crashes on us if I remember right here so we call countdown。

A like negative one here。I think eventually a crash is， let me try to count count， oh my goodness。

 count down， there we go。Think about crash on us， build errors， oh， oh， countdown us return on， oh。

 it's not an in function here it' a avoid void function， that's my bad。There we go。There we go， hey。

 Amy broke stack overflow， Have you heard that word before。

 stack overflow feel like a website named stack overflow。

might be named after something who knew so yeah we broke it we have too much recursion and the computer can't handle it when we start talking about memory in the stack and memory on the heap right we're limited to what we can put in the stack and every time we call this function here we have this is my call stack here right every call to a function goes on your call stack。

It's in the stack here so C++ has to track this your operating system has to track this here so it knows hey this one here。

 this one here， this one here， this one here and each one of these you can look at what the number was hey right now it's 1368 and this one here。

 the number was 1361 and this one here was 1327 so it has 1300 something functioning calls on the stack and eventually it overflow we ran out of memory in the stack we broke it so just be careful here so like less than or equal to0 might make some sense here or you can even add a check and throw an exception like if you give me a negative number tell me how'm stupid you can't count down from negatives sure we know you can but you're just gonna confuse people that sort of thing so but if we do it the right way we get10 here we'll see。

Oh my goodness， we broke it， what did I do wrong here？Oh this should have been an else block here。

 I was doing this and then doing this again right sorry， that should be else。😊。

If we reach the base case we're done， if we don't reach the base case then recurse here just I did that on purpose to show you right obviously okay 109765431 blast off fantastic so if I put a breakpoint here we can see again the calls on the call stack so i'll see hey there's 10 calls here to countdown at this point it was10 at this point it was six at this point it was two。



![](img/07ec375cf74861e50d36851d48130898_5.png)

![](img/07ec375cf74861e50d36851d48130898_6.png)

Right， Sue。😊，What is happening in memory is the values。Are being tracked here。

 So there's a memory cost to using recursion because every time you add a function call that has to get tracked。

 you have to know what line you're on and what the value of all those variables were。

 There's a little of a memory cost。 So this would be much better here as just an iterative function Thats just a loop right much more memory efficient to just make this a loop here。

 So this is countdown iterative。That takes an number。And we can just say four inch， I don't know。

 currents equals number。Current is greater than or equal to zero current。

Minus minus you guys ever do minus minus loops， I feel like they're not as common， but yeah。

 and all we do is see out the number。And then line， actually this should be greater than zero。

 right and then at the end， once that loop is done， we can see how blast off。

Let's copy that line here because I'm lazy。Right this is much more memory efficient because I don't have to have 10 function calls on the call stack tracking 10 different integers now for 10 integers no one cares but as you can see eventually your stack overflows and you break and it just game over so we do want to be a little bit careful with that。

This is a pretty basic one here did you guys look at Fibonacci and 150 Okay Fibonacci is one of my favorite number sequences because I'm weird like that here so this is fib because I don't remember how to spell Fibonacci here of the n term。

So Fibonacci is very easily defined here， Fibonacci sequence， here we go。

Let's find our Wikipedia page for Fibonacci。

![](img/07ec375cf74861e50d36851d48130898_8.png)

Brerick。It says if n is 0， the value is 0， if n is one。

 the value is 1 for anything other than 0 and1， the value of n is the value of n minus1 plus a value of n -2。

Here's my base case， here's my recursive case right I can approach the base case eventually and will hit zero or1 guaranteed right so I can say hey。

 if my n is equal to zero。

![](img/07ec375cf74861e50d36851d48130898_10.png)

Turn zero here Now you can actually get Q here and you could say or n equals1 or turn n I think that's cute here right。

 because if it's zero and you get back zero if it's one， you get back one。

I think it' clever rather than having two ifs here。Sure I don't know， I thought it was fun here。

 that's my base case， right？Face case。If it's not that， return fi of n minus 1 plus fi of n minus 2。

Mathematical definition， boom， done。We have theac we've solved it good news the problem here is though you know for inch number won't give this zero。

Ner is less than let's go to like。45 or so here。 number plus plus。Let's see out the。

 this is the number。And right zero first T is probably the wrong value here but i'm too lazy to fix it here right and then there'll be fib of events I'm sorry Fb of number sorry there we go。



![](img/07ec375cf74861e50d36851d48130898_12.png)

Okay， so we'll get zero and one and two and three and four and as we go now we're going to see what the problem is real fast here。

Again， forgive the DH， I feel really dumb now， but that's okay。

It went really quick and now' starting to slow down， I'm at 267 million。

it's really slow here now it's not using a whole lot of memory right we're pretty level it's not using a lot here it's not like it's eating memory we don't have a memory leak here。

 but it's slow。😡，Because what it's literally doing is when you ask for FIBA 40 or' 44 we were at right。

 it says， okay， well， what'sIA 43 plus FIBA 42。

![](img/07ec375cf74861e50d36851d48130898_14.png)

Fhiibbo 42 says， okay， well， let's Fi 41 plus Fi 40。 Fibo 41 says what's Fi 40 plus Fi foot 39。

 The only number we ever add up is one。So you have literally 444 million ones that the computer has just added。

Right， because it was one plus one plus one plus one plus one plus one plus one plus one。

 this is terribly inefficient， so I'm going to call this one badfib here。How about。

 this is bad thing。Okay so just because we can do this with recursion doesn't mean we should。

RightThere are better ways to do things。 So one of the ways to do this better here， this is better。

Procursive Fb that takes an in is to use what's known as a helper function。

So I don't want someone to give me more information than they need to。

 but what I want to track is what the previous value was and what the current value is right if I know those two things I can add well instead of adding one 50 million times or four or 500 million times whatever happens to be so you can write a helper function that is recursive here so you still get the base case here。

But then otherwise we get the helper case we're going to return my this is my and this is I don't usually make it like a private function if you're trying to hide this sort of thinking we don't want people calling this one directly because the helper persive。

Tib， that takes an in end an in for current end。An in for previous and an in for current Okay。

 so you can say， hey， if my n is equal to I'm sorry， the current in。Thank you。

Current n is equal to the n that I want here。I can return current。I got there。 Here's my base case。

 So this one now has a base case。I've counted up to the correct value here so we probably actually let me reverse this order here because it's going to bother me here So hey I'm currently at number three。

 I want to get to three great well here's your answer if we didn't then。

I need to recurse otherwise then I'm going to return my helper recursive fib of current n plus one right go to the next one here and stays the same the previous is now the current。

And the current value is now the previous plus the current。We do a little bit of arithmetic。

Go to the next one here here's the sum of the previous two right some of the previous two some of the previous two some of the previous two so eventually now my better recursive fib here will either hit the base case or return the helper Fb now with this one my current n is going to be I'm at。

One right the an is still the n， the previous is zero and the current is one right it is not zero it's not one if I wanted to get the end of two right well then it has to make sure I add it has to make sure it runs at least once right so you don't want someone to have to call this and tell you hey。

 you're starting at one here zero but that's just not friendly that's not a helpful application you want to make your functions nice and easy to use right hide away all the details that abstraction idea so when to make this nice and helpful So this way I can use and it's not a bad Fb I can use better refer a Fb here and this one now actually runs fast。



![](img/07ec375cf74861e50d36851d48130898_16.png)

Well， when we get our answers like that。 not hard to add up。 The computers really good at that。

 It's really slow at adding 1700 million times。Right。

 so but if we've done this right all we really did was a loop right all it's doing and they call it this tail recursion essentially we're just replaced a loop with recursion so it's less efficient so you can do an iterative。



![](img/07ec375cf74861e50d36851d48130898_18.png)

F that Hs an end here。And essentially we do this same logic here。

 but we're going to loop so we're going to say。And our base case is still the same right this we know the answer here otherwise now my current current equals one。

 I'm sorry in current n is one and previous zero and current equals one and while my current n。

Its less than the n。Let's go take now previous will equal current， but I can't do that yet。

 right so I need to say hey evidence for next is my previous plus my current right then I can say my previous equals the current。

Choose。Previous， previous， my goodness equals the current。

And current equals the next and then current n plus plus。So figure out what the next value is。

 add them up and go。Why is this one not blue， it should be blue。

 that's weird right eventually when we're done， we're going to return current right right？

And I just thought make sense so now this one it works it's not going to look any different here。

 but this is going to be slightly faster they don't have what 40 recursive calls on the call stack right that I have to track here I just have one loop as I go and I should get the same values right11235813213455。



![](img/07ec375cf74861e50d36851d48130898_20.png)

![](img/07ec375cf74861e50d36851d48130898_21.png)

Maybe nine that sounds right yeah so we're examining for the better I'll bring it in macro。唔错。

So it's just saying here's my base case，01 I know otherwise start using this helper one that needs more information because it's not friendly for someone so I know hey starting at one。

 your current values is one， your previous value zero you count up from here in this loop where it's going to be saying okay and goes up by one right so it's recursing until my current n equals n I'm going keep on recursing up so that's where the recursion happens here so this one's technically not recursive it's helper function is recursive right so it's not recursive itself。

That's how her function is。Right so but because it's doing a helper function that is recursive。

 we will still consider this function recursive again ideally you like hide this as a private function here。

Yeah。But this is the one that actually work Yeah， this is this is the one that does it fast right but again。

 it's the same as a loop here。 Now this is what three lines of code four。

 five lines of code versus what is this like 10 lines of code Sure we wrote less code。Yeahay。

 party for us。 I don't know。 Like if you're into that sort of thing， go for it， whatever。

So that's a quick definition of recursion here， there's a quick way of looking at it here so we've got the countdown example。

 we got the feacci example now just because you can solve over recursion doesn't mean you should。

These are bad ways to use recursion because it doesn't need it it's just a loop that's nice and easy here there's a really famous problem called the Tower of Hanoi。



![](img/07ec375cf74861e50d36851d48130898_23.png)

This is animation here so the deal with the Tower of Hanoi is you have these disks that you have to get from one peg to another pe we're going to do three pegs here no get solution there we go so I don't I must do five five is probably easier here so get get there we go so with five discs you want to move them from this peg to this peg but the rule is you can't put a bigger disk on top of a smaller disk。

So to do this， well it's really hard to move five disks。

 but you know it's easier than moving five disks， moving four disks Oh well it's really hard to move four disks。

 you know it's easier than moving four disks， moving three， oh three is hard。

 what's easier than three， two two is hard， what's easier than moving two， one。

 I can move one disk from here to here。Then to move two disks。

 I just move the second disk to the other peg and move the first disk back on top to move three discs。

 Okay we'll put the third disk here， move the two from here to here。 well two is hard。

 I can move one one is easy， let's me move one now let me move two So this is a natural recursive solution recursive problem where it's hard to do many。

 but it's easy to do one so we just work our way up and the call stack manages all this for us here So the animation is really cool just kind of moving over and move one and then move the second one。

 we put the first one on top Okay now we move two， but now let's move the third one and then put the two back on top now we'll move four。

 put the three back on top So your recursive function will just handle this one time and then can on it just keeps on recursing so we can Google this one this is a really common tariffhannoi C+ plus。



![](img/07ec375cf74861e50d36851d48130898_25.png)

。There's a pretty easy solution here， I don' geek for geek， sure went out， so they say， okay。

 if n is one， move it。

![](img/07ec375cf74861e50d36851d48130898_27.png)

If it's not one move n minus one swapping what we were doing here so your auxiliary。

 your storage and your so SA A and D are stupid variable names hey well people do this right why is you say auxiliary here but you don't spell auxiliary here like it'll be dumb okay but it says okay do that then move one then move the other ones so if one of it' five。

 say move four， move the fifth， move four again。Well four was hard， okay let's move three。

 move the fourth， move three again， right that's all so this is really easy with recursion right it's only a couple lines of code。

There's more comments in this than there is code because they have to tell you what A rod means and what B rod means and what S rod means。

Be better okay what this is why I hate comments but you can also solve this without recursion without recursion right this is much harder to do this without recursion you have to track all sorts of other things here we have this list of things that we're doing our array of things that we're doing we're moving things off the array we're adding things to the array like holy crap you can do it and this is technically faster right it has to store less things than memory now with five disks it's not a whole lot of things in memory but you know you can get up to 100 disk whatever nonsense sense you want to get up to here it's slightly faster right but writing this is awful I wish this upon nobody right so that's when recursion makes a lot of sense like with our file structure system I could make a list of folders and then going each one of those things that I find in the list here that's doable but it's a lot harder than saying find everything in a folder if it's a folder recur that's one line versus a bunch of lines trying to track all this。



![](img/07ec375cf74861e50d36851d48130898_29.png)

What we're having to do here with this array have your elements and all this other weird nonsense here。

 so it doesn't really make sense as a solution here to do it without recursion so a rule is anything that can be solved with recursion can be solved without recursion。

Sometimes it sucks a lot of times it sucks if that problem was naturally solvable with recursion like our file structures like this towers annoying like some things we look at here。

 but not every problem that can be solved iteratively without recursion can be solved with recursion if it's not a loop there's no recursion there's no function call happening here right so that's also like every square there's a rectangle but not every rectangles a square。

Every problem with recursion can be solved without recursion not every problem without recursion can be solved with recursion so a lot of times once we introduce this people want to use it all the time and it really just doesn't fit that's all okay。



![](img/07ec375cf74861e50d36851d48130898_31.png)

So now I want to look at another case so this was all just some basic recursion I want to look at backtracking recursion it was a really fun way of using recursion in a small scale and it solves mazes is one thing you can do with backtracking recursion we'll a bunch of them as we go here but the maize solving is kind of fun here so the idea with this is I need to identify a base case and I need to identify how do I approach the base case right so let's go and make a little class here's make a new header file for maize solver。

That。Okay， so this will include vector。And using namespace standard。A class for me solver。

As a private section the public section here okay so to solve a maze we need the maize solve a constructor here。

 it's going to take a vector of vector of char a two dimensional vector we'll call this the maze here right and the idea what this maze is the parentheses there there we go。

Okay， so then we have a private vector of vector。I'll char call the maze here。

 and we'll set my this maze。People to the means，Ma solve but I misspell it。

 I don't think I misspell it。 that was weird。 It was red and now it's not read anymore。

 So in my source code， my source file is going to use this right we're going to include。

Include Maize solver。 Oh my goodness， no。Ma solve it on H。I don't know why it's so mad of me now。

 Now I have mace solver， but I misspell it。 No， I found it。

I think my visual studio has just dumb me because I broke it with a stacked overflow it's upset with me。

But what we would do is we build a maze so I'm going to include vector oh I think we already have vector here right so we can make a vector vector。

My vector。A vector of type cha on my maize and I can use my yeah。

 it's real upset here hang me just seem like build。B。

Can't open me salt really solve do I spell it wrong solve oh my goodness， guys。

 I'm looking at this and I can't spell。This is what happens when type of head doesn't work I just break is like everything auto completes forming here Okay thank you that fixed all my lines so our vector vector of type cha and we got to include vector I guess include vector Okay are I using namespace standard yes I am。

Oh， I have too many here， there we go。Fector vector of cha。 Okay， now it's happening。

 we' like the bass。 So the idea here will say， hey， let's just make this a small little ma。

 So here's like a bunch of spaces here。If there's a space， we can go through it here right。

 and then maybe we have so that's five oops。Right so here's the outer vector。 Here's the rows。

 essentially， right， we've done rows and columns with vectors。 We had fun with that。Why is that？Sure。

 all of those are not in line， that's sad。Okay so maybe we have like an x if there's a wall you can't step through it so we can assume you can go up down left the right or're north southeastwes to feel like your directions here so with a wall there we'll put a wall there we'll put a wall there put a wall there so maybe this is the start character。

 maybe the end goal is over here maybe if we have a wall over here let's go over here over here and then maybe there's a wall here doesn't really matter where the walls are right so there's two different ways we could solve this maze so we just looking at it easily we can solve it but the idea is we want to write an algorithm that can solve the maze what's the steps it would take here So when we're solving a maze here if you're not doing keep your right hand on the wall to get out of the maze you need a different approach Backtracking says try something if it didn't work undo take a step back try the next thing。

So if you try up down， left and right。And if you get stuck somewhere， you undo your step and go back。

 eventually you'll solve the maze。Now you're going to have taken maybe the longest possible path to get there。

 but eventually you got there right I'm sorry there's only one way if this onet removed。

 we could do two ways we'll show that in a little bit。Here， so to solve the maze。

 then we go to our ma solver。 Let's assume we're starting at 0，0。 So it's right。

 a void solve here that goes and solves。 And then maybe we want a void or a string。

we can just see out of here， so the avoid print here。So to print them these。

 then we want to say four vector。Of char， row and my maze。I want to see out every character right。

 so then for。Char space in the row。We're going to see out space here and I don't want endline because I want these things to run together。

I want them all to be touching here at the end of every row then I want to see out an endline。Here。

 if I can give an maze and I can print that and we didn't do solve yet， but let's see。

 can I give this the maze， make a maze solver solver， given the maze。And we'll call solver dot print。

It should give me in my printed maze， I'm going to comment this out for now here because they don't want that to run。



![](img/07ec375cf74861e50d36851d48130898_33.png)

Right。😊，That's our that's our maze right， without any spaces， this relatively easy enough to see。

 right？

![](img/07ec375cf74861e50d36851d48130898_35.png)

So to solve it then we need to try something， so what is the base case？

we got to the end well how do we know where we are we need a helper function I need to know what position I'm at I don't need them to tell me it could maybe but it'd be easy enough for me to do it so I'm going to have a private helper function here we'll make this a void for solve that takes an ins。

Roowan next。And column index。Okay， so given a row column now I can start solving out and have something I can start recursing off of so in this one here we're just going to call solve given0 zero again be nice you know you。

Fine start or something here， but that's okay right not to make a a deal Okay， so starting at0，0。

 we're going to try， hey， can I go up， can I go down， can I go left。

 can I go right if I can go and do the thing right， so our algorithm is can go up。Go up， can go down。

Yeah。So down。Kle left。Go left， right， go right， and these steps here are recursive， right？

When you go up down left right we're re cursing at that new location so if you can go up okay now you're solving from that new location。

 if you can go down now you're solving from that new location okay so we're going to try so if I can go to a position here it's pretty easy but that needs to be a nice little function here this is you know can go given row index in column index。

Yes。So this one's pretty easy to check right we don't want to go out about you can't go to a negative one and you can't go more than the length of a given row right so we need to check for those things we can say。

 hey， if my row index is less than zero or。My row index is greater than or' equal to my maize size。

 right the number of rows that I have。If I have five rows， my indexes are zero through four。

So if it's invalid here， there's no good right row is bad。 if the row is okay。

 then right I want to say or。My column index， let me bump this down a line here or my column index。

Is less than zero or my column index now mezes don't have to be perfect squares， right？Come on。

Coollumn index is greater than or equal to so I want my maize at the row index that size right how long is that row here right if you assume it was a square sure。

 but you know let's be smart about it here， let's not not make assumptions here so if those are valid then right you have a valid row you have a valid column right。

Then now if any of those were true， the whole thing is true because we're orient together here。

 so this will be invalid at this point here right or my maize not app the row index。

A the column index。the column index。I don't know why type ahead it hates me today is equal to。

Or maybe it does not equal a space right， a space character， right if it's not a space。

 I can't go there， right？If it's a space， I can go there。

Right if it's X I can't Sure right or maybe doesn't equal x I don't know we got options here maybe maybe not equal x is okay。

 but we're going to run into the problem in a minute here that's okay that's for illustration purposes。

 so if any of these are true， I'm going to return false， the whole thing's false。

If I didn't return false， I'd return true。Now I think I've complained about this a lot before if you're just saying if something returned true or false。

 don't bother with that just return this thing here right but now it's actually not that right because if it's true we're returning false so if it's true you return not true。

 which is false， but it makes sense。So just save a little bit of ifels here。

 Just return the opposite of that。 It's invalid。 I can't go there。

 So now my can go up is's pretty easy。 I saying， hey， if can go to my row index minus-1。

Minus to the column index。Right， if I can go up great， right if that space is open， let's do it。

 so to go there then we're going to call solve。Given the row index， given the column index。

 I'm sorry row index minus1。Right， if I can go there， go there。

Okay now the thing I missed here sorry we have forgot our base case right this is the the complex case how we simplify our base case if our may not at the row index。

Now at the column index。Con index is equal to the end here， character end。We can print。

 we found the solution。If we didn't find a solution， hey。

 there's work that has to happen here now we can start all of our recursive stuff here， right？

Pace case。Yeah。Right， otherwise， go' do these things， so okay， try， try and solve it。

 right let's go up。This was。Right， this one's down right same idea here if I can go down now down is just row plus one right remember our 2 d rows here our 2 d。

Vectctorors then left then is column， right， so this will be left。Is column minus1。

 right go back a column yeah。Well， so remember we start row zero is the top row and then row one is the next row。

 row two is the next row row three is the next row because zero zero is we don't have an origin and we've got the top left for zero zero。

Yep， just remember how you couldn't beat me a Ti ta toe。No one salted you about that， I'm sure。

My wife fellow mean to offer an automatic pass if you could beat me she's like that's just mean you would even say that because then you're gonna to get their hopes up I'm like no Ti T toe everybody knows you can't win a tact to right okay just thinks they she shouldll let the kids win at games。

I don't know maybe I should candy land is it's just a pure game of chance。

 you know sometimes I lose a candy land but give me a game of skill like chess and i'm crushing the kids so I give them rook odds or green odds sometimes but so eventually I do lose but I have to give them odds for it。

Okay。So the can go when we solve right let's keep on trying it so let's go and go and go and go and go so let's see if we can solve this maze here right now let's go make our maze we did the print for fun we just saw here so let's call solve here。

And let's see what happens those lines communication Oh stack overflow we did a bad thing here So if we just think about our algorithm for a second here。

 we said can we go down Sure I can go down， can I go up， no， I can't go up， can I go down， yes。

 I go down， can I go up， yes up， no down， yes up， yes down， yes up， yes down， yes up， yes down。

 we forgot to leave a bread from right we're handsome and Gretel。

 you gotta leave a bread from here so you don't walk on a place you already were。

Because we have to know where we're backtracking so when we go to solve here then we're going say okay。

 if we didn't reach the end here， let's leave a red cr， let's say okay， hey， my maze at here then。

Well equal how up like a dot here for breadcr right assign it the dot， well change the value。

 not a double equals here， assign it a dot but put a breadcrrum down right so now when we run it。



![](img/07ec375cf74861e50d36851d48130898_37.png)

![](img/07ec375cf74861e50d36851d48130898_38.png)

We don't find a solution Now this is the thing I mentioned we're gonna to run into the problems here do you know what the issue is here because if it gets stuck in position canpe it'll go back here so if we add a print at every step of the way here for we can add a print here and I probably want to see out like a new line here just every to kind of space these things out here handle so if we run it now we'll see it tries no steps one step oh we really replaced s sure that's fine so we go down。

 down， down down down then once we get done with here we come back we had nowhere else to go nowhere else to go we tried up and down we tried left now we try right up down left right up left right so we keep trying our positions here we go down down down we got to here but we never thought it was solved because we never we didn't say you could step on an end here instead if it's not open you can't go there。



![](img/07ec375cf74861e50d36851d48130898_40.png)

![](img/07ec375cf74861e50d36851d48130898_41.png)

Well that's not correct， right， it could be if it。Is not open and not the end。

Right shows those are things we shouldn't step on here so we can say if it's not open。

Because this where it gets weird because we're ordering things together。

 we want to and that one together so if it's either the end or a space。Then we can go there， right。

 So if it's not open of goodness， this is maybe it's easier to say， hey。

 if because this is cannot go。So if it's seem not open。So if you say not open or not the end。

Is that it Yeah， we wanted to be able to go to E so I'm sorry the logic here is just confusing here so we want if it's not let let's do this here because this is easier here so I'm going to say if it is open right or it is the end here if it's open to the end。

 that's what I want here so I want not that。Right because this is saying I can't go that way a little awkward here。

 I feel bad about this there's probably easier ways to do it but that ought to do it here for now I can know comment out of print here sorry let me stop that。

They comment out the print here。

![](img/07ec375cf74861e50d36851d48130898_43.png)

So now we're saying you can step on an end， hey we solved it here's the path that solved it right we did backtracking so we got to dead end and said oh。

 nowhere left to go so the call stack says okay， hey you're at row four column zero， you tried up。

 you tried down you tried left you tried right。

![](img/07ec375cf74861e50d36851d48130898_45.png)

Nothing else to do so that call comes off the call stack and we're right back to hey now we're at row3 column0。

 we tried down， now let's try left now let's try right。

 nothing to do now you're at column two right it comes off the call stack so you can watch them get added to the call stack and come off the call stack as it recurs and backtracks。

Does it make sense， Okay， awesome， so that's some basic backtracking recursion here。

I don't want to do too much more because I think spreading out the backtracking will help we're going to do a different backtracking solution on Tuesday before we talk about templates and then we'll practice anotherrack a third backtracking recursion in lab。

To kind of spread that out， we can do a lot of practice with this year， does that make sense？

Okay I had a lot of coffee so I was talking really fast here， but again the idea。

 did we reach a base case if not how do I get closer to the base case well I'm going to try up down left right so how this all works for our project then here is we're gonna checkers we're gonna find the longest possible jump the maximum jump for a given piece and checkers if you guys ever played checkers Okay good good so the idea here is you've got a 2D vector or array。

 if you like array go for it I just think arrays are stupid because we have vectors of characters for the board we're gonna to assume all the pieces are king because that makes life easy for us they can jump forwards and backwards tracking that separately gets awkward here we're gonna assume B for black pieces W for white pieces spaces for empty spaces sign that should be single quotes not double quotes and we're gonna make a checkers solver。



![](img/07ec375cf74861e50d36851d48130898_47.png)

Your constructor accepts a board ensures thats a valid checker board to prints an error So a valid checker board means it's eight by8 and all of the pieces are on the same color。

 I don't remember if there's supposed to be a light squares or dark squares。

 I don't know if it actually matters I'm sure someone who cares about checkers will tell you if it matters I think chess is superior to checkers and checkers is silly and I can never beat my grandfather at it so I gave up I moved on to chess because I could beat them at chess but not checkers I'm like I was wicked at checkers So assume go invalid it make sure it's the right size and all the pieces are on the same color either light or dark squares I don't care which one they're all there So to function get max jumps it returns the max number of jumps of any white checker So for every white piece calculate the max number of jumps return the max of those values here。

Okay， so 15 points for this one， five points for having the constructor that invalidates your board。

😊，If nothing actually works beyond that you still get five points right using the 2D vector。

 they'll then be able to find the max number of jumps for a single white checker。

 we're going to use backtracking recursion we're going to try this here。

 then five more points if you can do for all the white checkers。

 it's just a little bit of additional logic here。So if we look up a checker's board here。And sure。

 there's one。

![](img/07ec375cf74861e50d36851d48130898_49.png)

Can I grab this？We're going to draw on it all over here。

S tool I have to use the tool here because I do that to serve mode's on， there we go。Okay。

 so if we have checkers on the board here right， so let's say here's a white checker here。

 we a black I'm going to move a over sorry sorry sorrym done they had a white checker here。

 a black checker here。A black checker here， black checker here and a black checker here I' got a black checker here Okay so if we just have a single white checker here right it can jump this direction for one jump it could also jump this direction for one。

23，4 and 5 it could also jump this direction1，2，3，4。

 five so we're going to look at every single possible outcome and see which one was the longest we're gonna to backtrack so we're going to try it so to try it。

 you have to change the board right like we added our piece here so we didn't undo anything yet so on Tuesday we're gonna look at how we undo the moves because you want to once you've jump。

 you have to undo that right if you jump over the piece and remove it you jump over the piece and remove。

 jump over the piece and remove it so you might also imagine if you had a second white checker here。

But if you have one here well this one can jump one，2， three。

 four different five right it's max jump is two right this one and this one right but you don't want to have this one go first and have those pieces off the board you have to put them back for the next white chakra to be tried see what happens so we'll look at when you backtrack you can undo the moves you did so if we wanted to we could remove our bread crumbs if you wanted to make it look a little prettier。

You know， sure， that's an option we could do if we wanted and then you could show just the path we went on so to undo our red crumbs right if we didn't solve the maze。

 we would want to go and undo this right so if we didn't reach the end here right at the end of this then we could go through and set it back to a space。



![](img/07ec375cf74861e50d36851d48130898_51.png)

![](img/07ec375cf74861e50d36851d48130898_52.png)

Now when I run it here。I have just the path I took because I unbiid the step here， right。

 so I removed these ones on the dead end here。

![](img/07ec375cf74861e50d36851d48130898_54.png)

So this is the undo step here。Undo right， make a move。

 try and recurarse and then after all the recursion happens， come in undo。

Right so we got those options here so that's what we're going do with checkers。



![](img/07ec375cf74861e50d36851d48130898_56.png)

So you're going to want to try and set up a couple scenarios and make sure it works for you here。

 make sure you do the right number of jumps those sorts of things here as you go and you solve this for all the white checkers right because you got other interesting things that happen right make sure you don't jump off the edges。

 those sorts of things here， make sure you don't jump over your own pieces。



![](img/07ec375cf74861e50d36851d48130898_58.png)

RightYou should only jump over black pieces that sorts of things。

 so that's the next project we have three weeks because we're going to pretend a break doesn't exist。

So if you want to work an over break great， if you don't want to work on an over break。

 great you still have two weeks of class time to work on it now so I've got to do on the 13th here so ideally you can actually take the week off a break and have a good time to recharge and rest that sort of thing okay。

Questions， thoughts， concerns。Make sense okay so we'll practice more we'll do another backpacking example on Tuesday I just don't want to throw a ton of them at you all at once because it does get to be a lot here get a chance to kind of think it over a little bit and then maybe we'll get in the templates maybe not and then we'll practice it in lab next Tuesday we'll do some backpack and recursionment lab to practice it it's a simpler thing but similar to our checkers problems you've had a chance to practice it okay。

All， awesome， if you don' know anything else， we'll call it a night， you stay warm， stay safe。

 yeah enjoy the winter， hopefully you can go sleing。



![](img/07ec375cf74861e50d36851d48130898_60.png)

![](img/07ec375cf74861e50d36851d48130898_61.png)