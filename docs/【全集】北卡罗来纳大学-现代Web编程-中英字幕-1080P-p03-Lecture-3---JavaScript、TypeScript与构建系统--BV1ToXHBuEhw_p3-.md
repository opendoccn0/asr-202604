# 【全集】北卡罗来纳大学-现代Web编程-中英字幕-1080P-p03-Lecture-3---JavaScript、TypeScript与构建系统--BV1ToXHBuEhw_p3-

Alright， so we're going to get started now with some announcements to kick off this week。

 So first things first is that we have the new assignment。 You all saw that come out a 0。

1 via a canvas announcement so this one will be due on Sunday at1 59 is just working on a personal personal website。

 And you will also have the chance to deploy it and put it live on the Internet so that you're able to access it via a Ri URL。

😊，In addition， there's a new reading that has been posted。 Reading 3。 This will be do on Monday。

 We're going to just expand on some things teaching about a typescript along the way。And also。

 the frequency of readings will decrease as we go forward。

 So I know there's been a lot of readings so far， but that will decrease as we go into future weeks。

All right， two other things here。And again， I'm still not sure if this mic is actually working。

 We'll see。 hopefully it's like blinking red and green。 So I'll try to speak as loudly as I can here。

 The Cs open house event hosted by the Cs department will be today at 6 PM in Cson Hall。

 So please make sure if you're interested in checking this out to do so。

 And we also have a resume reboot on Tuesday， sorry on Wednesday， which is a virtual event。

 So if you want to get your resume kind of worked on and looked at at people in industry。

 I highly recommend checking it out。😊。

![](img/84aa74211fa4a5921c1a94972889ad1d_1.png)

![](img/84aa74211fa4a5921c1a94972889ad1d_2.png)

All right， so to recap so far where where we've been right what have we talked about Well。

 the first thing is that we introduced this idea of HTML that HTML is is this language that allows us to provide the structure and the content of our web pages In addition to HTMLM。

 we have CS and CS helps us to provide some styling for our web pages。

 And so together we're able to have websites that have content but also look nice and have a good have a good layout as well。

😊，And together， H T M L being the fact that you， that's how you provide your content and the fact that you can have nested elements。

 right creates this hierarchy。 And also it's C SS， things like the box model， margin， padding。

 blackbox， etctera。 All of that together， H T M L and C。

 S S is how we provide some layout for our web pages。 Are there any questions on this。😊，All right。

There's one missing piece though that we have not talked about yet。 We have content。

 We have structure， but perhaps the most important part of web pages we have not talked about yet。

 And that is functionality。 But when you go online and you go to most of the Web pages that you use。

 There is some functionality there that that website provides to you as a user。 It's a very。

 very foundational part of building our web pages and is the third missing piece along with a structure and styling。

😊，So how do we actually provide functionality to our web pages。

 Well we provide it using a language called JavaScriptscript。 So you can see ja here is。

 is the last piece of the puzzle。 We have HTML。 We have CS， and now we have JavaScript。😊。

So how does jascript work。 So how jascript typically works is that there's a file usually with the dot Js extension that stands for javascript that is sitting alongside your HTML right remember in the previous lecture we talked about CSS being a separate file So we had H and CSS together and then here we have now HTML and jascript。

 And our HTML file can link to a specific jascript file using the script tag in the metadata。

 so you can see here， the only thing that we have added to our HTML。

 this is the same website that we had last time But the main thing that we have added here is this is the script tag and we write here。

 source SRC equals app do JS and Fjs， which you can see right here this is the same name of the file over here。

 So those match up。 and this allows this tells our browser that this is the jascript file that we are associating。

😊，With our website。Any questions so far？Allright， so let's open this up here。 I have a link。

 You can go to it as well。 We're going to open up another stack split so that you can see this in action。

 So you can go to this link on your computer。 if you have the slides open。

 they should be posted now on the website， you can also click on that link， go do unC dot ED slash 4。

26 L 0，3 JS and also write this out so that if you are。

 if I switch from here and you want to access it， you can。 So it be H T T P。😊，Right。

 remember our protocol， we need that in our URL， go。unc。edu s 426 L 03 JS。Alright。😊。

So I'm going to open this up here。There we go。And this is what we， what you should see。

 So we have this file here called， let me hide this out of the way。 So hide controls and close that。

 They' real。So you can see at the top， can make this seem bigger that we have this H TM L file app dot Js。

 And if I were to open up the index R H TM L， we have a script tag that says source app dot J。

 So this should link this jascript file to our H T M L。

 And what happens is and we'll show this and we we'll talk about this little bit throughout the class well。

 But basically， when we load this web page， this jascript file that is linked is going to run from top to bottom when we load our website。

 And so a good way to demo this will be to actually go to this website。

 And I can show you that our jascript code that we specified here will actually run。😊。

So what I'll do now is if you're in Stapl， you can press this open preview and new tab button。

 and this will show this page in a new tab on our browser。 So I can press this right here。😊。

And you may have to press Connect a project when you do that， and there we go。

 we now have our website showing up as we had last time where we have this text。Now。

 where is this result from our jascript actually going to be visible？ Well， if we go back。

 and I think everyone by now has probably completed the Typescript reading。

 So you should recognize that this console dot log that we write here is essentially equivalent to us printing out something to our console in some other language like Python。

 right So in Python， we use print。 And then in our console， it shows some output in Java。

 you might use system dot out do print line。 There's many other languages。😊。

So how do we actually see this console？ Well， if you a remember from our lecture last time。

 we opened up the developer tools in our browser， and that allowed us to see the H TM L of the web page that we had opened on our on our screen。

 And we also got to see the CS box model in there。 But the another really core feature。 And actually。

 the one you'll probably use the most is the fact that it shows us the console so that we can verify our output is there。

😊，So if you right click here， now I'm in Safari， but if you're in Chrome， it should be similar。

 If you right click， you should see inspect on the bottom。

 we're opening developer tools the same way that we did last time。

 right So if you do not have this option in Chrome， and I can show a real quick in Chrome as well。

So if we open a Chrome and we go here， you can click on these three dots。

 go to more tools and then open up developer tools。 So this will take you to the same place。

 So if you're in Chrome and you don't have that you don't have that option in your right click menu。

 you can always go to here and click on developer tools。 So I'm going to do that in my。

 in my standard browser here。 So In element。😊，And now one option that you should have when I open this up。

Is console。 So you should see this on any browser that you have。 I'll demo this on Chrome as well。

 So I just went to Commportre 26，25 F。And this is our course website。 and you press inspect。

 There should be a console option。 So unfortunately， there looks like to be an error here。

 But typically， in your， in your developer tools， you should always have this console option。

 no matter what browser you have。So if you go back to our website that our basic demo in Sta Blitz and go to console now sometimes depending on your browser。

 you might have this filter that's applied to Pro press clear filter。

 you should now see that in our developer tools， Ho world and Ho 426 printed out to console So if I refresh my page。

 you should do it again。Right， so you can see here I refresh。 And now again， Hello world and hello 4。

26 were printed to the console。 This is visible in our code as well。 So we go back to stack bitz。

 These are our two console statements。 If I were to change this。 So let's say I say。

 instead of hello 4，26。 Maybe I say hello， hello， everyone， something like that。 and I press save。😊。

And I go back to my website here because I'm going to open it up。

You'll see in the console that it's now changed to hellello everyone。 right。

 So this is equivalent to， again， our console and something like Python。

 It allows us to be able to print out things as we run our code。😊。

Are there any questions here so far？All right， perfect。So in addition to this， of course。

 as we had before， there we go。We can also show a C S S file along with this。

 And so we can have an H TM L file， A C S file and a javascript file all for one website。

 And they're all linked like so。 So we have our script tag。

 script is what we use to connect to a jascript file。

 and then link is the tag that we use to connect a C S S file。 So those are slightly different。

 you just want to keep in mind that even though for C S S。

 we use link for jascript we end up using the script tag。😊，All right。Any questions here？Perfect。

 so now what I would like to do is I would like to show this in the context of kind of the diagram that we maybe started out with in the first lecture between our client and our server because this is a really。

 really important visualization for showing how web pages are actually loaded and how things work as we load web pages on our computer。

 And so what you'll see here and we'll have this a lot throughout the lecture because it's throughout kind the entire class and many lectures because it is such a useful visualization to keep in mind。

 So you can see here on the left hand side。 we have our client。

 that is our computer that has our browser on it。 that's the one we're using to load a web page。

 and then we have some server somewhere。 the server's job。 remember。

 it's a computer on our network whose job is to provide resources when we ask for it。

 And so when our browser， let's say requests the homeage for some website we go to Apple do com where go to Com4 26。

25。😊，website， we make a request to a server。 I am hiding here the DNS， the DN S part of this。

 where we would first ask DNS， what's the IP address of the server， Then we contact that server。

 And what we get from the server the first time around on this first request is just an H TM L file。

 So we get the H TM L file back。It's called if we load the homepage as index our H T M L。

 If we load some other page like an about page， then it would be about H T M L， right。

 So our server will give us an H T M L file。😊，And now our client has that。

 We have that on our computer。 It has been downloaded from the Internet， from the server。

And then finally， two things are going to happen now。

 The first thing is we're going to start to show render this on our screen。

 so we kick off that process。 And second， now that we have the Hm file。

 our browser will read it from top to bottom。 And it will see those two tags。

 our script tag and our link tag and say， oh， there is some Cs and there's some jascript that I need to load for this website。

 And so we then make another request behind the scenes for those two things。

 So our browser first just gets the Hm。 that's the first step。 and the first thing it loads。

 And then once it gets the Hm， it sees whether whether or not there is any javascript， Css to load。

 if it sees those tags in the metadata。 that's why it's there in the metadata。

 So it tells our browser we need to load those things。

 then we make a request for a server and we get our CS and jascript。

 So our CS is then used for styling our page and then whatll happen next。

 is that our jascript code will now run top to bottom。😊，Alright， so again， the the process here。

 we load an H T M L page first。 Then once we get it， we load our C S S and our jascript。

 like we download that from the server。 And then finally。

 that jascript file is going to be run top to bottom in our browser。😊，Any questions here so far？Good。

 all right。So a question you may have been thinking of is like， okay， well， so there's jascript。

 That is the language that you're saying provides functionality to our web pages。 But over the。

 over last week， we were assigned a reading on something else called Typescript。 right。

 So you're probably wondering what the difference between these two things is。

 And we're going to be talking about that this lecture。😊。

Because Typescript is ultimately the programming language we're going to use in this class。

 And so it's important to understand how Typescript and JavaScriptscript relate。

So in the last reading， you learned about Typescript。

 and all Typescript is is what we call a superet。 So if you imagine jascript as a language right here。

 these are the base jascript functionalities。 Typescript is what we call a super set。

 It's like a wrapper around ja that provides extra functionality。 So at its core。

 It's still a jascript。 It's just jascript extended with a few extra nice features。 right。

 So that is the relationship here。😊，We have Typescript， and we have Javascript。

 Javascript is what Typescript is based off of。 And all Typescript is。

 is it just adds a few extra features to Typescript that makes it easier for us to use as developers。

Pro many features that makes it easier for developers。 What are these features， right？

 So specifically one of the key pieces that Typescript provides over JavaScript is that Typescript is what we call statically typed。

 rather than JavaScriptscript， which is what we call dynamically typed。

 So what is the difference here。Well， with dynamic typing variables， any variable in your language。

 the data type of a variable is determined at runtime。

 So when the program starts running in our browser is when we end up assigning values to variables and then those variables get data types。

What this also implies then is that at any point in our program。

 we can assign different types of values to the same variable at any point right so even though we may assign a value to a string。

 as that's our first assignment， let's say we create a variable called a and we say a equals hello world。

 that's our first our first assignment well， later on。

 we can say a equals4 and that is that is valid because the language is dynamically typed。

 the type of that variable is determined as we are running our program and as we're going through rather than before when we actually compile our program。

 So that's the difference here， static typing is that our variables data type is determined all the way when we compile our program initially So before it ever even runs when we compile it。

 we determine what types our variables are。And so you have maybe seen this。

 this idea of compiling before in some classes like Com 2，11 and Com 301。

 And so there's no expectation here that you know exactly kind of why static typing is better。

 But I'd like you to start thinking about it。 So over the next three minutes or so。

 try talking with the people around you。 Why would a language with static typing be better or easier to work with than a language with dynamic typing。

 So spend three minutes on this and then we'll come back together and discuss。😊，Alright， everyone。

 we can。 we can begin to come back together here。 Sorry， again， my mic is not really。

 I'll try and get this fixed by next lecture。 and hopefully then it will be easier to hear me。

 So does anyone have any thoughts as to why static typing might be better for us compared to dynamic typing。

😊，Any。Any volunteers， yeah。Mmhmm。😊，Instead of having to determine the types single cost variable Yeah。

' that's a great thought。 In fact， that is that is true。

 So there are some cases where certain variables can can be allotted to more more space than others And so knowing the knowing the type beforehand will help with with that。

 So that that's perfect。 Any other thoughts， yeah。😊，嗯哼。😊。

think JavaScriptscript really opened you up a lot ofs。

If I have something like a function I want to do on a stream。

 but that somehow ends up'm just going to get it right on there。Exactly， that is very well put。

 So you can imagine that if you you know in a dynamically type language。

 if the type of your variables can change dynamically。

 there's not ever a guarantee in your program that the type that you're expecting to be in a variable is actually the type that's going to end up there。

 And so that can cause a lot of issues as you were saying during runtime where maybe you're expecting a variable to be a string and you try to run some sort of string operation on it。

 but it turns out that the value that was put there somehow ended up being a number。 Well。

 your program is not going to catch that for you before you run it because it doesn't know what that variable type is going to be until the moment that it's running。

 However， if you are statically typed， then any time a number is we try to assign a number to that variable。

 it's going to say you can't do that， It's not allowed before you even run it。

 It's at a compile time。 When you try to compile the program。 It says there is a。😊。

So there's an error here。And so that is， that is perfect。 So， yes， there are some。

 there are some benefits， especially with efficiency and also more so the errors that you end up getting can be a headache to deal with if you're working in a dynamically type of language。

 And I want to show some examples of this。 And the difference is to kind of really help to make this more concrete。

😊，So again， here you can say it kind of says here we can catch errors early before runtime。

 Here is an example of of two equivalent programs， one in jascript with dynamic typing and one in Tyscript with static typing。

 So one thing with Typescript is， again， because it's statically typed。

 we have to essentially declare the types of our variables， either that is done explicitly like so。

 where we have number number and number or it can be done implicitly in certain cases。 But when we。

 when we are writing when we're writing our program and when we go and compile of it。😊。

Our compiler knows that this is the type of the variable。

 So if we ever try to assign something to that variable where the types don't match。

 it's going to give us an error。 And jascript that does not exist。

 So you can see both pieces of code here should be doing the same thing。 In theory。

 I'm trying to write a program that just adds two numbers together or create a function that adds two numbers together。

😊，On the left hand side， you'll see。 And as well as on the right hand side。

 if I just run ad with two and3， that is fine。 That's what we want。 However。

 what if we instead use ad and then put strings 2 and three in there。

 So in jascript is going to allow this because there is no type checking beforehand。 and will end up。

 instead of giving an error saying you're not allowed to do that。

 it's going to actually try and continue on assuming that everything is fine and it ends up concatenating two strings rather than giving us an error。

 But in Typescript， it will say， hey， the way you wrote this program， that's not allowed。

 you put in a string where there's supposed to be a number， we're going to give an error there。

 when you even try to run it。 So there's no ever， it's not like you're running your code and you can get some wild unexpected result。

 It will just tell you you're not allowed to do that and make you fix it at that time。

right Another example to add on this is with types or sorry with objects so。😊。

You can see here in both cases， I've created this user object with two fields， one name and one age。

 So in jascript， I've created a user named Ramsey's age 28， same thing with Typescript。 However。

 if I try to access a field called address on this object in Typescript， it's going to give an error。

 because it knows that the type of this object， when we assign it is been given to an object with two fields。

 name and age。 And if we try to access a field that's not part of that type where going to get an error。

 It's going to tell us， hey， you can't do that address doesn't exist。 But in jascript。

 it's going to keep going。 And instead of giving you an error。

 it's just going to say that value is undefined。 and it will continue running。

 So you can imagine that if you are， if you have some like operation after the fact with address where maybe you are maybe formatting the address。

 you're doing something on the right with Typescript， it's just going to error out immediately。

 however， on the left， it's going to。😊，Continue to run。

 and you can get really unexpected results because an address is not even part of that object。

It also makes it much harder to debug because let's say you wrote this code。

 and you expected an address field to be there。 Well， on the right。

 Tyscript's going to tell you that you're trying to access a value that doesn't exist in jascript。

 though it doesn't give you an error。 It just keeps running。

 And so then you have to manually look through your code and try and figure out what went wrong here。

 Why is this value undefined。 And so you end up with a much better development experience with Typescript than jascript。

😊，Are there any questions here so far？All right。So there was a study。

 I believe it was done by Microsoft。 It may have been done by somebody else。

 I do not entirely remember， but I want to say it was Microsoft that basically did some analysis and found that just using Typescript。

 So just instead of using jascript you write the same program in Typescript。

 that helps to solve nearly 20% of all of the errors that you would have had if you had just been developing in jascript。

 So because jascript， the biggest problem with it is， again。

 you have these runtime errors and type errors that you don't really have any idea of what they really are。

 And so imagine if you could make one simple change to your code and you end up solving a fifth of all errors that you get that is a really。

 really big improvement right And so that is one of the biggest reasons as to why Typescript is preferred in industry rather than something like jascript。

 And also it is great for us is in the classroom setting。

 because if you imagine you're learning a new programming language and you're trying to debug your code。

😊，And you， you know， you you have these weird type errors。 It is much harder to debug。

 It's a lot more frustrating。 And it will cause a lot more problems。

 But if you have something like Typescript， then it will help you along the way and tell you that。

 hey， there's an error here because you maybe you're accessing a type that doesn't exist。

 You're assigning a variable incorrectly， etc。 So a language also I'll give a bit of you know。

 on top of this， a language like Java that you use maybe in 301。

 that's also statically typed because if you get an error or you compile your jascript code。

 it will give you a same error。 you can't just say like int x equals 5。

 And then the next line right x equals like true or something like that。

 you can't do that in Java is the same idea。And so， therefore， in Con4 26。

 we're going to use Typescript instead of jascript。

 But don't worry in the sense that if you ever have to use jascript。

 it's essentially syntactically the same。 The only difference here is just the fact that with jascript。

 we do not specify types。 So as you're learning Tyscript， if you ever have to use jascript。

 you should already pretty much know jascript。 you just have to remove your types and it should be nearly the same。

Any questions here？Amazing。And to back this up even more， there's a pretty cool survey from 2024。

 I tried looking today。 They haven't updated yet for 2025。

 Hopefully it comes soon as to this is called the ja， I believe state of jascript， state of JS。

 It's a pretty cool survey。 And they survey developers in like a community。

 So like the jascript community There's a survey。 And it asks you know， how many。

 like how many people are using jascript over something like sorry， Typescript over jascript。😊。



![](img/84aa74211fa4a5921c1a94972889ad1d_4.png)

And you can see here that。If you look at this graph from 0% typepescript to 100% typescript in terms of the amount of balance between J S and Typescript you're using。

 you'll see that nearly。Two thirds of jascript developers， according to who they surveyed。

 said that they write more Typescript than they do Javavascript。

 And you can see that a lot of programs are being written more in Typescript rather than jascript as we continue on。

 So So Typescript is something that is used very， very heavily in industry。

 because if you're a company， of course， you want to make sure that your developers are spending more time creating and developing less time debugging things like type type errors。

All right。Any questions with that。

![](img/84aa74211fa4a5921c1a94972889ad1d_6.png)

All right。There's a problem here， though， as there。

 as there always is in in the in the world of software engineering， the problem， though， here。

 ultimately， and unfortunately， is that the browser only understands jascript。

 So your browser can only run jascript code。 It cannot run Typescript code by default。

So that means that even though we're writing a Tscript， we， by the。

 by the time our browser is running it， it needs to be jascript because a browser can only run jascript code。

 It cannot not run Typescript。SoJavascript is an interpreted language。 It is run from top to bottom。

Right， so instead， what we have to what we， what we have is that Typescript code needs to be compiled or translated。

 The， the term they use in the documentation is transpied。 I guess it's like the。

 the combination of translated and compiled together。

 Typescript code has to be trans piled into jascript code so that the browser can understand it。

 So even though we write in Typescript， ultimately。

 we need to convert that Typescript to jascript so that our browser can run the code that we write。

And so this， this step， this translation or translation step occurs when we。

 what we call builds our project。And all that building means， when we say build our project。

 building just refers to getting our project ready to be deployed。 And by deployed。

 we mean putting our code on a server so that the server can start handing it out to browsers that want it or request it。

Questions so far。 we're going， I'm going to show a visual for this as well， yeah。Great question。

 So what， what will happen here during the translation step。

 the the tool that we use to compile our Tyscript or translator types or jascript will'll check for all the types being correct first。

 So when the if there is an error with our types before any jascript code is produced。

 Typescript will check that for you。 So it is at this step when we build our project that it will say that either you're good to go。

 all your types match and we can translate it now。 or there is a type mismatch。

 and we're not going to translate it， you have to fix it before we continue on。

 Does that sense perfect。😊，Any other questions， yeah。Yeah exist Yeah， good question。 So I I think。

 I think what the question is， is here is like， if types exist in Typescript。

 then how can like when we write our jascript， How does it translate over perfect。 So the type。

 the type annotations that we write in Tyscript is just for the typeyscript compiler to check that all the types are。

 are matching up。 So what'll happen is we write some typescript code and actually。

 I'll show that here so。😊，Let me jump little ahead。 we said Typescript cannot be run。

 So what happens is we have this we have this setup here。 when we have our code that we're writing。

 let's say VS code or something， we're writing our Typescript code， ultimately in the server。

 want to we want to produce some javascript code So Typescript itself is responsible for for this conversion。

 There's a Typescript compiler， I think it's called like TC TC， something like that。

 it's the Typescript compiler， it's going to read through your program。

 and it's going to see that are your like we gave all these type annotations。

 we inferred the types of variables， do we have are there any problems Like do we assign some value to a variable where the types don't match do you try to access something that doesn't exist。

 etc ce。 If it does， we're going to get an error in that step。

 So your code will like it'll give you an error saying that's there's a type error here。

 You need to fix it。😊，Before it's ever translated to JavaScript。

Once it confirms that all of the types and everything are good。

 it can essentially remove all the type annotations because it's like already confirmed that everything's good。

 I've already checked it。 We can now remove all of it。 So what's left is just pure jascript。

 So even though we have type annotations。 Like we go back here， let's say。Something like this。

I think this one's good。 So even though we have type annotations here with number， number， number。

Our Tyscript compiler will check and see。 are there any errors in this code， if there are no errors。

 then it can translate something like this into something like this， because those type。

 those type annotations are only for that step of checking that all of our types are correct。

Does that kind of help。 Okay， perfect。 So again， the idea here is like the。

 the result of our compilation。 this conversion from Typescript to jascript is jascript code and the type annotations that we provide in Typescript are removed by the time we get to our final jascript code。

 right， The only， the only reason why this is here。

 these type anations is so that during that conversion process。

 we can check and make sure is our code what we what they call typeafe is is， is everything you know。

 are we behaving as though our variables are are typed are。

 are we assigning the right types of variables， are we accessing the right values， etc cea， yeah。😊。

We're getting exactlyly， you're getting a jascript file。 And we'll see this。

 So you'll get a javascript file because that is what your browser can understand。

 We write it in Typescript， but ultimately， before we put our code on a server so that someone can access it。

 it has to be converted to jascript。 Yeah。😊，Any job for job like。好。So the main point is。

 is that step。 So because we write in， we write in Typescript。

 the type checking that Typescript does is only possible if we write in Typescript。

 right So if we write in Typescript， we can supply type annotations because in jascript。

 type annotations are not a thing yep。2。还子。对对对。Because if we wrote in pure jascript。

 like something like this， then we cannot provide like， we cannot check beforehand whether or not we。

 we kind of manage our types correctly。So if like here。

 if we wrote just this code on on this side and we were to have this ad function with passing in a string 2 and a string 3。

 there is no step that we have to know that， that that is problematic because we don't have the type of implications。

 yeah。Yeah。Typescript is。 Yeah， why wouldn't always bother right Oh the other Okay got you。 So sorry。

 I think I interpret it the other way。 So， yeah， why would we always write why not Well。

 Typescript first of all is is newer。 So that's， that's the first thing。 jascript was first。

 So there's a lot of code that was written in jascript first And then they， you know。

 and then Typescript came along。 And so then， you know。

 you could either convert your existing code into Typescript， which takes time。

 And so some companies don't want to invest in that。

 they might just want to write new code in Typescript or maybe they're using like specific specific tools that were built only for jascript and they're not compatible。

 Those would be kind of the two main reasons。 Otherwise。

 most companies these days would prefer to write in Typescript And most open source projects are as as well。

 yeah。I any not efficiency， high skip instead of down。Goodit question。 I。

 I do not think so because ultimately， like the build step only happens once。 Well， when I say once。

 it's like the user doesn't have to go like the user， when they load that code。

 it's already has been translated。 So it's not like every time a user is accessing the code。

 it has to go through that process。 So it only happens once when we put our Tyscript code onto a server。

 So it would be negligible at that point， because then the code that you have afterwards is just jascript code。

 perfectfect。 Yeah。Sorry，Yes， exactly。 Yeah。 Well， actually， So this。

 in this case will that's a good question。 So it will work because it's not going to give a runtime。

 Well， actually， yes， if you're， if you're saying that at runtime， we're expecting。

 we're expecting this code to like， I guess the way we define runtime error is like some when something happens。

 we our program doesn't necessarily crash， It's just something happens that's not what we expected to happen。

 So in that case， yeah， then a runtime error would happen。 But with Typescript， it would。

 it would error out when we when we try to run it to begin with。😊，Yeah， so that's I may not。

 I will actually， I will commit to it and go as far as to say， yes。

 Typescript is better For these reasons。 There's really no。

 there's really no drawback to using it because you're getting the type safety。

 which is the main main feature of it， you're not really losing anything by going with Typescript。

 So it is better。 But there are some companies and some projects that may still use the old like use jascript。

 is not inherently， know， if it's working。 and they wrote the code at that time and it's working that it's good。

 but Typescript typically， especially if you're working on your own projects。

 it's invaluable because it helps to solve a lot of those type errors。 Yeah， good question。😊。

Any other questions。Allright， amazing。 great questions， by the way。 So keep， keep it up。

 I appreciate it。😊，So， yeah， we'll go back to this diagram here。 So again， we said that our。

Typescript code cannot run in our browser。 And so ultimately。

 what happens is we need to translate it right to jascript。 and this happens during the build step。

 So when we say that we're building our project， that is getting our project ready to be put onto a server。

 So maybe we've developed a new feature。 we've added a new page or website and we say。

 we w want the world to have access to it。 So we're gonna to take our code and we put it on a server so that when somebody goes and tries to load the website。

 it will download that code。 Well， when we do this。😊。

Typescript is going to be transpired into ja code。 So it's going to go through that conversion step。

And we're going to see exactly what runs this step in， in a second。Allright， all good。Perfect。

 and so that ultimately， even though we develop in Typescript。

 what the user receives are like what your what the client receives ultimately will be jascript so that it can run properly in the browser。

😊，Allright， so now there is a attendance checks。 We have another short discussion。

 We want to try and connect this back to other courses because you've actually seen this process before many different times in a class like 211 and 301。

 So I'd like you to think back and say， what were， were there any processes or any tools that we used that converted code that we wrote into another format so that it could be run。

 So spend three minutes on this。 you're welcome to working groups and on grade scope for the attendance check。

 there is a there is a ability， I think， to add teammates so you can add more people to your submission。

 if you like。 And so we'll talk about this for three minutes and we come back together and discuss。😊。

All right， everyone。We can come back together here。I apologize again， my mic is still not working so。

Alright， everyone， let's come back together。 I apologize for shouting again。 My mic is not working。

 So it's like it's very hard for me to to kind of get everyone back together。 So apologies for that。

 So as some people mentioned in the beginning， the ability to submit for groups was not available。

 it should be now。 So if you want you can go back to your submission there should be at the top right。

 should say like edit group， you can add people in there， or you can write in the text box。

 you work with somebody and I'll fix I'll fix it like after the fact。

 So totally totally fine apologies for that。 But yeah， did anyone have any any thoughts on on this。

 maybe from something from 211301 where you had a similar conversion of code from one format to another。

😊，I definitely heard the right answer in a lot of places。 So I know that people。

 people have the right idea， but any。Yeah。She code simply even simply。Exactly， yes。

 So into 11 C code， right， we， we could write in C， but our computer does not understand C code。

 It it only understands like， you know， assembly or machine code。

 And so we had to convert C code over into that format in order for it to run。 That's perfect。

 Anyone remember from 3，01。 I know 301 might be harder to remember， because it was kind of built。

 it was an automated process。 when you press the run button。 Yeah， all the way back there。😊，Exactly。

 yes。 So Java code also cannot not be run on its own。

 It had to be converted into what we call Java byte code or a dot class file。

 And that was run ultimately on a computer。 So you've seen this before。

 and sometimes you take it for granted。 We press the run button Inj。 Intelj just does all of it。

 But behind the scenes， there is that process there。😊，So again， to kind of round this out。

 So in Com 2，11， C code was converted into， into an executable using something like GCC。

 That's the C compiler。😊，In Java， you use something like maven or Gadle。 and your Java code。

 that was a build step。 Your Java project was then converted into Btecode with a dot class file extension。

 And that ultimately ran on the JVM， the Java virtual machine。

 And that's why Java can be run on any sort of devices because the JVM is is kind of that is is the tool that runs your Java code but only it understands it understands these class files。

😊，And then finally， in this class， we have a similar situation where our Typescript code needs to be built so that it is converted from Typescript into Javascript so that it can be run in the browser。

😊，RightSo there's a question mark here because we have not talked about the tool that actually does this。

 We've just talked about the process。 And so now I'm going to introduce this tool， which some of you。

 if you have if you've been seeing of stuff related to Typescript or jascript online。

 You may have seen this come up before， which is called Vt。 So it's spelled likete， it's prounce Vt。

 I believe it's because I might be wrong， I'm pretty sure that it is going off of a French pronunciation from if I remember what the documentation said if I'm wrong。

 I apologize。 So there are many tools out there that allow us to build our Tyscript code。

 And part of this build step is this transpolation， this conversion from Typescript to jascript。

 Vet is one of those tools that allow us to do that。 And it's really， really good。

 It's very fast very optimize。 it converts it runs all these steps very。

 very quickly and does a very good job。 And so stack splitlitz。 The tool we've been using， uses。😊。

V by default。 And I'm going to show you an example of， of this， of this working。

And another great thing about Vet is that it essentially allows us to simulate a server locally on our computer。

 This is how we're able to ultimately interact with and en load our web page because typically we take our TypeSscript code。

 we convert it to JavaScriptscript code and it's put on some external server and then we use that URL except as you're developing locally。

 you want to be able to access your website， and so it'll basically simulate some server on your computer that then you can access so you don't need to put it on a real server in order to test your code。

😊，Now VeT is an example of an external package。 You can use it。

 There's many packages that you've used in different programming languages。 Vet is one of those。

Any questions so far？Yeah。Yeah， great question。 So， yes， Typescript has its own compiler。

 There's one compiler that's released as part of Typescript。 and that is bundled in。

 So Vet runs the Typescript compiler。 So the Typescript compiler is its own thing。

 But Vt runs it as we build the project， yeah。😊，All right。

So I think this leads us very well into a short introduction into environments。

 because we're talking about Vet。 Vet is a tool that we need to run。

 And so we need a place to run this tool。 ultimately。

 And so Vt itself as a program is written in Typescript and jascript。 right？ So we have。😊。

We have heard this idea throughout this lecture that jascript has to be run in a browser。 right。

 Javascript is run by your browser。 However， there are many cases where we want to run javascript outside of a browser。

 We want to just run it as if it is a program on our computer。 We don't have。

 We don't want to have to go to a browser， load in some jascript and then use our our console to actually interact with it。

Alright， so typically， JS is run from a browser。 There's a problem with this， though。

 is that our browsers， if we're just running jascript from our browser。

 it doesn't have direct access to things like our files or access to our terminal or access to the shell。

 right， because it's with it's contained within the browser。 And the projects that we're developing。

 And we're writing we're writing HL， or're writing C S S we're writing Typescript。

 that's all on our computer。 maybe in V S code or something like that。😊。

And so if Vt is itself a tool written in Typescript。

 we want to be able to run that from just with outside of the browser， just on our computer。Right。

 so again， here， it says， you， if we want to use a tool like V。

 we need to then be able to run jascript outside of the browser environment。

So that V can see our project code and be able to， interact with our terminal and our computer to perform these conversions。

And so。There's a very， very powerful tool， which we'll be using throughout this class called No J S。

 No J S。 All it is is， is just an environment。😊，On our computer that allows us to run jascript code。

 separate from a browser。So all it is， we have our node environment。 You could give it like this box。

 and we can put our Js code in there and we can run it。

 And it's just going to run like a standalone program。

 It's not you don't need a browser to actually have this run。😊，And all an environment is。

 is is just a space on your computer where code can run and we can load in maybe some external tools。

 like external packages or something like that。 that our code can then depend on。😊。

You've done this in a class like Com 1，10 with Python。

 And we'll see that as an example where you use like Python packages because your Python code is running in a local Python environment。

 I'm going show that in a moment。😊，So you can see here that jascript code。

 maybe we have other people's packages that we want to run。

 We can import those packages into our program and use them just like any other programming language。

And so ultimately， then our code depends on those packages existing in our local environment in some way。

Any questions here so far？Perfect。And again， when we say environment， node。

 the node environment is just a， it's running on our computer。 So it's part of our computer。

 You can even think of your computer itself like an environment。

 There's a lot of different things running on your computer， different standard programs like。

 for example， anything you run in your shell。 right， that is a。

 that is something sitting in your local environment。 And so node is， is part of this。😊。

And we can install external packages into our environment using a package manager like MPM。

 So if we want to use the code that someone else wrote in our program， we can put this。

 this code that someone else wrote into our environment using a package manager like MPM。😊。

And we do that using a command like MPM install。 So you'd run MPM install。

 then the name of some package， and then it will install that。

 It'll basically take all the code that that person wrote and put it in the environment so that we can access it。

 V is an example so we could install Ve into our environment。

 And there's many other examples that we'll be talking about later on in the course。😊。

I want to relate this， though， back to something that you've already seen。

And so I want you to recall this from Com 1，10。Which is that when we use Python in a class like Com110。

 you use something like Pip install to install packages into for your Python programs to use。

 And this is a very similar idea on your computer。 When you install Python。

 it creates a Python environment。 and then we can install external packages using Pip install。

 So Pip install when in your Python world， that is a package manager。

 And we install a bunch of packages into your Python environment。

 so that when you run your Python code on your computer。 It's able to import these and and use them。

😊，And I'm not entirely sure if 1，10 uses。 I maybe in the past。

 it did like pan does or something Did it use。 There's some packages I know that I know Compf1 16 probably does。

Com 1，10。 I know that there are some examples where you may have used external packages in 1，10。

 I don't remember exactly what they're called off the top of my head， but you have seen this。

 and you've used this before， even if you have not really been aware of what's actually going on。

 right So there are various things in the Python world that are directly translatable here。

 And as you learn more programming languages， as you learn more technologies。

 you'll begin to build these connections between all these different things。

 right like GCC and maybe been with Vt right as these build。

 build tools our Python environment to our node environment， Pip and MPM。

 all of these things are they serve a similar purpose， just for different programming languages。😊。

Are there any questions here？Amazing。😊，So to kind of put everything together here， I have this URL。

 which you can also go to。 And this is going to give us a stock Blitz project that has a Tscript file in it。

 And so you're going to see how all of this ends up coming together。😊，In stocklets。 So let's。

Let me find my mouse here。姓。There we go， Okay， so。Let me hide this bar。And let me open up this URL。

 And you'll see。 And again， you should have access to this because you have the slides， But again。

 go dot UC ED U slash 4，26 L 0，3 V。Good。So when you go to this URL， you will see。😡，This。

 this should happen when you open it。 We get an alert that says， hello from Typescript。

 That's the first thing that appears when this web page appears on the side。

 on the right side of stock splitlitz。 And the code that is。

 that is ultimately running here is this window dot alert。

 So you can see window dot alert that pops up an alert on our browser， hellello from Typescript。

 And this Typescript code is running。😊，Within like we have our types of code and ultimately Vt is。

 and throughout the build process， this type of code is converted to JavaScript so that it can run in our browser。

And you can see down here in our terminal。That vet。Is， is listed here。

 And typically the way that this works in stacklits。

 you can see there's like this little purple kind of Cheevron here that shows the commands that are being run inside of our in our local terminal here to get everything running。

 So you can see the first thing that happens。 we do run MPM install。

 So we're installing all of the packages or all the external tools that we list。

 There's a separate file in our project called package dot Json。 So if I go over here。😊。

And you'll see there is this file right here called package do Json。And when I open it。

 all it does is it provides under dev dependencies here， something I just call dependencies。

 all of the different tools or different packages that we that we need in our environment in order for our code to run。

 And so we have Typescript， and we have Vet， those are the two things we're installing。

 And so when we run MPM in our terminal， it is installing these two things into our environment。😊。

白 here。In MPM install。 And then the next thing it does is it runs this， this script。

 It says MPM run dev。And the script that's ultimately running。 If you look and package our Json。

 we have this list of scripts。 and dev corresponds to Vet。 So when we run MPmundev。

 we're saying we're telling Vet to build our project and to start up our our local kind of simulated server that we can then access。

 You can see that down here。 So in our terminal。😊，We run this， and then it says added packages。

 So we installed everything we needed， and then Vet runs。It says V， this is our version。

 And then it gives us this local address， URL that gives us the ability to load this web page on our in our browser。

 So you could go to this。 And if you're running this locally in V S code。

 you can copy paste this exact。😊，A URL in。 and you'll see that then it takes us to the homepage of our site。

哎。Any， any questions here so far。Allright。So lastly， we go back here。I。

 I want to kind of expand just slightly on this MPM rundeev step and this idea of this development server。

 this fake server that's running。Again， remember that in our original diagram， right。

 And I'll kind of draw this out here。 In our original diagram， we have a， right， we have our clients。

 So let me。There we go。We have our client here。And our client requests files from a server。

 So we have a server here。Whoops。There we go， server。On the server is our files that we need。

 So we have HMl。 We have our javascript file， and we have our CSS file。

 and our client makes a request to the server。 We get our HTMLl back。

 and then we ultimately get our CS and ja to load。 right This is assuming that there is some server somewhere on the Internet where all of these files exist。

 But when we're just developing these projects on our own， we don't have a server。

 And so we still want to simulate this process。 And so instead what happens instead of having a separate client and then somewhere else on the network。

 we have a server。 What Vt will do is it's going to essentially and I'm going to clear this here。😊。

And write this out so you can imagine this is our client。And then maybe we have a browser here。

 So this is our browser。Daw browser。What V will do is it's going to create a simulated server。

 a fake development server。Locally on our computer。

 So this is simulating a server that's somewhere else on the network。Right。

 except it's actually on our computer because we don't own a server。

 So the entire idea is that we're just simulating it。

 So it's as if we are accessing a web page from some other， you know， somewhere on the Internet。

 But in reality， we're just accessing it from within our own computer。

So this is our development server。 So this is what we call a dev。Server or a simulated server。

 anything like that。 It's going to put our files here or HTMLt ja and CS。

 And so then our browser can access it using that domain， something like local host。And then some。

 some numbers after that。 And that is the essential URL to access this。

 this server sitting on our computer， this fake development server。Are there any questions with that？

So in summary， I know there's a lot today。 And so I want to provide a bit of a。

A summary here of what we talked about。So first off， again， in 426。

 we will use Typescript to add functionality to our Web pages。 Everyone， we still have 2 to3 minutes。

 who can hold for a second， please。 Thank you。 So Typescript adds functionality to our web page。😊。

Our browsers only recognize jascript， so we need to convert our Tyscript code to jascript。And。

 of course， this is worth the effort because Typescript is statically typed。

 And Vet is the build tool that will help us do that conversion for us。😊，And to make this happen。

 we need to put our， put our code in a node environment that we can run V on our computer because it itself is written in Typescript。

And finally， we can run MPM Rundeev， which will allow us to essentially interact with our webp page as if it was all on some external server。

 So its just simulating the server， HTML， JavaScript， CSS are all sitting on that fake server。

 and we can access it using that domain。Alright， so next time。

 I don't think there is any remaining time。 So you can continue working on A01。

 Office hours started on Monday。 So if you have any questions。

 feel free to ask there and we'll see you all on Thursday。😊。



![](img/84aa74211fa4a5921c1a94972889ad1d_8.png)