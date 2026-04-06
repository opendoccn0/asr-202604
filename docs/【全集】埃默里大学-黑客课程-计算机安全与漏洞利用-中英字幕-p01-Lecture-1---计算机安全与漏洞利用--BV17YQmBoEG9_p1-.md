# 【全集】埃默里大学-黑客课程-计算机安全与漏洞利用-中英字幕-p01-Lecture-1---计算机安全与漏洞利用--BV17YQmBoEG9_p1-

Yeah， welcome to computer security。い。Anyyone喂。W are you enrolled in this course or why are you in sitting here to see this is？

Worthwhile。And in particular， compelling reasons。Actually， what is security？

P what is it all about thoughts？It to be moving's not。Let's try the instant tonight security。

But I have would slide backing up that won't work。So I need somebody to break the ice。

 I one of these teachers that just like， oh I'll sit around and I'll just wait until the awkward style ensues that somebody actually eventually breaks and actually says something and so I' just going any comments on security is the maintaining privacy。

 maintaining privacy？Keeping the privacy being broken okay， so confidentiality right。

 making things confidential yes。Vuality availability。It， that'。See。

 you guys are teaching farm is good。In other， what does this even mean， what does these words mean？

Like what is？没有 bill。but what would be the security implications of something not being available like or would something not be available？

I think a anonymous decided that they'll like this thing and they just take it out of the internet and so it's unavaable。

I no really background。我是说。Integrity。Yeah， exactly right。

 that's the negative definition of making sure that about what we think。

Comes from somewhere is in fact from that source right so somebody tampers into the package。

 even if you don't look inside of it， we' have somehow violated this。What are we confidentiality。

 what is confidentiality？Make sure that。After told them。

 however we define that phone't take or something out that we don't want it to know。

Keeping secrets secret。Very broadly thing actually we're going to be mostly focusing in this now you can also go forward and really just like dump out all these variety of definitions of security you can add in taste like authenticity。

 making sure that stuff was actually from the person that you thought it was from。Even if it's。

Like something。wa forged by an enemy government or something like that control possession。

 even if something that's encrypted or something like you you have an encrypted phone an encrypted hard drive。

 but may not be under your possession，s an example of violation。

The utility of an 15 dimension minutes。Because of somebody whos happening。算好了。

whole bunch of stuff there and then of course I put some like pictures that I found on Google Imr just to make with this it looks a little bit more authentic。

What you do you。Okay great。Now here's another。Here's another gi from Google Ims and was somebody going through code finding the above。

We're going to be do thatow that。We're going to lots of， we're going to be exploiting lots of bug。

We're going to be writing these kind of hacker tools that have been going around for the past 20 years。

 this is kind of the thing that CSA doesn't get， we're going to again in this book。

How is this all work， how to think or something that make it do something unexpected？So let's。

Let's talk a little bit about confidentiality， because that's going of be the meaningful。

In particular。Instead of talking about security of everything。

 we're not going to have time to cover things about the security of cars。

 security of this nuclear department， this， oh no， I'm sure somebody has going oh。

 I just came here because my power this。We're going to be taking particular applications。

 so like seed programs or like websites and things like that。あるデ選け。

What is the process by which things get hack and somehow you compromise？

顔 that is perfectly legitimate。

![](img/2b62efbc79915e05340232537524ca63_1.png)

So this is the example。This is a banking application。

 and I'm bringing up this application because the thing is it's an interesting insight into what hacks do and what's a huge spot suppose you have a following code here。

So some coder have decided that they had a method for transferring money between two accounts。

So little code written in thebecca Lucy。You have an account， you have a user。

 you have an month that you want to transfer between user。

 so you want to transfer money from your account to somebody else。Thank， simples。是不是吧。

I'm taking this example because it's real， by the way。Okay。

 and so what do we do if we're programmers， we have to make sure that we're not sending too much money to someone。

 so we have to make sure that we have enough。Like money that we can make this tax。

 of course facts don't do this anymore， they just allow you to charge however。

 and then they charge you and take your house money。嗯。

but usually banks will check and see that you would be own their ra。A。

 there was this issue that came up somewhere in Europe。

Somebody instead of enteringing the amount they to the account number。

 which is like in trill and then put through it。Theres a major rollback。

But that's an example of where you don't have the right checks now this is the check that we have in this code here。

 do we have enough money on this account， if so we're going to proceed and we're going to take that money from your account and we're going to put it into the recipients account that we're going to take their success。

 although I will say you don't have that money。それ wrong with this。Okay。

And other people see what's wrong here？I see smiles and few faces。这是没意思。

I think you're taking this all。Before oh， it was a totally different man course。

So what's the bug here？That isn a check for negative。If this is C codes。

 then the implied parts of all the different variables series that they're assigned。

 meaning that they can take negative values， still check that the amount is negative。

What happens when it's negative？You gobblebble of money from the other person， right？都就咧。

But this illustrates。What was missing in the process by which this was coded right so the coder on this chapter probably thought this was fine right。

 but somehow this idea of there being negative numbers just didn't enter the person's mind right？

This lack of check。Has been pervasive for。Three decades now。

 and now we have billions of lines of source written by people who know some stuff ofse sometimes。

And they could of the stuff， and we're all dependent on it and on people are going through and finding the massive tros of flaws。

This is an example。Now， I'll make an argument that this is actually a type of a problem。

 that's not going to go away anything。we can also have some discussion about how would you make programming languages better so that it would be harder for you to make this steps of mistake？

C in this respect kiss is an acceptable language that's kind of like holding a orordin name you're like。

 oh。It's going to go off it's really like it allows you to do whatever you want。

 but it's extremely dangerous。Here's another interesting thing to discover。あ。

Particular we're brain a little bit about security。It's the notion that you always have。

What do you like？It supposed were to try to invent the build perfect。The perfect purpose。

Youre going to be like， yeah， yeah， I screw all these security resources like I am going to make the next tour and it's going to be perfect it will be near right and you code it up and then we start to realize good。

Including the followingology， and this is an actual example that was from a Turing word lecture back in。

9点 eighty。What I'm showing you here is a snapshot of。Object this is a part of a compile。

It's actually a part of the he model。But there was this guy， Ken Thompson。呼。

Not only part about doing the following， but actually did the following。

T put in special code in the compileder。那这时候。诶。I'm compiling the program log in。

Thats it the Department the P。You log to what they use your computers。

Then I'm going to add a back door。But you don't leave it at that because then if somebody looks at your code for your compiler。

 well， they can see that there's a back door and therell be things in the media， right？

So that it also has another check that says that if you are。Compiling。Were compiler。

You add this other data。So there's two chapters。So that that compiler in turn。

 has binary code for adding a factor to log in， as well as propagating things。

This is Ken Thompson here we talked about that。So this is something that actually did。

Now what's interesting about this thing here is that。

Nobody will actually see this part if they only in but thats worse。Nobody can see the fact。

Because your compiler associate looks pristine。But you have to compile it with something。

That's already a binary。It's the compiler itself， and that one has the factor。

 so it is going to propagate the factor。And now every logging personnel is。That pretty bad。

Now the point that you wanted to raise because。He did this as a purpose， it wasn't just maliciaious。

probably first example， of a hackctor。What I wanted to illustrate is that you're always stressing something。

 and in this case here the root of your trust does。

The binary compiler that you were given determine C code。关了。全部啲个。What's it。

And it's also to illustrate to the point that even just looking at the source code。連学生が。

Let me take another example here。this is the one that was encountered at Microsoft。So Microsoft。

Has had a very sad history with security， I'm sure you guys are worth this， right？

And they know that they havent said this security， so they actually spent a lot of effort time to ramp up there。

嗯。So here's a part of a code， and this is just kind of like that illustrating code here。

That's trying to。Help you log on so when you're logging onto Windows。

 you start typing up your password， right？嬲。It's important that we're not to storing your password in this plain text somewhere。

 why would this be important？😔，Yeah， if somebody gets access to a computer。

 they know your password right， so what should we rather do？Then having。Passs include。Enccrypted。

If we encrypt it， how do we make sure that somebody ended the right passion？Yeah。

 somehow you want it to take。Like effectively what you want to say you want to take the actual password that you had。

 this is my actual password and it's like a string or something。

 and I want to take it through some sort of device here that，Creates like， I don't know。

I was going to turn it to spaghetti， but I want't be able to the chunk。

 I'm going to create something that just kind of like a pasted version of。And you pass。

And now if somebody starts the log on， then they enter like one， two， three， password。

Please tell me that nobody in here has this spectrum。小说。It's the person who looks away。

 and you take it through the same device and you end up with a different hash here。Pa two。

If these things are equal， then you know that these things must have been equal right and the whole notion here is that this par。

 this hashing function that we have， it's really， really hard for us to go back。

 but the cryptographic。So it's kind of like encrypting it， right？So that's not really ID cry。

 you can just smash it down and create this thing on the other end。

 so that's what we try to do in computers is that。When you get somebody's password。

 we has it right away and let me compare hatchhes now that actually is usually not enough and we'll learn a few tactics about why that's not enough。

But in this particular case， that's what they did。Takeaking a passwordor from a person who's entering their password on the Windows loginage。

They would call this going。诶。Thats say that we're doing a stream point error here of the real password。

 but really simple， but it could be a stream comparison of the has password。

What's important about this code is that somewhere you have to read in the real password。

And Microsoft really wanted to make sure here。Was that it wasn't invisible visible in plain text and memory and so forth。

 so there's a buffer here where you're read your password。

 and so what they did was that they validated this stuff and that at the end of this。

 they overwrote that password with all zeros。Whichs perfect country？

So after you've done executing this， nothing over here。With plain text passage。

 there's nowhere to be seen。未申水。There was a drug report reported over this code later。

The just what it。Oh， when I look through the memory here at the computer I can see the plane text password。

 even though I'm not logging on。Can you imagine like the meeting that they had the engineers like how defeated would you be if you're working at Microsoft and you spent the effort of carrying this code here there you a bug report that exactly melandy is all up here。

But what went wrong？What's wrong with this？Thatそ。So the real pattern is store a remember here in this PWAD buffer。

 but then there's like this mention that overwrs the whole thing with zeros。

You may have already seen the answer， haven't you， Eric？Yeah。We shall give others a chance。

We're could have possibly got to run here。You know。

 in the exact same steps as the people who wrote the code initiative， they're like what is going on。

Usually using more expious than that。Does the string compare function somehow statement elsewhere good candidate。

 maybe there's an internal buffer drink up。But it turns of that， it's not。

 just a little look in text。ぱ先谁呀？You're passing yeah， so it's stless a little bit。

 imagine there's no hashing going on like that， but yeah， you're right。

 theres sorry I meant for the valt past。Developed the password， yeah。

I should have waited with the whole spiel about hashing。

 because I thought this one here just comparing with。

But I imagine you're comparing the hash password， but at some point you needed to read in the actual password。

 and that's in this buffer and then you meta that it forth。Now this that actually has a really。

Unsatisfying answer to this question。why was the light？ほ的。嗯嗯嗯。中午。

When the compiler looks at this quote， what is a compiler trying to do？

Compler is taking it and coin and be like， yeah okay we're going to make it really efficient's going take all this stuff and it's going to re arrangerange it。

 move stuff out， cut out a bunch of stuff that you don't need to remove all your comments remove stuff that you never recall again take your look that only is called like four times to just call it individually work it's doing all this optimization So it's a part of what it's doing before this completely fade away that。

They looks at them be like，Hey。You're never using password after this ME， why would you meet this me。

 so I just remove it。The compiler for efficiency reasons removes the security thing。How unsatisfying？

And there are these flamework online where a programmer says like your compiler is stupid， it's pro。

 why isn's doing what it's doing， the compiler is like why are you using it wrong， right。

 give it hints about what it means blah blah blahlah bh all of this time blah blah， bh。

 we'll hear a whole lecture about those types of arguments。The thing is that。

 just when looking at the code， you would not have been able to find this particular one。

Now we're going to be looking at a lot of code， but Im understanding your sentence is to look at more。

This is why we're going to cover a lot of assembly in this lecture。Well。

Let's take a little step back here， so these are two examples of。Actually。

 three examples the things that we're going to be。快这个。Now， security is bigfield though。

If it take some of the。So the subdivisions of security。

We can think about them as being things the appeal with your operating system。

 things that appeal of network， you're speaking up， traffic you're hijacking your。

Wre network in the house that no talks about cryography。

 you're working at the NSAm sorry Department of Defense and like you can't talk about your work。

 softwareer vulnerilities and so forth right what we I actually covering this source because obviously we can't cover off。

So let me show you this new kind of graph we're going having largely things。A lot of soccer stuff。

Can you should be Pography maybe one or the lectures？This is some part of operating Social security。

 but a bit' not works。That's the hard we can get here。😔，No。

Could you come to me and be like good though right yeah sure。

 there's a lot more crypto to be taught and it's like a hole it's like several reports worth of stuff and unfortunately we will cover some of them。

 but this is kind of where we're headed here just kind of like a word of warning。没 friend。嗯。

This is a very interesting part of security， obviously because I picked and all that stuff。

This covers。Rieety of。problemsblems that are prevalent。So Curpto is kind of its own subcomity。

 very mathematical and so forth。And it really requires like a full course to be able to do it be useful。

The rest of it， we can kind of balance a little bit you have questions about particular things that put a in the OS or network can look at。

 that's something that we can cover and you also get a chance for this person to have your own lecture if you're going to be preparing a video lecture at some point which is going to be uploaded online with material that you'll read up so is there some particular thing that you're particularly interested in by all means dive into it。

That was the subject。We're fine， and it's a really interesting part of。嗯。

A little bit about the course so from 10，000 feet。Really， just to kind of like drill it home。

 we're going to be looking at the detection， exploitation， the prevention of software。

And we'll do a particular repeat dive into fines today。

Which I think aguably is one of the hardest things you can do in。Yeah。

 crypto can be hard if you're doing really in nice categoryography。If you come out of this course。

 having done all the lectures and all of that and so forth。

 you'll actually come out with a lot of confidence in the field of degree。

 and to one of these hacker conferences， you talk about this stuff， you know。

 if people remember that， whoa。你で那个ど。So， if you want to。

I will tell you that this is a useful skill set there's going to be in the next three years。

 about 6 million jobs worldwide applied in computer security investment。

There's currently about 1 million unfilled positions in Commission period。

 it takes 20 to 30% longer for headhuers to fill roles in computer security than any other cap role。

 which is already hard to fill。There's a huge shortage of people who know this stuff。

What I'm teaching there here is a little bit about how things。Great。

 because I think that if you know something's great。

 you're more more adaptive to understanding how to fit。まて言ってますちと。

So this is hopefully going to be awesome， unless this the intent of the course。

 it may be a bit of work。Fund work， yeah。I'm sure all。

Professors promise this it's going to be so much fun this one It should actually be fun at least my bias example of people are taking this first tell me it's funny list sometimes it's boing one away。

But it's lab driven， you'll look get hands experience with a lot of things and those experiences will actually be good for you in a variety of different subjects。

 so like you'll learn to use Linux intimately you'll know everything about see and assembly and how they interact。

 you know a lot of stuff like that。This me， this used to be a slide filled with other their potential instructor or TAs and so forth。

 I currently don't have a TA for the course， but let's see how many people persist here and which we're going to ask more people who can help out with the course we'll see。

But you are any questions about who the hell I am？Go ahead and ask。诶。

then there's this spoilly thing I' wanted to include here。

And you know exactly what I'm going to say many times blank slide blank slide it a title。Already。

 and the titles have been indicative of what's coming up， right？中。考えていくよ。Ask you does degree。

That to go on this。Because I'm teaching you a bunch of stuff that you've actually abused I'm actually teaching you a bunch of stuff that's current。

なから could be used to。Mot and attack against whatever target， you'll be amazed actually how code it's。

The one is actually it。But I think that the reason it's actually is out of the。Russian that。

 if you want to understand how to defend any organization。

 you need to understand how the advers works。You need to do it effectively becoming your own application。

Hows that taken？聞い the good offense。So here the good insight is good understanding。

Now that also means that because of the stuff we learned here。

 you are agreeing implicitly hear that you will not use this thing for anything on。

 you're going to be getting permission authorization on the people whose computers you're going to be targeting。

So if you want to hack somebody's website， they should know about and have consented to it。

 otherwise， you and probably me are going to be in big trouble。Okay。

And it's starts legal and all sort of of stuff。Yeah， it could done very badly because on qualities。

so you will not amount illegal analysis tax， I compromise the systems on permission。

 you also understand that I am bound to have to report stuff that actually see's not。My hunter。

And the reason I have to put it in here because actually because of bad experience with justice and the best。

 I had to deal with students and would do stuff should not have been doing。我か。Anyway。

 so thank you for agreeing to this， yes， yes， yes， everybody， yes。

 we're going to be very ethical in this course， dont look away see you。

You're also expected to adhere to the following policy， you should solve the assignments yourself。

I know it's a hacking course。That doesn't mean you should hack the assignments right yeah within the realm reasonably you can hack assignments。

 but the idea is that you're doing the work it also goes to like this offload into a sweatshop somewhere that you have just happens to have online right Reddit is not supposed to do your assignment right they can do their own you can ask a questions but I to sit down and write own code。

like feel free to ask question， in fact， feel free to ask questions at high level things to your fellow people in the class because everybody's could have started with the same thing。

 some of the things are going to be harder than others and you will learn a lot from that level of interaction。

Every time I thought this course， there's been a lot of discussion between people like like， oh。

 what's the helllo DIQ or， I tried this been that and so forth， but that doesn't mean just like。

 can I have your code？喂。不同啊。系。Also take reasonable precautions to protect the confidentiality of your own work。

 right oh my computer's open and I'm leaving the classroom and it has to useolis come not。You know。

So I have to report lasers into Henry ethics Council。

 unfortunately I't have to build that number times before。

 please don't be one of those people so just to summarize else this thing in case you zoned out。

Don't you。Have permission。A。阿狗。One person agree。It's more than normal。

So some of the logistics about what we're doing， so obviously we'll be meeting a least of Wednesday at 1130。

But that's also on Monday， so I'll see you and lectures are from 1130 to 1245。And。

I'm going to give you account in a machine called Triton。T months yes。

 it will be a Linux machine and you'll have your own account， I'll send you。

Your password by email and that。Before I make a decision。

Do you want your homework assignments to be due at 6 pm？9 p m。For midnight。60 of raise your hand？

9 PMm there your ahead。Meat ni ratio Oh look。多。It's like Im guess the ocean。Remember class。

 you chose this。Yeah。Yeah。我。Okay， good， and I put in laid hand in 30%。

Trying to think about what would be a good kind of late hand in policy？

Here are the two things that I'm dealing with， I understand stuff happens。stuff will happen like， oh。

 my house survived last year in the moonside。Sure， okay。

 it's fine and like you really need to mourn your hamster。

You can have some late because something happens， right， but there's actually really。

It's not constructed start for you to be like late and then perpetually late with everything in the course because if you start eating into the nice assignment with sign。

 well， you're going to have this ca khetto。Well I ultimately be a failure so I'm trying to kind of discourage you from being too late on an assignment and I'm wondering what is the best mechanism I was to achieve this？

If you guys want to have like w offt， like if you're late an assignment。

 it's like 30% and then you can be like maybe a few days later and then it goes away。

 you want it to be incremental 10% per day， which I find that people are just like，아무 무슨 봤어요？want。

Or you want it to be some different mechanism， I'm open for ideas。Okay。

Actually nobody has failed people in here。이렇게 브게 않 돼요。Okay。

 I'll show around with thatcal layer in the semester， or just look it up an old。All right， yeah。

 so I'm solicit feedback you？One up 30%， and then you got a few days of le after that you'。

G doctors don' but they don Tuesday that。Or do you want it to be progressive？不然就。Progressive， okay。

Okay， I'll figure out some way to make the gra used for that。ね。But that's really progressive。

 but how about something like 20% per day， let me have five days。

 let me you can be five days that effectively the next assignment what？How many people 15%。

 the better。So think part the time。So 20% or 5% okay， I'm probably 15%。

Don't start the assignment on the dates due that just promise this okay。

 and then we then revise this okay， so 15% per day and then let's maybe you get a few days that。

I don't want to have to grade everything a week after the fact because some people are late。

 so I'll just give you a few days。他不去。没 sense。It's all done for you guys。Okay。

 most of these things are individual assignments， so a little bit on your own。

That also means that you will pick up all the skills that we teach in this course。

 so a little more work， you will learn it though okay。

And I'm going to record the presentations or I'm trying to record the presentations。

 unless we at end is say， if you know what I'm。But also means that you can come back to listen to some of the stuff。

 this does not mean that you should be showing up for class。

The whole purpose is going to pass because you get a level interaction。

 you could ask questions and get a cup of coffee from one of the weird coffee shops around。

It niceice things being in class， right？It's also thats a lot less's engaging to be on a tmal and trying to listen to the sound of somebody who's working back and forth on the laptop。

大対ポポパピ。Come to class， please。I've actually- so recorded presentation for a long time I had a class with。

it was like 350 M won't buy。对。At one point， I was by myself。😔，In the audit， the giant auditorium。

 I felt like I was in such a weird like nightmareish dream where I'm understanding。

Start recording hello everyone like how are you doing with it right do you just pretend that people ask you questions you like hear voices that ask you questions like great questions so it's nicer also for me in order to be engaging that there are people here that to respond to I。

You can also be here on your computer everybody want on by。I also have that where Im just。呃，代理人一为。

So I'll record the presentations and that's kind of done for your own benefit and I actually have recordings from earlier years that I can give you access to so if you guys go away for a while or if you miss something you can catch that up in。

 that's really no problem， but this is something that I think might be useful。



![](img/2b62efbc79915e05340232537524ca63_3.png)

Oh， yes， hacking。We' talk about hacking， whether any questions so far。

 we've talked a lot about logistics and purposes and so forth now。I will wait for questions。

 as I will， always。Yes。Not quite， but there's like a draft schedule and it will come up with iron of course and that's kind of this。

We're better on copy of the dates from last semester year。

 I'm very open to suggestions about good exam dates。One final is the plan anyway。

 but it is a lab driven course。The weight on these is my not high， I think that I'm as acquaint。

What questions is about logistic logistic。Yeah。嗯。Both so some assignments if they're short there。

 you'll have a week and then there's two week assignments that are slightly more involved。

 but they usually include like sub parts。Co， okay， hiking。

 it's the craft of making things to something they were not intended to do。

What have you guys hacked in your life？Is there anything any experiences that you guys want to share？

' also record。Again， does this follow a purview of what we required to report？Yeah。

 you can take a friend of mine that reported there。Any experiences。

 some people should have a really fun story。From things of that and it can be not just like breaking into something ha ha ha。

 but like changing something to do something something to do like you're stucking traffic。

When there's this helpful sight saying。因位是系。If you change with the zombies ahead that's pretty funny。

 I don't think it's funny， you're not just supposed to do it， but at any example it's kind of a hack。

No people were like brace or Hunt， this is good。I sort of did a。It you're trying to hack into the MS。

Like a real real estate sort of database where they have like all the， I'm going to pause this。系忘记。

所以话。I'm like， this is my first attempt， legal is in the basket。

This is my first attempt ever to do anything like questionably attacking？So I tried to group course。

第个就方。You carry。反面のま。And you had permission I think。

So let it be known that there were subscribers in we。He has some longer name， that's his nickname。

 who was actually I think competitive and I think even good jail time something like that for going on was it the 18P websites or something。

 you still like there's this account name or like I't not any changed one dig it in that because somebody else's account。

 that was it。And of course， you did that information that you talk with all this stuff。

 it's probably a good idea， but that was the level of sophistication that he put into that level。

This is good， that's why you're here。Yes， oh know doing lot。We may。

 I we ask Alan who wants to come give a lecture。Oh， that's rain， yeah， so last year。

 and hopefully we can repeat that Almany one of the professors in the department to come and tell you block baby。

So maybe it'll take some wedding reason to to lock them out and get recover them。

Doesn't country bring this country？Or something like that， so I could be rid on it。

 is that not interesting to learn how to pick locks？It's kind of a， yeah。That's a physical hack。

Anyway， so that's an example fact， did you do something with that？放等。Is that because of you？Okay。

 I want hear more， this is a bad question allegedly anyway， so how is this craftman do with？

And so I'll gradually reveal some of the stuff that I was involved thinking。

Earlier that hopefully no on our council forth meeting。

Let me tell you a little bit about the history of acting so that we get it in a little bit of perspective。



![](img/2b62efbc79915e05340232537524ca63_5.png)

So if I can like 2000 this or so I like， what does it mean to be a hacker？It means that you are。

The team are with two friends。There's no Pokemon go。

 there's nothing like you to uplift your spirits and gain into a moral meaning for yourself。

 you go online and meet other people who want a cyber criminal。

So maybe'd be intent though going online to start a hackiness is mostly driven by curiosity。

 right you're just trying to figure out like hey， I can think with this broadcast doing something unintended。

 like it maybe takeover an IC channel and putting know what IRC is。What were they trying？

Please somebody off thank you for nodding their heads because it feels so old。

Five generations in Snapchat or something but you could take over channels there and they'll make you the most powerful teenager on the planet having operator status before like did one the them there's really no mal what has changed since then is that instead of it just being like a few hobbyist hackers that are kind of tinkering with stuff。

There are a few obvious hackers and they're driven a little bit differently。

They've been tempted by faith， maybe but by people who realize that these skills strength they get usedd for。

AV of different purposes。 In fact， if you could make an investment for an investment you could invest in one particular particular field or something on the planet。

 you should invest in。Cyro criminalmins it's like too fast the growingest thing you could find。

 like it's like it's billions of dollars the market and it's just like savings to explode。

 it's like 75 billion like somewhere。いあるのゆち見る。There may be eventually like I'm sure to have some funny name there。

Yeah， one3 three seven do something。嗯。And what has happened as a result of that is that。

The hacks now have this prospect of like teaming up with this really menacing looking 3D400 gangs。

And the German would bit more like power in finding money。Is there some sort of equality？

Now this is very not so。This feels like a very kind of shallow slide。

 and that's because it kind of a， but there's actually a kernel truth here。

 which is that if you are growing up in some place like Romania，Some parts of Taiwan or urine。

 some parts of the Russian kind of like outer parts of Russia something like that。

Going into hacking may be the most lucrative option for you。

 it pays you 20 to 30 times when it could burn in any legitimate。What。

And if you think about the offer of like， yeah， so you could。You could。

During this international group， you could meet smart people。

 you could you't really need too many skills， you can just write emails if those over like beginning upwards of $100。

00 dollars a month。Compensation compared to your like。$5。

000 in one salary that you could be possibly getting as some executive in the country or $1。

000 is to do it。You' practically zero risk everything get cause like that even can cause in practical issues。

What happened。Regularly not。And yeah， all you have to do is that you just have to hack some targets up this really shaky looking guys and like。

 why do they even wear they kind of strike each other？But they pass to you like oh。

 give you good price， yes， you if you crack this side， isn't it？So and then you cut your payment。

 you just oblious to that like this is actually a really lucrative career option for a lot of people and it will be growing quite a lot because。

Yeah， it comes with power。Remember what we've also had is that the legitimate players and equations。

梁逼。Governments around the world they really， really curious about how they can。

Effect of the arm and the internet， how they can further their interests。

Or simply spy on each other by using technology and they've traditionally lacked the technical research to do so so what they do is that they're like。

 yeah it could't work for us yeah or maybe even they bus people that have been called for hacking and we just hired them into these。

Groups or units of hacking that this happened in Israel， for instance， where they're like， yeah。

 look we will lock you up for many years or we can join our unit here and're like。Yeah。

 and So you had these elite armies that have been working a long time in places like Queenland and Taiwan。

 there's massive ones so around Russia as for several segments in Russia。

 China had like entire buildings of dedicated hacks that they approved in various different ways。

There's no， I think， what is it？30 to 40，000 hackres that are needed to just fill up the available roles of NS。

😔，They're really growing in their they even though go to these packer conferences in therefore we fold the reality and the。

 yeah it doesn't matter if you smoke my。You take that away， it's okay， just come hack for us。

 they'll like they'll forget anything that you've done in the past just if you come and hack for them right so this massive of recruiting that's happened in this area as well right？

So that's the one of the things that teeth little， so back when I was growing up was more posted to here。

 of course I'm purified to past a little bit， but what I was going is that there was no money in the equation you were doing because you were curious and was finding you metal a lot smart people doing that。

And not like you're go line it's。对。You might think that。

The amount of money here is something that let be conly undergone。

 it's actually not if you think about the value of a single book。Let's take Chme for us。

Most people here probably use chrom and make some dione unless you're lucky enough to be a mathus。

 then suppose you find a bug against Crome。How much do you think you would legitimately be able to get for it in terms of this absolute money？

It it depends on if you try to exploit or if you try to what I mean is like a fully working exploit that we're remotely against。

Start。Turningur key export。我这。我 is咩咁。me what's the volume what' the nominations a euros of dollars to say 500 euro give me a figure un dimensional scale。

F million。Billy job like I don't think the job part for you to keep the bill ability to agree about that but the thing stuff with the respect is that once you use them。

People will start picking up on it and then look at paths relatively so unless you're using it very fairly against particular targets。

 usually incremental least that don't have a lot of protection。

So it actually is has the way it's usually paid up this if you get someone amount of money and then like you get installment。

 but I'm mentioned doing with legitimate things so Google will pay you $60 to $100，00 actually$100。

000 current value here， $100，000， Google will pay you if you tell them that there's a bug。

That's over the current now if you're actually talking about the undergrad。

 which I think where you guys are going like in a remote way in iOS， yeah。

 you're looking at about half a million2 billion， I'm sorry you're going to be in progress like you' need a lot of these to fill up your cash flow yeah are still think that's a lot of money。

Now Grant there's actually a huge amount of work it's usually months of work and' actually it's a really a high risk carry reward type of career like a few months you may find a bug found family but you have to win a competition with get this money or you just have to like talk to this extremely weird broker religion talent called theGck who takes 20% in the transaction with me and you sell you're actually you know how youre spineing it's either a brush mob or CIA or MSA its use better behind or somebody you know home and they don't know who you are。

 hopefully。And then you get installments as long as the book keeps working it's like this is dealing impossible to this guy on Twitter you can find him right now。

 I even told you his handle so you can go ahead and tell whatever you possible。Yeah so。Now。

 this kind of value is， in my opinion， so high， maybedicative that perhaps it's because they're not too many。

That would be a logical conclusion it would be hard to find in therefore there's a value Now just looking not so long ago at just a list of bugs。

From Microsoft。That are critical， meaning that you this remote take away a computer。

 what really caught my eye is this。For instance pages it's like I look at this and I' was just bleeding like it's like how gets you so many books that are serious this is not even count one the like little things that just like an and this is stuff that takes over your computer and that's every day there's something new here like Internet Expr it just like a。

You might what this has like an open house， like live in an open house with people on the rest of the development。

So tons of boats，hu？So there's no short of bug。What are' we actually looking at in terms of。

The progress of the。Does this mean that there's just a whole bunch of facts。

 but we're finding them all about？Is that what's happening？

Defin now eventually you will just like run up。Eecnology changes so over。有。Yeah。

 even if you get better program have to go forth， there's going to be massive emphasis on features。

 so you know， it's Pokemon and it's moved like nobody secure checked that application right they didn't expect it to be okay。

 Chris。And this is like I me， oh' PDF reader makes coffee。

Why doesn't make coffee seriously like they rest at no time and because it doesn't sell I'm like。

 look， here's a pediatric readerer that can't make coffee and here's another pediatric reader that can't make coffee but it's much secure。

You'll think about it and be like， I really should pick that one。Let me take the copy okay。Every day。

 this is how you vote， right？Now you might think that there might be a dearth of auto abuses。

 like clearly I'm wrong， not everybody think that， but to just look at the progression of reported vulnerabilities。

 you'll see an alarming trendline here it's kind of like a little e。

But the reason why it's fracking out。I think is there's several things that I work there one of them said we have't enough people find all these different bug。

 the other thing is that if a lot of things are no longer recorded you give uss a lot of money on the loan。

Instead reporting them， you go and you'd be like， hangang the cr。I know this is Shady。

 but I I really want a new stereo or whatever is a ladies something p。Okay。你系啊。

If you get there a ransomware attack against your network or something or ransom than everybody pays the ransom and nobody admits its leg。

Okay。😊，It's amazing how companies are kind of w you like that， theyre like， nobody can do it。

 but that anyway they wouldn't want to paintint our brand because somebody have this。就一啊。

Brranzo is one of the fastest growing things。On the Internet。

You guys don't know what Brason were like when it takes this revolveer that takes your computer and starts encrypting your heart drive slowly and slowly and then he eventually you to be like。

 I took all your children photos and now you Now you pay three of fist you see things back otherwise all' gone。

And there's a countdown time which just sort of like back。That' gone girls。So actually。

 there was a really cool thing in April for somebody。

Reverse engineered one of these crypto locker variants。

Like one of these ransomwares and found that they had incorrectly implemented one of the encryption functions and created like a constant solver if put anybody's into math here they found a constant solver that could just find the decryption key beautiful so we're running competition right now like a' only competition we have like 300 people competing for。

For like to capture the flag that and happening， one of the problems there is actually signal conference solve reverse to your airport I can talk more about that。

But yeah， ran somewhere anyway。So where do the where do these spells come from right why do we have so many bankss right well like I just said。

 there's a heavy emphasis and features right all the stuff that you've been programming in all your classes it's all about making new plasticy things。

It's more important that something jumps in my glows and has more people or makes coffee。

D said it's like， oh look， I' really structured this code well and it is safe and I've written an a appropriate language that takes a long time to write。

 but it's really typey。Yeah， that's not really good to fly， is it？It should。

 companies should be evaluating what they， they're really dis about having that。

In of work that's that's really in the emphasis today and I don't see that changing right and it's also the key thing that the program is often just on unaware of security issues I think like here is security。

Making sure of this thing I there， and then I like make all this other errors。H way。

 way you can inject cheap commands into my website， I didn't realize it。

So you often catch people very blindsided and then just a number of different security things that exist。

So I have a company on the side called S this where we have like seven people that just hack random companies。

 they talk to us like oh we at this big company over here。

 can you hack this and they like hack them and give them report how they doing it and the purpose of that is to tell them some of the stuff that they're blind satisfieding like hell。

 you totally didn't think about the fact that you have。

Giving open VPN or that everybody's running acrod reader in your organization that' such a good idea right。

We just signal injection against your pump or your Wifi is。

It could be like stupid things like that that I just didn't think about。

Some of the recent things I've been doing is that。All these companies that are contributing back to GitHub。

And when you add something on GitHub。If you accidentally add your credentials to GitHub and then you delete them。

 oh， the whole log thing is still in GitHub， so you can look through the logs of all those organizations to see what theyve removed and then you'd be like。

" oh look。And that's theH key or Li applicationplication deployment key and your access to L in。不个。

So those types of things that people completely dislike didn't think about。

 but is an example of the way hackers would。对。That's the thing that you need to be constantly ogra。

There's another thing， which is that this code complexity data has completely exploded。

 like the number of lines that are running in your phone。

Is absolutely insane and it's growing at an exponential rate right your Android phone。

 like there's so many layers in that operating system right there's like there's an entire thing called the baseband。

 which is just responsible making the phone calls， it's not even accessible to Android programmemers。

And if you change anything that's going into that basement。

 the whole thing crashes which usually indicates that there's lots of vulnerabilities down there Android base is like a Linux which has had a lot of recent bug on top of that you have like a whole Java library base and people hunting bug and those that have been there for like 1520 years and then you have like all these extra libraries and now you have like you need just you look at how much is just running on yourmer here like the number of lines of phones that you're looking at it' just astronomical if you can't really have an overview what's going on your computer when I was back in the Heer circles I knew everything that was happening on my computer I had read all the kernels stuff I changed it not I had full visibility all computer I have zero idea what my computer I absolutely not because things have changed so fast and there's solely layers of craft。

Funed in there some。This is something that's not changing any。Another thing he said。

Code reuse has become extremely common right so you have somebody writes a piece of code for image compression or image decompression like JPC。

It's an extremely boring thing to write right you have to open up the JPg specification not if it's this bite over here you have to interlay sleeve oh you just shoot yourself right and it's terriblelo right。

 so what you do is that if you're Microsoft or something you just steal somebody this JPg library that was written years ago。

That's kind of what happened So for instance， back in 2001。

 Na skip had a really interesting vulnerability in their JPEC library， which was that。

You could have an image on your website， and if somebody looked at it in a Netscape browser。

 you would own their computer。It's kind of a bad thing， right？So it was passed。Then two years later。

Internet Explorer had the exact tin book because at the time they were like， oh。

 we need another JPEC went， oh， let's just take this old library over there。It still have that bar。

itSo somebody just want it back in like GE， which is use for everybody to do anything type of compression and lo and behold。

 now if somebody can actually hack Pafinder。On Mars， right because it's running GAU。

 are they going to update it， probably not， right， just hope that people have the dignity not being touched the parel over。

So this is extremely common， coar is all over this place， so if end of plug in one of them。

 you have on to bug in。数文度。

![](img/2b62efbc79915e05340232537524ca63_7.png)

And I perceive that these things are changing， unfortunately。No， let's。

Let's talk a little bit about- so we've talked about this vulnerabilities and let's talk a little bit about how they're used。

 any questions so far， by the way weve is an alarming proposition。

I know the volumeocetin has decreased a little bit。It's now after 12 o'clock， it's like， oh。

 it's rude enough， right？Soビ there's 5 one。So we're going to talk about usearch so how do you use this。

 supposeupp you're now like not sponsored by the ethical laws of this course。

What would you do if you could hack that？Are you happy stuff。The。

 you're still bound by the ethicths I just made the hypothetical。



![](img/2b62efbc79915e05340232537524ca63_9.png)

How would you use these things what do people actually use it for well。

 there are these things called bonets？This is where your bonuss computer gets to be used。

you unknowingly join all these computers， all these poor old grandmothers to have their machine on and the machine keeps going。

Yeah， I'm going try it off grandma and then it's like this little kid see to here all summer and some girls wereake country that's like actually hurting all these painstakingly hurting all these computers it's like getting more mo into new computers。

 making sure that he goes off with the computers that die they get like somebody who's like shepherding this oftennet right and of course there's this guy who was telling this guy like hey。

 but my name is Yo here， I'm sorry I come from a company instead okay。

But give you think this subject of an attack to this children。Because I send them note and I say。

 hey， my name Mu， you pay $50，000 or you pick your website out， yes。跟对对对。So give your computerピュー線線タ。

It's called the distributedbut denial Service Bank。And of course， what tends to happen is that。

The company poies off send the money， let you look at it。

Now DDS is just sending garbage things open the website you think about it as being the physical analog of somebody goes to the radio like hey。

 everybody they come to Krog yes you go to this particular crrog and then all these cars fill off the parking on the and all these people like mindlessly walking through the store don't be buying these people and legitimate customers are likepave like stocks are traffic that's what DDS is about and when this like radio park end then things go back to normal nothing is destroyed it's just availability kind of the pack。

再出啲啲啊。Now you can also do a little bit more at Nearus， you're good for its scac。

You prefer first to send spam， right， it's our friend right。

 you could send things like welcome to Emory or what are some other spam messages？Yes。いや何個をテスた。

Even though we not speak same language or in not same country， your uncle died a lot。本というまね。

So the intent here is that you send enough spam messages。

Do these people that eventually you'll offend somebody who just happens to be in a mind state where they're susceptible to whatever the attack is。

There will be people who have penetrated these spam networks and try to figure out who are the people who respond to be？

And it just happens to me that there are people who just are maybe expecting something like that or people who just happen to have。

do not have the mental faculties that are required to really filter out the subimidities for old people。

There are like a variety of people， there's enough people that respond families suggest just that you can gain about 10 to $50。

000 of baby study the oceans of space。Really annoying， but that's what's on cognitive of me。This。

 for instance， was the Maririosa off before it was taken down by Microsoft。

 it involved some 12 million computers。This is several years ago， I'm sure this thought is there way。

Kn that you're toasters on， why is your toaster on？喂。Why does it need to be a part of partner？Okay。

So like this is very returns， guyshu。s your families so this is something I took together。

 these are some of the biggest factors that have been actually infiltrated by researchers to try to estimate the sentence and this is from 201。

So there's a lot of stuff that has happened since then。In terms of the size of these nets。Now。

 another thing you can do is to have click bots。You know how you can have a really boring page on the internet that's like。

 look， it's my dog。There's a picture of your dog， nobody cares。

But you can also put in Google Ad and that and there's so many。

Go into your page and not only likes you talk and you're like， oh， cool。

 there's like you gambling baby。Or like， there's local businesses in Miami。

If somebody clicks your ads。Or somebody that clicks ads on your side。

 you get a little bit of commission。So what do hacks or criminals do， yes， that's right。

 you take all your computers。And make them click that ad。So you get a bit of money。Now。

 if you're Google。And you notice this ad really the min on a site that nobody likes。

 nobody goes to because it's just one dog。No one cares and all of a sudden the volume traffic of cliffs goes from like one to kids and it goes back down。

タと就来。Because we're popular。It must have been a radio celebrity instance overnight success。

Or possibly something what's going on， right？So they're actually been really good at waring these sense of tech。

 but Google and all these players still lose a lot of money to play box so one of the things that nobody really wants to talk about intact tech because you don't want to。

 I mean the whole，If you think about it， the smartest people in the planet are all making advertising stuff so that people click more links right。

 you have all these computer scientists that are effectively just trying to create more of an advertising and therefore。

 if the whole advertising thing is really just like。

Grandmother computers who are accidentally taking links like the whole system kind of falls on the House of cards。

 so it's like one of these3。This is actually a big problem。Now， yeah。

 you can hang up here and then there's just outright theft like the cryipto locker stuff we talked about before。

 which just encrypts all your stuff and then asks you for money and you'll be glad to pay it instead of losing all your precious pictures especially happened to somebody in my family。

Con the business。And fortunately is backups。Network had had storage。

 so the virus went in not only encrypted all the time computeruters。

 but all the backups as well because they were all。Yeah， they pointed it up。

Pitcoins that were requested over to get the data back。Some Russian was。

It's now driving a really fancy car。Now you could also have more elaborate attacks。

 like for instance， anybody know what this is？Yeah。Yeah， this is from spec Center。

 this is a put image on open noses。So according to these official reports。

 this St virus seems to have been a joint collaboration between Israel and the US。

We know this because somebody askeds like。Did you make this virus film， did you guys make this virus。

 Israel， did you guys make this word？No。So。And what they did was a very elaborate。

There everything where they。They took together。4 zero they exploits against Windows。

 each of which we could have sold for 100，000， four exploitsing and Windows that would work against any such computer。

That were specifically just used for this attack。So that you could get access to computers around the planet。

 it checked whether or not it was in Iran， right close to Iran and if not， it would just like。

Sacrificing itself and then。Was it was there were started infecting USD drone？

So like flash drives and I didn even movement in between。

 of personal practice it kind of like save sex with the USB sticks you just like move them across and spread whatever you mean and so this started to in fact。

It had computers that were their gap meaning that they were not connected to the internet and it checked like oh am I a part of the computers that are in like the re power plant like that's over you I'm going to spread here and then it even had a driver inside of itself that the sole certificates from like two I think Chinese companies to sign drivers so that it looked like it was a Microsoftsof approved driver for scatter controllers which had this industrial controllers but what it would do that it would follow and learn how this centrifus was being used it was connected to just learn the daily scheduleul over and record it then eventually it would exploit a fl and the scatter controller and start spinning the centrifuges really fast and then really slow and really fast and really slow and just to kind of add a hint of irony into it it would display everything was going normal based on what it had learned about the regular behavior so you have only signs that looking at the center。

There's got absolutely banana， and all the meters seem to indicate that everything is called。Now。

 this attack was particularly done because it's hard to procure centrifuges。

 so the centrifuges that being used in Iran came from Libya from thedahi Stash until they heard to attack。

 but this apparently reportedly took out some at least 20% of the nuclear centrifuges。

 which was intended to slow down the progress。Enrichment of uranium is an extremely elaborate。

Why do we know about it？But know but because somebody messed up when they were making it and instead of just targeting a few places。

 they accidentally put in something like like attack the whole internet and then people put theres like this intern was just starting like one of you guys like starting at a company and it's like again。

 just take some binary from the staff here and just try to decompil and see what's going on and they would。

I had no idea what's going on No no， no， just's skip about it。So this is like tens of megabytes。

 like it has its own update surface like this virus updates itself。

 it's like waves rate well updates itself and so you it starts like oh my Lord。

 there's like layers and layers and layers and layers and this is one of the most elaborate contraions that have been created and this online war that's being weigh。

嗯。你さ。Yeah， RSA， but perhaps for some， theyve very a little op impressive about this。

So that all the security all the keys that they won' be using in 2012。

Some of you just got to know the seeds to all of them。Moreover。

 they offered somemigrant Grite party offered one of the secretaries who working there。

 a job if she could procure a list of parties。They also have the MAs list of who the clients are of the individualized A。

And what happened was that。All these companies eventually start to be like， yeah。

 we should just come out of the closet， right？Google admitted that they had suffered some very intense hacks。

 manuals let the trace back to China， Yahoo has intense is almost laughable Juniper。

 one of the makers of like Juniper and Cis makes some of the biggest marauderrs in the world。

 synt owns very signed， which is a big deal， so they get like the forwardd signatures。

 but they also make the antivirus and yeah。

![](img/2b62efbc79915e05340232537524ca63_11.png)

So when my company， when we like attack a company or like。Oh great。

 they have antiviruss so it just attacked the antivirus server because antivirus is really craply written and the antivirus has access to all the other computers we're like no game over it done。

 it's like the worst security thing that exists in the planet。第六位。Given this information。

 so what happened was all these companies are happening they started saying like we need to be a little bit more open about the fact that federal scheme。

Was maybe the question of if I just lock the door right。And I asked him， how would you have？

It you answer that question。If youre actually imagin or gunpoint， you' like。

He you up the acting tools the。What would you do？那就是说。Please help me I'm at a good point。Yeah。嗯。Yeah。

We back over。You could have an actual cycle you very about。So let me just show you。

This is one of my favorite slides because obviously I spent a lot of time making it。

 it is in fact how people hack today。So oh， this has kind of what security is like today。

Whi is that people reinforce their front door。Imi you， and they're like， I'm really good front door。

认为。Yeah是在。诶诶 so诶。Oh， I'm not quite there at this slide， there's one more slide I want to do。

 one of the things that people do it's called fishing。



![](img/2b62efbc79915e05340232537524ca63_13.png)

So what do you do as facing you you open up your Twitter account and you something like that's your password then you answer your credcious around all of this and you realize I don't know it's Twitter。

Oh god。And if you realize that your password be them you use the same password everywhere and so your one and only password has now left the internet right and like you're getting along in times on all your devices great you're like oh and like you also realize something'm like oh maybe it's going to click that email from Citybank even though it was really pressing me to click it you're like you have to do it right now and it's going to be delete and oh you're not going to get that parcel unless you open the attachment there's an attachment and your UPS system going go away you're might be losing something you said oh no excuse me。

So these things are examples of phishing attacks and you might think that they're all kind of silly because you look at seafood diet and you start to look at some of statistics。

 when you look at statistics from Canada， you'll realize they're like well actually every day now you receive about 156 emails that have fishing attacks in them and of these about 10% or 16 million actually get through filters。



![](img/2b62efbc79915e05340232537524ca63_15.png)

And so through these filters。Half of them get open。

Having the open email there all this very interesting to know how to par。

 it's going to go away soon and even so you'll start to maybe respect to something is' not that good。

 but yet again， 10% of those 8 million still opened in town， 800，000 every day are quick。

Did you click the leaves？You open up website it looks very legitimate and 10% of theres still 80。

000 full for scams every day with information that has quite a lot of value in the internet。

 including your personal detail， possibly the account information this is a really wide net。

And if you're not going to go whiten that phish effect， if you really know who your target is。

 you can do something called spear fishing， meaning you just want that one person。

 and this is something that extremely flip， it always works。



![](img/2b62efbc79915e05340232537524ca63_17.png)

嗯。So let me show you。中。Suppose theres this。Information you want to put there。就是啊。

Source go to something or there's like the back details not。

 or it's the unreal experience from that latest star。

Or it' something that you just desperately want here， or want something you want to modify。

 you want to add your name to some list or something。Or how much you attack the specific target。

 Well， normally if it's something that's extremely important。Living behind some fire， right？

And usually not just a far everything is starting to protect this thing from being penetrated， right。

 you have this whole network and nobody can get inside and like if you think about you're being hacker and you want to try to just get straight in。

 that's not really feasible。A lot of people still think that this is the way hackers work because it used to be true but 15 years ago。

 it is no longer true what you do today is that instead you realize that most of this information is living with this some organization and any big organization has its own fl。

 including the fact that employees and the employees has to be able to do their job and the job usually involves something like say responding to email so this is external email some way with email can arrive at the site because what you do is that you send an email that has a very fun attachment that specifically the to be a part of。



![](img/2b62efbc79915e05340232537524ca63_19.png)

H along an email over here， just make sure that it goes to that person that I just started the company and the email says is like。

Hey， I'm this guy at the company and I need to to check at these accounts or or things like that and invariably somebody will click it。

And now there's going fix it， and you know what'。Machines they have all you can in there are machines。

 you can walk around the company， you're all just like going through a tunnel that's looking like it came from inside the company you eventually you make your way to。

the system administrators computer through lateral movement， none of you have access to everything。

 you're trying to pick up your stuff， you just tunnel it back tunnel and nobody will be the one that happens all the time most of the things we never hear about。

Because they just don't right we only ever makes what I said they't be embarrassed。

 because company but， no， most companies don't never find out。

You're only hear but the tip of the icepir that people get caught。

 and those are you say not the best people， they up all the time。He。

 so I will show you next time some actual attacks and some like。

So stay tuned with emails for more additional information above you。

I have office hours that one that is interest。Thank you。



![](img/2b62efbc79915e05340232537524ca63_21.png)