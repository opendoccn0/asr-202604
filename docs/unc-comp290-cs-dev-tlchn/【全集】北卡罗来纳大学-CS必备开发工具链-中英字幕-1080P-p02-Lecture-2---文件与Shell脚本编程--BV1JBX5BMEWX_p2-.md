# 【全集】北卡罗来纳大学-CS必备开发工具链-中英字幕-1080P-p02-Lecture-2---文件与Shell脚本编程--BV1JBX5BMEWX_p2-

こういう意ージで。All right everyone， we can get started now thank you for waiting but a slight delay because one of our mics is not working but I'm going to try and talk a little bit louder so hopefully all of you in the back are still able to hear me。

Welcome to the second lecture of Comp 290 essential tools for computer science Today we are going to be talking a little bit about files as well as something called cell scripts which we'll be talking about today first off though we'll get started with some announcements so as we talked about last time with the attendance checks how there is a blue exclamation point at the top any announcement slides will have the purple one so if you're ever trying to look back at previous slides and you're trying to see any announcements they should be marked like so so to get started as you saw in the canvas announcement。

 the first exercise is0 one we move the dueday back by one day so it's now instead of being due this morning it's now due on Thursday we looked on great scope and progress seems to be pretty good so far however。

 if there are any issues getting set up or if you have any questions on any of the any of those things there are two resources which we think will hopefully help to get those problems solved the first one is。

new Canvas discussion forum so if you go to Canvas on the left hand toolbar。

 there should be a button that says discussion， if you press on that you should see a in fact I might as well I can probably pull it up here so if I go to Cans。

And。Log in， you go to comp 290。You'll see discussions here on the side and you should see this pin discussion here。

 a01 technical I debug center， so if you have any technical issues getting set up with Docker or getting anything loaded we included some steps to to I guess complete when when you're filling out one of these posts。

 one is a screenshot， one is type of computer， this is very important for us to be able to debug because there are differences between Mac and Windows。

And all of this here， if you post it， we are monitoring this and we get alerts when people post here。

 so we'll hopefully try and respond as soon as possible。

 you can see we had one anonymous person here already asking a question。

 I think Noah replied to that yesterday。In addition to that。

 we will also have office hours after class until 430 pm in SN136 so if you haven't seen that room before。

 if you go one floor up from here and you go through there's two doors on either side of the stairs I guess that would be like stairs on this side and stairs on that side if you go up go through the stairs。

 there's a center hallway and if you've been to the CSX before that is it's a newly renovated hallway with a bunch of co-working rooms and office hours are held there for a lot of classes our office hours will be in there so you can find me there in SN136 and no one will probably be there for a while too and we'll be happy to go over anything including questions on the assignment as well as any setup issues if you are still having those。

In addition， I think NAA has said it to where in the first assignment you're able to resubmit your answers so you'll have live feedback。

 it'll say that it's incorrect and you can try again we'll be doing that in this first assignment as well as some of the other ones that are like this because grade scopepe is I mean slightly picky sometimes and how you type stuff in whether that be capitalization or different things so we have that there so you can continue to resubmit until you get them correct。

In addition， by show of hands did anyone attend the Hello CS event yesterday great great that is a very very good participation so great job there。

 as you probably saw there are a lot of different organizations and a lot of different resources on in our department that you can get involved in we will be talking more about events kind of throughout the semester and you can also access a list of events over here on the CSsxel。

unc。edu/events page， so if you'd like to get involved with different organizations feel free to check that out。

😊，Now we also have two announcements from student organizations。

 the first one is the Carolina Data Challenge and we'll be sending this out。

 I guess the slides will be posted so you'll be able to access this the Carolina data challenge is UNC's data science hackathon and it will be hosted from September 28th to 29th in Cson Hall it is open to all skillki levels and it's definitely a great way to get involved with data science and if you'd like to register you can scan this QR code here and the link will be provided afterwards。

All right。I will now also hand it over to AI， the AI at UNC to also make a quick announcement。



![](img/6a3cd1a63504a284909fce593825e416_1.png)

hi guys， my name is Ryan， excuse my outfit， I just came back from my outfit。

 but basically I'm here to just promote you know AI at UNC so it just stands for artificial intelligence at UNC and basically it's a club focused around you know teaching and kind of just continuing learning in artificial intelligence and machine learning and stuff so it's very it's very handson and I would say we have a lot of events where it's geared towards like getting industry experience or anything along the lines of like maybe you don't have you're not proficient and this specific thing you know you can come to the workshops and there's a lot of student teams and self working on new projects and all these you know crazy profound things and so it's like it's definitely something to look into and I would say you we have two tracks it's basically we have like a primary track that's based around people that already know how to code and have prior coding experience and you join that。

Track just to integrate into a team or build a team where at the end of the year。

 we have this final event where we show off to you companies like you Deloitte or you know IBM or whoever we can find you know I think currently we're talking to Fidelli and Deloitte about it。

 but it's just just you an end of the year event where you get to show off this cool project you've made with your friends or whoever involving AI and so that's kind of the core of this club is just you know finding individuals that have like very similar interest to you and yeah。

 and so basically I just wanted to highlight two projects that we worked with or we worked on last year it's one is you pronounce it sleigh it's just it's a systems literature analysis engine and so basically we're working with the school public health and we were just creating a model that was able to read。

you know， all kinds of you know， literature and reports and academic journals just to help with。

 you know， health individuals to create you know， it just automates the decision process and all those kinds of things and so I think yeah there was over the summer some of our members even got an offer to work。

For you know $25 an hour so it's like you know you can even get you know money for it but basically yeah that's a really cool you know project that we had and then another cool project like this Jetson drone project that it's basically we created a model that we implemented into a drone to detect wildfires and so it's just very cool and there's very。

 you know it's very expansive you know。Discipline， AI just。

 you know you could really apply anything to it and so that's really what I'm here to show。

And so you know these are the QR codes or whatever you guys。

 you know if you feel free to scan those in case you guys want to join。

 I'd say we have an interest meeting coming up September 6。

 and Cson you know but basically it's just you know it's a really cool club and I would recommend joining I'm the treasurer so obviously maybe some bias there。

 but overall it's really cool I think no matter where you come from。

 maybe you're not even a CS major or anything you could really get involved in all these kinds of things and it's just great to you know put on your resume put on。

Just get that experience just so you can talk about it so yeah。Thank you， yes， thank you。

 round of applause to the。A great thing， as you've noticed。

 there are many of your classmates as well are leaders in some of these student organizations or members。

 so I recommend checking out both of these and also any of the other organizations to get involved。



![](img/6a3cd1a63504a284909fce593825e416_3.png)

All right， so a quick overview of some of the things that we talked about last week because I know unlike a traditional class where you have more regular classes either every Tuesday。

 Thursday or Monday， Wednesday， Friday， we have a week in between all of our content so you may begin to forget some of the things that we covered and I wanted to just include this bullet point here of opening the shell and talking about the CLI and what how to access the CI。

 what it is， how to run certain programs for example。

 we ran like date and echo and speedD and LS file paths with absolute and relative paths。

 using different commands to navigate around the files in your computer。

 this is also something you did quite a bit in the first assignment。

 as well as briefly environment variables and how we can store information in our terminals so that we can access it later。

And wanted to open it up to see if anyone had any conceptual questions based on any of the content from last week or maybe from the assignment。

If it pertains to these things。All right， good。Perfect， if you have any other questions。

 of course you can come to see us in office hours as well。All right。

 so the first thing that I wanted to review a little bit here is with terminology because something that you may have noticed in the last lecture and also in kind of the assignment。

 we use this term directory， so we use this term directory here， whoops。Diirrectory。

There we go and directory is a term that we use that is often analogous to what you call folders when you're working with your computer inside of a file Exper。

 and so directories specifically allow us to organize our files in ways that make it easier for us to us to work with as users of the device。

😡，And of course， it's also important to remember that directories can contain other directories so you can have folders within folders as you saw in last week。

 as well as other files。And so this is a very important thing。

 just to terminology wise as you may see folders and directories interchanged as you begin to move through other CS classes we'll be using direct the term directory more and more。

 so that's something to just keep in mind and to not be confused by there。😡，In addition。

 files can have unique what we call file extensions that describe the type of file that you're working with right so we also saw this a little bit in the previous in the previous lecture and you're probably seeing this many times as you're working on your computer for example。

 a text file might have the extension I might have the extension dot TxT sorry for some reason this I'm going to not use this right now because it's where I'm writing it's like moving it's writing it far lower than where I'm actually writing itT so I'm going to just。

😡，嗯。😊，Ignore that， but TxT is for text files if you're using PowerPoints， it might be， for example。

 dot PPTX or if you're working with word DOCX right and so it's very important to just keep in mind that all files have a unique type and a unique file extension which defines the type of file that you are working with。

😡，And we can see this as well in your file Explorer。

 and when you print out files in your your terminal。

 we'll see that we begin seeing these file extensions as well。😡，And of course。

 as we talked about before， files have a unique absolute path that describe its location。

 and we will be using these as well to identify where files are located。

Does anyone have any questions here？😡，All right。Xi。Great。Now。

 one thing that we're about to jump into our terminal and you'll notice is that when we type in LS。

 so I'm actually going to go back to a terminal here。

 and remember that if I were to just type in LS into my terminal。

 you'll see that it lists out a bunch of a bunch of the files that are currently inside of the folder that I'm in。

Now， just a bit of a quick check here。What command would I need to run in order to access what folder I'm currently in or where I currently am？

Does you know， yes。Exactly， yes， I think everyone said correctly。 Yes， PwD right。

 This prints the working directory where my terminal is currently located。

 So you can see that when I type PwD， I'm in the users folder and then in the Aja andcha folder。

 And when I typed in Ls， these are all of the files that are located inside of。😊。

Inside of this folder， sorry， this is all files and other directories that are inside of this folder here。

Now。One of the things that we may have shown in the diagram last time where these things called flags they we can add to our commands and when we add flags。

 we are essentially turning on certain options where you can almost think of this as either a light switch are kind of enabling some additional options here and for the LS command。

 there is a cool flag called dashL and what this does is it prints out a long description of all of the files in my current working directory。

😡，So you'll notice that LS just prints out all the names of my files。

 but if I were to type LS L and press enter。You'll see that there's a lot of extra information here about these directories and about these files that you wouldn't normally see。

😡，And this is a little bit， you know， this may look a little bit cluttered and a bit hard to see。

 so we tried to summarize this here in this slide with a sample print out。

So the thing that you'll probably recognize the most is this piece right here。

 which is the file name， that's what you normally see when you print out just LS。😡。

There's additional information you can see is last to modified。

 so this is the last time the file was changed and that is shown on the left of the name。

So that's you know when you sort in in file in your file Exp and Windows or finder and Mac。

 they are sorting for these things like F modified and it may even show up on the side。

 it's kind of grayed out on the side， but in the terminal you can also see this if you type in this L5 there's also size of the file invite bytes some of this information here these two grayed out we're going to be skipping because it's kind of out of scope not really within our concern for this class。

 the owner of the file now you'll notice that these are likely in your own computer if you try running this anywhere。

 this will likely be your name， however if you're working on an external computer or computer that's shared amongst multiple people。

 this may be different the owner of the file may be different depending on what file is there and what other users have access to your computer。

And then the last piece here is a really interesting1 character long string。

lled and we labeled this here as file permissions and this describes what can actually be done to this file and who can actually perform certain actions on this file I'll hand over to Noah to talk a little bit more about this and yeah I think one point to also note here is the LS command if you're on Windows and following along will work but it actually displays a little differently from this so if you'd like to see basically what we're seeing if you have the Docker assignment open assignment one you can go into the shell there and also run LS dash shell and you'll get this。

So that matches this better than what you get from just power shell。There we go， Okay， so yeah。

 that 10 character code that Aj just spoke about can be broken down like this。 you see。

 first character here and then groups of three after that。

 And these are basically there's a there's this concept of file permissions， which is like。

We don't want anyone on our computer to just be able to do anything with any file， right。

 we need some level of security for these things， and especially if the file can do something a little more dangerous like。

You know， deleting other things， giving someone special access。 So you see it gets broken down here。

 we'll come back to this in a second into user permissions。

 group permissions and other user permissions。And each one here is literally represented by。

By a bit in memory and basically if it's set， we have a re permissionmission， a right permission。

 execute permission so if you think of anything you could do with the file， right？

When you see a file you can open it， which is reading it， you can write to it。

 if you save a word document， save a text file that's writing to it。

 and then there's this notion of execute permission which is like you know I want to run a program。

 a program is a file right so I want to see am I allowed to do that or not？

And so that's what each one of these sections represents。

 and then on the whole there's three different sections of those and so if we start right here we have user permission so the person who created the file。

 which in the previous example was aJ you saw the username right there。And this makes sense。

 they just created it so they have full read， write， and execute permissions。

And then we move to group permission。 So there's this notion also that。This isn't as important。

 but that users belong to groups， especially on Mac OS and like Linux。

 there's some analogous things and windows like that。

Really this so anyone who's in my group but is not the user。

 so maybe like a Jay's example when we were sharing a common computer。

 maybe Jay's the author of the file， he made it， but now I'm coming in to look at it so maybe I'm in his group。

So then this says okay I'm in his group， I can read it， I can't write to it though。

 but I can still execute it so that makes maybe let's say Jays making some new version of the LS command So he's got all this permission I just get to use it and execute it but I can't overrite it because that messed with a Jay stuff and then there's other user permissions so some third person comes on our computer we don't know who they are somehow theyve got access to our computer and so we say okay this person they can only read it。

 they don't get to do anything else with the file and even then sometimes you'll see other permissions where there's like nothing you don't get any permissions over the file。

So that's what that little sidebar represents and then you'll see this character right here。

 this just represents some special types of files so the main one is directory。

 there's a file and then there's a folder as you've heard before and we're calling them directories now and so you'll see that is just marked by ID if it's a file。

 you won't see anything there。Yeah， sorry I know there's a lot any questions about any specifics？

And also just to add two things here， of course， if as I think Noah may have already said this。

 but this piece here with these， you know there's three characters that are associated with each permission。

 if a file does not have a certain permission， there's just going to be a dash in its place。

 so for example， with the group permission， there's a dash here in the place of where the right permission would be。

 which means that the group can't write to the file。

Another thing I'll go back to this slide you can kind of now see a little bit when we look at this string。

 it's very easy to tell which are folders and which are which are directories and which are regular files because in this listing it's kind of hard to tell right we have four files here or four items in our list and we don't really know which are files in which are directories。

 but now with this file permission you can see these the D here and here indicating that my backend and frontend list items here。

 these are folders these are directories， but these two up here are files。Any questions there？

All right。So do need this one。Okay， so another cool feature which is which is something that you may have not seen actually up until this point just by using your computer on a day to day basis and maybe even in comp1 10 I'm not sure if they get into this is that your directories can also contain hidden files these are like ghosts which you don't actually see when you open your open your file Explorer but they are actually there and。

These these files， if you notice in this list in this list on this side here。

 we've highlighted we've highlighted in green some examples of hidden files and you'll notice that they are prefixed by a dot。

 So that's why they're often called dot files as well dot files and hidden files and if I kind of let me see can I zoom in Oh wow。

 that actually works surprised I'm surprised that let me do that anyway。

 So you can see here that for example， there is this item here that says dot to dev container and there's a dot in front of it。

 meaning that if I were to just open up my this particular folder in my file Explorr。

 I wouldn't actually see that folder。 but it's still there。

 And so why would we have certain files that are that exists on our computer and we can easily see them when we list out our our list of items here but are not necessarily。

😊，Not something that we see in our regular file Exper。

So we will actually we will take a minute with your row， so again。

 if you're on this side of the room， sorry， I think you two affinity pairs but everyone if you just want。

Caair up with your group and discuss why might we want files like this on our computer that we can't see。

 but that's still that are still there and maybe serving some sort of purpose。

And another thing is is that in order to see these files。

 you can try typing in a command on your computer and actually。Write this out here。

 I have to use my trackpad， unfortunately since the iPad isn't working too well。However。

 just like we added the L flag to get a long description by default。

 just like in a normal file Exper， when you open a folder。

 you don't see hidden files but if we add this a flag for all。

 then we will see all of our files including the ones that are hidden so I recommend trying going to some of your folders on your computer and try running running this command and also as you're exploring that might help you to think about this question here so they'll get five minutes for that then we'll circle back together and talk about it。

All right everyone let's circle back。For those of you on Mac。

 the commands that you RAM probably worked by default。

 on windows we noticed as we were walking around， there's some differences between the environments that people are in。

 and so some it's the capital H flag work， others that actually hides the hidden files。

So yes just to be safe if all the commands we show will work in the Docker container So the container youve cloned for assignment1 hopefully Al if you just go in there in the same way I say like go to the exact tab and type your commands in there you could do the same and follow along in class because that is it's a very similar environment to mac us so all the commands will work in there too even if you're on Windows and this should also be a very this will be this is a real- worldorl example of why Docker is such a good tool and we'll be talking about that next week actually so this is a prettycursor because a lot of the problems that we have especially between different version stuff can be solved using Docker and that's why if you're in comp1 right now you're probably going through the entire setup process for Docker because that is something which which has been added to avoid these issues amongst all of the students but does anyone have any thoughts on this on why we may have hidden files feel free to either just shout out or raise your hand。

诶 yeah。Seems to be a lot of kind of configuration stuff。environmentronment varies。Exactly， yes。

 configuration， because we had theres so many settings and configuration things that we may want to do in certain programs and with certain in certain folders。

 but we don't necessarily want to see all of that because there's so many configuration files a lot of times that when we're using our computer if we could see all of those by default。

 it would make navigating our files really difficult。Any yes。

 we kind of said like insect systems and programs your computer uses for like the smaller things that you don't see。

So you would have action。看多。Exactly， yes， that's another the great great point。 Actually。

 we might even see that in one of the future， maybe maybe next week and probably even even onward because as you're saying。

 there's so many system processes also and different things that your computer is running and we don't want that clogging our our file Expr。

 So yes， those are oh yes， yes。😊，If somebody doesn't know how to find these valves， they probably。

Yes， that is a great point yes some of these files touching them can be dangerous and so we don't want people you know when we're designing and this is something we'll be talking about later as we get into actually working on projects and stuff。

 when you're trying to design software you want to make sure that you have your target audience in mind so when you are when they're designing these operating systems and when you're working with your computers。

 they're not trying to design it for the hobbyist software engineer， computer scientists。

 they're trying to design it for you know for anybody in the world。

 whether they know anything about technology， whether it's the first time they've ever seen a computer etc cea。

 so that's the very very good point yeah we don't want those files to be accidentally tampered with。

Great， great discussions， everyone， so let's see can I。😊，All right。

 so some of the things that we talked about here with files and permissions and all these things。

 we will be covering， well we will be particularly but the department will be covering them in future courses。

 so comp 211 systems fundamentals， some of you may be in that right now。

 comp 421 files and databases 530 operating systems and many more so if some of these things interest you and you're fascinated to how the inner workings of my computer actually works and how files and all this works。

 definitely recommend checking out these classes because they will help to talk more about these concepts。

So。We're going to be switching gears a little bit and talking about something called packages。Now。

 why would be be what is what is this So the idea is you know when we're running normal programs in our shell。

 like LS or even Python or date or et cetera， these are generally built in。

 You didn't have to install them。 They just kind of shipped with your computer。😡。

But the challenge is a lot of the times we want to use programs that other people wrote right that's the you know we are all software engineers or aspiring software engineers and other software engineers are writing different programs。

 different tools to make our lives easier and sometimes we want to use those use those tools so how do we actually install these programs on our computer。

Now， oftentimes on when you're opening a you know when you're trying to download one of these things。

 you'll notice when you search online they'll often you know the instructions will include a bunch of commands。

 it isn't like a nice download button and then you open like an EX installer or something that is often not the case for these type of things so we can use specific tools to actually help install different software and different programs into our shell and we can use tools called package managers to do this and when we use the word package a package is just think of it like a Christmas gift of code that a software here has wrapped up nicely for you and it wants to put it into under a Christmas tree or in your computer that's the idea here that's what a package is。

 we bundle code into one unit and we want to give it to somebody as either as a gift or hopefully it's not like hopefully it's not like a virus I guess that would be like coal under under the tree so don't。

That。Now on Mac and Windows， as you also have seen。

 there are differences in how we install packages and there's two different package managers。

 one for the Mac OS and Linux side and one for Windows that we that will often use on Windows we use this thing called Winge and it should be auto pre-instled I hope that's what I saw that it was pre-insalled if it's not installed we'll work on that today but on Mac there's something called homebrew and homebrew is a very common package manager。

 it makes installing things much much more simple however this is likely not install in your computer。

 and so we're going to take hopefully this doesn't take too long to install because I think it's slightly of a larger package but we're going to install homebrew now So if you're on Mac or。

I don't think anyone's on Linux。 If they are， feel free to follow along as well。

 And also don't do this in Docker。 do this in your actual terminal。 So yes， Macos terminal。

 if you're on Windows， open power shell， make sure you're power shell。 Yes。

 so we're going to install homebrew。 And so this these steps here are only for Mac users。

 So if you're on Windows， you don't have to， in fact， don't follow along。

 It's probably not going to work。 so。😊，Everyone open your web browser。InMy case， I'm using safari。

 but feel free to use anything you like， and we're going to type inBod。sh。



![](img/6a3cd1a63504a284909fce593825e416_5.png)

That is actually the link to the website here for Homebrew。

And so I'm going to give everybody a second， also this is really small。

 I'm going to see if there's a way I can make this a bit。Actually， I have an idea。嗯。Sorry。

 hopefully by next time my my I don't have to use a track padd to type this all out。

So Bruod SH is everyone who's on Mac， are they on this web page？Great。

So you'll see here that there's this install homebrew and under this there is this box of a line command。

😡，And there's a very nice copy button on the right hand side， so just press the copy button。



![](img/6a3cd1a63504a284909fce593825e416_7.png)

And go over into your terminal， I'm going to clear here and paste the sin and press enter。Okay。

You'll see something show up。Here now， and this is also something which confuse it confuse me in the beginning and something is very important。

 This is for your computer password， so how you log into your computer， you will type that in here。

 but notice that as I type，RightI'm typing right now and nothing is showing up so you want to type on your keyboard your password。

 but there's no indication on the screen that you are typing or how many characters you've typed。

 So this is something which is really you know it's hard to really wrap your head around in the beginning。

 but I just type my password。 You don't see it。 so do the same thing。

 just be mindful of where you're typing if you get it wrong。

 it'll say that your password isn't correct。 but just type it in。

 maybe go more slowly than usual and then press enter。😡，And now。

You'll notice still the password is blank so that's just something you'll have to get used to well we might be seeing this in the future too。

 so I'm going to pause here and let everyone type in their password。

And if anyone has any problems with that， maybe NoAA will be walking around and we can help with that。

We'll give a few minutes here。So now it says press enter to continue or any other key to abort aor in this case is just kill the process。

 we're going to press enter here and it's going to start running。I believe， yes。

 this will take some time， so as as of this as of this， it will。

 you can see things are starting to run。I thought I had this preinst， but maybe I didn't。

 so this is a good process here。Something interesting to note here actually we were just talking about file permissions。

 if you actually look here， this just did a file permission change。

 so this isn't something that we cover explicitly here。

 but remember those file permissions sometimes you're gonna want to change them because it's like okay now I want some specific user to be able to read a file or write a file and that's actually what the installer is automatically doing here it's saying use this CHO program which is what you can use to change file ownership with the R flag and then add it to a J there I don't know exactly what's happening but it's adding I believe the read permission to a Js user and then making and then telling it operate on this file right here so then。

It looks like it's giving aJ just read access to the file， which。Is good。 it's a nice。

 it's an interesting aside。 You'll actually see that happens a lot in the real world。

 there's a lot of changing of file permissions。It's usually not very static。It' interesting。

Once you're done running this， you should see now a new bar at the bottom with the same name with the symbol。

 this is like indicating that everything is complete at the top and now you're ready to type in other commands anyone hass it finished downloading for anyone or' still still running。

Yes。Finished， is it still running for anyone？All right， we'll let it run for a little bit。

 but we don't get too far off。Yes， it is so that's a good good point yes great question so what was asked was is that it was this automatically added to the path so remember we talked about the path in the first lecture and the path and I'll do it again I'll type in here Echo path。

😊，And what this is is。These are all of the different file paths for these programs that I are installing on the computer and they're kind of all separated by Coen so the question was was this homebrew already added was it already added here and the answer should be yes。

 where it installed that should have automatically installed in one of these folders so you shouldn't have to add it to the path？

Right， so we are going to kind of we're going to move past this now now that everyone is at the same place in terms of having a wow。

 B is still here okay。Now that we all have a package manager installed。

 we're going to play around with we're going to play around with an example and so we're going to install a package that someone else wrote on the internet and when we have code like this that someone else wrote and code that we can actually look at it's called open source software and the software that we're going to run on our terminal is called Fzf which is a fuzzyfin tool so fuzzy finders allow us to search for files in a very fast way and it's very cool because you can search for different different elements of the file name and file path and it will show the files that you actually have on your computer and this is the most popular fuzzyfiner tool for this CLI and it's very very powerful and what I want to do real quick is I want to show you so if I type FZf online。

And click on the first link。 This is a GiHub repository。

 we've talked about Gitthub a lot in the future， but you can think of it。

 I mean for the purposes right now before we really talk about this in detail。

 GitHub is basically a website where people can post code to it and people can also you can look at code。

 install things etc install things people wrote and so you can see this is the code that this particular user wrote so this person on Gitthub wrote this and has you can see it public so anyone can see it you can see that it has you can star your favorites and 63000 people have starred this and。

Yeah， this is an example of open source software， we'll be working with this a little bit in the future。

 but let's actually install this。These are the two commands。 So if you're on Mac。

 you can use the new tool that you install the home brewrew and type B install F Z F。

 If you're on Windows， you can type win get install FZ F。

 And what we're doing is we're taking a package some code that someone else wrote。

 We're installing it on our computer。 And now we're going to try playing around with it once we have this installed。

 So I'll try and get everybody to run these commands。

 depending on the type of computer you're on and we'll give a few minutes for that。

 And then I can move into the。In demo。Did everyone have luck running this if you tried running this command？

Good， anyone， any issues？Issue okay yes， NoA will Noah will will assist and also if you have any issues throughout。

 feel free to keep your hand raised for NOah and he'll be he'll be watching。 All right。

 so I'm going to do the same thing because I actually do not have this so B install FZf。

And you'll see that it takes a second。But once we do it。We will have。

And you can kind of see as you're reading here， we have this。Let's see this fetching FF。

 so what this is talking about is going to the internet。

 it's finding this finding this package it's installing it。 and now you can see when we're done。

 it says sorry， scrolling down。There we go， it's now properly installed and we are now done。

 so you can see once we hit this bottom line again where we can start typing。

 that means that our command has run successfully。So I can type in clear here and this will clear out everything in my command line。

 so let's play around with this tool called FZF， so to run it we can just type FF and feel free to follow along as well。

 so if we type this in impress Ener。You will see that theres a lot of information here now one thing which seems a bit sketchy。

 but I promise that this is okay it's going to ask for a lot of access to all your different files。

 that's because this is a file searching tool nothing goes to the internet but you are it's going to be indexing and searching throughout your files so there is a concerningly high amount of popups that show up throughout this process。

But I will allow it for the demonstration here， you can see it's like asking pretty much for everything。

 but I can assure you that the data does not go up to the internet， so it's secure on your device。

 you don't have to worry about that and it won't change any of your files。Right？

So now what you'll notice is is I can press my arrow keys up and down and you can see that these are all of the files that are located in my home director you can see there's a lot of hidden ones and maybe to make this a bit easier I'm going to go into into a slightly smaller to a folder with slightly less things in it so this can be you can try this out。

 let's say if you have a homework folder for your classes feel free to open that I'm actually going to open so I'm going to switch to let's see I'm switching to a folder here called csxl。

uncedduu and this is actually the source code for the website。

 the Excel website we showed last time I can type Fcf again and you'll see that this is a list of all of my files and I can scroll through it here and the cool thing is there's this search bar at the bottom that I can start searching so let's say I'm trying to search for a specific file I can start typing for example office hours。

And you can see it begins to narrow down all of the different files that have office hours inside of it like so so you can see here there's a directory called Office hours and it's listing out。

 there's a lot of files here。 but if you are in a class that uses the system。

 I don't know if anyone is at the moment， but eventually office hours will be hosted through that website and this is all the code that makes that work。

Yeah， so。This is a pretty cool tool where you can， you know search。 I can start narrowing this downs。

 So let's say I'm trying to search for right office hourss do Pi。

 You can see I'm narrowing down my search。 So this is really cool because this allows me and especially if you have a really big project and you want to see the different files and work with the different files in your directory。

 you can search like so。😊，Now there's also some cool features in as part of FCF。

 which I'm going to actually go to the same website that I had open because I think that it will be useful to see。

So a lot of times on these Github pages， the person who writes a program is going to kind of have a manual that describes certain things on how to actually work with it right So here's a picture and you might be wondering wow。

 that's pretty cool how do get how did they get their code to show up there。

 We're going to be doing that in a second。 but you can see he has， of course。

 I mean this is this is the thing when you're writing software。

 you have to talk about the pros of why it's why it's great but you'll see there's so much information here for example。

 installation。 This is something that we already did。

 But if you were exploring a new a new package online and you didn't know how to install it because an instructor didn't tell you to it's very likely that on these on these files。

 there should be like an installation section and we'll talk about what to use and the good thing is now that you've installed homebrew。

 especially if you're on Mac or Linux most of the instructions on most of these packages will'll say brew install and then something after that。

 So this is a very useful。お。A useful thing to have installed now。

 and hopefully this will help you throughout your time as a CS major。

But you can see I'm continuing to scroll。 I'm trying to find a specific table that I have printed out here。

 Allright so there's this thing there's this thing he wrote here called search syntax。

 and what you can do is you can change the way that the search works based on how you type in your type in your search So for example。

 if I go back to here。 and I type in， I'm trying to think of maybe I'll type in component right I'm trying to trying to come up with an example。

 okay， this is a good example。 I' typed in component。

 but you'll see these two items at the top are showing up and they don't really say the word component right。

 but you do see that there is like MP and E and T highlighted it's kind of it's chosen certain characters out of this。

 And this is the cool thing about fuzzy finding is the fact that even if something is not an exact search。

 you can still find you can still find files。 But what if I wanted this to be an exact search Well according to my table here。

 there is this。Where we can supply what we're searching for and then add a little single quote in front of it。

 And this is an exact match search。 So now if I were to go to the front of my search and add that。

 you'll notice that those two options disappear because those are we're looking now only for exact matches。

 So we have component dot。And I can search HTML whoops。Yes， oh's a better think。

And this is an exact search。And it's pretty cool because if you press enter here。

 it actually prints out the it prints out the。😊，The file path， like the absolute file path。

 so now if I wanted to open this file or navigate to it， I have the full path and I can do so。

Any questions here？All right， so now， oh， yes， looks like word。

Two word file that is a good let's test it actually， I'm not entirely sure so。Let's see。

 I think there might be an example in here， so let's say if I do docs。

Is there one where there's by convention a lot of times in these， in these programs。

 we often use our names without spaces in them， but I can go to a different。Let's see。

I'm actually curious there is something with that I have here with a space in it。Okay， there's one。

 so I was atomic structure was showing up for an app。

 the chemistry app and you'll see that it does search if I'm trying to get an exact match。

 I can add this here and it filters out everything that doesn't include Yes。

 so spaces do work as a good question。Now the cool thing also one thing I don't think we talked about in the first lecture is if you press control C that will end a program。

 so I'm currently in this FCF they're wondering how do I get out of this if you press control C and see it closes it so that's another great kind of shortcut to remember there。

Now this is a little bit， these are now including some cool different features that you know that actually he talks about or I think the developer of this wrote in his Readme。

 but we can start working with those flags and arguments remember that from the previous lecture where we would have。

 for example CD and then we would add we would add some file path next to it。

 that is a argument that we're supplying it's kind of extra information for the program to work with when we typed an LS and we said LSA。

 we added a flag there， a single character flag。We can add more options to Ff as well。 And。

 and there's built in options that that the developer writes about。 So if I go all the way。Over here。

 And a lot of this is a little bit more。 The language is a bit more complicated in how it written。

 But if I scroll down， you can see here， there is something called display mode。

 So this is to customize how F Z F works。 And you can see， for example。

 if you want the height of the window to instead of being the entire command。 you know。

 the entire interface， we want it to be only 40%。 we can add a。Flag。

 so you'll notice that with one character flag， we just have one dash。 But if we have a word。

 that's a flag， it's like two dashes。 That's a way to differentiate。 So this is a height flag。

 but we're adding two dashes because it's a word So dash dash height。

 and they can supply the value for it to be 40%。I can also supply a layout for reverse so we have layout as a flag and then we give a value of reverse to it。

 which what that does is it'll actually if I open FCF by normally。

It's going to move it such that the search bar is at the top rather than at the bottom。

 And then we can also add a flag for a border to add a nice border to our to our window。

 So let's do this。 Let's run this command。 So I will again quit this。 So I can type Ff。

 You can copy it as well。 if you have it open， but I'll just type it for completeness。

 So we add a height of 40%。We give a reverse， so layout reverse。And we add border。

Kind of I'll wait a second because this is really long command， see if you type。

Don't want you all to have to rush this。All right。Now if I press enter。

You will see that this looks maybe slightly better。 Our height of our program is now 40%。

 The layout has switched， and now our search bar at the top and we now have a border which is kind of nice。

 So if I want to search in here， for example， the same thing like atomic structures。😊。

You'll see that now I can still look through my files。

 but I can actually now see the command that I ran above this。

 and so that might be something that's useful。😡，Now。Remember how we talked about。嗯。

Environment variables with the path。If I type in FCF again。

 you'll notice that all those settings that I previously added are now gone。😡。

And that's not good because what if that's what I want to always be set at is those settings instead of having to type this long command every single time。

 what if we can save those arguments somewhere and the cool thing is that this particular developer has added has given to us environment variables that we can set。

So that these settings are prepulated for us， so we have here default ops for default options。

 and you can see here that there are some options here that is set for like layout equals orverse。

 etc。😡，So let's first。Echo this command so or this particular environment variable So remember when we are writing an environment variable。

 we have to start it with a dollar sign so we have dollar sign and then Fzf。Underscore default。

Underresco ops like this in all caps。If I press enterer。

 you'll see nothing is there because by default， there are no options。😡。

But we can set options so that we， when we run FCF， it automatically runs those flags at the top。

So this is a new command that I'm going to be showing you all today。

 which I don't believe was their last time called exportport。

 so we talk about reading environment variables， but how do we actually set environment variables？

And so we can use this export。To do so， so you write the export keyword。

Then we write the environment variable name， but you'll notice this doesn't have a sign dollar signs are only for reading。

 but when we're writing we don't need to include it， so FF default ops。Like that。

And we can set this now equal。To a certain， to a certain string， right， or a certain text。

 And remember how we talked about that we that we put our text inside of parentheses。

 You can do this with single， single quotes or sorry， not parentheses， quotes。

 single quotes or double quotes。And so now if we type in exactly what we had before。

 which was height 40%。Layout reverse， sorry， spell that right， layout reverse。And then， border。

That is the complete command to take those options and to save it to this FZF default Ops environment variable。

😡，I'm going to press enter。You'll see that nothing。 it， it just runs。

 It doesn't really give any output， but we can check our work by rerunning this echo， F， Z F。

Default ops。And now you can see the text that I supplied is now saved as the value for this environment variable。

Now， the cool thing is that if I were to type in FzF。And press enter。

You will see that I didn't have to supply any arguments， and by default。

 the program knew because of the way that it was written， it's looking at this environment variable。

 and it's automatically using its value as arguments。😡，So you can see we have FF。

 And because I didn't type any or I didn't type any options。

 it automatically took what I wrote in the environment variable and saved it。

 And so now the height of my Windows is 40%。 I have the reverse layout and the。And there's a border。

All right， are think technical issues or a question？Funship， great spot and windows are all。

On Windows。I forget because I have not used but we will I think Noah may know or Chris may know。

 but we' we'll update that and that's one thing actually we will be going after this lecture。

 everyone will actually be in the same environment we're gonna have everyone loaded under the same Docker container so all the command should work。

QuestionO， got it。So the last thing I really want to quickly show here is one last cool flag that this developer has added in。

Called preview。So what if I want to preview the code as I'm scrolling， I was scrolling through it。

 So I'm going to actually seed into， actually， let's list all of my files here。 I'll seed into。😊。

I don what's a good example here？I'll look at the same CSX。And。

I'm running a few because I'm trying to get into a folder with a good example， but if I type。

 I'll clear this if I type FF。Preview this time， so we're using the preview flag previously we use layout and use height。

 etctera。 we're going to use preview。And now this also takes in a string argument。 Now。

 what do we type in here Well， if the creator of FCfs basically decided that you can supply as as a user of the program。

 any builtin command or any external command to actually print out the codes because there's certain commands that may print it with nice syntax highlighting where it's like highlighted for the language might have external features。

 So if you have something like that installed， we can use it。

 But for the purpose of this we're actually can use the same command that NoA taught last week。

 which was cat。 remember cat when you put cat and then a file name it prints out the file。

 if we type in cat。And the next thing I'm showing here。

 this is a bit you don't actually have to know because this is specific for FCF and he writes it in the ReadMe。

 you have to add these like these braces and the reason is because what happens is it basically takes the contents of the file and replaces it where this is。

 so it's like cat and then the file name is just put in right there。😡，And now when I press enter。

 you will see on the right hand side， I can see a live preview of all of the files that I scroll through。

So for example， if I jump down to this main dot TS， this file right here。

 I can now scroll and I can actually see a preview of the code within this file。

This is not necessarily any like particular content thing thats this is mainly a feature of this program。

 but the cool thing is you saw this was somebody else's program that they wrote and they made it available to you and the key thing to remember here is by using the package manager either Winge on Windows or Homebrew on Mac。

 you are able to with just a few lines of code， install this program and start running it and you can even use this on your computer to maybe make your life a little bit easier。

All right， so just so that I get to the final， I'll ask for questions at the end。

 but I do want to get to the final announcement here， I'm going to。Let's see。

We have an attendance check， but I'll get to that in a second。

 I just want to go over the homework here so because we're in the last minute， so with homework。

We will be sending out an announcement。s we understand there's a long weekend。

 so we don't want to give an assignment that's too long here。

 therere also the one that we originally planned is probably not as a good for comp110 students because they're still in the beginning process with Python so just install which you already should have Docker installed Also install VS code if you took comp 110 you should also already have this installed if you don't you could search up VS code installed it。

 there's a video on the website that says Docker in 100 seconds please watch this video it's just 100 seconds of your life。

 This isn't like a really long reading or anything。

 So please watch it's literally less than two minutes so please watch that And otherwise there's no other homework for today and lastly。

If you are。If you're on the gradecope， the last， I guess activity is just to share a screenshot of any of the commands that you ran or anything of your window。

 just to prove that you were at least listening or made an attempt。

 even if it's full of errors and it's read， feel free to submit this to Grcope and this will be open。

Set X and you have to do it like that right。No I do I'll go ahead and there's a thank you to a student sorry。

 what was your name？Arman， thank you to Arman。 He got the right command for setting this。

 You can just Yeah， you can edit this light。 Yeah， So if you're on Windows and you're having the issue of like using the export to set the default ops。

 if you use this command here。This should do it instead。Auto caps。

Also one thing if you're on the gradecope， you may see something that's like a02 and assignment。

 ignore that that's something that if we had extra time today in class we would have thought to。

 but since we didn't you can ignore it and we'll be worrying about that later so no worries there。

The only thing is just the attendance check， which should be labeled like L02 or something。

And once you're done with that， you are free to enjoy the rest of your weekend weekend。

 remember that office hours will be held after this class upstairs so if you have any questions about the assignment or set up。

 feel free to see us up there and see you all next week。我。



![](img/6a3cd1a63504a284909fce593825e416_9.png)