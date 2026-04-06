# 【全集】埃默里大学-黑客课程-计算机安全与漏洞利用-中英字幕-p06-Lecture-6---Shellcode编写指南--BV17YQmBoEG9_p6-

![](img/92708093320bc1e99a3212fb48ae1e10_0.png)

So， we left off。一次你 no一备。そですかあなさ。Right over。I want to think' a gloss over at the end。当全に的。

But we here。Everybody has an email right respond you。Okay， so。

Some of the things that we want to talk about is， how do we fix？want don't need to fix them wrong。

 I mean suppose that you can make an error just like a about all the time。

 suppose that there's some probability。P that you would make an overflow whenever you're writing code。

 you're tired at night， there's a deadline， in fact one of my favorite activities at my company is if you're auditing source code from some other company。

 you look at code that's committed right before a shipping date。

Because people just like frantingly just have to ignore all this security stuff it's also something that's very visible when you're looking at source goods for games is that initially like the sort of our game is beautiful it's monument and then like in the newspaper shipping it's like everything becomes public and change everything all things it broken it's like go to something it's absolute crap yeah think it broken。

It's always ten to right。You'll make a mistake so the harder the abstraction that you argument with。

 the more probability that has happened， but this also means that there's always going to be a growing number of bug right。

By expectation， theffraction molecule is unexpected effect。

And what we noticed is that the code bases， if you look at the number of lines that are running in your book so far。

 like the pu above in the first class。They're growing seemingly an exponential rate。

The amount of software that's on in phones。And your life becoming un。Now therere actually。

 in the special case here of bufferaloophils， there are languages that don't even have these types of buffer around of course。

 different kinds of。Dr。 I hope we'll get to cover a little bit in this class。They're not。

Use this widely， and it's really hard to take a stance and security and said it's like， yeahy。

 it was it just rewrite everything in A or should rewrite it all in this new language that guess。

Just we。Literally even some lines of code that's already out there。So yeah。

 there's the closed stuff on your phone and there's a new application but the base part of your phone。

 the thing with the teacher call is written to C and if you pro onto with it it crashes。

 there's a full of vulnerabilities， like there's so much legacy stuff out there kernels windows' kernel Linux kernel all this stuff that's all。

 all the device drivers the massive accumulation to stuff you didn't tell about device drivers。あこ。

The talk guy Microsoft。He was talking to one of his friends there， just like， hey。

 so what's the deal with device storage， the other guy of thing？嗯。

And showed them like walk them into this room where he showed him like。

The thing of a device are so every single。The driver manufacturer。

 somebody who wants to write the driver for whatever hardware there is're supposed to be going to get。

Is given this past driver， which is called the toaster。

A driver that if you were doing hypotheticly plug in a poster and there are three methods。

 it's like poster star， poster like commands or something and poster end。Everything。

This is the example of beginning。就。70% of all drivers。Still have those few methods。

There's a poster in 70% of all drivers and Microsoft， like it's insane right。

 there's like the people running the driver software are not concerned at all。

 but security the all idea with。His hired by a company like， oh。

 right black this car the Microsoft fors。Anyway， so there's a lot of legacy out there so that's really hard to just fix。

 but we at this terminal improve the status quo， can we somehow make it better even if you have all this software there。

 even if you have all this pioneer as well as but can we someone make it so that at least maybe when you recompel them or whatever it is。

 you don't suffer from such extravaance？I'm looking for I。Come on， that's fixed 30 years off。

뭐 problem。Do in the heart rate。你哋二果。Higher few people， all the people that already hired。

 and already retired。mean there's some active recruiting effort for co programs because of banking incentives。

 and've heard that they're set for 40 plus years。And most of a couple of programs。二代。

How to fix things， so remember what we're doing in the tea， right？One thing we do is that， yeah。

 sure we can go through and try a retrain， we' try to patch all the bugs， so for instance。

 instead of having getss， you remember this sketch routine that has no bonds and anything。

 did you say something？Which is I'm just going to read in in kind of a particular limit of forces of most four characters had written。

 same thing where all these built in string root instead of running scan up was percent S could of the on what number of characters are can to read in。

 so percent in the input bracket location。Useさ。1年前。There's accent printer。

 you things that have some for limited。That it already helps。

How we areing is that this involves people having to dooo。ま。There's one thing we learned。

Its people are number good math， so often you look at like thats you the stream have you look at the number you're like。

Yeah， that doesnt going for you。I was more stuff to about this as。So we have to do it correctly。另人。

How but some。Thank you。New protections。What do we do。So let's think about it。

 what are the basic constituents？When we overrote a buffer， and immediately after the buffer。

 there was a return address or like shortly after。And we made the return address point to an address。

That we could infer or figure out and now's our code。Those's the basic stack， right？

Is there anything we can do as protectors with defenders of what？Or defenders off whatever。

 like defenders off the universe of computing or whatever like whatever name you want to have there。

 because there's something we can do to start to forwar those types of things。

This would be way the detect that。The system's not running right？Pro。さわが。です。So hold in a second。

 so you're saying we move what code that's already in the program or what do we move？

Just check the stack， we're going to make sure that every code that's run inside of functioning。

So you're saying like just make sure that whatever you're executing some code， it's on。

It' was about the coat segment， so something that was already in the program not in this。

So this is a very good idea。The caveat here is that effectively， your processor doesn't care。

The process is just like oh， I just need to execute something So somehow you would need to enforce this line by line There's also another thing which is that when you enable recursion。

You actually need to have so much to give code on this that。that's a very minor use。

 so what people have done is that they're really forced through what you're thinking is to say let's make it so that at least when we have segments。

You can't simultaneously write to them。And execute。Just thats recipe。

Let's have it so that either if there's some memory segment。

 it's either something that was generated by a compiler。

 which gets it's read only but you can execute it， it's the code。Or you can write to it。那看下。这个是机。

That would be nice， that was brilliant。ちと你。This is called non executable。The long is beautiful。呢个。

We're going to learn how to completely overcome that。说下通通一点。What is amazing。本す。啊道。

Did dont me read that。There's another idea here。Actually， there are several other ideas。

One of the things that is important in the stock one that you have the， assert job。你都。

You're able to jump to some other part of the program and you know where you're going。喂。我这。

Mo stuff on and like when we compile the program， we just put stuff in other places。

So I started internally consistent。The I thet know。分个 up。

Especially when you're trying to lawn on attack from。A remote site。So other。

 when I said putting a return address， it better be in the place that it's supposed to go although the I things with this crouch。

The next time of the program we have been know what are the difference？

Se of recur like my buffer is going to be in a different。What we go randomized stack options。

 what we do is to say like well we allocate things on the stack we're just going to do instead of just like doing what these normally which to。

Wrong things up to eight% or something we're just going to have like 6。

000 characters at the random them or like 5 million or whatever it is something I want to do just to kind of make it a little bit harder to guess where things end up。

有没听。So what's your defense time。Now put your offense hat on and today， how would you overcome this？

パていうか。relative in as an attacker， you would could address there's a general over an entire kind of research point there。

That's an absolute。Chriss like Hollywood growth。How do you make that first effectively jump be irrelevant？

I tricky， but I mean， you remember Knpsets， that's1 long and Nopsets。

And then are even when you do this， this is just randomizing your stack。

 what of your coat to someone else not on the stack。You can fix that in there。In fact。

 most things are on the deep so have the randomest add as well and so forth so we'll talk a little bit more about this level of protections later in the course。

 so the mantra here so we try random as everything and the way it gets overcome is by getting to have a peek at what teams are in manner committed。

你开手。Yeah， you need to add more instructions that are like。

 oh I'm open up a factory I need to substitute over over here you'll add more stuff and when I go back and remove the buffer that I put there a a little bit of overhead and that's something we must always quantifyified when we're coming up with security resolutions In fact there are some solutions that are fairly good but they add 20 or 30% overhead to this kernel and therefore they're not in the living experimenter because we treat un happening to a lot of people。

And we tend to end this trade off。If you have a choice between you of like。

 there's a PDF viewer and comes with a poster and there's a PDF viewer that's secure the poster you're。

Always。Security doesn't really it sell。It's a good item。

 if it's completelybivalent otherwise way to something else。

If there's dissecurity and reduced functionality， you on buy it。こ哪。

We keep complaining about not having security， but were not willing to sacrifice anything for。

That's the state of a。嗯。I mean， by definition， security is are didnt completely。我ややっちゃった。Anyway。

 so this is the other being， the long as a beautiful code section， so I can say other。IRe for。呃。

Right。So you can execute things that are readable and you can not execute things that are right。

There used to be。Back in old processors， there used to be a supposed ability to do this。

 but then it was completely ignored by the CPUOs and the CPU was like， this is not acceptableable。

I actually keep it anyway was like terrible， it' like for a long time， that was okay。

 so I'm going fixed up in the 64 fifth processor there's an explicit fit that says knowledge giveable。

 you can enforce it and people are in the security committee like yeah kill those suspect。背出罩。

Currently， Congress of the upperhen。So really kind cool thing。He。这是那个人件。

You guys have probably heard of it， so back the day。

 one of the worst jobs that I could imagine taking out was be to be working at a coal mine。

And among the things that you have to worry about all them imploing in there is to just die from poisonous gas that being released from me。

From the soil， right？So this guy here， I think partying and like that。

 you remember the deal that like， well， actually maybe we can have some sort of alarm ahead of time so in 1913 he came out was like。

 well I'm going to bring you this like beautiful， beautiful bird here， like a cannery。

I keep saying Canary， was a good curriculum。Manuf of cans， which is not what I'm referring to。

 can is supposed to be the word， so the brain has the part that it keep seeing into kind appearance and it ties really fast if it's too supposed to impose poisonous cats。

AtFirst， that's kind of the cost region。So this caught on and throughout the 20th century everybody could have brought their favorite little songbird with them down for the coal mines and it was a sentinel。

 it was something that gave you advanced warning that something bad was going to happen。

So therefore we have。Inspired by this because we're computer scientists。

 we look at the rear walls and we take it in in the。

And these grand concepts applied in our practice is， we have something put stack。

Can anybody just from this description think about what I might be about the say that？Yeah。对。

you can see if you know the hackers never it at all， but how would you do it exactly。

 so there's a stack and where are you putting it and what is in orange chicken？

You push right for you call function。Thank。対ね分。Yeah， something like that。

 something that kind of cushions the instruction point or o all the data on this stuff。

 right so the little buffer。上出。最。And before we return， we should make sure that the canary is alive。

It hasn't been mono。But就再给我一个。We a special value just beyond the buffer technical corruption before our buffer。

 this is built into GTC when I'm making the boundaries for you guys and Buffler is over。

 I specifically dis this， so you don't have to deal with it for now right？

And it's a worthwhile question about like， hey， how would you overcome this altogether。

 it's actually a really hard defense to overcome for stack over。The tell you this that。

Very few things today are stacks， they're almost all es。嗯。

So this is what happens if you run a a demo that has been compiledly protected and you type。

 you get this stack smashing detective。Cll the president whatever do right。Okay。

 so here's how it's implemented the things are。因为。So what you see here is that as you're finishing the prologue of the。

What it does is that it retrieves some number here at the VAX and the number is stored in a special place。

Start in。A thread specific segment in memory。So something that you can't really access everything else。

Now to have special quote to。What it that takess it in and then moves it here at the very base of the。

Right next to kind of where all our goodies are。And then clears it up so you can create it and does everything that the function normally does and then before returning。

It goes by exors the original values together。And if the result is。SoThis is the sports Canary。

Is the true one？Do I put them together and you want to the resolved to be。

What was the last teacher imagine？Yeah， zero right because that means there's no difference between thats there's been no modification。

 yeah that's true and we'll continue with this capacity， otherwise we be like。

You have to call all the alarms send out the police spot， right？为 simple。

Very little overhead the job。In fact they like one memory operation。

 two memory operations per function。So this is one of the visual。Have。There's stockram。

 here's a little hoified bufferer， here's the scenario， now here's we said EPX， ET and so forth。做啊。

水ぞってこてください。Get the canary， put it on the stack and then there iss it， and they're going back。

 or retrieve it on the stack， compare it。And if it's okay， we did that。

So the way the canary is set up is that it's either a fixed number。

The pitch number includes a zero because。What would a0 be。Do with？

So things have some be able to put in like a zero。And then continue to override。

There's the additional benefit here， but it puts it at the least buy。So it actually just makes。

Off by one error completely deny。If I overlook this with a zero， I nothing happens because it's fine。

Or to have， instead of having a fixed number hit you can just have a random number then two the zero。

So how many， if it's supposed to be restrict that it ends for the zero。

 how many tries would it have to do to be able to successfully yes？canary if I had some ways of。全ぜてす。

16 to the6。Try2tu or something。2 time。Okay， and what's the different part？嗯。Yeah， good okay。

 the 20 is there4 million。So it's 60 million exactly right。

 then that's exactly the process that you can look at， so to the10 is million。1524 is that for 15。

Yeah 60 million so細 not that high。If you had， I mean。

 you can just run this and look if you have access to the machine， if youre do it remotely。

 it might be pick a out。I remember some expertss from the day where we were like， well。

 this is going to take a few hours waiting for。The machine had permission to have the compromise。诶。

Something else。So that's a little bit about protections。

And today we're going to talk about some of the mysterious elements brought up last time。不需要。なしと時。

For math question like， hey， how do you write a cell code。

 how do you view all these restrictions that they might have， helping me overcome them。

 and then how do you inject it into their program？So let's go through his so Shacut is really rich in it was just a piece of code。

I used to。Open up a shell on the target mission but it's going to be evolved though being whatever like She code today can actually be like a fullfl program that does a variety of things like sets up base on the computer。

 install all heights itself as a process like you're put anything you want to set a shell it's not just the shell。

 but it's really just the technique of being able to take machine code and in a position independent way。

 put it into the memory of the target。So what are we going to do。

 what we trying to gain control of the other processes？

So we can do Jeff the see the arm or one a local shell can want a remote shop。

 this is an NSA favorite， can add a roadgue user to， what is this way called Co？

As access demo always wouldn backward。Or you can add yourself or。Just in B whatever you can think of。

 but these are kind of the most common shelterfish of the。So that's right one。

 here I'm going to give you some basics here and slides and I'm just going to make to stuff。

Suppose you just want to have a shell code here that's incredibly benign right you're like。

 you on I'm finding by all this path restraints in this course。

 I just want to have a world to that point。Suppose this is your one thing。根据。嗯。

So should not print something up。Now let's see some of the struggles that we will have to overcome to make this happen right if I have my。

Foldder here， I'm going to write up something called this pin that。This gonna to be。

A little see program all it does is let just print stuff up。Now， look at how。Hello。

 we're going to go for a hell planet， it's going to be different from all the other hellloettes。

 right？😊，It's amazing。Originally。So we're going to call GCC。

 and we're going to use TL to do 32 bit code because obviously it does。

L the 64 but default print and print sea oh it compiled， it's amazing Prince Prince hell Planet。

 so let's see how it did it。So I'm going to G to， and I'm going to disassemble its main。

And were like，Call post。What's that。That's not what I put in there。Well。

 in terms of that it's been kind of masqueded or alias by the compiler。

 it's like literally just printing on a string you don't need anything fancy。

 so I'm going to use the bootsots library you're like， oh cool， okay let me just disassemble that。

 it's probably just going to call the kernelel。呃，我。你果现在 like啊这 junk。We go around at。Here they go。

 well， okay， let's see whichs a pointer stored somewhere。

 so let's look at like what is that pointer or x04-9638。Oh， okay， so it's that address。

 so I'm going to third the sample that address，8 to F6。啊，喂，喂喂。Then you start crying。感係さ。

What's happening is that when we made our program。We're using a book in library and remember how we have a linker。

Well there's actually this dynamic link， dynamically there's like， when you start the program' like。

 oh yeah， you got pieces these routines over here， let me fill in this kind of like offset tables what the global offset table got so that you can actually find these methods every time we load so for instance somebody upgraded the libraries。

Like the your geneticacy or something， then everything might be in different locations。

 but you still want to be able to run all your programs。

So that's why we make it dynamic every time we look it。

 you have kind of an insight into like where everything is。So any fact。

 what we're going to have to do， we're going to just。

I have a breakpoint here and run that now at this point here， before we start Ma。

 the dynamic link has actually completed all these findings alpha type disem。Ps。

 I'm going to end up in。It'Part of our library here。And you're like， how do。What is happening here？

You can see some hints you you see the extreme length going on there。

 and then of course there's our front here I 686 kept pieces of thumb。what's a fight。

And some other stuff here and like just keeps going and going and you're like well。

 how is this happening and there's an overflow where is that an overflow unwind resume absolutely audio？

And the baby。This is like a rabbit hole that's really deep。

So if you start to look at your libraries and how they're implemented， it's a readinging into them。

 you'll be like， oh yeah yeah， let's try to find like let's start to friend right here。

 okay this is Liy here， this is a source code， we're fortunately we have all the source code。嗯。

And so okay， here's right， oh， it depends on a lot of stuff， and here' here's the implementation。

And you can go， okay， implementation， what does it do or it has a knle call to backle it of the dog I you're like I don't know how to access that I okay could try to like go here。

This will very， very quickly create massive pressure。

So I'm going to cut a few these layers away and just going try to see that。

 how do we talk to the kernel？喂。So。One other way I could have written the same access program。

 which is maybe a little bit less intuitive is to say， hey， I want to have a system call。

 I want to just talk to the colon police。And I want to tell it to write something。

 so that's the system up right until little bit， and I want to do it to standard output。

And I want it to be the string helllip planet it。And I wanted to be however fine。Okay。

 I just wanted to be the string length though。Hello， President it can come。Ofm teaching。Okay。

 so now I'm going to do the same Gcc in magic here。Oh no， okay。

 now I'm going to need some more headers。Infcls this。Okay， it gets really fun here at okay。

 some qua but stuff and。Cs call and I need my I I was it the union standard and bloody bloody。

 but I'm sure I guess I' really entertained by now， string length this is string。

 let's see this one here。😔，a string。Of course， this is why we have。嗯。

We have this nice environment that we put and so forth like I'm going to just add the do it anyway right so here you don't have any such support them afraid here we have print up and look。

In some other mysterious way， it was able to print things up。Now， could you thought this up？Yes。

 you doing it right， if you doing reports。哪一个。Before you。のり啊。

What's happening here is that we're using the standard interface for。The colonel。

 so now we're really happy， we're like， cool okay， so we're talking to the colonel， man oh。Pa system。

But but， but。But I'm talking to the colon so you disassemble it its break mainine run this cis call and it's like okay there's another thank okay what's this okay so I'm just going to break here in cis call I'm just going to run okay I'm here in Maine I'm here in Cis call I'm going to disassemble I'm just really ticked off right now。

 I'm going to display the next instruction that's running here I'm going to step to him。

 I'm going to see this thing print and oh somehow mysteriously。

 I ended up in Col recesis call with200。What cause reason。This ask and I'm here， oh。

 I'm getting closer to something， okay I'm pushing some stuff to the stack。

 this is always a good sign， push push， push push， push， push。結給しいない。中华员。How about。

Except we have no idea what picked。こてく。So we're going to bypass this whole layer again in fact。

 we're not even going to use this thing called Csent because that's a 64 bit instruction。

 we're going to use the standard old 32 bit integrate。So allow me to introduce。

Assembly we're going to write an assembly we're going to talk to the kernel the way we're going to do it is that we're going to follow standard conventions here。

The conventions are the following。If I want to write。

Then I have a system call and I can look up in this list here in the file user a menustander I can see here。

 I want to write something have to。いうス？This means that there is some function in the luish kernel。

 it's called right， and it's supposed to right stuff like a buffer it's supposed to put it up right。

And if I went to college。I can use this。of I can say set up all the different this set up all the different parameters。

거咧。我只就话讲。そやったのフィリピえない。Sa the first argument will rise up in DBX， second and ECX control court。

And then call Inter OSD。So with some legal faith。I will assure you that this is the standard way of quality。

Con that's in the。Now， there's another method I could have used here。

 which actually would have been a little bit more transparent if I call here my printta or actually I just。

Do an S traits， which is following the ssic across at the right， you'll actually see that in the end。

 what got done here was a system called。Okay right。The problemscript number one， it。但是。Zerth and。に。

With a string and this number， so the name of the command didn't bother company。滚。

So we can do the same thing here， so let's just open up a little assembly shell here and let's just say that this is called the rights do S。

他是的是这个。Yeah， it's to a shelf thing here。 So I'm going to show you something this print the thing that I looked with here。

 instead of compiling it all way to a binary， I'm going to look at the。

Lets see minus its S minus it's all print S print the。

 I'm sure you the assembly code that is behind it。We're going to try to write something like this。

優先が来調整す。Where。We're trying to part of the criminal。Without having to call a library。

Because if we try to call a library， we have to know where the library is。

So you know what things it support and we to set everything up。

 we just smash the buffers on the stack， everything is kind of in flames。We're not going to be like。

 can you go ahead and call the library for us？It's like it's fine keep doing we're going to just directly talk to the colonel because we're in kind of a little bit of a state of emergency right here。

 so let's write out a little file here called write that S。What we're going to have here。

Mth called main and it's a five main is a function and we're going to just going to start writing assembly simply code our goal is。

To put into E AX。Unders， underscore， right， which was what number do you remember？4。

 how did I find that out？Yeah， so I looked at the number right in user include as uni standard。

Good age。And yeah， and that obviously didn't fail， so it's un standard， I guess 32 that H then。

So here number right is four。 good。 Okay so I have that。 and I want in my E BX to be。

Well let's look at what's right except once the file descriptor。

Followed by the buffer and the count followed the scriptor。About thescriptor。And I want my。

This is just a pointer to my buffer。buffer and then I just want my account here。

This is what I'm going to do and then I want to follow this up with Os80 just we want to see what happens so help me out here。

I want to write an assembly with you。我都喂。I am a human typist。Not a very good one apparently。

 but I'll do my best。好。No。And get value for。For so immediate value is the dollar here and to EAX。

 this sounds very， very promising here Okay I did an L implicitly here mobile for EX good。

 what's next？What was the file de we wanted？Went the rug tube。Standard output。Which is one right？

Okay， so all right。对个只啊我。あ哦。Well， let me just add a string here， so string。Let me give you the label。

 I'm going to call it my。SDR。And it's a string that says， hello， just hello fine。We worried to help。

 I。好。So I can now move our。SCR。So I got to do this。To。And now I also need to。Anybody chair to count？

6ix is a good number。6ix to EDX。Lets is see what happens。Okay。Very little。'm right。

 very small little program here oh it compiled。But reasonable design。Ro to这个。嗯。What happened？

And then totally back。Com suicide， why。这关。Yeah， theres but after exs Hallo。What does it do。

 it tries to execute this stream， it's like， oh， here are the instructions for me。

 no it has no smarts。It's notmato of smart。We could do an exit thing here。

 which is just saying Mo1 to EI action and just into080。

 this is called exit so if I go here and I grab out。呃。Number exit exit。It's number one。嗯。

So here I could just do like this is just calling in effectively exit。

So let's start again see if we crash again。Oh， what's better。N I do an asterisktray on this。

It shows me that also。Craft having set up all those memories done。

 and then there's a right and that makes it。Go on。So we talked to the colonel guys directly。

 we like hey colon all buddies？So obviously。More nefarious people might to do another thing。

What would be the thing I we want to do with that？Shell。you think， let's start a show。

 How do you to shell。六三发。Oderman Or start a show， I don't know if this is something to do every day。

Normally， I guess it just typed like bass and think of show sts。But。

There are standard rates and if you look at the oh do system and then you look at system it's like。

 oh execute a shell command and you start to see that actually all it does is that it calls something called exitI。

And exit all the variants of exit。嗯。What we would do is to look at these arguments here。

 so it's a file name and there's some argument array and some environmental array and you're like。

 whoa， what's that？Maybe there's an example here。Yeah， here's an example。嗯。Here's an example。

What's going on here？It's home calling the program Hello。

With the first argument world Paul might know。😔，Say the program name has no。

So it's the first thing I would be zero there with an environment table is empty0。就 no。

You saw the environment table before right so we've seen if I do an X tour Americaica。

 I'll see there are all these things set， I have language equals to something。

 I have terminal equals to X， my user demer。Every time I open up a new program。

 this whole thing gets copied the base of the staff with a new program。

So last time when I fit like She code， you remember SCE close to She code。

 that actually was already in the program and I could have easily just jumped to that address as well effectively two copies。

Just go。Painted。Okay anyway。In this case here， in this example here for X ofPE， we're saying， oh。

 there's no environmental， I' just going to clear it up。then we call exitVE。

 we say the name of the program， so this is the name， it's called hellello。

 this is the arguments that the program is going to see， and this is the environment。

So let's kind of replicate this in our own little world here。Okay， I'm going to call it x do C。

 it's going to be go wow。That was fast， guys。SoOkay， so okay， so this is how we do it。我늘就ごせ。

We're going to open up feedback batch。我等会儿。No environment。てしやって。So if I compile this。

I say this is through the accept baby。🎼Exactly， that's same。Oh yeah。It's a reasonable idea。行。昨。

So if I run this， what do you expect to happen？A around this。

I tell video works now we want to somehow take this lucky strike of our。

Here we can go nice here for fun。And we can。Oh where already already execute the shell。Allright。うん。😊。

嗯。And we want to do the same thing， though in。Sly。So， welcome Berlin。当是。And iss here and yeah。

 help me out here。Remember that we want EIX to be one。嗯。Right。

 we're not writing anything anymore now we try to actually get a shell。

 so we're going to need to figure out how we do that， so I'm going to look at my old graph here。

 we're going to try to find if there's a system here for execute。h 11。

So we're going to need this to be exit， which is 11。And the next argument was。

What program we want to write？嗯。Okay哼。And then the next one here。嗯最。It's the argument table。

 so it's a set of pointers that say like， hey， your first argument was that your second argument was that of course it's like point after point after point of fall by null。

So is going to be an RV array。And then ETX， this is our environment table。

 what are you going to forget about that because you don't need it？出后面啊。Anyone wants to help us help？

helello。Good， okay。马外你好。So we're going to meet the following name。

 so that's going be I'm just going to have string here at the SDR， so it's string thin bash。顶。嗯。走开。

Okay， and then。O， I'm going to to set up some pointers， right， I need to know where things are。

 how do I do that？嗯。GB。自经。Well， I'm writing it in something and I should be able to set things up so that I know where my printers are。

 using the commands。Let没 do that。对啊。We know where we have a thing called STR。

 and we know that it's pointed to the。The bin ba string。I we want that pointer to be somehow。Stors。

In some locations so that we can point to that so we have a point of the pointer。

Pointish all the way down。嗯。对嘅。So are you going to set up the stack， okay？诶后位。Okay。

 so four would be one word。We probably need two words。Anyone have it from？ForStlinner。Okay。

 so we've set up now eight bytes worth that。What do you want to put there。

What we're trying to set up just to kind of illustrate it is that we want to have。

We have at some location in memory， this is called it。there's this string binbash。

 it's like literally like the character with binbash right。

 and we went to have some other location in memory but B。It's supposed to contain。Seven8 O。56。

34 it's a pointer to the string followed by the pointer。Well， this is what we want。は。

Because if I now specify the address， Ox for EPs。Then Mc currentron is going to go like， oh yeah。

 first argument， it's going to be the string that's located in ax1 to3 from567 and8。

 which is green Spanish and next one is oh no， so'm。都。喂。So how do I make this happen in？

My assembly will here。So add something back here。诶。I could。

 the only caveat that said things that I've put here are kind of in a read only section。嗯。

Proud with it too much。就 up。Problem。So what's happening here？Well。

 we could do- so I like the idea of setting for snacking in fact。

I can just provide ESP as an argument。For EPX right， that's my stack。

 so I always look on my stack to have all the stuff you need。

 the Colel Bill notes thing looks that it。好是事实。So if I used to stack。What do I need to put on it？ぱい。

Yeah。So how do that。How do we put something on the staff？😔，Oh， I heard the word push。好し。

我说我都不用 my style。Good EVX would be the address to my。Been bastaring， right？But somebody said， no。

 do want all here。喂好喂。The the way wrong， Why is it the other way around？Yes。

 we put in the reverse order， right？Because this is the lower address over here。

 So that's the first argument。 and then follow up the second one。 So now what I want to do。

 I want to。I still haven't set up EX or EDX， I know I'm going to end with an int or X80。Hel me PCX。

What couldn we。Addres。No accurate。What is address。Well， from me。

Where's the stuff I need so I need my remember my this note over here。

 I need this does be a thing here， which is supposed to contain these types of bites which are now located。

On the stack until I to access with them。Native four of。b b t。Sadly。

 EVP probably at the time in this program is going to be completely toast。Number。

That's one of the things that we annihilated that' collateral damage， let me get our couple。

But we have another thing that's pointing at exactly where we are in the stock。It's called the。I方。

得拜喂。That's where we are， okay， so we have ECX set up and how do we set up EX？ButWhat Vivi。

I think we just put zero， it's just a null， right， to EVX， then we're done。嗯。王王晓兵。嗯。Okay。

So let's see this。It works。 That would be awesome。Actually we the。Yes actually it worked。

 Good job guys， you rid a Shecut。Okay， so when we're like， wow。

 that's so cool and I'm going to just like going to G to be it and I'm going I showed you all my friends。

And justassesampble it and。What do you notice。关你退小音。

One of the objectives that we had when we creating the ch was that would be something that we can pass in a buffer。

So position independent， doesn't depend on where your life versus located or where anything is located。

But this name。Now you look at this。And you drop their bullets here as you see。嗯用。么。すごです。

Some sort of thing just from this program， right？Oh no， why is it there？

If I look at just the 24 22 hex characters that make of Ma， I'll even see that it's right here。

 it's like aisle 080483A， it's like hard coated into there， it's like a splinter in the eyes。

What do we do about it？Why is it there？不是上会。Whos responsible。It's our string， right。

 because it didn't know that the string was just immediately that it followed。呃。Main， right。

 so we have our main thing here and then immediately after this our string。

 and here are beautiful hexodadecimal characters， right？

The program was unaware unaware of that it just like put in the heart address of it。

How can we make this better？こだい。Oh yeah， there are two avenues we've can do here。

 that's not a really nice one。So tell me how to proceed， I'm here in XecV。A little bit broken ex。

 We we're kind of get rid of the string business over here。 do we What do we do。Yeah。

 but that's not a very stifling thing given that it's on my screen right now。Okay， so I have the。

I will paste it into a comment here， just going to help you guys along。Look。

 it's types characters for codes。Now， if you， if you would need this。You can always kind of like。APD。

 and you can do do other Xdom， or you can do XXD。I'm not binary。我。か。I want how many octads。G1。是不这样。

41， 42， 43， 44 new life。嗯。FX。Anyway， so I have it right here in front of you so what do you want to do？

You said you want to get those， you just want to get those he decimal bites into。

Some place on your own。喂。You have your own special mission。Any takeers？How do we get stuff places？

In the社。Move， it's good， yeah， little variant of move。But what are we moving where， right？

We're trying to get these。E bys here， I guess。In this case there wass nine bys uningly。意ビ。Youも。

do where。So let's see。 we could move。What this happen here。

The beautiful connection has been fluted by someone。To begin。你。😀。嗯。Did restart。嗯，就对据上。嘿。

And it sense of beautiful sound too。I got that now。Okay， and put I just decided to。Com to cornerner。

 okay， we were on trion。Caration， okay， here we go。Somebody doing some wireless attacks？

Here's a cool thing you can do， screen。If I'm here and I can detched from my screen and I can do other things or I can go into the own terminal and then even when I disconnect I come back and to resumeoo screen and I'm back into Wi。

 very convenient。All right， so I didn't set up a screen because hiset's 2020。She code。

And what we we were doing， what we were doing Ex E I can see here and now Vi is going to be like。

 hey， you're still like doing stuff and I'm like thank you。

 so I'm going to tell it recover what I was doing and it's going to go right here。

And now I can delete the recovery file and we're good to go。 Great。 Okay， we're moving stuff。

 So we're going to try to do something like。I heard EBX and I heard text characters。

 what are we typing， helping type？げんの？Yeah。Iは。Something like this。6D那个。Don want this， sir。啊，你跟毛不认为。

The0 x。No， but defaulter thinks it's a decimal number， like the 11 up there isimal。Well。

 this would probably work because it moves the four byyon。We would have a very long。

 terribly unexciting cell time， but this should work， so we're moving this to where。

EPs but EX now EBX is going to be interpreter as an address。

 we're going to go to that location and find stuff out。

 so we're going to need to stash these characters somewhere in my way， right？

What's a good way of stashing something in memory？OhSo good。Psure， right？Because why that？Right。

 so what do I push now again？look at this and I have more stuff here it' OX。2 f6，1，6，1，7。

3 Oh have to do， I don't know one， or x68。But hold on a second， how many is odd here。

This is what's going to happen？Yeah， it's going to be in the other direction somehow。

 So someone would like to do this like。あなた分。嗯。Yeah， will this work？Yeah， they're going to be zero。

 that's going to be a problem， but there's also another problem here yeah ahead。O。Oh， yeah。

 the Indianianness somehow Oh yeah， it's going to push it in the opposite order so we're going to try and read it。

 So what do we need to do。S，3， six，1， six to2 f， right？let's reverse this one as well， so that's6。

 E6，96 to2 f， right？Okay， we're getting any closure now。

Tell you why we're going to push this and I'm just going to。Jesus he doesn to see what happens。就实性。

But everything's wrong。We're still moving， Yeah， but。We'll just have a break point。

 I'm just going to see what happens after these instructions here。So break this location over here。

Okay around， let's to see what's on our stack。USB。Oh， let's just look at a string at EB。

 Oh that's so beautiful guys。 Well done。 for。 Okay， so we were successful。

 We managed to shove a string onto the stack。Okay， so we don't need this anymore。

 What do we need to put into E， B X， or how do we do it。

Pop would just get the last supervisor put on。How do we get。Appointed to this string that we created。

Yeah， it's the current stock plan， right？To。Oh it's looking good， looking good， okay。

And now let's try this and let's just try running in still works。

 that's amazing and let's look at what it looks like in business center here。Wow， there' no。

 this is our stuff， there's no weird answers。😮，扣。So we be like have a and everything's grid。

 I'm going to sell it and whatever it is I want going to do 31 bytes here。

 so let's look at the 31 bytes and what's the first thing that we？

This is going to be a wild believe and successful shelter。It's not just one zero5， it's not just two。

There's a smallness border plus zeromic， right？Like everything has Earths， oh no。

 so why are the zeros in here？Where do they come from， what do they want？Moving longs。 Yes。

 that's right。 Part of it is moving lungs and not having full long to back it up。

 So you can see here for instance it like。This instruction over here actually。6 be。嗯。现在。ok。

So here we have some no bites。Oh yeah， of course yeah， this thing here。

 the first one here we're moving OxB， which is 11 to EAX and this is the insertion the insertion is move to AAX which is the E8 and then there's a four by the ball。

喂。我么评论。Right。How do we do that better？We have lots of nulletss over here。 This is full nullets。

 How do we make this better。These white space。But hold on second。

 the problem is in this instruction or here we have。

The number 11 as a4 byte number has lots of zeros， and we want to get rid of that first and foremost。

埋佢。Oh， move by， okay。Okay， so we're going to move that to E， what are we moving to？诶。H right。Oh。

 but hold on a second， what about the other three pipes and the act？

They could be whatever from before。嗯。还有个就是三先条某日母。嗯。And then I guess。屌啊。Oh， we can just figure it out。

 I think it's oh no。我 see。Yeah， oh is it like this， Yeah， exactly。So。对。呃。

This have hand ball and this's just name， and let's just look at what happens here。

I'm going to break here break at this location run and then。Infrared。

We did it and let's look at our outcoach over here it's looking great。

This thing here is this move and then we moved。Yeah， this one here just moved。This insertion。

 hu okay。And then we followed up with a move ZPL and now we're into kind of the domain of our push stuff so far there no nupeds。

 what where's the next nu here？哦， no。哦哦。Why is there a no bed right there？Let's disassemble me。

 where is this notebook coming from？ThePush。Yeah。But super as before by to here。

Why is there a mobile？It seems that the nu but let's disassemble each instruction here at a1。

 so let's disassemble the instruction that's at。呃 main。4，8，3，8，4。Five， so let's move Evx。好。

How far are we here。嗯。So disassembble this again。So we have some all but still left over here in Maine。

And the first one that I find in here is at this location over here in the 16， 17， 18，19。

 it's about 20 okay， that was the instruction。Push not but， which would make sense。

So we're going to get rid of that somehow。How루啊，就这个。

And the same thing will happen down here where we're like putting null into EDS。

 it's going to have four zeros。What's another way of clearing a register？Oh Ior with itself。

 I like that， so we can type X or L EDX， EDX， right？Okay， and we can do that whenever。

 so what if I do it up here。And now I'm worrying about this push of zeros。

 if I could only find four zeros to push up this guy， get this easy D X。 Very good。

This is looking a lot better， isnt then let's have a look at our shellcut now。

 does it still work first of all， it still work okay， G to be main。This as main theres no main file。

 What am we doing exit B this is em main。Okay， let's look at what we've got here， 27 bytes。

 which even shorter up main。Do you see any zeros？I don't。Wow。

 that's so cool guys you've written a really short chill code。

 so now I'll could painstakingly type this up into C or I can use my trademarked dump shell code thing for xxV。

S。And it's like， oh， cool。😊，Just made a seat program out of it。So what's going to happen here？

Let's see if I can just run the shell。 I'm going to dump this into past that scene。

 I'm just going to。Run test tea。 I'm gonna。Call exit。I'm not going to output put it into test2。

 Test and as's test C。And passed on and it round。That's ridiculous。How cool is that？

So now we have a little showcut。Congratulations。There's an alternate way of running a shellcut。

 which is instead of pushing stuff on that you need。

 you can try to discover where you are and then just have the string be at the very end of your cellcut。

How would you discover where you are？不要请求你。What register would have information about where you're executing？

Oh yes， so we could just do Mo out E pizza somewhere' like， oh wait。Can't to move out ERP anything。

EFP is un registered English。jo。But how can we discover what the other people think？我个真。

Well if could return up it， that's a very frantic way of figuring out where it goes and it comes。

Just show you go。I hope we discover its value if so we can manipulate。One，Ex。But then by exoring it。

 you're already retrieving it some right and none of the instructions that deal with exorating EFPs or。

 none of them are implemented on the CPUO， they don't work like that， EFP is only indirect with my。

Through。もうこ使あい金な。嗯。Push it， but then there are also factors。But one would push it。call with Bush it。

 wouldn't it， so if you call call and they just don't call anyone you care about it right because call like two inserters ahead or something。

 then it would be pushed onto the stack， right？不。And then we can just。啲 time。It's good。

Let's try that in the like remaining one minute that we have here。

 I'm going write a different chapter over here。 This is right Xec2。

 This is going to be really frantic here， global main type main function main and we're going to try to do an int or it 80 and we're going have a string here called STR and it's just a string it contains spin let's say bash and we want to discover where we are。

 So we wanted to do a call but callware。Let's going call a head and here's a head。

 and we're going to pop out。Into a register， let's say E B X。

 And we're going do the same trick as before or1 to。Yeah I axe here and moves visible the。To A EIX。

 okay， and then what we need ECX we still need three。So。Now， we're going to。

Just do the same magic there， I guess， just push out EvX。Okay。Xl L EDX， so we can clear that out。

 we can push L EDX， which is known。And then we push all here， and this is the binbaing。

 and then we can call。In Da， right？Am I done？Okay， so I called ahead。This， I think， might work。

Let's see PC output Xec 2。Ex 2 to S and third architecture， Ex 2。First did。嗯。

I'm going to see what it try to do。哦。我都想。阵对对。It's because。What I pushed。Was。

The address of this instruction， right？I didn't push the address up this string。

So you need to add or do some magic then that's really boring to do it and compound you that。

So maybe what would be nicer would be to have like， oh， I wanted to like call。

I want to do it here so I can just get the address and then you're like， well。How do I。你。

Does this work， right， I'm using it before I'm it。So I need some other magic here。

 so I need to somehow get to this call ahead thing here。And then when I'm here。

 I want to do some stuff。So I guess jump back， I could do， and then here's like a back thing here。

 but before everything I can like jump into a head。This looks very weird， right？

But it doesn't even work because the call ahead here now has the insertion of jump back， right？

Any ideas how to make this。There's yet another problem with it。

 which is that if I look at the instructions that we put together here。Sorry。

 I'm keeping it a little bit too much， to just look at disasse sample main and putasse sample ahead。

 disasse sample back。This call instruction over here。呃拜。Lole。Is relative， so at A2 here。

 we're going to look at the bonds of nullbits， right？Because we're relative to our funding。

So before the exit。What could I do if one take？Discovering where I'm located。

 which is often very useful because things can be very random。What I want to do， what is that point。

How can I。Get rid of notebooks in my college。It's relative。So。How about it just。How吧。

Now I'm going backwards， which means that it has to have it's full of tos at FFFF， right。

 because I'm point in the negative direction。And the push out the fact， address of the extreme。Right。

This is actually the childhood that you'll see in the things that you'll read on the internet， right？

So what happens ahead？jump ahead ahead took the hat off。Just like French Revolution。哦哦，O。

Let's say that word。Pop okay， yeah， so I'll show you what happens here Ex two。



![](img/92708093320bc1e99a3212fb48ae1e10_2.png)

有。Yeah。Anyway， that's enough for today， thanks so much and Buff let was due on Friday you know。

So I have officers now one if anybody has questions and Piza is up and running and Aaron has office office on Friday。

 so。对。