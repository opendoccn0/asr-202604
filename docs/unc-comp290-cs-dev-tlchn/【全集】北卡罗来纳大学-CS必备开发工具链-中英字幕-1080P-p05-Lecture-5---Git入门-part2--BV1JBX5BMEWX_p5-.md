# 【全集】北卡罗来纳大学-CS必备开发工具链-中英字幕-1080P-p05-Lecture-5---Git入门-part2--BV1JBX5BMEWX_p5-

All right， everyone， it is now 230 so we can get started。 Welcome back to Com 290。 This is lecture 5。

 we're going to be continuing on from what we were talking about last week with Git and expand your Git toolbox。

 So hopefully you'll be able to learn a little bit more about Git and hopefully recognize some of the things that you've seen in some of the previous classes。

The first thing are some announcements so because this is lecture 5 we have 15 lectures for CO290 so we are nearly onetd done which is kind of kind of exciting。

 I don't know if you think it's been really fast or really slow but that's kind of our pacing so far there will be two assignments both of them one of them will be very short and they are not going to be due because there is a wellness day on Monday we're going to adjust the due dates accordingly so these will come out in a canvas announcement I expect one of them to be released later this afternoon and then the other may get released tomorrow there are a few announcements for different events that are happening on campus the first one is I don't know if you all have gotten an email but there are a lot of events hosted by Google at UNC this week so the department I think sent this out in an email if you didn't get it though the information is here and when we upload the slides to the website you will also be able to access this so these are different career events for。

You can see there's in fact tonight at 6 pm there is an interview workshop located in SN14 there's also some other things here。

 I think a lot of these arent waitlist but this one at least there is a lot of space so if you're interested in potentially learning more about software engineering roles and careers including at established company like Google you highly recommend checking this out there is no limit for there is no limit for experience so even if you are only in 210 or even in 110 this still would be interesting and you may learn quite a bit by attending。

So the link will be provided in the slides that'll be posted after class。

 I promise that this time the slides will be posted very timely and will be out immediately。

 and also you can check your email from KMP and he probably sent this out。

Another thing is that the Carolina data challenge is coming up at the end of the month。

 so if you are interested in learning more about data science。

 this is a weekend event so you can I think there might even be still space open if you'd like to sign up so that you can do so I think the slide for this was in the previous previous week and if you go to the CS department's website it should be right at the bottom with the text Carolina data challengeenge for the events。

So we're going to get started here with a little bit of review from what we talked about last week so we talked about Git the purpose of it and how it is a version control system we also talked about how we can create Git repositories inside of a directory that allows us to track the changes of our project using remember the get init command that we discussed and we talked about that our repository this timeline that represents how our project changes over time is kind of broken up and denoted by these commits so we have commits every so often and commits help us to keep track of the changes that have occurred in a project between one commit and the previous one or whenever the project started so for example here you may see that there's this commit right here it has an ID of course。

 it's a very long ID but just for the sake of sake of ease we've shortened it to four edit。

3D51 and you can see that this particular commit follows this one right here。

 which is one FA and two changes have occurred since then in our project right so we added here a script a script P file there's a key on this side which is really small but in some of the later slides that made it bigger as it's easier to see and then we modified a main P file and so all of the changes that have occurred from here to here are saved in this commit we also talked about how commits are very similar to kind of that idea of checkpoints we used Mario as an example where you know it's easy to if something goes wrong in your project。

 you can you can go back to a commit and kind of treat as a checkpoint and start from scratch so that allows us to prevent any and if we're coding and we break something instead of trying to undo a bunch of things and figure out what we actually did we can just revert back to a previous commit so all of that is review here。

This piece is also the slide again from last week where we talked about what actually makes up one of these commits。

 so you saw previously that we talked about changes right we said that from the previous commit we made these two changes that's obviously kind of the main piece of a commit。

😡，But in addition， we also we also include a message。

 a commit message that helps us to specify in a more human readable way what changes have occurred since the last commit and also there's some information about the author and the timestamp So again。

 this is really， really useful if you're working in large projects where you're working with other people because if and I think we use this example last time too。

 if you are working with somebody in a different time zone and maybe you're going to sleep and they're waking up and they don't have a chance to message you to see what you did because you were asleep。

 you can look at the commit message。 and this will tell you what they actually did if they wrote in it correctly。

 there's also an author which helps to specify who made those changes So this slide is a this is a rehash from last last lecture。

 Does anyone have any questions on any of these basic。Basic concepts with get commits。All right。So。

I encourage you， hopefully this is large enough， if it's not for anyone in the back。

 feel free to let me know and I'll try and make it bigger。😡。

I I encourage just like how we have done in the past where you can work kind of in in your groups。

 I think in the case where there's only one person in the group feel free you can go together and just try and work through this you can either you can either do this on your computer or you can just think about it the main thing is we want to try and see if we can create this diagram similar to the one that we did here。

 which represents all of these commands when we run it so you can talk with each other if you have like an iPad or paper you can try drawing it out otherwise feel free to just talk through it。

 but spend around five minutes on this and then I will try and draw this try and draw this on the board so you can try and talk with each other。

All right， so when we you know we are currently in a we're in some unknown directory here。

 you can see that I never I didn't really print out PWD so you don't really see what the working directory is。

 but we do make a folder and CD into it so you can assume for the purposes of this that our current working directory is going to be something like there' be there's going to be some file extension before this and then we're just going to have this folder are warm up。

😡，So we'll have this four folder warm up in here or this directory and that is kind of our current working directory from this step right over here So you have this CD warm up which is right here we create a new folder and we seed into it and now we really get started with our with our steps in Git so the first thing is that we create a git repository so we have this git in it now if you're in another class like comp 423 or something even higher。

 we are a little bit more specific in how we actually diagram this but for the purposes of this purposes of this we can do this a little bit more in a free form way I'm just going to draw a box here if you don't need to this is just representing that this is my repository and then inside of that is where I'm going to do the traditional diagram that you've seen in some of the previous slides I'm just doing this as kind of a step where so you can see step by step what is happening and。

I've had froze， which is all right， there we go， so get in it oops。

Gt in it will create our Git repository which you all probably talked about and then the first thing is that we have this echo sub right and we move this。

 we use this the greater than operator， the pipe to actually it's not the pipe。

 you know what the technical term is for it？yeah， output redirect。

 We're going use this to redirect this sub word into my high dot txt file。

 So if you remember from the last lecture， we use this quite a bit。

 this convention where we have echo and then we have some text and then we redirect it instead of printing directly out to our terminal output。

 we take it and we simply move it into a file。 So that is what this symbol does again。

 this symbol takes the output of a command。 in this case， we have echo s， which if you remember。

 just reprints out that text to the terminal。 and we take that output and we redirect it basically into a file。

 So in my terminal， if I were to and I'll kind of draw I'll draw another box here。

 which will actually represent what what my folder looks like。 So sorry that is。Good。

 let me see if I can。 There we go。 So we have another box。

 and this will kind of be my warm up folder。 That way it's easy to see what my files are actually looking like。

 I don't know what is happening here to my there we go。 Okay。

 you can kind of imagine that that's a very badly drawn folder with the little folder tab。

 And the first thing that we did remember here is we wrote this text up to high dot Tx T。

 So I could draw just for the example， I'll draw a new file here called high dot Tx T。

 and I have the text sub。😊，So that has been added here。And that is this line， so that is this line。

Is there any questions here with the output redirection， how we created that file？All right。

 great and so now we have this Git ad right so if you're a member in the previous lecture。

 we use this ad keyword to create a we were adding changes to like a draft commit the official term for this is the staging area or stage so if you see that written anywhere you kind of have this another box I think I'll draw that to the side here。

Again， these boxes and in the kind of the layout， you don't have to worry about the specifics of this。

 but it's good to kind of have a mental model of kind of how things are working。

 So we may have a stage， so this is stage。It's not buding me。Stage。And this is， again。

 kind of our draft commit， so draft commit。That is how we can kind of think about this right now。

 and we added， we said get add high dot TXT， so does anyone have an idea of what this should do given this layout？

😡，With the hint maybe that remember that the add command will take changes that we make to a file and add it to our draft to our draft commit So what might we want to include here？

Yeah yeah hiD TXT exactly we would add the change that we made so we added this file and I'll kind of denote this like with a plus。

 so we added HD TXT right so this is a change that we made to our repository。

 we created a new file and now were adding it to our commit。

 meaning that the change that we made we wanted to be part of the commit when we make it。

Any questions with this？This is the main piece about Git which always confuses students。

 including even in the higher levell classes， kind of the separation between the staging area and the actual repository in the sense that when you do Git addd。

 it doesn't automatically make a commit right we're only working with the draft commits like a draft here again the technical term is stage but it's easier to just think of this as the draft commit so we haven't actually saved our work yet。

 we're creating a draft but we haven't actually created any we haven't really created any commits yet。

Okay how does that sound like thumbs up middle down？Okay， good， good， perfect。

So that is the only thing that we added， and then we ran Git commitit， so there's Git commitit。

 and that is where we actually create a commit in our repository。😡，So when I create a commit。

 so I'll have a commit right here， so this is a commit。

And you can imagine kind of like in the diagram， I have this。Sorry， my iPad is frozen again。

This is what happens when you update to the new versions。We can imagine this was our get in it。

 and just like before right we kind of had a line to our commit。

And I guess you know what for the sake of this， I'm actually going to use the same representation as what I did。

 so I kind of have this flag， I think that'll help to make things a bit more consistent。

And remember that every commit is associated with some ID， right。

 just like if I go back to the slide over here。😡，If I can get to it。Everything is。

 everything is breaking right now。 Alright， there we go。 We are there there。

 So remember how we have a， we have an idea associated with every commit。

 This is auto generated by Git。 So Git is going to create this automatically。

 So I will I'll add here in my diagram， some random I D。 So like1 C 2。😊，I know that that's really。

 but the ID doesn't matter so it doesn't have to be readable and then the changes that have occurred since the previous time。

 what do you think I would add here， so remember in our here we had these changes that we kind of represented on our line。

 what would I add to my diagram kind of in that circle the Venger there？😡，Any ideas？Exactly， this。

 this change right here， because these are the changes that we want to add to our commit。

 so we will take。😡，The high dot TxT， and we'll say that that happened right here。

 so this would be plus high dot Txt。So that change has happened in our project。😡。

Between when we created a repository and when we created our new commit。Any questions？All right。

 now what happens is when we create a commit， right we have saved our draft。

 so our draft becomes a commit， that means that we erase everything that's in here。😡。

And the reason is is because once we have saved this high dot TxT and we have committed it。

 we no longer it's not going to be part of the next commit because it's already been saved so we can remove that from our draft。

😡，Now let's look over here。😡，At our next line， Hello world。

 and then the double arrows into high dot TxT。😡，So if you remember the double arrows appends to a file and the single one overwrites。

😡，Yes， right。 Yeah。 Okay。 That's I also get confused sometimes as well。 So we added up here。

 and now we are trying to concatenate world to our file。 So what would my file look like now。

 What would the text look like after this is run。😊，Any idea？Yeah。😊，Exactly， yeah， so we've had。

Subworld here。So， okay。Yet we have subworld that we've added and that takes care of this line。😡。

Now we have the second line right here， how Echo Cook into food。ttxT。

So what might happen after I run this line？😡，Yep， looks like this is still recording here。 Yeah。

 al right， everything's recording。 Sorry about that。 So， yes， you're correct。

 We create a new file right here called food dot T X T。Sorry， what is happening again。All right。

Here we have food do T X T， and we have this cookie。In there， Okay， great。 So that is now done。

All right，We now have this line Git add food dot TXT。 So what does this。

 what would this do if if we looked at our previous step and we had this Git addd high dot TXT。

 what happens now or what would I add to my drawing based off of just this line。😡，Get add food dot T。

 X， T。Yes。Exactly， we put it in the draft commit， So we examine what change has been made since our previous commit where we added a new file called food dot TXT。

 and so I add food dot TXT。Just like so。Now。I have my final line， which is to add a new commit。

 so we have Git commit M， we have a message that says second。

 and we're going to add it to our diagram。😡，So。I will add a new commit。系。All right， there we go。

 Add a new commit。And I can give this any ID， like I'll just give it 111 and what is the change that has occurred since？

Since then。What would I add in this circle？Oh， sorry。 where yes。Yes， foodt TXC is added。Now。

 this should。Raise a question if any of you have been paying attention。You see that we have added。😡。

H dot TxT and we have added food dot Txt， but you'll notice that in the line above here with this echo right we modified this high dot Txt file right this high dot Txt added this world text in here yet we didn't specify that we we didn't specify that we actually modified that file in our our in our commit history and this is a key thing to keep in mind right even though we modified a file that was previously added to stage so we modified high dot TxT and remember we had plus high dot TxT here right before。

😡，When we made that commit， which we did here， we clear our stage。

 so we no longer that hide dot TxT is no longer in there， right's it's completely blank。

 And so we only added Ho dot Txt。 And so our commit history here is only going to include。

The changes that added sup and that added cookie， but not that added world。

 because we didn't add it to our draft commit。😡，So is a。

 this is where things get a little bit a little bit weird because we have in our actual file。

 our file is showing subworld and food。tTHT is showing cookie， but in our commit history。

 that change is not actually there。😡，The reason is is because we didn't add it to our commit。😡。

So we only added these two changes。😡，And so that is why this is a common。

 this is a common problem in as you're working， even in even in your classes， as you're taking them。

 you may only add certain files。 you may forget to add all of your changes。

 So then if you're looking at your get history later， then if I were to， for example， you know。

 jump back or give this to somebody else and they were explaining the repository。

 they wouldn't have this， they wouldn't have this world text added to their file because this was not saved in our。

 in our timeline that we're making right of the history of our code。 So the key thing is。

 is if we want to avoid these problems for this， for the sake of our。

For the sake of our beginning work， we're going to assume that for the most part。

 we want to add every file to our to our repository。

 And so a very easy way to do that is just using Git add。Dot。😡。

RightSo you'll see this a lot and as you're working with your as you're working。

 you'll probably start getting， this will become muscle memory because this dot is going to add all of the files。

 all of the changes。 remember what dot is right this is our this is referring to the current working directory so it's going to add all of the changes right in our in our directory so that includes both。

Editing high dot TXT and creating food dot TXT。So when you're working on projects。

 it's very useful to use this command and add dot instead of adding every single file manually。

 because if you add every file manually， there's a very high chance that you may accidentally forget to add a file and that may mess up your commit history。

😡，Are there any questions about this。Yes。😊，Good question， yeah。

 I probably should have improved the question。Yes， okay。 yeah。

 the question for those you didn't hear it was we added these commit messages， right。

 this commit one and commit second， where are they in our diagram And technically。

 these are actually part of these are part of the commit。

 So you could include text like this thats that says commit one， So commit。One。

 and you could have second。These are in the purposes of our diagram。

 these are technically part of the commit so if you are working with Git。

 you will see these messages in our diagram since we are only including the IDs。

 at least in the previous version we didn't really include these we can kind of just keep them off to the side but yes they are there so that's a very very good point they are part of every commit and you can choose how you would like to diagram this you can either like put it above。

 you could kind of have like an arrow saying this to the message。

 you could even include it inside the circle if you want to include both the ID and。And the message。

Good question。All right， any other questions about this？Alright。yeah。

 okay So can anybody think that I mean， we'd see that there's some awesome issues with our stage if forget to add files。

 Why do you guys think that is， So is there what benefit comes to mind for having a stage versus just commit directly adding everything that you made and what disadvantages are there。

 So let me phrase that again this could have been made where it's just when you do get commit and whatever it'll automatically take all your change files。

 all your added files and put all those in the commit。

 But as we see it's a two stage process we first have to add the specific files we want and then commit what do you think the advantages of this process are over just directly committing any changes。

Are there人。What are the disadvantages too。You could just shout out。Just whatever comes to mind。

you quickly check all your files before you upload it's basically in case like making sure there's something left over。

YouBaically you implement future merge extent。Yeah。

 that's good to summarize that that's just like you can sort of see quickly what's going be in your commit before you make the commit that's a good point thats sort of that's the point It sort of acts as like a temporary intermediaries you can see okay what exactly is going to change and there might be a situation where you're working maybe're testing out little things and you've changed file files but you're like oh I only actually want to save this one thing actually happens a lot And so by allowing you to only add that one file。

 it is much easier because otherwise you can all your changes in one go so yeah that is the benefit that's why the system is like this。

Yes， and also I will also point out because this is jumping maybe slightly ahead。

 but also in some projects， for example， a common one is actually these days with chatttBT and openaiI right so you can actually in a Python project import chattBT and you can use it inside of your python code however。

 in order to do that you you have to supply what's called an API key which is basically a password that is given that you pay for right so you pay for this access。

 they give you a password and you have to put that password into your code so that that you can use you can use your project and you can actually your code will run and the problem is that because that is a paid like that is a paid password basically to run chatGBT if you were to add this to your commit history by just adding all your files in you will find that that is now public that is now public So if you're sharing your code with anybody even if you delete it later。

 it still exists。existsists in your history so if somebody really wanted to look through and find and steal your password and start charging you。

 they can right and so that's that's another common case here is being able to pick and choose what files that you add so for example you may create another file that just has that password in it and don't add that to your to any commit so you just you keep that out of your history entirely when you do getad you ignore that file and then you add your regular code so your password is no longer being uploaded to get and maybe that only stays on your computer and later on you I think we may talk a little bit about this and how we may get that you may actually have an example that you'll see where we use this but that's just something to keep in mind as well so in addition to checking your work and making sure that're only sending up the code you want another key thing is if you have sensitive like sensitive passwords or information you don't。

I necessarilys want that in your Gi history。That's a great question to bring up。All right。

 any questions with this example？All right。Right， okay， so let's go through。

So we finish this example and I'm going to now introduce the next big concept for Git。

 this is probably one of the most used used ideas and this is called a branch okay so a git branch now a branch is simply just a label。

That is attached to a specific commit。So what happens here is by default。

 Git creates a branch called Main， which is just a label that has the text main on it。

 and it it points it to a commit。Now， another thing that we kind of lied a little bit to you before where in this example。

 we showed out head is just pointing to is this pointing to a commit actually。

 the way that and we wanted to we wanted to show this first so that you kind of have an idea of what head is actually talking about and how that's pointing to your most recent commit but in reality head actually attaches to a branch it always attaches to a branch so I am currently on what is known as the main branch where main is a label it's just a label。

 a lot of people get confused because you branches you think of a tree and you think of that you know if you have all these different kind of all these different。

I don't want to use the term of the definition， like all these different branches。

 but different offshoots right of your history。 And you think that that entire offshoot is is a branch。

 That's not necessarily the case。 A branch is just a label。 So， you know。

 that's the key thing to remember when we talk about a branch。

 You can kind of think of this like a sticky note that you're putting on a commit right this is a label for that commit。

And that's all there is actually two branches。 So branches。

 they stick to a commit and you also have head where head is attached to branches specifically not to a commit。

 So right now we're looking at our code is on what we know as the main branch。 So there's a branch。

 which is pointing to this commit and head is pointing to this label。

 So it says that I'm currently looking at the code that is marked with this main branch label here。

Are there any questions with？What a branch is。All right。

 so I know that this is very this may seem a bit weird。

 but what we want to emphasize a branch is just a label that is attached to a commit。

 there's nothing more there's nothing more fancy about the definition here。

 that's really all it is okay。Now， the key thing is another thing with branches is that if I'm on a certain branch。

 so let's say head is pointing out my main branch， which is my main my main way able to attach this particular commit。

 if I create a commit。Now， remember just like in the past， we just added to our timeline。

 so we go here， we would add a new a little fine post that's a new commit。

 but what happens is when we do this，😡，If head is pointing to a branch。

 the branches we're working off of this label moves to the new commit that we make so for example。

 if I create a commit with the ID of all eights right so you'll see that before I was like this I was working maybe I was making some changes here like I'm adding deleting files and I make a new commit。

That new commit， once' once it's made， the branch may and this head label move with。

Move with my progress。And it may seem a bit weird to think about this， right。

 like if you're making a change and then you save it， your current project。

Is going to be the changes that you made are going to be what you actually see in your folders right so just like before in that example with that we drew out when we added that high dot Txt file then we committed it that change doesn't disappear it's still in our folder that changes is what we've made and so what we're looking at then remember head is the label of what we're looking at in our actual project that should ideally move with that shouldn't add to the new or move to the new commit because if I make a new commit that means I made a checkpoint I' now at that checkpoint and so head should move。

If you want to think about this in Mario terms again。

 if you have two different right checkpoints in Mariio， just by hitting the second checkpoint。

 you don't tele for back to the first one right you stay at the new checkpoint that you head so it's kind of the same idea here so head moves over and the branch that you're on also moves over so head because head is point to go up bridge and head is now moving so everything moves over to our new tenant。

Are there any questions with this idea of how would we create a new commit head moves along with it？

All right。Perfect。So we talked this was a bit of a review from last time as well， this piece。

 where we use this gett checkout command。Does anyone want to remind remind everyone what get checkout does。

 So in this case， I have get checkout I have this I。 What would actually happen if I ran this。

If I ranm this line in the turn。Yeahや。😊，Makes a new brand close， we're getting to that。

Any other suggestions？Exactly it moves head over to this commit so what that means is you can kind of think we have this word checkout right like if you are if you're looking at if you're looking at a store and you're like hey。

 check out that new store check out that new cafe you probably you go over there right you check it out it's the same idea here so when we check out a commit head which is remember what it's the label of what we're looking at that's going to move back in time。

So you can see if I run this， my head now moves back to， in this case。

 this Jordan moves back to commit 3D51 because now we're going to we're checking it out。

 we're taking a look at it here。Now， you may think that okay， well。

 you just said a few minutes ago that head is supposed to be pointing at a branch and not a commit。

 Yet now we're looking back at a commit。 and that is still。

 it is still true that head should be pointing to a branch。 This does work。

 but you're going to get the really scary error， detached head state。 now detached head。

 We can actually， we can kind of talk about what this means。

 detached head means that head is now detached from a branch。 It's not pointing at a branch anymore。

 and it's looking at a random commit where a label is not attached to it。 So you can see here。

 we checked out to。Do this ready commit and head is no longer pointing at any branch。

So how do you think we may want to fix？This particular problem。

If head is supposed to be on a branch and we moved our head back。

How can it be dead such that head is now pointing out a branch again？😡，Any yeah。

Exactly right you can create a branch so branch main is automatically created when you start a private。

 but you can add your own branches and if we're told that head is supposed post to point at a branch。

 well we can just make a new branch where we are and that should solve this problem so to do that。

We have so we checked out already。 We have this very nice command。

 and this will be updated as well in that document that I shared over the weekend。

 where we have these different where I wrote all the commands。

 we have this Git branch command and Git branch is actually going to create a new branch where we are。

 So you can see here I'm at this commit。 I'm creating a branch called W。

Now there's a little there's a note here because this is something you'll see a lot W stands for work in progress。

 so as you're you know working on something maybe maybe you're trying to experiment with something in your code a common afternoon people use is with work in progress so if you ever see that that might be what。

That might be what it stands for。And so you can see when I run that。

 what's going to happen is I'm going to have a new label， a new branch。

 attached to this commit with the name width。And now head is going to point to that branch because we're still on the same commit。

 right， And so that solves our problem in terms of。

It solves our problem in terms of now head is pointing out a branch。Any questions on。

Creating branches， the detached head state， et cetera。All right。

So now you may be wondering how do I switch between branches， so I'm at width。😡。

And just like how I did get checkout to find a specific commit。

 how can I change which branch I'm looking at so if I want I'm currently at this WI。

 I'm at the commit where the WI branch is attached to it。

 what if I want to jump over to me and move head to our main branch？😡，Well。

 we can use the Git switch command to switch our branches。 So if I'm currently at my whip branch。

 as you can see， because head is attached to W and I run Git switch main。

 I'm going to be switching to the main branch。 that's going to look at all my branches。

 It's going to find the one that the same name。 and it's going to take my head and move it over there。

 Allright， so。😊，You'll see that when I run this command， Chris Jordan will automatically。

 he goes from W。To me， we've switched branches。 And so our project， the， the。

 the code that's actually in our folders is going to change to represent， you know， the， the。

To represent the progress that our timeline shows。 So what I mean by that is if I'm here。

 you'll see that I have these three changes that are currently showing in my project where I added my main file。

 I added script， and then I modified main。But I made these two changes where I delete main and I modify the script。

 I did that in the future， right， So this is one checkpoint。

 which is placed before that stuff happened。 And then when I switch。

Then it's going to change my project so that it reflects these changes。😡。

It's like if you're on a timeline， I don't know if Google Earth still has。

 but here's usually like a timeline of the bo where can go to previous years so if you're at a building and you scroll in the past。

 that building will not be there， it's kind of the same thing here so if you scroll back in time。

 your code is going to look how it did in the past when you scroll to the future it's going to show or to present it's going to show what your code looks like at the present time。

So did everyone understand that， the connection to kind of how this is similar to a timeline and scrolling through that？

Yes。😊，这一水。嗯哼。😊，Can I only be。On one commit。Yes， yes， yes， so yeah， bridge can only be on。

 it can only be one company， yes。Any other questions？All right。45 okay good。

 I want to make sure I'm going too slowly all right。

And I also show here just switching back and forth， right， So switch main， switch width。Allright。

 now remember this， this is kind of we modified this a little bit。 This is the last slide last time。

 which is what happens if I start making changes from any previous commits。

 The only difference here is now I actually have actual branch labels。 So what am I saying here Well。

 I am saying that if I'm at my you know I was at mean， I switched to W。

But then what if I change my code here and I make a new commit？😡。

What is going to happen because here I've already made these changes， I've modified script。

 I deleted mean up pi that is happening between these two fairs。 but what if I say instead。

 okay instead of this happening， I'm going to do something else。

 let's say I add a new file so in the end what my timeline looks like is there's now a branch off of it。

Right so。It kind of looks like that， I'm going to uncharted territory right beyond。

 I'm breaking up my timeline here。Now I will point out that actually I'll just go next I'll go to the next slide。

 so this is another representation which is if you saw I was starting to draw it。

 but then I went back to flags instead of drawing flags a lot of times and now in other classes you'll just use circles to represent each of your commits the flagpost is kind of reinforce that checkpoint type of idea but now I think you all are a little bit more familiar with that we can move to this more standard representation where you have circles so you can see these are different commits and these commits this is the same thing here where our changes we have our branches and main。

So now what's happening is let's say I'm making changes， so I'm at this particular commit。

 and I'm at this kind of point， and then I start going in a different direction and I start making different changes。

 but what's going to happen？Well， let's create a commit。😡，And you'll notice now that I have a commit。

That is no longer on my main timeline， have my main timeline down here and have my main branch。

And then here I made changes。From this point， so right this is the point where I started and then I make different changes than the one I made over here。

Well， if you remember that just like in the beginning， all the way back， if I go right here。

 remember how when we create a new commit， right， it moves our branch label and it moves head along with it。

 right， so I've created a new commit， main and head has moved over。 Well， when I'm here。

RightJust like here， remember head and whip over here， but then if I make a new commit。

 the head and the branch it's attached to is going to move with me to my new commit。

 so I now have this new commit right here for BC3。😡，And width has moved and head has moved。Alright。

 so now I want to show， actually before I do that。 Any questions on。

On what's happened on this diagram here and what has happened。

I don't know if anyone watched kind of or has has kept up with any of the marvell movies。

 but you know there's in that there's a multiverse and the timeline for branching and everything。

 you can kind of think of that here where you have these alternate realities。

 And that's kind of what's happening right， Our code now has alternate versions of itself。

 depending on what kind of branch you go up。And that's the key thing you' notice I'm using the word branch because in a timeline right things branch off。

 that's why the terminology is a bit confusing because we say branches all right are these labels that are attached to commits。

 but also just like a tree tree branches right we're branching off the when we say branch like W。

 the W branch or the main branch， we're talking about the label。

 we're not talking about the entire the entire like this offshootle so when we say W we're not just talking about this line and when we say main we're not just talking about this。

 we're just talking about the commit that it's attached to。Okay。

So I want to move into an example here， I think I should have time for this。

 so let's go to my terminal All right so this is something that you do not have to necessarily follow along with because you won't have but if you would like to still watch along I think this will help to connect things so we'll actually see this happening in our code。

So what I'm going to do is I'm going to go into my setup folder for today。

 which is lesson5 in the comp 290 folder， and I'm just going to type in Ls so that you can kind of see what what I have in this folder。

 So I have a file called feature a do pi so I can think of this like a new feature to my to my app。

 I had main dot Pi and I have script dot Pi and I can open this in VS code just to show you so what you can do is you can type in like PwD and this will give me my entire path like this。

 and I can go into VS code here。 So visualual Studio。



![](img/8cdd80ebc98528567f1c92dbdb25ca6d_1.png)

Ignore ignore this， let me close that close folder， Okay。

 so when you open the guess code to look like this and there's this open button here。

 is that what youre okay？

![](img/8cdd80ebc98528567f1c92dbdb25ca6d_3.png)

If you press open， now it you can also just navigate it too manually。

 So you saw that I mine was users。 My name， Com 2，90， lesson 5 right here。

 And I can just press open so you can see what my code actually looks like。 So I have， yes。

 I trust myself。

![](img/8cdd80ebc98528567f1c92dbdb25ca6d_5.png)

All right， so this is what this looks like here。 We have three files。 I can open each。

 and you can see this is very bare bones。 We have print feature A。 we have a comment here。

 We have main dot Pi， which just says hellello world。

 and we have script dot Pi that says running script。😊。

Now a cool thing in VS code is you'll actually notice down here it should tell you what branch you're currently on you can see there's like this little get icon and then it says main so it's telling us that we're currently on our main branch and you can actually see we have create a new branch we also have that checkout detached remember this is our Git checkout where we can check out another commit and it detaches our head。



![](img/8cdd80ebc98528567f1c92dbdb25ca6d_7.png)

But let's view this in VS code so sorry on VS code in our terminal。

 So you remember I think I have it here somewhere。I have way too many windows。 Let's see slide show。

Yes。Remember this from last time this is our I hope I showed this last time I did right Yeah。

 this is the this is a random meme， but it's somewhat helpful for remembering the get log command。

 which allows us to see our gi history and we can add these different flag so all'll decorate one line in graph just to make it look prettier and be easier to read so I can type that in here so I'll type。

😊。

![](img/8cdd80ebc98528567f1c92dbdb25ca6d_9.png)

Where's my mouse。 Okay， get to log， and then I'll write this out So it's all。Decorate one line graph。

Like so。 these are all the different flags。 And where I press enterer。

 you'll now see a representation of what my get commit history looks like。

 So you can see that I have these four commits and it's going from oldest at the bottom to newest at the top。

 You can see that I have a branch called main， which is pointing to this C25 E7。

6 C2 command or commit and head is pointing to it。So because head is pointing to this branch。

 it means that I'm currently looking at it， that's what my files are in the state of this commit。😡。

Now you'll also notice that I have another branch down here which says W。

 so I have two branches and this is I already I made this for this lecture so you can see this is kind of a similar thing to what we had before we have a main timeline here and then we have W。

😡，All so now what if I try and do the same thing where I go to WI and kind of I branch off and I start editing my files？

So what I can do is I can first I need to move right my head from main to W。

 so does anyone know what the command might be to switch my branch from main to W。Yes。

 exactly switch， so we say get switch， that is for switching our branch， and then we type in width。

And it says switch to branch width。So if I were to run this Gi log again。

 you'll now see that head is pointing at the W branch。



![](img/8cdd80ebc98528567f1c92dbdb25ca6d_11.png)

And you'll notice that when I jump over to BS code， notice how feature A dot pi is now gone， right。

 because I created that。 If you look at my commit history， you can see I created feature a here。

 So this is further in the timeline than where I am。 So that file is now gone。 right。

 It's not there anymore。 we can get it back by switching to me。 So if I I'll just show， for example。

 get switch。

![](img/8cdd80ebc98528567f1c92dbdb25ca6d_13.png)

![](img/8cdd80ebc98528567f1c92dbdb25ca6d_14.png)

Ming。You'll see that now feature A is there again。😡。



![](img/8cdd80ebc98528567f1c92dbdb25ca6d_16.png)

So this is the cool thing about Gi and how we can traverse the history of our project。

 but let's switch back。Sorry， get switch。Whi， all right。

 I'm going to clear now just so that we are a little bit easier to see and let's modify one of our files。

 So let's say that I create a new file， actually。

![](img/8cdd80ebc98528567f1c92dbdb25ca6d_18.png)

I'll do that right here。 So's say new file feature B。I was going to do this using the command line。

 but I think it's easier to just see it this way that way I don't over overload too many things on you。

 let's just say say print， whoa， all right， print。嗯。Feature B， yay。 allright。

 So we have now added this feature B file to our to our our our folder here。 And now in Git。

 what would we have to do to add this to our stage and and commit。

 I pretty much just said already in my in my description。 But yeah， I'll just already。

 it says git add right？ So we can add our file manually， or we can just type in gettt add dot。😊。



![](img/8cdd80ebc98528567f1c92dbdb25ca6d_20.png)

RightNow again， I want to emphasize this Gi status we showed last time you can see here that it tells us what is not in our stage right now。

 so we modified feature B dot pi， but it's not part of that draft commit Now we can add it by doing Git add dot。

And if I type gi status， you'll see now it is there。 So now it's green。

 it says that see changes to be committed。 and we have feature B dot pi there。So let's make a commit。

 so we're going to have Gi commit。Let's supply a message for add feature be。

And you can see it says add feature B， one file changed， one insertion， we added feature B。So now。

 what would it look like if I did that to get log， so get Lo？喂。You'll now see that。

There's kind of this weird it looks it looks a little bit weird。

 but you can kind of follow it that we have this was where we started。

 This is where W used to be right， createate scripttop Pi， and then we added a new commit。

 which was addd feature B。 And so you can see there's these two different lines we' branched off。

 So and our previous history just went to create feature A and modify feature A。

 but since we were here， we instead instead of following this。

 we created a new commit here for ad feature B。So how does this look in does this make sense as to why we have this representation？

Perfect， all right。So now the question naturally follows， let me see if I can go back here。

Right this is kind of my representation that should be very similar to what is actually what was on the other thing just with different IDs。

 so I'm now let's say I'm working right on something I'm adding this feature B。

 but now I want feature B， I want the changes that I made to be added to my main history。

So I want my main branch to not only have the changes that I made here。

 which in our case was creating feature A， but I also want it to include feature B。

 so my final version that I want right where main and I'll go back here on this side I had feature A and I want both feature A and feature B to be together。

IThat's the ultimate thing that I want in the end， how can I do that？Well。

 there is a very cool feature in Git and why Git is。😊，So useful called the get merge。

And what GiMG does is it combines two different git histories together。

 so we can call like our main right here， this was different， a different history from W。

And we're combining it together。Such that the changes on the whip branchch and the changes in Maine are combined together and。

And they're both in the same。 they're both in the same commit， and now both of the changes are there。

So we have this thing called a merge commit， which has two parents。

 so you know typically every commit points to just one other item。

 but a merge commit points to two because we are taking two different histories and combining them together right so we have。

5 B23 and the 7342， we want both of these to contribute to my next commit here。

So I think and Noah may actually also be able to talk about this a bit。Why is this so useful Well。

 you can imagine just like as we have talked about in the past。

 you may have one person working on one feature like maybe you say， okay I don't know Noah。

 add add a button right on the homep page and then maybe Chris says you know add add a header onto another page and we're both working at the same time on our project we are working maybe in different in two different branches so maybe down here is my work that I'm doing and then up here is N Noah's work that he's doing but ultimately we want both things that we're working on to be added to our final website so we want to be able to take the changes we made independently and combine them together so both of our features are。

Together。Has it done。I think it was pretty good Okay， great。

 does anyone have any questions as to why we might want to do this？All right。This is， of course。

 a more high level we're going to go into it now， So this is the oh I did not create the great score。

Great the grade scope assignment for the lecture。 Okay， so there's an attendance type。

 we'll spend a few minutes on this。 maybe three or four talk with each other。 We have these changes。

 So again， remember， sorry， it's still small plus is adding star is modifying and minus which is not here is deleting。

😊，And I have these two different two different histories。

 you can see one where Im modified Made and read here I have this feature。

 what changes would you expect for this final commit here to show？

So feel free to talk with each other and think about what changes should be。

Like there's a question mark， what should I replace this with just just go off of not necessarily what it does。

 but just off of intuition right like if I'm if what do I want in the example here where we were adding two different features to a website and combining it。

 what do you think should go feel free to submit this to the attendance check and also talk in in in your groups No it should be adding it now we'll give a few minutes on this if you submitted it for this one that's fine this text is wrong this be this should have been1 C4B but it's okay if you submitted the other one it's fine don't worry about it we'll be talking about that is my。

I added one extra commit in this diagram last minute and forgot to change the text。I mean。

 the question mark was on that one， but it should be fine。Yeah， exactly。Yeah。

 we're grading on the submission， not like that you submitted not the correctness， of course。

 all right， so does that have if anyone did the correct one， the 1C4B。

 does anyone have any idea of what should be part of it？Yeah。Yes， plus plus feature pi is one thing。

 In fact， is that it let me see。Yes， exactly。 So you'll see here that。

technically the way I've written it here， I'm just showing that both of these changes happen but really this would be just one create and you'd create the edit like you'd only have the one change。

 which is the created version after all of these two things have been done So it would just like take this file like let's say feature was just print A and then we modified it to say print B the final one would just have a feature dot pi and it would say print B It'll just combine both of these changes together but yeah basically both of the things that would happen up here because why wouldn't main dot pi and read me be in this particular change Why do you think is anyone yeah。

Exactly， it's already here right so if I'm creating a I'm creating a version actually this is a this is a bit of a caveat because we're on the main branch。

 we're merging from whip into Ma So our whip here has its changes may already has these changes in the past。

 So we add the two changes that are not there to our final commit。

 Now technically because I did show this last week to423 and Chris Jordanan did provide a very useful note。

 which is actually under the hood in the way that this works what changes are actually stored in this commit may not necessarily be all of the changes that are here。

 it's going to mainly just be pointing to the two and only very few lines on on kind of the different the differences between these two and how they're actually added。

 you don't have to worry about what that actually does and under the hood the main thing is just realizing that when we have this commit。

 it should include all。Chas from up here and all the changes from down there So if you said anything like that in the answer that is what that's all correct。

😡，Okay。Now how would I complete this merge and perhaps I should have shown this。

 maybe it would have been useful to show this first so that we're talking about what merges into what。

 but if I want my merge commit，To be on the main branch。

 they see that when I did it my main move from here to here and head moved from here to here。

 and didn' we didn't go from with that right So if we want that to happen。

 we want to first before we merge， we want to switch to the branch that we expect to be on when the merge is done right so in this case。

 if we want to if when we create our merge like our merge version here。

 we have this main branch and we want。We want this new merge commit to be on our main branch。

 We would first switch to main。 So first， you would switch down here to main。

 And then once you're on this branch， then we run the gett merge command。 you run gett merge。

 And sorry， this， I'm going to edit this real quick。 This should say merge whip。 I change the name。

 So you would use the。😊，You would use merge and then the bridge that you are trying to take the changes of and add to where we are。

😡，So we're merging the whip branch， so the changes made here， we want to merge that into main。

 so in the end we will be on our main branch。😡，So when I run merge whip。

You can see that I have created a commit and it's still on the main branch because that's where we switch to。

 sorry， the text here is also wrong。 I I change this， main and W。

I want this to be consistent There we go。 So we switched to the main branch first and then we merged whip into it。

 so we take the changes， we add it to this merge commit and now we put it off of me。

And Git commitmit is one other command if because what mergeG will do is it'll open a text editor for you to add like a Git commitmit message and if that hasn't like if you don't save it properly then you may have to run Git commitmit again。

 it would tell you if you need to do that though。I'll show that actually here。

 so in this example here， let's say I want to do the same thing where I want to take W。

And I want to merge it into me。So what is the first step that we need to do again。

 what is the first command if we want our final merge to be on our main branch。

 what would I have to do？Exactly switch to it， so we'll have Git switch meaning。And now if I log。

 you'll see that head is now pointing to mean。And then I want to merge。Whip in the mean。

 so get merge whip。And you'll see this is where we now have this text editor and actually this is see it says please enter a commit message to explain why this is necessary and so I can add here like。

系。Se， do you remember how to， I have not used this in a second。you， so this is something called Bm。

 we're not going to be talking about this until a few weeks a few weeks from now。

 it is basically you know how we have VS code to edit code we can actually edit code in the terminal like in the command line。

 but it's too complicated for the beginning so we're not going to talk about that for now but yeah I can add in here like I don't know。

Lines will be ignored。 Okay， one second。呃。It's merge commit。 I'll just say that。

 And then I think I have to do like WQ。 Is that right， W， again。

 you don't need to know that this is for saving the text。

 Whatll happen if you don't know any of this， you can just close it。 Actually。

 I'll just show you because it's easier。 So it says right， if it empty， empty message like sorry。

 let me oh， it's gonna make me do it。All right， so if for whatever reason you forget which is totally fair。

 the WQ thing， you can just quit out and it'll basically give you a warning saying， hey。

 you created the merge commit but you haven't committed it yet because you didn't supply a commit message。

 then you can just type in get commitit at dashM and carry on like。

So you don't have to worry about the specifics of them and how to do that until later。

now though you'll see it says merge made by you can ignore the strategy piece。

 you see this is the one change we added feature B。

 right just like how we said feature B was the one change， we added it here。And so if by run， get Lo。

You can now see that my I had this， I had a branch off here for W。

 and then we add it together and both of our changes are combined All right。Now。

 one last thing I'm going to include here because we're running short on time is we'll skip this example is what happens in the case that we make two changes。

 so we make a change on this branch here， and we make change here that are directly conflicting with each other。

What I mean by that is you'll notice down here， we modify main dot pi right So we made a change to main dot pi but up here we deleted main dot pi。

 So when we're trying to combine both of these changes together。

 get is going to be confused because we' going say well。

 did you want to modify main do pi or did you want to delete main dot pi。

 what in the world is happening， what do you want to do and that creates what I think someone over there mentioned earlier called a merge conflict。

Which basically means that Git cannot automatically。

 just like how it automatically create an merge for us。

 it can't do it automatically because there are two changes that are conflicting with each other and as a programmer we need to decide which one we want to keep do we want to keep the deleting the file or do we want to keep the modifying file like which change we want to actually keep and so the assignment。

 one of the assignments that will come out soon is this so what you'll have is we'll have a sample Git repo for you and it'll be instructions you don't worry it won't be two unguided。

 you'll try and merge two branches in that will conflict with each other and it'll be your task to fix the conflict and finish the merge。

😡，So that is all for today we'll get to this next week and we'll be sending out information about this Thank you all if you have any questions so great。

Ansterdam， see you all next week， have a great long wellness weekend。



![](img/8cdd80ebc98528567f1c92dbdb25ca6d_22.png)