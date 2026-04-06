# 【全集】北卡罗来纳大学-CS必备开发工具链-中英字幕-1080P-p13-Lecture-13---构建系统与GitHub-Actions--BV1JBX5BMEWX_p13-

All right， everyone is now 230 so we can get started。 Welcome back to another lecture of Comm 290。

 This is Le 13。 very excited to have you all here today and hope your week has been going well。😊。

So there are a few announcements that won't get started with first off， the assignment eight。

 GPT prompt Engine for developers as I do this Friday， few people have already known it。

 it's looking very good， so when you complete this assignment do note that you'll actually earn earn a certificate from the deep learning AI on Academy and that'll be also a pretty cool thing that you might be able to show off。

And it's something this particular I also completed this sum a few weeks ago。

 and I think that it does serve as a very good introduction for learning how to rank good prompts and also a good introduction on how to use the chatTT API if you ever wanted to make your own& AI apps so this would be a good thing to look at。

And now also again we are nearing the end of the semester。

 so there are two more lectures for Com 290 including this one which is really exciting next week just as a reminder is Thanksgiving break。

 I believe on Wednesday so there'll be no class there will be a lecture though on the Wednesday the final Wednesday so that is the last day of class it should not take the whole time it's going to be rather brief but we will be meeting here as as scheduled。

And then also again， just be on the lookout， I don't think they've gone out yet because I haven't gotten any email about this myself。

 but be on the lookout before the UNC course evaluations。

 this will come from the university officially and please fill this out if you have the chance itll help us immensely。

 including if we are to teach 290 again。So we look out for that if it comes out this week or next week。

 it might come out near the end of next week， but good thing to look out for。And then again。

 so the getting Start tutorial progress check has passed。

 I think I already went through and for all the people who completed it。

 they got the one point on Grcope I think I deleted this on Canvas though because it will not be part of the overall grade by this point since we are nearing we're only around you know where are we now。

 I think we have like seven，7 academic days left maybe seven or eight before the of end of the semester so this will be a good time to at least have made it past halfway on the Getting Start tutorial that way you don't have to spend a lot of time on the last week and Thanksgiving grade working on it of course as a reminder the getting started and project plan both parts of the final project will be due on the last day of class at 1159 and they are open on Grscope。

And then also unfortunately details， we have not added a doc here but I plan on sending that out for the presentations that'll happen unfortunately again。

 very sorry about this 8 am on the Friday， that is the final exam time that the university has assigned to us。

 so we will I'll be meeting there。And once the doc has been written， it will be sent out on canvas。

 but the submissions for everything that is up until this point is open and so you can finish it early if you want and then be done for the rest of the semester。

All right。Any questions there？All right， and then again， just the same two announcements last time。

 unfortunately， I think there's another one that KMP sent out。

 but I forgot to add it something about some hot chocolate events so I would be able to look out for that but again just in case you either missed it or you are still thinking about your summer plans the study abroad applications have opened for the summer and there's two great classes offered by professor McMahon。

 shes amazing。 this will be a very good opportunity so there's Com 38 which is I forget the exact title of the course all of this I think technology。

 ethics and culture if I remember correctly that particular course is a great one because it fulfills a good Gened and also it is required for the data science minor well it's one of the requirements so that's will be a good course so Cc will be offering that and she'll be offering the main course that she usually teaches comp 311 and looking out since many of you might be two1 students。

😊，Right now you will likely be taking her comp 211 next semester if you're in 210 right now。

 so this would be a very natural continuation to take 311 with her in the summer in Copenhagen in Denmark so that would be a lot of。

A lot of fun， you can go to this link right here to learn more about the program。And then also again。

 coraral hacks registration is open so if you're interested in attending this event in February。

 registration is available， so it would be a great opportunity if you either attended HaNC or you have you're looking to attend your first event。

 this one might be good。And they always do a very good job running this。

 there are a lot of opportunities， mainly this particular hackathons is of course geared for women。

 non-binary students， et cetera， but it is a great。

 if you do category it's a great opportunity to meet people and learn more and also there should be other。

 if you are not in that category I think there's also volunteering opportunities too。

 so if you'd like to volunteer I'm sure they would find that or be grateful for that。And with that。

 it is now time I'll hand it off to NoOah to talk a little bit about build system Alrighty thanks to Jay Okay。

 so today we're going to be going over build systems and GitHub actions just before we get started。

 does anyone have sort of a loose definition who here feels like they could define what a build system is just by show of hands？

Okay， that's good that's。 hoping no one was too familiar with this， but okay。

 so we'll just hop into it So build system， sort of a loose definition of it is just any set of tools or programs that we use to take code and automatically transform it in some way and I know that sounds really high level kind of nebulous we'll give some more concrete examples here。

😊，But this can range from something like compiling code like can see your Java so you if you're going through 210 right now。

 I mean oftentimes in In you can even just hit the play button you don't really have to think about it。

 but what's actually happening under the hood there is there's a build step where your Java is being compiled to special code to run on your computer because your computer can't run straight Java and this can even be something like so that's very low level。

 it can range from that to even something very high level like creating a full docker container to host the website or other service and if you'll recall docker containers for something we covered early on just an easy way to sort of bundle of apps and send them out。

And so the purpose of build systems， why do we have those so right we don't need a system necessarily to automatically do this every time right we could manually tell our computer like this is how you need to compile these files this is exactly how you need to build this Docker container and you can do that by hand right you can manually every time run the command like Docker build dot you can manually run the command you know Java C for Java compile but it gets very tedious and repetitive and it's very hard especially once you start scaling up to projects with many files to know exactly which files you need to compile。

 which ones need to be included， which one should be excluded， where they need to go。

 it gets really annoying really repetitive。So as lazy programmers。

 we'd like to automate as much of that work as possible and so we come up with this idea of build systems so instead of us having to have to manually run these commands every time to know include this file this file build this Docker container do whatever。

 we do it all one time we make a build system and the build system automatically takes care of this for us so we have something as simple as you clicking a button and Java or an InJ or clicking a button in VS code and that takes care of all the underlying stuff。

And so what you'll notice is there is no sort of one single build system for everything。

 right there's a special tool for every use case， so there's different build systems for different use cases。

And these are ones that you might be familiar with， you might not have seen yet。

 but these are really common ones that you'll probably encounter in your classes here。

 which is why I wanted to especially include make in 211。

 you might see this in 530 you'll certainly see this。

 but this is basically a way of automatically building projects often in C C++。

If you've seen Gadle or man Maven is， I believe used still in 301 so that is how like have you guys。

 is anyone here in 301 I guess oh we overlap with that this and's okay but this is just another build tool that's used in that class Xcode if you're doing iOS or any sort of Apple development not only is it the IDE itself where your integrated development environment where you're typing your code and testing but there are special CLI tools。

 command line interface interface face tools that are specifically only for building your iOS and MacOS apps。

 and that's their sole purposes to take your code， transform it into an app that you can install。

And increasingly we're even seeing sort of custom scripts take hold where know maybe one of these solutions doesn't exactly fit your use case。

 custom scripts are a big thing sort of in the world of web applications。

 you'll see them a lot there。And that sort of is just something where it's like。

 you know my use case doesn't quite fit these or maybe it's you know small enough scale that it doesn't make sense to go for one of these sort of bigger options that just takes a lot to configure。

 so I've created my own script to basically take my code， build it， somehow transform it。

 and then create an output。And if you think about this， these are actually really。

 really important in terms of getting programs to anybody else who's going to use them。

 that's not usually like a computer scientist because if you think about it。

 when you download Chrome， if you download an app，What are you doing， You're just hitting a button。

 it installs and it works。 But if if we didn't have build systems。

 if you didn't have a way to nicely automate the sort of making of this one thing that you could just install。

 you're gonna to have to go to or the Chrome like source code or the app source code and you're gonna to have to build it from scratch and it's a whole process。

 you can't do that if you're not like very technically inclined。

 So these are sort of the keystep that bridge know just your code that you've written that you're able to run on your computer into a nice like executable is usually what it's called like a nice file that can then be exe or run on another computer。

 So it's how you take your programs and turn them into something that you can then send to other people and have them run。

And I actually want to take a quick second here to just sort of a quick little demonstration of these custom scripts here is even in a project that I started working on just the other day。

 this is a web app， there's a lot of configuration files here。

 but the one we want to look at here is package。 JON。

 which for this specifically contains our build script。



![](img/e257caba128277fb0ae6d1e024c15d58_1.png)

And if we look at that， I'll actually blow that up a little bit。Okay， well。

 it doesn't want to blow up， I guess。Okay little bit okay this is the build script right here and it's just called Next build and next you notice was not one of those things that I'd covered here it's not you know next is not make it's not grade it's not Xcode Next is actually you might find if you explore this yourself。

 it's a specific package just for making like web apps that's it And instead of them opting for any of these build systems they said you know we're just going to use our own custom scripts to build because it's just makes more sense that way so this is actually a really custom probably common one that you'll you'll encounter if you go down web dev but that's all just to say there's a ton of different ways to build build things and create your own build systems。



![](img/e257caba128277fb0ae6d1e024c15d58_3.png)

![](img/e257caba128277fb0ae6d1e024c15d58_4.png)

![](img/e257caba128277fb0ae6d1e024c15d58_5.png)

So。If we try and see how build systems integrate into sort of a bigger picture here。

Built systems as their name implies， only build something from our code right they only take something and then transform it into some sort of executable。

 but sometimes or oftentimes we also want to test our code and deploy it So testing。

 if you'll recall like the pi test that we went over a few lectures ago or unit test is just a way to make sure our code behaves predictably。

And then to deploy a code means you know， okay I just made like you know an executed I just made some sort of calculator app or some sort of web app。

 but now I want to deploy it and put it somewhere where people can access it and deploy just means send it somewhere so that it's accessible from a new location so what that can mean for web apps is deploying it to a certain URL or website like a link。

If it's like a game or something or some sort of program you have to run on a computer。

 it can mean just uploading it to like some URL so people can download it so when Chrome。

 for example， when Google makes a new build of Chrome。

 they deploy it and now it's reachable when you go to like Google。com/chrome。

 you can download it there。And that's all that means。

So you could sort of think of as a bit of a three stageage pipeline where typically you'll get some sort of thing where you want to test your code first。

 if that's all good， you then want to build your code， and then once that completes。

 you want to then deploy it And occasionally you'll have actually some testing that happens between build and deploy just to make sure nothing went wrong and your build step because if you keep in mind。

 build is transforming your code in some way。 So maybe there's some sort of bug some sort of error that happens and that actually causes your built code to not behave as expected。

 So really verbo build or really verbo systems will test， build test again and then deploy。

And if we sort of try and relate this back to class concepts， like I said。

 we could test our code with something like P test。

 we can build our code into an executable for others thrown on their machines and this is the exact set that build systems take care of。

And then we could deploy that executable by like uploading it to a server， something like that。

 putting on a website so people can view it， and these are sort of three distinct steps that you'll see。

And I also want to take the second to mention how， yeah， this can seem very just software oriented。

 so like you know this is。A bit of a day in the life of a software engineer right this is a very common thing in that practice。

 but even outside of that， you're going to see build systems are really integral in cybersecurity。

 for example， does anyone remember the crowd strike outage from a few months ago where like all the computers just went blue was a huge pain all over the world。

That was actually caused because crowdstrike in their system of building code and automatically deploying it。

 they had a bug where they did not check something after they built it and it sent out faulty data to all those computers。

 and then those computers tried to read that and were crashing because they could not read that data。

 So even though， you know， totally。Not even a bit software engineering adjacent。

 but more security focused， you still need these sort of pipelines to be very clear on what we're doing。

 just making sure code runs predictably no matter what setting that is and I'm sure for other things like Game dev as well I'm not as familiar with that field。

 but they are still like you need a step to go from your unity project into a single sort of thing that you can upload a steam to sell your game or just to send a friend so they could play it So' this really touches sort of any area of computer science that you'll see you always need some sort of build system。

Does that make sense， does anyone have quick questions on build systems specifically。

 how they fit into this flow？How's everyone feel with that could get thumbs up， thumbs middle。

 thumbs down。オッケ cool。So that's build systems， but this lecture is calledBuild Systems and Gitthub A So we have an idea what build systems now are now。

Let's see what GiHub actions are。So GitHub actions are a specific feature of GitHub， right， not Git。

 these are totally separate things。 These are a special feature of GitHub， the website。

And what these let us do is they let us run specific tasks on our code which again has very high level we'll give concrete examples of that Oftentimes these are triggered by pushing code to a branch so you can think you know every time you get push origin main every time you push your code to any branch on Github you can have it trigger in action so you can think of that as sort of。

Code will need to be run。 You push that code gets run。Commonly。

 this is used by build systems to automatically build any code that you write。So what I mean is。

 you know， if you have a build system like make or a custom build system or something。

Oftentimes you sort of want that to run when your code gets updated right and it'd be very ideal if you could have that done automatically so you've written some code。

 it's time to upload it， you push it to GitHub now the ideal scenario is a build system automatically takes that code and will build some sort of executable that can then be deployed or executed or test it。

So GitHub actions are commonly used very strongly intertwined with build systems。

And another key thing here is that this actually all happens on GitHub servers， not on our machines。

 which is really nice because sometimes you know if we have really big projects that we have to build or something。

 it could take a while on just a single laptop， but these happen on powerful。

 much more powerful servers that GitHub has， so we don't have to worry about that。

In the terminology here that we're going to see we're going to encounter this again。

 but basically GiHub actions are comprised at their core of actions or scripts and this is just a specific task that is run on our code and so an action is sort of a premade script。

 a script could just be a script could also just be like a Python file that we have in our project that we want to run to sort of transform other files in our project。

A job is just a list of actions to be taken and then a workflow is just a list of jobs to run。

 so it sort of goes actions or scripts， jobs and workflows。So I know that a lot。

 but putting all together， essentially GitHub actions， if you just have to think about it one way。

 is a way for us to automatically perform actions on our code when it's pushed to GitHub and oftentimes that action involves some level of building our code。

Does that make sense to everyone， does any questions on specifics of GitHub actions here？And yeah。

 here， once again， we're just rehashing the terminology。

 And if you want a visual representation of what happens。

 this is sort of all of it built together here。 So when we have some sort of event like you get pushed to your repository。

 then that triggers this workflow。 It starts right here。 goes to your first job。

 runs the first action or script all the way down， that job complete， it goes to the next job。

 So it's actually it's very linear， you don't really have to worry about too much like out of order stuff。

 just as you have it in your file。 It will execute。And so to bring that all together。

 the plan for today is we will be using a custom Python script to build our code。

 So I know I just touched on certain build systems that are really big， but like I said。

 sometimes we have use cases that are so small， it actually makes more sense to just use a custom script。

 So that's what we're gonna do in this case， our code is gonna be a really basic website So some HTML really。

 really simple stuff even if you don't know that don't worry it should be it's like I think 20 lines。

 so you'll be able to see it and we'll step through that as well and then past that build step。

 we are going to use Github pages to deploy our code and what this means is that our website is just going to be deployed to a special Github URL。

 So after we run this step， it's going to spit out a special link and then if we click on that we could see the code that just got built or in this case our website。

And in general， deployment can be much more complicated today we're just going to keep it really simple to deploy to a page because I want to focus more on the build system and GitHub actions as a whole。

 but just keep in mind the whole of GitHub actions is really just it can do whatever you tell it to do so anything you need done for deployment you can tell it to do anything you need to build your code you can tell it to do because it's basically just another computer somewhere that's running a script that you tell it to run but today we're just going to keep it sort of sort of low level here。

And how we're going to set this up for our class， we're going to use a single GitHub workflow which is going to contain two jobs in four actions slash scripts across all those jobs so if we look at this。

 we're going to have one workflow， one job or sorry two jobs and then within those jobs across all of them we're going to have four total actions in scripts and we'll see those we'll actually write those out that's the game plan for today。

So does anyone before we get into that because the next thing is the demo itself。

 does anyone have any questions on what's going to happen， how these sort of fit together。

 how GitHub actions work with build systems？Okay， cool。Then we'll hop into this。

 if you guys all hop on and try and get this link， I'll actually send it out right now on a Canvas announcement。

嗯。But instead of cloning it actually make sure you read these instructions here。

 first click the fourth button in the upper right on the repository so you get your own copy and then click the green code button。

 but instead of local switch to the tab that says code spaces。

 then hit the big green createate codespace on main button。And。We'll take a second to do this。

 let us know if anything's going wrong， and Jane and I'll go around to double check that。



![](img/e257caba128277fb0ae6d1e024c15d58_7.png)

And if anyone's not sure on steps， we're about to do it here so you can just look up here first。

 you're going to want to come up to this right area， click this fork button。

That just hate createre fork。Give it a second here。Yeah， so now once you're on this page。

 you should be on your fork， hit the big green code button， click code spaces。

And then click create codespace on main and let GitHub do its thing it will take a second to set up。

 but this should be where you're at。And you'll notice actually you basically get a copy of USS code in your browser this is really cool we'll talk about this in detail in a second here。

 but for the time being， yeah， just let it go through its thing。

 you'll see some files here once it's done。All right。Is anyone still going here。

 Is is everyone in Can you see the files。Okay， I'm not seeing any hands。

 so I'll assume that means everyone's at a working place on code spaces， okay。Cool， so yeah。

 quick overview of what codespaces is what you just did is actually you loaded up and there's a dev container prem for this project。

 you can actually see in the dev container here， but instead of having to have to run that locally with Docker GitHub provides this really useful service called code spaces。

 which is basically a fully featured browser browser based development environment So you'll see this this basically looks just like VS code because it is mostly just the code from VS code。

But now it's running entirely in our browser on this URL here on GitHub servers。

 really convenient if you ever don't want to download a repository and set it up locally。

 that Codespace feature is available and everything on GitHub and for our purposes it's just so everyone is not constrained by the speed of the Wifi here。

But yeah， so something we'll start off by just looking at if we come down here to ports。

 if everyone has this little thing down here it says ports。嗯。And actually， I'll zoom in here。Yeah。

 this should be better。Cool， so you might be in the terminal， you might be in output or something。

 but if you just come over here to ports， it has a little blue one next to it。

And you'll see this here， if you mouse over this address and click the little G button。

 that'll open it in browser。

![](img/e257caba128277fb0ae6d1e024c15d58_9.png)

And you'll get this temporary screen here。Just give it a second。And here we go。

 So what this is doing right now is by default， this。



![](img/e257caba128277fb0ae6d1e024c15d58_11.png)

This codespace is providing our index。 HTML file， which is just our main web page here。

 it's providing it at this URL so you can see sort of what's happening。



![](img/e257caba128277fb0ae6d1e024c15d58_13.png)

And what we'll notice is this is a really basic website， found to look nice。

 but it just says hellello world， this is a really cool site， and if you go to the bottom left here。

 you'll notice a little footer that says this page was last built at then current time here。

So right now that's not popular with the time and if we go in。

 if we go back to our code space everyone's here， open the indexdex HTML file。

 if we go into that we could see you can ignore most of this top stuff that's just formatting for the page but here we have the text says hellello world we have the text says this is a really cool site and then we have the text says this page was last built at current time here so as everyone good at this spot。



![](img/e257caba128277fb0ae6d1e024c15d58_15.png)

啊。And so what we'll notice is right now this current time here。

 it doesn't get populated right there's no sort of way of just automatically setting this right now because this is HTML there's we can't do that so to change that we actually have a separate file here called build dot PY so if you go ahead and open that up。

It's a little Python program here。 there's some sort of weird little things going on here。

 but at a high level what this is doing is it's just reading in the file。

 So this this is the only function that gets run in here and it reads the file so it opens index HTML and read mode and reads it all into this variable called file data so file data is now going to contain the entirety of basically the text。

 all of this text is now being stored in this variable called file data。

And then we're setting another variable current time to basically the current date time。

 and this is just getting it for the East Coast。And then what we're going to do this is sort of the key build step here。

 So this is like I said， a custom build script right this could be whatever we want it to do however we want to transform the code in this case。

 all it's going to do is it's going to take file data。

 which is remember just the contents of index HTML。

And it's going to replace every instance of the string current time here。With the string。

 that is the current time variable。 So what we just calculated the current time。

 it's going to replace current time here with that everywhere in indexed by HTMLMl。

 which means that at the bottom here。This current time here should be replaced with whatever the current time is when we run the build dot P Y script。

And then all we do from there is we don't want to overwrite the original index HTML。

 so instead we make a directory that's called out， so it's going to make a folder you'll see one appear here called out and then it's just going to write indext HTML to that path out slash index HTML。

And so if we want to go ahead and run this， we can open up the terminal to see what's going to happen here and you might have something like this don't worry。

 don't close that just go ahead here to the top right and you can see the new terminal button。

 go ahead and hit that and we'll get a nice usable terminal right here。Is everyone in the terminal。

Everyone， good。Co。So from here we could just go ahead and run Python。

 we want to run our build dot PY script， so if you remember the way we do that is we call Python。

 followed by the name of the script we want to run so Python build dot PY。

Go ahead and just run that it shouldn't complete really quickly， it's not a very long program at all。

Is everyone able to run that so far？Okay。Cool。So from there。

Now we'll notice there's a new directory called Al right here right and if we go into Al。

 we see there's an index HTML file if we open this up。And now we scroll down。We see， look。

 the contents of that variable has changed to basically this long date string。

 but it's the current time right now， it's in military time， but 301。And so that's what we wanted。

 and actually if we want to view this too， we can once again go back to our tab that had hellello world。

 our original index HTML， if you lost this， keep in mind you can get to it again by going to ports。



![](img/e257caba128277fb0ae6d1e024c15d58_17.png)

![](img/e257caba128277fb0ae6d1e024c15d58_18.png)

![](img/e257caba128277fb0ae6d1e024c15d58_19.png)

Mouseing over the link， clicking the web button， the loadus back up here。 and we'll notice right。

 This still says this page was built that current time here。

 That's because the file that we're still accessing is sorry is this original index HTML on our top level。

 We want to access out slash index HTML so we can actually just change the URL to that if we click on that And at the end of our URL。

 we just add out slash index HTMLl to past our file we can enter Now we're gonna to load the new version and we could see it has a datetime at the bottom here。



![](img/e257caba128277fb0ae6d1e024c15d58_21.png)

![](img/e257caba128277fb0ae6d1e024c15d58_22.png)

![](img/e257caba128277fb0ae6d1e024c15d58_23.png)

So to get there， keep in mind， we'll do this one more time， you come here， you go to ports。

 click the web icon。

![](img/e257caba128277fb0ae6d1e024c15d58_25.png)

Click the URL and at the end of it， just append out slash。Is not showing me that。

Out slash indexdex do HTMLtm well， I didn't show it。 but that's how we get there。

 And so you should be able to see this build version of the file。 And so that's really nice。

 But the idea right with all this is to automate this build process right now。

 we're going to have to manually run if we have everything thing just as is。

 get to manually run Python build Py and then upload this file to wherever we want。

So it'd be really nice if we could just have it so that every time we make a change on GitHub。

 it automatically reruns， it automatically rebuilds。

 so we have the latest build time and then uploads this web page to GitHub pages。

So that's what we're going to go ahead and do here。Give me one second so I can open up。

It on my other screen here。Okay， cool。So remember the way we're going to do this is with GitHub actions and GitHub actions actually are very easy to get started with the way we do it。

 if we all come back to our main workspace here our codespace。

 you go ahead and close out all the files that are there， we won't need those right now。



![](img/e257caba128277fb0ae6d1e024c15d58_27.png)

What we could do is。Create basically a new folder， the way GiHub knows what actions you want to run is by specifying them in a special folder here called dot Github so you can see。

You should be able to just right click and new folder if you want。

 but create one called dot Gitthub in the highest level。And then inside of this folder， go ahead。

 right click it again， new folder。And create one called workflows。

And it should appear like that sort of stacked on top of each other。

 but we have now this folder called Dockthub and inside that we have a folder called workflows。

And this is the path that GitHub every time you push code is going to basically search for to find what actions it should run。

And the way we do that is with one more file now inside of workflows， we create a new file。

 and for the sake of this， we'll call it actions or action。 YML。And you can install that if you want。

 you actually aren't really going to need it。 So I mean， I'll go ahead and install it here， but。

We're not going to really use it that much。And actually， if you do install it。

 you can just get back to the files by clicking the file button up here， get back to where we were。

Okay， and this， okay， you actually don't install it， don't sign into GitHub， that's not necessary。

Okay， so now we're here on A。tyMl。Has anyone here seen a YML file before yeah。5。Oh， it's a file。

 sorry to specify， yes， inside of workflows， make sure when you click a new file， not new folder。

 actually that YMl should view a file。And what YML stands for to actually sometimes you'll see why AML did the same thing stands for yet another markup language。

 which was just like a joke they're like okay， we have another file format now but the way it works is it's a markup language as meaning it's sort of just a simple way of describing some sort of little bits of data if you think of mark down right that's a way of easily describing how you should display text here。

 YML we're going to use it for specifying what actions should be run and so the syntax might seem a little weird but just follow along and you should be able to get a rough hang of it through this。

So the first thing we want to start with in our action is we want to specify what's going to trigger this。

 So for us， we're going to want to build every time we get a push。 and luckily。

 Github actions has a very convenient thing。 if we just do on。Colon and then push。

What that does is it tells GitHub， okay， run this action only when we get pushes。

Why is it underlying？Okay， well if it's underlining it， don't worry， we'll get to that。And remember。

 so if we go back here。

![](img/e257caba128277fb0ae6d1e024c15d58_29.png)

The way that our whole workflow is structured， right， is we have a workflow that's comprised of jobs。

 which are comprised of actions or scripts。

![](img/e257caba128277fb0ae6d1e024c15d58_31.png)

So。We're in our workflow now we need to specify our jobs。

 and the way we do that is with this handy key that's just called jobs。

So if you go ahead and do that， you'll get now we're in the job section。

 this is where we could specify exactly what we want GiHub to run。And now in here， if you hit enter。

 use use enter because actually Ymail is like white space sensitive， meaning that tab sort of matter。

 If I untab here and type something， it's not going to be right。

 So make sure you just enter from there， should automatically do it or tab out。

 but make sure you're at this point。And now what we could do is we can specify our jobs that we want to run So this first one we're going to call build right our first step here。

 if we're thinking about how we want to transform this file。

 first we're going to want to do this Python build Py script So we just specify it at this point。

 whatever you specify here is just a name So we could call this like my build if we wanted to for the sake of simplicity。

 we'll just call it build。And make sure tab out。 So now we're under jobs under build。

 And now we specify a few things。 So we'll begin with the steps and steps basically here saying。

 okay， so。

![](img/e257caba128277fb0ae6d1e024c15d58_33.png)

We have our job， we have the name of the job now what steps do we want to take and the step is basically an action or a script。



![](img/e257caba128277fb0ae6d1e024c15d58_35.png)

So under steps we can specify the way you have to do this is you do a dash space and then。

NamSo if you go ahead and do that and colon。We can call this step whatever we want。

So the first step here for us is going to be checking out the repo and what that means right。

 if you remember sort of basically cloning the repository。

 basically getting our code so that we can work with it so we can call this whatever we'd like。

Sa of this we call check out Repo。And sorry， quick word， if you're not following along， that's okay。

 this is like it's very foreign when you first see it。

 really just make sure you're typing the same thing so that we get to the same spot and you don't。

And you sort of are able to run it and see how it all works。

And so now we're going to do jobs field steps name， and we're going to want to do uses。

And for this one， we're going to do action slash check out。Beforeは。And。check添。Okay， well go。

Sorry you'll notice something here， it's kind of weird。

 I did dash space and then I did two spaces out for uses。

 like I said YML or YamL is white space sensitive so you actually do need to align these。

 it's really weird but just make sure that name and uses are aligned at the same sort of spacing out。

And now we can go ahead and do again。So at this point。

 the first step that's going to be taken is our repost is going to be checked out。

 so now we have a copy of our code to work with。So now our next one is going to be the actual build step。

 right we're going to want to run Python build。pyy。So this one， we could just call whatever we want。

 we're going to say build。Index I HTML file， this is just a name just doesn't really matter too much。

Space out。And we do， in this case， instead of uses， right。

 uses is when we have a GitHub action that we want to run， that's predefined。

 but when we have a script that we want to run， we use run instead。

So run and we just give it the script that we wanted to run。All right。

 and if you have these red squiggglelies， don't worry， that's still normal here。

And so at this point we will have on our Gitthub action， we will have a copy of our code。

 we'll have run build our build。pyy， so we're now going to have this out file with index HTMLt。

And the last stage here， remember， this is sort of a GitHub specific stage because we're going to be deploying this website to a GitHub URL。

 but this is just going to be basically an upload stage， so name you can call this upload。File。

 upload build files。Once again， space out， and this one is going to be uses because it's a premade action for us。

We'll do actions slash， and this one is a little long， but upload dash pages。Dash artifact。P3。

And you might be thinking like okay， so these are what are these actions exactly doing。

 Like how do I know what exists here， if we actually just sort of I'll command click you don't have to do this。

 but I think this works if you install the extension there。

 These are actually all specified on Github These actions are themselves Github repositories and we can actually view it on the marketplace。

 So this is where you can come to search for any action that you want。

 this is one made by Github called checkout and this one just checks out your repository right very simple。

 but this is sort how you can know what exists sort of find one that fits your purposes。

That's just how you find those。And so you can tell because it says uses and then some sort of path。

 that's a premade action whereas run is going to be a script that we run。Or specified local here。

And this is actually going to require one more argument here where we do with and this is basically a way to pass this action some data because this upload pagess artifact is going to say。

 okay， what files should I upload， it doesn't know yet so we could just pass it this。

 you do with colon and then enter and then path。高温。And we give it a path like out。

 so this is our out file right here， and this is telling us， okay。

 take this out file and upload that， that's what we want to upload。

And so I'll pause here for a second in case anyone's fallen behind or something but make sure your thing is formatted the same way where name and uses are sort of tapped out to the same length。

And here name uses with。Space style， two more spaces， more is Pa。Okay。

And you'll see this whole thing has a red underline， if we mouse over。

 it says missing property runs on。So if you keep in mind what GiHub actions actually are right it's just taking our code。

 it's taking whatever we specify and it's running it somewhere， taking these actions。

 it's running them， it's running our Python script。

 So we actually have to tell it where do we want to run this And so there's a lot of ways you could do this but a really simple one if we just come up here between builds and steps let just hit enter。

And we do run dash on。 We tell it， okay， this is where we want to run。 And for the sake of this。

 type this Gutu dash。So that probably that might not mean anything to you what this actually is is Uuntu is a just a certain distribution。

 a certain type of operating system that uses Linux， but it's just telling it。

 just take a machine that uses Uuntu the latest version and just use one of those machines that you have lying around to run this code So there's a lot of options we can tell it to run it on Mac OS if we had some specific Mac OS build scripts we could tell its run on Windows as well for the sake of this example we're just going to use Uuntu latest。

 you really don't need to know that that in depth that's just。

We need to give it somewhere to run our code。So is everyone sorry， yeah？Okay， great but。 Yeah。

 So this is basically specifying a server， a remote location to run our code。

 We're not giving it the exact address of the server because we don't care exactly where that server is。

 We're just saying some server that runs abutu。 Now run our stuff。 So yeah， let me be very clear。

 This is not happening on our computer。 This is specifically happening on some server that has the Uuntu operating system。

It could be a server if you wanted to that has the Windows operating system or server as Mac OS。Yeah。

 does that make sense the same one？Behind on this is good for me to move on。



![](img/e257caba128277fb0ae6d1e024c15d58_37.png)

够。So if we come back here， let's go back to our little plan here of what we're going to do。

So we're going to use a custom Python script to build our code that part is done。

 we've just completed the build step if this gets run now we get this nice little we run our Python script and it gets uploaded all the files that are in our out direct can get uploaded。



![](img/e257caba128277fb0ae6d1e024c15d58_39.png)

![](img/e257caba128277fb0ae6d1e024c15d58_40.png)

So now past that， what we're going to want to do is now actually deploy it to GitHub pages。



![](img/e257caba128277fb0ae6d1e024c15d58_42.png)

And so what you'll see here is we can now that's going to be a second job right。

 we said we're going to have two jobs and to do that we just come down here and enter a few times。

And actually backspace until your cursor is flush with build。

So if we do anything that's tabbed out more， it's going to actually consider to be under like build or another step。

 but we don't want it to be part of that， we want to have a new job。

 so make sure your cursor is all the way back here。And now we'll title this job。 Once again。

 we can call it whatever we want。 for the sake of this，'ll call it deploy。And hit enter。

 and the same deal is going to apply to you， we're going to have steps。And for this one， we could do。

And this one will just call deployy to Gitthub Page。And we'll also。Uses， right。

 So this is going to use another action just like above， we used upload Page artifact。

 upload check actions， checkout。This one is going to use。Actions。Deploy dash pages。At V4。

And what this is going to do is essentially take the file that we just uploaded and now make it accessible at a link there。

Yes， why did you not put the keyboard action？Sorry。喂。

So I thought before you had put like actions in the space and then that。Oh no yeah。

 make sure it should be uses colon space then this whole string here action slash whatever action we want very you're good。

Great。Does everyone have that？Cool。And so once again。

 right it's gonna get mad at us because we don't have this。

 we need to tell it once again runs on where do we want to run our code。

 what type of server do we want to use And in this case， we can do the exact same thing。

 So come up to deploy just hit enter there and we once again give it runs on well tell it we' go to latest。

Which just means find a server that's running Uuntu and run these actions there。And。

This next step here is going to be a a little conf a little bit much to tight so actually what we'll do is I'll type it out here and then I'll also sort of copy it to a Gitthub announcement so you guys can copy it in there and make sure you have this right thing but。

What this relies on right so right now it doesn't actually know what it should upload。

 it doesn't know sort of where to upload it， there's some extra data that we have to specify for it and actually we can see that if we go to deploy pages。

We view a marketplace once again。We see it's actually giving us sort of documentation here on exactly what we need to run。

 what we need to include in our YML file to run this effectively， there's a lot there so。Well。

 I'll go ahead and I'll just type that out here。 But we're gonna to need one more thing。

 So and come up to runs on， can enter in here。And we also need to specify environment。

And this is basically， if you remember environment variables from the original sort of command line activities。

 is sort of what we this is the exact same thing or we're specifying some environment variables for the action to use。

And for here， we're going to have one called name， that's GitHub dash pages。

And then we also want the URL that we want to deploy to， and this is the really convoluted part。

 it's dollar sign don't worry if you can't type this。

 I'll send this out an announcement in a second here。It's basically the step stop deployment。

Thet output that。So that's， I know very verbose， very annoying to type once again。

 if you can't type that， don't worry we'll come back to that。Yeah， questions。

Does this name mean a dash in front of this？Oh good question So you' so you're asking like with name here there's a dash and with this one there's not so that's just some Yaml specific stuff what the dash actually denotes I believe is that it's sort of an entry in an array whereas this is like you can sort of think of this as like a dictionary with multiple levels。

It's very annoying， but no， in this case， you don't need a dash in front of it。And pass that。

And enter again backspace。 so we're at the same level as environment。 we need to specify。

 So this is a key step。 This is something that you'll see in a lot of Github actions needs。

 So what needs says is okay， this step is going to trigger。

 but we actually need something to happen before this and what we actually provide here is the name of a previous job so in this case will provide the name Bill。

And what this means is this needs build to complete properly or else this is not going to really be effective。

 so if build doesn't complete properly， don't even bother bother running deploy。

 it's not going to work so sort of specifying we need build to run and then we can run this。

And then one final thing here， we'll do permissions。

And this is just basically our way of telling GitHub what permissions should we give this action。

 and in our case， we're going to want to give it permission to write a page。

And this special one called IV token。Which once again is sort of a Github specific thing and that's all to say right this is really there's some parts in here that are kind of weird that you know are not immediately clear that you need to include。

 but that is sort of the point of these pages if I go back to the documentation here for this。

This action， that's why these pages exist。 These are sort of markdown files that include some good documentation on exactly what you need。

 So right it needs the build job， the exact permissions that we just specified。

 the environment that we just specified runs on steps These are all included here。

 and that's you know those are what I use when I was putting this together last night。

 I didn't know this off the top of my head for most actions you probably won't know anything off the top of your head。

 you'll have to go and read sort of the documentation for them to figure out how to use them。An。その誰す。

Okay， so up until that， if you followed along， hopefully you have this， if you haven't。

 I'm going to right now put out a little canvas announcement with the code that you can。

Just copy here。So that no one。behind。You actually。If you go to the announcement titled L 13 link。

 I just added a reply to it。 that is a。actually sorry once。

I've just added a reply there where if you click on this now， you should see。



![](img/e257caba128277fb0ae6d1e024c15d58_44.png)

I'll even open it here。Oh，'m sorry。Thanks。Okay， so if you come to this announcement here。



![](img/e257caba128277fb0ae6d1e024c15d58_46.png)

And just click this link it's been paste right here。

 you get this if we just command it or control it on Windows。

 you can copy it and I'm going to do the same to make sure I didn't mistype anything。

 come back here to action。yMl and just。Delete what's there and paste in what I have there。

So you can do this if you want to double check， it should be the exact same some of the things are a little out of order I put like environment at the top。

 but it's the exact same stuff we just went over。Just to make sure you have it right。

And that's all we need， so now we've specified our build step， right。

 we're saying take a server that runs Subuntu。And then run these steps in this order。

 so first check out the repository， remember get our code from GitHub， build the indexed IHtM file。

 so run our Python script。And then upload that out file or out folder， the files that are in there。

 upload them。Then our deploy step is now taking in wherever we just out basically wherever we just output。

These files， too， it's taking those in， and now it has a single step that's deployed to Github pages。

And it just uses that action there。So what we could do before we actually run this。

 we have to take one step to allow this and that's actually if we go back to our original repository here。

 so your fork is， where you click to create codespace， come back here。And once you're here。

 go to the settings up there at the top。And on this page。

 come down to the pages tab here on the left。Click that。And then here under source。

 instead of deploy from a branch， just click GitHub action。And you'll see some stuff change。

 don't worry about that once again， if you do this come back to your fork where you made your code space。

 go to the settings tab。Go to pages on the left side。And then just change this source drop down。

 make sure to select GitHub actions。And what this allows is basically saying， okay。

 the GitHub page for this repository allow GitHub actions to overwride it。So is everyone there。

 does anyone just raise your hand if you need a bit more time？Second。

Oh okay sorry yeah you might get a weird icon for this by default Some people are getting an exclamation point。

 don't worry about that as long as you have a folder called dot Github。

 a folder called workflows and then a file inside of that called action dot YMl it's okay so it should your codespace should look exactly like this in terms of the sort of structure there。

So okay， cool。 Any else need any help and wants to double check something。Okay， awesome。

So now we're ready to actually run this action。 We put it all together。

 And now all that's required is we just so there a few ways of doing this。

 however you like committing your changes。 There's a little UI here that's really nice to use in code spaces。

 We can also do it from the command line for the sake of staying consistent with our earlier lessons。

 I'll it from the command line。😊，So I'm just going to first run clear here to get rid of this and also once again。

 if you're sort of stuck on like this or something in your terminal。

 you just click the plus button up here in the top right and you'll get a fresh terminal to work in。

But first of all， I'll do gi status to seed。What's up and we see un tracked files。

 So remember my little shorthand for that if we just run git。

Add period thatll add all our untraed files。And if I run， Gi status once more。Okay， now it's green。

 it's ready to push that。So。I'm going to run just going to clear my screen here。

I'm going to now run Git commit dash M， write our message， and I'll say add。GitHub。Action。ClCl。

 So remember this is just our command to make a single git commit。

 go ahead do that looks good and now comes the fun part where we push it to Git。

 And this is what's actually going to trigger our workflow。 So we do gi。Push。

 this should work origin。We just do get push origin main。

 remember we're saying get push to our remote， which is origin to the main branch。

that and there we go。 looks good。 And now if we hop back over to our fork。

And give this page a refresh。You can see something very cool here。

 so we just got this new commit add GitHub action， the one that we just made。

 and we see this little dot next to it that says pending。So if we click on that。

 we get this detail about our actions and we can actually hit the details button there Another way to get here is if you're just on the repository you just click this actions tab at the top here that'll take you straight to Gitthub actions。



![](img/e257caba128277fb0ae6d1e024c15d58_48.png)

And now we're here and we can actually click on Add Gitthub actionction to see it running and its progress。

And。What you'll notice here was everyone able to get to this step， Should I。

 I'll wait a second here in case。

![](img/e257caba128277fb0ae6d1e024c15d58_50.png)

Yes是是。Yeah， so remember the three steps you' sort of committing here。

 if you haven't done this already， you can run Git status to see your files。

You add period to add all your files。And then gi commit dash M， some message。then remember。

 once you committed， get push origin Ma。And that should trigger your workflow。And yeah。

 we'll come around here and make sure that'。定。Okay， quick question or a quick point， actually。

 if you're getting sort of a deployment error， so if you're looking at your action and for some reason build complaints。

 but deploy is red， what you likely need to do here is go to settings in the repository。



![](img/e257caba128277fb0ae6d1e024c15d58_52.png)

Come down to the pages tab on the left side。And then change this source dropdown。

 it might say branch right now， change it to say GitHub Act， just click that。

And that is the setting that you need to change， you can come back to actions after that。

And click the one that just on your screen， you should probably have a red X if it aired out。

 click on that and you can hit rerun all jobs in the top right to sort of retrigg that workflow。

 and then it hopefully will run successfully。Okay， quick announcement here。

 we only have five minutes left in class so if you look at the grade scope sorry if you're still having issues that's not a problem。

 we'll still go around here， but just hop on the grade scope for today and there should be an attendance check L 13 attendance check。

If you're still like having an issue with your deployment。

 there's a section that says submit a link for your Gitthub pages deployment here。

 just put like having issues we'll still go around here and help you guys out but for the time being。

And it says to do this in group or the thought was to do it in groups。

 but you could do this solo on your own in groups if you want。

 just go up with a little something for each problem doesn't have to be very long at all。最詳し。

Oh sorry yeah， when it says the link for your GitHub page deployment。

 we mean this link right here so if you go to the activity you see it's run and you click the link here。



![](img/e257caba128277fb0ae6d1e024c15d58_54.png)

![](img/e257caba128277fb0ae6d1e024c15d58_55.png)

Okay。Sorry， quick announcement here， if for some reason your link is not showing up in the deploy job。

 you can go to settings。

![](img/e257caba128277fb0ae6d1e024c15d58_57.png)

And then go to pages。And assuming it all worked properly， you'll have the link right there。

 you can submit that for the grade scope of activity。



![](img/e257caba128277fb0ae6d1e024c15d58_59.png)

![](img/e257caba128277fb0ae6d1e024c15d58_60.png)

Sorry wait everyone one final announcement real quick there is a homework assignment with this it should also be open on gradecope if not now then after class in like a minute but that assignment is building off of this activity in class today so if it's still not working for you for some reason I'll be here after so you can come see me right now or this lecture just follow along online and just try and get to a working space because that's what the assignment will rely on。

Due date is LDoc， regular assignment。

![](img/e257caba128277fb0ae6d1e024c15d58_62.png)

![](img/e257caba128277fb0ae6d1e024c15d58_63.png)