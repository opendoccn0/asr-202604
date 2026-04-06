# 【全集】北卡罗来纳大学-CS必备开发工具链-中英字幕-1080P-p06-Lecture-6---软件工程中的GitHub--BV1JBX5BMEWX_p6-

All right everyone it is now 230 so we can get started thank you for coming to class today this is lecture 6 of CO 290 and the final lecture of moduleule2 on Git so we appreciate your patience over the last two weeks I know the last two weeks have been a little bit more maybe slightly more dry and more conceptuals we've been talking about Git we still wanted to really spend a good amount of time on this topics and Gi is probably one of the most useful tools that you'll be using throughout every class in the major so hopefully the last two lectures and also this lecture will help you all get a very good understanding of how Gi works。

And so we're going to be talking， we're going to be wrapping this up and talking a bit about GiH today。

But first some announcements， so as you saw last night。

 A 04 which is the GiHub or sorry the communicate with Markdown assignment which you accepted on GitHub。

 we even extended that because there was still some issues that were happening with with people trying to accept the assignment and submit the assignment。

 the assignment was originally this official assignment by GitHub however。

 what we didn't realize is in order to accept that you need to have a valid Gitthub student developer account and getting that especially if someone started the assignment yesterday or started the assignment relatively close deadline it would have been much harder to get approved for that so today we're going to near the end of class hopefully try and get you all to complete that because the next assignment will be using a similar setup so if there are any issues we can hopefully debug them while everybody's here rather than doing it as synchronously。

 but we appreciate your patience so far。In addition。

 I think I will show a little bit about what I mean by the student developer account because I think that even though it seems like quite a difficult thing to get done。

 especially especially the amount of times that they reject if you take a picture of your ID and these sort rejected for whatever reason it seems very annoying but there are many benefits to to this account and it's something that hopefully all of you will be able to get set up by the time that we finish the semester。

 and hopefully by the DexX assignment but the idea here is that the GiHub student the GiHub student。

 they call it the developer pack but also this comes with any of the developer accounts。

 there are many different things that come for free to students if you have this account the first one is what they call experiences and these are kind of like these courses or self-guided activities on a large variety of topics so you can see that they have different things like GiHub there's a GiHub certification here。

 there is AI。Prompting and technical writing， there are things like career readiness and intro to web dev。

 mobile app development to data science， communicate using markdown which is exactly what you all were working on last week。

And there's many others here， which are really useful。

 so if you're interested in potentially learning about any of these topics。

 this is free for students。Through Github。In addition。

 there's also a lot of different different offers that they provide to students which help you to get discounts on various things for example。

 sorry I think。Scrolling oh no， this is right Okay so there are things such as you know notion there might be a discountment here I know Github a copilot。

 you can see you have free access to Github copilot as a student which is really really nice because otherwise it does cause money there are things like Jebrains so if you're in Com 210 you're using Inge I think unless the new teacher changed it to a clip I don't know but if you're using something like intelligent。

 you can get the professional version for free Microsoft Azure this is something that we may talk about later。

 especially as we move into the side projects piece but there are free free access here and 100 worth of credit So there's a lot of really great tools here that they offer and discounts for you as a student and so that's why we hope that everyone will be able to get on this account。

Because there are some really really great things here。All right， any questions here about this？Okay。

And then to continue on announcements， AO5， which is which one AO5 AO5 is just like get very basics of get and sort of creating commit center。

Great， I thank you so AO5 that will be due on Monday。

 this again should also be relatively short if you have any questions。

 please tell us either in an email or on the Canva discussion board and we can help to answer those questions。

😊，The last thing hopefully you all saw on the announcement that went out。

 I think on Wednesday or Thursday there is a survey and this survey will help us as we continue to iterate and work on this course。

 we appreciate it so far we have around I think a little bit less than half of the class has this filled out this form this will be worth an attendance grade not based on how you fill it out but just like filling it out entirely so you can reply in any way you like but we are going to count as one point so please try and complete the survey it's really helpful to us we will try and have two more surveys one at the twotds mark of the class。

 this is at the one- thirdds mark of the class and then one at the end of the class so please fill this out we greatly appreciate it itll be due tonight 1159 it should take less than five minutes to complete。

Any questions here？All right in addition there are a few announcements。

 community events and announcements that we would like to share with everybody The first one is on I'll actually talk about the one on the right first this is called Meet CS it is a mixtureer in an event for undergraduate students interested in applying to the CS major so I think that applies to most of most of you all in the target audience so that includes students in comp 110 or students in comp 210 there are I think free inomia cookies here so recommend attending they'll be talking about the CS department different resources how to become more involved in the community and also information about the application process this will be I think on Friday Friday at 3 pm I know it seems like it's time in the middle of the day but it does go until 430 so even if you are even if you have a class at some point you may be able to attend either the first or second half this will be in Cson room 11 so XN 11 and again Friday so I don't think。

There's any specific sign up for this you can just attend。

 so Mark is in your calendars and we recommend that you check this out。In addition。

 something here on the left is a program that is offered by the student experience ambassadors here for our department and these are coffee chats so you can talk to one of the ambassadors and they can provide great information。

 great tips and great resources on various things such as internships， different classes。

 potential research opportunities， clubs and mentorship it is a great way to connect with some upperclassmen in our department and to become more involved and to learn more about the different things that our department offers and you can sign up at your leisure so depending on whenever you are available you should be able to love to form and they'll be able to schedule a time with you so we recommend both of these events in addition as you can see in the front of the class there are different flyers we put out so if you want to scan it after class do feel free to come up。

Any questions here？Great， and then the last two pieces here are a recap of the last two the last two announcements from great people within our student organizations who came first we have the Carolina data challenge this is I think happening is it this weekend this weekend yes so you it's still available to register this is again a data science hackathon it's open to people who are absolute beginners willll be good networking opportunities and workshops to learn more so if you're interested in signing up the QR code is here again。

 this will be this weekend so this will probably be the last few days to register if you are interested in that In addition hack and Z which is the largest hackathon here and I think in the entire region this will be a great opportunity as well there are a lot of many beginner workshops and we highly recommend that you all attend there's a link right here please sign up if you're interested there's a lot of great opportunities there not only to meet people who are who are in your。

😊，year end might be interested in working in a project and also just learning more about computer science。

Any questions about any of these two？All right great so with that I'll hand it off to NoAah to talk a little bit more about GiHub and how it relates to software Engine All right thank you Jay also Jay did not mention this。

 but he ran Carolina data challengellge for a year at least so you know it's a good event check it out。

😊，But yeah， okay， so let's start where we left off last week up until this point we've only been talking about Git right you've heard of GitHub。

 you might even seen it for your classes， but really we've just been in the command line with Git。

 we haven't touched GitHub。And so we have this idea。

 this is just the diagram that we started I'll refresh a little bit every one of these circles is a git commit remember and every commit just points to its parents and so we have all these histories of commits here and these tags that you see are branches and that's sort of everything that comprises a Git repository to how we keep track of our changes in our code and that's getting in a nutshell。

But up until this point our examples have just been on a single computer。

 one single person working on their code， so naturally the question follows what happens when we want multiple collaborators right because rarely do we write code。

 especially in industry that's just by one person。So this is where GitHub comes in and it allows fundamentally just collaboration with Git。

 so it lives essentially on top of Git。And whereas before you notice here there are no profile pictures。

 this is a single person setup up， this is just locally on my device。

Now we have many people working together me Jay and Chris Jordan apparently。

 so now we all have our own little things here， maybe I'm working on feature B Jay is also working on feature B but on a different area。

 yeah that's a  typepo should be feature C feature C yeah right because yeah you wouldn't normally have two branches like that but and then Chris is off working on feature A but the point is that you can be a totally different areas you have your own copy of the code but at some point we're gonna want to share it down the road when we bring it all back together。

And so that's where GiHub comes in。 It just allows us to store and share Git repositories in the cloud。

 So remember a Git repository locally on your computer really just lives inside a folder。

 That's really what it is。 So Gitthub adds like most basic thing is just like file storage with a whole bunch of features on top of it but with GitHub it's a website that lets you share code collaborate with others anybody well okay there's limitations you add people to your repository and then they can collaborate on it most or not just allowing anybody to contribute but the idea is that multiple users can contribute to your repository it has this very useful bug and issue tracker that's totally just a feature of the website not a Gi and we'll get into that and crucially I think this is one of the most important parts down here lets other people review your code before you merge it So remember before when we had two branches we're able to just merge them back into each other whenever we wanted to and it was totally on ourWimp we decided how to resolve merge conflict。

We said you know just do it and now push it up or commit rather。

 but when you're working in groups with a lot of people right you might not fully understand the code might you probably have written a bug or two at some point in your code so you want other people to come check and sign off essentially say yeah。

 I've looked at your code it looks good to me or oh wait you sort of miss this part you might want to fix this part and that's what GitHub really streamlines。

So this is something really important before we get too much into GitHub here and into some demos really understanding the difference between Git and GitHub so Git itself is the version control tool it is what is making these commits it's how it relates all these commits together is how you interact with your files through the command line that is purely Git GitHub is totally a separate website that just stores Git repository and allows collaboration so like I said before。

 basically a file host sort of service but it itself I think this is one really clear distinction。

GitHub。Anything that you can do on GitHub to a file or to your repository， you can do with Git。

 It doesn't fundamentally allow you to do anything differently or。

Let me rephrase that allow it doesn't do anything that Git can't on its own it changes the process sometimes so instead of just directly merging code like with Git through GitHub。

 you make a request for someone to review the code and then Gi merged。

 but fundamentally the merge you could just do on your own if you want to do with Git。

So remember keep those really separate GitHub is a website it's a separate service。

 Git is the Vi control tool and we don't even sorry we don't even talk about this but in here but there are also other services like GitHub。

 there's one called GitLb， there's one called BtB， and they all essentially serve the same purpose of being like sort of a cloud provider。

 there's somewhere where you can put your Git repository to share with other people but underlying all of them they use Git at their heart。

And so what we'll end up seeing as sort of a key takeaway from this is that when we have a local Git repository and a version on GitHub。

 there might be a mismatch because maybe we made changes here that don't exist on GitHub or there's changes on GitHub that differ from our local and that's totally okay that's how it's supposed to work and we'll see that sort of pan out here in a second sorry any questions up until now any any clarification needed on the distinction between Git and GitHub。

How's everyone feeling， do you think you know what the differences are， thumbs up， thumbs middle up？

Okay， cool。All right。So here's a quick little example of what you might see that's different。I sure。

There we go。right great okay so this is you know like I said。

 your GitHub might differ from your local right because there there's a copy of the Git repository in GitHub and then there's a copy on your machine so here's my machine's copy and we see we have feature A production feature B。

 and then we have this one on GitHub also production feature C， feature B。

 but they're in different orders， the branch is right there's feature B here that doesn't exist on my remote。

 there's feature C on GitHub that doesn't exist here， so there's these differences between the two。

So this is sort of building off of where we stopped last time so with Git right you have a local repository。

 that's what we did， we created something on our machine， it only existed on our machine。

But now we want to add it to a GitHub repositories that we can share it with people and so in Git terminology our local repository is just called local because it's on our machine and there's a repository in GitHub and that's called the remote you'll always see whenever you read any GitHub documentation it's going to call or any Git related documentation。

 the repository that's on GitHub is going to be called the remote and then the one that's on your machine is called the local so just make sure to really get that terminology down。

And the remote is something just anything that's or the website that's external to your computer。

 whereas local is your computer itself。And so when we start a Git repository。

 it only exists on our machine， but there comes a time when maybe I've gotten it to a point where I'm like。

 okay， now I want to share it with the J now I want to share it just with anybody who wants to read my code。

 Now it's time to basically add a remote So there's this concept in Git of。

You can create just a local repository first and have it totally separate from a GitHub repository。

 but if a time comes where you want to add it， you just create this repository in GitHub。

 add it as a remote， basically as a place where I can store my code， and then we tell Git okay。

 push my code up to GitHub and that's with some specific commands we'll see here in a second。

So this command specifically right here is what you use to add one。

 so we're in our Git repository we've made some commits。

 we have some sort of history right and then using this which we'll see again here so you don't have to get it immediately right now。

 but we say get remote add origin and then some sort of URL。

And so origin is convention and get for the sort of default remote repository。

There's this idea that there might be multiple remotes。

 maybe you have for some reason you have two git repositories I don't keep you think of a use case so that the top of your head Yes actually。

One one use case switch， which you'll see in later classes as to why you may connect one local repository to two different repositories could be with assignments that are given by a professor so if you're working in a group project with four different people。

 you may have your team， your team's work as one repository。

 but then you may have the template or like a starter code that the professor gave you as a different repository the reason why you may have the setup is because say that there was an issue in the starter code that the professor gave you the professor can update the code on one his side and use since your local repositories connected to both your team's repository and the teacher's repository。

 you're able to you're able to update your local code with the changes that the professor made and so you'll see this setup it seems it's a bit of handwriting a bit abstracted now in later classes you will see that professors may use this setup。

I think even in some210 classes I know in the past this was a similar setup to how they did it。

 I don't know if this's changed， same with 301， but in classes like like 423。

 if the first software engineering class， that is the way the set it is。

 the professor has this repository that's the starter code of the assignment。

 every group will have their own repository and both of those are used as different remotes。Cool。

 thank you any questions on that。With isolation there。Cool。

And so with this remote and your local repository， you'll notice once again when reading a lot of Gi documentation and whatnot there are these very specific verbs that we use。

 So here's a quick description of them push fetch and pull of the key ones and these fundamentally just mean how do I interface with my remote and these are some great slides by J he's gone ahead and color coded these here to exactly what they do in the visual diagram So if you look at push this is the green one says upload changes made locally to GitHub So pretty self-explanatory I've made some changes I've maybe committed。

 made some branches， whatever any change to my local put it up on the repository in GitHub put it up to the remote and so you see there's thisarrow here that just pushes it straight up there。

Fetch and pull are a little different in that you see they're both arrows coming down。

 but one is dotted， one is solid。 and the reason for this is fetch just means retrieve the latest versions from the project on Github。

 but don't actually change what where I am locally。 Don't overwrite my changes。

 So this is sort of like。Fetch， I like to think of it in my head as sort of like a soft pull like it sort of it takes the changes。

 but doesn't affect what you're doing， it just syncs you so that if you do want to change。

 you have the changes locally to reference， but it doesn't overwrite what you're doing。

And so we'll see this in a second what the actual difference between fetch and pull is and how it affects your local repository。

 but just keep that in mind， fetchch just gets it， doesn't overwrite。

 whereas pull will actually take the changes， pull them down and merge them in to your local repository。

 meaning that if you have some changes that are conflicting or whatever it' it's going to give you a bit of a hard time。

 it's going to force you to change those。So yeah， that's what Paul is。And if we go ahead now。

We'll get into the example of this。 So for this， I'm actually going to。

So I know setting up any questions on kind of difference between between pushing and pulling？

So again， if you're using I think a good way to think about this。

 which is maybe slightly more grounded in something that you all have used is。

like with Google with Google Drive， Google Drive， whenever you want to upload something right you have to either drag it in there's an upload feature and then it puts your files into Google Drive。

 that's a very similar idea here with pushing or taking something that's on our computer and we're uploading it to the cloud pullinging is kind of the opposite where you're downloading from the cloud So way you can think about this is you have you may have a Microsoft Word file on your computer you make some changes and then you upload it to you upload it to Google Drive and then someone else who is access to that same shared folder can then download the file that you upload it It's kind of a similar idea there。

Okay， so to get started here， we can see I'm just in this comp 290 folder just sort of where we do some scratch work。

And let me go ahead and LS here， let me take a look at my files。

 this is not sorry this is not something you have to follow along with here。

 I just want to sort of do this demo so we can see these get commands in live time。Co。That way。

 they're somewhat visible to the。Okay， cool。Also wait。

 Do you mind if I make a Github repository in your account。 Yes， Okay， great， Okay。

 so we'll get to that in a second。 So let's go ahead and make。😊，A new folder。

Should these are aligned。That's good enough， Okay， so I'm going to go ahead and make it directory。

Make that just makes a directory， makes a folder in here。 And for this example。

 I'm going to pretend like these are two different machines。

 So essentially right this is only one machine that we have up here right now but when you're actually working in practice you're gonna have you know two or more people that are sharing a common remote I'm making code I'm writing my change I'm uploading it I'm pushing it and then aja some other time wants to pull it down download my code onto his computer and see the changes there so to demonstrate this I'm actually just going make two totally separate repositories here between the two and they're going to just share a common remote and so I'll show what the actual process of that is in a second But for this I'm just going make a directory and let's call this。

It's called this。It' call it a j。And if I Ls here it is， so I'm going to change directory into a J。

And now if I PwD， our current working directory？Okay， perfect where exactly I want to be。

And in this one， I'm going to make a directory and I'll call it NOAA。

And I will change directory into NOAA， so just changing where my terminal is right now and now if I print the working directory again。

 we'll see we're in different locations， this one's in Com290 sOAA， this one's in Com 290 s Aj。

And so I'm going to go ahead and just clear the screen here to reset us。And so for this example。

 right， I want to imagine these are two different machines。

 so let's go ahead and initialize an empty Git repository on both of them。

So here I'm going to do git in it， remember this is just how you initialize you're in an empty folder。

 this is how we initialize a repository， and now we have a repository inside of a J。

And if I do the same here。We have one。Here inside of NoA。

So these are two totally separate repositories and we can show this here。

 I'll go ahead and just make a change to this repository and make a commit。

 so we'll have some history。 so let's go ahead and remember the echo command。

 This was used a lot in previous examples where I can just give it some text。Some text。

I output redirect it and I give it a file， so let's say。F。TXD。

So I go ahead and run this and if I LS now list my files out， great， we have file on TXT。

 and if I go ahead and run the CA command， remember this just shows you the contents of a file。

Filed out TXT。We have some text great， so it worked， so now we have some change here。

And I'm going to go ahead and clear my screen。And so remember when we want to make a commit。

 there's a sort of two step process， we have to add it to the stage and then we have to commit so to even see the status of my files。

 there is the handy Gi status and this will tell us。On branch Ma。

 no commits yet un trackracked file because we haven't told it to track this file yet。So remember。

 use Git add to track， so we'll do Git。AddAnd the convention is just get add period。

 which means add my current working directory。And so that's all've done here is now if I run Git status again。

The status will have changed it went from being an untracked file to being added to now it is a track file。

 so if I commit the commit will contain this。So I'll go ahead and do that。

 remember just Git commit and then we pass a little message。First commit， I about that。

And if I run this， this will just make a commit on this local repository。Why is it giving that。

Yeah out a space。YeahOkay， there we go。 that was also happening on my computer。 It's really weird。

 But okay， great。 Now we have a commit。 And to see that this has been done。

 remember the Git log command。 Sorry this is a lot of git commands I know。 But these。

 these are all sort of crucial ones。 So all I've done so far。 I've made a new repository。

 I've added a file I've committed it。 And now I just want to see that in the logs here to prove to myself that I've done that。

 So remember Git log a dog。 So all。😊，1 line。Os， that's going in the wrong order， so okay， a for all。

Decorate deeper for decorate O for one line。And then G for graph so get log that and here we go great head main first commit it's all very simple here and if I go over here。

 remember I initialize the now on my other machine。

 remember think of this as a totally different computer I'm in this repository here and if I go ahead and run。

Getit log hall。decorate and I was doing a wrong work。19。B。

There's nothing there because I haven't done anything。

 They're totally disconnected at this point in time。So。Now I say， okay， I've made my changes。

 I want to put this on a remote on GitHub so that NoAah over here is able to pull his changes and work in his repository and we can collaborate。

So to do that， the first step is just going to be going to GitHub。We'll see here。

So we're in GitHub and there's this nice little button here， new repository。

 we're just going to create one here and there's a lot of options here pop it's a little weird。

 all we need for now is just a repository name so I'll call this lecture。6。

Demo and great it's available we can do a whole bunch of stuff here this is we don't need it right now。

 we just need to make sure it's public so that anyone on the internet can see this repository so that when I share it with someone else it's easy。

 otherwise if I make it private I have to go through a whole process。

And I'll go ahead and create this。And now we get these really helpful instructions from GitHub saying。

 okay， you just made this repository， what if there's a situation when you have an existing repository on your machine and you want to push it from the command line。

 they very conveniently give us the commands here， they have some for a different situation where we want to create a new repository。

 and so we'll focus on these down here at the bottom。

And they actually give us more than we really need here。

 so I'm going to change up a little bit of what they're doing。

 but the first command is Gi remotem add orange and if you remember from earlier when we were talking about this this is just how you add a remote repository to a local one。

 use the Gi remotemote ad command。So we'll go back here。And will'll do get remote add origin。

 I make this bigger， second。Do that actually， I think I copy the whole thing。

 so I'll just paste it in here， but。Let's break this command down to right， this is saying gi remote。

We want to add a remote and we want to call it origin that is just the convention of the ordering of these arguments because sometimes you might want to delete a remote to so then it's get remote remove or you want to rename it get remote rename so this is just the order that they have to go in。

 gett remote add call it origin which is convention and then here's the URL for our GitHub repository。

I would like to add real quick that here you may notice that this we were talking about how we're naming our remote origin。

 but you probably noticed on the previous page that the name of the repository was not origin。

 Yes so if you go back here onto Github This year was called lecture 6 demo So it is important to keep in mind that the name that you supply for the remote is actually just a label It's a label just like how a branch of the label to a commit。

 when we have a remote， it's a label to an external repository So you can name that remote in the command line whatever you like and it can be different from the repository that you put on GiHub's I think that's a really important point。

The reason you'll just see origin used everywhere is just because that's sort of the default just within Git convention。

 but yeah it could be， I could name it whatever I wanted。

So go ahead and run that just doesn't actually output anything。

 but we can double check to see that we've added it here。

 we do gi remote and just pass it this dash V argument。

 I think it means like verbose or something what it does is it lists our origins or our remotes out here it says here we have oh that。

Okay， that's back that's back， all right。It says here we have two remotes origin。

 they're both called origin， but where they differ is look over here。

 here's for fetch and here's for push。And so this is actually what you'll see anytime you use the Gi remotemote add command and add anything。

 it's going to add both of these because one of these the push remember that's uploading。

 one is fetch which is like downloading it just keeps the same name here it says okay we can push to origin or we can download from it if you use in either case origin's going to work but there could be situations if we go back to a Jay's example let's say professor puts up some starter code that we want to pull down we might only want to add as a fetch because we're probably not going to have permissions to edit the original starter code so you can add an origin purely as a fetch location or purely a push location but just by default you'll get both and that's what we want here。

So I'll go ahead and。诶。Let's tell our code so if we go back。We haven't actually done anything。

 we added it to our local， but you can see here GitHub still doesn't know anything about our repositories in its default state。

So if we come back here now we want to upload our files so remember the command for that is Git push and this is telling gett okay now we want to push these files up somewhere。

 but we want to specify also where we want to do that so that's where this origin name comes in we say git push。

Origin， so now it knows where it should send the files。And will also append this。Right here， Ma。

 mainine because that is the default branch that we're on。

 so you specify the branch that you want to push up。

 you can also do a thing where you just push like all your branches。

 but in this case because we only have one branch just Maine。

 I'm going to be verbose here and specify all of that。So go ahead。And send that up。And there we go。

 great， it says writing objects， it sent it all up， and now if you come back you give us a refresh。

We have something this is a repository with file。 TXT if we look at it there's some text that's what we put into it earlier。

 so now it's initialized we have a working repository on GitHub if I send this link to anyone right now they can come。

 they can look at my code， they can download it interact。

So this is great so in this hypothetical nowj says， okay Noah I uploaded my stuff to GitHub。

 come work on it with me and so he's going to go ahead and send me the link right and I come over here and。

I will now say， okay。I now need to interface with this remote。But in my repository， if I get remote。

 dash， remember， this just lists all the repositorory， this is a Js on the left。

 this is me on the right。Oh， I don't have any remotes yet。

 so I have to go through the same process and I need to add the remote for myself。So remember。

 get remote， add， name it。 I'll also name it origin here。 And this is actually in this situation。

 right， these are totally separate machines。 I can call it whenever I wanted。

 I could call it a J origin or something。 and it worked totally fine。

 This is totally local to my machine。And now I need this URL again。

 which I just the copy out of here。They that in。And now let's go ahead and do that。

 so it's added the remote。But interestingly here，s let's take a look。 So remember this。On GitHub。

 this single commit exists in our history that adds a file。

 let me look at mine real quick and let me run， I'll just use the arrow here。

 I'm going to come back to a Git log， remember this is just going to tell us everything that's in our history。

 our Git history。Oh， there's still nothing。 that's weird。 I just added the remote。

 but the changes have not populated。 Remember that is because Git is not automatic。

 There's some real useful services like you know the file helper for like OneDrive you put a file in there automatically uploads it to OneDrive。

 you put a file into Onerive， It automatically downloads it。 Git does not do that。

 You have to be very explicit with Git you have to tell it， upload this here。

 download this from here。 It will not do it automatically。So in that case。

 we are now going to have to tell it， okay， yet， we want you to pull， go get A changes。

 download them。And similarly， where do we pull from， we have to tell it。We want to pull from origin。

 what specifically do we want to pull well， since we have the main branch up there。

 let's pull our main to metrolo。So I just run this or you're telling a Gi pull。

 the remote name and the branch， that's the structure。



![](img/9e054821bc5e5fad30182df511e3e5be_1.png)

And there we go。 Now we see， okay， it's gotten some objects 3， total3， it's unpacked them。

 put them in our local。 And now we see there's this from the Github URL。

 We have some some new information here。 So let's go ahead and run Gitlog again。

And this is great now we have this commit on our second machine here now actually if I run。



![](img/9e054821bc5e5fad30182df511e3e5be_3.png)

This is。Something okay now we're back on a JS machine let's also run the Git log command remember is just looking at what we have okay perfect now we're perfectly in sync we're at the same location so in this situation at this point in time。

 actually a Jas machine， my machine and the remote all match each other。嗯。But let's say， you know。

 now Jay's gone off to bed。 I want to work on this。 So I'm going to go ahead and say， okay， let's do。

Echo another one。Into。TSD very creative naming convention side know。But remember。

 this is just going to make a file called second file， it's going to put the text。

 another one in there。See that。 And now if I LS， let's look at my files。 Oh， great。

 We have a second file。 and if I cat that。just remember， this just looks at the contents of the file。

It says another one， so great。 we have another file and just to make this a bit clear。

 I'm going to go ahead and run the clear commands with a fresh terminal。

So now I'm going to commit this and remember committing two step process。

 let's first look at the status of our Gi Nepot， this is just a good way to orient ourselves。

 we see okay un track file， we need to use GitA for that。

So get add period just says add every file in my current directory that's changed。

Let's get status again。And there we go， it's ready to be committed。And sorry。

 I know this could be a little tedious you're seeing us go through the stages of committing every time。

 but the reason is because this should just sort of。

 it's important to sort of get this done as muscle memory， just the get addd， the get status。

 get commit， it's going to become so important to you that。Being exposed to it a lot。

 I think is a good thing so you get really used to just doing it without giving it a second thought。

So we'll do it， go ahead and now we'll make our commit and we'll say。啊。Ys。That fine。

And remember Git commitit， just giving it a message so that there's some data with it。And great。

 now it's there。And so I'll go ahead and look at my Git log here。And。Okay， interesting。

 now we have these two commits， here's our original one， here's the one I just made。

But you'll notice there are some differences here， so my local head。

 remember head just tells me where I'm oriented in my local Git repository and it's pointing the main and my main branch is here on here's another file。

But if we look at origin main， it's still pointing to first commit。

 so you'll see this sort of convention a lot in when interfacing with remotes。

 you have the remote name， slash the branch name。And so this one without anything before is your local branch。

 this one with the remote slash branch name is the remote branch。

 and what this is telling us is just， okay， like there's no problem here。

 it's just that I've updated mine locally， but Orin has not been updated yet。

 Or doesn't know about this。So let's say here， okay， I want to send this back up。

 I want to collaborate with the gym when he wakes up in the morning。

 so we'll do get push just like we did originally we're saying， okay， time to push our changes up。

 where do we want to push it to our origin remote。And we want to do the branch man。

So I'll just run that here and all this is going to do is take my changes I made here。

 put them back up on the repository on GitHub。So I run that great no errors。

 and now let's run Gitlog again。Great， so now the difference is origin Maine has also been updated。

 it says my latest changes have made it up there， whereas before they were only on my local。

 now it's all nice and synct。So this is great。 Now I've done my work。 I'm off， sorry，😊。

We can also see if we refresh that second file is now uploaded。Fantastic。

 and if we look at two commits， here's our little commit history just in another nice little UI。Okay。

 so now I'm done for I did a lot of heavy lifting there now it's a Jays turn to take over。

He's back up and remember， he let's say he gets on and just runs GitLo。It's the same thing。

 remember I only updated from my machine here， I Noah's machine。

 it sent everything up it's in sync Now with GitHub。

 A J has not synced any time he has not touched this since he last uploaded his code。

So now we have to tell， remember Git is not automatic。

 that is something I want to stress over and over， you have to tell Git to pull changes。

 you have to tell Git to upload changes it will not do it automatically。So。Let's first do。

 let's actually say， let's say， okay， I don't know， let's pretend maybe I made some changes as a J。

 And now I'm not sure if Noah's stuff is going to conflict with mine。

 this could be a bit of an issue。 Let's just see what happened while I was gone。

 but let's not overwrite anything。 So remember that's where this difference between。嗯。

Fetch and pull comes in Po。 If I just get fetch poll right now，' just gonna take it。

 it's gonna to overwrite what I've done If I or it's going to try to and it'll error out if there's something there。

 If I just get fetch， it's just gonna see what's been done， but it won't overwrite anything。

 It it's pretty safe。 So let's do get fetch。And we see it's gotten some data here。

 and let's run GitLog again。And now interestingly， we actually run into a situation that's sort of opposite what we had here。

 so if we look at my machine， this is nose right， originally before we pushed it。

 or Ma was back here and our head was updated because we made that commit locally。

But now we come over to here to a ja machine and it's flipped Orin is now up here。

 but we're behind locally。So there's a few ways of telling it to update here。

 there's various commands you'll find in get a lot of times actually there's multiple ways to do one thing。

 but for the sake of this， I'll actually just do get pull and show you how this is going to affect our local。

So I'll say Git pull， remember， and I'd have to tell it where， give it the remote origin。

 let's give it a branch， mean， let's do that。And now we see some thing it says updating fast forward。

Should we get to fast forward， do you think？All right， so yeah。

 just essentially if we run and Gitlog again， remember all I've done now is I've pulled for my origin。

 let's run， let's look at the log。😊，Oh great now it matches now my local head and main are pointing at what origin main is pointing to。

 remember totally separate origin Ma exists only in GitHub that's what GitHub's main is pointing to this is my local main here and now they're synced up。

I'll'll just to very briefly talk about what fast forwarding is you'll just see that fast forwarding is the idea of one branch。

 such as in this case origin sorry head main was down here and it just forwards up and moves forward to another commit this this behind how all that works will be a a future thing。

It's nice when you're able to fast forward， it's probably the easiest way to do this。So。嗯。Yeah。

 so now we have where we're up to date and that's really all I had planned for this demo。

 there's a lot more we could do， we could create branches right sync those branches up and down。

 which maybe。I want to get on a little bit more in the class， but that's the idea。

And so this is sort of the workflow that you're going to see when you start working with people。

 when you start collaborating on projects， this is the flow you're going to go on。

 you're going to make your changes， you're going to push them。

 and then when you get back on to make changes later， you're going to fetch。

 see what changes have been made， pull in the ones that you want and continue working。

And to sort of visually diagram this， actually。Try this out。Scalle draw， okay。

We're going to see how well I can write with this。 But essentially what we've done here is we have this sort of。

Cloud here。 This is Github， okay。KitHub， okay， we'll abbreviate it。And。

What we had was my machine and a Jays machines down here。That is a weird looking laptop。

 but that's a jas machine。And。Here is my machine。Oops。Cool， okay。

 and what we've had here is we've set up basically a two way street between each one。

 So initially remember J uploaded his changes， that is really bad。 Oh my God， okay。

 Jay uploaded his changes and then he he said， okay。

 go to GiHub and pulled them from there so then I pulled those changes。And then I said， okay。

 I made some changes， let me upload them from here。And then Jay got back and I said， okay。

 let me pull this。But you can see here this is right there's nothing that's limiting us to two。

 we can get whoever we want on here， all we need in common is GitHub。

 and then another or third person， fourth person can hop on， start two issue Street with it。

 upload code， download code， whatever they want。And similarly。

 there's nothing from stopping me from having multiple remotes here。 So maybe I have another sort of。

Remote here which is I won't even label that but let's say okay I'm also going to use this as some code maybe this is like start code that my teacher gave me right so you can see there is no limitation in either direction of what you're connected to you can have many remotes for a single repository you can have many locals for a single remote it's really just however you want to set it up but that also makes it very powerful and actually this is a kind of interesting aside we can even go directly between the two computers if they're set up correctly which。

Could be a little dangerous， A little bit of a hazard if I have access to Jay's computer like that。

 But this is how some things are set up where maybe I have， let's say， a server。

 And I actually just want to be able to directly upload code and down and download code from there。

 And I don't even want to mess with Github。 That could be done， But that's a little。

A little bit much， but this is fundamentally the relationship between your local and these sort of cloud。

 mainly GiHub。That went better than I thought。Drawing wise。Cool。So now that we've done that。

 now we've seen sort of how to use it at its core， right。

 GitHub at its core is just a way to share these files that's get compatible。

But now we want to take a tour of the website， let's see what else GitHub has to offer here。So。

I actually have about these slides here a second。At a very brief level here。

 let's just look at this repository that we created。At first we see the code。

 this is just sort of the core， if I had to split GitHub into sort of sections right。

 this area right here that's the core repository that is all my changes。

 it sort of encapsulates all of my Git stuff in one thing here's the people that are making changes here。

 the commits， here's data about the commits， that's everything。

 but then beyond that we have these sort of features of GitHub。

And one of these things that we mentioned earlier is this thing called issues， right。

 an issue tractor， so let's say I found a bug in the code。

 but maybe it's someone else's code don't really understand it。

 so I'm just going to leave them an issue I'm going to say this is how I created this bug。

 maybe you want to deal with it， maybe you don't。There's this other tab called pull request。

 which I'll actually come back to in a second， but this is the key。So of the key tool on GitHub。

 this is what I was talking about earlier when I said this is what allows you to interact with other developers really well when you say。

 okay， I want to merge my code in or I want to make some change， can you double check me？

And I actually really hate that the naming convention is a pull request on here。

 it's very sort of misleading， you think is a poll request。

 does that mean am I requesting to pull the code？I like to think of it in my mind as a merge request just saying。

 can I merge my code in？And it's not populated here Jen do you want to add Yeah one repository。

 so this is a blank one but I will show you an example of one that is very heavily used so I've gone to this site before。

 but this is the repository for the CSX website so the website that you go to to rooms above that is also all public code and that is in GitHub and so when you see it like this when there's a lot more code。

 there's a lot more features you can see how these features of GitHub are utilized。

One of them here as as I know was talking about was issues so again this is a list of all of。

 for example different problems I can see there's a bug here there' are some tasks for some Ts to do for example I'll open one this is an issue and issues allow somebody to write write a bit of a description about what might be going on so you can see that yesterday Chris Jordan said that there's an issue that certain for certain classes we're trying to sync the roster of a class into the website and there's a problem when you do that if the instructor has started to add grades into Can so that's just a bug that's happened。

 you can see says here that Chris Jordan has made a comment here's some here guess a explanation of what the problem is and and also maybe some potential ways to fix it you can also see here that he has assigned under a signees this is basically saying that all right I as Chris Jordan I'm asking for this person to fix it so he's put me there which means that I'll have。

I'll look to look at this later。But this is a very cool this is a very cool collection or this page is very cool because it allows you to really streamline a lot of processes that as a developer may have been in different places。

 so fixing problems is one in addition there's a really cool feature here called projects which I'll just very briefly show。

😊，And projects basically just allow you to lay out issues in a very nice visual way so these are all just like that list before those were issues。

 these are also issues here， they're just in a different orientation they're going in these different columns and you can see for example you know's here all the different things that have been completed recently here are some of the things that are currently in progress actually move this one and so you can move them in between these different columns depending on how far along you are working on certain things and so this is a really cool feature that because when you're working with a lot of people and you're working on many things at once this is a great way to keep organized and。

😊，Its this is also， I mean， all of this is free， which is a of great thing with GitHub is you don't have to pay to use like projects and something like that。

And also。As Noah was talking about with poor requests， and I'll hand it back to him in a second。

 here is an example of a current。Here's an example of a current one so you can see with actually you want to explain so pull requests as no was saying this is kind of a it's better to be thought of as a merge request because what's happening here is these group of people which I think are two of the Ts for 423。

 they have worked on something and now they want to take what was in their branch which was called you can see right here room reservation capacities and they want to merge it into main Now the thing is that since this code is public。

 what is on the main branch， this is what is currently live on the internet that users can see right the process for how that works will be getting to that in a future in a future lecture which we will actually be talking about getting uploading stuff online but here you can assume main is what's on the Internet what users see and they want to take the code that they worked on and。

it and combine it and merge it into this mean branch。😡。

And you can see this is the reason why we might need something like a pull request or as NoAah' saying a better way to think about maybe a merger request because in a very large project。

 let's say there are thousands of people I know that for a fact that there are I think 900 people who are currently have an account on this website。

 so if any developer could merge their work into Maine without asking for approval first there could be a lot of problem。

 somebody could accidentally delete a feature they could make a bug that breaks the site whatever。

 so it's very important that before they take the feature they worked on and add it to what everybody can see that it is approved and looked at by somebody。

And so you can see here that this is an example so this group created a feature they wrote a little bit about it and then you can see down here right I commented here I said this is looking great and then I gave some suggestions so you can see that I for example。

 added of a comment here and they can remove this comment from their code here there may be there may be a better way to do this to prevent errors and this is a great way for developers to communicate with each other。

 collaborate and also to get their code reviewed by somebody who has maybe been working in the code base longer so if you're working in an internship or something you'll probably be opening pull requests and your boss or your mentor will probably be reading over the code that you write and then giving you friendly feedback。

Emhasis on the friendly part you'll see。J is really nice there's this convention you'll see that's just knit that's short for knittp but it's like can we like something small but it's a nice way of saying things there is a level of like。

Don't be mean when you do this because if you go to some Gitthub reposs and you go back as a pull request。

 you'll see some people being very ugly and then they just get very defensive about their code。

 nothing really gets done if you do that。😊，But yeah， and so if you want to go further down。

 you're sorry enough if you want to take back over， but just looking further down， we see okay。

 great， so these suggestions were made and then these were carried out。

 removed to do and reduced font size， just what he said right there。And here's an example。

 and so it provides this very nice sort of linear history of okay， this is where we start。

 I suggest this， okay， these changes were made， and so we could follow it top to bottom in the order that had happened。

And it finally gets to a point where okay， more changes requested。

Going back and forth and then J signs off on it。 So he has approved this pull request LGTM that stands for looks good to me great work Jay being very supportive of the code here even nicer than most people and now there's this option down here change is approved this branch is no conflicts so these are sort of automatic checks done by GiHub so the changes are approved because if we expand one approval J approved those and this branch is no conflicts。

 this is a check that gets doing it saying， okay if I merge this code in with the base branch which in this case is main the base is what we're merging into is this gonna to cause any issues no right now can be done automatically so now all it's left is to hit that button and Github will actually go ahead and take care of putting that all together and essentially making a merge commit。

I will not click that button any questions on pull requests。All right。

 there's one other thing if there's time I would really like to show because I think this is a really great tool and it's also really helpful to visualize things。

I'm going to go back to the repository that we made here as an example so I'll go to my profile and whoa。

 not yet all right here， so this is the repository that we worked on is a demo。

 we have file and second file， and there's this really cool feature which is hidden in a place that doesn't really make sense and I don't know why but if you go to this insights tab。

 which you think would tell you about the about analytics about your repository which does。

 but there's something hidden in here called the network tab。And again， why it's called network。

 I also have no idea， but this is really cool because it actually gives you a visual representation of your GitHub GitHub repository just like the diagrams that we drew so you can see here that we have two commits that when I highlight over it it tells us what the commits are。

 I can for example click on the commit and you can see exactly the changes that have been made here。

 the commit message， etca， there's also you can see here the parent commit and I think there's also a timestamp that you hover somewhere here。

 yeah 18 minutes ago。And you also have the branch here， so this is really。

 really cool because it allows you to see the history of your project and all of the different branches that are currently on GitHub。

Now I'm going to show you one other thing， which hopefully this will not overwhelm you。

 but at the same time， I think this is really useful to see how far all of the things that we're talking about can really go。

😊，This here is the network tab and I'll see if I can make this a little bit bigger。

 This is the network tab of the CSX so you can see here we have a main we have mean which is what is considered to be uploaded to the internet。

 you can see we have different branches of people working on different features for example there's one for the TV screens that will hopefully be coming soon and that will be in the Excel hallway there'll be a nice display in the TV there's other features that people are working on but the cool thing is you can see I do not mean to do that you can see the history as we go back in time you can see these are all different these are different commits that have been added onto this branch but at some point I think yeah you'll begin to see that there are a lot of these and we actually clean this up there used to be I think at least at least 20 going down because there at some point there were up to 20 people working on the same time but you can see that yeah I guess the only remnants of what was there is here we cleaned everything up but you can。

See how complicated our gi histories can get and how many people can be working on things at the same time so if you're working on really large projects。

 you end up you may end up with a repository that looks like this with many different branches with many different features you can see certain things are being merged into each other and people you can see there's different people like them there's one person here。

 there's another person that are all working on different features simultaneously and so that is why Git is so powerful and one of the most useful tools that you'll get to use throughout your time as a software engineer or just computer scientists it's used everywhere even though least software engineering applications probably use Git。

I'Good to know。Okay。to so there's check here it says 10 minutes。

 actually would like to go a little faster around this because I'd like some time to discuss some things。

 see what you guys have found。 but yeah pretty self explanatory just hop on great scope real quick partner up here if you want to discuss find an interesting repository perhaps I known companies over 10K stars if you find somethings really interesting doesn't have 10K stars I think that also since I forgot to show what stars are if you go to any repository like Excel under code you'll see up here star you can see there's nine stars So as people see a repository that are really large that people are working on you'll have many stars I think one great example is this one here that just actually just there's a release you do not have to know what this is but you'll see here that this particular repository has over 24000 stars meaning that there are 24000 people who have started and therefore it's kind of saved so that they can very quickly。

access it。And so those are four much larger repositories that are。More。

 I guess more commonly used in the community。And feel free to also group up the submission allows multiple people to be added to a submission。

 so if you're working with somebody you can submit the same thing and just add both of your things on it and that'll be fine。

 so get a around fine。める。If you're not quite done yet that's all great you can still fill stuff out。

 but like we said， just get it in you're not like this isn't being graded super harshly just why do you find something cool but yeah let's start going around anyone who found something interesting。

 anything off of here， just your project in general， yeah just tell me something interesting。

 feel free to volunteer。I used federal summer of an internship I into the federal was trade。

Futtertter yeah， you want to explain in like a sentence what fluutter is you want to build apps？

wasビ think the she gets。So Flutter is a on top of another programming language it just makes it easy to make Yeah great great explanation。

 I think another powerful part is that it lets you write the app once and deploy any platform right Yeah cross so write one time and then you have an iOS and Android app。

Fun stuff， anybody else， any cool， let's hear something from this side of the room。

Awesome faker yeah， I don't know if everyone heard that。

 but a Python package lets you generate fake data to test your Python packages on that's great so like fake like names and stuff is that yeah。

 that is actually a big pain point sometimes generating fake data to test。Well， great， yeah。

 I'm glad you guys found some stuff we'll look through submissions to hopefully you found something cool。

 something that you think you can use。Because that brings me to this next sort of talking point。

 and this is generally， you maybe heard this term before open source， just who's heard of this。

 who knows what open source means？Okay， this is great。

 not many people Open source just means that the source code。

 the code for whatever project it is is open， meaning anybody can read it。

 anybody can you know take it， adopt it， use it however they want but just that the code is public that's it when you reopen source just think public code I can look at the code I could see exactly what how this piece of software works and this is in contrast to what's called closed source which is software that code that has been written that you probably use that you cannot see the source code for and this seems kind of counterintuitive first if you just think of it if you think of at the level like Python right well to run any python I need the Python files so like how can it be closed source。

 how can I not know the source code but this is more in situations where like you download a program that's like。

Pre-made for your computer essentially so if you think like Microsoft Word， something like that。

 that is made Microsoft code set and then they do this step called compiling which basically just turns it into code that directly runs on your computer that's essentially like code for your processor so it's not easily human readable at all that's what we mean by closed source。

So everything that you find on Gitthub， anything that you're able to search for is open source just inherently can see it code is publicly available and anyone can contribute to it。

 that is a big thing the open source it's not just it is at its like base level just the descriptive of the code is it open isn't closed。

 but it's also you'll see a very big community and that open source software sort of has this ethos of come use the code if you see anything that could be improved or you want to add a feature that you think other people can use。

 contribute， go ahead and write that code and just as we saw in GitHub you write the code and then you make a pull request for it on GitHub say okay I just made this feature。

 what do you guys think do you want to merge it in and this is sort of how a lot of code evolves over time you'll see rarely are any of these one things sort of built by a single person and maintained by them other people come in over time。

 they add bits and pieces and sort of you leave your mark on stuff which is pretty cool。Yeah。

 one cool one that I found like a few days ago is actually。

 let me see if I can find it and find it here。诶。Let's see Yes。

 so the official Wikipedia app actually for iPhone is open source。

 so this is all the code that makes the Wikipedia app work so this is another example of a pretty cool this is written in the Swt programming language my favorite I know NoA disagrees and they'll be some well we'll be talking actually in a few weeks about all the different programming languages and all these different types of projects you can do but this is an example you can see there are 116 different people who are contributing to this project and they have releases all the code is public。

 you can really go into anything here like there's like I mean you can see every every icon is available and and it's something cool because this is something that you would think okay well maybe only websites or maybe only these small little programs are open source no there are large programs including like an entire app that's on the app store that can also be open source so this is really cool and it gives you a lot of different ways to to potentially contribute to such a project。

😊。

![](img/9e054821bc5e5fad30182df511e3e5be_5.png)

![](img/9e054821bc5e5fad30182df511e3e5be_6.png)

Yeah， to go off of that， you'll see not only is like software that you're using everyday open source。

 but basically across any discipline that requires even a little bit of coding。

 there's probably open source stuff。 So if you think right software engineering right， here you go。

 here's an app they're perfect example。 cybersecurity。

 there's situations where people are writing code to exploit vulnerabilities and certain hardware and stuff。

 they also typically share this through Github。 you can go on there。 see that code。 AI。

 especially there's some other sites that sort of play a role。

 but like you know foundational' actually open up， I think。Laama do CPP is a oh。

 that just needs to that in Gitthub generally。嗯。For anyone familiar with AI。

 Lama is like the big like open source language model here 65。

4K stars and this is like bleeding edge AI stuff and it's all open source。

 meaning that anyone can come in， they can contribute it sort of helps the software grow and in case you can I'm a big fan of it because it is。

It's very beneficial Everyone sort of gets to everyone eats when the software is open source and I'd like to contrast that in a second to so one big example of closed source is like if you have an iPhone right now。

 the software that runs on there。 iOS is closed source。

 I can't get in there I cannot see the iOS source code Apple controls that and they send it to my phone I have no control over it which personally really irks me。

 I really don't like that， I think that if you have a device you should be able to control what runs on it right I'm not saying Apple has to share their source code。

 but at least give me the option of running my own， they lock it down a lot。

But so you see sort of this warring faction between open source。

 which is what powers actually a lot of the internet and each server that you go to is almost certainly unless it' Windows powered open source。

 a lot of apps themselves like the Wikipedia One open source and so I want to ask very quickly just the general idea here。

 what do you think the benefit of open source is versus closed source。

 anything that I didn't touch on and do you what do you think the benefit of closed source could be over open source because there aren't arguments to be made for closed source software。

 especially if you think of it from like cybersecurity sort standpoint of like hacking into stuff。

 just very quickly does anyone have a thought off the top of their head。

You've got like longevity and kind of community support。there are a lot of things。そうです。て乳の？

That is a great point。 Yeah， the longevity point of code。

 So right if a company makes closed source code and then they decided to stop supporting the project。

 which Google actually does a lot。 you'll notice， well okay I'm out of luck I was just using this whole thing build my whole business around it not what do I do but you're right when it's open source。

 people can come over， take over， maintain it stuff like that so in one sorry let me be very quick on this closed source it comes into play a lot with cybersecurity。

 which I mentioned that closed source you can't see the source code so in a way it's secure because you don't know what's happening so it's really hard to hack it but on the flip side。

 once hackers can like find stuff in there people who are like good hackers who are trying to find like good ways of protecting stuff。

 they don't have access to the source code so they're not gonna pay attention to it as much So when hackers do find a way to get into some sort of closed source piece of software it's not really combated by the good guys at alls if it's open source everyone can see the software it's usually good guys getting into it first so stuff is really secure in that sense sorry。

Jay's gonna be very quick here。 Yes， this is something and I'll take 30 seconds since we're running we're running late here。

 but this is one last slide and this is actually going to lead us into the next assignment and also the first discussion and project that we'll be doing tomorrow sorry next week in class that is the Github profile So as you know Github all of the there's so many different developers on there that is almost kind of like a platform for developers to also share what they're working on talk to each other etc。

 and what you all are going to be doing in the next assignment。

 which is also one of the official Github ones is designing your very own profile page I'll just go to mine real quick I kind of added to it for example for this class。

 but you can customize your page to talk about， for example projects you've done such as apps different tools that you have used or that you know about you you can provide different links here you can also see down at the bottom。

 you hears some pinned repositories of repositories that I have worked on bit you can actually also see。

So these are a number ofow that's kind of sad to think about actually there are 9000 or so commits in the last year most of them I guess happened in November and December so yeah there's two different ways to look at that but this is great because you can see this is a way to showcase your work and the assignment for this week is going to be creating your very own and since we didn't have time to really talk about it as much today I'm going to send out more detailed instructions later so keep on lookout for that if you have questions feel free to catch us will be hosting off hours tomorrow。



![](img/9e054821bc5e5fad30182df511e3e5be_8.png)