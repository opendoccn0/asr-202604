# 【全集】北卡罗来纳大学-CS必备开发工具链-中英字幕-1080P-p10-Lecture-10---集成开发环境与开发者工具--BV1JBX5BMEWX_p10-

All right， everyone is now 230 so we can get started welcome back to another week of call 290。

 this is lecture 10 and we're starting off with a new module today and this will probably last us for the next three weeks or so on Deb tools and we'll be talking about what this means developer tools but generally these are different these are different tools that you use to help you as a developer and they'll be a lot of different topics over the next three weeks。

But first， we're going to get started with some announcements。 So again。

 there was no homework for the last week。 so just remember that the final project proposals due date is coming up。

 there's still a lot of time to work on it and this is submitted through gradecope and if you open gradecope。

 you can see the instructions on how to get started with this and also I think I do have a slide on this Yes I do so just a reminder of the timeline here。

 So the project proposal is is the first item that is the first part of the final project that is due then we have kind of the progress check for the tutorial you don't need to finish actually this is not like you don't need to get the tutorial to 100% completion nor is this really factor of the grade that this is just for you all to make sure that you're on track that way you don't put this off until near the end of the semester when I know a lot of things pile up so that will be do the check will be due on November 15 and then the final project plan and the。

And everything will be due on the last day and we'll be opening up this stuff in a few weeks so you can submit it early too if you want。

And another thing we added here is if you are unsure if you've selected a track but are unsure which tutorial to follow or if you have any issues accessing the tutorials that we linked to。

 feel free to reach out to us and then also NoAA and I also should be here a little bit after class so if you still don't have a track feel free to let us know theres one thing we' going to be working on for one one or two specific tracks of people who've reached out。

 but regardless definitely check with us if you have any if you're unsure yeah。

 specifically sorry this is for if you stuck around like last class to talk to us。

 I think it was data science AI track that was one and cybersecurity was another I have a few things here a few different courses pulled up I just wanted to get your thoughts on so just if you have a moment。

 please sit around。Any questions about expectations here。Great， okay， and then again。

 this will be available。😊，the website Okay so again this is a reminder that the workshop introduction to APIpis is just a collaboration workshop between CO 290 and Ha and C is happening tonight at 6 pm in SN14 so that is the larger room on the other side of the building this is of course extra credit so we'll add 10% to your final attendance grade if you attend this is of course you can go above 100% in the attendance grade so it doesn't cap at 100 so this is a great way to to make up any points maybe on exercises or final project points in the future so highly recommend it there will be cookies I did confirm that hack and C will be providing some cookies so highly recommend it and this should be accessible to all students including those who are in comp 110 so this is a great way kind of a great way to get practice so some of the things that we talked about in the last two lectures。

 especially the last on servers and it's a very everything will kind of come together。😊。

This is a very real world practical application for how we use some of the things that we've been talking about。

 so highly recommend attending， if you have any questions， feel free to let us know also after class。

In addition， because I think there was a good question about this by email， you do not need to。

 I think the email， if you saw KMP's email that was sent out。

 I think it was slightly unclear because there was our workshop and then the Haensee registration link which was nearby you don't need to register for anything to attend so you can just attend this。

 you don't have to fill out anything you don't have to be attending Haensancy or filled out the Haetsee form to attend this so that's just something that we wanted to clear up。

But anything。All right。We're going to get started here and most of the lecture data will actually be done by NOAA。

 I did want to start off with one or two slides though because this is kind of this is getting everyone familiar with the terminology that we will be using today and you've probably seen this maybe in comp 110 and maybe 210 if you're in it right now but this particular lecture is going to be talking about IDEs and then also getting started with some developer tools So what is an IDE well IDE stands for integrated development environment I hope specialized software it's basically software that you use to write code so in comp 110 you've probably use VS code and we've used this in 290 as well and visual Studio code is the most common most beloved IDE it's used for many different types of projects。

 many different types of the programming languages and you'll see it you'll see it here。

If any of you are in compP 210 or even potentially in 301。

 although there might not be too many 301 people here。

 because I think the class conflicts by five minutes， they use this ID called Inge。

 some professors might use something called incs but similar and those are used for Java applications and there's a lot of tooling built into the software for Java if you got started with getting started tutorials for the final project。

 you may have also seen Xcode or Android Studio， these are also software。

 you can download and you can code on and they have specific use cases。

 so Xcode you can develop iOS applications and if you are in 211 or 301 they'll be using this in next semester section of comp 433 which will be mainly iOS development and also the regular 433 that happens most of the time uses Android Studio for developing Android applications。

And there are many， many， many more， you all have probably seen， even in some classes， for example。

 if you're in the statistics， statistics classes， you may have seen like Jupiter and Jupiter notebooks。

 those type of things， there arere many different types of development environments。

Now the key thing here is that each IDE as we saw with Xcode and Android Studio and IntelJ and all these different types is that often they are designed for a specific use case right so for example。

 Xcode and Android Studio are for developing mobile applications and therefore when you download these apps and like Xcode and Android Studio and actually try and run them。

 it also comes with， for example， simulators so that you can simulate iOS on your computer and it will have the little virtual phone that you can play around with same with Android Studio and Java has I mean IntelJ has various things for Java as well。

Now even though all of these software， all of these IDEs have these different features。

 most of them include a common set of features that you share across all these different IDEs and these are the dev tools that we will be talking about these development tools and they just make the process。

 the development process， debugging， etc cea， writing code significantly easier and we're going to be talking about these today。

 so I think I'll hand it over to NOAA to introduce these awesome thank you Jay。All right， so yeah。

Starting off here， we're just gonna look at this top line， find bugs in your code。 So everyone。

 any bit of code that you ever write will probably have a bug in it if you're able to write perfect code the first time without bugs。

 I honestly don't know why you're in this class。 It's kind of crazy but yeah and also off to the edge here before we get started it's a nice little picture on know has anyone seen this before。

 Raise your hand if you've seen it。😊，Okay cool okay a few people awesome So yeah this is actually a really old picture。

 This is from back when computers used to take up basically entire rooms and stuff and there was this one instance where Grace Hopper actually who the Grace Hopper convention is named after was going through a computer and found that a moth had actually gotten into the computer and caused it to mess up so there was a literal bug in the computer and she annotated the first actual case of bug being found so kind of funny that it's not actually where it comes from it was used well before that but just something something cool there。

😊，So yeah， so when we write code and it messes up right we call it a bug and debugging our code is a big part of what we do right I even say that I think a lot。

 a large very sizable portion of writing code is just figuring out where bugs are and trying to get them out and so I've laid out here a few approaches you all have gone through and you're either in 110 right now we've gone through it so you've probably had to take all these approaches at some point but these are just three sort of main overarching ways to debug code there's code tracing which what I mean by that is just looking at your code line by line and manually without even running it on your computer you know just trying to go through see what the logic is on every line how your codes gonna act。

You have print and log statements， so these are these are a really common one I'm not going to lie you probably use these more than I should。

 but you know you'll have some sort of print like print some value here。

 another print value right here to just see how that value changes throughout your code and sort of get some live feedback。

And then at the very bottom we have using a debugger and this is what Jay was talking about when he said you know IDEs include tools。

 one hallmark of any IDE is that it's going to include a debugger。

 and this is a specific program made for a language that helps you actually dig into it and we'll take a look at some of the characteristics of this in a second。

嗯。But before we do that I want you guys our little attendance check for today will be just getting to groups。

 talk about these three approaches that are listed on the gradeScope assignment too and try and come up with a pro and con for each one and submit that in grade scopepe so when we come back together I'll ask some people for specific pros that they came up with for each approach to specific cons so that's all you can do it pretty formally just list them out on the gradeScope assignment。

Let's try and everyone can try and come up with these in their rows， whoever's in their。Yeah。

 and group up by Rose if you can。Allright， cool， so。Let's bring it in here。

 can anybody just by show of hands share a pro and con that you came up with third code tracing。

 I guess we'll start with？Yeah。Yeah。A lot of that can be part visualized and it's easy to mess up with。

二週聞。Yeah， great great answer so yeah for those you didn't hear a pro is that you don't need any outside tools right you're just looking at your code that's very true but a con is that you know if your code gets more complex it can be really hard to visualize to follow along So yeah。

 great answer same thing for print log statement pro con real quick。

It shows you exactly where your code。ing， but like it's go。You can't be exactly tell。

Yeah great so Pro it tells you you know at least you're getting some feedback from your code now you're seeing what the value is。

 but when something goes wrong， you still don't know exactly what's going wrong right it can't tell you everything so yeah great。

And I'll also add on to that， I think one con that you might see when you start taking that approach is that it can get really messy really quickly you'll have a ton of print statements you'll be commenting stuff out so yeah。

 and a pro and con for debugger。Yeah。嗯。The bridge is like。

That's okay yeah great so debugger it's easy to use right it's a tool made for this。

 but another good point that like if you have some sort of like loop or something right and it's like at 2 million iterations and it doesn't break until the2 million it can take a while because your debugger as we'll see the way it behaves it temporarily freezes your code execution until you tell it to continue so yeah great great answer and just to sort of generalize that a bit more the debugger actually when it runs programs will typically run them slower just because it's doing so much internally like looking at your program so in general it can just be a slower process。

😊，But yeah， all great answers。嗯。And here yeah， we actually go over some of that and here I've included just a little bit of example code to show that。

 you know when you use print log statements， you can get into sort of this nest of just commented out code。

 you'll be randomly sort of redoing things wrapping things in print statements you end up doing a lot I end up doing it a lot still and so this is why you know it works。

 it can work in like really quick instances， but when you're really trying to get into the meat of larger code blocks it can become very very messy。

So with that。We'll step into what the debugger is because as we sort of discussed right。

 it's sort of the ultimate tool for debugging when the other approaches fail so recall from Comp110 right programs fundamentally consist of a call stack and a heap right and that's all in memory but the call stack is our function calls the heap is like when we make new objects and stuff they're stored on the heat。

And so because that's all in memory， fundamentally what the debugggerard lets us do is just freeze our program at a moment in time and then look at that memory so when we pause our program we're saying like okay at some point I just want to pause it and just hold that call stack and as it is at that moment in time and let me look at it and so that that is at its core what the debugger does you'll see it has some other features but that is really the point because the idea is at any point in time you can stop your program and see exactly the state of it from its memory layout from the call stack。

And so the way we do that with the debugger is that when any line of code runs right your code goes top to bottom。

 we can add what's called a breakpoint which literally tells a debugger， okay。

 when you hit this line temporarily freeze， freeze our program and then show us the call stack and heap so we can stop at this point in time and look at our program and that is how you interface with any debugger。

 any debugger you ever use I think I could say that pretty confidently is going to rely on this idea of break points where you set them。

Primarily on just certain lines of your coat。And we'll see how that works in a second。

So this actually I'll walk everyone through this too because this will be the first time I think it's happening on a Jay's computer。

 but I put together a dev container so we could all walk through this together and see what the debugging experience is like so if you guys first open up Docker desktoptop make sure that's open and then we'll go ahead and clone this repository so let me actually Jay do you want to show how to do that and be clear。

So we'll open this。I'll go ahead and send this out in an announcement real quick in case you So one nice feature of a lot of IDEs。

 including VS code is that actually these IDEs have a nice integration with Gi with Git and GitHub so this is something that I'm sure that you've all seen instructions for in comp 110 and 210 and a lot of the terminology like push and pull and commit and stuff are all things that we have learned in this class。

 but I can kind of show a demo here of how you can use VS code to interact with Git repositories so。

Let me see in to clone them。 So I'm going to open up VS code here。Yeah， that that would make。

 that would make sense。 Alright， visual。Visual studio。Sorry， typing and holding mic at the same time。

It's not easy。Alright， there we go。 After some keyboard。 you have V S code opening。

 So when you open VS code here， this is a， I'll just， this is a project that's already opened。

 Let me just close the folder。 you should see something like this when you open V S code。

 and there's a button actually here in this start menu that allows you to open your normal folders。

 but there's also to clone and get repository。 And so instead of running clone commands in the command line。

 if you were to press clone gett repository。 It asks you then at the top for a URL。

 So you can take sorry， one quick thing。 if you're not seeing that if you're opening up VS code right now。

 it's on a project that you're already on。 if you go if you hit control N on Windows or command and on Mac or sorry command shift end you'll get a new window where youll see that option。

😊。

![](img/c8ed3863547af97b7e3045f67015c20c_1.png)

You can also see that in the files listing here， so under file new window and that will open this up as well。

 and I think there even be yeah there might even be options somewhere hidden here to find this。

But you can copy this link， so this is the link that was provided。 It's in the slide。

 I think no I sent perfect so we can paste that in here and press clone from URL and it should give me so these are these are my files so I can go to。

 for example， 290 issue should of a 290 folder and I can press select as repository destination and this is basically setting which directory do I want to clone this project into。

And so if I press that， you'll should see that。There we go。 There's， it took a little bit of time。

 There's a pop up。 Would you like to open the closed repository。 We'll just say open。

 And now you can see right here that。That everything can see trust will trust the author and you will now see that all of the code from the repository has been cloned to your computer So this is a nice shortcut without having to use your get cloned commands and again。

 just to remind you where this is if I create a new window。And press on clone Git repository。

 you can paste in the URL right here。

![](img/c8ed3863547af97b7e3045f67015c20c_3.png)

And I'll walk around and make sure that this is working for everybody and a quick sorry。

 quick note to after you do that， actually， I think ajas pop up。



![](img/c8ed3863547af97b7e3045f67015c20c_5.png)

Was here for a second， but when you do that you'll see a pop up that says like reopening container in the bottom right。

 go ahead and click that reopening container button if you see that if you didn't you should just be able to reopen the window I think maybe let's see。



![](img/c8ed3863547af97b7e3045f67015c20c_7.png)

![](img/c8ed3863547af97b7e3045f67015c20c_8.png)

Okay， yeah， so if you get this pop up as this folder contains a dev container。

 go ahead and hit reopening container right there。Okay。

 cool sorry about that we are back up and running now so yeah just go ahead and we'll follow along on here。

 we don' you don't have to do this on your own。But yeah， so if this did work。

 you would be in this terminal right now where we have these a few preconfigured projects that I've set up。

 So we'll first look at debugging。And。What I have set up for debugging here is here's an example of a factorial function。

 you've probably seen one of these before， maybe written one。

 if you don't remember what factorial is for math， remember it's just like multiplying a number by all the numbers before it's like three factorial is three times two times one。

 that's six。嗯。And so。Maybe if if you're looking at this。

 you might even be able to see right now why it's not gonna work I intentionally put some bugs in there。

 but here's just an example program。 And so we'll go ahead and run this first and we'll see factorial of5 So five factorial is supposed to be 120 but if we run it we'll see okay factorial of5 is zero that's definitely not right So like I said before。

 we can start doing sort of print things we could wrap this in a print。

 we can say like result print and a whole bunch of stuff but it's gonna get really messy really quickly So to use the debugger remember the break points are how we tell the debugger where to freeze So the first step and ever using a debugger is figuring out where you want to pause in your program。

So for this example， I'm going to say， I think this line right here when we're actually doing the calculation for the result。

 I'm going to place a breakpoint there and if you're following along the way a breakpoint works。

 you can just go on the number side in your IDE in this case VS code you just click and it adds this little red circle and that's node a breakpoint。

And that's it。 so now when we run this through a debugger。

 it's going to go ahead and freeze on that line for us so the next step is to actually run the program with a debugger。

And to do that we can come up here to the top right。

 click the dropdown and so right now if we just click Run。

 it's not going to respect the breakpoint it's not running with the debugger。

 it's running it normally， but if you come down here to Python debugger， debug Python file。

 you click that。嗯。Then we'll see， okay， now let's run it with a new bugger。

 And we get this really weird U。 So don't don't worry， it can look like a lot at once。

 But really all this has done is it's gone through。 It's executed our program again。

 but it's frozen on this line for us。 And we can tell because it has this little yellow thing。

 It makes a line yellow。 It says， okay， I've stopped right here。

And remember the point of the newbugger is to be able to freeze our program and then look at our heap and stack so if we come over here to the left there's quite a bit of stuff here。

 but all we need to look at is the thing called locals。

 which is our variables that are currently on the stack。And call stack right here。

 which tells us so this one's really simple right， we're just in the main or we're in the file。

 we call factorial， so our call stack isn't very deep， it just contains our called the factorial。

But if we look at locals， this is a good part now to look at because we can see all the variables that are within our current scope so if I look at I right。

 this is the I and range， if I look at n that's a number that's been passed through to the function。

 if I look at result that's this variable right here and so that's the point of the debuggers that it lets us sort of freeze in time and look at。

The first the values of these variables at this point in time。 So now what I can do is remember。

 we're inside of a for loop here。 This is going to go from I and range for I and range n。

 So that's going to iterate n times。So if I actually say， okay。

 let me see what happens on the next iteration of this for loop， I just tell the code。

 tell the debugger， continue executing now until you hit this breakpoint again。

 And so what will happen right， this line is going to execute and then it's going to go back up to the top of the for loop and execute this line again so it'll freeze once more。

But keep an eye on these variables right here when I do that。

So I can continue and look at that so I just updated to one and is still five right and didn't get changed and result is actually still zero even though we did result equals result times I so that's probably your first clue here into what's wrong if I do it one more time。

Now I is2 we're on the second iteration result is still zero。

 so the issue here is that right I initialize result to zero so that every single iteration is doing zero times whatever I is。

 And so we're just getting zero out of that。 So that's sort of our first clue into what's what's gone wrong so we can go ahead and change that And so I'll go ahead and prematurely stop my program I'll just hit this X or this red square up here。

 that means stop。And so I'll do that and I'll make my change to my code， so let's start， okay。

 let's say result equals one。So now we don't get into that zero multiplication issue anymore。

And I can come right back up here， remember my breakpoint is still here。

 I still want to look at what results being said to every time。And I can hit this button again。

 which now you see the debug symbols means it's going to be run with a debugger。

So it's running our program right， running normally and now this has hit the result line or the hit line four。

 so it's going to freeze right there， and now we can see result equals 1 I equals zero and equals 5。

Okay， let's step through。Okay， now I just updated the one， but result equals zero again。

 So what just happened。 Well， our I， the previous iteration was0。 we're doing result times I。

 So we got zero again。 So that is a bound error。 So I'll go ahead and stop real quick。And I'll do。

Instead I'll do range one to end because remember range starts at zero by default。

 so we're doing result time zero for the first iteration that zero out there。

So we'll go ahead and start。And what we can see here is now if I step through。I equals 2 result is 1。

 That makes sense It1 times 1。 Okay， now result is 2。 It multiplied 2 times 1。

Now result is six it was two times three times well and it looks about right and what we could do here is also I want to say。

 okay， go ahead and continue running it to the end， I actually just want to before you return result。

 I'm gonna add a breakpoint right here to tell it to stop and this is one thing you can do with the debugger you'll notice that you can add and remove breakpoint whenever you feel like it so even if you're mid running your program。

 you just drop a breakpoint， you see okay I want to see what happens actually on this line now so I'll remove this breakpoint I'll just tell it to continue。

And so now we get to return result we see result is 24 so that's actually not what we want we won 120 and we can see I stopped at for n equals 5。

 that's our issue too range is not inclusive on the upper end so we actually need to add a one into that as well and so then this should return factorial so that was a lot of like factorial specific debugging right but the point is that the key takeaways for this example I wanted you to see was that you can drop a break point on any line and while you're running the debuer you can also sort of dynamically change where you want to stop。

Look at。If we go ahead and play through， we see factorial5 is 24。That was not what we wanted。

 but since I made that code change， it' be running one more time。And we see， okay。

 we've paused in this line return result equals 120 and we'll just play through that Okay。

 it got it right。And so the point of the debugger there right was that we could have wrapped every single time we wanted to look at a value。

 we wanted to see what result was， what end was we could have done sort of the equivalent like print。

Right， print。Result， and then we could have done a print result after。

But it gets really hard to follow。 We don't know。 we don't have precise control over the program right This is just going to run from start to end。

 It's going to go through all the four loop iterations basically instantly。

 We're not going to get very good feedback。 So the debugger。

 I want to stress this the sole point of it is that it lets you freeze your program at a moment in time and look at all the variables。

 the call stack， everything that your program is using at that moment。Yeah。

 so any questions about that was it clear the process of using a bugger of using a break point。

 running up to that break point， and then telling you to continue from that break point or stopping your program in the middle of it？

Is there any part that was unclear， anybody curious about any part of that？Cool。

 and sorry I know that' it's a lot to see， especially if you're not following along I'm sorry if the container didn't build for you that' I was really hoping people would be able to do it too because it's kind of weird to just look at But as you start using I'd encourage you for any more assignments that you have try using the newbuger and intelligent it's built in it's very nice and easy in VS code you can see it's built in for Python start using it when you run run your code。

 even if it's not like bugging， you can still sort of posit and see sort of oh what's my code like right now。

 just to get a look at things like that and get more comfortable with the newbuger。嗯。实是。

I bring it back。三。

![](img/c8ed3863547af97b7e3045f67015c20c_10.png)

いますや。

![](img/c8ed3863547af97b7e3045f67015c20c_12.png)

그个。S。Well， let's go off for this for now。

![](img/c8ed3863547af97b7e3045f67015c20c_14.png)

Okay， so a quick recap of the debugger。

![](img/c8ed3863547af97b7e3045f67015c20c_16.png)

Yeah， that's refresh。 The one help。Actuallyly my internet just be that might be part of the problem why don't you just project again？

Yeah。Yep。Oh， I think it's back Okay， cool Okay， Okay， so a quick recap of the debugger。Right。

Thebuggger lets us freeze our program wherever we want right and on top of that we can look at all the data in the program at that point in time and we can add and remove break points while our program is running right you're not always going know everywhere you want to look at beforehand but as you're running you sort of get curious about something like you had to know the break point and you're good。

Can anyone see sort of a problem with this though， and I'll go back to the code， well， geez。

 maybe I' see if。嗯。So we come back to okay， well I'll。I'll see。



![](img/c8ed3863547af97b7e3045f67015c20c_18.png)

Okay， cool。So if I look at the code let's look at right here right to actually invoke the code。

 we still needed some sort of like initial call the function right。

 can anyone think of you know what if I want to test it on a lot of cases right what are we going to have to do for that？

Just shout it out，Yeah。Right test function。Exactly。Yeah。

 we'll have to write an individual call for all that。

 We're gonna to have to do print factorial of what6 is factorial of 6，7。

 we want to check for negative numbers for zero as well。 it can very quickly sort of become a lot。

 And you'll notice at that point， our file starts to become cluttered right ideally。

 we just want our file to contain just just like the logic for our thing we don't also want to be testing it in here right and on top of that。



![](img/c8ed3863547af97b7e3045f67015c20c_20.png)

The bugger has no way。Of consistently replicating tests right so especially if you think of a situation where like we're getting some sort of input from a user right we're going to have to type that in every single time we're testing I'm sure that's something you've probably encountered in 110 where you're testing。

 you have to type the same thing every time it gets really tedious。

And to verify that the output is correct， we have to manually do that。

 we're looking at it we're saying， okay，5 factorial is 120 were the one's double checking that It'd be a lot nicer if we could have something。

Where。We can test our code sort of automatically right or test our code in a more reliable and consistent manner and so what that means is with these simple functions。

 factorial is probably not the best example because it is a very simple function itself right and they're easy to manually test we just saw that。

But oftentimes we'll have sort of more complex data that we need to set up so you can think of like passing arrays or full objects through just some sort of function to see how it's going to act。

 And so that becomes very complex very quickly And also as the logic gets more complex our functions start calling other functions right so our function maybe calls like you get name on some sort of object and then that calls some sort of internal function itself and so it can get really nested really complex really quickly。

 And so what you'll see when you use a debugger practically is that sometimes your call stack ends up like exploding and getting really deep。

 And so it's really hard to test individual functions that way。

And it's very hard to narrow down exactly what's going wrong。So。To address that。

 we have this thing called unit tests， and unit tests essentially allow us to easily create tests for every single part of our code。

And they're called unit tests because ideally every test we write tests a single unit of functionality。

 which you can think of in your mind is just like a single function right。

 a single function is sort of a unit， it's its own thing。

 we want to test that single piece of functionality and make sure it works repeatably。

And much like IDEs specific unit test frameworks exist for every language。

 so Python uses a thing called Py test， which we'll take a look at in a second， Java uses J unit。

 Swift uses Swt testing， which is way better naming than these other ones。

 and there's a lot more for other languages too。And I don't want you to think as we go along with this。

 keep in mind right， unit tests and the debugger are not like actually totally separate things right we can still use the debugger when we run our unit tests。

 The unit test just allow us to set up our testing for our code a lot more simply where we don't have to manually call it or what we so manually call it。

 but we don't have to call it from like the same file and it doesn't get nearlyly complex It lets us sort of separate out our code in a nice testing code then our code itself。

And the same when I have questions on that， do you see how unit tests sort of fit into the idea there？

And how they can work with the debugger。Cool， can I see it thumbs up， thumbs it all thumbs down。打什么？

Good。All right， so unit tests we'll go back to the devve container for this one。



![](img/c8ed3863547af97b7e3045f67015c20c_22.png)

And if we come over to the files， you'll see， oh， nice， there's one called testing right here。

 So let's take a look at that。And ignore these files right here that say PC P test。

 all that matter right here are the stat stop PY and test stat StoppyY。

So Stop PY it's just a little example I made up， we have two functions in here。

 there's this one function that's supposed to sort a list in a sendingending order。

 so it takes a list in a list of integers and returns a list of integers。

sortrted hopefully and then we have this one called find median which will take a list of numbers uses the sorting function to sort them and then we'll take the median of that sorted list does that make sense to everyone everyone follow there。

Co。So like I said before right， we could test this by you know manually calling sort list ascending。

 but then right we get to this issue where now we're going to start sending up a bit more complex data。

 we need now some array of numbers， it can become really long， really quickly。

 and then what if we want to test in the case where the arrays already sorted。

 or maybe it's a shorter array， longer array， whatever it gets really messy。So like I said。

 Python has a thing called PyT and conventionally the way that works is for every sort of file that you want to test。

 you have a corresponding iss basically one to one with a file that's called like test underscore and then that so test underscore stats here if we come in here there's some text on here disregard that don't look at that right now sort of this extra this error it's kind of nasty looking Okay I can clear it cool。

All right。So the way that unit tests work right， remember they're meant to just test one thing and one thing only and so you just write a test for basically every single thing that you want to test。

 you write a test function and the way you write that is you also follow this naming convention。

 you do define test underscore whatever you want to test and that's how P test knows， okay。

 this is a test function。And so like I said before， here's some examples。

 so this is one that we just want to test sort we want to test the sort list asending function and so we have a nice little list right here that's out of order and what we do is we pass it to sort list as sendingending。

 take the return list and then you'll see this line right here and is anyone seen in the Cer before just raise your hand if you have。

Okay， great， great， so some familiarity for those who haven't seen it assert just means basically we're about to put a condition right after a and that condition is something that you'd see in like an if statement right it's going to return like true or false。

And so AserRT says。Assert that this， whatever comes after here is about to be true。

And what that means is if this is true， then this test effectively passes。If it's not true。

 it's going to error out， you're going to get some ugly stuff on your screen say， hey， whoa， whoa。

 that assert was not true。 So something's gone wrong。

 And so this is a really nice way of writing tests。

 We just write our code for calling our single function that we want to do or single unit of code。

And then we just assert that whatever's done is equal to what we expect。

And so this way we take care of the side of manually verifying our code where we don't have to。

 you know look at what's printed out in the terminal anymore and double check like， okay。

 that list is sorted， we know what's supposed to be returned。

 we know what you're starting with so we could do all the checking automatically。

And so you'll see in VS code， theres these nice little buttons right next to every test that is little play button。

 so if I go ahead and just click it， it's going to automatically run the test for me。

And we'll see actually here， so this is an example of where Tesco is wrong， right。

 it's telling us we just failed this assert was not true。And if we actually look at it。

 it tells us what we tried to assert just now and what that was was I really wish it had better syntax highlighting。

 but what we can see here is that we just asserted 953，210 equals01，2359。

And so this unit test has just told us， wait， wait， this functions wrong。

 and on top of that says this is what it returned， this is what it should have been。

And from that we can actually probably tell right off the bat， oh。

 the issue here is that it sorted in descendending order as opposed to us sending order。

 so we can sort of just very quickly hop back over。And see， okay， I mean， I did this intentionally。

 right， But if we just switch the sign of the or switch the direction of the less than sign and we run it again。

Okay， now we get a nice little green check mark and it says one past finished running tests。

 it's good。So this is a really nice way now notice how when we run this test now。

 there's no need for manual intervention， we could just trust that this code now works because our test case passed。

And so we can see that continues down here've now I'm now testing the fine median function in these tests and this one is for an even amount of numbers in the array。

 this one for an odd bound numbers in the array and if we see we run the odd one that passes if we run the even one that actually fails because the code's not written properly I was going to go into this a little more we could sort of see。

 but in the interest of time I kind of want to move on here to the next thing。

But yeah yeah one thing that I also wanted to mention here is that inVS code and this is the feature of a lot of different IDEs。

 but you will often write these tests across many different files and there might be many different functions and things that you're testing and there's actually a window here there's a tab on the lefthand side so there are all these options on the side if you press this there there's an option this is testing So I think if you click this it might be on the side of my default。

 but it might be hidden as well and if you press on the testing window。

 this actually gives you a very nice summary and a list of all of the tests in your project and you can see that for example I have my tests so I have this testing folder and then inside of the testing folder I have this test file and then these are the three tests that are inside of my or inside of my program so's click。

there you can run all of your tests at once so for all of the tests in this file you can just press the run button and it's going to run all three of them and you can even run all of them up here at the top as well you can refresh your tests if you add new tests it' will update this list and this is really useful because in large projects when you have dozens and dozens of tests and I'll say like for example the Excel the CSX website has I think over 100 or 200 tests it's very nice to have everything organized in this manner so this is a tab you'll see that once you click on it it'll show up like this this is a great way to organize the test that you write。

In addition， another thing I wanted to bring up here regarding unit tests is if you're in comp 110 and comp 210。

 I don't know if 210 has really gone into this too much， but actually when you submit to gradecope。

 it does something a little bit and it gives you that score out of100 actually behind the scenes the instructor in the Ts have run a bunch of these tests and so you're grade that autograder score is actually running a test file against the code you write and it's checking to see do all of these test cases pass so all those test cases that are listed in gradecope or actually individual test functions that are being run and then it's determining whether your code is correct or not so this says even a very interesting use case on the teaching side and you don't see this happening but when you are working on your projects there are a bunch of tests that your code is put up against whenever you submit to gradecope。

And that should continue even in column 301 and other classes even into I'm in what compile or no operating systems right now。

 530 same thing it runs tests even tests against our C code and I think you'll also find that even in these higher level classes too。

 we're still encouraged。We don't necessarily do it。

 but encouraged to write unit to test ourselves so that even before you submit to the auto grader。

 you can sort of get a feel of what parts of your code are working， what parts aren't。

 and that's just good practice in general。Yeah， thank you， Richard。



![](img/c8ed3863547af97b7e3045f67015c20c_24.png)

So we'll hop back here。So quick little overview so the debugger right that lets us look at our code during execution unit tests let us reliably test our code to make sure it's correct and reliably execute our code the same way every time right instead that takes out a lot of the guesswork of setting up our code getting it to a proper state and actually one more thing I do want to say about these unit tests very quickly you actually notice the same debug button that was up。

 you'll actually see four tests as well and this is where the two sort of meet right we have some sort of tests that's going wrong Okay well let's say we want to run that single test that test case。



![](img/c8ed3863547af97b7e3045f67015c20c_26.png)

And we want to look at， you know some value within the the function that I call。

 So it's going to call find median。 I've just gone back。

 I've simply added a break point to find median， this line inside of there。

 And now when I come back to test stats and I hit this run debu button。See starts up okay very nice。

 so now we get the power of the unit test where it's setting up our code predictably it's going to run the same way every time and we get the power of the debugger where now we can freeze our code and look at the instance of it under this test and we get list and we can go through that I'm not going to do that。

 but that's sort of where the two intersect and how the two can be used together very effectively。



![](img/c8ed3863547af97b7e3045f67015c20c_28.png)

So that covers quite a bit of it， but there is sort of one big part of our code left。

 and that is code efficiency， right？The unit test and debugger。

 they let us know see exactly our code runs， but it doesn't tell us how efficient it is。

 It doesn't tell us， you know， and in fact， it'll artificially take longer to run under the debugger。

 right， It doesn't tell us anything about the time taken。

 We can sort of get an idea of the memory it uses by like the variables that we see。

 but it doesn't give us very precise numbers。 So there's still a whole bunch of data here that we're just not getting。

And that is where this area called performance Profiling comes into play this is actually my favorite of the three that we'll go over。

 I think this is really interesting stuff and really worth even if you I think it actually applies to more disciplines that people realize which will touch on at the end。

 but you hear this a lot within the context of software engineering。

 but it also extends a lot to cybersecurity some other areas as well because no matter what when you're writing code you need it to run well so performance profiling at a high level。

 it just generally refers to the practice of seeing how our code uses resources。

 primarily time and memory these are sort of the two main things that constrain any program。

And just like IDEs and testing frameworks， there's many different tools depending on the language and specifically what we want to measure right in some cases we want to measure time a bit more closely and some memory。

 so we have different tools for them。And very helpful。

 a lot of these performance profiling tools will a lot will generate numbers。

 but on top of that a lot will generate graphs for us too。

 which give us a really good representation of sort of relatively。

 you know how fast is this part of our code compared to maybe this part。

 a whole bunch of visual information to really understand what's going on。

And the one that I want to dive into today right I want to emphasize there's a lot of graphs you can generate for code there's a ton。

 but there's one really common one called a flame graph that we to we're going to take a look at and what this does is it lets us see how long certain function calls sort of take relative to each other how long we're spending inside of certain function calls and that can sound a little weird right now。

 but what we'll see in a second here we'll generate one and we'll take a look at。



![](img/c8ed3863547af97b7e3045f67015c20c_30.png)

What those do， So if we head back to the dev container。

Our final example here is within the profiling， so I'm actually going to just close out these old ones。

And within profiling， we have this function or this file here called two loops。

 and actually I'm going to zoom out can everyone still see that in the back is that could。

And we have， I wrote this little file here just for my own reference。

 but first we'll look at two loops and what I want to do is just quickly look at this all it's going to do is write at our it just defines three functions。

 create string count in main， and that main it runs create string and then it runs count。

And create string all this does is it iterates a thousand times and concatenates whatever that number is。

 it turns into a string and then adds it to the end of the S string within that function。

 and so what that literally look like it'll be0，1，2 three。

 you basically get a list of all numbers  zero to1000 and then count what this one does is it does a similar iteration but then it does a multiplication by that number and sets n equal to that。

So just a quick raise of hands here， I kind of want to get a feel of what people think。

 who thinks when I run both of these， who thinks create string。

 this first function here is going to complete faster。

Raise your hand if you think that'll be quicker。And then raise your hand if you think count will be quicker。

Okay， good， seeing some non raised hands at all， that's fine， so we'll find out in a second。诶。

Anyone who said they thinks count counts gonna be faster， right。

 How roughly if you just had a ballpark， do you think it's going be。Let's see thumbs up。

 thumbs middle， thumbs down for if you think it'll be a lot faster。

 like significantly middle of it just be like， it's kind of fast then down if it's like maybe 51% to like 49。

Okay， so seeing a lot of thumbs up towards thumbs middles。

 that's great intuition that we'll probably see here in a second that it does sort of follow that。😊。

But right all we can do right now is speculate we don't have any concrete numbers。

 even if I run it on my terminal it's sort of difficult。

 the best we could sort of get is like maybe some numbers if we timestamp when we do things。

But what I'm going to do here is actually introduce this tool。

 It's called flameme Prof in Python so you can go ahead and install it in the dev container is pre installedstalled。

 But what it lets us do is Python has this built in。buuilt in functionality called C Prole。

 which lets you generate basically like a dump of like performance data on your program so if I come to terminal and if you're following along here。

 go ahead first change directory into profiling。So you can see our current working directory is Workspace L10 example Profiling。

And now inside of here， what I can do is Pais command。

 which is just going to run the two loops program and save the data to or save the profiling data。

And if we want to review this command just to go back to sort of CLI basics here right。

 we're calling Python， we're giving it an argument that says run the C profile module and then C profile。

 we're giving an argument that's dash0 or dash0， which means output。

 and then we specify this performance stop PRROF performance file or。Yeah， performance profile。

 and then we give it the name of the actual Python script you want to run。And so after we do that。

 we'll see we get this output performance。 Prof here， we can't actually open that directly。

 but what we can do is now use this tool called Flame Prof which will generate us a flame graph and so we can see that。

In one second year， if I just copy that over， that's going to take flamepro。

 it's going to take performance。pF， and then notice how we're using this here。

 this little redirection arrow， this is going to save the output of this command that would normally print in our terminal and put it into output。

 svG， which is an image file。So if we go ahead and run that， it completes very quickly。

 and now we have this output SvG。 So if I double click that and open it。

 you're going to see there's a whole bunch of text disregard that。

 Look at this preview tab if you're following along that opens。And we'll see here。

 I was just there a second ago， sometimes you can take a second to generate the preview。Yeah just。

Okay， that's taking a second。 Instead， I will open this in the browser。So。Okay。

 so if I come to profiling output。svg。I just dragged that into Chrome。



![](img/c8ed3863547af97b7e3045f67015c20c_32.png)

I guess I cant drag that into Ch for。Double click， yeah。Okay， there we go， great。

So we have this weird looking graph here and this the top part is called a flame graph。

 this bottom part we can actually disregard for now， So everything that's purple and down。

 don't even consider that What we want to look at is just the yellow and orange part up here and I'll go ahead and give it to zoom。

And so what this actually represents is it's called a flame graph because when you start getting more complex programs it sort of looks like flames with the coloring and how just it ends up generating right now it's more just sort of a rectangle。

 But what this does is every layer in this is some sort of call to some sort of function and so we'll see there's these bottom ones here built in methods module this is actually Python internal stuff that calls our program once we get up here to main。

 that's what we're interested in。 So main remember is this program or this function right here。



![](img/c8ed3863547af97b7e3045f67015c20c_34.png)

Right， we have this main function right here。 And then that calls create stringing count。

 And so if we go back， we'll see。

![](img/c8ed3863547af97b7e3045f67015c20c_36.png)

TheCate string and count are on top of main。And so what this represents is sort of the order in which it's called these things。

 but also the amount of time that's been spent in each one。

 and so if I actually mouse over one and it disappeared there。It's very， very small here。

 I don't know if you can see it， but there is this。this all work？I way。Okay， perfect， okay。

 so right here it says。80。67%。 So that means 80。67% of the time was spent within this create string function。

And then if we look at count right that says just take my wordload， it says 1。

81% roughly 11% of the time so you can actually see right those who estimated cr string would take a lot longer than count you're right and relatively we're able to see how long it takes and by clicking on it we can see the actual numbers too So this is sort of the power of a flame graph you'll see this exists almost in every language that you'll ever encounter it lets you see that within every function called what's taking up the most amount of time and sort of how it all breaks down and the reason this is really important is because sometimes you'll have unit test you'll be using a debugger but you don't actually get to see this information and when you're actually running code perhaps in a production environment or some area where time matters you're going want to be able to see the actual breakdown of what's taking the longest what's constraining sort of what's keeping my program from running quick quickly what's using the most amount of time in this case time is the key metric that the flame graph is。

To measure。

![](img/c8ed3863547af97b7e3045f67015c20c_38.png)

And so if I actually look up F graph here， we can get。



![](img/c8ed3863547af97b7e3045f67015c20c_40.png)

Sort of an even more complex one。And this is what they end up looking like， right。

 Once your many function calls deep， Once your program is actually doing something besides just random four loops。

 we can see， okay， so within this， it looks like this。This is executing a command。

 It's all going all the way down。 And now within that command。

 do redirections is' taking a lot of time here。 So in issues where。

 you know your code might be timing out or something right。

 You can think of an autograde or sometimes they have timeout limits or just know when you deploying code in some sort of production environment and it's taking too long to respond。

 a websites taking too long to respond。 You can look at this and see， okay。

 so exactly where am I taking the most amount of time， where should I look at to optimize。

 And so that's really the power of the flame graph is it lets you see the time that every function takes relative to every other function that should be sort of your key takeaway from flame graphs is it lets you look at time of every。

Function relative to each other。And so does that make sense to people。

 how do people feel about F graph， not maybe that you could read one right now。

 but do you understand sort of the point of it， what it's meant to represent and how it does that sort of visually I can see oh sorry I see a question。

Are the things tracking？Yes， great question。 Thank you。 Yes， so that is the question was。

 do the things on the top have to complete before the ones on the bottom Yes。

 that's exactly the point of this is that when it executes so there's some sort of function call then it makes a function call internally remember when you call a function you have to sort of wait for that to finish before you can continue doing other things so every single thing that's on top of one of these function calls here has to totally complete。

Before we get back into the functions so we could see you know execute simple command that has to totally complete before we can get into execute command internal and that has to reach all the way before we get to execute command so yeah there's sort of a call hierarchy here too。

Yeah， great question。See how do people feel with the idea of performance profiling at least seeing how sort of efficient your code is。

 you see a thumbs up， thumbs middle， thumbs down on that。Cool。

Any more questions in particular on flame graphs？All right， so okay。

 this is one question I wanted to ask， what is one thing that flame graphs do not show us that could also be important？

Space yeah， great yes， space or memory usage right。

 so you know if we're making a whole bunch of variables if we're allocating a whole bunch of memory using a whole bunch of objects right？

Flaning graphs don't tell us any of that。 so that goes back to the point of right， These graphs。

 they visualize something， but you have different visualizations for different things。

 So if I wanted to look at my space， I'd probably use a different graph。

 Fling graph doesn't tell me anything about that so I could find some sort of other tool to look at that。

 But yeah， exactly。 they have their tradeoffs is the point。

And so I guess that leads me to the next question， should we always be looking at the same thing when performance profiling code right is time always going to be more important。

 is space always going to be more important， Can even think of a case perhaps where time will be more important where we want to optimize for taking less time as opposed to space。

Selfdiving Yeah， perfect self-dring car it's a great example right because a self-driving car right has like you know access to a pretty powerful compute it probably has a lot of RA so it doesn't really matter as much if we take up a lot of that ra a lot of that memory but the time is really important because if something happens we need to be need to be reacting to it like on the fly so time in that case is sort of the thing that we want to optimize for can anyone think of something where we might want to optimize for memory usage。

Space travel。 Yeah， do you want to expand on why exactly。St up a lot of weight。M。

Scientific observations or the actual。Yeah great so yeah。

 space travel is an example of where you know we wouldn't necessarily care about time as much memory usage is probably more important because we can't physically include that much memory we want to make the computer as smallest possible and so we're sort of constrained by memory in that case and。

Go ahead and show some examples here so time video games right that's also something where you need to be able to make the next frame you need to be able to display to the user as fast as possible。

 you're sort of less limited by memory， although that's still a limiting factor and then for memory usage I with Roomba because you want a really small computer on there so you can sort of give it more time to sort of figure things out doesn't need to respond that real time it's not super important that it avoid obstacles right。

But yeah， great examples， thank you for this。And one other thing I wanted to include about performance profiling it's kind of interesting is that it also has big implications within the context of cybersecurity。

 which you might not realize at first you might not make the jump in your head。

 could anyone even think of a situation where performance profiling might have some sort of implication for cybersecurity？

Because if I heard this， it'd be hard for me to bridge the gap in my mind， but yeah。manage get in。

Utilizing their resources。そ对是是。Yeah， great。 So if a third party manage to get in right if someone who is unaffiliated with some sort of company manages to get into their servers is running code on there。

 you can think of something like this was a big thing when Bitcoin was big right that people would try and do that to mine Bitcoin on other people's computers so it's taking up a lot of resources there and by performance profiling the computer you can see oh wait a lot of these resources are being taken up what exactly is doing that And so yeah。

 great great answer there there's this really interesting one recently。😊，There。

Was we'dt have to read all that。 I think the first sentence was just cool When Microsoft engineer Andre F。

 I hope I'm saying that right， Not SSH was taking longer than usual。

 he discovered a backdoor and there's more to that。

 but the key part here being notice SSH was taking longer than usual remember SSH is that tool that we used last week though lets you you type into your command line SSH and then a username at an IP address。

 it lets you basically remotely control a computer。

 get a command line on a computer that's not just the one in front of you and so it's actually used it's used all over the world it's very popular basically if there's an issue an SSH there's an issue in almost every server that's connected to the Internet and so it's a really big issue that people could just access that1 level of authentication and so this kind of noticed his SSH when he was running the command was taking longer than it should have he decided to performance profile it and actually found that there's this massive attack happening。

That if it weren't for him， it actually probably would have been successful。

 but someone had injected code somewhere that shouldn't have been there that would have let them just SSH into any computer that they wanted to and get full control of that computer。

 but it was taking longer than it should have， so by looking at that code he noticed， okay。

 that's not normal SSH code and he was able to stop this attack before it happened。

So that's there's a lot more technical details there， but the idea was just in that case too。

 right he saw something was not performing as it should have and performance profiling let him。

Sort of see what was up。So to bring it all together here， a quicker view。The debugger。

 it lets us look at our code during execution。 That's it。

 lets us freeze our program and lets us sort of take a moment to look at our code。

 unit tests let us reliably test our code and sort of restart it with the same data。

 and then performance profiling comes in to just let us see how efficient our code is and what resources it takes up like time or space memory right And so the three end up playing together a lot right You can't really they serve different purposes。

 So you'll often notice yourself using things in conjunction。

 especially the debugger and unit test performance profiling kind of a little separately and then you might go back and makes a test to sort of see how long things are taking。

Does it make sense to everyone， how these sort of integrate， how they all play their role。

 sort of the point of everything there and are there any questions on？

Any of these areas in particular。Allright， so thank you， Noah， last last bit of things here。

 So I'm going to refresh the window。 All right， so there are two videos that have been posted to the website which which we ask that you watched beforehand they're made by Professor Chris Jordan from 110 and 590 and this is going to be on Vim。

 has anyone heard of them by chance his hand nice right so we've got some people so we're going to be spending next week talk about this and Chris will actually be coming to lecture and helping us deliver this so we we hope that you all watch this ahead of time that way you're prepared for that and we'll see you all next week remember if you have any questions about the final project or if you're unsure about your track please come to the front we can help you out before you leave。



![](img/c8ed3863547af97b7e3045f67015c20c_42.png)