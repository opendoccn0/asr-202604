# 【全集】埃默里大学-黑客课程-计算机安全与漏洞利用-中英字幕-p07-Lecture-7---Nop雪橇与返回到Libc--BV17YQmBoEG9_p7-

呀 hell到。So first of all， the observation that I've seen。Rsin Ho and we do that I think。ルば。での。

It would be great if you guys showed up，'m I'm just going to say this for the video because I know there are people in there。

But of just watching the videos， it's more fun coming to class， hello， okay， thank you cool。

So another thing is， how was Bucker live？Maybe that's why I'm missing people okay， not the bad。

Thereあごいます。You don't know what want to play no。I had can' find readings for the nos I had to like Google。

 I can't find them。咩过你。欧问真啊啊。So you mean there's a lot of really bad book。诶。

Someone is in the underground。But the book itself that comes to pass has a chapter I think or not。

And to this。有啲快诶。Any other comments on this to look at the scoreboard， how I went？So， we have。



![](img/551cba9cbf8617ebbfef0654037f5a92_1.png)

Rose here， breath for them。So it's right on here。这等啦 예。Actually， so oh， well， doesn't work so well。

Let's what this computer laptop so。Here is the boardboard。到时飞啲诶。我有。

There's at least some women here within complete everything， right？😔。

Usually it tends to be all the people that do really around their dont。For those of you didn't。

To all of this， I guess all of you made pretty much everything， that's great。Okay。

 this's actually good progress， but nobody had to scoreboard， what's up with that？

I couldn't find the that though。四百万た。出てくれな。系 think。

It was a hint for like many leaps ahead of like what you should person be doing right。

 so it's a pearl script， so it has to validate what you should meant to it。And therefore。

 it executes all your code， therefore what' your code executes。Gives us some to to shell。

Then there' are several ways in you that you can proceed one of them is that you can try to create like an open socket and connect and that will definitely kill the pe script with that where it can just。

Create a channel under the permissions of the Pe lab user。In some location。

 and then you can execute that and become a popular user and then you have access to all their stuff。

And all the processes and then there you to start modifying the cost strips。

 maybe the hint was disturbing outside it， I added there just to make it simpler currently。

That wasn't the case， because this is the first year nobody had to。

corU it is completely painted by now。Maketure for。So yeah， it's very kind of several。Of first。

 the happening。And the future's one， I have these open end assignments。

 they're actually doing all a lot of work that is're supposed to be funding extra kind together。

If you what we're doing。

![](img/551cba9cbf8617ebbfef0654037f5a92_3.png)

Anyway， so getting back to any comments on this？Exercise， was this kind of。

How many people thought it was too easy。A many people heard was just right。Again。

 was in the harder kind of caliber of things。O。Okay， that's good to know。

 that's actually really good feedback and then all the empty seats out and all that they're sitting。

 we'll try to read into that some month。We're going to be moving now to。

Projects that are going to have shorter write up。And more hands on stuffre going。

I if yout be able to Google Ad all they're just。They're open to be on tripho。

 so they're going to be local access to train and I've opened up the next one。

 so let's just talk about that one at the end of the class。

Is due next Friday so the 30th September it's going to be four snack。Cool， anyway， so。

What going to talk about today。

![](img/551cba9cbf8617ebbfef0654037f5a92_5.png)

So just to recap a little bit what we did a week ago。

 so it's about exploitation just kind of go through again and exploit because it's a little bit new when you see it first and it's good to kind of orient then we'll argue about some of the things that can go wrong。

And how we overcome that。Okay， so remember that this is the type of typical situation。

 there's some buffer and there's some string copy or something there's the simply coat that's here on the right hand side and what you see is that。

I mean will't request 128 bytes for buffer， but we actually get is in this case here。

How do we find the actual true size of the buffer？帮啲生。Look at this how we goes to Cha。有证据是。

The way this bus thing here is used that is the first argument the stream company。

 the first argument the stream company is the last famous person to the staff before calling it。

 which is this EAX signal over there， which has the value of point or a OX8 Diego away from。

So there's some trend point there。O 88 fight。From there。

 there's the beginning of the cover and then you write the fortune。

 which means that after this many divides， you would reach the old frame pointer and then after that you'd reach the structure pointer。

And now how is our calculus today？It's even the same number as that。Finally， you just bit。

Our numeric skills today， can we figure out what the horse age is？The。我钱。モモせ。O the half of O 100。

 which is 256。それとに他にあると。ok。So it's 136 bys even though we requested 120。

 so that's something to keep in mind so we have to put in 136 bys and then。

The next fourtes are going to be the。If I keep power volume beyond 136。

 the next four parts will override。The FrickSa Dream pointer and then。Yeah。

 but just over at the next four bites， the state of。Errors or faults that I'd be looking at。

 what will I see？If sea segmentgregation fall been a weird one right， why。

 why are they weirder then if I go even further and just override my construction point with in which case I' get a craft saying like I'm trying to execute that voice 41414。

Why are these frame pointer ones weirder？You successfully return right and then you start to do stuff right。

 and then you try to make some indirect retrieval of something maybe be a legitimate address that you put in。

 youre try to pop something off a stack somewhere， it's just that it's a memory access rather than it being the insertion pointer。

 which is just like more obvious。But when you do the DM trick。

 you usually see that there's somebody kind that access memory at， whatever it。不是。So。

Let's just popular over here。嗯。And we set up the staum over here and here's what taste a look like dys graphic that we have the old pin pointer。

 we have the old destruction planner， but we have the argument。

And I was showing this thing again because there's something new I wanted to see here which's kind of looking at the stuff that follows。

 even further than the old search。The old spectrum。Okay。

 so we're going to subtract here in this case it 98 bytes from ESP。

So now our second starts over here at the screen thing and then end there at the base。At the old E P。

And we're not going to call。There's legal operation。So we're going to shove into our spectrum at OX4。

 we'm going to shove into the second argument to string copy。

 and I'm going to put in the first argument to string。

We took these extra eight bikes just to provide arguments to three companies instead of calling push twices。

 which set up the entire spectrum， including arguments for the next。

So me have start the talking here always 88 and then quote example here。

 call by1 point0 search window， right？And then at the very end。We're going to pop off。

 we're going to move the frame pointer so like the first bullet thing over there into our。呃。

We go seconder and then were just pop that one off and return。So at the rear end。

 this is what happens the screen thing here where now our stack pointer coincides with the hair printerer and then we pop off。

 so now our stack points right here and our frame point is whatever it looks up here further up through larger edge。

说话是 good。So。Notice that。The arguments to the function。This vulnerable functioner called1 and1。

Still exists on the stuff。Where的。Whoever called this well question artist must have pushed arguments right before the callos。

Where are part of these documents？So it's back immediately after。

The instruction point are let we just overflow。Interesting， this will become。

Interesting in a different context setting it， right？So。Yeah。

 if we overflow this is kind of what it looks like， we'll at say。And个。说。We the7 so for。

 this is to distribute。Okay。中。Given that we have control over EIB。

 what we did last time was just to jump into。Either quote that's already in the program。

 so it's like the Neverland function that just happens to be there and it's really convenient but that never happens of course it's Neverland so instead we jumped into。

Some data， so we control。Specifically， we comes into the buffer itself。

This is cool so filling the garbage， we fill it up with our code and here's going fill it up with a bunch of code and then just follow it up with these instructions of。

No。I mentioned that things became a little bit variable。

 that actually this graphra wast so deterministic。And Mary mentioned this in past。

 let's investigate that done a little bit。中。At the very base。

First thing is I could push onto your staff in the program。

Are the RV table at the first arguments to the actual program， followed by the entire environment？

Because guys remember the environment people that has things like user something。

Ponic was at home director like all this information is used by variety of programs to do things like。

Caller highlighting and figuring out where my mailbox livess。We're setting to like registry。Very old。

This list at the very bottom of this stack。This also means that if it changes a little bit。

All these stack efforts is the Paul organ。But I suddenly add another thing to the environment。

Can I run this over for？My buffer location here。It's going to be off， it's going to change。In fact。

 it's so sensitive that when you run a program like the exps of In writing。

 if you run them just on the console and you run them within GDP， which adds an environment variable。

Your buffers are going to be misma。Extremely confusing， plenty of questions today。

If you look at like this is the address， I'm looking at the TDP。

 and I'm showing you this going explain it doesn't work。

And this is why we want to build in some robustness into our export。So the idea there was to say。

 hey， let's create an noster， right？Now the problems could be exacerbated even pretty。

Which is the defense part that we came up， remember the defenses we brainstorm part。

 one of them was like， hey， what if we just like randomize？

As long as the program is internally consistent and can find all the things in the libraries。

 then making things randomly。W do alert because then the attacker can't know where to return？Yeah。

So on motor assistance， there is this thing called ASLR Ad。And yeah。

 it's took days to learn all offers。你实我家。The view of the program of what the process actually looks like。

 here's how you can actually find it up， so there's a file called S Prox。

The current process I could just be self to identify your own process and then maps so this pro file system and Linux is something that's not actually a real file system you go into it they're just a bunch of files that are all zero bytes and so forth that they're generated to give you a view of what's happening inside kernels the actual system so in fact you have a。

You have a number of these filess， let's just go on and explore a few of them over here。

Here's that proc and there's a whole bunch of garbage here and you' going here and you're looking at oh what's insect devices？

And if you look at this file devices， you see that it's just like this 0，5。File owned by group。

ItBut when you actually open it and try to read it， it had all this stuff inside of it。

Like going to of this magic pent in Harry Potter， was like nothing like this。

That's thec file system it has all these information that is very useful。

 so if I just go to the self here。Sell here would be， as you can see， it automatically changes to 2。

3，014， because if I look at who I am and I grip my shell here。I see that。 This is。My ZF。

That's my this beautiful br。Over here this is the process I see for my own shell and aside here you can get a lot of information I can see things like mount info like like where are things mounted in my shell。

 I can get information about what I have open statistics like a nauseum right this is like data lut like you can really go all in here if find stuff but you can find this file called map。

And what's maps？Maps are all of the memory that has been allocated。In particular。In this process。

 so every process kind of sees the same thing， all processes in unit system。

 they think the world looks the same well， they're all in a very ecosystem。

They think that their process is located at OxOA door or something。

 they think that their library is located at these entrance and so forth， this is all virtual。

That's where we have virtual memory abstractstruction so the current trust do strives to keep this separation。

 this isolation between different processeses so that they may all kind of like plunder and take memory and do all this stuff without actually affecting anyone else you try to have rather operating system where everybody can like access all their processes memory。

放佢嘅。家喺边度。You terrible thank thought。It's bound to fail because of the lack of encapsulation。

 the lack of isolationulation。So anyway， this process over here。他是帮助各会程。

All these pages that you've seen right here， they are all library pages here LiC， LD。

 this is all this stuff limited access to be able to actually things to print that and so forth。

 so if you want to access print that it's going to be located somewhere here you are the addresses and you can see that these are actually 64。

things further up here， you can see on actually 32 bit addresses。

 so they include things like basic kind of。Basic sections that have been loaded from the actual file。

 here's the heap itself， and you can see the heap is pretty big。

And what you notice here if you look at it is that。There are some bits on every single page。

This is whether or not you can read this content， write to this content execute。

Well I know it's somewhat prepared。这个。诶。不た。Do remember right？And I do。This is a defense。

Often stly written as this。YesW。Ex were。Right or execute。 some data。Execution and prevention。

We call it。F nice， none beautiful。This thing here also the synonymous with a bit that's inside the CPU that says。

 hey， I don't want to have these things at the same thing so specific enough to enable when things are regarding so that's one level of protection to make sure that things are that were simultaneously。

The other protection is actually evident in here if I go into a different process。

 let's go into some other random process here， we're going into 241。

 we're going to cut its map over here a boring process5，2。72， cat maps。And what you may notice。

I said things are。Supposedly all over the place， are they？Let's sees。呃，可の。Brananddomized。Oh okay， no。

 they're not actually all place， so what I just found here。

There's a file called current and says this is a file that I can write to and when I write to it actually make changes to the computer。

 this is a mainstream me to communicate with the current he。

That parameter option of randomizing virtual a space， yeah， it should have the value of。

I just read it and then zero if I pointed at something else。

 Ive actually changed how the kernel deals with applications， so let's turn it on。

I' me go ahead here， and I'm going to say。This is。To echo to to this file。Maybe saying an end。Okay。

T this。可了嗯。Okay， super。Thats that unless， the wrong process is going to try to write to the file。

I want the permission， is Colonel。那个了。なんでま。系啊。Frooks， yes， fs。Minimize the use space okay。And， okay。

 so I'm going to just cut proc。South map， okay。'Just getting for the self now refers to different LS instances。

Notice what's happening here。Okay。T of these addressesds are changing。In particular。

 everything here that's built here is stack。いで sell the key。here。When I do this repeatedly。

 they're all in different places。That means that on every execution。

I rewritten now that's true Linux in windows it's actually not true because it's just at the beginning of our system。

 we get random segments and then。That's something。It's kind of because of the way it think outll there on windows。

This is a huge vulnerability， and we'll talk about that。Now why am I talking about this。

 suppose we're in 32 big space here。This means that we need to be able to figure out。

Information about where we are is going to be。Explain right？

So one of the things we have to be able to do is know France has that。We're a frame pointer。

 so if I run this phrase several times here and I just try to get the frame pointer， I'll see that。

If there's no outer space randomization。It changes， it doesn't change a all。

But if I add a parameter to the program。Just again。we turned off address your bid randomization。

 we will program all the students to start gift current frame planer， crs it out。

And I run that program with no parameters， and with a few parameters。

 and then with longer parameters， and then with or a number of them。

 why am I seeing these shifts here， what's going on？These three numbers， thanks some explain。明。嗯。

As a parameter， as just scores as more parameter。是。So how many more fines were fishing here and here？

The difference in emphasis here is。And here an a small front。高就是。Thank you。Now。

 remember when I talk you about how the compiler and the processor really strive to have certain alignments？

So here's 16 by the1。So if you add a few morebis here and a handful of bikes。

 it'll be like it could be 6 it could be eight ptes， we don't have enough information to do it。

 but certainly a it's going to round off the numberbis don' fit so that things end at certain bond。

here there's going to be mobiletes between every single argument。

 there's going to be an array of pointers， so each of those is going cost forward。

 there's a whole bunch of cost in here。喂。But this makes it extremely fragile。

 what's annoying about this is that when you're writing your exploit。

 you tend to be constructing that exploit buffer little by little。

And as you discover more about your program and you add to your buffer。

 you shift all the addresseses that you had previously pinned down。

And that could be very frustrating。So it sometimes those helps to just have always the same size of buffer and then just make modifications within because then you're not running into this pile。

Okay， so here I'm also shifting things around by adding。嗯。Where second why would that change。

I don't understand what this was。而不美。That should be different， maybe it gone round it up correctly。

I don't understand that why， this is something。The next one here。

You have a whole bunch more variables over here？And。That shifted it by another teaching by。Oh， okay。

It didn't get experts， it actually didn't become a part of the environment they here we made sure that it's part of the environmental system by going export。

 in which case being considered or not。あ个。中。Well， as I said before。

 the things that shift things around include the nine things they， what term are you writing？

What host them do you log in from so I feel like if you have a screen or something open or you went in and you run your exploits and you logged out and you went back in from a different computer。

 the number of digits in your IP address or the host them you look that can actually affect your exploitation。

それは。嗯。So to contrary this variability， Richard is notleiding。また。And that was a very simple technique。

 all we did was we'd just have the surplus bites in the buffer filled with knobs and we tried to jump in the middle。

 which gave us some kind of variability cushion because we could hit any one of the bites。

And there an upside。And we can Google that for execute。So it's like the simplest possible technique。

 right？More probability of success。So normally you try to go into the middle of the knops that if you can try to do the calculations。

嗯。But in this case here。今なです。Suppose we didn't have it， suppose says this wasn't enough。

 but of for if you was really long Sheco， we didn't have space for a lot of knots。

Is there anything else we could do to try to。Hel you determine these addresses？Will better。No。

Where would you create it？And the this is all in the stack。

 just you've been somewhere else in the stack。But we're on stuff。How would you get it there？

What's at the very bottom of our stack？Yeah， so that's the stack frame， the very stock to tell。

 the first thing that can push up there are the name of the program and the arguments and so forth and then the environment table。

And we can affect table， so why don't show our little code there？So。嗯。

Here's a way in which we can just print out the environmental table。

 you say like can take the environmental table here print up the address of it and as well as the。

This us a member。So this is a problem that tells you that different things aren these particular addressess。

 and this should not shift as much because we're not adding anything to the environment table。

So borrowring any address space randomization， you will not be able to do something like this。

 you can say， hey， I' want an expert to thing called code and it's supposed to been paying useful for characters。

 sayF。You should run this program and they say， hey。It's a decent。

So now I run different things next1 minutes。嗯喂来。So now you could just shove that code into。

 oh like sho some nobs of any length。It's up to you。

 you can have a very long mops step into that wire pump followed upon her。

So let's go and you're fine， you can even go further than that to say like let me clear out all this other stuff this crut on the stack。

 I don't care about the user name the hosting do like that I'm going to actually get this program and all that shall know is not knock knock knock knock knock followed by the exploitation code right。

Then you rarely pinned it down。That's fine， and you would do that by saying， hey。Remember IVA。

 we had the third parameter here， which is the environment Temple， which we put as a nu before。

 but doesn't have know， it can just be our rogue coat。

So we can run it over here and we know exactly where it's supposed to end up。

That's much easier to predict， right and sometimes this is important because we need to be able to predict。

Things on a remote system where we need to be able to build it front Indonesiaia。

 so I think it's nuts our remote system。So here's what happens in China that is in our mechanism from before。

Then if I run this program， you repeat stuff on the printer， you get stuff all over the horizon。

This is the prominent here ASLI， so remember I set it to two。Instead of it being zero。

 so what does it mean？Well if I put it at zero， it means that there's no randomization going on all。

 the most efficient way to go。You can very reliably predict what things are going to be in the memory。

You make one。He have to randomize where the heat goes。Saacs and ven out patients， which means that。

Ship libraries are going to go into around books， right？We'll go the pi this bit。嗯。就这么一个法。



![](img/551cba9cbf8617ebbfef0654037f5a92_7.png)

あね。嗯。Here， I'll show you the。Show you the full one over here。

Randomize VA space just to show you kind of the progression things。



![](img/551cba9cbf8617ebbfef0654037f5a92_9.png)

Oracle。Let's stop over it here we go。😔，你。Here we go， number zero no representation one conservative。

 so its stack5V DO， so number two here， if you put in fullmo over here。

 what this means is that every single time。He called the equivalentent Def F that called BK which says。

Hey， colononel， give me some more memory。That will be randomized。

So it's the least efficient because now you have to have mechanism that deals with moving things around and rerouting them。

It's also the most secure because now the maximum of the memory that you have。

It's in good and random addresses。This is important because as you saw on the pace over here。

 when I started doing this repeatedly。What do you notice？Im to do this repeatedly。

Some of these things changed。Some don't。The fact that some of these films has been the biggest liability for security over for the past like eight years。

In particular in windows。If you have a library， you have to specifically opt in。

To have your things randomized and some things like that don't want to be secure like Java。

 they're like， yeah， I don't care。 So if you have Java compd with your binary。

 it's what's going to be in the same location。 So that means if you attack the program you can always jump into。

It's a job code， because you know exactly what it's going to be。

This has been a huge obstacle to wind security。嗯。Another thing is that the base of your actual binary。

 so if you look at the binary base here。You see that theres is。The three copy 00，4，00。

 this part here， so keep going up and down。This was start。That's because。

The binaryr just wants to be able to start executing an image where all of its main things arent like this。

Base location and then everything else。If you want to overcome that。

 and be able to round as even the base of the binary during' the multiple。

Position independent execution， meaning that you can execute where and it's going to have to figure out the relative opposites or all the different techniques。

It adds between 10 and 20%。Latency or like penalty overhead。On the runom up here。否证。

Which has been deemed to be too high to be default。But now what's happening in Linux。

 and some others have said。这个。Pridous programs are kind of forced to have this。

Extra performance over。Because then you can run us pretty？Let's just school？So now lets me ask you。

This is the defense that we have。What do we do as hackers， about this defense？I actually mention two。

 but let's just look at the average space randomization for， What do we do？Andちっと写。

It's something that only the route user can do。 So it all。Yeah。

 so which is kind of the little whole point of the hacking to get that access the。

So or you can call them up and that's really nice to them。This is John from T。

 can you disable all the security defenses in Europe？

You have no idea how successful that strategy would it amazing like you think it will fail and it like never does but you can actually call because that yeah。

 I'm John from a accounting leads an administrative password on my computer yeah。This is生 yourタ这什么。嗯。

Anyway so。Where was saying？Yeah， after space organization。This is转I外。你是。

I think you did a quick example last time。青と。But I retrieve it by looking in the finery and where it would the mounted where this math thing would be。

 but every time a now would run it， it would be a different location。

And that's the whole caveat is that now I would have to run as many， many， many， many times。

To get the location。Now， actually， if we're in 32 bit most， like what I'm talking about。

 the number address us to try is actually not that fit。It's only a few bits of energy。

8 temperature which is。大。But for 64 business， you have to a lockmore。So what would you do？

You're in your hacker collective well there's World War III going on and you're in that state。

specialial unit certainly attack the enemy。これ是。Thinking about your life。た。

of pattern now that's actually not a bad thing and we'll have a whole class dedicated to that here are there patterns where nonhe be found。

put on a T hat and sort of look at random sequences and see a pattern because something there are。

 we could do that。These sequences are suited by something known as the pseudo runner writer or the kernel。

 tries to collect all the information about how you type on your computer all the time the between packets on the network。

 everything that it can of just like marches together and stews it up and tries to create this source of entropy that is a little bit hard to defeat on this。

 you really know what's going。If you actually- this is true， if you have a network device。

It's just like a little thing that's sitting there on the wall。

And it has no keyboard for it has the model it has no way of really getting any input like that。

 the only thing it really has is like the packets that are going through it。

 which makes it extremely hard for it to create anything random them。こは多たです。Apps。

It has been shown that these devices。Are extremely predictable when it comes to figuring out government。

I will give you a little quick quote of that how many people are familiar with RSA？okay。

 so know whole I it's really hard if you have like you have a P and you have a queue like two primes dareant thing my screen2 thing in Now to generate this giant primes。

 you had to have some random sequence to get there。So people look at it and be like， okay。

 it's hard to factor， but let's look at all the public key this number on here of all these different devices that are in the unit。

There's lots of SSL business， and instead of running practiceization。

Let's just run so supposeosis is sub device one here and like device I。

 here's the device J here has another。Even nature。This' is around GCD。

Great is common divisor of N and N2。Now you would expect that the primes are truly random that this would be one。

 they had no primes to common。So many devices had so little to work with。

 the generate keys that they actually had a number here at those who common。

 they had to have a prime in common。What can we do now？But suppose we get that we know that。

PI was a secret to PJ， right， suppose you get this。Well then it's pretty hard。

 pretty easy to find Q from that between divide n right and now you have the two primes。

What can we do with the primes in RSA？Yeah， you can find phi。

 so it's just p amount of1 timeq minus as long， that means that you can find D corresponding to the E because the inverts and the ring。

 that means you have the entire private key and you're good to go。嗯。So pretty clever。

 and the reason that this is clever is because DCCT is extremely easy to compute。

 it's like it's one of the oldest algorithms we have， the eucli algorithm。

 whereas factoring when you have no idea。If it's easier or hard， we just think it's hard。Anyway。

 that was a little side here。Can you come back， please。H来。weOkay so。Not normally。

 we try to predict the sequences， I would say it's hard。The other thing we'll return turn to is。

To realize that while we're executing， these addressesds are not changing。

Which means that if you're attacking a service and service by definition needs to be up and maintained its own IP。

 like Apache or some web service needs to just sit there wait for connection with them sprawn on new。

 and all of these are going to have the same addresses。Throughout the execution。

Which means that if you get the term multiple times， yeah， you can try to guess the address。

 but if you have any way of leaking information about something in the program， like， oh。

 I give you a pointer。Or am I debuing or printed out percentee or there's some way for me to disclose any of the information internal to the program？

That is information that I can use。We try to figure out where EI is for anything else。

That's the way exploitation happens for us today。They said we have this information disclosure parts coupled with these overbooks。

你分。You can read sometimes more from the like if you're able to read a buffer longer than you're supposed to。

 then you end up with all information， in various good quantities。Thank you Member Hartley。

Those types of information to close folks。Does it make sense？Anyway， suppose this is on here。

Here's the。Here's the state of affairs， so we have normally in 32 bit assembly O for kind of the base of where all the application stuff is going。

 this is where your code segment， this is where your program is like it's where it begins its life at this particular amount。

猫。Suppose we have this thing here。And we want to。wantテぽ。And we have。The additional。Drawback。

Of not being able to inject our own data。We're overcoming the second。Good friends so we much。

We looking on this guy here。这个六。Exerpt，erpt and exc。当月是9。我て。This is a key observation。

It really changed every when you was taken to a fullest extent。What if you。

Thar to look at all the code that's。Finallyer you're ready， what if there's useful code？

The simplest possible example that is what is this？Thing that you're attacking。

Already spawns to shell， but if it has。System or exit media or something that's already there。

Couldn't you just call it？你看看。Amiliiorated somehow or like adapt it to your purposes。こ啊。Interesting。

 right？So let's have a look at this。 let's take another look at how these。あてこれ。

We have these tree hockey things which has our argument our CP and stuff。放。

We also stop here at Cutford， is the end of that， a our implanter。Now we're about to call。

T coffee and I'm going to leave right。After we post two coffee。According to its manual page。

 if we look at the manual page。It returns。

![](img/551cba9cbf8617ebbfef0654037f5a92_11.png)

回。It returns。Of pointer to the destination stream test。



![](img/551cba9cbf8617ebbfef0654037f5a92_13.png)

So in fact， it returns。In this case here。The CP address。You register。If I return something？It's anI。

 so EI contains a pointer， which contains the address is suit。

That's the state of affairs before we do that。I suppose。That's。The actress was。

Suppose it has everything we need， it has the code confidence。Let's defer this a little bit。

 I thought I was one slide ahead here， let's defer。

 suppose that we can inject data still and we can execute it。But we don't know where things are。

The streamco theory returns the destination buffer。

 which is by definition the thing that we cockied our input into。

And everything's good all over the place。What could we possibly do if we could select one instruction to run？

At this stage here， if our shell code like could get to the right location with you want instruction wrong。

 what would it be？Does that all make sense？It's a pretty random。

 but if you could choose one instruction。Then if you get to the right destination。

 we want to execute the things that we injected into this buffer。St of。

So how would you go to the document？做去。givesives you one instruction from exit states you get to choose one。

 yes it a good track。不我了。That's the one that's going to get executed。

 but after that during on your own。好。Ohll yeah， or jump yeah。Yeah， either the way。

 like somehow it moving through air now the nice one。It's jump thex because it's too by its long。

 it's actually important。Why is it important？Anywhere in memory。Where you can execute。

The sequence of fights FFE0。Will be interpreted as junk yet。

Even if it were a part of another instructor。Why so important why is it important because now when you over at your VIP。

 you just put it at the address 08048491？The CPU is completely oblvious to what was supposed to be in that address。

 It was maybe a part of another。Why did the CPU when they set this up。

 why did they make it for that effort？So important， we'll just do to that。It's not defaulting。

 I'm just saying it's important because。The probability now that somewhere in your memory that you're going to have these two fights together。

This will happen every 1 in 65，000 spikes if everything was random， right？So if I specifically put。

This。Adddress here， suppose this is at a fixed location in memory， this part here。

If I just return to that。And what it will do is to execute。将啲嘢。

Even though maybe the full instruction that was supposed making that was like B0 at v0 which means something completely different。

 it's just now we're in exactly this location， it will' be interpret as a jump thex and therefore we're going to jump into for our second。

We don't have to find it， we just had to fence one instruction。就特别快。Yeah。Inception， so they didn't。

This would be automatic make everything even it by definition yeah on the risk。

 that's true sometimes some processors because everything is before poly boundaries。

 but maybe me have the same thing in Intel actually6 assembly， the insertions have different length。

And the CPU has no way of telling that how many instructions were put in what location you could have a call into in the middle of a bunch Now it's a good idea。

 maybe we should have it so that whenever you do a call。

 it should be a 16 by the line or eight by the line。

But because of all the legacy of what intel to doing in the past， but it does not do that at all。

 you can just like we were doing in a sheltercut， you can call ahead， whichs like call five bys。

 six bys after so。It really has no means of knowing that it should be skipped。

 and they would actually add a lot of fragmentation thats trying to avoid very traffic。So yeah。

 so anyone can find this stuff here？Now of course， something to think about is is there a protection mechanism that should be here to try to protecting it people are currently today speculating about something like that and everything's been proposedlished that's been shoved to pieces by。

しな。So there's this convenient tool here both MSF Elkin。

 it's a part of something called the meta split frameworkme。嗯偶尔。

Marern cry students to try to break into places and you're get to say like， hey。

 I want to find a jump to EAX。And this vulnerable library， I just going to say like， well。

 this thing here it's a call to theX and this one here's a jump to the and here's some motivational one there's a push and then a rep。

This is another wave。Jumping through。And these all addresses make sense。

 so if any of them are at the member location that's not randomized， so if you don't have pi。

 this position independent execution， this pivot point can get us there。

 so even if your stack is randomized your heat is randomized but there's this one instruction of a fixed location in your base binary。

要干啊。没事。How many people think that just makes sense？Okay， are you taking majority in here？

I don't know what to read into like one third time。Is there a one third vote or？

They run it down right。We'll just sum it up。What isI there anything that's unclear here。

 something I just explain better here， I just mark through the steps a little bit you just have to find somewhere let me draw a picture？

Okay so we have our refinery okay and there's a stack summer but it's like totally randomized we don't even know where it is located of course this is all a continuum there's a heap and that's also located somewhere but it's all randomized these are all random right。

But then there's like a phase。That's in a very fixed location。という時け。Thanks， maybe it's Penn act OX。

O go for。4our00， something like that。We have our string copy and we don't know a string copy is going to。

It's executing somewhere and it's going to copy things into like some location here in stack。

 we don't know which one it is。So we can't really guess the address when we over our instruction point。

So instead， what we do is that when we overr our buffer。Here's I say EVP and where say EIP。

 like over at these things， we can put whatever we want into the frame pointer and it's EIP。

 we're going to jump。Into a fixed location that has the。E0。

Which is equivalent to the process of thinking that we want to don to DIX。

So it's yeah not point or chi company we pointed to。

 so we're not going to execute this and now we're going to start executing over here。

 even though this was in a completely random matrix， we bypass the whole random aspect。Make sense。

 we have effect the chain now， instead of going directly to our shell code。

 we jumped into a pivot point that found our shellcut for us。

 simply reusing a register for things were already located the E。够啊。Makes more sense。对。嗯。Yeah。

 so this is the summary of the technique here， put the exploit code in the buffer over at the return disc with a fixedplication。

Brett， now I was just going to jump the AX part。And that's going to jump into where EX。

 which has been filled by the string copy。No know the two。没说吗。

So that's called the jump to register Dec， this is ubiquitous in Windows。

Commonly used that when see you in the book。And here's something that I think I hope forgot to mention。

 you remember how we were always fighting with this wallbi？咁咩都。

So that curse doesn't even enter the picture of windows。Because Windows uses Unicode by default。

The un characters are always going to po by。And one of these bites， in almost every circumstance。

 the roll bys。So it doesn't stop a openble， it stop a a doublenova。收过嚟。嗯。ホ作 was good。

When does this just like， I mean， it's just too easy to sort of thing。



![](img/551cba9cbf8617ebbfef0654037f5a92_15.png)

Okay。So anyway， that's the part here， so I want to actually follow that up。



![](img/551cba9cbf8617ebbfef0654037f5a92_17.png)

With development of the second part that I just mentioned。



![](img/551cba9cbf8617ebbfef0654037f5a92_19.png)

Un to that。ItsScaled。But is to deal with the specific instance of what happens when you can't actually。

Actually good the a right now we're still relying on the fact that this dotted over here， this。

 what's the yellow region here， so this region here can have a sail code and we can execute it。

 but what if we don't have that？So I've been pushing this question in the kind of Lake。

I' mysteriously walking away from the answer， but let's answer that， what can we do？

So what I mentioned earlier was that what is there exposure to code in the program that we need？

Currently， we just did a little bit of that。We just have a jump thing here。

what if there's something like XVE or system or even never the or something like that。

 then that's very useful。So let's have a look at。What that is about this actually represents the beginning of a shift that happened for code re。

 this is the way exploitation is done today is more to use code re the first of this called returns to lipsy。

So going back to our old picture here， we have our stack and everything is good to go。

 we have our pointers， remember that the vulnerable function that was called。

Its arguments are still on the stack right， we have argument two。

 and argument one when EFP keep going right left。That means that any function here that wants to access its own argument。

 so let's going to look at this current frame monitor， we go athoid，4thoid， abo。Okay。什么。

We're about to leave a function。It's done whatever it wants to do。It's not to US on pocket。No。No。

 suppose。That instead of returning。If's a self code or into the place where you're approved it。

What if we return to the beginning of another？Kind of like if you want to do call。

 so you guys wanted to is return into system， like the function that says system and what argument。

What would S think about the state of the world？包是多粉。So replace the EP。With。The address of。嗯。

安 of这个 system。Of course， systems like anything else is going to expect its arguments to be at。

Those conditions。Are they。Of course， nobody ever actually called system。

 so it's just going to look at the previous argument。That were two of the function that we overlook。

Or whatever we put in here， right？Because we can keep all the。Sure just keep going。

These things are not going to be interpreted。还号。So let' someone on them。

We're going try to find some interesting。Fction we order on index system。

 when a prepared its arguments in the stack and that we want to return to use the instruction planning to retention to。

So here's system， and normally it' do something like systems， s bin， slash essay。喂。

Why is this whole thing useful well， it's because in many cases Li is still at the fixed location。

 or like I was saying in the Windows， there are libraries where things are always at the fixed location and mental thickness that haven't opted into data and execution prevention？

So this might be useful。So here's what we're run。We're going to boot in here。

The Act a system for our instruction plan。Or ha。And then the argues of Australian stream benefit。

Why are two I。一つも。Why wouldn't you put the business thing into argument one？その。

It's still the only argument， you know， the last argument this is the one that goes last end。

 like why is it shifted like that？What's the difference between？Returning into the system。Co。他そる。

大こ以はこ。Yeah， it would call in to put his return address。

So normally somebody went to do this legitimately。嗯。

There would be another address would be some old VIP of who we're going into next。

 and then you'll be living here with indicate， and then this would be the first argument the there would have be happy right。

 but we didn't do that but we certainly that build that spell。

So we need to have this filler thing in here so that8 EVP is here。喂。그啊 so。Well， the question is。

 how do we locate up business same Street？初日じゃない。I want idea。Backroom。I can see you。Everyoneone。きな。

You could put it in probably there's in fact something in the amountive like shell equals you can even put stuff in there。

 you can just put in the strength even it's anywhere， it doesn't have to be executable。

It's just a strain right， that it needs to be read， it can't be anywhere。

Which is a beautiful it and in fact it is already in there in several places。

 so that's kind of convenient。In fact， it's in there specifically because what system does is to open up NSH minus C。

幼儿园。So it exists。We just need to put a punch of foot。But if everything is randomized。

 then we need to be a little bit careful。But ideally be able to find it。Either。

Other by finding a accuracy memory where it's penny。Like in the envelope。

 or to generate somehow like know that it's。At this particular。

 it's in this register and get it from a register or copy it in from your buffer or like some way in which can obtain。

喂。Fice。We're going to do this- we're just going to put it in the buffer itself。

So now in running cell code。My she convinceded the business age。系系好冇算乜佢但系。Good friend but there。

It doesnn't matter what it is， the old construction plan thing。So here's supposed to do use this。

Okay。哦咧。I don't know。Okay， so different得。Get like this green hands or something where you're can with。

结婚十分钟。I like buzzuzzers。えと先に。3 x and01。嗯。This point makes sense。We're trying to put in system。

 do you have other question？how十。This is the first closure running， how would you put it？教してら選し。こ大か。

嗯。Well it' supposed to intill our overflow right so it still a controller over what we put in this buffer。

So that buffer， like at the beginning of actually instead of discput in a field or an offshore there。

 we're not planning to execute the shell code， we're covering to reduce the system that's already there。

 who we're trying to provide our shellcut as an argument to it。

And then we put a lot of red there again。嗯。So this is the case。嗯。What are some of the potential cost？

And putting in the characters last bins that H。T you what， let's just give this a spinner。

 let's just try to implement this， okay。

![](img/551cba9cbf8617ebbfef0654037f5a92_21.png)

That's not a totally terminal here Okay， we have this beautiful thing called。Liipy。

 and it's a very similar target practice program。To the one before， it has never learned。

But Never is actually。Never useful。What is never to， it executes not useful。

Which is by definition not useful， or it could be useful， that is not useful。

That has some other stuff， but the reason why it has it is because now instead targetrg。There is。

A reference to system， if I' taking like X VE or something like that， it's going to say like， oh。

 it's somewhere it's not even assembled symbol that I use in the program I'm just forcing them to be assembled in the program。

We still have our target， but our target now has。Nonexecutable。St we， can't to our old tricks。見せ？

But we still want to explain it。 So what are we planning to do， we're planning to say， hey， target。

I'm going to print。136， actually， how big is the buffer here targets see 128 and let's look at the。

This is。Talk argument。Owayice 88 so it's the same， 136 As and then follow up with PBB， CC。

 and let's see where we land。Samentation for。Okay， so this is good and here instead of going to the beginning of the buffer。

 we' have to go into where。我我调。Syst， how do I find system。あります。What was the comment。啊所就是时间。Oh。

 MSF Alscan， Alscan is finding particular kind of assembly command Iran。

It may have a parameter for finding particular functions。

 but normally we just use D toP or object dump something like that there's also a Python cutback material that just like retrieves it for convenience Okay so here I've gone and I've actually found system at a nice location What I type。

I can't hear myself， still Miss。 noise。你都。So what do I do？First does went not 64。83048， okay。Oh， S。

Lpsy start Ma command fun。What's happening， can somebody explain what this happened？你啲。

It's been linked， in fact， the shell actually ran。And it's trying to run the argument。

Loops just starts me。两个。Traveing your mind a little bit。I'm having fun here a little bit， let's see。

Itry to see if I can hack it regardless。Okay， where is this， Where' is this。St。Then okay呢次。

Never mind， didn't work。I was going to just try to see if I could force it to execute something that I wasn't supposed to。

But it never actually bothered， oh。Gun。I' been okay。Sorry， I'm telling some much fine here。Lland。

So that's target good。No still this work okay， it's doing stuff that it's beyond our control anyway。

 it is calling system because we return it the system but the argument that we provided to we didn't provide anything so it must be reusing something it's already on the stack which happens to be the stream underscore or lipsy start main and some other stuff。

Was is kind of cool， but what do we do next？lash BH。And so important。Okay。

 so let's forget it about the business A look As over here， so we want what s bin s S age。134，5，7。So。

 I need then。Seven fewer A over here。AndOh， it's still the same thing。Oh。

So how do I find that address？Tuck the eggs。mightight be able to jump to your eggs。

 I don't know I actually know。Where I am in the program yeah， it must be in string company。

 It must actually be in A。 so we could do that， right， Let's to see if we have。Tsf offcon。Very good。

It could be a fun way of doing it， It's not what I intended to do。

 I just just want to jump with the system directly， right。Actually， no。

 we don't want to jump the a because。We can't execute。To code this in acts。 It's nots sign。

So that's not going to help So we're still stuck with going to system。

 but we haven't provided something very crucial to system。自アテがある。아주 소리거。144， what do you mean？

144 device before the EIP。So going to be。Yeah， but so far I haven't even provided an argument to system。

Right。I want to keep overflowing here， I want to say CC， and I want to provide my argument， right？

What is my argument？Well， let's just put ABCD here for now and let's see what the core files says。

Target。4 32，409。哇。Oh， yeah。哼。Okay。嗯。Here actually what happened， which is very curious。Is that。

System tries to execute。And we didn't find anything at his address。

 but it in France for whatever reason because it was already it pulled up a program。

 that program was for class and then it came back， and then it was done the system。

So when you do the system， what you do， you pop the next address from the stackt， you return to it。

 and that was this address。So that's very crash。But we still have a chance to execute a real thing。

 so let's actually find where in this core over here。

 let's find where our business A stream ended up， so how do we do that？Salmon， say，645s。

What do want to do。I don't think anybody。Can look further away from me。right hereMaybe some register。

😊，USP， could do that。Some of these looks familiar， look at the first floor pipe。

Maybe somewhere further down。Anything look familiar？Anying familiar。Something was saying here。

Anything look familiar now？Look at the four1，414s which you be like。

 that's my stuff instead of looking at a divide， let's look at it in strings。かす。23。嗯。诶。Here we have。

penus8 then an A here。This looks a little familiar， yes。Good， okay。Now it's annoying。

 but this is actually the stack is not randomized。Just because we have a little time。

 I'm going to turn off the recommendation part because it's just it adds to an extra step。

 which we can do， but we're just not going to do it now。嗯。It been along。No， 0。Okay。

 so let's run this again， get another core。7even，8，4，4。



![](img/551cba9cbf8617ebbfef0654037f5a92_23.png)

EP28。Where does our things start， we're looking for a business age。

 which you know the last is 2 f right？So let's try to find this。Anything looked familiar？Oh， s bin。

Ss Ss， we have located it。Now this looks like a pretty daunting thing。

 we have to find exactly the right location， right？That this't sound right？Let's try it regardless。

 so it's D4 AC。So， O X D for。Sorry， AC。G4。At。Okay。Oh， we were even off by four just from that。

Because I added four more pie to him。Okay see， oh， it's right， it's a， it's actually b0。

So what's wrong now？Yeah。It's very makes a good s bin slashh。there's no notad right， oh。

 but we can't get an opad in there， can we now？Oh it what could we do？取知。

It the MSH at the very end of your exports。Yeah， where it necessarily has to have a nu， right？

It's just that those things tend to be aware are。Things are right we could possibly put it after all our arguments。

 It's not about that because then we would stop in string copy copying all the exploit code and then divorce wasn over was the beginning。

え。Oh it's not let's start that， let's just put in spaces here and see what happened。呃。The spaces。

Yeah， because when I do that。It thinks this is several arguments， so let me force the Perarl script。

 let me first target think it's a single argument。I know it's going to go like。Okay。

 so that there's something very annoying about the fact that I have to hit the exact address。

 we had this nice nobsled concept， but can we have something similar here？

What if I instead of doing this having this 136？As over here。What if I just。

Had a bunch of ses at the beginning。啊嗯。What do you think。Let's have that 136 minus-7 that's fine。

 and then our Venus edge string over here。So what are we doing now。

 so now I can hit anywhere in this last territory。Except obviously something is still wrong。

What's wrong。How about a semi？What does the semicolon really do， It delims multiple commands。

 but put a semicolon in here， it you try to actually get that。And not the。I'll。

 it will try to execute get that later it's going to fail， but for now。本书费。

So why did they fail this time？We have all these slicees， maybe the whole thing is too long。

 so let me just make that shorter。So we're going to put that to be 36。

 and then we're going to add A's here。For the remaining 1 hundred0。That hurt。didn't that work。

I said just trying execute stuff。Everything goes banana onary 16。こ哦。We have michle。

What was happening well。Possible that。The stack frame of system was overriding our own buffer。喂。

Because we had our own stock our buffer is and insist systemss aren't executing and it thinks it has the same stock frame。

 so it probably started。Messing with it。Right。But we were a production Michelle， that's really cool。

Now coming up next。We're in the shell and it's supposed to have this amazing thing called Taet over here and it's root。

 I could actually execute this sat to the other one and if I just changed it to uppercase target over here。

 it's going to give me root loses or is it。Oh， no， I am still meeting。

Remember the thing with how SH is annoying？Well， tell you what， what system does is that it。

Runs Sp spins s S H， minus C whatever it is that you typed。

 So it automatically runs everything through that shell。Oh， no。

 unless we've called something called satity to set our privileges。But next stop。

 let's see if we can go a little bit further。And sounds good， Okay。

 I'm releasing a new homework today。So stay tuned for posts on Piazza and stuff on the website cool thanks。



![](img/551cba9cbf8617ebbfef0654037f5a92_25.png)