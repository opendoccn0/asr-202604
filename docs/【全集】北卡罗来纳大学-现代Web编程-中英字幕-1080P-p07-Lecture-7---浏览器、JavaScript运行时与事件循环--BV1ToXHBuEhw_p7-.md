# 【全集】北卡罗来纳大学-现代Web编程-中英字幕-1080P-p07-Lecture-7---浏览器、JavaScript运行时与事件循环--BV1ToXHBuEhw_p7-

All right， everyone。 It is now half past three， which means it's time for us to get started。

 Welcome back to another lecture of Com 4，26， modern web programming。

 This is lecture 7 to give everyone a chance to settle down so we can go over some announcements。😊，哎。

O。All right， all right， so。To get started here， again， a0。

2 Pix art maker that is due tonight at Lu 59。 A lot of people already started。

 They've been coming to office hours。 So it's been looking really good。 Of course， also on there。

 just as a note， like， like usual， we have a late late due date， usually two days later。

 So if you need extra time， you're feel free， you're free to use it。😊，And then secondly。

 our first midterm is going to be on Thursday。 So two days from now。 today's content。

 and I'm jumping a little bit ahead。 So the last content that was going to be on the midterm was on Thursday with asynchronous programming。

 There are two more slides that will be going over that extend that lecture。

 So those will be included。 And then all the rest of the content will not necessarily be included。

 but it will show up as extra credit questions。 So that might be a way to， you know， to improve。

 you're grade if you forget something else。😊，O。😊，Now。

 remember that details for the midterm have been posted on the website。

 So if you go to the website under the schedule， there is a listing for comp or for midterm one。

 And then next to that particular listing， there is a button that says details and you can press on that and then there's going to be more details about the midterm there in addition to that。

 So we have the types of questions that will be on there the different types of content that will be on there in terms of all the different sections some practice questions and also a guide that kind of goes over and summarizes the key points from all of the different lectures Okay so we'll also have some time hopefully to end of class to go over it a little bit more in depth。

All right， any questions here？

![](img/eb99599e5e3d5e0f9928704a8cfc9c8a_1.png)

Great， all right， so there's two announcements that would like to share。

 So the first one is that our amazing career services team here in the department is hosting a career fair that's lasting two days。

 So it starts today。 And then there's another one tomorrow。 So tonight， this is a night1。

 It's from 6 to8，30。 It's virtual。 So definitely feel free to check that out。 in addition。

 the second night is in person at the student union。 It is also， so it looks like here6 to 9 PMm。

 So I highly recommend there's some QR codes there for some information。

 So this is a great opportunity。 The career team always does a great job with hosting these events。

 There are a lot of different companies coming out。

 And I know that recruiting season is probably underway right now。

 So if you're interested in or you're trying to look at different job opportunities over the summer and maybe fulltime rules。

 this will be a great chance to kind of get more prepared with that ask around。

 talk to some people in industry and overall， learn more about software engineering。😊，All right。

 Any questions here？All right。 And then for the next announcement。

 I' have the honor of introducing Alicia to talk a little bit more about A N Cs。 She'll be on。😊。



![](img/eb99599e5e3d5e0f9928704a8cfc9c8a_3.png)

。哦。嗯。that but it also means a figure opportunity to be five of us may able together and demonstrate your on the tech act or and also talk the trigger so we'll have a scholarship there we'll have free food merge workshops so hope to see everyone there against QR code it is to register and we also can have a go about UC E S on on that。

Right， thank you。😊，If you。Alright， so again， here， Haenssy highly recommend registering。

 I participated last year was great。 There's always great prizes， great。

 great chances to meet people work on some cool projects。

 And it's usually one of the most festive times of the year in our department。 So again。

 highly recommend registering for that。 All details again， will be available on the slides。

 there should be up。 So if you want to click any of these links and register， you are free to do so。

😊。

![](img/eb99599e5e3d5e0f9928704a8cfc9c8a_5.png)

Allright， so with that， that finishes up our announcements。

 So this is kind of where we left off last lecture。

 There's just two more pieces of content that I think will be important to go over and that we could have gotten to。

 but we ran out of time。 So again， we talked a little bit about asynchronous programming。

 the fact that we can mark functions as asynchronous。

 and this implements asynchrony using things called promises。

 right So whenever we mark a function as as sync， the return type instead it as being that value。

 it is a promise or a shell essentially that is basically saying that there might not be a value right now because it the operation takes a long time to run。

 But at some point in the future， we will get some value back。 So that is a promise。

 And then promisebased asynchrony。 that is kind of what we looked at on Thursday。😊。

Any questions there？Allright， the last， there's also one other way that asynchrony is implemented。

 And this is called callbacks。 So this is， we talk about promisebased asynchrony。

 That's with our asynchronous functions。 That's with fetch。

 all of those things use promisebased asynchrony。 but callbackbased asynchrony is kind of a similar idea in the sense that we have a function that we want to run in the future after some asynchronous process ends。

 the difference here， though， is that we pass that function in directly into our asynchronous call。

 So an example here is with this set time out。 This is kind of the main example that we use for callbackbased asynchrony。

 And most of the time when you see this type of asynchrony。

 it's usually with some builtin function built into our into our programs。

 right So set time out that is available we'll actually see we'll hear more about this today in lecture。

 But this is made available， you can call it from your code。 You didn't have to make it。😊。

Built in right， And so you can see here the way that this works is in a box it here。

 We pass in a function as the first parameter。 and we say in the second parameter。

 our some duration in milliseconds。 And so we're saying that after 1000 milliseconds。

 we want to run this function。 So the main difference here between callback based and promise based but by doing a promise。

 you would have to call a function， then write do then write and pass in a function with callback based asynchrony。

 that is kind of abstracted away， all you have to do is just pass in a function and it will the browser and kind of javascript itself will handle the rest in terms of getting all of it set up。

 And it works in a very similar way where in this case，1000conds in the future。

 that function is going to run。😊，Any questions here？So the key thing here。

 and this actually may have come up if you if I remember correctly in the practice problems where you may have seen set time out。

 So I do apologize that we weren't able to get to it。 if you saw that and we're of a bit confused。

 it's here now。 So really the only type of question that might be associated with this。

 you might be asked， does this line implement callbackbased asynchrony or promisebased asynchrony And so if you see set time out。

 you know， it's callback based And if you see fetchch or an asnct function or anything else。

 then it's promisebased asynchrony。All right， any questions there？Perfect。Allright。

 so I have one more slide here。 just just shows some examples of both。 So again。

 we had our promisebased asynchrony here where we call like dog and then we write dot vent。

 That's a promise here。 We just use set time out， wepa in a function， and it will run in the future。

😊，So this is just a bit of a visual representation of the differences here。All right。

So now we're going to， this is the start now， officially。

 So that's the end of the content that is mainly folks on the midterm。 This is the start of our。

 of kind of our last piece of our foundations module， our fundamentals module。

 And I think that today will really begin to tie up the loose ends。

 all of the different things we talked about things like event handlers。

 things like the dom asynchrony higher functions， everything will come together today as we kind of introduce browsers and what actually mix up a browser。

 So you actually see how these pieces interact and how they actually work a bit under the hood。😊。

And this is foundational to kind of understanding how web applications work， because， of course。

 all of our web applications run in a browser。 right So again here。

 you can see browser a definition is on the screen。

 So it's an application used right to retrieve and to display information from the Internet right so we can go to a website。

 It goes back to Hml。 and our browser displays that nicely to us on our screen。 or， for example。

 you can like we did in last lecture。 we can call some we can fetch to some API in point and get some data back our browser is just responsible for retrieving data and then displaying some data。

😊，And there's many different types of browsers。 These are some of the most popular ones， right。

 Chrome。 if you're on Mac use Safari， maybe Microsoft Edge， there's Firefox and opera。

 and there's many different types of browsers and Arc and some other ones were were popular。

 seen some people use those。 So these are all different types of browsers。😊。

And so these are kind of the main browsers that dominate the industry。 a majority of people use。

 I believe that Google Chrome is so large。 It's used by like millions and millions it might even be a billion devices。

 I don't remember the exact number。 But's a huge a huge part of the market。 In fact。

 I think something if you were， if you've been caught up with recent events。

 I think there are some news about Google and Chrome and whether or not the influence of Chrome is so great that there's some anticompetitive practices going on。

 So I don't remember the exact result of that。 But again， Chrome is huge。

 And so that was in the news。 But it's important to note here that these are all different browsers。

 They're made by different companies， Chrome by Google safari is Apple， Firefoxes Mozilla。 cetera。

 And so all of these browsers differ a little bit。 So all of these browsers are not necessarily exactly the same。

 And some of the features that they support may also differ depending on the。😊。

Implementation of the browser。So many documentation websites that you'll see for things like HM L or CS will often mention something called browser compatibility。

 And whether or not， different elements or different CS features are supported by all of the different browsers。

 So for example， here are two that I have here。 These are， I believe both CS right So padding。

 for example， that's one CS style rule。 And， of course， padding is very widely supported。

 right So you can click on this。 And this takes me to this documentation here from Mozilla。

 And you can see that padding is widely available on most of our most of our browsers， right。

 it's something that's used pretty much in every website。😊，With styling， at least。And。I lost my area。

Meanwhile， though， something like speak as。So if I click on this。Right。

You can see that speak as is a C S property。 You can see it says it's used to determine how H TM L content is spoken。

 That is not widely available。 So you can see it's supported。 It's supported by safari。

 but it's not supported by Google Chrome by edge or by Firefox。

 So even though C SS is kind of this one。 we say it's a language。

 It's way that we can specify rules for styling。 Well。

 the browser ultimately is responsible for taking that CS and actually doing something with it。

 right， padding it actually shows on the screen that an object moves。

 And there are some cases where C SS might evolve。 But the browser might not support it yet。

So it's important to note that as you move forward and you use different features that especially if you using ones that are not widely supported。

 that you are made aware of that。Go back here。And so again， as I noted，s when in developing websites。

 it's important to make sure that the tools and the different pieces that you're using are supported by different browsers so that your app works on most of the browsers。

 right， If I had an app that really relied on that speak as CS property， Well。

 a good majority of browsers， it would not work on it。 So it's important to know。Hy。

And so a browser now， we've said that the browser is responsible right for getting a website for showing it。

 But what are the different pieces of a browser， what actually makes it up。

 right So there are many different essential kind of components inside of a browser that most browsers have that power its features。

For example， the first one might be something like the rendering engine。

 So the rendering engine is responsible for taking the dom。

 right which is some data representation of our website and actually displaying something on the screen to the user。

 right， It renders our web page so that you can see it visually on the screen So the browser is what's responsible for taking the Dom。

 which is this data representation of our website and actually displaying it。

And that's one piece of our browser。You also， most browsers have like a networking service。

 which is responsible for actually making the network requests， right。

 Your browser makes our request to a server。 How does actually do that。

 That's some functionality that's built into the browser。

 And so there is some functionality specified in the browser for that to happen。Other things。

 So storage， we haven't talked about that， that yet。 We'll talk about that in a little bit。

 I O input output， right， If you have a camera or you have a microphone input that you're using in your app。

 maybe you're on Zoom， right， Zoom website and you're trying to use the camera and use the mic to talk to somebody。

 These are features built into the browser。 Each browser might implement this in a little bit of a different way。

 But typically all browsers include this。😊，喂。😊，And then the last piece of the puzzle here is this abstract piece that we're calling the JavaScript runtime。

😡，This is the actual functionality in terms of what actually runs our jascript code。

 So this is our running jascript。 When we take a javascript file， when we run it。

 the jascript runtime is responsible for actually running this script that we download。😊。

Any questions so far？Allright， so what we're going to do now is we're gonna round out this module by kind of talking about this runtime。

 because it is the， it is the battery。 It's like the engine of everything that we have been talking about and working with the jascript runtime is responsible for。

 Okay， so it's a， it's a very important piece to this puzzle that actually makes the web work and make websites function。

😊，So and it's slightly unfortunate here that my again， my colors compared to the slides。

 So if you actually download the slides， is's like a gray border。 But for some reason。

 I think due to the lighting of this classroom， the gray is so faint that is very hard to see But I'll kind of you'll see And if you download it also just very quickly show you where my whoops。

 I think I refresh my page by accident where these boxes are。

 So like I have a box here for jascript runtime。 And then I have like another box here for all my actual different engines and features within the browser。

 So you can kind of imagine here that as we build up our diagram。

 we're going to have we're gonna have separate sections for each of these things okay。😊。

And so our browser contains both of these。So the first thing that we're going to add here into our JavaScript runtime is the stack and the heap。

😡，RightWe have talked about the stack in the heap a lot。 You have talked about it in Python。

 maybe and now we talked about it in our lecture with higher order functions。

 with functional programming。 And so the stack and the heap rate are essential to us running jascript as we run functions。

 right， we add we add some frame to our call stack。

 We add some different functions right into our heap and store it， etc ceter。

 So the call stack and the heap are a very important part of our jascript runtime。😊，Right， so again。

 if you remember back， right， these memory diagrams。

 you were diagramming out a part of the jascript runtime when you were doing so。

 So I know memory diagrams are not the most fun thing in the world。

 but you can kind of see the connection to why that is important。

 And even though in our when you run our programs， and't really think about the stock in the heap。

 They're still there。 And that's what's powering everything that we're doing。😊。

So now what I'd like us to do is to explore what happens when you actually load a web page in relation to our diagram here。

😡，Right， so the first thing that happens， I use Apple do com a lot。

 Maybe we'll use Google dot com today。 just to balance things out， right。

 So let's say that we load Google dot com。 Well， we're going to our networking service is going to ask。

 It's going to first talk to DNS， find what I address to contact。 Then itll contact some server， say。

 give me the HM file for this website。 That's step 1。 right。

 So we get some HM file from the networking service。 We download that into our browser。😊。

Then remember the two kind of pieces of our HTML file， right， we start off with that head section。

 which is our metadata So in that metadata section， we include things like the title of the website。

 but also links for references to our style sheet like where is our CSS file or some jascript file right we link to those things in that head section of the HTML And so our browser will see that and then it will make another request to our server for those files as we need them。

 So it will request our CSS file。😊，And it will also request our ja file。

 So you can see ultimately that we get all of these files directly here downloaded to our site。

 and maybe also as part as diagram， right a rendering engine might render what H TM is being shown okay。

But let's just focus here on the JavaScript piece， so we have some JavaScript file that we've downloaded。

 what happens。😡，RightWell， we're going to execute that script from top to bottom right remember back in in the last few lectures。

 say that when you get a JavaScript file， it's a script。 we run it top to bottom。

 and that's what we start out with。 So we have a script And the first thing right。

 is when we start running our script， a global stack frame is created because this is our global scope for our program。

 And then we begin executing our code。😊，Maybe in our code， we call some function， right。

 So we push another frame on frame onto our stack。 Maybe in that function。

 we create some object on the heap， right， Maybe we call another function， create another object。

 And then as we are finishing our program， right， we start popping off of the stack。

 So that function frame is popped by funk is popped。😊，And then finally。

 one thing to note here that's very important is the global frame actually does not get popped when we're done executing。

 It just changes state to idle。 The reason why we do that is because of global variables， right。

 So maybe there's some global variable we create in our program that we want to make sure still exists。

 if， for example， an event handler is run。 Maybe there's we rely on some global variable。😊。

If we got rid of the global stack frame， then all of our global variables are gone and things would not like closures。

 all those types of things would not be possible if we don't have， if we have no frames left。

A good example of this。 And I can see actually here if I pull this up。

 because I might still have it from and actually go to our 25 F。😊，And let's go to the event handling。

exampleample here， because I believe there was a code example somewhere in here， this one。

And I do hope that my。That there's something still in here and that is not blank。 If it's blank。

 I'll be a little bit sad。Is it blank， Okay， it's blank。So let me。

 let me see if I can sign in here real quick and give and show us our。Our thing here。

 so let me sign in。

![](img/eb99599e5e3d5e0f9928704a8cfc9c8a_7.png)

There we go， we' logged in here。And let's try and find our example。



![](img/eb99599e5e3d5e0f9928704a8cfc9c8a_9.png)

If we have it， if we don't have it， that's okay。 But I wanted to。 there we go。 Okay， we have it so。

We're back。 Okay， here we are。 So this was the example that we talked about on that in that lecture。

 and you'll notice that what we had was we had some counter and we were increasing that counter right as we pressed this button。

 So we said increment counter。 And as we press it， the counter increased but that counter variable。

 you can see here is defined on in our global scope right So if we popped that global frame off of the stack。

 Then we would never be able to increment the counter later on， like we do here。

 whenever we press our button。 So that's the reason why we do not get rid of that global stack frame。

 It's still there， we just we mark it with idle to say our program done running。 but it' still exist。

 So that our variables and our values can remain。😊，Any questions there？Alright。Let's go back。

Fortunately， I might have do some animations again。 so let's go through those。There you go。

So that is a very， those are kind of the two core starting components of our runtime。

 the stack and the heap。But there's more。 So let's。

 let's kind of think about the different tools that we've used and begin to build this up。

 So the next piece that we're going to add here to our runtime is called the， is called Web APIs。哎。

And web APIs， as you can see here， they serve as our interface between the browser features which are over here。

 like our like our rendering engine or the network service and the code that we actually execute。😊。

Right， so again， kind of think of Web APIs here as the bridge between these， these things。

And so what I'd like you to think about now for the next two minutes or so is to think back to the different examples that we've thought about and what are maybe some objects or some functions that we have used in Javascript or Typescript that allows us to interact with these features。

 For example， rendering engine， networking， etcter。 So spend around two minutes on this。

 and then we'll come back and talk about it。All right， everyone， let's come back together。

Does anyone have any thoughts or like to volunteer maybe something that you all talked about or discussed。

Yeah嗯。Like like the event event handling Yeah， exactly， may I expand first。

 do you remember the name of the like object or function that you use to do that？Add event listener。

 exactly。 So add event listener is an example that interacts with our rendering engine because it's。

 it's connecting some javascript or some types of functionalityity to a an item or a node in our Dom tree。

 perfectfect。 Any other， any other thoughts。😊，对。Exactly， yeah。 I actually don't even remember。

 Was that alert。 Was the alert perfect。 So， yeah， that's， I completely forgot by that one。

 That's a great example as well。 So that is connecting our browser to code where we can call a function and then show up a pop up perfect。

 Any others， yeah。😊，Exactly， yeah。 So the color， the color picker getting。

 getting the colors out of there， I believe also falls into might fall into the do But There might be their function。

 So exactly。😊，Any others， particularly a hint。 We， we talk about the rendering engine a lot。

 But what about the networking service， yeah。Ftch exactly， right。 So we use fetch to make requests。

 And that connects our code to our networking service。 perfectfect， those are。

 those are kind of the main examples I was going for。 So great work。 right， So again。

 document is the one that we use to access the dom。 So typically。

 you write something like document dot get element by I D and then element dot add event listener。

 That is all part of this document object。 So that is a Web API。😊，And that helps us to connect our。

 our jascript code to the rendering engine。Thatettch other perfect one， right。

 The ability to utilize， right the networking service to make requests。

 make requests on HTP to get some result back from the server。Console is another one。

 So whenever you write console dot log， right， you end up printing something into the console of the browser。

 That is a browser functionality。 So there is this built in API that allows us to log or write errors。

 etc。 And then alert I know is not up here。 But that's a great example。 So there are many， many。

 many more。 And it's actually a list of them。 which you can see， I'll also give a bit of a hint here。

 set time out is another one。 So a lot of these， and the last few lectures。

 when I've kind of been referring to these things as quote unquote built into jascript， right。

 I've been using that terminology。 What I mean by that is actually these are web APIpis。

 So they're part of the jascript runtime， but they allow us to interact with our browser。😊。

And so again， if I click on this link here， there's many different options。 as you can see。

 there's a big list， things like Bluetooth， for example， battery status is one。 I think so console。

 right， we talked about that one， the Dom， right， document object model， all these different pieces。

 these are all web APIs。😊，Fash， for example。Any questions？Perfect。

So it's important to note here that web APIs are actually implemented by each browser individually。

 right This is important to note because again， we talked about the fact that we have all these different types of browsers。

 when I say， we have all these different browsers， Chrome。

 Safari Firefox they're all made by different companies and they might have very different implementations for how the actual pieces under the hood work。

 like the rendering engine or how we how it makes requests， there might be some differences there。

 And so the browser supplies the jascript runtime with these web APIs。

 So they are implemented individually by each browser so that and they're all kind of conformant to the same standard。

 So we can use them in our jascript code and then depending on what browser' running it on。

 it will run the correct functionality。Any questions here？All right。

So now we're going to expand on the first one， which is our document Web API and kind of begin to think about。

 well， how do event handlers then actually work， right， We say that we add some event listener。

 And then when you press， maybe， let's say you press a button， we run some function。

 How does it work in this diagram。So you can imagine here again。

 let's just say I got some jascript file， maybe from Google dot com。 right。

 We start executing our script。😊，So we will put our global frame in there。

 Maybe we call some function。And then maybe from within this function。

 this function has some code to add an event handler。 you know， add some event handler to。

 let's say some button on our website。 So let's say in particular。

 that we have some function F N where I've kind of added this just to my heap just as an example。

 So I have this function。 I've given it some arbitrary I D like one。 And we want to say that well。

 when some button is pressed on our website， we want this function to run。😊。

So what happens here is we will use the document Web API。 So you can see here。

 the first thing we typically do is we get the element。 So we say document。 So that's， that's our。

 that's our reference to the dom。Document dot get element by I D。 We get our element。

 And then we say element dot add event listener。 And let's say that the event that's listening to is click。

 And then I pass in my function in there。 Let's， you know， I've kind of， there's nothing。

 no functionality in there。 It's just kind of a shell。

 but you can imagine there's some function here that we're trying to connect。😊。

Right so what happens then is when we make this call dot a event listener。

 we will register Whitby web API this connection between a node in our dormittry。

 So you can imagine maybe this right here is my button So maybe there's this is some plus button。

 And this is the button that is， I'm kind of referencing with this green dot。

 And I'm saying that when I press this button， I want this function to run。

 So it's creating this association between an action on this element and some code actually running。

😊，哎。😊，Jumped ahead of my blur of my little pop up here。 So again， right。

 we register that event handler。 And then we get to a point where our script is done running， right。

 we ran our script top to bottom。 We've set up our event handler。

 And now our our global frame is idle， meaning there's nothing currently running。

 And now we're sitting there waiting for the user to interact with our website or our button。😊，喂。

And so what I would like you to think about now for again。

 a few minutes is when this button is pressed。Do you think that the document API adds a stack frame for this function and right directly onto our stack。

 I that okay to do， right？ Because remember we talk about the fact that when you call functions。

 right， you create a new stack frame。Is this good to do， Is this safe to do。

 Do you think there are any problems with this that might come up。

 So think about this for around 1 two minutes， Then we'll talk about it together。

All right everyone so any any thoughts here I guess I guess we'll start this off with just a kind of a semi anonymous poll don't worry I won't look at your faces I'll just look at the hands anyone who thinks yes。

 it your hand。Okay， and then what about no？Allright， so that seemed， from my point of view。

 pretty even here。 So let's。Let's talk about that。嗯。So it might seem。 So this。

 my arrow here is just me pressing this button as an example。 So I press this button and let's。

 let's continue on。 So it might seem in this case that I can just run my function。

I can add a I can add a stack frame directly onto my stack and I can run it and it seems okay because right now there is my global stack frame is idle right there's nothing that's currently executing on my call stack right But what if something else is already in the process of of executing let's say that we're running some code or a script is still running and we press that button really fast and we press that button while something is still going on right So let's say in this case。

 I'm running this function， something else and I press this button Well。

 if we just allow our document web API to immediately add this functions call this call stack frame directly onto our call stack Well we risk this thing of basically stepping over and already existing process we cannot interrupt if some process is currently executing。

😊，In this case， by something else function， we can't interrupt it by while it's executing to just immediately start a new process and add a new stack frame onto our stack So that's very important to note here。

 So in my original diagram here， it does seem fine because we're in an idle state。

 but you could imagine that if there is something running， then this would be an issue。😡。

And so I'd like you to think now back to one of your I'm sure favorite course is column 210。

 What data structure in Com 210 do you usually use to essentially keep things waiting in line。

 a first and first out data structure。Louder， queue， exactly perfect。

 So this is one of the situations where， again， you may have been wondering in your computer science career why data structures is taught so early。

 It's because data structures gives us a bunch of tools to solve problems。

 And maybe you've just been implementing this。 Maybe you were asked to make a cube。

 You may have not seen a reasonable application for one。 But in this case。

 you can actually see where a queue is， is going to be needed， right。😊，So again， Q。

 So what we do here is we add another item。 And again， my boxes here， it's a little bit unfortunate。

 So I'm going to try to do， at least for this diagram。Is you can kind of see where these are。

 I'm going to make these darker just for this particular slide。

 So you have a conceptual idea of where these things are。 There we go。

 So you can see that we add another item into our runtime called the task queue。

The entire job of the task queue is to essentially keep processes in line so that if there is some current process executing。

 we can essentially just say that， well， we want to run that function because we need to run this event handler。

 let's put it in line。 And once there's available space， then we can go ahead and run it。Okay。

So instead of pushing directly onto our call stack。

 whenever we call one of these Webby APIs like like like a event handler。

 it's going to add our function call into the task queue， not directly into our call stack。

De have an understanding on why this exists。Perfect， Cam。

 we don't want to interrupt an already existing process。So this function call will be lined up。

 It'll be queued up。 It'll be ready to go so that when the call stack is empty。

 when we're not currently executing something， then we can go ahead and execute it。😊，So in this case。

 once my something else frame is done running and my global stack frame becomes idle again。

 meaning we're not running anything。 at that point。

 we can then go ahead and execute that function That way。

 we're not interrupting any existing processes。And so again， once the call stack is empty。

 it's time to run our waiting task。😊，And so the next piece of our runtime is the event loop。

And so the event loop's job is just responsible for taking something from the task queue and adding it onto the call stack。

😡，Whenever whenever it is ready to be executed。RightSo the event loop is just going to constantly check our our stack。

 If the stack has some process on it。 we're going to wait once the stack is ready to go。

 Once there's nothing else currently executing， it's then going to take any waiting tasks from the task queue and push it onto our call stack。

 So deque the item off of our task queue and put it onto the call stack。😊，Right。

 so this allows us to essentially work with the fact again， that we have one call stack。

 This is a single threaded， right， Javascript is single threaded。

 And so we can only have one thing executing at a time。 And this is our way of managing that。😊。

Any questions so far？Yeah。Rightrank。There's only one print outside of local that find a all decade。

So it。I'll add on to that。 So I think what it what the event loop does is it will only。Like。

 if there is only one。 so there can be multiple frames right on the cost stack。

 because this function， for example， might call another function。 And so we can keep adding to it。

 But what the event loop will do is just say that as long as there is something above like there's some stack frame that's currently executing。

 whether that be globals or anything else， we wait。 And then immediately。

 once there is no frame above globals and globals is idle where it's not executing anything。

 that is when the event loop will kick in。😊，Any other question， yeah。

like you give that like second or two delay exactlyact。 Yeah。

 So great question from the front page you can hear it， right， Sometimes you load a website。

 You press something doesn't do anything for a little bit。 And then like。

 there's a little bit of a delay and things are loading。 This might be the reason why， because your。

 the cost tag is running a bunch of things setting up things。

 It hasn't gotten to your event handler yet， exactly。😊，Yep。That's why we're talking about this today。

 because， again， this kind of helps to connect different things we talk about and help understand why things work。

 So great， great question。Any other questions？All right。

So now our event handler function executes right， once we move it onto the call stack and it pops off the stack when it's done。

 right， So that is essentially how event handlers work。 Event handlers then paired with。

 So we use the document Web API。 We have a task queue。

 And this is what manages all of our functionality。😊，Now。

 let's round this out by talking a little bit about what we were talking about last week。

 asynchronous programming， right， It may have been because I used this terminology on Thursday。

 where I kind of said that we start some asynchronous process。

 we let the browser handle it right on on the side and then once it's done。

 we then do something with the result。 I think jascript is single threaded。

 it can only execute one thing at a time。 And so we'll actually see now with these different pieces。

 how asynchronous programming。 how asynchronous programming is is able to be done in a single threaded context like ja。

😊，Right。So you'll also notice that a lot of our web APIs， not all of them。

 but a lot of our asynchronous tasks do involve some sort of web API， right， So set time out。

 for example， that was a web API， fetchch， that was a web API。

 or' we rely a lot of these web APIs for a lot of our asynchronous tasks that we typically do。

RightAnd so remember our two implementations of async programming， we have our promise based one。

 what we talked about extensively on Thursday， and then our one example here with our callbackbased asynchrony with set time out。

 we just pass a function directly in and it will take care of it。哎。Any questions so far。All right。

 so let's explore how callback base as synchrony ends up working。so the good news is。

 is that callbacks base asynchrony with Web APIs， like said timeout are they largely function the exact same way kind of in the same process that we saw with event handlers。

😊，RightSo for example， let's say I have this one jascript this one line of ja。 I have a ja file。

 one line is this set time out。 We're going to we want to run that function after what 100 milliseconds。

 right。So again， we start off， this is what our script is， it's just one line。

 we will add our stack frame for globals。😡，And we call set time out。And so what set timeout does。

 remember， set time out is a web API。 And so in the browser。

 were asking the browser to say that in 100 milliseconds， we want to run that particular function。

 FN1， right。😡，And so then what's going to happen is that after 100 milliseconds。

 the Web API is just going to take that callback function and add it to our task queue。

 So 100 milliseconds in the future， the browser will take that function added to the task queue so that it can be executed。

After that sufficient delay。Any questions so far？Yeah。嗯嗯好啊。Yes， that's a very big， very big caveat。

 right。 So a lot of times you think that when I'm writing a set time out。

 that function is going to execute in exactly 100 milliseconds。 that's not necessarily true。

 The way it's implemented is that 100 milliseconds in the future， it will be queued up to run next。

 So if there's some process。 or there's a lot of code that's currently in our call stack is executing。

 It might actually be maybe a little bit later。 like  hundred5 or something milliseconds。 exactly。😊。

Yeah。I。Good question。 So I think the main thing would set time out。

 you can kind of think of it as a its it's an approximation。

 So we're saying that we want to wait at least 100 milliseconds before this runs。

 and it's going to run some time after that。 so it's approximate， if you're really。

 if you need to be very， very specific like down to the millisecond。

 then you might have to program your app in a way that kind of guarantees that nothing else is running so that it can immediately be added on to the call stack。

 So if you're， if like milliseconds really matter， then you might have to like structure your app in a way that allows it to work in that manner。

 Yes， this is a good question。 Yeah，😊，So good question。 So yeah， if we are in this case。

 so are you saying like once this starts executing FN。Good question。 So it is。

 it is executed ultimately by Javascript。 So what happens here。

 you'll see the Web API will add our function call to the task queue。

 And then eventually that function call gets added to the call stack and then Javascript executes it。

😊，Yeah。Good， yes， so you would。 So in that case， I guess what would happen here。

 I can kind of draw it out。 So if you had some event handler set up， let's say， right。

 we have something like this。 Its document。And then we have some， we have some kind of again。

Using my， right， let's say F N I D2， right， So what happens is is that when you press up that button。

We will add the。We will add that function to the task queue to basically run next。

 so there might be a delay if you press a button while some long operation is running between when you press that button and when it actually runs。

 it really just depends on you know how many how many expensive processes are in the call stack yeah。

😡，Yes， it's kind of an interesting thing to think about。 right Again， very important。

 So javascript is it's single threaded means one one thing can ever。

 only only one thing can ever execute at a time。 So even though there are a lot of user interactions。

 you may press a lot of buttons， there might be， you know， set time outs running。

 everything happens in a sequential order， right because one thing happens at a time。

 And we use this queue to keep track of waiting processes。

 and then we de queue one at a time and finish executing them。 So things like set time out。

 even though we write a delay， that's really just a minimum delay。 or like we press a button。

 there might be a very slight delay between when you press that button when something actually happens。

😊，Any other questions？Great questions， loving it today， so nice work。All right， so again。We would。

 again， I had here our event loop because our global stack frame is idle。 we run that function。

 it gets popped off the stack， and then we continue going。

And you notice set time out as well now is empty because we have run that function。

 So set time out is done with what it needed to do。So now what about fetch and not just about fetch。

 but what about kind of all promise based asynchrony。

 Because this is callback based where the Web API adds some functionality to the task queue。

So promise based asynchrony behaves slightly differently。

 The only difference here is that instead of using the task queue。

 it uses a separate queue called the microtask queue。

 So instead of just having one queue So that one queue is used for callbackbased asynchrony used for event handlers is used for most of our web APIs。

 But promise based asynchrony uses and all of our promise handling happens with this microtask queue。

 So just like how we add our task queue here。😊，And again。

 I apologize because it's a little bit hard to， whoops， I refreshed again。

It might be a little bit hard to see it here， but we have a box here for our task queue and then we have another box here bio microcrotask queue right so these are two separate things。

😡，O。😊，So then what happens here is。Whenever we， whenever we actually。

Kind of set some function to run。 So let me， let me kind of write out a very quick example here。

 right， Let's say we have fetch。 Actually， I'm going to use just some other。 I'm going to use F here。

And。We call this。 This is an asnc function。 And I write dot then。Here thought then。

 and then maybe in here， I call some other function bar。 or just as an example， what'll happen is。

 is that whenever we run this function。Right， were， we're going to perform some asynchronous task。

 that might be a fetch。 That might be something else。

 Once it is done executing bar will be added here to the microtask queue as a task to be completed。

 So it will be like this。 And then you'd have bar。Whatever。 So that will be cud to execute。

 But it's going to be cud in the second queuee， not the first one。And ultimately。

 the event loop will always prioritize the microtask queue rather than the task queue。

 so what I mean by that is that if there are things waiting in the microtask queue。

 it's going to execute those first， then it will move on to the task queue after that to execute。😡。

They're probably wondering why it's designed this way。

 This is an intentional decision by whoever was designing this and designing the JavaScript runtime because they believe that based off of how users work。

 responding to things like network requests， responding to promise promises should take priority because its user it's kind of defined by the programmer。

 so that should take priority there。So I have a question here for you all。

 What is the order here of execution。 So let's say that we run some code。

 I have these different functions。 And I suppose that these should have different names。

 So I'm going to I'm going to do that here， because I feel like， well。

 we'll go by the I because then the animation will get messed up。 So you can imagine。

 we'll just say this is function 1， function 2 of function 3， function 4。

 So what would be the order of execution here， given this arrangement assuming our event loop is empty any。

 any thoughts here。 we'll leave it open to。😊，Yeah， I think its so。're， you're in first， yeah。B2，4，5。

Exactly， yes。 so we prioritize or the event loop prioritizes the microtask queue， so。😊。

Our second function， first。Then our fourth function of ID D4， then function I 1。

 then function I D 3 in that order is how it is ultimately executed。哎。And so lastly。

And as I discuss with your partner for around two minutes。 This is our attendance check。

 There is no paper handout。 You can just write in the box。

 I'd like you to kind of describe this process。 imagine I have this script。 and I， you know。

 it becomes a jascript file。 We execute we start executing it。

 What are the steps here that happen in our final runtime diagram。 So spend a few minutes on this。

 We'll talk about it。 and then we should have some time to answer any midterm questions that you might have。

 Okay so attend should be open on gradeco。 You can go ahead submit。 should be a text box。😊，All right。

 everyone， does anyone want to kind of volunteer a description or start us off。

 at least on how this would on what this would look like as we executed in our final full JavaScript runtime model？

Alright， we， we have， we have a brave volunteer。 So we can start us off。

 What I'll do here is I'll I'll kind of draw out。 I have a， yeah， so I'll draw out。

 We get some jascript file。😊，Right， which contains our script。

 And then from here what what would happen if， if it helps， I'll go back to my old。

 there we go slide here。What do we start off with doing？Yeah。😊，So first thing that happens。

 we start off with some global stack frame。Global's perfect。Exactly， yes， so we will call fetch。

 And so we can kind of just draw， we can draw an error here。 So I'll fill in this part。 So we have。

 we call fetch。 And what fetch does is it's going to， again， I'm gonna go back to my diagram here。

 We'll just say， fetch is this。😊，And fetch is going to tell the networking service to make a request with this URL。

 right， So again， we have that URL。 We're telling the networking service to go make a request。

 And so this networking service is going to get started doing that by。You know。

 there's gonna be an arrow out that's going to start looking。 Allright， perfect。 So then。

 then what would， what would happen next。Close， so there's there's two。

There's two steps here that will happen first。 I guess the first step I'll note is。

 we finished running。Our program synchronously。 So like we started。

 we ran this and there's nothing else in our program to run。 So real small thing here。

 Im just going to write idle。 So our global stack frame is now done executing。😊。

And then close on task queue。 But one mind。 So what does fetch or what。How should I say this。

 Which type of asynchrony does fetch use， I use promise based or callback based。Thanks。Yes， promise。

 sorry Yes， you're right。 Promise based。 And so which， which task queue would be used for。

 would it be the taskque or the microtask queue for promise based。😊，Asynchrony。Exactly， yes。

 microtask。 So what would end up happening here is sometime in the future。Maybe again。

 with some expensive operation， we don't know how long the Internet takes to run。

 Maybe 200 milliseconds in the future。 We will， oh， and actually did。 I forgot a step here。

 So before I wrote idle， Another thing is that this here is a function。 right。

 So this is some function that we defined。 And so we need to add this to the heap。

 So I'll add like a block。 So forgot about that myself。 so。😊。

This is I'm just going to name it's some function。 I'm just going to write function here， lines3，2。

 do， four。I D 0。Lines to the four。 So we add that to our heap right and then again。

 sometime in the future， 200 milliseconds， whatever， later。

 the networking request we're going to get some response back from our server and then the networking service will tell the web API that we have some result。

😡，In in some form in some， you know， some mode。Maybe Jay saw in some other format。And then yes。

 what will happened is then our web API because we registered this function in the then in the then function for promises。

 we are going to add this function now that we have the result。

 we're going to add this function to the microtask Q。

 So I'll say that I want to run function I D0 here。😊，We add that to the microtask queue。

 And then finally， well， our event loop sees that our call stack is currently idle。

 There's nothing running。And so then the event， the event loop will just take this particular function。

So。And we run， we add that。 we add a call stack frame because we're calling a new function。

I'm going to try and keep my color somewhat consistent here。We add a new frame。I don't。

I don't think those colors are the same， but eyes might be tricking me， So we call function here。

 and then when we call function， what ends up happening。

 what do we end up running inside of our function。 Let me go back。Exactly， yes， we call console。

 and incidentally， console is another Web API， right so。😊，We have console here。

So this function will call console， which will ultimately output something into the result in our browser。

And then finally， once we're done。We pop this particular frame off of the stack。Yep。

So that was our full。 I know that was a lot more。 So if you missed some of those， totally fine。

 As long as you have kind of a general idea， the main thing here I want you to remember is just the fact that we add this to the microtask queue instead of the task queue。

 because it's a promise。 And as long as you kind of have that。

 if you miss some of the intermediate steps， its won't not a problem， yeah。😊，So close。

 so fetch our entire function， yeah， our entire function won't finish。

Ftch itself just makes like it just makes the request to the network service。

 So the actual fetch function will finish once we make the request。 But then we will run our like。

We'll run that function in our then block。 that'll happen after the fact。

So it'll log to like our browser， our browser tools。 like if you open the browsers console， it will。

 it'll run there。 So， for example。😊，I can just open。I have a lot of stuff on my screen here。

 but if I open up。Inspect， it's not going to work on here。 That's fine。 I'll go here。any browser。

 it's this console right here where it will be printed to yep。Yeah， but。

So the request itself will be completed once we get the result back from the server。

 but our entire process， yeah， will be finished once we run our once we log， yeah。嗯。😊，Like will it。

 is it finished after it logs？Good question。 So in this case， like this is very， very specific。

 I probably wouldn't ask there wouldn't be a question like that。 But if there was。

 it would be worded， I guess something like。Yeah， I。

 I'm honestly not too sure because I think with that one。

 the wording has to be very precise on the question in order for it to really be asked properly。

 I'd have to say something like when does the， I don't know。

 something like maybe when does a certain function get or call stack frame get popped off or something。

 that would have to be the question because saying like when does the when does the fetch function actually finished is a little bit ambiguous right。

 because depending on how you define like is just the fetch itself。

 like just the networker request finished or is like everything related to that fetch call finished。

 So yeah， I think I， I wouldn't ask something like that。 good question。All right。So。😊。

Great questions today， everyone。 So again， This is our final builtup jascript runtime。

 It includes the call stack， the heap web APIs and loop Task queue and microtask queue。

 And so you just learned how jascript works under the hood and how browsers work and how everything that we've been talking about actually runs in our browser So the runtime essentially underpins everything we do in web program。

 so this module was really about setting the core foundation of， for example， the Dom event handlers。

 how order functions， asynchrony， all the core pieces that we need。 And all of these。

 you can see how it works in our browser。 throughout the course going forward。

 we're going to be adding a lot of new different tools。

 things like react and other tools building up our toolkit for building much larger more fun interactive web applications。

 However， it's important to note that even though as we add all of these different tools as we will throughout the semester past our。

😊，Fundamentals module， in the end， everything that's running。

 no matter how fancy of the tools we're using， is purely just jascript in our jascript runtime。

 So this is the foundation of everything that we will see going forward。😊，So in the remaining time。

 I want to do two things because we have a few minutes。

 So I want to just real quickly remind you where the details for the midterm are。

 So that's here on the website。 you can press details and what this will do is this will open up some pieces so we' have things about the midterm formatting here So things like's 75 minutes。

 It's on paper it's multiple choice， some true false some apply。 short answer， etca。

 two main things in here that I want to keep in mind which hopefully will help to reduce your stress number one。

 there will not be code writing。 you do not have to write Typescript code because remembering syntax and writing it out on paper is your hand will be so afterwards。

 the graders are not going to be happy。 And I don't think that that's a good that's really that's not a necessary thing to test because you'll be doing that throughout the semester in assignments In addition。

 there will also you will not have to draw memory diagrams at all。

 So memory diagrams and I'll be graded。 you can use them as a tool if you。

To help help solve any problems we won't be graded on those。 And then in here under midterm content。

 these are individual each of these sections essentially correspond to a section on the exam in the same order。

 So you can see we start off HTML CSS CSS box model。

 some Dom diagramming questions So there are practice questions and a solution for these you know exactly what to expect for that。

嗯。😊，Some very minor stuff from our first lecture with the client server， Typescript， some questions。

 event handling， I linked here the solution to our L04 solution。 I think if you。

 if you understand that， you'll be good for this section。

 So as long as you look through that and understand it， you'll be good。😊，Coode reading。

 we also have some practice questions， and the solution。For those， you can go through these， again。

 they range of difficulty。 There are some that are quite difficult and are above the scope of theyre marked this challenge。

 so you can think about them that's harder than what would be on the exam。

 but it's there just so that you know you can kind of really test your understanding So I recommend doing these and if you have any question on these。

 you can feel free to ask me or any of the Ts as well。 And then finally。

 something that's very important here。 it's written in blue in purple as well for strongly recommend and hint again here So one of the things that we really want to stress in this class。

 one of the things you want to get out of it is not just to understand syntax。

 how things how things work coding something up。 but also why we do what we do and why we're using certain tools that we do throughout the semester because if you go on to build other projects you work in a company。

 you do something else， they may use a whole different set of tools。

 But if you understand why we use a certain classification of。

ToolIf you understand kind of the core concepts， then that is very applicable beyond and anything that you do。

 So I highly recommend that you look through these questions。 You can try in your mind。

 kind of coming up with an answer to these， write these out This that's a hints。 This is helpful。

 because these are our core essential questions for， for our class for this particular module。

 So if you understand all of these that is， that means that you understand a good。

 pretty much everything that that we want you to know in terms of coverage。😊，And then finally。

 some extra credit questions from today， some of the content today。 So， you know。

 if you're still trying to wrap your head around things that we talked about last week。

 feel free to just study that。 This is， you know， after you're done。

 maybe with a midterm and want to look over this again to round out your understanding。

 Feel free to do so。 But don't stress over kind of I personally do not like giving new content before a midterm anyway to test on。

 So you have some time to digest it。 So this will be extra credit。😊，And then finally。

 I've kind of listed here kind of the core key pieces of each of these lectures。

 So if you just want to， you kind of want to have like a mental map of what's in each lecture that' might be important to know that is also listed here。

Are there any questions about the midterm or about any particular thing that we've covered so far that you would like to ask？

Yeah。Good question。 How many questions I don't know exactly。 I will say， though， that it's。

It matches pretty well to like， these are each sections。 Each section might have like。

It varies like dom diagramming。 It might not be that many because it's just a diagram。

 Some of the others might have like 5 to 10 each something like that。 but it should be。

 I will say that the length I feel is pretty similar to last semester and last semester。

 they had 50 minutes to do it。 So I feel like L should be okay， yeah。Any other questions？All right。

 remember one last thing this exam is only or this midterm is 10% of the grade right so do not stress too much about it it's a good diagnostic tool for us to know where people are so best of luck if you have any questions feel free to ask be happy to help we'll see see you all on Thursday so you can ace our first midterm Thank you。



![](img/eb99599e5e3d5e0f9928704a8cfc9c8a_11.png)