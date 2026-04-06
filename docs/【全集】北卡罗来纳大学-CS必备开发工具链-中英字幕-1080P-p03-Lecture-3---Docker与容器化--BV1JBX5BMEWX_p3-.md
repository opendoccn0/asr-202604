# 【全集】北卡罗来纳大学-CS必备开发工具链-中英字幕-1080P-p03-Lecture-3---Docker与容器化--BV1JBX5BMEWX_p3-

All right， so some quick announcements。 the first one is that the assignment that was originally scheduled for last week that we didn't get time to do that is now open and it will be due on the 10th next Tuesday。

 it should be really short it's just finding finding examples of She Ss on Github and just linking to it and kind of reading reading through that a bit。

 So for example， the FCF program that we went to or that you all saw last that's fine the FCF program that you all saw last last week that is an example of one of these shell or command line programs and so you will be trying to find another one online and just exploring exploring that so should be really short you don't actually have to program anything and you have an entire six days to do that In addition。

 KmpP if you are on the official computer science emailing list sent out the committee applications for Pearl hacks so Pearl hacks。

is。 hackathon if you're interested in potentially serving as a committee member definitely check out the application there due dates are at some point I don't remember when they are but you could check the email for details and we'll send us out on campus now I'll hand it off to NoAah to talk about Docker all right cool thanks Jay。

😊，All right， so I guess first， I'm just curious here by raising of hands， who's heard of Docker？Okay。

 that's really good。 That's actually fantastic。 Okay， so you guys are somewhat familiar with。

 at least by name。 let's just look it up。 So what is Docker， According to Google。

 Docker is a set of platform as a service products that use OS level virtualization to deliver software and packages called containers。

😊，Does anyone know what that means？See anyone want to try and explain what that means。

Okay I didn't think so I don't even fully understand what that means and it's when you look things up。

 especially when you start dealing with newer technologies。

 you're gonna get a lot of like very technical jargon like this and it is not the most helpful so we'll try that one more time I want you guys to think back to last week when we were trying to install Homebrew on some people's devices and we had a lot of issues with people specifically on Windows because Jay and I were on Mac we just tested it on Mac but it wasn't working too well on Windows I hope you guys remember that。

But you're gonna to hear this a lot。 Has anyone encountered this yet again。

 just by show of hands where you write something on one computer doesn't quite transfer to someone else's or you'll have an issue running a program that you thought should just run fine。

I guess not too much yet， but it is something that you will encounter later on because we have fundamentally we have different machines。

 we have different environments， we've installed different programs， they're just different。

 we can't always assume that the same thing is going to hold for everyone's computer and so oftentimes what you'll find is a program that runs fine on one person's machine won't so easily run on another persons。

And that's because the programs we write on depend on a lot more than just the code of the program right a lot of times we think okay I wrote my Python script。

 I wrote my 1-10 assignment， that's it， you know it just runs now itll run anywhere but as we found you know last week maybe some of your other experiences that doesn't always hold true you know it depends on more than just the code so it's a really early attendance check today but what I want to get you guys thinking on is get into groups here。

 open up grade scope and try and answer this question talk to each other what other external factors might a program depend on besides just its code and yeah I'm curious what you guys come up with we'll call on a few people here。

All right， sounds like discussions sort of coming to an end here。

 can anyone volunteer something that their group came up with something that your program might rely on besides just the code？

Sorry system architecture， okay， great， yeah， and so what exactly do you want to expand on that a little bit？

Okay great that's pretty advanced stuff so yeah， for those of you who didn't hear it Ar X64。

 it's basically like the actual like way that binary is processed on your computer， but that's true。

 yeah， different computers will process that in a different way， anything else。一的白。设位。Yeah。

 great answer， external programs and that's something that we find a lot and antivirus is a great example that can mess up our program。

 other programs that you have running can just be interfering with what you try to run。

We yo the base space in the。Preoccupied space and memory。 Okay， yeah， good。 Yeah。

 because other programs， right， could be using up space in our memory。

 So that goes sort of along with the antivirus thing。 But yeah， we don't know exactly you know。

 where our code's gonna run in memory For one。 if you're getting really low level。 Yeah， great。

 great answers， Any else， yeah。😊，Yes， that is a really key one right there I'll repeat if for anyone who didn't hear it different versions of programming languages and that's a great point because right if you've looked at Python right everyone now uses Python3。

 but just half a decade ago is Python 2 that was a big thing and they were breaking changes if you try and run a Python3 program in Python2 it's not going to work and same thing with Java right you might have a program that uses certain features of a newer set of Java that won't work on an older version that someone might have installed already so yes that's a really good one and one that we're gonna expand on here。

I said incompatible file types。Yes， incompatible file types。 that's good。 So yeah。

 what your machine might be able to work with normally and natively support might not be supported on another machine。

 Yeah， good points。can。Yes， that is also a really good one dependencies you install right so very rarely do we write a program in pure isolation where we just you know write the code and we're only running our code oftentimes we will require something external to our program like if we want to make an API request somewhere or just get user input there's code that other people have written that we might depend on and we can't always guarantee those will just exist on everyone's computers。

See yeah， great， and we'll take the onemor yeah。Yeah， great permissions。

 that's a great tie of last class if you remember that file permissions right。

 we don't know if everyone's going to have the same one are they allowed to run programs on。

 well hopefully they're allowed to run programs， but you know。

 well they have read and write access to the same files that we have read and write access to。

 all very good points in all problems that Docker Ames to address。So yeah， these are just a couple。

 I think we hit most of these so the platform， I don't know if anyone explicitly said that。

 but I think that was sort of know said with everything else。

 the software version and environment or yeah environment variables， we didn't say that。

 but that's just another thing that could change between computers。

And so one key piece of terminology here that I want you guys to understand is that all of these things together。

 basically everything on our machine when we run our programs is called our environment。

 and so you know that ties in with environment variables right here。

 these just variables that we have in our environment that can change values but you'll hear people refer to what environment are you working in。

 this is what they're asking basically you know what platform are you on。

 what software are you using。So keep that in mind when you hear that word。And so Docker at its core。

 like I said， aims to solve all these issues and the key question is really just what if we can somehow package up everything our program needs to run and do a single thing and that is fundamentally what Docker does so if we could take everything that's in our environment and make it consistent across computers so we could just take it。

 package it up， send it over to your computer no matter what I know it's going to work。

And this ultimately ends up being a very， very powerful technology right just on its surface。

 it seems like， oh， it's convenient， like it's cool。

But what end up what you'll end up finding is that it's really people's machines vary a lot。

 And so the ability to take this， to take your program and guarantee it's gonna to work everywhere else is really。

 really important。 And you'll see any big player in industry uses this on some level。 In fact。

 Docker at its core， like the predecessor to it the same called C groups was originally conceived at Google because they said。

 okay， we have all these computers。 we just need to be able to write our programs just have them fire up when we need them。

 take them down， and we don't and we don't want to have to deal with all this resetting up the same environment every time because's very tedious。

 And so you'll see it there。 And it's also used heavily in class。

 So I'm sure raise hands if you've seen this in 110 already。Yeah。

 I'm sure some of the curriculum use that and you'll see it repeated a lot our class has already used it for an assignment。

 211，423530， it's everywhere and that's because from an instructor's point of view too the reason we had you do your first assignment there is because once again I didn't know I didn't know if you're going to be on a Mac or Windows so we need a way to predictably know that okay what I run on my computer you're gonna to seniors and so that's what Docker allowed us to do。

And so this whole process of taking your environment and essentially packaging it down。

 compressing into one thing that you could just toss somewhere else is called containerization and this is something that you'll see if you ever look in the dockcker on your own or you just learn more in general about this stuff。

 that's what it's called and that's because we're essentially making something that contains everything our program needs to run successfully。

And fundamentally the step or this process of containerization further breaks down into two steps that is creating an image and starting a running instance of the image which is called a container and I know that sounds a little weird right now why does containerization not just directly use a container what's this image part we'll get into that but essentially you want to think of it as。

An image is essentially a snapshot of your system。So from your environment we see， okay。

 what are we on， Windows， Mac OS Linux， what programs are we using， you know Python。

 what are our dependencies， and so if we could basically or freeze our system in time。

If we could freeze our system in time and basically take a picture of it， take a snapshot。

 that's what the image is。And so this is analogous to sort of like a frozen dinner。

 like it's not quite ready to eat， but it's like sort of just。

Perfectly preserved version of what you need， and then once you add a little heat to it。

 you know it'll be good。And then the container itself is a running instance of the image and by extension whatever program you've put in there and so this is analogous to just sort of taking that frozen meal。

 heating it up and now it's ready to go so you've essentially activated it so a container in other words is sort of like an active image but an image itself doesn't run it's just there it's a thing the container is taking that image and running it and I know this sounds sort of its very high level handwaaving right now once we actually start doing in Docker you'll see that there's basically one to one commands to do all this stuff。

But so， I know there's a lot any questions so far。Any， any confusion。

How do we feel with fundamentally what the purpose of docker is， can I see a thumbs up。

 thumbs middle， thumbs down？Okay， cool。 Looking good。All right。

 so to create an image this is the first step once we have the image。

 remember we can go straight to a container with it so creating an image is a hard part。

 but Docker luckily has made this process very easy with this thing called a Docker file。

This is essentially just step by step instructions to create an image。

What you can essentially think of happening with the doctorcker file is you always just start with a base image and a base image is like when you've just gotten a new computer and you just took it out of the box and now you're setting it up。

 So the base image is just。Some preinstalled really basic stuff。

 when you get the computer out of the box， maybe nowadays they come with Python。

 but they didn't always right so you had to install Python， you have to install your dependencies。

Essentially， if you are taking your program and putting it on a new computer。

 what are all the steps you're going to have to take to get it to run？

And so this Docker file we'll look at one in a second， it's very simple。

 just run in order from top to bottom， there's no conditionals， no ifs。

 it's just every single thing you do runs in order。And the terminology when you see Docker stuff。

 is that an image is built with a Docker file。And to continue the analogy from before。

 if the image is a frozen meal then the Docker file is just the recipe。

 so it's very step by step instructions exactly what we have to do so that we predictably get the exact same frozen meal or image every time。

And this is more as a reference that I'm not going to spend too much time on here。

 but these are really common Docker file instructions that we're going to use in a second here。

 and so if you want to take a look at this later on a very simple reference。

 I'll just go over all of them so CMD this is essentially this marks。

Imagine when you type in your terminal like Python myprogram。pyy and you're starting it。

 that's essentially what CMD is， you just give it CMD and then you type that command and this is what Docker is going to take and say。

 okay， this is the final thing that I want to run， this is essentially your program。

Copy so when we're building our image right， it's very useful to think of this。

 like I said as a brand new computer and you have maybe your current computer to decide side of it so you think okay。

 what do I have to do I have to copy the files over so this is what you have to do in Docker too you need to copy the required files。

There's n for setting environment variables， which not always going to use， but can be helpful。

And there is from which just specifies a base image like starting point。

 like what new computer do I want to build off of essentially？

Run just runs any arbitrary command and so you actually will find out this is a really common one and very powerful because it lets you modify the system in any way you can just think of this as opening a terminal and just running a command in there so anything you can do from the terminal you can now do in a doctorcker file。

And WorkD， I don't know why they called it， I don't really like that。

 I just wish they called it like CD because that's effectively the equivalent in your terminal if you're just CD change directory into something。

 that's what WorkD does it just says， okay make this our working directory in our Docker file and then when I start like copying files over and stuff it's going to all be relative to that directory。

So yeah， like I said， this is a good reference， I think these are really the most basic ones that you don't even need all of these to make a working Docker file。

 but these are like key ones that you're going to see repeatedly。

So let's go ahead and create an image together。嗯。And sorry。

 when I say together this isn't pushed out to you guys， this is more up here。

 but it's going to be a step by step so we can go through sort of what the process of creating a Docker file is and really get that down。

😊，嗯。Cool。So。

![](img/aa4194b245ef6ae18cc81cef3b81bf9f_1.png)

If I come over sorry wrong way， here we go。So。Wch our cop 2 90 here。And this is if。

Pay close attention to this because this is going to be similar to what your assignment' is going to be creating a Docker file。

 sort of understanding what's going on there。Go ahead and switch into。 Okay， so here we're in。

This this file path here。 And if I L the files， we have example dot pi。

 So if I go ahead and run this。系啊。DoPython example that pi。We're going to get no。Sorry。Well， okay。

 this is actually not so bad we can do this here。So。If we run。This。Okay。

 so we're actually going to see this。 This is an error that wasn't supposed to happen， but it's okay。

 it says it was expecting。The home way。Expecting。Okay， well switch yeah。

 it was expecting something it's not there， that's fine。

What we're going to want to do here is essentially create。

An environment create a Docker file so that we can run this program in an environment that's consistent。

 so this is an example， I guess of where you know code that I wrote that I just expected to work on a Jays computer is actually not working here because for some reason I I guess a slightly different version of Python JS is different so that's not going to fly。

😊，So if I go ahead and we'll make a Docker file here and in fact we'll actually open this up in VS code one thing I will jump in here really quickly and mention is so just so everyone understands what is going on here that we have an example an example this example Py is a program that that we wrote so you don't necessarily have to know what this does at the moment it's just an example program that might be something that you wrote or someone else wrote and we did not give this we did not give this to you this is just an example for now and this is in a folder that is just on my computer so when we were changing to CDLS。

 this is just into this lesson3， that's just a folder that I have on my computer and so if you're trying to you know if you're trying to read or try to look for a certain file in here you don't have it so don't don't worry about that this is just going to be showing an example of how to create。



![](img/aa4194b245ef6ae18cc81cef3b81bf9f_3.png)

How to create a doc file in this specific folder and this last command right here， this code dot。

 I don't know if this will work automatically out of the box for you all。

 This is a specific command that actually opens visual studio code at a specific file path so you can see that when we were in this LSO3 folder we typed in code dot and this opened up a VS code window just like this at the file path that we selected。

 so since and I'll quickly say here see Pwd the working directory was this LSso3 folder So you know from the relative path lecture that this dot is kind of a placeholder right for the current working directory So when we typed in code dot we're simply saying we want to open a VS code window at this particular file path which is this right here And so that's just to kind of place you all where。

😊，What some of those commands were？Thank you， J I sped through those a little quickly。

 but actually I'm just try and get this working here。

 I'm going to go ahead and comment that out likeJ said， don't worry about this script。

 but let's try running it。Okay， great， this is what this is good。

 So this script all it does very simply might just be able to tell about looking at it。

 it takes your path variable and prints it out here。 So if you look at this。

 this is a path variable and it's very long the longer your computer。

 the longer it tends to get but I just wanted you guys to see that this is what is locally on his computer right now So slashlash you'll see that in a lot of places。

😊，So let's go ahead and containerize this right so first we're going to have to make an image。

And to do that， I said there's this thing called a Docker file。 That's literally what it is。

 It is just a file。 We're going to go ahead and create a new file here， call it Docker file。

And you'll see you know it's supported by VS code we get a nice little icon there， this is it。

 so you just put it with your other files and now we can write our instructions in here。

So if we reference back here。

![](img/aa4194b245ef6ae18cc81cef3b81bf9f_5.png)

These I just sorted alphabetically， but typically what you're going to see in a Docker file is the very first instructions is's going to be from because we have to say。

 okay， so what base are we using if I'm thinking in the terms of like I'm getting a new computer。

 what new operating system， what new computer am I starting with？



![](img/aa4194b245ef6ae18cc81cef3b81bf9f_7.png)

So we can go ahead and type this from Directive here and you see we have this nice autocomplete base image。

So for the sake of this example， theres you'll see if you start looking this stuff up on your own。

 there's a ton of premade images and one of the big points of Docker is that you can take anybody else's image and add on top of it so it's like I'm taking your computer with your program on it and I'm going to modify it for my purposes so I'm going to from you know a Jays image let me add on。

And we'll get into that later and ties back in with some of what we'll see later on。

 but for the time being， I want you guys to just trust me that there is this thing called Python。

 there is this base image called Python that is。Shouldt be that that is provided by。嗯。

The Python people over a Docker。And what this allows us to do is basically just instead of having to have to you get a new computer install Python all on its own。

 this just starts with Python preinstled， so it's very nice they took care of all that for us。

 So now we know we have Python。嗯。And so from there we're going to want to set a working directory we're going to want to you know if we're just operating right now by default。

 your working directory is just your route which can get very messy。

 so we're going to want to go ahead and create one， we can call it whatever you want。

 but this is like I'm starting a new project， I'm creating a folder basically。



![](img/aa4194b245ef6ae18cc81cef3b81bf9f_9.png)

And remember for that one， the command is worked there。



![](img/aa4194b245ef6ae18cc81cef3b81bf9f_11.png)

So Worker and for this one， we'll just call it example app。

And so essentially what I've done here is I've from Python， my new system with Python installed。

 I've opened up a terminal and I've ced into slash example app。

So now that's my current working directory。

![](img/aa4194b245ef6ae18cc81cef3b81bf9f_13.png)

But I have nothing in there， so what of these next commands does someone think I need to use to actually get my program over into my working directory？



![](img/aa4194b245ef6ae18cc81cef3b81bf9f_15.png)

You can just shout it out。Cooffee， yes， nice。And so we'll go ahead and use the copy directly。

And we see it says source and destination， so what files do I want to copy and where do I want to copy them to？

And so remember， we this first argument here is actually relative to where。

We currently are on our host machine or basically on our personal machine。

So that's source right here， so we're going to say。From where our docker file is。

Our example do Py is in the same directory right， which if you remember from our command line lectures is just dot slash。

 I mean same directory， and now I could specify example do Py。So this is saying from my host system。

 from my system that currently has my program on it。

 this is the relative path relative to where the Docker file is located。

And now I'll go ahead and wherever I paste it in here or wherever I type here will be relative to my working directory because this is essentially where I am on my new computer。

So I'll go ahead here and。Just for the sake of this。

 I'm just going to give it a period which just means copy it over。

 And if you remember the copy command， right， if you don't specify and if you just specify a folder to the copy command。

 it'll just take the exact file， copyied over to that folder。

 And period right here is shorthand for the folder that we're in。 And in fact。

 what we could do this long。Like fully extended absolute path like that right they're the same thing。

 but for the sake of this example I'll just give it shorthand because that's how you'll often see it written when you read the server remember source。

 where is my Docker file relative to this and then where we are relative to my working directory。

And so after we have that。We do we basically have everything we need to run our program， right。

 We have the file over there。 we have Python installed so。



![](img/aa4194b245ef6ae18cc81cef3b81bf9f_17.png)

What's the final command here that I'm going to have to run to start my program？



![](img/aa4194b245ef6ae18cc81cef3b81bf9f_19.png)

yeah， exactly， so CMD。And CMD is sort of the special one that you'll see in Docker usually comes at the end because it's the last thing executed。

 But it just sell Docker。 It says， okay， you've gone through all these steps to set up my image。 Now。

 this last thing， this is like the entry point。 This is what I want to run。

This is fundamentally what this image is doing， so we'll just go ahead and we just pass it the exact command we want to run。

Python example at PY。And so with that very basic， but we've got it。

 this is a perfectly valid Docker file this tells us okay let's start an image。

 our base image will be the Python one that's provided to the general public。

 we know it comes with Python pre-installed， we're going to CD into slash example app。

And a little caveat here is Worker will also， if it doesn't exist already。

 Worker will create that path as well， so it essentially is a two and one。

 it makes that folder and then CDs into that folder。We want to copy over。

Our example Py relative to a Docker file over into a location relative to workD。

 so this will just put it straight into example app， and then we want to start it。And that's it。

 so now that we have this， we know， remember the flow is Docker file image container。

So we have our docker file。 Now， the next step is to create our image。And so to do that。

 this is you know。You're going to see a lot of things that we do in this class。

 It's all from the command line。 So this is no different。

I don't know if this was I don't know if we've seen this in any of the previous lectures。

 but you will notice here that this section in VS code you automatically have a terminal window usually with the current working directory set to the same directory that's currently active so if you were confused as to where this came from this is basically the same as the terminal app just nicely here so that you don't have to worry about worrying about getting that set up Also for the show of hands real quick for the students who are currently in 110。

 have you seen this yet the Python command。Okay， I think there were some nods and some stairs so I'll very briefly。

 this is just the Python command is this is a program just like any of the other programs that you've gone over。

 you just supply a file path of a Python file and it runs that Python program that's just to make sure that everyone understands what that is because there's Python twice there's one at the top here and one down there and I just want make to highlight that these are two different things。

One is a command to run Python， the other is the base。Thanks for clarifying that， yeah。

 they are very different things here。So let's go ahead and we're gonna build this if you all should have Docker desktop installed。

 which means that this should be accessible from your command line if you just run Docker you'll see oh maybe they'll expand that up So there's a lot of stuff here I just ran it I didn't give it any extra command so it's telling me everything I can do it can be overwhelming at first。

 but really there's only a few key commands that you need this first one to build the image is conveniently enough Docker build。

And so this says， okay， from the Docker tools， I want to build an image and then it expects by default。

 actually if I just run Docker build， it should tell us what we need。So。Docker build X build。

 Docker build is just shorthand for that I don't know this is a really long version。

 it's entirely equivalent to just writing Docker build like I just did。

 it's just a convenience thing。Options。And path or URL or nothing。

 So that's essentially saying we need to docker build， we need to tell it where our Docker file is。

 because right now it has no idea。So because we're currently， if we look at our current directory。

RightWe're in slash user slash jaic。 we're in Lso3， which is where our files are located。

 We can once again use our nice shorthand of just a period that says current directory because actually I'll go ahead and L right we can see this is where our Docker file is in our current directory So we're going to Docker build current directory And so if I just run this right now this is going to work。

 and we're gonna get a valid image out but there is this one other thing with Docker when you just build an image by default it gets a random I which can get really annoying to deal with So we want to give it a nice human readable name And so they have this very convenient option which remember these are command line arguments these are things that we're passing to our program to run little bits of extra data if we do dash tag and then specify some name。

 it'll take that name instead of giving us a random I。 So title it my example at。

And so I'm going to go ahead and run this。And you'll notice so it's going to take a second where this all comes up。

It's gonna be very daunting at first。 It's really weird what all this means。 But essentially。

 this is just taking that the key thing here is that it's telling you what step it's on。

 So one of three from， and then we see this whole URL here。 And remember。

 we have this from command right here。 What this whole URL is is actually an expanded version of just this shorthand Python that I have here。

 But it took that， expanded it out。 So first， it was downloading that。 And then。Here we go。

 two of three orter， right example app， it just creates that directory and then switches to it。

And then， if we follow along。Three of three， it's copying the file over and it completes that and then a few last extraneous steps to just make it a valid image。

And then we're done。And so that's one thing I just want to really emphasize that that it looks really。

 there's a lot going on here， but if you just look at these numbers。

 it's exactly following what we specified， just line after line。

 and so there is like a one to one between this and what's happening in your command line here。

 there's just a lot of extra data that Docker is providing us。And you see exporting the image。

 it's done。And now I'm going to go ahead and clear this。But now that image exists。

 and I'm going to go ahead and actually go into Docker desktop here。

 because this is a really nice way of seeing what this is。 And we see。😊。



![](img/aa4194b245ef6ae18cc81cef3b81bf9f_21.png)

After we've built， we come to images because that's what we just made and we have it。

 my example app what I just titled it， it's right there， created 57 seconds ago。

And it's a little large， one gigabyte， kind of a lot， but that's there。



![](img/aa4194b245ef6ae18cc81cef3b81bf9f_23.png)

We can also see that we just run Docker images， another command。There's a lot。

 This is another thing that happens when you use Docker for a while， but we see here at the top。

 my example out。😊，And so then we have the image the only the next step is just to run the image to start the container so we want to actually see。

 okay， we've just made this whole container， we've put it into basically its own environment。

 we've packaged it all up， we've made it one thing now how do we run that image very。Luckily。

 Docker has a nice run command for us。And so we just do Docker run。 And remember。

 we titled our image， My example app。 We just provide that right here。

And if we go ahead and run this。Here we go， we've just gotten the output from our program。

And it says your path variable is this。Now I'm going to， if you look at that。

 that is very different from whatJ just had on his machine and I'll go ahead and。Do that one as well。

 might get a little messy here but。Tython。So keep in mind this is I'm in my local terminal now on a Jays machine。

 I'm running this file on his or on his machine directly， not through Docker。So you run that。

These path variables are not the same， right， this one is much shorter， very basic stuff。

 and this is one homeb breww， a lot of other stuff installed there。And so what we see here is that。

 right？It looks like our program just ran the same way， we just ran it from the command line。

 but one was inside of Docker and one was just on the local machine。And because we did in Docker。

 where environment was different， where our operating system was different because we specified this Python image here。

 which you know a custom builded Python， nothing else。

 we see that it's a totally different thing and that's just exemplified by the fact that the path variable is different and so our environment is fundamentally detached from the one that's actually on the computer itself。

Um，Does that make sense to everyone can get a quick show of thumbs like do we understand why these path variables are different？

So， good。Awesome， I'll clear that out here so we have some space。And so yeah， that's really。

 I guess I wanted to extend this a little bit more。But yeah， so we can go ahead。

And we'll add to this Docker file here。I'll go back to example at PY and I'll uncomment out this line and actually I'll just make it really basic so that doesn't break again。

嗯。I actually had to do this because。My system was breaking when I it， so。

Now we're going to print out two environment variables。

 We're going to print out the path variable and the home variable。

 So if I run this again and keep in mind， I'm running this on。A Jay system， not in Docker。

I just run Python， example。ThatPY。And let's see here our path variable is this。

 our home variable is this。 and so home， you'll see this doesn't exist on Windows systems only on Mac or Linux。

 but it's just a little variable that points to your home user folder。

And let's say for whatever reason， I'm making my Docker file and I want to override this home variable。

 right？

![](img/aa4194b245ef6ae18cc81cef3b81bf9f_25.png)

So if we look through here， oh nice， we have the end of command that lets us do exactly that。

 we can set an environment variable。

![](img/aa4194b245ef6ae18cc81cef3b81bf9f_27.png)

So， let's go ahead。And。So I can't insert it anywhere in here。

 I'm just going to go ahead and put it down here towards the end of my app。

 So I've set it up right from Python。Changed working directories。 We've copied our files over。

But now， we want to add。And then。 So if we look and key value。 So if I just type home。

 that's the key that's the path variable or the sorry， the environment variable。 And I'll just say。

Something like。Over ratingrated。So something like that。

 So now when we run this in the context of Docker， we will hopefully get out that this is our home variable。

And so I'll go ahead。And so when we change our Docker file。

 this is another thing right our Docker file only specifies at build time， you know what to do。

 But if I go ahead and change this Docker file， the image is not updated。 The image that I made。

 it's still up here。 It's still from six minutes ago now it doesn't just change So every time we make a change in our Docker file we want to change our image。

 we have to rebuild it and so it can get a little tedious。 In fact。

 I'll go ahead here and just to clear everything up I'll go ahead and delete my old image。



![](img/aa4194b245ef6ae18cc81cef3b81bf9f_29.png)

That is not possible because there's a container running it。

 I will delete the container that's running it。And then I will delete the image。



![](img/aa4194b245ef6ae18cc81cef3b81bf9f_31.png)

Okay， now we'll go ahead here and。History， right， S command as before， just Docker build。

Current directory tag my example out。And I want you guys。

 this is going to go a lot quicker here because what you're going to see， I'll talk about after。

 but just notice the speed of this build compared to the last one。And now it's done。

 So that was a lot quicker than our previous build。 And you。

 I'm not even going to go run this quite yet， but it points to a very interesting internal mechanic of how Docker works。

 And that is that。😊，Every single one of these。Commands here essentially produces what's called a layer and so you can think of this as a layer building approach where right remember we started with our base image it's at the base because its literally at the base of what we're building and then for each one of these things it's like a change that we're adding on in layers so worked or that's one copy that's another environment home that's another and then command doesn't quite create its own layer just says okay in this layer what should I do。

嗯。But that's the reason that this is just built so quickly because if you look at it。

 we did not change any of these layers， we only changed at this point forward。

 so it looked back it said， oh， I have all these layers that are already done。

Let me just go ahead and add on to that layer instead of rebuilding it from the ground up。

And so that's another sort of thing that makes Docker really powerful is this concept of sort of reusability right whereas before maybe you thought。

 okay let me just package all my things oh wait I need to package this other of that now now I'm going to have to do it all over from scratch again Docker says well if there's things in common let's use those let's reuse as much as we can so we can minimize you know how much more work we have to do essentially and this is starting again to the weeds of sort of how Docker works but just keep in mind that layers are sort of。

They're an integral part of it， and they're another reason why Docker is so powerful。

And if I just go ahead and run this command or run this image one more time。

 Docker run my example app。We're going to see now oh， our home variable is overridden home。

 so it worked。嗯。But that is essentially a docker from the perspective of using it to just run a program and so you're going to see especially in higher level classes。

 you know you might have to at some point deploy an application at which point you're going to have to do this process where you make a Docker file。

 you put it all together， you make an image and send that image off somewhere to live and if you do any personal projects too it's a very。

 very powerful tool， very useful tool to use in your projects as well So I want to go ahead and。

Take a second I want to make sure that every I know that was a lot。

 I know there's a lot of me speaking at you guys。 So I want to take a second and just get into groups。

 recap sort of the highlights of Docker。 what are the important parts of Docker。

 what are the key takeaways， what are its strengths。

 sort of what are its use cases So we could just get into groups talk for like you know a couple minutes。

 nothing to submit here， but just so you all sort of understand what's going on with Docker。



![](img/aa4194b245ef6ae18cc81cef3b81bf9f_33.png)

![](img/aa4194b245ef6ae18cc81cef3b81bf9f_34.png)

All right， everyone if we could just bring it in here sorry thatt we just got a few more minutes here。

 heard some good conversations can anyone just sort of offer a brief summary something that your group took away from this you know why Docker is important Yeah standardization great you expand on that。

You and I so we're on the software engineering team。

 you have your own network with your own packages， I have my own microphone。

 maybe have a Windows computer record different platforms different packages。

But the doctor it can take a place sort of container in it so they can something to common to both of us so instead of thing us trying to figure out。

All the boxes going to come up with our individual development。

Hey we're all working on the same yeah， great great point yeah。

 hopefully you guys were able to hear that， but the idea of standardization and having something shared between you know my computer and your machine so that we don't have to do all this stuff like oh。

 I have this program installed， do you have it a level of standardization there great great point。

 anybody else， any sort of key， anything you thought interesting about Docker even。



![](img/aa4194b245ef6ae18cc81cef3b81bf9f_36.png)

嗯。Yeah。Just a summary， perhaps I just want to make sure。Okay。

Well I'll trust them that you guys sort of got the gist of that and a really good question came up here that was how do I know which base image to use if I'm using Docker in a personal project and that is a really good question I sort of glossed over that right I said just take it on authority that this Python base image exists somewhere and it does exist somewhere and so if we actually follow that this is a link very helpful provided but it's not actually a link but VS code is made it a link for me so I click on that。



![](img/aa4194b245ef6ae18cc81cef3b81bf9f_38.png)

![](img/aa4194b245ef6ae18cc81cef3b81bf9f_39.png)

And open up this site。 This is called Docker hubub， very much like Github。

 It is a place where people can make images and share them as much as they want。

 So the very helpful people over at Python， this is even a Docker official image。

 that's how you know it's good said， okay， people need Python。

 let's just make an official Python 1 and willll upload it and it even gives you the command if you want on your system。

 you just Docker pull Python。 you don't even need to do that your Docker file smart enough to know that if it doesn't exist。

 they'll pull it。 But yeah， just called Python。 And if you actually go to official images。

 there's a whole slew of things here， there's this thing called engine X。

 which is very helpful for like web development， there's Alpine。

 which is just another like sort of basic version of an operating system that you can use。

 and so this is where you can go。 This is where you can explore and you can look at these images and see okay what exactly comes with them if we go back to Python。

Luckiily it's been documented here。Come down here， there's a lot of versions。

But how to use this image so helpful， create a Docker file in your Python app project from Python there's this convention too where you can even very explicitly specify the version of the image you want with a colon。

 if we omit that just does the default Python 3 but we could have done this and so they're very helpful and they'd say。

 oh， here's Pthon too if you're from 10 years ago and need to use that。

And then here's all your commands like build stuff as well so yeah if you are interested in using this and I would recommend even just exploring the hub a little bit the Docker hub。

Go to hubub。 co and just mess around， see what images you can find。

 see what might be useful for you in a project and yeah I think Jay some stuff you want to take over so one thing I wanted to show real quick was a realworld usage of this so I kind of have I've gone to this site quite a bit which is the site mainly because I have spent a lot of hours building this up over the summer and before but this particular site is currently live on the internet and this is used by all of our CS students and this site is also running inside of acker Dockerized container so all of the features that you see all of the installation everything hascker it's all inside of a container I can also go to Gitthub here because this is the source code and you'll see that there is a Docker file here and you can open this and can。

See the different this is a much larger as you can see a much larger and maybe slightly more complicated Docker file you can see here though that there is a frontend and a backend so these are two separate this container as No is talking about many different layers to it where we build something called node and this is used by a lot of if you're into web development and frontend development as they call it we'll be talking about that term more in the future node is something you'll hear of a lot node in fact we talked about Homebrew and B last lecture being a package manager for your command line node is NPpM which comes with node is kind of a package manager for JavaScriptscript and a lot of web development tools so you can see that this is an example where have we have a starting image which we can actually probably find here if try and search for this I wonder if。

Be a。嗯。There we go so you can see wow 11 billion plus downloads。

 you can see this is a very very common one 8 million8 million people pulled this just last week。

 so this is a very this is very common one and that is all for our frontend you can see backend does use Python so what we are talking about so backend is like how the data and everything is stored and shared between all of the different computers and the site so anything you see like your news events or all of these organizations that all saved somewhere in a database and that's managed here and so the reason why I wanted to show this is because this Docker file and having a Docker container for this site makes it very easy for two reasons one there are many people working on this site at once and there are people who have Mac and Windows and some are working on older computer。

 some are new working on newer computers and it would be very challenging if people are。😊。

Singhar this code and all of their environments are very different so by standardizing with Docker and opening it in in studio code and having the Docker file everyone's able to work on it together and in addition a cool thing is that when you actually go and deploy this and put it live on the internet we have to take our code。

 package it up and put put it online， put it in the server and we can upload the Docker container up there as well and that ensures that our program can run on the server too so not just on our computer but on the server and everywhere so this is a real worldd example I can maybe link to this later or you can just go to the Excel site and press on this work on Github button right here and this will bring you to this page and you can check out the Docker file and kind of explore and you might be able to see some and recognize some of the commands that we talked about today like copy worker run etc so that was a quick a。

Want to show that so that something a tool that you are using right now at UNC is running with Docker Thanks Yeah。

 it's a great point too， and I think that sort of reminds me something that you know when I was first learning Docker。

It was very hard for me to wrap my head around this one idea that like so the example we did， right。

 it was just a one off program。 we essentially just made a full docker image though we just ran it from the command line。

 it ran and then it was done。 There was no like it wasn't。You know， waitingai on anything。

 there was no input to it， it just took it in ramp。But Docker is。It's， it's for everything。

 It's for one off programs。 It's for， you know， these long live sort of program like a web server or something that's waiting for people to connect to it。

 It works for anything because it's not designed for a single use case。

 It is fundamentally just the way of transporting a whole environment。

 making sure a program can run wherever。 So any program that you can make on your computer。

 you can leverage Docker to than just make it work more easily on other people's computers。

 but it really is very powerful in that sense， too， that it can be used for anything。

 And any program you write。Yeah， I'll say that any program you write。

 you can use Docker for in some way and you'll even see that in sort of to the point earlier about standardization in some higher level classes there's these things called depth containers which is a very specific use case of Docker but the idea was like okay so Docker is really good for want to deploy our apps but what about when we're working on them right we don't even know that everyone has the same machine when we're working on them。

 is there a way that we can standardize that and were like oh yeah。

 we can use Docker just make sure everyone has the same environment and then they're essentially working inside of that Docker container making changes in there on your computer so then you know even during development time everyone has the same environment So very versatile tool used for just about anything if you want to do a Minecraft server。

 there's a Docker container for that you can just download and start or an image sorry an image that you can start as a container but yeah very versatile I would really encourage looking into it more personally I'm a big fan of it in case you can tell but it's really just very interesting something to get comfortable。

But with I think because more and more， I see it too where people just be like oh just like download the Docker image for this and use it and it can be a little confusing if you aren't quite sure how to do that。

 so really， really a practical tool， very powerful tool。

 something you'll probably use you know if you're NS for the rest of your life at some point so yeah。

I'll end with that there。 I hope you guys learn something about Docker。

 hope you understand why it's important。 There will be an assignment coming out sorry it's not quite out right now but some basic stuff so you guys really understand the Docker file。

 the ideas of Docker but yeah hope you guys enjoyed that hope you guys learned something Quick thing I will mention before we before we close with the assignment so again there was that short exercise kind of relating on the last related to the last lecture which is out on gradecope in addition it's not out yet because I have to find one link and paste it into the website before before I update the site but there will also be two videos I think one is another 100 seconds video itll be get in 100 seconds also a little bit of a side note here with these 100 seconds video it's kind of interesting after spending some time learning something to revisit them because you probably watched hopefully you watched the Docker in 100 seconds video before this class and it probably went by really fast and you probably understood。

About like maybe half of what what was said， but now that you finished this lecture。

 try listening to it to it or try listening to it again。

try listening to it again because it's something where you'll realize you' you'll hear a lot of the words like images and containers and layers and kind of watching it watching it both before and afterwards is something that we recommend even though it's not required just because it'll help to reinforce the concepts that you're learning so there's one get in 100 seconds video also Chris Jordan who I don't know if any of you had for compo 110 or maybe last semester and he's been here as well he recorded a video for the topic we're going to be talking about next week so we're going to link to that as well and he's done a good job explaining it and drawing diagrams so there's those two videos and then there'll be some supplemental resources if you'd like to read a little bit ahead we'll post that。

But that's all that's all I have so everyone and if anyone needs help。

 I don't know if Joe stickick out， I'll be here for a little bit after so just come on up yes。



![](img/aa4194b245ef6ae18cc81cef3b81bf9f_41.png)