# 【全集】密歇根大学-基于C++编程的数据结构-中英字幕-1080P-p12-Lecture-12---面向对象编程与测试--BV1KfNFzrEtd_p12-

![](img/99b805e078af23e749c8dc0d4f3e22e3_0.png)

Allrighty， happy Thursday， sorry again to miss you Tuesday。

 it was definitely not in any shape to be here Tuesday but。After I got off the good pay meds。

 I'm cleared to drive and do all that good stuff， so I'm here。A little tired。 I'm sorry。

 probably be a little lower energy than I usually wanted。 but that's okay。 from objects and classes。

 we got a little bit started last week， which was nice。

 So we want to dive into the inheritance side of things with this。

And look at how inheritance works with objects and classes。

And that'll be sort of the bulk of our first project is the using class using inheritance and then the fun things we get with pointers as well。

And then exceptions is my favorite way of working with classes。

 it's the preferred way of working with classes to communicate issues and things we'll practice that in our coming lab the following Tuesday。

And that should go pretty well for us， we've got to get into that。

 get into our pointers and then I think probably Thursday we'll get into the project。

 be able to get that out， we'll have two weeks to work on that and it'll be due two six before class starts because the first thing I'm going to do on February 6th is go over the solution。

Most people seem to think it's worth their time if you think it's a was of your time please tell me I don't have to do these things。

 but just let me know it'll probably take me about half an hour or so don't feel bad if it takes you longer because。

You haven't been doing it for 20 years that's okay you're learning how to do it so ideally it does take you four。

 five， six hours or so you know it's a chunk of work it's not impossible it's just going to take some time to do it to go through the motions and and go build this stuff out here and practice some of those things we're going to talk about。

So we'll do objects in classes and then we'll talk about testing as well。

In MacL it's a little different， there's different tools or libraries you can use。

 or if you're on a Mac， we can just do it the ugly way in a main file。It's okay。

 it's not the end of the world using the tools is really nice and cool and we can get some fun stuff going I don't think we'll have enough time to do we used to do a lab where we can get some automatic testing testing running。

We'll see if we have time to do it， but you can do cool things where you can make your tests run in the cloud and then get some cool history and GitHub and do fun things there。

 but it's probably more than we want to bite off at this point now。So we fire visualual Studio。

So I should have hit start on that a little sooner， forgot this one slow。



![](img/99b805e078af23e749c8dc0d4f3e22e3_2.png)

Yeah。O。Let make any project。Again， if you put your project in the repository。

It can go track it if you don't put it in the repository， like the source repos folder。

 Gitthub has no idea where it is because it's not in its folder。 right。

 Git only knows how to watch the folder that it's it started in。 So think， yeah。

 it's in my recent history here。 I'm just going to put it in this folder here。

 and we'll call this week to。O屁。So it's in my week two folder here then right inside of that repository and then get go watch it so I can open up my Gitthub desktop clients。

 let's go find 200。

![](img/99b805e078af23e749c8dc0d4f3e22e3_4.png)

And now it should say， hey， there's new stuff here， right the week two OOP folder。

 the week two OOPs CBP file， Yeah， thank you。 Yeah， I plugged it im and click the button。

That would be useful yeah， so yeah， one more time new project， you put the new project in here。

 pick the folder， make sure it goes in that right location， Thank you。I can see the screen。

 why can't you？I toldold him I'm a little tired， a little tired all right， so right。

 if you see the new stuff here， this is good。This is the right way。

You can get away with making it and then copying and pasting it or cutting and pasting it that's the hard way try to avoid that just put it in your repository and life is good it'll be much easier than trying to go putting in the repository later and then of course nobody's using the file upload option because that's just awful when we shouldn't have it but I can't turn it off because it's not my website。

Okay， so we've got it here。 we see our other files， our solution file， VC project file。

 this is our C+ project file doesnt let them change if they change right we don't really care anything about those。

 always I got my CPP file， I got my code， we should be good having the rest of it out there is nice Again。

 if you're using X code or some other tool you'll have some other garbage out there that's fine on Mac。

 make sure you get the correct ignore so。Ignores the right stuff。

 the one for Viual Studio doesn't work for Mac right I think I showed there's like a link you just go Google。

 see the let ignore for Mac you can probably find a good hit there and we can go update that。

All right， look， did you know this one has a main function， What a helpful comment。Stuff is garbage。

 garbage。嗯 right。So here's our starting file， so we want to go make some classes again I showed you。

I'm a little bit lazy in that I like using header files。

 but I'm going to put all the code in the header file rather than a header file with the declarations and then the CPP file with the implementation。

That's the right thing to do。 Okay we all acknowledge it's the right thing to do。

 We're just not going do it because it makes the next step of this harder， right。

 we didn't get to the next step yet。 So we're going do that。 So last week， we left off it。

 we actually go open the next。 I don't remember how far we got here。GitHub。Oh man。

 I have two documents folders now because that's fun like that 200。Nope，200。Not excited。Sure safe。

All rightWe got our Powerball ticket。 we didn't actually test anything out。

 We didn't see if it worked at all。 This one's a little harder to test。

 It is testable because we can give it specific numbers if we wanted。

 And we never got to that to do to make sure it was valid。 So this one we could go and test。

 maybe we' we'll start with this one。 So I'll modify some of the week1 files and we can come back to it later。

 So it'd be nice to know that our Git winnings works， right。😊。

Because any code that's worth writing is worth testing。

 making sure it does what you think it's supposed to do， what you think you told it to do。

 You want to make sure it does that， right， because you run your code。

 And the only thing we've done so far is we run our code and say， okay， if I plug in A， I get B out。

 And then we have to look at it， hit run， type in A。 and look to see it gives us B。

You know who's really bad at making sure that output matches is people？

People are really bad at that sort of thing。 Have you tried to proofread an English paper。

 How many times you have the word the in there twice or something like that。It's really hard。

 thankfully word you know flags up for you nowadays。

 but it's hard to see things when you're expecting something。

So you know who's really good at saying does A match B is a computer？

So what we're going to do is we're going to off that work to the computer。

And because we're programmers， we're going to do it with code， which is lots of fun。

 So we're going to go make some tests for this class here。So there was a shortcut。

 I think it works if I say where did they go？Oh， what was my shortcut for this？Go to this one。

It's not where was it here？你。I think we have to do it the slow way。 That's okay。 And we have。

 is it a quick action。Now， okay， that's fine。 So we have Powerwall ticket。

 So we're gonna make a test project。 I this is specific to visual studio。

 You can do very similar things in a main function if you don't have visual studio。 And I'm sorry。

 again， there's ways to do it on a Mac。 I just I've Googled it。

 I've never done it because I don't own a Mac。 The college didn't buy me a Mac。

 put them semester survey， by the way。 they should buy me a Mac。Maybe one of these days it work。

So remember a solution is one or more projects at this point we've only ever done one project for solution。

 but the way it's designed is you can have more than one project。

 so we're going to add another solution here， so I'm going to go add a new project so at the solution level here。

 not at the project level， the solution level， I'm going to go add a new project and if I just go search for test here。

We get a native unit test project。I think this Google1 works on Mac。 I don't again。

 I've never tried it in Macland， but again， they don't use visualual Studio。

 So we're just going to do native C++ unit test。 And now this one uses the Microsoft CPP unit test framework。

 It's specific to Microsoft's visual studio product。

 There's other test frameworks like the Google one and all sorts of other things you can use。

We're just going to do this one here。 this is again easy enough here for now and said， okay。

 we're going to put it in this spot here， adjacent to your other solution or adjacent to other project。

 What do you want to call it the default is fine you can name a very specific guy on a unit test Powerball That's a bit of extra typing I don't care to type so I'll just say create。

So now I have some code here， so I've got here's the unit test project with a bunch of stuff here。

 the PCH， I don't know what that is that's fine， but here's my unit test file。

 that's what I really care about here。 It's a test class right We're calling it unit test1。

 and here's my test method， we're calling it test method。

It uses this namespace to let us do a bunch of things here and includes my header file。

 which doesn't actually look like it's anywhere don't worry about it， it's okay。

That's part of what we're inheriting。So what we're going to do in here is we're going to arrange。

We're going to act and then we're going to insert。This is just a convention for how we organize tests so that they're very nicely easily readable。

 You don't have to follow it。 Its just if everybody does it this way。

 it makes life easy for everybody because we know what to expect。

 So this is a relatively common convention。 People using the industry。

 we' are going to arrange our variables。 So we're going to set up the things we need to test。

 So this is setting up。What we need to test。Then AC is actually calling the code。We're testing。

And getting results。And then the assert is， did we get what we respect？expect。谁。

So to set up what we need to test， I'm going to need two Powerball tickets。

And I need to know how much I think I'm going to win。

Because we want to test that Gi winnings function does gi winnings correctly calculate the right amount of winnings。

 given a set of matches。If I had three whites in a red。

 I get some prize of whatever it happened to be， I want to test these things here， right？

So this is and then instead of test method one， we'll call this git winnings here so just naming it nicely here is helpful so you have a nice name right names are useful you want your code to be meaningful。

 so we'll have an int for expected winnings， expected winnings then how about we start with jackpot right should we do that one so we said our jackpot should be worth about a billion right？

Whatever that one is here， so we'll say here's our billion dollars， that's what I expect to win。

Then I need some ticket and the winning ticket， so I'm going to say I need the Powerball ticket， oh。

 I don't have access to it。This is where making stuff in the H file makes our life a little bit easier。

 so what we're going to go do is we're going to go include this one。

 we're going to go reference this project in another project。So say， hey。

 all the things from over here， I want to use over here。

 so it's not just the include because it's in a different location。

 so we're going to go add a reference， so this references section we probably never touched before。

 we're going to go add a reference， say hey I want a reference this week 10P project。

And you want to reference another project and the solution， yeah。

 this project should know about the other project。Now I can go include。My powerball tickets。

I it not have to go up。Dot dot slash。Where' does it go include？Out of it。Clude。

No hand head the dot dot。Okay。Here's the file we're in here。Nqui00 P， there we go， Powerwall ticket。

So I want to go reference a file in another folder。

 so some of that unit stuff we did is slightly helpful right dot dot means up a folder right if I go look at where this is now all the unit test stuff is in a unit test project folder。

So from its location， it has to go up a folder to get back to my repositor here。

 and I can show an explorer。So here's the main level， the unit test1 is here。

 so I have to go up a folder， so we go up one， then we go into week 10OP and find our H class。

I was just navigating around saying， hey， go look in this location。Right。Now we can go include it。

So I'm including it and then because it's on the H file it's essentially copy pasting all the code here。

 life works out really nicely for us， should be pretty good。

Now we should be able to make a Powerball ticket。Powball ticket， so we'll say my Powerball ticket。

 here's ticket。Equal the powerball ticket。 And we have to give it the vector of numbers。 right。

 So we need to make some numbers。 So this is。vector of type int for numbers is。One， two， three， four。

 five，6。Sure， very exciting vector of numbers here。Given numbers。

And then we'll make a Powerball ticket。The winning ticket。Gs a Power ball ticket。

 And maybe we'll do this。 This is a little silly， but it's gonna to make it easier when I copy paste in a second。

 We'll say the winning numbers。We'll do that 12，3，4，56 again。So if my ticket with my numbers。

 I'll have the winning ticket with the winning numbers， right？So we've set up everything we need。

 right， we've arranged all the things we need for our test。

Then what we're actually testing then is our Git winnings function。

 so then we'll have an end for the actual winnings。Actuaural winnings。Is ticket。get winnings。呃。去。

Ticket。全面。InCom on to get the。Ding up and I'm missing a。 I'm missing a semi one。 Thank you。

 That would be nice。Ticket now now I can call get winnings， I should have known that。

 but that's fine， but here's the winning ticket。Okay， so we call the code testing and give the value。

RightNow I've stored it here， now I can assert， so to assert we say assert equals。

 I dont shoot assert。Colon are equal。So the assert scope right there's a little scope operator here like we're doing an implementation thing that's sort of fun and then what do we expect here so this is the expected winnings。

 expected winnings and the actual winnings so we're going to compare make the computer look at those two numbers and tell me if they're right or wrong here。

Now it's fun， I have a cool test menu here， you've probably never seen it before。

 you can go to test Explorer， you get a new window here on the left usually listen the test Explorer from the test menu and you say you want to run all the tests。

Oh， we got to build first， sorry， so go run all， so let's go build。Buildd solution。

Then we should be to click run all。 There it goes。 Now we've got a test here。

 So now that we hit build， it wouldn't figured out we hadn't compiled the code yet。

 And I should be to run my test here， we can see。Test winnings， come on， run， there it goes。

And it passes， we get a nice little green check mark here So if we put a different number in here。

 like zero。And they when to run the test， it's going to fail on us。

 and what's really nice is it's going to show us a nice little message。So hey， expected a billion。

 actual value is 0。So you get a nice error message here showing us what went wrong， where。

unit test  line 13。 And what you can do is you can debug from the unit test。 So if you wanted to。

 you can go debug your test。 debug test， somewhere， debug tests。 and it's going to pause。

Just like the debugger does over here and I can step through sorry so we can step into if we wanted。

 So this is where the in is useful instead of over right if you want to go into your function calls。

 you step into so now we're going to step into the get winning function and I can see， hey。

 I've got this instance here has numbers，1，2，3，4，5，6， and I have the winning ticket， has numbers，1，2。

3，4，56。Okay， they look like they should match， right， This sort of thing。 Life is good。

 and you can step through your functions and have all sorts of fun debugging there if it's not doing what we expected to do。

 you know， in our case， it did work， which is nice。 So we'll put that back to the actual winnings。

 So this is Git winnings。 really， this is the jackpot， right。😊，Now。

I wrote a bunch of code for a bunch of other winnings。Kind of want to know if those work， right？

It's it， if， if it's。Useful for us to write it we want to make sure it does what it's supposed to do。

So we're going to copy paste a whole bunch of crapab and that's okay right don't worry too much about it here or we's going to go copy paste oh。

 this chair is the worst。ow sorry， moving still hurts。

 we'll get there and then you even get these nice little visuals， hey。

 this test was failing here then you can go running again or whatever you want， which is fun。🤧Oh。

Yeah， can you explain when you did a sir？It's saying， hey， do these things match？

So the assert comes from that library， the test framework library that does all the cool things and gives us that visual view。

 it's the library way of making sure it works。 So what you would do in a main method， right。

 if you don't have visual studio， we're going to go add a new source file here。

I don't call it main or something source CPP is fine here。

 and then we do oh goodness that's too big so we'd include。Tctor。And we'd include。Per包。Seriously。

What is going on here？Powerball ticket do H， should be there。RightNow the red line goes away。

 I don't understand Vi Studio sometimes it's okay using namespace。Standard and main。

We could do all the same sort of stuff in a main function here。Where's our test here it is。

But it's not going to be as pretty because you don't have this assert R equal。

I think there's a different assert you can use， but it's awful。 It is an assert。🤢。

SoI forget what it's called。It could essentially do a stupid。If this matches， then see out。Check up。

whatever we lost the meththan name here， Techbo test。Passes。Else， oh goodness。是。Thank you。

 missed the start code and then line。Otherwise。Faiils。And this is still awful， but you know。

 it's okay。 It's not as pretty。 You don't get the nice green check marks and redx's。

 and then we can't automate it anywhere。 but if you're on Macland， you can do this right Oh no。

 that's equal here， right if expected winnings equals the actual winnings and this would do the same thing for us we should be to run this and it should just output now pass or fail。

What。没。Oh， okay。I already had one with the main function here， okay， I just called it week 100P。

Shoot。Okay， so it's not going to run because I have two things called main in here。

We'll do this here。 We'll do。Drop it over here。 So before you return 0。

 I will just do it up in the top here。 So here's the。Testing。Without visual Studio。Sure。

 and I'm go to delete that file， sorry， I forgot I already have one main。

 so let's delete that one and give that a run。No。We already have one called the winning ticket， okay。

 sure。MeTicket test。Wning ticket test。

![](img/99b805e078af23e749c8dc0d4f3e22e3_6.png)

Can I only do it？Okay， there it goes， and it passes， ya。

We expected it to so but if you don't have visual studio you can do it this way you're just gonna have a bunch of these if they match。

 we say it passes otherwise it fails here sure it'll work out here I will argue this is way better and there's lots of other cool bells and whistles we can attach to it I'll show you later that's why this is the superior method right over doing unit tests。



![](img/99b805e078af23e749c8dc0d4f3e22e3_8.png)

Then we need to do this again and again and again and again and again。

 because Powerball ticketet has  one，2，3，4，5，6，7 different winning returns and actually 8 and 9 because we want to test these options as well。

 make sure they work。So nine different other tests。And we have to write。

But we want to know that the code works。 right， It's worth doing。 So this is the jackpot。

 So let's go copy all of that here。 We just go drop another one in。

 And but we just need to change this name here。 So this is test winnings million。Here。

 so that works if the white number was different。Right。

 we know that from actually having written the code， right。

 if you have5 white matches and not the red match， that ought of work。

 And then this should be a million then for our。Yep， six zeros here for our expected winnings。

 and that one should be fine so we can go and run our tests。

And we should get that in the test Explorr and now the millions passes。

 life is good and we'll go on down。 So use' the millions and then the next one。

 I guess we can take out some of those extra white spaces here。Right。

Then we'll go and do the next one down， which was。50，000。Hello。Get winnings。50K sure， why not。

 so that's four match and the red， so I'll put the red back to matching and I'll make this one not match。

For matches isn in a red matchch， auto for that。And then let's give that one a check。Oops。

 sorry that was the wrong button here， run tests。Did it show me。 Okay， Oh，50 K didn't work。 Oh。

 I forgot to change the expected winnings here。 That would be an issue。50 K is。This one here， right。

 50，000， okay， let's try that again。And let's run that test。Hey， that passes。 nice， rightright。

 let's do it again。 there's 50 K。that didn't look like a copyright。Okay， there we go。So we did 50k。

 then we need to go down to $100 and there's two different ways to match 100。So 100。Matching 100。

H0undred I one yes it's this is the first method here。 So we can win 100 with。

44 white or three white in the red。 So we can do the four white first here。

 keep on to go back to different tab here。 So four white match， but not the red， right。

That should be the 1 hundred。 That's one way， or three white and a red。

So three white and then let's change this one then to I dont seven， but then the red should match。

 but that one back to the6。 So the first three match right probably at one point。

 we should test the sequence doesn't matter。Maybe we'll do that with the jackpot， I don't know。

 youll put these in reverse order。5，4，3，2，1 just to make sure that part works here。

 maybe you'll feel a little better about it。But that should do it for us here if we go run our tests。

Oh goodness， Bill air or snow， what we do here。Get winnings。This is什么？It was already defined。

 It's already declared a function with that name。 So I got to change that one into two， right。

 That's the here's the first version。 Here's the second version。

Probably nicer to add in three white and a red I don't care to do that though right now， that's fine。

 let's go on our tests。And。Did that one work？Run that one too。Hey， all right。

 So that  hundred1 works， the12 works。 We're doing good so far。 It's not so bad， right。

 We're copy pasting。 it's not a lot of， not a lot of hassle。

 There's some fancy ways to make this easier to not have to copy paste as many things。

That's also a lot of work to do because then you have to set up a bunch of other cases and switch things and honestly I don't feel too bad about copy pastsing this only a little here。

So then our next test then， right， was， if you didn't win $100， you could win。$7， two different ways。

 with three white or two white in a red。 So this is 7。

 Why don' I keep pro back that So this is winning 7，1 with the first version。 So matching。

What do we say？I already forgot three white， but not the red， so three white。

 but not the red numbers， and I put the red number off means a $7， right？Or the other option then。

Was matching two white。But the red does match so put the red back and then move this one up to like 8 or something。

 right， So we're not matching that one。 So two white in a red or that one。 Let's run those ones here。

 See if those ones pass。Check our test Expr， we should get the two new ones。

I'd be clicking the right thing to run them all。 That's fine there， and they both pass。

 Life is pretty good。 The last one we wanted to test here was winning $4 here。We 4。

And that's just the red number matches， so none of these match right eight10。

 right if only the red number matches， we should win $4 here。

And then we might as well do the zero as well， right because that is a most common occurrence is you win nothing。

 so you should get 0 back if none of these suckers match we'll say I don't know。

 one for the weight number doesn't really matter here。I like five now that they're all in order。

 right， I then go run my tests， run all my tests。Oh my goodness， really？Oh， this is zero， not four。

There we go and all our dust。I wish she gets more tests。If I didn't run all actually run them all。

 that's fine。Run， run。And they pass so。Now I've actually executed the code。

 all that the code has been exercised。In checking this out， which is nice。

 So there's tools you can pay for， which we're not going to do。

 But they sell them in the industry that measure the amount of code that's run in your unit tests。

 This idea， we call it code coverage。 How much of your code is being tested。

 If we would have stopped at the jackpot here， we wouldn't have tested these lines， these lines。

 these lines， these lines， these lines， these lines， right。

 that code wouldn't have been covered by a test。 So why we call it code coverage。

 How much of your code is covered by a test， so。Technically。

 just in either one of these would have given us code coverage for these tests because that line of code was tested。

But we didn't actually test all of it It's not a perfect measure。

 but it's a pretty good measure to have。 So to talk about code coverage。 Obviously。

 the goal is 100% code coverage， Every line of code you wrote should be exercised at some point in the test somewhere。

 because if it doesn't matter if it works or not， don't write it。

You're wasting your time if no one cares that it works。Don't write it。 If they care for works。

 go and test it， make sure it works。RightAnd again，'s you know。

 I can stand up here and say that in the industry， it costs money to do these things because it's your time。

 energy and effort they go into writing tests and then you have to maintain the tests and these sorts of things and some people say good enough。

I's good enough。 And that's fine。 Like not getting 100% not the end of the world。

 the amount of gain you're gonna get from getting from no testing to like half your code being tested is huge to go from half your code being tested to like 75% of your code being tested is a smaller return。

 You're gonna get more value out of it， but not as much as testing half your code。

 So to go from like 90% of your code being tested to get that last 10% could take a lot of time energy and effort。

 you can see this takes a little bit of time to go and write these tests。 And again。

 with more complicated things， you have more complicated tests。 this goes in and this comes out。

 that sort of thing。 So it's okay。 if you don't get to 100%， but it's definitely a good goal。

 It's an aspirational goal。 in some companies， they'll say 10% or nothing。 Go for it。 That's great。

 some companies say， hey， we don't have enough money to pay you that many hours to test all of the code。

 Just pray it works。 or know that's a bit of a joke。 but you know。

It's probably fine for every single set method and every single get method to not have tested them because they're set and get methods and they're do。

 right， You want to test the interesting things。 So focus on the interesting stuff。

 We focused on get winnings。 That's the interesting piece here。

 We didn't actually test whether or not our。Didn't we even have it like a string here。

 We didn't test if our two string works。 I don't really care too much。 I care a little if this works。

 But again， it's not the end of the world。 It's not a really interesting function of the test。

 We didn't test Git numbers。 Does this work。These sort of things should just work， right。

 it's possibly T1 screwed up we'll probably find that somewhere else much faster than these other sorts of things here。

 Does that make sense。O。Cool， so that was our basic bit of testing with this。嗯。

If you've never done unit testing before， that's okay。 thinking we're testing at a small unit level。

 typically function by function， small pieces here。 There's different levels of testing。

 you can learn all about the software engineering class， which is lots of fun。

 But the next cool thing you get to do once you have tests is you can implement something known as continuous integration testing as code is integrated into your environment or into your code base。

 you test it。😊。

![](img/99b805e078af23e749c8dc0d4f3e22e3_10.png)

This is super common， everybody if anybody should have this sort of thing。

 so if we go to GitHub and look at Microsoft's VS code repository here， it's an open source tool。

 VS code is fantastic， you can actually see the tests that are being run on every 128，000 commits。



![](img/99b805e078af23e749c8dc0d4f3e22e3_12.png)

And then this is something GitHub offers in addition to the cool things Git does。

 this is one of the reasons people like this tool is hey。

 this commit happened and 42 out of 46 tests passed when this change was put into our code base here。

Oh， well， something didn't work right， What's going on here so you can go click it and actually view it here what's happening。

 Oh， this just， it just timed out。Or had other their failures？

I don't actually know what most of these things are。 It's not by codebase。 I don't test this one。

 but you can go and see visually， which is super nice。

 so we can add hooks into our source control tools that say when the source code changes。

 go run some subset of tests， all of the tests， whatever want to define here。

 So this is the Github actions piece。 There's one of the big selling points of Github and all the other tools have them essentially。

 there's different ways to set it up to make it work。 So something watches the Git repository to say。

 hey， when it changes， go run some tests and tell me what happens。

 So other times these things pass here。 Okay，8 out of 8 tests pass 18 out of 18 tests。

 I don't know why they're different。 Again， you can all do all sorts of crazy things with your Gi actions and look at specific things and probably depending on what changed where they run different tests here 47 out of 47 tests pass。

 And you can go and see the details。They're like， oh， okay， hey， this one did its thing。

 I don't actually know there's warnings here， but they seem to pass。 I don' know。

 you can click on them and it gives you a nice little environment for viewing it so。



![](img/99b805e078af23e749c8dc0d4f3e22e3_14.png)

If we wanted to， and again， I don't think we've got the time energy or effort at this point to do it。

 but you could go and set up a repository and set up the actions to go and run your tests and say。

 hey， when my code changes， please go run my tests。It's a little bit of setup。

 but having that done then means that someone else's computer。

 you use a cloud instance goes and runs the tests， I don't have to wait for the test to run on my computer。

 Now aren' you a tests for fast， but as you can imagine you get larger and larger。

 more complex code projects， it's going to take a little longer to run those tests。

RightAnd there's different levels of testing you can do， right， I can do some integration testing。

 Does my piece work with another piece， not just does my piece work。

 Does the integration between the two work， Can I test the whole system from end to end。

Those sorts of level tests you can build out in the cloud and say， hey。

 go run these things every time I code changes because it would take me half an hour to run on my machine。



![](img/99b805e078af23e749c8dc0d4f3e22e3_16.png)

![](img/99b805e078af23e749c8dc0d4f3e22e3_17.png)

That's not really a good use of your developer's time every time they make a change to sit around for half an hour and look at it's spinning。

 be like， does it work， does it work， does it work？We're want to pawn that work off like we did。

 we pawned work off on the Uni server to make it go do something else。

 you do that same sort of thing， go put it out someone else's computer around the test for you and you'll get the results back later。

So that's sort of the fun conceptual piece of why I want tests to be done in code。Right。

 having to go and look at my main file and say， did I get a pass or a fail is not going to cut it。

 You can't integrate that into a system very easily and have it go。 you could。

 It would just be a lot of energy and effort to do that sort of thing。 Oh， now some tests failed。

 You made some changes here。 So we're codifying the behavior。Here with our tests。

 So the next level of this and again it works for different different software。

 different environments here is continuous deployment。 If you can pass all of your tests。

 you should feel pretty good that you can deploy your software and give it to your customers。😊。

This works most easily for web applications or websites。

 You just update your website so you can write code that automates the updating of your website。

 so my friends over at Khan Academy can update the Khan Academy org site 2030，40。

50 60 times a day because any time they make a change in the code。

 it goes to the tests through continuous integration move to the continuous deployment and their website gets updated so they make it fast for their developers to get code into users hands to see if it's doing what they expected it to do and working。

 solving that problem， making the money。They're nonprofit， but they still need to make money， right。

 essentially by delivering a service and convincing people they' doing a good service here。

 So the faster your developers can get things into people's hands， the faster you can make money。

RightFor different tools， it doesn't work out quite as well。

 But I don't know if you notice some of our tools auto update Discord loves to do that like， oh， hey。

 Discord has to update next time you hit close。 Sure， I don't know what they do all the time。

 but they're able to ship changes。 I feel like it's every day。 It's probably not every day。

 but like at least once a week。 It's like oh Discord has to do a quick update。 Like okay， sure。

 That's fine。 So a lot of our tools are built around this idea that' want be able to update them frequently。

Now， that's bad if you run security software that crashes Windows。

 it wasn't about last year and 2024 was last year。

![](img/99b805e078af23e749c8dc0d4f3e22e3_19.png)

wasn was it cloudstr， I that what it was cloudstr？Out of， yeah， yeah， yeah， yeah。 This was it。

It has a Wikipedia page。 Now， July 19， the day which will live in infamy here。

 they did an auto update on their software and bricked 8。

5 million crashes or systems because theirs updates sucked。It was a quick fix。

 but you had to go touch every computer。Which is kind of hard， like， for these， like。

Kiosk style computers。 So it's a bad day for tech support。 So again， it's， it's the pipe dream right。

 Con deployment is ideal that we can get software out there quickly。

 but it also has its downsides that if we screw up， you screwed up real bad。

There's well known ways to not do this here。 Like you might deploy to maybe like 5 per of your customers and make sure 5% of your people aren't screaming at you before you roll it out to 100% of people。

 We don't know why Cloudstrike didn't do this。 They're stupid and we can make fun of them now because it happened to them and not to us。

But again， that sort of thing。 So just be careful right And that's the fun piece of software engineering where we get all these processes and tools and techniques and things around not just writing the code being a code monkey but all these cool things of how do we get software in people's hands。

 which is a lot of fun。 So this is the stuff I was interested in and worked on an industry doing what we call Devops sort of things。

 how do we operationalize all of our software。 So that's good stuff。😊，OK。



![](img/99b805e078af23e749c8dc0d4f3e22e3_21.png)

We were we oh testing right and getting our test passing。 So for the project。

 you'll be doing unit tests。 half your points come from actually testing your code。

 So you're like you get points just to make sure that your code works。

 which you should have been doing anyway， but I want to make sure you can actually write unit tests。

Probably no one else will ever ask you。 I don't know that for sure。

 but it's good to do whether or not you want to go through the rigor or role of having a test class。

 Sure， that's fine。 The other really nice thing that lets you do。

 And one of the cool things with this idea of a solution is one or more project。

 When I build this solution， if this works soft。😊，Can't talk wait me a second。If this was software。

 I was shipping to a customer When I build it， I exclude all of the test code。

 None of the test code goes to my customers。 So in the release process， right。

 you've got a build and you've got a release。 I don't know if you've ever touched release。

 Where is it here。I was probably in the configuration manager so you can build a release version instead of the debug version。

 Everything we' have ever looked at was bin debug instead of bid release。

You you remember looking at any of that stuff， says show Explorer？嗯。Yeah's here's the debug bit。

 here's my actual object file executable。 where that's not executable where to go。

So just the object file， it's been a little while since I played with this sort of stuff。

Link file yeah， all sorts of ugly things in here。 I it in this one， this X 64。Yeah， there is。

 here's my executable here。 So if I wanted to give this executable to someone。

 you probably don't want to give them your debug version。That's all。 It's got extra stuff here。

 that you generally don't want them to have right Nothing says you can't。

 but you can build it in a way that excludes all the stuff you don't want them to have。

 which is nice。 So having a separate project to organize those things is really cool。O。All right。

 if we got through that， we flip back over to the other one then let me go commit this so here was。

Let me skip the week two stuff for now， so when you commit things。

 you can commit just certain files at a time if you want your snapshots to look a certain way。

 just like how that one looks here， here's tests。Testing。Sorry，' one second。

My wife called she knows I'm in class， so hopefully nothing's like actually wrong。Cool。I don't know。

Let's soon she goes back。So now that commit will just have just those files。

 I can come back and add these ones here in a second。So here's week two。Commit and push。

How far did you guys get with inheritance？Not at all， you didn't do any inheritance， okay？Anybody。

 yeah in 10 or 150， did you do inheritance？Yes， you did。 Okay， so some people did。Sure， that's fun。

If you didn't， this will be brand new and it'll be a little awkward， but that's okay。

 we'll get through it it's got a little bit of time here it'll probably work。



![](img/99b805e078af23e749c8dc0d4f3e22e3_23.png)

Oh excuse me， so let me actually pull up the Zybooks here because why not？My books。 I want my。

Not that one， certainly， not that one。被边就。Oh， it does have unit testing， right？

They probably didn't use the。You test class， though did they。What did they do， Bad tests， sir。Okay。

 they just wrote their main file， yeah， they just wrote their own portman testing， that's fine。Sure。

 right wheres。But in here， so I was making sure it's in this section， is it not？よし。Stthetic。

Oh it's in chapter 10， I'm really confused folks， I'm tired。We get to， O。

We don't do inheritance until chapter 10。Well， it's good I looked because I was going to jump ahead a bunch so we can just do chapter six。

So our pointers will be a little bit more boring， but that's okay we're not doing inheritance。

 they'll be much more fun when we do inheritance。嗯。This is good to look， good to look。Alright。Hos。

 constructors。Separ files， overloading initializers， this。 Oh， yeah， there's a section for this。

 Someone said that they didn't talk about this before with your this in the arrow notation。 Again。

 I like using it。 Some people don't。 And that's okay。 I like when my names match， right。

 So if you make your names match， then you got to use your this。

 You don't have to use it if they don't match。 But that's fine。

 You can use it anyway anytime you want。Operator overloading for the interesting。

 We'll do some operator overloading for the project to say， hey， I want to。

Say this is what the plus does for my class， so you can take one instance of it add another instance of it。

It doesn't make sense for every class。But for some classes。

 it can make sense we can do operator overloading。Vectctorors， why do we throw vectors in here。

 This organization here is a little weird。 I'm sorry。 Did you talk about static。

Data members and functions。Okay， that's okay。 So we we。

We cover some stuff and then we come back to it later right I've done 150 before so it's just weird how different it is for all of you because I thought we all covered the same stuff in 150。

 but that's okay that's why we've got it here。So let's look at some static things to start and we won't go super。

 super far with that， which is nice， we don't have to give two big。

 so we can do operator overloading and we can do static data members that sound good。Okay。

 the comparison operators， these are fun ones too。So if you want to say how you define if two things are equal。

 this one's a really good one here， so this is the Boolean operator。

 I just want to steal their code because it makes it easier to type and' me having to do this myself here。



![](img/99b805e078af23e749c8dc0d4f3e22e3_25.png)

All right， so let's go and add another class here， let's go add a header file。U。And we want this one。

 how about we had chair， so we a chair file here， so we're class for chair。And we private section。

 we got our public section。Private section， we probably have a string for color of the chair。

IInclude string， your seafo sauce is stupid。Cute string。W doesn't use strings。 Okay。

 so we got a string for color。 We probably haven't。Sae face。Standard， okay。

 there's a standard that's in the standard library。

 Why we have to include it in for maybe the height。Of a chair。

 because the chairs can have different heights here。

 and I would strongly encourage you to anytime you're using a unit of measure。

 tell me how you're measuring it。RightSo include that in the variable name to make it very clear。

 this is height in centimeters or I'll just do c because filling centimeters really patch here。

 So I will specify my height in centimeters for this chair here because that's useful information to have if you say height of a chair is 12。

 12 centimeters is wildly different than 12 inches， which is very different than 12 me。😊。

RightThose sorts of things cause rocket crashes， believe it or not。

 because Americans are stupid and we still use our system。

 we haven't converted the metric yet and we crashed a rocket because of it。

 We work with international people all the time。 and like someone forgot to convert to metric。

This was years ago now， but still， it' always depressing。So things about here， got height。

 we got color， that's probably fighting for now here。

So that we want a chair constructor that takes no arguments or we can take some arguments。

 and maybe to take a color in an in for height。And for height。In centimeters here。

 we'll see my this color is the color。And this heightened centimeters is the heightened centimeters。

And I mean， you're getting set methods， oh goodness， I don't want to write get set methods for this。



![](img/99b805e078af23e749c8dc0d4f3e22e3_27.png)

I'm not going to， we're going to make chatbot right now。Is that okay。Okay， no one no one yell old。

 that's fine。

![](img/99b805e078af23e749c8dc0d4f3e22e3_29.png)

Doesn' it does it give me the generate one of these？Tools generates it for me。

 it does not quick actions， no， that's fine。

![](img/99b805e078af23e749c8dc0d4f3e22e3_31.png)

Lame right， get and set methods for。The attributes of this class。And sure well。

 here's my entire prompts here， so we'll drop it in the code comment here。



![](img/99b805e078af23e749c8dc0d4f3e22e3_33.png)

This was UNGPT。I don't care if the format thing is pretty or not， it doesn't matter nobody cares。



![](img/99b805e078af23e749c8dc0d4f3e22e3_35.png)

And we get NSet methods ya。

![](img/99b805e078af23e749c8dc0d4f3e22e3_37.png)

Look at that， it even left me a comment and letting me know this is the Gi method for color in case you can't read Git color。

It's the dumbest thing， like I don't understand why someone would think that's useful。

 but Chabot loves stupid comments。So which is helpful because when you give me code full of stupid comments。

 I assume Chabot wrote it right because you guys don't have stupid comments because I've never asked you for stupid comments and you wouldn't put them in if I didn't ask through for them。

 right？Everyone smiling and nodding， if you add comments， I I apologize。

 I probably won't make fun of you much。It's okay。 If it's a useful comment， please add it。

 You're welcome to add useful comments， but any comment that says this is the Gi method for color。

That's why it's stupid and I make fun of it， right， is that I'm not okay。I feel bad sometimes。

 but that's fine。嗯。是。Oh it even did fun things for us here。

 So this is a constant string reference to new color。For setting， sure。

 you give me the string reference， you don't need to give me a copy of it， which is nice。 Sure。

 and I'll set that equal to it a constant value here。 set the height and centimeters。 Now。

 this one we care about。 this one's a little bit more interesting， right。

 One of the things our class should do is maintain its integrity。

 You can't have a chair with a negative height。 physicsyic wants a word with you。 right。

 It just doesn't happen。 So want to check， hey， if my new height in centimeters is greater than 0。

Now I'll go set the height here。If it's not to do。Exceptions。

 we'll deal with it next week with exceptions， we'll come back to it。But if it's less than zero。

 I'm just going to ignore you。It's not ideal。 Andll next week we'll talk about the right thing here。

 but that's fine。 So setting， I don't care what the color is right you can give me anything because I don't know all the names of colors when you read a box of crayons nowadays。

 like I guess somebody needs a job at Cola to come up with new new words that sound like colors。

 but like。And there's no list of red， green and blue， like if you had。

 you can have a red chair or a black chair or blue chair sure。

 we can validate it was red blue or black。Sure， it doesn't matter at this point here。

 so set the color anything you want， we'll pretend like it's probably a color， right？Cool。

 so we got those ones。 That was a lot of extra white space there。 That's fine。 Now。

 how do we compare chairs， right That was the whole thing we started with here。

 So I'm me go back to our side bookss and shamelessly steal this here。😊。



![](img/99b805e078af23e749c8dc0d4f3e22e3_39.png)

![](img/99b805e078af23e749c8dc0d4f3e22e3_40.png)

So we're going to add an operator overload for chair that says， hey。

 I want to compare two chairs here。Why is it yelling at me here。

 too many parameters for this operation？不罪。Did Im not， am I missing a semifold in somewhere。

 what's going on？You like， it shouldn't be missing too many parameters。



![](img/99b805e078af23e749c8dc0d4f3e22e3_42.png)

What we do wrong？Oh yep， so sorry， this was outside of the class code here。



![](img/99b805e078af23e749c8dc0d4f3e22e3_44.png)

That's right。Now it's happy here， so we're going to define how we define this operator outside of the class。

 why is it outside of the class code？

![](img/99b805e078af23e749c8dc0d4f3e22e3_46.png)

Is that right？That one feels weird。

![](img/99b805e078af23e749c8dc0d4f3e22e3_48.png)

I guess sure。 we'll just smile on。 That's fine。 We'll go with it。

 So to compare then I want my gi height in centimeters。

If it matches the other git height and centimeters and by git color is equal to the other git color。

And left hand side， right hand side， I feel bad with these notations， but sure， LHS， left hand side。

 RHS right hand side， so the left of the equals， the right of the equals yeah。I think I'm not sure。

 but I vague remember that its outside the class and you have to do something on top。

 you necessarily using namespace。

![](img/99b805e078af23e749c8dc0d4f3e22e3_50.png)

Let's see。I don't see anything in here。It's been a little while and honestly I didn't practice it beforehand。

 so we'll try it， maybe it'll work if it doesn't then we'll go Google and see what's going on here。



![](img/99b805e078af23e749c8dc0d4f3e22e3_52.png)

Do think Chappa knows， what's asked Chapba？Let's ask the chat bot， here we go。



![](img/99b805e078af23e749c8dc0d4f3e22e3_54.png)

喂。Outside of the class scope。不 find out here。Maybe we made it think real hard。Wow。

 it's on the struggle bus。Wch chatCT， you're supposed be smart。Hey， there we go。It's common practice。

Symtry flexibility it sounds like it copied off a textbook somewhere。

A non member function you allow to work symmetrically。

 so left and right and right will work without conversions， Okay， sure。嗯。

Comparing a chair object makes sense contextually。Sure。嗯。Works with encapsulation， sure。

Implementation convenience。Look， it even wrote a for。 How fun is that to find outside the class。

If chair 1 equals chair 2。That was not super helpful。

 or you can keep it as a friend function with access。Here。There we go。



![](img/99b805e078af23e749c8dc0d4f3e22e3_56.png)

Sure， that's fun。Let's try and see if it works。 So we've got our chair header files， go add a new。

 Do we have a source file in here。 There we go。 So let's include chair。

I don't think that was super helpful， was it chair？Let's make a chair。Chair。Eirric's chair。

Is color is this one red， I had to come look red， and it is probably like。

50 centimeters off the ground right now。 It's not super high off the ground like another chair。

 Bob's chair。Now， if we want this to be not equals， right， we'll give it something other than that。

 How about blue and。50 shouldn't matter to anything here。

And let's print and see or if if air to chair。Eric's chair is equal to Bob's chair。Print。

gonna see out。Equals。And line， otherwise。See how not equal。And they shouldn't be equal， right？

Not equal。 Alright， easy enough。 And let's go make another chair here。 Then。

 Let's see if we can get one that is equal。 So another chair， I don't know， matching chair。

Red and 50。And let's see if Eric's chair matching chair。Match here。Matching chair。



![](img/99b805e078af23e749c8dc0d4f3e22e3_58.png)

And we get the R equal， yay， so we're able to say this is how you can define if two instances of a class should be equal or not。

It's kind of useful， depending on what we want to do here， because without that。

They're only going to be equal if they're the same reference。

They actually literally point to the same one， we want to say do the values match are the equivalent here。

 but not the same object in memory， which is Max and this will be very useful to do a lot of this later on when we start getting into similar the data structure。

 sort of things， determining if something equals something else is very helpful as we go。



![](img/99b805e078af23e749c8dc0d4f3e22e3_60.png)

That one's lots of fun and then how about some of the comparisons right should we do like greater than or less than。

 right？I can say operator less than。So on this one here。

 we don't care about the color at all to save is less than or greater than or maybe there's like one super color that's better than the rest。

 but that seems slightly far fetchtched。Here， so all we want to do that is compare。

The heights and say， okay， is less than if left is。Less than the rate。Cool。

 and then we can also compare less than or equal to， I think we can get that one right。

 less than or equal to sure。We could compare or。Yeah。

 so this is overloading Y so we're overloading the operator operation for our class so the default version is going to I don't even know what it does with less than it might be like is the memory location less than I mean it's not useful if you don't implement it here。

Yep， all right， so less than and then how about a greater than here。Now。This case。

 it's really easy to flip the greater than if you want to get fancy。

 you could do less work and then call your less than function， but as a not。

 right if it's not less than or equal to， it's got to be greater than。

It gets to be a little awkward and confusing sometimes。

 but if you're comparing like seven different attributes， that's kind of nice and helpful。Again。

 maybe just consider。Laszy， not。Less than equal to means it is greater than。Just consider being lazy。

 but at some point it hurts your head to think about， so we'll just go this route here。

And then one more greater than or equal to is the opposite of less than。

And we's going to go from there。We got the operator equals。

 I don't remember if we get the not equals for free or not。 Let's see。 So how about not equals。Yeah。

 it doesn't。 Okay， doesn't match the upper end。 Okay， so that's good。

 So we got to go add our own not equals， right。Now with the not equals。Operator non equals。

Then we're going to work for us。 So then can give us。Let'stra。Oh man。

 we have too many parentheses here。With this one now， I would definitely recommend being lazy。

 I'll to say not left hand side， equal right hand side。op sorry not啊。No。

I don't get to parenthesesisesis， come on， let me be lazy。辩护人有。This one just do the knot， right？

That's probably fine to be lazy。Opposite of equals is not equals。

 that one should work out pretty well for us here。 and then we should be go to compare our not equals。

Great compare equals pair less compare are greater than。 So any of the operators you want， you could。

 I think you can overload like modulus of other nonsense。

I don't know what one chair mod another chair would be。

 you know the remainder of dividing one chair from another， but sure。

 what is multiply one chair by another， I don't really know maybe if you get to like geometric shapes that might make sense。

 but at that point I'm a little confused。So overloading our operators is really fun。

 why are some of these blue？So I get distracted by the weirdest things， I'm sorry。

 I don't know why those are blue those aren't， but it should be fine， does it run oth build errors？

Okay， I never finished this one here then not equals。Constant。

Is that one not working is why I thought it was。What was the error？All right。

 I got to start at the first one here， sorry， missing a semicolon。Operator less than。

Everyone looks fine。Okay， well that explain why it wasn't blue because I didn't actually understand that。

 is this not it for the operator？I comment this one out， does it work？It does。

 my build errors go away。

![](img/99b805e078af23e749c8dc0d4f3e22e3_62.png)

I don't know， overload。Load the not equals operator。



![](img/99b805e078af23e749c8dc0d4f3e22e3_64.png)

Let's ask the chat button。だ second。Missing in parenthesesis？First one， but then it is。This one here。

For the not equals。AllAll the way on the right， I'm super confused， has's a parenthe。

 here's a curly race and there's not a late second。就是 closinging。Oh my goodness， curly bra， okay。

 okay， thank you， goodness。

![](img/99b805e078af23e749c8dc0d4f3e22e3_66.png)

Is that now happy？The run。All that for curl it was like seven errors for stupid curly brace。

 I told you folks I'm tired。

![](img/99b805e078af23e749c8dc0d4f3e22e3_68.png)

I'm sorry。Let's tryry ED， there we go， reform that。



![](img/99b805e078af23e749c8dc0d4f3e22e3_70.png)

2。CoOkay， so we didn't we didn't even need your code。

 go wait chat bot if you're still thinking anyway or something， maybe we broke get here。



![](img/99b805e078af23e749c8dc0d4f3e22e3_72.png)

Is that good enough， okay， I'm tired， can we quit a little early？Okay， it's been a week。

 so operating overloading next week， we'll talk about exceptions and pointers。

 get to our first project dealing with pointers。 Lots of fun。 We'll try and make my computer crash。

It hopefully won't actually crash which a lot of fun because you can do bad stuff in C++ should be a lot of fun I'll see you folks Tuesday。



![](img/99b805e078af23e749c8dc0d4f3e22e3_74.png)