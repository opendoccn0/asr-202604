# 【全集】北卡罗来纳大学-现代Web编程-中英字幕-1080P-p06-Lecture-6---异步-TypeScript--BV1ToXHBuEhw_p6-

Alright， welcome back to another lecture of Com 4，26， modernern Web programming。 This is lecture 6。

 We're gonna be expanding on our， on our notions of Typescript and what we can do with Typescript today to kind of round out our fundamentals module。

😊，Thank you。 Al right， so we're going get started with some announcements here。

 The first announcement is that our the assignment a 0，2 P art maker that is due next Tuesday at 11。

 that is incorrect up there。 It should say 1159 PM。 So again， if you haven't started already。

 please make sure that you do so。😊，And then in addition， some note that if you saw on the syllabus。

 you have probably been aware， but we're one week away from our first to midterm。

 So we're going to go over some of the midterm expectations more next class on Tuesday。

 I will note though that today's lecture is kind of the main end of the content that's primarily going to be on the exam we're also going to have more content on Tuesday。

 some of which might show up as extra credit because it helps to round out everything we've been talking about there will be midterm review。

 So both midterm review questions and as well as a study guide and other review materials should be posted by tomorrow at noon to the website and I'll make sure to make a Can announcement about that。

 All right， and then a quick note， I know that some of you if you have a accommodations you've already reached out to me especially in the last last day if you reached out to me。

 I haven't had the chance to respond yet。 However， if you haven't reached out， make sure to do so。

 make sure to schedule the exam if in the A testing center if needed and they'll be able to work with。

You all for that。Are there any questions here？No questions。 Good， Okay， so。

We're going to recall all the way back from lecture 1， this idea of our client and our server。

 We've been talking throughout the last few days about things like HM L， CS， jascript。

 and we've really been diving into typescript and the features regarding high order functions。

 functional programming， etc， But ultimately， again， as we have been learning in this module。

 how does the Internet work， well， we have these two different kind of classifications of devices。

 we have our client， which is our which is our laptops where we are actually loading our websites。

 And then we have some server and the job for the server。

 simply to respond with the files necessary for that website to work on our computer， H TMl。

 CS and jascript right So whenever we load our websites， our browser is requesting these resources。

 these files from the server And in addition， if your website has things like images。

 which are personal portfolio probably did。 then you will also be request。😊，Ims， perhaps from。

 from the server and download it so they can appear on the website。

 So of many different types of files that we can fetch。However。

 files are not the only thing that we can we can request from the server。

We're going to see today is that not just files。 we can also request raw data as well。

 The server might be responsible for holding some data or calculating something。

 And we might want to request that data directly from the server。 So instead of a file。

 like H T M L or C， S S or jascript， we get some raw data instead。哎。😊。

And so in order to load this data， like we do when we go to a URL and we get some HM back for a website。

 there is a route that we often that some that some server will end up exposing that allows us to access this data。

 some your route or some URL。 This URL， its goal is to respond with some data is typically known as an API endpoint So API。

 if you have not heard of this term before in any of the other classes stands for application program interface right So all an API is。

 is it is this idea that it is a entry point of communication for some system right So for example。

 our server， if it has an API endpoint， it is an entry point where other computers on the network can communicate with the server to get some information out。

😊，All， so API is can be viewed generally in this case， though。

 they are just a specific route that the server whenever the server gets that。

 whenever a client tries to request a resource at that route， instead of getting a file back。

 we get some raw data。Yeah。So let's， let's try this out。 So I have an example URL here。

 You're welcome to copy this。 If you have the slide open。

 I'm also going to do this where I have some server that I have a set。 And if you go to this URL。

 instead of getting a website， you're going to get raw data back。

 And there's two different ways to do this。 we can either just just like our browser。

 we can use our browser to make this request。 or you can even use the command line。

 I'm going to show both examples here。😊，So if I go into my slides and I copy this URL。😡。

I'm actually going to open this in Chrome because Chrome makes this makes it kind of nice。

 So if I paste this in。Right， you can see here that now what has appeared in our in our browser window is no longer a website。

 right， This is not anything that that looks particularly great。 It's not been styled。

 There's no elements here。 It's just raw data。And if you're in Chrome。

 there's also a check mark at the top left， which makes it easy to make this a little bit more readable called pretty print。

 So if I checkmark this， you'll see that。We end up with something that's a little bit more readable。

 Can kind of see that you might be able to now pick up a pattern as to what's going on here。

 It wasn't clear from the URL。 This is loading information of of C S organizations as part of UNC computer science。

 You can see things like App is in there。 C， S social good is in there。 Hads。

 Carolina analyticslys and data science is in there， etca。😊，喂。Now。

 we can also load this data directly from the command line using the curl， the curl system utility。

 I'm going to show this as an example here。 So I'm gonna to open up my terminal。



![](img/40fd4c38732f27435a7accd2c16c76c1_1.png)

And I'm just going to， I have my URL。That I've copied， I'll copy it again just to be sure。

 and you can try typing in curl and then paste in that URL。

 and you'll see that we can also download all of this data directly in our command line， right。Now。

 curl is usable for other things as well。 It is usable for websites。

 All curl does is it makes a request to some URL。 So even though I've I've shown it here with data。

 you can do this with a traditional webp page  too。 So like if if I typed in curl。

 and then let's say that I try C S X L do UNC do ED U。Actually。

 let me try a different one here because I think。

![](img/40fd4c38732f27435a7accd2c16c76c1_3.png)

There are some permission issues with that。Let's just try Apple。com so curl。



![](img/40fd4c38732f27435a7accd2c16c76c1_5.png)

Apple。com。There we go。 So you can see here that it's telling me there there's a bit of a there's information that the particular URL。

 It actually wants me to use www do apple dot com instead。 So Ill I'll do that here as an example。

 So www apple do com there we go。 So you can see a lot of stuff is printed out here。

 But this is actually all of the HTMLm of Apple do com So just like when you make a request to a server using your browser and it brings back a website showing here。

 this is the same thing in the fan line， it's giving us that Hm So that's a little bit of a regression。

 But it's sometimes if you're working with different programs or different scripts where you need to access website data。

 you might use this particular system utility。😊。

![](img/40fd4c38732f27435a7accd2c16c76c1_7.png)

All right。So let's go back here。And。This particular data， if you look at it， we have this。

 we have a very specific format that we're using here to represent our data。

 It kind of looks very similar to something like maybe a Python dictionary。

 as as a data structure where we have these braces。 And then we have kind of these objects。

 I can make this a little bit bigger because I realize that this is a little bit small。 So me。

 let me zoom in on this。There we go we have data， which is a key and then associated with it is a value。

 which in this case is a list of organizations inside of one of these organizations between these curly braces。

 we have different properties like the name of the organization we have name and then the name of your organization is mapped to in this case。

 app team in Carolina we also have shorthand which is just a shorter abbreviated version of the name and then we have a de as well。

 So you can see that we have this mapping of keys， which is some descriptor of our data to a value which is some record in our data。

😊，And this particular format that we are using here。😡，Let's go back to the slideshow。Right。

 this particular data format is called Json or jascript object notation as it is kind of abbreviated。

 right， So you can see in there jascript object notation， right。

 So this is kind of representing jascript objects， but just in a in a in a textual way。Again。

 JON specifies values and specifies data in this key value format， very similar to again。

 a dictionary or a map data structure that you may have seen before。

 We have a key and then associated with that is some value。嗯。

And the good thing with with storing and representing our data and our servers sending back data in this format of Json is that it makes it very easy for us to take data in this format and then represent them as objects in our code。

 It's kind of part of the name here in terms of jascript object notation。

 right this idea that we have this textual representation。

 and we want to convert it into objects in our language。

 There's a standard format for how this works。😊，And the good news here is that， of course。

 web apps are only one type of application。 You could have different applications written in different languages。

 So， for example， ios apps might be written in Swift。 Android apps may be written in Kotland。

 you might be maybe working with some some program or service written in Python。

 And the good news is that if our data is all represented in a very kind of standardized format。

 then we can load this type of data into other applications as well。

 So if we have one standard that we follow， then all of our other applications can can parse and and work with that data that is given back。

😊，Any questions here so far？All right。So the question is， then， is that if we have some data。

 let's say we have this C S organization's data， and we want to create a website that shows this data。

 right， So this idea is that we want to go to the server。

 get that data and then do something with it in our Tyscript code。

So how do we go about loading data from one of these API endpoints in our TypeScr code？

Right so there is a very nice function built in to JavaScriptscript typescript called fetchch。

 And all fetch does is this is going to go to sub URL and it's going to grab the data that the server gives back and then we could do something with it right It's making a request for us to an endpoint and then return back some data。

😊，There's a problem though with this， which we're going to see。

We cannot just run something like this where I create a variable named data。

 and then I call my fetch my fetch function， pass in the endpoint。

 and then continue on with my program。😡，why is that？ Well。

 if we think about even in back to our memory diagrams and how we worked with jascript， Typescript。

 one thing you've probably noticed， right， is that in we're working with our memory diagrams。

 we have a stack and we have a heap。 We have only one call stack。Right，Jascript， therefore。

 is a single threaded language。So what this means， ultimately， is if there is one call stack。

 we can only perform a single operation at a time in our， in our program， right， We run line by line。

 and we're going to essentially compute one line， move to the next， Comp that， move to the next。

 and so on。😊，And the problem that we end up with when we are fetching data is that fetching data is a very slow process。

We need to connect to the Internet。 We need to request the data。

 and then we need to retrieve the data， right So there's a lot of different steps that happen in this process。

 And this can take a while， right connecting to the Internet， as you all know。

 and probably have experienced in Cn before I that Internet speed can be really slow。

 You try to load something。 It takes a long time to load。

 or maybe you're trying to get a lot of data back from the server。

 let's say you're trying to get a list of all of the computer science students， right。

 I think there are thousands of students in our department， that could be a lot of data at once。

 And therefore， it would be very slow to fetch all of that。 So depending on things again。

 like Internet connection size of the data， anything else， this process can take a very。

 very long time。😊，What are the implications then of this。Well。

 imagine we have a script that looks something like this where we have console do log start。😡。

We fetch our data。Console log data， and then console log end。Right， we would start off。

 We would print out start。 But then once we get to this line where we're fetching our data。

Things might， things might pause because， again， this is a long process。 We start fetching data。

 but it might take a long time for us to get any result back。And remember。

 Typescript is a single threaded language， which ultimately means then that our program is entirely blocked from doing anything else while this particular fetch call is running。

哎。And the implication then is if execution is blocked。

 meaning that if we' if we're stuck doing some process that takes a long time to run， well。

 then nothing else can happen on that page。 any other functionality that you might have whether that be event handlers。

 whether it be animations and you're moving a mouse， everything is is frozen。

 you cannot interact with a site at all， because no jascript can run during the time that our data is being fetched。

 And so even though fetching data might be maybe 100 milliseconds，200 milliseconds。

 if you have a lot of that happening in your program， your user。

 if they're trying to interact with something， they will notice that nothing is happening while that is that while that's happened because our program is running every line really。

 really fast， back to back back to back， there's no real hiccups in that process。

 but if we introduce these operations that take a really long time to run。

 then the user will begin to notice the facts that the application is freezing。😊，Right。

 so this is obviously very bad。 And we then would need a way to prevent these what we call expensive operations from blocking our thread。

 right， So when we use this word expensive， usually expensive means right。

 resource intensive in some way。 sometimes that's space intensive。 in this case。

 it's expensive because we are expensive in terms of time usage， right。

 So when I call an operation expensive， I'm saying that it takes up a lot of time in order to complete。

And so the solution then ultimately， for this problem is asynchrontous programming。 So in。

 in a course， like 001， you may have， I'm honestly not fully up to date on what the 301 curriculum contains。

 They might talk about asynchrontous programming。 If not， though， today。

 you're going to see how asynchronous programming works in the context of jascript and Typescript。😊。

So are there any questions here so far？All right。So what is asynchrontist programming？Well。

 the entire idea with asynchronous programming is saying， okay。

 what if we start some expensive process， Let's say fetching data takes a long time to do。

 Let's say we start it， but we basically offload that process to the browser to complete。

 So the browser can worry about that and do it in the background。

While that is going on in the background， we're going to continue executing code because again。

 the idea is that instead of waiting for our fetch call to finish running。

 let's instead continue on and do other things。 And then once our data comes back。

 then we can do something with it So the idea is we start some expensive， long process。

 it's moved to run in the background。 And we are going to and the browser is going to take care of that。

 We'll actually see this on Tuesday how it works in the sense of as we said jascript write is single threaded。

 So we're assuming that jascript is running one item at a time。

 But our browser also can do some other things such as fetch data in the background and so on。

 So we're saying let the browser do that。 we continue executing our scripts。

 And then whenever that process is done， the browser will notify us as notify the program saying it's done and then run some code with the result。

😊，Yeah。So I I have a script here to kind of showcase what this， what this will look like。At the top。

 I have console log start， which is saying that'， you know， that's we're just starting our program。

 And then I have a， I have a function here called perform expensive operation。And inside of this。

 I have my expensive operation。 Let's just say that this is an arbitrary function。

 It takes a really long time to run。Right。So to use asynchronous programming。

 what we do is we mark that call to an expensive operation with our await keyword。 right。

 We're saying that this particular operation。Is going to take a long time to。

 It's going to take a long time to run。 We'll， we'll add it the await keyword to it，With that。

 any function then that contains an asynchronous or sorry， contains a weight await keyword。 like so。

 we have a weight expensive operation。 Any function that runs one then needs to be marked as an asynchronous function。

😊，So you can see here， in my expensive operation， we marked it with the await keyword。

 And then our overall function， we're going to mark with async。😊，哎。Any questions so far？Alright。

So then what actually happens then if we were to run a program like this， right。

So the way that TypeSscript handles it is when we call an asynchronous function。

Instead of returning some data back， like in this case， we're loading C organizations。

 instead of returning that back， it's going to instead return an object called promise。 Okay， now。

 promise is a generic， It's a generic object。 So it wraps around whatever data that was initially supposed to be returned。

 So if I was returning a string， what we would instead return would be something like promise of type string like this。

😊，Right。And the idea here is that our promise object。

 You can think of it almost like an empty shell or an empty placeholder。 right。

 We're saying that we are， we've kicked off some async operation。

 it's going to happen some time in the future。 We're going to promise that some time in the future。

 this is going to be filled with some data， right We're not guaranteeing that like immediately。

 we have any data returned。 right， So we're just saying this is an empty shell。

 We'll have data at some point in the future filled in here。

 but this will allow us to continue running our program。

 if we don't have any data immediately filled in。😊，喂。Are there any questions with this？Alright。

 we'll see， we'll see some examples of this。 But again。

 you can just think of the fact that we are running an asynchronous function。

 The idea is instead of blocking our program and saying we cannot continue running other code until we get a result。

 We'll just continue。 We'll just continue running。 And that at some point in the future。

 when our data is returned， then it'll be filled in。😊，Yeah。Something await operation。 We it still。

 it not like that operation done or that still aside。 Good question。 Yes， So the await keyword will。

 the await keyword is what essentially kicks off that operation to complete。

 And so when we mark our function with a weight。 what we're saying is that ultimately that the return statement might。

 the return might happen in the future。 It's not going to happen immediately。 Yeah。😊，有。All right。

So what I' would like you to think about now then。😡，Is consider， consider the same script。

 assume that the expensive operation， maybe it takes you know， a few seconds to run。

 but it's ultimately going to spit back out the string。 I love Confor 26。😊。

So I'd like you to think about what would we then expect this program to execute， or sorry。

 output when we were done running it。 So you can see in the bottom here。

 I added a console log end and then console log result。

 So talk with the people around you for around one to two minutes。

 Think about what what we might expect to happen here and then we'll come back and and talk about this together。

All right， everyone。 I hope my， I hope this is on， but。

Does anyone have any initial thoughts or any comments or concerns about about a question about this particular question here。

Any idea on what the output might be or any， or does anything look a bit or you're not sure？Yes。对一可。

Yeah， so I guess I will， I will say that that is what you would expect you would expect to happen。

 right， is that you would have end to printout。 And then our result here will end up printing out I'm going to show you。

 though， And this if you're wondering that because this is a little bit of a of a trick question because I wanted to think about about this。

 right， what we would actually end up with would be something that looks vaguely like this。

 We would have start， we would have end and then what we print out next is just going to be the promise object that we have The reason for this。

 is because if you think about it。 our program runs these lines extremely quickly。

 like nearly instantaneously back to back。 right， So we will print out at the top console log dot log start。

 right， so we will。😊，We'll run this line and then immediately。

 we're going to run this line and then immediately we'll run end and immediately we'll run this console log result right So there is no guarantee that our expensive operation has is going to finish by the time we get to this console log because these three lines are essentially happening back to back with very little time in between maybe one millisecond for all these three to run。

 However， that expensive operation might take a much longer time like 100 milliseconds or 200 milliseconds to run because it's an expensive operation。

 It takes a long time And so we're not going to get this we're not going to get a result。

 We can't guarantee that our result exists by the time we run that console log right。To。

 to kind of illustrate this in a， in a more in， in a diagram here， I have two columns。

 I have my execution sequence， and then I have this async process column to kind of help us think about how this runs。

 The first thing that we run at the top， Con start， right， So we're going to print out a start。

Then we call our perform expensive operation， which is down here on this line resolve equals perform expensive operation。

 That's going to start some asynchronous process。😊，And then immediately。

 we're going to print out console log end and immediately print out console dot log result。

 It might be， though， sometime later by the you know。

 it might be some time before our operation ends up actually completing and giving some result back So you can see that our results intended value that coveted string I love Con4 26 is not actually going to be returned until after we get maybe some time later。

 however long， however slow internet is etcter。😊，Right。

 and so the entire idea here is that we can really only do something with this value after we find it。

😊，Right， so our current way of trying to get this result back is obviously not， not correct。

 It's not going to work because we have no guarantee in our current setup that our operation completes。

Right。So instead， I'm going to show you now how promises are actually supposed to be dealt with。

Which is going to be with this syntax。So what we do is instead of saving a variable where we say con result equals and then perform expensive operation。

 we're going to call perform expensive operation。 And there is a method on it called dot then。😊。

What this particular method takes in as a parameter is a another function， right， So this is why。

 again， this is another example where higher order functions are showing up in Typescript because they show up very。

 very often。so you can see right here， this is a function。That is being passed in to my then block。😡。

And all this function specifies is what are we going to do with our result once we retrieve it。

 So we'll assume that the result is the input into this function。 And then once we have it。

 we can then do anything we want with our result， including logging it out。😊，Al， so again， here。

 I may have jumped slightly ahead of my little annotations。

 so our promise objects have a then method that take in a function as a parameter。 This function。

 again， is how we deal with our， our result once we have it。😊。

So once this asynchronous operation completes， the promise object will call this function and pass in the result as the parameter right here。

So this function will only run once our result as， is once we get our result from this asynchronous process。

This， again， allows us to do something with the result。

So how this looks in our execution sequence to kind of illustrate this。

We start off again with console log start。We then call our perform expensive operation function。

That's going to kick off our asynchronous process。We will now console log end right here。😡。

And now that is the end of kind of our main synchronous sequence of operations。Sometime later。

 our asynchronous process is going to complete。And then the function that was passed into the then method is going to be called。

 So this function right in here from here to here is going to be called。

 Now that our operation has completed。And what I say this。

 what I'm saying is is that that function is added to the call stack。 right， So we。

 we add that function in。 We run it just like any other function call。

 And we will now console our result out。😊，Right， so now our output here is correct。 We have start。

 We have end， and then we have Ila 426， because this console log did not print out until we had a guaranteed result from our operation。

Yeah， question。嗯哼。😊，Thank you。It will likely print a。 So in the other example。

 and I can go back to it， just for。There we go。 So in this example here。

 the result variable is actually going to be that promise object。

 So it's just going to print out like a promise。 So it'll look something vaguely similar to。

Let's go back here vaguely similar to this， where it's just a promise object。

 And it says its current state is that it's pending because you don't have a result yet。 Yeah。

 so it'll be something like that， yeah。啊。😮，Good question。 So the only problem with that then is。

 if we have an await operation， the function that is the function that it's in also has to be marked async。

 And since we're at the global scope where there's no way to mark our global。

 like our global script is async。 So that wouldn't work。 however。

 if it was nested like inside of another function， then you could do that。

 The only thing is ultimately， every time you have some operation awaited。

 it's going to be an asnc function and calling an async function will always give back a promise。

 So you'll always have to work with the promise in some way。 Yeah， yeah。😊，O改好。嗯哼。

And the program That's a good question。 So if you added some sort of halting a process。

 then it would probably you would， if you timed it right。

 you would get a promise with a with a result in it。 So instead of promise pending。

 it might say like promise complete or success or something like that and it would have some data in it。

 the only problem with that is， while it is possible。 in a lot of cases， you know。

 the amount of time it takes is not really known it could be very fast。 It could be very slow。

 there's different variables that are associated with that。 And also， again。

 if we have something like that。 if we have a weight clause。 Again， our program。

 like our website will be entirely frozen yeah。5。What of。Good question。 So yeah。

 how this And actually， we're going to be showing this on Tuesday and actually how the browser works。

 because will this will help。 What happens， though。

 is we're going to run our script and that if we think of our call stack and the heap。

 we have our operations we run everything we add onto the stack。

 And what will happen is with these promises once that promise is done。

 we will add another frame onto the stack。 So you will your program。

 even though your main script may finish executing jascript is still waiting like jascript as the runtime is still waiting for any other stack frames to be added after the fact。

 It's kind of the same way with event handlers。 So let's say you have an event handler on clicking on a button our scriptes finishes running before we press that button But once we press that button。

 then we call that function。 And so even though our script is done running Javascript as a whole is still running。

 so we can。😊，All extra functions as we need to。Any other questions？Good questions。 All right。

So another thing here I want to note is that。We handled。Like let me go back。

 let me catch myself back up to where we were。Which was here。 There we go。 So another thing is。

 is that there might be a situation where our expensive operation fails at running。

 and an example of this， and maybe we fetch and our URL is invalid or our internet shuts off randomly in the middle or something some problem happens。

 we can also handle the error state using the catch the catch method。

 So we have a then method on our promise where we can register some function to run on a success case where we do get some result。

 But if there is an error that happens when we're trying to do it， we also have a catch state。

 So this is just some extra information。 if you if you need to handle an error then you can。

 So for example， a good example here might be if you're on a website that shows all of the computer science organizations。

 if you successfully get those Sure you can show them on the website。 And if there's an error。

 maybe you want to display of user， sorry， there is an error fetching。

 please try again something like that。 So sometimes we'd want to handle。😊，That error case。All right。

 any questions here？Alright， so now knowing this， we're going to。

 I want you to think about this example here and try and figure out what the order of our output is going to be。

 So I have two functions。 I have cat， which has some operation in it。

 that's going to take 500 milliseconds。 I have dog with some app operations is going to take 100 milliseconds。

 and then I have console I call cat2， I call dog， and then I have another console log。

 So think about what would the order of these outputs be right。

 So ultimately my programs done running。 somewhere1，2，3 cat and dog。

 right I should print out and some order。 What is the order of that output。

 So spend around three with the people around you discuss this。

 and then we'll come back and talk about it。😊，All right， everyone。

 I think we had a few minutes to discuss this。Does anyone have a hypothesis of what the answer might be here？

Yeah。1，2，3， dog cat。 Who is it， who， whoever got that， raise。Good， okay， so yeah。

 that is the correct answer， which seems a little bit strange here because， again， we have。

The order of our code is， is one cat 2 dog 3。 And if even if you think about it and you move the async functions later。

 then it looks like 1，2，3 cat dog。 But， yes， the answer is 1，2，3 dog cat。 So let's。

 let's take a look as to why。So the way that I sometimes like to draw this out。

 there's various different ways that you can kind of work through these problems。

 One way that I typically like to do it， and you'll see is for these operations。

 it's going to take a certain amount of time。 You can almost draw like an arrow off to the right to kind indicate how long it will be。

 So the first thing we want to do is we want to run everything synchronously right top to bottom。 So。

 for example， we run console dot log1 first。And so our output。1。😡，Is first。

 right then the next thing we run here is this cat operation。 And cat。

 Well we said here that cat's going to take about 500 milliseconds to complete。

 So I can kind of draw here like 1，2，3，4，5， right， This is like 500 milliseconds。

 roughlyough speaking right， It's going to take 500 milliseconds to complete。

 And then 500 secondsds later is when we'll get some result back。😊，And so remember。

 because this is asynchronous， we're not going to just stop here and block our program。

 we're going to continue running the next steps。 So what's next is going to be this console dot log 2。

 that is our next operation that we run immediately after。 So our output of two shows up。😡。

Then what is next year？Well， we run dog。And this dog operation， we said。

 is going to take 100 milliseconds so I can kind of draw a little shorter arrow here。

 That's like this is going to happen 100 milliseconds in the future。はい。Again， and again。

 we don't block here。 We continue going。 So I can say， all right。 Well。

 what's next that we can do synchronously， that's going to be this line。

 which is going to print out three。 So now we have output of 1，2 and3。

 And now we can say now that we've done finished everything sequentially is again。

 we're assuming that sequentially is running extremely， extremely fast。

 So it's never going to in any example that I give。

 I'm going to give very large delays so that you never have to worry about will we have something run。

 right we're just going to run the entire what we can synchronously top to bottom。

 then worry about our asycing cases。 So then the first thing that's scheduled to happen is going to be our dog operation completing 100 milliseconds in the future。

 And so since that is now completed， we do have a result now that has been that has been outputted I just left we don't really know what this result is。

 but some results outputted。 And so therefore， we are then going to run the function that is inside of this then block right。

😊，So we'll stay here。That and I'll kind of match my colors， we'd run this。

 and so our output here is dog。Right， next， because that was the next thing that was scheduled to happen。

And then 400 milliseconds later， our cat operation completes。

 And so now that the cat operation is completed， we are going to run this function。😊。

Which has been registered to happen once cat completes。And our result here is going to be。At。

All right， so our answer then would be 1，2，3 dog cat。Any questions here？So one thing， again。

 like I said， these arrows are helpful。 It can kind of draw them proportionally if it helps。

 or it can just sort them based off based off of the time。 This case。

 I kind of draw sometimes lines is just 100 millisecond increments。

 Im usually if I give any question like this。 or if I ever。

 any of these examples will always be some large number。

 like 100 or greater and usually increments of 100。 It's like 100200300。

 That's just the way that it makes it easier than to solve as well。😊，So now we have a more fun one。

 This is an。 This is the attendance question for today。

 So I'd like you to do is to think about the output here。 This is a bit of a challenge。 I will say。

 because we're combining now what we had from from Tuesday with high order functions with asynchrony just to kind of make us think about what is actually happening。

 What is running in what order。 So I think we have two functions。 We have foo。 Now。

 notice that foo also returns an async function。 That's where a high order function comes in。

 It tells you how long these run。 And so try to find the output。 and then we'll come back together。

 You can also ignore the thing about the selfie into the paper。 We don't a paper today。

 You could just type in what you think the answer is into the box。 And that'll be fine。😊，All right。

 everyone， quick note。 If you already submitted your gradecope submission early because we forgot to add this into into the attendance check。

 try to refresh， you can edit your submission， there'll be a second question for a mystery word and that mystery word here is boo So just type in boo。

 that'll be the kind of making sure that you're here today in person。 Al right。

 so make sure that if you didn't add that in， you edit that in and then we'll span out 30 seconds for that and then we'll go ahead and work through this and see what you all thought。

😊，All right， everyone， make sure again that if you were submitting for a attendance check that you added in the mystery word boo as a second question now。

Does anyone have any thoughts ord like to share what they think the answer for this particular example is。

 What is the order of our output。Yeah。Yes， okay。 so say she said， boo， return， borrower， turn boo。

 any， everyone what do you all Dave， raiseise your hand， if you got that as well。😊，Alright， pretty。

 pretty good。 So that is correct。 I'm going to again walk through it。 So great work。 if you had that。

 let's， let's work on this together here。😊，All right。All right， so what are the， well。

 our first two lines are just creating functions， right， So no operation is really。

 there's a print statement happening there。So the first thing that happens is bar。

 which is this particular function call。😡，Bar is run， right， but bar is an asynchronous function。

 We say that it's going to give a result back after 200 milliseconds。So I kind of draw out here。

 right，100，200 milliseconds in the future is when we're going to get some result。Remember。

 we don't block our program。 We run immediately， the next line。So we're going to go to our next line。

 which is running this fo method right here。Right， now。

 if we look P at the top is an asynchronous function。And we're saying that in this function。

 we have one operation before we return。 That's going to take 100 milliseconds。

 So we're saying here that after 100 milliseconds， F is going to return。 Now。

 what it returns is not some value， but it's actually another asynchronous function。

 So the result of fo， instead of being some value， it itself is an as function。

 but this should only take 100 milliseconds to return。😊，Alright。

 now one thing also note because actually forgot to mention this。

 but somebody in the front mentioned it， which is great。

 So you may notice there's this syntax here where Res， there's no parentheses around it。

 Typesscript has a lot of shorthand notation for some of these error functions。

 So if you thought that this was a syntax error， is you can have parentheses around here and that's totally fine。

 another thing that's very common， I don't know if 301 covers this。

 but a very common convention in a lot of languages。

 including Python and Java and Swift and Typescript， whatever。

 is if you have some variable that is going to be passed in that you don't use。

 You can just leave it as an underscore。 So instead of giving it a name， if it's just a throwaway。

 then you can leave it as an underscore。 So see in this case here。

 I guess our top one with bar is a good example。 since bar doesn't return just returns like nothing。

 we could just leave like a blank underscore there。 and that'll be fine。😊，All right。

So that's just some some extra syntactic sugar there。 Okay。

 so we're saying that fo is going to return 1 or milliseconds of the future。 And now if you notice。

 there is nothing else underneath this operation， right。

 Those two are the only two operations kind of in our global， you know。

 our ourermost indent that we're running first。😊，So then we now look at what we are remaining。

 what's remaining。 And so what's remaining is， well，100 milliseconds from now， F is going to return。

 So we can say now that okay， it's been 100 milliseconds。 So let's say that we're here now and。

Fo is going to return。 Well， what is Fo going to return。

 Fo is going to return this function right here。Right， this is the return statement for fo。

 So food is going to return in asynchronous function。

 and the asynchronous function has an operation that takes 300 milliseconds in it。

 So this result here。😊，This result is that asynchronous function that we've returned。 because， again。

 foo returns a function。 And so what is the result of my fo call， It's going to be a function。😊，哎。😊。

Does that any questions about that？The room got very uncharacteristically quiet when I said that。

 That's why I want to make sure there's any questions here。😊，Okay， so again。The only thing here。

 this， any result in these then operation， right， our parameters for these functions is the result of whatever an async operation is supposed to be。

 So food， the， what it was supposed to return was another function。 So for result is that function。

 yeah。😊，是。😡，Yes， like the， the， the top one or the。This right here， sure， yeah， no problem so。

That's a good。 Let me undo these。 So what happens here， We have foo。

 And I think the unfortunate thing here is maybe because also these lines are not。

 there's no line break， which might be the problem， so。If I highlight。

 so I'm going to highlight this。This entire function， right here。So， this function。

This is the function that's supposed to run when F is done running。

So we're saying that we're going to run F。 Then once we get a result。

 which is stored in our result variable， we're going to compute。 We're going to run these four lines。

 Okay， Does that。 Okay， Yes， no problem。 And then what happens in here。

 which we're about to get to is that we call， because result is a function。😊。

We call that function and we say， when this is done， then we run that console log。So again。

100 milliseconds had finished， so we start running this internal blue block。

The first thing we do in this blue block。Is we call I need to use a darker color， we call res。

That's the first thing we do， right， Res is a function right here。And we said that res takes， right。

 Res is this function that we've highlighted。 Let me make this a bit bigger。Res is this function。

So this function that we're calling is going to take 300 milliseconds。To give a result， right。

 This is an asynchronous function。So from this point on。

 because we're already 100 milliseconds in the future， 300 milliseconds from here。

We expect for Res to finish running。O。😊，Now from here。

 remember that we are currently at this line where we call Res。And we are then running。

 where we run that asynchronous function， except there's one more line that we can run immediately after。

 right because this line， this console dot log， this is not part of our async function。

 Because remember， our program does not block。 So even though we are calling res。

 which is an async function， We don't wait here for it to finish because it's going to take 30 milliseconds。

 So then we immediately run this line。😊，First。Right so this is probably where some of the confusion may have been。

 It would have maybe been easier to think about it if this console log was above this block。

 just because， you know， logically， it seems at its first。 But because this is an async function。

Right， we are going to start the acing process， and then we're going to immediately go to the next line。

 as we did at our global scope。So our output here。😡，Our first thing that we output is F returned。

Which also make might make some intuitive sense， because we said that Fo was the first operation that was going to give back a result。

 So it makes sense that Fo return is the first thing that outputs。Any questions with that step？O。

So Fu returned， we were here at this point in time。Right。

 to then 100 milliseconds after what is the next operation that's going to finish and return。Well。

 it's going to be our bar operation。 It was bar takes 200 milliseconds。

 So that's the next thing to happen。Which means that now that 200 milliseconds is passed。

 we're going to run this function。O。😊，And our output here is bar returned。

Does that any questions here？All right。So now that is done。And now。

 the final one that we're waiting for is this result function to complete， which will be。

 let's say 200 milliseconds after that， right， because this is this started here。' 300 millisecond。

 So thiss the last thing to finish。😊，And so the last function then we run is going to be right again。

 once this res function finishes， we run this internal function here， we run this。😡，Function。

Because this is the function we said that we want this to run when we get a result from our res function。

And so because that is 300 milliseconds in the future。 It's the last thing to run。

 we will then console log boo as our last line。哎。Are there any questions here， yeah？Yes。

 so the res function here is so work we call Res Res here is being passed in。

 So if you look up here with this F function， right。

 this is a high order function because we call F and then what we end up returning is another function So we're returning that asnct function。

 this is what we call res this function here。Yes， so Res is we， we give the name Res right。

 let me highlight that in。 I'll circle this in green。

 So if we go back to our other examples here where I guess maybe I'll write this maybe out like some。

 some function dot then。😊，And then we usually have some parameter。Like this。

 this is our standard then call。Exactly， yeah。 So what happens is once the function is done running。

 the result of that asynchronous function will be placed in to that parameter。Yeah， yep， so this。

 this function here， if it returns something， the return is going to be placed in this parameter here。

 and we just give it the name Res in this case。Good question。Any other questions about this example？

Again， this is this is a this is the most difficult。

 probably example we've done in the class so far because it combines everything that we have done。

 right， So this is like our final this is is like the final bus of the examples that that we've done。

 It's incorporating everything together。 It'srating syntax is incorporating asynchrony and asincorporating higher order functions right So I will also note that as part of the midterm review。

 There are， I think I already have five， I'm going to make even more。

 So probably be 10 or 10 or so 15 questions that are very similar in。

 it's going to be as questions going from easiest to hardest， they'll be example solutions as well。

 So you can work through those at your own pace throughout the week is more practice。 know。

 because I know this this is again， one of the harder ones。

 So it's kind of at the higher end in terms of difficulty。

 So we'll have many examples that you can work through that will make this a little bit more familiar。

😊，Any other questions？All right。So。We went on this digression of about talking about asynchronous functions because of our example affect fetching some data。

Right so we said we want to fetch some data from the server。 that's going to take some time。

 And so the good news is， is that the way that the fetch function is implemented in Typescript。

 fetch itself is an asynchronous function。 Okay， what that means is that instead of returning some data directly。

 it's going to return a promise。 right so we can say fetch。

 And then we can write dot then you can see fetch is an asynchronous function。😊，Do I have a。

II have it written out here where we say con result equals a weight fetch。

 So if this is anacnc function， you could do it that way， or we can treat this as a promise。

 And I want to show this example now。 So I gave this originally， But due to time。

 I'm going to actually just work through this with live that way。 I think it might make a little bit。

 It'll be nice to see this actually working right in our code。😊，And so what I'd like to do here。

Is I have this example website。And the entire point of this website is I want to press this fetch button。

 and then I want the C organizations to appear on my screen。 right。

 That's kind of what we started off with。I have my two things here defined。 I have a button。

 This is a reference to my fetch button。 and I have an event handler that says。

 when I click this button， I want some operation to happen。 right。

 So this is kind of now also bringing in our event handlers example。And then finally。

 what you don't see here is there's like an empty container where I can put my organizations into once I get them。

Right。So what we want to do here is we want to， and I have some to do items that I'm actually。

You know， I'll actually keep this。 I'm gonna move it to the bottom that way you can kind of see a little bit more on my screen here。

 And this example， I think as I， as I finish it， I'll be able to post the solutions as well if you have it。

😊，So the first thing we want to do is when we press this button， we want to fetch our data。 right。

 So we said that our data for organizations is available all the way back。

 If I go up to my slide at this URL， right， So if I go to this URL。I go to it。 There's my data。

So what I'll run is I will run my fetch function， which is an async function。😡。

And you can notice here that when I highlight over fetchtch， you can see that it returns a promise。

 So you can now see the connection returns a promise object。What I pass in here is my URL。Like so。

And so now I have a， I have my fetch call。 What do I have to add。

 Remember to a promise object in order to get， in order to handle the result， What's our fun。

 What's the name of that method。Exactly， then。So I'm going to say that once this is done。

 then I want to perform some operation or I want to perform some function。😡。

I can define that function here。Like so。And my result will be passed in as some parameter。

 So I'll say result。All right， like so。And now what's going to happen is。

We need to do something with our result。So unfortunately， the way that for some reason。

 this API is defined， if I were to write result dot JSON。

 this should give me my this should give me the objects of my data in JSON format。

 the only problem is this for some reason is also a promise this is also an async function。

 I don't exactly remember the reason why， but because it's an async function。

 we need to do the same thing again right so we have to say once we get the JSON of our result。😡。



![](img/40fd4c38732f27435a7accd2c16c76c1_9.png)

jason。

![](img/40fd4c38732f27435a7accd2c16c76c1_11.png)

We want to do something with it。Okay， what I'm going to do here， though。

 is I'm just going to print my result as a sanity check that this worked。 so I can say in here，'s。

Console。 log， Json。And if I open this in a new tab so that I actually have some output here。

I go to my inspect tab， I go to console。I clear my console， and then I press fetch。Right。

 you should see that I get now my data。Directly as an object in my code， right， have object。

 It says data。 There's all my information， app team， etca。

And one thing we can do to make this a little bit easier。 So if you highlight right now。

 you'll see that JSsonN is up type any because our program doesn't necessarily know what is like what what is our data representing。

 It just knows it's JSON， but it doesn't really know it could be any right。

 JSson So I've created an example type here， which is going to specify and say that our data is actually in that shape where we have a name。

 We have a shorthand。 we have a description。So what I'll do here。As I can instead just say。

 constant organizations。Equals。JSO， and I remember my object here， if I press this button。Beettch。

 let me refresh here。Sorry， I removed my print statement which' is why it's gone now。

 Let's add that back just for our log， Json。有没有。Right， so our data here。

 the first field of our data is or is it just says data。 right， So we have one object that has。

And entry data。 And then inside of data， we have other things。

 So what we have to do is we have to select data。 So if I show like Json dot data。

 and I console that out。You'll see that now I just get my list of organizations。

 right So I had to write Json dot data because that was a nested object， okay。So from here。

 then I can just say in order because， again， this is any， if I write Json do data here， right。

 we have， it doesn't know what shape it is。 So now we can cast this to the type that we want。

 which is going to be a list of organizations。Right， snap I highlight over organizations。

 You can see this is a list of organization data。And if I console log this。

 so if I move this down here。😡，Organizations。Fettch， you can see we still have our data。

 and this is now we know it's typed as a list of organizations。😡，And so finally。

 we're going to use what we talked about in our event handlers and sorry， our dom lecture。

 which is just saying， well， let's loop over our organizations。😊。

RightSo this is our for loop syntax for organization of organizations。

 And let's just create a paragraph that has the organization name in it。 That's all we want to do。

So we can write。 And this is a little bit of review here。

 Im I'm going through this slightly faster because of our time limit。

 So we're just going to create a paragraph element。

We're going to set what's in between our paragraph tag。

 our opening and closing tag as our organization name。

And now we're going to add this paragraph into our container， which we've defined up here。😡，Like so。

 And now if I go here， I refresh my page and I press fetch。

 you will now see right that on our screen， we have a list of all of the organizations of the CS SX or of the computer science community。

 right you can see just like that。 we're now combining fetching。 We're combining event handlers。

 We're combining the Dom。 Everything is coming together to add this functionality。😊，Now。

 the last thing I want to showcase here is that our code is， this is completely functional。 However。

 there is also a nice feature within， within promises where we can chain together then statements。

 So if like， we have one asynchronous process， that's returns another asynchronous process。

 instead of having it nested like this， where we say。😊，fetchtch dot then。

 And then we say Json a result dot Json dot then， we can actually do something very similar， but。

Structured like this。 So fetch。Our result。Then we are going to take our results。

And we're just going to return here again， this is shorthand for result dot Json。

So we're taking our result and we're running the next asynchronous step。And then， once we have that。

We are going to do what we did before， which is。Iterate over our organizations。

RightSo the only thing that's really changed here is the fact that I've chain together then statements so that if we have multiple kind of asynchronous processes line by line。

 it will show up like so， and I'll prove that it works， going back。

 press fetchch and everything shows up。All right， so that is all there two there are like a few more slides here near the end we're going to just pick that up on Tuesday。

 so we'll see you all if you have any questions about any of this， please come to office hours。

 you can also check the email that will come out on canvas for the review for the exam。😡。



![](img/40fd4c38732f27435a7accd2c16c76c1_13.png)