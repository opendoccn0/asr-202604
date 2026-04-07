# 【全集】密歇根大学-基于C++编程的数据结构-中英字幕-1080P-p02-Lecture-2---Unix环境与面向对象编程--BV1KfNFzrEtd_p2-

So I did find some examples of Git ignores for Xcode I think there's a couple out there so if you're on a Mac。

 don't use the visual Studio ignore， go find this Xcode one or it might under Swift or some other things I forget what it was called here I didn switch screens hang on you can't see my screen on the wrong one here this one here there we go。



![](img/c0f058e449443410ad2f6fd63351f587_1.png)

So get ignore。4our x code。They've got some out here， so there should be one in the list from GitHub。

Where is they're getting ignores？We don't the gist here and where did it go？Getting your hairus。

OhOkay， I think that's why I found that it generated it。

 but you should go able to pick it from the list if you're on a Mac。

Just if you're adding extra stuff isn't the worst thing in the world is just going to be obnoxious because every time you hit run。

 it'll change that file。And that's just really annoying have to commit it every single time as all。

 so we can work on getting those ignored properly as we go。so we talked about GitHub。

 we did our GitHub lab， got all that in， I haven't a chance to look at them yet。

 I'll look at them a little bit later， we got to talk about UniX， which is so much fun。

I don't I don't mean to make it sound terrible， but it's a little bit terrible。

 but we'll get through it， we'll have done it and then it is really cool to say you can run stuff on another server somewhere。

 which was，Sort of the starting bit of cloud computing， a very small scale。 Like。

 I don't need to run everything on my computer。 I can run it somewhere else。

 So then we connect into other computers and do other things。

 And you can actually set up Amazon instances and things like that or stuff in Azure。

 and go connect in and have them do a bunch of stuff。 which is kind of fun。

 So we'll go through that today。 All the Uni stuff。 And then next Tuesday。

 we'll jump into objects and classes， start taking a deep dive into that。 And。😊。

Don't quite get enough through to get to our project because we really need exceptions anders for the project。

To do all the things that needs to do。 so a little bit of a slow start。

 we don't get to the first project until week  three， probably on the 21st。

 and then we'll go from there。should be pretty good。

 especially if you didn't have 150 the very last semester。

 a couple people had or if they transferred in something else here。

 or if you just had a good break and forgot everything because that happens to that's okay。

 will kind of ease way into it as we go。 So to connect to the college Uni server we need to use something called SSH。

 It's a secure shell connection depending on what version of Windows you're on and what version of power shellll you have installed and what terminal you have Windows has it built in。

 the latest and greatest has it。 If you're a little bit older， you might not have it。

 you can go download a tool called Puty， which is a free tool that'll let you do SSH stuff。



![](img/c0f058e449443410ad2f6fd63351f587_3.png)

![](img/c0f058e449443410ad2f6fd63351f587_4.png)

If you need it right you may or may not depending on what you are and the Mac terminal already has SSH built in so we're going use that tool I've got it on my version here on my laptop。

 so you say SSH and then I've done this before it's going to suggest it for me here you thought where you want to connect so on the college Wifi。



![](img/c0f058e449443410ad2f6fd63351f587_6.png)

The specific one that you log into not the generic open guest one。

 specifically you have to be logged in， you should be able to connected to the server we'll do it Tuesday on lab you're welcome to just watch for an hour if you want to follow along that's cool too。

Login do UM。mission。u is the college server， and we have to tell it who we are。

 So this dash L is your login name。 So if you ever want to see what options you have here。

 you just do dash question mark and it says， oh， here's all the cool things you can give it。

 right I don't need all those other things here， but I want SSH login。

 I'm going to tell my login name is this is my unique name here。You hit enter。

 it's going to give you the generic prompt， hey， don't do dumb things on the computers blah， blah。

 blah， bla， blah， I'm sure you read these terms of service that nobody ever reads。Honestly。

 I don't know what it says。 I've never bother reading it and the password prompt comes up and nothing happens。

So you can type all you want here and nothing will ever change， but it is still typing。

Which is really weird looking。 Like you don't even get like the the blank dots or anything like that。

 It just looks like nothing。So you type in your password and then if you did it right。

 you get the duo prompt， Nope， I did it wrong。There it goes。 And this says， okay。

 how do you want to do your two factor authentication， because thankfully we have that。

 which is really good security practice。 I'll do my do o push。

 You can do your code or whatever you want to do here for that。😊。

And should get logged in once it all works， it says， hey， look， there was a failed login attempt。

Some of these fun built in things here， last film login tells me when it was my last successful login was my previous class。

 we did the same thing but for Python。And this is my location here。

 So this little tillday character that's the shift accent in the top left right underneath your numbers is essentially like your home section here right。

 This is where all of our files are and this is your account right your username So we're logged in so in UniX。

There's a bunch of commands that you can run。Way back from the days before computers had mice。

All we had was the terminal here。 We had a window and we had a keyboard so we could type in things。

 There was nothing to click on， nothing to do here。 I am that old。 I remember that。

 my first computer was Dos。Sure， that's a fun story。So if you want to see what's in here。

 you say LS for list so it'll list out all of the contents of this directory。

 I've done a bunch of junk here， so there's a bunch of things out here already right yours probably doesn't have a whole lot。

 You should have a private and public folder you can put things out in your public folder and you can put things out in your private actually you guys might not have the public I don't remember if that's faculty only or not。

 but you have the private folder。And then you can see all your files to go into one of the directories we use the CD command so if I want to go into my CIS 200 directory I say CD for change directory based the name of the directory and now my current path here tilda slash Cs 200 so I can list out what I have here。

 I've got some files I already have some CPP files blue is a folder green is an executable that sort of thing so we can navigate around list files if you want to see the contents of a file for some reason someone decided that command is cat。

I don't know what it stands for。 We say cat Hello world。

 And if you just type a couple letters and hit tab， it will autocomplete for you。

 Like you don't have to type everything here， just tab will autocomplete。 And it says， oh， great。

 Here's my code。 right， It's a C P P file。 It's a C plus plus file。 Here's my code。

 You can write C plus plus code。By hand in UniX， if you hate yourself and we're going to do it once to say you've done it and then you get the joke about ViI being and carbal。

And then hopefully， won't never do it again， because it's just awful。 But you can， if you want to。

 So if you want to open a text editor， we have the VI text editor。 This is from ages ago as well。

 And it's actually really good if you know what you're doing。

 The problem is you have to know a whole lot of things。

Which makes it hard for beginners because there's a very high amount of information you need to know to get started。

 And for some reason， I still know all the not all the commands。 I know a lot of the commands。

 and I just can't get them out of my head。 But that's fine。 So we'll go practice。 So you say VI。

 And then you can tell the name of the file you want to make here。

 So we'll say how about example dot CPP。And now VI opens， so this is my editor here。

 I' make that full screen， so it's lovely here。Because we didn't have mice back then。

 the only way to tell the computer to do something was by typing。

And the problem with a text editor is sometimes you want to type text into your text editor and sometimes you want to tell the computer to do something。

Right and it's hard to do both at the same time。 So VI has two modes。

 it has command mode where you give it commands， and it has edit mode where you get to edit your text file。

 and you can switch back and forth between the two。Now， the edit mode is also known as insert mode。

 so if you remember insert you type I and it says hey， now you're in insert mode。

 now you can actually edit the contents of the file。

So now I can do things like I want to say using namespace。SDD include。L Io streamre。And in main。

So the curly braces here， you don't even get like the closing curly braces automatically for you。

 This is awful here we'll say see out。I hope this works。 And an end line。

And then I'll close my curly brace， at least it doesnt dent it for me。

 and it'll put the indentation back for me here。Well now what， I want to save my file， right？Well。

 to tell it to save the file， you have to get out of insert mode。

 And this is the big joke about how nobody knows how to exit Vim because you're in insert mode。

You have to hit the escape key to get out of insert mode knows the insert's gone。

 and then you have to remember what the command is to quit。So you can say colon Q for Quint。

This is Oto， no right sends last change。 Add exclamation point to override， says if you quit now。

 you're going to lose all your changes， dumbmy。 You didn't save the file。 There's no auto save。

Which is probably a good thing， you know， sometimes changing files when you don't mean to is unfortunate。

 So if you want to save the file， it's not S for save。 It's W for right。

 Col W will write the file to the disk。 right， This is long ago before you even have the terminology for save。

 It was writing files， right to disk and said， okay， it was successfully written。Great。

7 line 95 character， I forget what that all means here， a bunch of garbage there。

 Now I can call and Q quit。Right， and if I L S， now I have my example CPP。

 and I can go cap that if I want， say example CPP， and it looks。Like C plus plus code。

 like did' expect。 right， Now to compile it， there's a built in compiler here。 Actually。

 I don't know if it's built in。 It's， we have it。 It's installed。 It may or may not be built in。

 I don't actually know that much about Uni。 if you say G P， sorry， G plus plus。

I don't know why it's a G for compiler。 I'll have a cheat sheet for you。

 Don't worry for the lab that has all these commands here。 Please don't memorize any of it。

 It's not worth your brain power。 So GP， and what do we want to compile。

 We want to compile the example CP。Program。And now when I list here， I have A dot out。

 the default output for an executable when you use GPP or G++ is A dot out。That's horrible。 But sure。

 now， if I say  a do out。Oh， for me， I'm not found。 What is it here。嗯啊。Yeah。Isn't that run for me？

Splash， a that out， no。変 youた know。I reallyally thought that would have run here。



![](img/c0f058e449443410ad2f6fd63351f587_8.png)

Oh goodness。 Al right。 I gotta cheat and open up the live directions。

 And I was hoping I could remember it all。 And now I don't remember it all。

Here's the little cheat sheet for it here。Keep you here the file name， next excutable。Insert edit it。

Where's the run？I'm really confused now。I feel like I should have just run。



![](img/c0f058e449443410ad2f6fd63351f587_10.png)

呃，哦。

![](img/c0f058e449443410ad2f6fd63351f587_12.png)

No， it's not just a。let's just go it to run。

![](img/c0f058e449443410ad2f6fd63351f587_14.png)

怕呀。GEPP G plus plus。Let's see if the first hit works。Compfiled。Dot forward slash。

 not just the forward slash， not just the dot。 Okay， I had those two。

 but I't didn't put them together。 Dot forward slash a dot out。



![](img/c0f058e449443410ad2f6fd63351f587_16.png)

Hey here we go， all right， we Googled it and it worked。Again， Google things， it's okay。

 I'm only a little bit embarrassed， honestly not even that much because how would you remember that？

Okay。That  a out out。 If you don't like 8 out。 No， if you wantan to run a command again。

 you just hit up the up arrow remembers all your commands， which is nice。

 You don't have to type them all again。 So G plus plus example that CPP。

 I can say dash O for your output here。 Instead， please call it something else。 Let's say Thursday。

Now I list here， I have a Thursday executable， so dot forward slash Thursday， why not here。

 and it runs my program。 I get my output here。Super exciting。 You guys all look thrilled。

 You're You're looking forward to this， I'm sure。😊。

But then you can say you've opened Vim and you've successfully exited Vim and you didn't get stuck。

 So a little bit awkward， but it's okay we can work our way around。

 Now the other thing we need to do is move files around what if I don't want to leave executable here What if I want to put it somewhere else so I can list out and see what I have So I already have a folder called backup。

 let's make another folder here。 So to make a folder。

 it's MD IR for make directory or everything's our directories。

 they're not folders that's the Windows term and how dare ever use a Windows term。

' they directories MD IR for make directory and what do we want to call it today we'll call it I'll just call I already use Thursday here。

More backup。W not LS， I have more backup so I can move the file Now I don't recommend you start with move because if you screw something up。

 bad stuff happens。 it's easy to lose things。 I prefer copy to get started。

 So I would recommend you copy the file， then make sure you have it where you expect it to be and then go delete the original just one step to be a little bit safer because if you do the wrong thing。

 you blow stuff up here。 There's a joke here。 if you do RM。



![](img/c0f058e449443410ad2f6fd63351f587_18.png)

This one here yeah。So if you run this command。RM dash。R and F all together here。

 it deletes everything， not prompting you recursively from this directory on and down。

 So there's some jokes about how do you fix your computer， You go to your route and run RM D Rf。

Everything's gone。For some reason， people think it's funny to be a jerk online to people。

A lot of people don't know any better。Like， okay， so don't run the RM command unless you really know what you're removing here with RM。

 especially not recursively enforcing。 That's just a little bit dangerous here。

 But you can remove things if you're not careful。 So we wanted to go and move this file or copy the file and then go delete it here。

 So if I go into the more backup folder here， again， you don't have to type the whole thing。

 I'm going to use type ahead go back to where I was。



![](img/c0f058e449443410ad2f6fd63351f587_20.png)

C more， just type a couple letters and hit tab。 It will all complete for you。 and I can list out。

 There's nothing in here right now。 It's empty。 Okay。

 so I'm happy So to go up a folder for some reason that or up a directory。

 it's dot dot C space dot dot will take you up a directory So I want to copy。

 So C P for copy because， of course， we don't use all of the letters here because that would be way too hard here。

 C P， I want to copy my Thursday to。 So here's the original。

 And then where do you want to move it to。 I want to move it to the more back up。😊，Slash Thursday。

If I list here， I still have my Thursday file， it should still work for me here。

 But if I change directory into my more backup folder and list now， I have a Thursday executable。

 I've successfully copied it， and I can make sure it runs， right， Thursday， it runs。

 seems pretty good。 So I'll go back up a folder。 Now I can remove my Thursday executable from here with RM for remove and it's gone。

 So again， copying it just feels a little safer than trying to just move it。 You can move。

 There's a move command is just Mv for remove， source to destination。

 But until you're really familiar with the command prompt or the shell or bash or whatever you want to call this here。

😊，It doesn't really hurt to copy and then remove， that's all so you can move things around。



![](img/c0f058e449443410ad2f6fd63351f587_22.png)

So for the lab exercise we'll do a couple of those right you'll make directories。

 the PWD command is not your password， that's the print working directory here PWD。

 it just shows the full path to where you are so if you still care to we could go up and up a little bit more here。



![](img/c0f058e449443410ad2f6fd63351f587_24.png)

![](img/c0f058e449443410ad2f6fd63351f587_25.png)

Home E， and if I list here， these are all the E username here at Umiish。

Now I'm not going to have access to their folders here like at N O。Permission denied， right。

 That's all set up in unit。 You have certain permissions for certain things。

 but I can go see that there's a directory named that。 Look at all the Ericrics out there。

 So a lot of other Ericrics out there。 Oh my goodness。Holy cow， I knew Eric was popular。

 like I always went to school with like at least three other Erics， but man。

Although Eric of theade doesn't count， they're no good。All right， anyway。

 so I'll go back to my folder or I can CDd back to my till day to the home directory and we can jump right there anytime you want。

 which is a nice little shortcut see。200。Right， and I can move around and navigate。

 So we'll see where we are。 Let's see for the lab exercise。

 you can also use additional commands to get more information about what you're listing with A and L。

 so you can like list dash A or list dash L or list dash A and L altogether together。

 any sort of the commands here。 And again， if you're not sure。



![](img/c0f058e449443410ad2f6fd63351f587_27.png)

Oh， A S dash dash help， of course， not a question mark。

 These are all the different things you can give L S。

The dash dash help usually tells you more information about it here。 You can change the color， sure。

That sounds like something fun I would want to do all the time lots of cool things we can do with these here as we go。

 but we're only kind of scratch the surface if this sort of thing is interesting to you go grab the recommended book and play around with it。

 it can be a lot of fun。

![](img/c0f058e449443410ad2f6fd63351f587_29.png)

All right， so we'll make our hellello world program so you can transfer files so there's a tool called win SCP that we can use it should be installed on the college computers。

On Mac， there's a different tool that's not win S P because this is the Windows tool。

 And I have to remember what it is。 I'll look it up for Tuesdayca I can't remember off the top of my head。

 I've not had enough coffee today。 For some reason。

 someone thought in 930 in the morning class sounded like a good idea。 And I was like。

 sure I'll teach that because I'm stupid So I'm really tired。So we'll transfer files ourselves。

 we can go and do that and we can build them if we want。

 this is much easier to build it in visual Studio or expo whatever your development environment is and then move it over。

 right。Writing stuff in them is horrible。 There's like a guy on Twitch who streamss like the prime again or primiggen。

 I forget how he pronounces his name here。 He uses V all the time。

 and he is ridiculously fast with it。 It's got a bunch of cool bells and whistles and advanced features that I just don't understand because I've never spent that much time working in it here。

 It's got cool find and replace。 It's got like pattern matching sort of thing you can do some cool things。

 He develops in it directly。 And I。I don't think it's worth it， it just sounds horrible。

 but he's a much better developer than I am so you know go for it。

So we'll do that we'll use we're not going to use Pco I that didn't work last time we're going to use VI to go and do it here。

 we'll move our files， try to practice moving them here。

 you can rename things with move So there's no direct rename command the move command will rename I want to move it from here to here from this name to this name essentially how you rename things and then copying source files around and moving around here taking some screenshots and then it's got your little cheat sheet of these are just some different commands that you can use here to go do things here。

To remove a directory， RM directory， IMDR， which is nice and then a little hint for VI when you're using VI。

 some different commands you can do for your different modes， this is again， a little awkward。

We'll play with it once and have a little bit of fun with it。



![](img/c0f058e449443410ad2f6fd63351f587_31.png)

嗯。啊some。I think we got through that then。Cool。And we do the Github lab。

 We don't actually have too much else this week。Should we start on objects and classes？We start。

 we got some time， right， We， we gonna intro the topic here。 Alright， let's go and do this。

 So I'll build out a little example。 we'll practice right。

 because you all have done objects and classes last time。

 you just probably didn't get very deep into it。 Is that that fair to say， Okay， cool。

 So find your visual studio。

![](img/c0f058e449443410ad2f6fd63351f587_33.png)

お。All right， and I'll make a new project， I'm going to put that project in my repository。

 so I want a console app here。Not in my source repos folder， right。

 I want to go pick my CIS 200 folder here。So that Git can track it if you put it in the folder where Git is watching。

 Git can see it。If you don't put it in that folder， Git doesn't see it。Right。

So clone your repository， put stuff in that folderer。 Life will be good。

 and we'll call this one week1 O O P。All right， I mean if we don't need most of this garbage here。

 that's fine， I like the namespace。Standard， awesome， and I can get rid of the standard bit here。All。

 and I like end lines。 I don't know， rather than the back session ends。

 I got attached to those for some reason here， and we're supposed to return0 I the end Army probably doesn't actually matter。

 but I was like doing that。As a function says it returns something here。

 it's supposed to return an int。So it feels like you probably should。All right。

 when you built classes。Did you use H files？Some of you， all of you or just some of you。Did not。

 you did， you did。Do you know what an H file is if you didn't？Okay， good。

 you just didn't bother it okay， that's fine。I have a bad habit。

Of using H files and putting all the code in there because it makes my life easier for the stuff we're doing。

I admit it's bad。But just roll with it okay， is is that okay。

 I can give you that warning because when we start testing our code。

 it makes testing a whole lot easier， the right way to do it means you have to go click 15 more things And when I make 30 people click 15 things。

 that's like 450 things that happen and there's a good chance some of those go wrong and then I get 20 questions。

And I'm just lazy， I don't want 20 questions， so we're going to do the easy thing and just admit that it's bad。

Okay。Later on， we can learn the right way when someone else can answer your questions and not me。

 Okay， so I'm going to go add a header file， So we're going to add a new file here。

 It is a header file and let's call this one。 let's make a class for Powerball ticket right。



![](img/c0f058e449443410ad2f6fd63351f587_35.png)

![](img/c0f058e449443410ad2f6fd63351f587_36.png)

Power voltage。So a class Powerball ticket。We have our not a coal inside of that's Python。

 we have a private section and we have a public section。

So when we think about object related programming。It's really just a tool for us to use。

 You don't have to use object or into programming to solve problems。

 What it lets us do is talk about things in a way that's a little bit more natural because we like objects。

 I like chairs。 I like desks。 When I say desk。 You have a picture of a desk in your mind。

 And I can tell you things about the desk， right， It's attributes。 This one has metal legs。

 This one has wooden legs。 This one has a foldable top。 This one has whatever。

 there's different instances of desk that we can build from that desk blueprint。 right。

 Our class is the blueprint。 we create instances of that class to make objects。😊。

Everyone is bored of this。 That's perfect。 Good。 hopefully that was not new information。

 So our attributes， right， our private variables here are our attributes。

 things that each one of these things should have in common。 What do they have。

 So for a powerball ticket， we're going have a bunch of numbers， right。

 and I like vectors because vectors are easy， So we're going to include vector。😊。

So I'm going to say we have a private vector of type integer here for our numbers。

Does that make my life use？Fectctor。I didn't do the namespace， using namespace。I that okay， good。

 I was afraid that wasn't going to work and that was going to be sad。

So well have a vector of integers called numbers。So I can store some numbers。

RightThat's really the only thing I need to know as a parable ticket or what my numbers are right You got five numbers。

 one to 69 for the white numbers， and then you got one number， one to 26 for the red numbers。

 Don't keep that in your head。 I do this a lot because I like to complain about the lottery So I happened to have that at the top of my head。

 Just go Google it。 It's not that hard I promise。Okay， so our class for Powerball Ticket。

 we've got our numbers。Now we want to be able to make instances of Powerball ticket。

That sometimes when people play the lottery， they like to pick their numbers because they think they have lucky numbers。

Go ask your math profit if any numbers are actually lucky。Right， actually。

It may or may not be true because the weird theoretical math is just nuts。

 but in general statistically there are no lucky numbers， right that sort of thing。Sure。

 so you can pick your numbers or we can generate random numbers。

 so we might need two different constructors， right。

 one that lets you pick numbers and one that generates them for you。

 so we can write two different functions here for Powerball ticket。

 one that doesn't take any arguments and one that takes some arguments。 Powerball ticket。

 given a vector of type int。For numbers。Numbers， there we go。Okay so both of these。

 a construct's job is to give values to its attributes。That's all the instructor is supposed to do。

 right， So if we're going to make them randomly， when we need to do some random stuff here。

 And goodness， this is that it's built in。 I don't have to include anything for random。

 I really don't remember right now。It's builtilt in RA， right I is Rand。Not getting enough help here。

 No， I can't disease Rand。I say Rand。I think it's built okay， we'll find out， we'll find out。

If you gave me numbers， this is nice and easy now what I don't want to do is to have two variables pointed at the same location I don't want my variable for numbers to be pointed at your variable for numbers we're not passing it by reference。

 so we should be okay。We passed things by reference that's faster and easier。

 what I really want is a copy of your numbers。So we should be in pretty good shape to say， now。

 remember， I have this attribute called numbers， and I have my argument called numbers。

 My parameter called numbers here， right， So I can't say numbers equals numbers because C plus is going to get confused。

 me like， oh， yeah， this is the same thing， right， They're all highlighted。

 That's all the same thing， right， So I need my this。Numbers。This instance is attribute of numbers。

 you've done the this。Okay， so this numbers is the numbers。 Great， We should be in good shape here。

 Now， we probably should， you know， we'll say to do make sure。These are valid， right？

If you pick bad numbers， I'm just going to let you pick bad numbers because I don't care。

If you pick 127 is one of your numbers and it's supposed to be 1 to 69。

 I'll let you throw your money away。 The actual powerball probably doesn't do that。RightBut again。

 we're just going be a little bit lazy right now， so we'll save it as a to do。

 We'll leave yourself a note and maybe someday somebody will look at this code and be like， oh yeah。

 we should fix that that's the problem with comments right you leave a comment in here to do and then you never do and it's always a to do。

 but that's okay。So we'll have some numbers， so for random numbers， then right we need to。

Make our vector。Add a bunch of stuff to it right so right now it's empty。

 so we need to go add some numbers to it with powerball， it's done in combination， not permutation。

 so we can't have repeats。It gets to be the fun thing here。

If we generate a random number and we already have that random number。

We have to generate a new random number。Right， so it gets to be a little bit awkward for us to do that。

 but it's okay。 So we want to say while， how about the numbers dot or is it。

SWell the size of numbers is less than five。 we want to keep on going。

So because I want to get five white numbers。With no repeats。

 the sixth number can repeat because it comes out of a different bucket。 right。

 All the white5 white balls come out of one bucket。

 The red ball comes out of a different bucket of red balls。 It's different。

 So as long as we have less than five numbers， let's keep on going。

 Let's generate a random number and make sure it's good。Right。

 so we'll have a random in for random number。Is going to be RA and then what do we do。

 we multiply it by 69， add one to it， so we actually get one to 69。

 otherwise RA times something is 0 up to but not including that number。

 Is that right R is from zero up to but never one。Do think so？IDoes' it not give me any help here。

 That's okay so。I'm pretty sure this is the number one to 69。

 We'll find out and now we need to see if we already have it。

 then so four and now we can do one of our enhanced four loops if we want， right。

 so for int number and numbers。Or you could do this by index if you liked， either one is fine here。

If my random number。Random number is equal to the number。呃。Need parentheses here， right， not colon。

 sorry， I was just doing Python here。 We use colons。 If the random number is the number。

 let's just continue continue。Can you。Let's just go back to the Y loop。 Keep on going。 right。

 You found a match。 S， just bail out。 If we get through all of our numbers here and we haven't continued。

 and we haven't broke here， then I can take my numbers， and I can push back the random number。

let's go add that random number that part makes sense， so if there's a repeat， skip it。

 go back otherwise if we checked all of them there were no repeats let's go ahead and push it back。

 add it to the vector， right？And I like vectors like this because it just makes my life easier if I did an array of size 5。

 I'd have to remember which ones I gave numbers or might have to set zero for some numbers and ignore the ones that are zeros。

 and it's just a bunch of nonsense。 technicalnly vectors are a little slower。I don't care。

 right They just make my life easier。 And again， I have the luxury of not really caring that they're that much slower because it's like tiny。

 tiny bit slower and we're not going to do anything 10 million times。So nobody cares that its slower。

But eventually we will'll spend time to look at， yeah， you got a question。Yeah，Mice what？Set Rand。

S round。What is S Rand， oh with the seed？So I don't want to seed it the random value。

 So if you see it， remember you'll get the exact same sequence every time。 If we don't see it。

 it should be based off of our clock time， right？ so I want it to be pseudoran。

 So every time I hit run， it looks different。I think that's right。

 It's been a little while since it is random and no one's arguing with me。

 so I think we're probably okay。right so we should get a bunch of numbers here。

 then once we're done here， we'll do one last random number here。

 we'll push back another random number，  one to 26 here。Wush back， ran a number times 26 because。

There's only 26 of the red numbers here for some reason。Semicolon， great。

 so with the no argument constructor， default constructor。

We get random numbers with a parameterized constructor， constructed with parameters with arguments。

 we just take their numbers。 Again， we probably should check them at some point。

 but I don't care to right now。 Is that fair。Now what we want to do is give someone access to see these values。

We generate a bunch of numbers， but no one can get them because it's my private attribute right now and they please don't make things public。

 that's just a bad habit， it's nasty right。So we need a public function right that returns a vector of type end called Gi numbers。

And we can just return my this numbers。 Actually， we don't even need this， right。

 we just return numbers。This should be fine because we're not dealing with references。Right。

We should be giving them back a copy， essentially， so no one can go change it on us。

 You've got to be a little bit careful when you're dealing with these things。 I think this is safe。

They shouldn' be able to go change it and keep it changed in us。

 We just want to make sure they don't change our numbers on us because once you buy a lottery ticket。

 if you can go change the numbers after the fact， we've done a bad thing。Or maybe a good thing。

 if you're the one playing， you won't work for the State Lotery Commission very long ago。Okay。

 so we can get the numbers back out here， and then maybe if we want to。

 we can add a way to make this printable。 just it's a nice。

 helpful thing that a class probably knows how to do for itself is represent itself as a string。

 You might even need to print in general， I'm in the school of thought that a class should never。

 ever， ever touch C in and C out。Because then it's not portable。

 If your class is tied to C in and see out， it will only ever be a console application。

But if my class is so amazing and good and wonderful and reusable。

 which is sort of the dream of object idea programming。

 we're going to write code once and just reuse it forever because it was so good that， hey。

 I want to turn this into a web application or a mobile application or something else here。

 I can't because I've tied it to see it and see out。Right， so we don't want to do that。

 So if you want to represent yourself as a string， just return the string。

Whoever is using your class then can choose what to do with that string within put it on a website。

 put it in a mobile app， put it on your desktop program， whatever。 right， So we're just going to say。

 hey， this is a string of。I don't know's like get string or， I don't even there's a good name。

 two string， right， isnn't it two string， I think it's two string。Do have to include string， really？

Foood drink， that's so obnoxious。Okay， sure， it's all return straight so to get。

A powerwall ticket as a string。 I just want to put a bunch of numbers together with a face there。

 right， so we can make a， I don't know， string to return。Starts off as blank here。

And then four in number in numbers。We'll take our two return。

And we're going tocateate to it here the number。Plus， the space here。

 wish you got a bunch of those back， we'll have an extra space at the end that I don't really care。

 and then we'll return the to return when we're done。I think that works really to all the cons and。

同是面。I think it does。I can never remember until it actually breaks up me here。Let's give it a try。

 so hopefully that puts them all together here。Now in my source file。

 I can go and do something with it here right so I can go and include。My powerball ticket。

Ourer ball ticket。Again， because I put it on the H file and I don't have a separate implementation file。

It's essentially getting copy pasted in here every single time。

 which means it has to be compiled every single time。

 which is a bad thing when you have hundreds and hundreds and hundreds of files。

None of us have hundreds of files for our classes， right we're not going to do anything that large。

Maybe your senior year for your senior design project。

 youll list something that large where it actually matters。But for our purposes。

 I don't care that it gets copy pasted and I have to compile for an extra half a second， right？Again。

 I'm lazy， it's okay， I'll live with that。So if want to make a Powerball ticket then， right。

 let's say my ticket is our Powerball ticket。Har well take ticket。

And that should call the default constructor， Or if I want to make a ticket that I give it a bunch of numbers because we want to。

 let's see out the ticket dot2 string here， make sure it actually does a C out here for a random ticket。

 or maybe I can make So I need a vector of type int。

 so I I don't have to include vector because when I include a Powerball ticket H in included vector for me。

 which is kind of fun。 it's essentially copy pasted that code in here。

 that's one of the reasons why they say using namespace standard is bad because like you might get that pasted in from somewhere else and screw things up。

Just don't reuse the stuff in the standard name space。't don't change those names ever。

 and you should be fine。Anyway， so our vector vent for we'll call these lucky numbers right。

 how about that lucky numbers？Is and I think we can just put them right in in here。

 right it's like one， two， three， four， five，6。Wow， that formatted nicely， come on， does that。お。

And it'。Danced。Let here format document， C E， and then D still didn't do it， really control E D。

Usual it does all the spaces for you here。 so I don't have to do that， but I guess not。right。

 so we got lucky numbers， let's make another ticket here， we'll call this the lucky ticket。

 then I'm sorry Powerball ticket。Rball ticket， lucky ticket。And then in parentheses， we can give it。

The lucky numbers。Great， and then maybe want to see out the lucky ticket， lucky ticket。Two string。

And the deadline line。Okay， so if we did it right， it doesn't crash on us and we get two different powerwall tickets。

Oh goodness we did it wrong no。Violating re location where。

Can we break that Power we take it two string 41。To return。Oh， because I can't go concatenate。

Is that White's feeling here？Its not， it's not letting let me do the concatenation here。

Do I need to make a new string every time， Let's see， so two return equals。To return。Plus。Quote。Plus。

 the number。No。Oh， if to do the integer to string thing。

 maybe I have to do that here as it into string。In't that what it was or something？です。



![](img/c0f058e449443410ad2f6fd63351f587_38.png)

I can't remember C+ plus into the string。Otherwise。



![](img/c0f058e449443410ad2f6fd63351f587_40.png)

Okay， just two string， okay， my bad two string。To。String。Of the number。You can also try that。Okay。

 now it didn't crash on us， oh， but our numbers are bad oops。嗯。There's supposed to be modulus 26。

 not times 26， right？怎ay有修。I think it's modulus， that's right。 let's go back， let's go change that。

 No worries。 we'll fix it。 modulus 69。

![](img/c0f058e449443410ad2f6fd63351f587_42.png)

Because random is a big number， okay？Oh， the last one here， I got to fix that one to modulus 26。Hey。

 we get something of that looks like a par ticket。That wasn't too bad right right Well now what do we want to do with Powerball ticket。

 what else should a Powerball ticket be able to do， right。

 the functions here are the things you do it verbs。



![](img/c0f058e449443410ad2f6fd63351f587_44.png)

So something a Powerball ticket probably knows how to do is compare itself to the winning ticket and tell you how much money you lost。

Right， the more tickets you buy， the more you lose， because the lottery is a big scam。

 the state wouldn't offer it if they lost the money， right， It makes the state a lot of money。

 And then they put billboards up like， look how much money we gave to schools that they took from poor people who don't know any better。

 I worked with the lady whose retirement plan was the lottery。 She drove me crazy。

 She bought two tickets a day。 A morning ticket and an afternoon ticket。 It's like。

 you're like spending like 1200。 a year buying lottery tickets。 She said， really， that much money。

I just some people don't know how to do math， I guess， or something like that。

 and she still isn't one， you know， go figure。Sorry， I complained about the lottery a lot。

 the people who have money ask any rich person， they don't play the lottery。Literally。

 anybody who has money， they don't play。Because you just lose money， the more you play， right？

It's a bunch of nonsense， but if Michigan doesn't offer it then people drove to Ohio to play Ohio's lottery because they're so desperate to gamble。

And the Michigan's like， well， we're losing a lot of money， we could be making money off of it sure。

Okay， anyway， so we need to figure out how much money we won， right。

 so we can say like a get winnings function here。Now， to see how much money you won。

 you need to know what the winning ticket was。 So I need another Powerball ticket instance here。

 Powerball ticket instance， we'll call the winning ticket。So if you give me the winning ticket here。

 I'll compare myself to the winning ticket。

![](img/c0f058e449443410ad2f6fd63351f587_46.png)

And I'll tell you how much you want， so we can go to the Powerball website here。

And we can see how much you're going to win or lose， right？The odds of getting the jackpot 29221338。

 So you could buy all 29221338 tickets here。 if you could write down all the unique numbers and combinations here。

 because just buying that many random tickets doesn't actually guarantee you'll get all the different combinations here。

 you might end up getting a match of one of your own rather than getting a match of the winning ticket。

 And then when you win， you don't actually get all of the money。 If you want the money up front。

 you get like 60% of it。 Otherwise you get an annuity where you get paid for the next 40 years。

 a certain amount of money， And because of inflation。

 the value of that goes down every year after year after year after year。

 you're never winning that whole amount。 And then if someone else won， you get half of it。Hey。

 you get half the grand price。 You just blew $580 million to win half of a billion。

 Then you're going lose 40% of federal taxes， right， You just don't win。 Just don't play the lottery。

 please。 People are like， why doesn't Warren Buffett。

 just buy the Powerball tickets when it's 2 billion because Warren Buffett's not stupid。Like， okay。

 that's easy。Anyway， sorry。My apologies。 The prize is that you win。

 If you match all five white numbers and the red number， you win the grand prize。

 we can say it's a billion。 I don't care what you want to come up with。 It won't happen。

 You can match 5 white numbers to get a million just a palry million。 You know。

 shabby compared to the grand prize here，4 white numbers and the red number， $50000。

4 white or 3 white and a red is 100，3 white or two white and a red is 7。

 And then this last one here is kind of silly。 It doesn't matter if you match the white or not。

 It's still $4。 So just by matching a1 in 26。 you get $4。

Doesn't matter if you match the one weight or not。 right， It's kind of silly to even compare here。

 But technically， the odds are different here， and it's。嗯。

Like it's not just a one in 26 to get this one because it's a 1 in 26 and not a five out of 69 in combination。

Right， so it's like a little bit harder actually， to not whatever。 it's fine。

 So we got to go figure out how much we won。

![](img/c0f058e449443410ad2f6fd63351f587_48.png)

So to do that， I need to know how many white numbers matched， right。

 So I'll have a number of white matches。 starts off at 0， till know otherwise， right。

So to see how many white numbers match， again， we match in combination， not permutation。

 so the order doesn't matter here， we're going to say for， I don't know。

 my number in numbers numbers。And then I need to loop through and see if we're in the other one。

 right I there a quick， iss there a number in the vector， Is there like a contains。

 is there a contains function。

![](img/c0f058e449443410ad2f6fd63351f587_50.png)

Plus plus vector。Contains。Oh goodness。 that's awful。 That does not。No， yeah。

 I don't wantna have to find。 That sounds awful。 Okay， let's not bother with that。

 So we'll loop through our numbers。 And then for every number， our number。

 let's loop through their numbers and winning number。



![](img/c0f058e449443410ad2f6fd63351f587_52.png)

In the winning ticket dot。Winning。Ticket。Dot。Get numbers。

we'll go get their numbers out here and loop through all the theirs here。 If we have a match here。

 then we can take my white matches white。White matches plus plus grand one。Cool， we found a match。

 Let's keep on going。 Bing out of this loop gets to be a little bit ofoxious and really not super worth it。

 You we can continue， I guess， right。Once we find a match。

 stop looking at the rest of these ones here。 But like it's just going to jump into looking。

 So like break might work。To break out of this for loop， go into to the next one in their loop。Sure。

 we've saved a couple of comparisons here， why not， that's fine。When we're done with all of that。

 then now we need to see do we have a red match。 And really， that's just a booleing， right。

 So the red match red matches is。Oh， I mean， we don't even want all of our numbers actually because we don't want the sixth number。

 We don't want the powerball number shoots， we only want。嗯。A subset of them shoot。 Okay。

 we might need to go by integer。 Then。 That's unfortunate instead of the enhanced for loop。

 I'll say for int index0 index is less than now 5， becauseuse I know there's only five white numbers I want to care about here。

 I'll say index plus plus。And then the same for the winning number。Index， oh goodness。

 Win number index。 I will say， winning index。Z。Winning index is less than five。

Anying index plus plus， and will'll delete all this other stuff we have here。All right。

Think that'll probably work better。 Right Now we're only looking at the first five values here。

 but we didn't even check。 sorry。 So if my。Numbers。At my index， then is equal to the。Winning tickets。

 winning ticketsickets gi numbers。Dot app the Win index。Right， all of that。 If all of that is true。

 then I have a match， and I can break。There we go， that looks a little bit better。

 so this is getting a little long here。Is that part follow？Right， okay。

 and then we can check the red number here just with that sixth one here。

 So the red match is my numbers at 5， right， because there is no index 6。

5 is the sixth number is equal to the winning ticket。get numbers do app5 as well。

Now this is just a bulloleying， right this is either true or false。

I don't need to have a count of red matches because it's either 0 or1。

 That means it's just a booleing value。 So then I can say if now my white matches is equal to5。

And my red matches。Then I can return， we'll return a billion dollars， right， why not？

Do I not get underscores shoot， seas is dumb thousand0。Million billion。喂。Ts0。No。

 that's only 10 million。 I can't count 100 million。 there's a billion。 I think that's a billion。

Right。Now， if we're returning， remember our functions done， stops。 I don't need to say else if。

Because it can't get there if this was true， so I just need another if here。

 so now I can just check if white matches was five。Then we're going to return a million， one， two。

 three， one， two， three。We turn that nice， easy million here。Then I can say， hey。

 if my white matches was white matches。Come on， type ahead， white matches is four。

And the red matches。I'm going to return， was that 50，000？Right， for that one。

 then if that wasn't true， then if my white matches is 3， I'm sorry， if the white matches is 4。Or。

 and then white matches is equal to 3 and my red matches。 right， That one was， was that $100。



![](img/c0f058e449443410ad2f6fd63351f587_54.png)

I think I was 100， right？There's power here， yeah， $100 right with this one or this one， right？



![](img/c0f058e449443410ad2f6fd63351f587_56.png)

Then if that wasn't true， if my white matches is equal to3。

Or my white matches equals 2 and the red matches。 Then we return 7。 We won $7， right。

 And then the last case， we're going to win something。

 If now it doesn't matter if the white matches are not。 all we care if if the red matches， right。

 we return 4， you won $4。 If none of those were true， you won $0， Thanks for losing $2。

 given$2 to the state right。Sure， so we'll eventually get back what we want right with our get winnings function。

So we should be able to see then how much money we won。Here， so let's compare the two。

 So let's say here's our int for total spent。Is$2 and our int for total one then is equal to my。

I call it luck ticket。 Oh goodness。 That should be lucky。So if。

 if you've seen the refactor rename so you don't have to like type in a bunch of things if you're renaming stuff。

 you just right click， you can go rename or F2。If you rename it once here。

 it'll rename it everywhere because digital Studio is awesome like that。Don't do things by hand。

 use your tools。So the total one then will be my ticket。ge winnings。Given the winning ticket。Meaning。

I the lucky ticket。 Sorry， Luc ticket。Right。We'll see if the lucky ticket get one of any money and then we can see out。

嗯。You won。And then the total one。And probably an end line。So we'll see how much money we want。

Oh we want $0。 Are you surprised。Oh， dn。 Okay， well， let's try again。 Let's。

 maybe we should do this more， right， Maybe we should try it a bunch。

 So instead of just this regular ticket here， let'， let's scrap the lucky ticket for a second here。

 Let's say。Let's do This will be。 We'll call this one the winning ticket here， winning ticket。

 Then we'll just be a random one here， and we'll take that into string。

 And then instead of the lucky numbers， we'll comment that one out here。

 You don't need lucky tickets here。 Total spent is this。 How will we ask them。 See out。

 how many tickets do you want to buy。Tickets do you want to buy。

And then we'll get their value so then an int for tickets。For tickets。

And I can see in what they enter， see in for tickets here。

 and then how about a little four that we can say four into ticket。And zero。

Ticket is less than tickets。Take it plus plus。Let's go make a ticket。 So for every ticket you wanted。

 let's go make a ticket。 So my powerball ticket。New ticket or something， I don't know。

Then we're going to take our total one here。 Let's have our total one up here in for total  one starts off at $0 here。

 right， And then total spend actually is going be。Let's do this down here。

Is equal to our tickets times 2。 right， It's$2 a ticket。 We'll multiply that by2。

 So I've got however many tickets I want to buy times 2。

 Here's my total one for every ticket I wanted to buy。 Let's go make a new ticket。

 and then we'll take my total  one。Plus， equals the new ticket， new ticket。get winnings。

 give in the winning ticket。And then we throw the ticket away， we don't ever need to keep it， right？

So at the end here， we'll say how much you want， right， Maybe we have C out。Newspence。

And they will add the total spent。And line。And then we can add another C out here for。

Your net loss is because if you're winning money， your program is wrong， your total spent。I'm sorry。

 The total one。Minus the total spent。 so how much you won minus how much you spent is how much you lost here。

 let's you run， let's see。So let's say I wanted， oh， we forgot to see out our ticket， sorry。

 so we'll buy the ticket and then we can see out the new ticket two string。

Two string and an end line so we can see what the tickets are here， right？



![](img/c0f058e449443410ad2f6fd63351f587_58.png)

All right， so let's go buy 100 tickets， so there's a winning ticket， let's go buy 100 of them。

We want $12， nice， oh we only lost 188 darn。 should we try more， maybe if we buy more。

 we'll do better， right it's got to work。Let's try to go。So let's buy how about。100，000 tickets。

The slow part here is the output right if we didn't print， if we didn't see out these。

 it'd go a whole lot faster， I'll just skip that， right， let's kill it。



![](img/c0f058e449443410ad2f6fd63351f587_60.png)

Yes， I wanted to stop。 Thank you。 so we'll just skip this C out here。



![](img/c0f058e449443410ad2f6fd63351f587_62.png)

Let's try it again now， so let's see 100，000 tickets。It should just take a few seconds， there we go。

 nice， oh we won $20，000， Oh， we're $171，000 in the hole。

Don't tell war about it to bi lottery tickets。 That's done。 Okay， that makes sense。

 it's not formatted nicely。 we could do some cool stuff with formating。

 I'm assuming you did that already。 and I don't need to show you again。

I don't want you to waste your time trying to format stuff prettily with the set precisions and set formats and all that nonsense。

 we could go Google it。Right。Should we Google it， do you want it to look pretty？



![](img/c0f058e449443410ad2f6fd63351f587_64.png)

Okay， sure。 So you know， let's go ask the chat bot because I'm feeling lazy。 U M GPT。嗯。

How do you make output in C++？Have digit separators。And no decimals。



![](img/c0f058e449443410ad2f6fd63351f587_66.png)

Something like that， right？ Why not？ And if we're going to use the tool。

 we're going to cite our source because this is academia here。 So when we see out here。

 I'll say used UMGP， my prompt was。Was this。

![](img/c0f058e449443410ad2f6fd63351f587_68.png)

は。If you use another tool， just tell me what it was， that's perfectly fine here。All right。

 so we need to imute what？What nonsense is this？Look， I know the Iomanip locale。Oh。

 because some people used not the comma， right， is it in Europe they use periods instead of commas？

Wow， that would be confusing， feel like we'll just go with commas， right， can we do it？嗯。没有呢。

Do groupings， we have to do groupings， right？Do groupings。This looks awful。Fixed set precision。

That's fine。Customs we don't need that we called the thousand separator。Yeah， that's what we want。

 right？Oh man， this just looks ugly。 We do it with。Thousand separator。Hello。Use the。



![](img/c0f058e449443410ad2f6fd63351f587_70.png)

And then I'll add them to prompts， right I'll say， hey， I additionally added here prompts。



![](img/c0f058e449443410ad2f6fd63351f587_72.png)

Let's see if we got anything better because that looked like garbage。All right。

 here we go using the format library。Do have to go install the format library from GitHub。啊。

Standard format。Yeah， standard format。To format L。Loale。Sure， why not let's try that。



![](img/c0f058e449443410ad2f6fd63351f587_74.png)

So let's go grab these formats here。It includes format here。



![](img/c0f058e449443410ad2f6fd63351f587_76.png)

And then let's grab these ones。

![](img/c0f058e449443410ad2f6fd63351f587_78.png)

Drop these in here。So we've got the locales format。Do we include format include format。

 Do we not have C++ 20？Was it really this hard to do。

 I feel like it was much easier before in Zy bookss。

 I swear it was easier in Zy bookss to do digit separators。No。I'm just giving up， I don't care。

 it's not worth it， just scrap it。We'll just say it doesn't work。后 right。I don't know。

 it's not worth our time。 It's all right， we can figure it out later if we care to。Sa said， okay。

 you don't want to watch me Google a bunch more stuff。Right。So it works。

And we have a class right So we start talking about classes and objects。

 They protect their attributes。 They maintain the integrity。 They don't let people change them。

 when they shouldn't be changing them。 They package them all up into one nice little detail。

 So we have this idea of encapsulation， abstraction。 We didn't get to polymorphism yet。

 We'll get to that next week。 We start talking about treating objects as as a given type。

 And that's lots of fun using pointers and polymorphism。 Lots of good stuff here。 Very exciting。😊。

Thats sound good？All right， awesome， what don we call it today。

 we'll come back on Tuesday some more fun。

![](img/c0f058e449443410ad2f6fd63351f587_80.png)

Thanks， folks。Thank you。