# 【全集】埃默里大学-黑客课程-计算机安全与漏洞利用-中英字幕-p02-Lecture-2---x86-汇编-part1--BV17YQmBoEG9_p2-

Okay， so I'm just going to start this straight up with some fear mongering， what he you saying？



![](img/73a9759b80afefaf8759f3be423ce936_1.png)

吧。My name is Eil Richardson， I'm an assistant professor of computer science at Redan University in Nland I just want to preface。

These reporters came Im going go through。Have a discussion about like how do you teach security and all like stuff we had like a whole day of in with various students and so forth。

And then they came back with this。 and this was a new story。 I'm just preparing an email。

 something that looks deliverable， but it still something that。えそ。

people would find fascinatingating it clickThe email I received seemed innocent enough it was friendly and addressed me personally click the link。

Opens up a page that is his personal website。And there's a PDF link at the bottom。But actually。

 when you open it， it does more than just open up， it's actually going to run a program on the computer that the user doesn't know it。

It looks like this is his resume here。You know it's no're in here。Excellent。

 we've got a connection here from this person's computer Elizabeth it' not much on。

 but what I have here is actual remote access to her computer so I can conceal all her files。

 I can do a bunch of stuff's。

![](img/73a9759b80afefaf8759f3be423ce936_3.png)

I little mean and scare a little bit let's try this。社いと。我使。Let's take a picture of her。Just a snap。

 a little thought you usually don't notice this when it's just one of the things are being taken by your webcam。

So。It's scary because it feels like someone's looking at my screen， somewhere else or looking at me。

 which is probably the scariest part， they know what I'm doing。Actually。

 I looking'm going to get a copy of it here so it's see it so tub。嗯。It the target。

That' older for now。他这その呃。交吗。I know just keep browing throughThat's my boyfriend。

New Year's so this is getting really creepy these are like personal photos Yeah I'm not too happy with this In turns that the weakest link is always the human and so we're kind of shooting fish and a barrel doesn't mean that it necessarily works but this is how how large organizations actually go about attacking random people。

ThereBut I definitely don't have a my。🎼A show me的。It's literally good sign thing。ど入いて。🎼。Yeah。

 that was stealing underneath from that interview。Anyway， so any questions about this。

 this is an example of spearfish。We started talking this little when I think a particular。

or maybe a group of people at Ar State College， great stories from。



![](img/73a9759b80afefaf8759f3be423ce936_5.png)

主啊。Stop I don't even know what that is Adam State College， nothing thankss。Great。

Were so I showed you this picture of like how you hack especially with onil。



![](img/73a9759b80afefaf8759f3be423ce936_7.png)

goHere's an actual attack that we did against the company at my company。

 this is S this so we took some target here and we reacheded a work heres this outer perimeter of a network is usually an easy thing to preach so if you are in an organization and you're wondering if people can get through that external fire and the computer。

 the yes。And you should always assume that somebody can do it。 This is the easiest thing to benefit。

 you send first is do the fear fishing stuff where you send something to a people to a person who was running like an Apple computer or something and something and exploit。

Acroba or one of their things。But now you have access to some external workstation。

 another key is to try to do what we call lateral movement to get to whatever of your data。

So you breach these various services of GRI， example。Look up an internal management service。

 there's wki over here， you could go in here you can get some information about the authentication monitor and so forth and you like effectively you're going here and just kind of like。

And to trade， various parts of the system， you're not inside the organization。

 usually nobody's monitoring anything。And it just。Pcy。And this is。Really a sad state of affairs。

 and then a little bit about what's happening to be with they said people invest so much money in their outer peri。

And then there's some and they're like， you know what我查。We don't know they're still there。

 can you guys help us？So the mantra of the day here。

The micro today is really that you need to make sure that。You have。

Los of whole internal things that are happening all events that happen with different systems。

 that you're able to somehow reconstruct and attack when it has happened and be able to know where you go。

But， so this is that and so here's just like a demographic of what's happening in terms of what people buy if you at。

The amount of money spent on， say antivirus and things like that。97 in and money spent。

 the audit for。Ambulators or fire wasnt。And that's the easiest thing to overcome it takes about half an hour to overcome any type of intrusion detection。

 software intrusion prevention， it's really just like oh， they're running on NP okay。

 have to modify my traffic like this， usually it's not even triggered。喂。We have。

We developed like this remote access Trojan which you put on somebody's computer so that you penetrated and so forth and we sent to virus total to to see if any of the antivirus process find。

 we didn't know that virus total actually in contrast with the land companies to be like， oh。

 here's new mall order so there's like a patch sent out against our remote accessory。

So what do we do？recompound it and it was no longer detected by any antibiotic。

That's how bad antibiotic really is。The activevirus。It actually is facing an impossible challenge。

 which is to identify whether or not something is large。You can't actually do that。

Compet you'd be solving the halting problem if you could do that。

So among the things it needs to do is take something that you're working on some file that opens up and be。

 hey， is this a arsenal， oh， it's in a zipI file？Okay。

 I'm going to decompress the National limited time to do all this things and it's like， oh。

 there's another zip file and sent the zip file， oh no and then just un and I said， oh。

'm out of time， let's be good。So you can imagine how people overcome antibiotic most of that。

 right that right？诶。And the same thing here is about being able to do any type of attribution and what happened。

ButThey are small but really emerging markets right now。

And this is the right time to enter the stage。Because we have what $6 million will bring up in the next three years。

Comp it's insane。On the roll so we didn't get to this last time but I want to give you a little bit of a tentative schedule of what we're going to be covering in this course right so we're going to be diving into binary exploit we're going to do a lot of cancel labs。

 including we're going to have actually something that opens up today which is fo lab。

 I'm going to be give you an actual binary bomb。It's a binary， you don't get the source code。

And if you run it， it blows up and lets me know。い不是こ。sorry。So what are you going to need to do。

 well you going to to reverse it it， crack it to whatever you want to call it and change it on the computer out the magic gracious that need to be after so that you can。

Overcome the。So that's the first brought that%。Then we'll start with buffer overflows we'll do some shelters some more interesting sack overflows。

 we'll talk about some of the defenses that have been mounted against minor exploitation。

 which include nonutable stack， talk about address space randomization。

 we'll talk about the elaborate things like keyboard so forth。

 we'll do a really fun lab here called Comp is is a series of kind of modern looking programs that you can。

RightEx again。We'll talk about how everything's very so we have a lab about web security and hope of little stuff here in talk about some ethical of LMSMS。

Good period by the power that is happening。 We'll talk about how you can exploit。

Rundomness or actually the limits of aroundness， so actually I'll give you a black deck over and your goal is to make $10 million。

With a little bit of encryption， a little bit of social engineering。

 hopefully we we'll get to at least conclude lecture approach acurity or chromrome sound or something。

We'll have a whole lecture about network screeninging， so sniffing and smoothing and all that stuff。

 we'll have one lecture about wireless screen， looking can hack into those excess points。

Actually how happens to the entire organization by st their access point。

And we may have an optional lack hotel Sand B。Okay。

Something that will do it during this course is that you guys are going to be preparing a YouTube video for the world about some topics that you're becoming an expert in this is your recorded student presentation worth picking。

And I may be pairing guys up still think about that a little bit。There's a midterm and final。

 and they account for 15% to 25% of your parents。And I've updated the Google spreadsheets for。

Thanksates， I think not even。Told you about this， had I but。So， we have more announcement here。

 so we have this T over here， this is Tia it's very well known he's been in films like Krowfall。Oh。

 that's me。 take it。I Googled you， and this is all I came up was that you were an extra in a film。

Yeah， I found you an IMDP for all I do find an Emory。Okay， this is our treatment。

So he took this speaking role。He took this course last fall and then he wants to take again I know that has a different name。

 but instead I'm making him the TA， so he'll be helping out with that very here， he's tining。

 he'll be ta until the end of the slide。嗯。We're kind of thinking that you will either have some sort of office hours or maybe even be in the lab one day a week or something like that's so people can come with questions about。

 see Linux life， whatever they have。So itll be a resource。We have a website。So In。

com CS4 is the kind of main base for operations。We有第 answer。Which is this thing over here。

 I sent you guys invitations， if you have not received any emails from me yet。

Let me know because you're supposed to have， you may not be signed up with the course properly or something like that。

 I to create access to you to our Python server。We here， and I'll add you to piazza。

 anybody here who's not for enough。But with credentials。こ。And first one we is out the ba b here。

 okay， more powerful animations。And we even have a scoreboard set up and I see that there's some people already tinkering away with their bombs。

 so look at this。Where's my browser room。Boom b score loud， let's see， that's how it's going。

 the bomb b scoreboard。Still waiting， come on。At this what was in home is that there's somebody here who has incurred。

5 three explosion。you're supposed to not have explosion。most supposedly implicit。

 it actually decreases your score and imagine this is real world， right， this is the herd locker。

 right？Yeah。So if it is are exclusive，'s actually， I think a record。So there's a trick。

 there's a way in which you can prevent any explosionulsion to take place if you're just careful with your brake points。

嗯。So how many people have actually used GDP before？2。

We should maybe then talk a little bit about it in any case。

 what we'll be doing today is to start off with some fast paced assembly if you guys are ready for that before that happens questions。



![](img/73a9759b80afefaf8759f3be423ce936_9.png)

![](img/73a9759b80afefaf8759f3be423ce936_10.png)

This is not made by me， because know my students said to incorporate into into the slides， right？

So most of you have taken。55 is it that we talked about assembly？

And what kind of assemblies did you guys learn there？イこールを。Yeah。

We're going to be talking about an actual assembly that makes sense for the world today。ItNext36。

Excent。It should be fundamental and not so different in that the operations that you have are similar。

 but it still kind of。What's actually hurt on your laptop thats in bonus on your watch？今日は。嗯。

So what is assembly really， why we're studying assembly。

 it's really this idea that we can understand what's under the food。第二判据。嗯。It kind be the question。

 why would humans study？So。When I get close to the computer， cu music。Yeah。

 if you want to understand what your computer is doing， right？It well。

There's really one fundamental regional definition。s哭。看我手。How else could you guys think？

To spend hours and hours deeping stuff that makes no sense。

It's actually like probably good reasons our reverse engineer。

 you could actually get a very lucrative takes for your job。

Taking all those viruses that are coming out， reversing them and making pots kind of like what was telling about the virus total。

Where there's a newer it comes out of a new baller and you have to reverse it and figure out what it's doing and figure with it and see how you could create a patch against it。

That's a very goal take job enough to maybe we can do it， great money。No。

Let me show you a little bit of motivation here this kind of ties together some of the reasons for why we're even studying computer science so you guys remember way back in aturing So here is a video。

Won do you think what。Fundamental questions that you may have had。

And what can you get because the during became a？名。🎼こも。🎼这个。그。🎼为什没？So， that's an actual true machine。

 right？🎼So it's a spectacular。Okay， that's fine， okay。So let's see it， this is the tape over here。

 it's not quite infinite。🎼Could be some。We either just speed sad or it's not size before。

If youre think of what the operation said。A touring machine is really doing。

And assemb is not that different， really， it's about reading and writing to memory locations right to writing。

 is that cool？This is really what we get through the dates。Making something like this， right？

People are going to be like， wow， you made it。They are。不对。これあらあるのかな。呵。So good actually。

 well they have computers。They could use this as a kind of a base for them so is actually not different。

When you look at it you're like， well， why am I in this course？

And they look at it a little bit harder you just start to see like， wow。

 maybe how you going to recognize， you see that there's memory there on that？

It's like the left column， we can see you an imp an instruction over here。

And you see that there are only like a handful of these presenting to your local registers。

reallyally what we're working with is kind of like the tuuring machine， it's like we're reading。

 when we're writing memory， we have like a few pockets that effectively our registers that we can do stuff with so we're like add stuff up and put one of our pockets and we run our pocket with faster again it to showho it somewhere into memory and that kind of what we do that's all that incentive really does。

And so because this is extremely tedious to writing。

I just wrote a web term this and I' bring through to me。That' say。

It's easier to write in a slightly higher level language。

 so what we ends up with this is we have codex C， which is effectively like a shell on top of a sampler that makes you s。

And then cities come dangerous so you have another language of transist things to see and so forth them with this hierarchy of higher level language of other kind little far more from this underlying culture。

We're going to shortcut all that stuff， we're going to go straight to the code and then we're going to fill layers on top of it。

So what's happening here， can everybody guess what this？扣咗。佢咧。呵。Very well read。嗯。Yeah。

 you just the symbols are still in there， which is not true for conhen It's a check whats the checksuit well it's kind of making sure that basically deliver a packet over the internet and it could get corrupted by the random things that can happen on the internet the checks I'm going to make。

Make sure that things are kind of had the same integrity guess difficult。So this is a check routine。

 so it's really a loop here technical person memory and adding stuff up and exient and doing stuff and in the end its going to end up with some some over here and EX to return that and procedure。

Anyway， we'll get to that。So， let's。Take a look of view。What did this like to be？先票。Here are CPU。

 which is a very daunting boringing proposition， probably hopefully in all of you will have to be CPUs in the future。

If you're a CPUU， your goal in life is really just going to execute stuff and all you have there is of your program counters telling you where in memory you are currently executing。

It's kind of like where that landda Fer machine is just currently located。That's the program factor。

 also known as EAP or instruction plan。And you have a few pockets， which are your registers。

 you condition goods that we're talk about， and your whole interaction with the world。

 this is your life is part the memory。And some。That's it and Greek memory。

 you can write stuff and remember that everything in the computer， including code and data。

 they're kind of together a number， there's no difference between code and。A movie。

It looked kind of just like a series of fights。It's just that if the program center ever enters as a part of memory。

 it's going to be interpreted as being code。ま没 sense。

That's a crucial observation of what we're going to do with hackers。

 we're going to actually confuse data and code。At some point we're going to be shoving stuff into a program that is supposedly data。

 and we're going to corrupt the program so that it thinks it's code。Yeah， 예， very cool。

So these are the nameses of the program counter， also known as instruction pointer。

And we're going to be doing kind of 32 bit stuff。And someone Amy and Daniel was to perform a bid architecture。

But the chance doesnt really move on。We have a registered file which is all the stuff that user and regularly。

 and we have only a handful of these。And there are quote things like YaE。

And then we have condition codes then really to say recently when you were adding stuff up。

Was it really big， was he zero？That's the kind of level of information have。It pencil states。

 but this tells us something of the last or operation。And in memory。

 we're assuming that it's just this giant， long strand of bias。Could be infinite但 is usually about。

If it 32， you're kind of bond by having four。all your code， all your usage said all your stuff。

And then we also have insideted a stack which we'll talk about。

 which is helping us actually make procedures of COVID。The come to me。

Well normally way we do is let we write a see program unless you're insane。

So you write a see program and it does some stuff， and then your C compellerr takes the program and it's co。

You some。And we could actually get this intermediate code。我 right。We going actually say， hey。

 here's our。Here's our intermediate assembly let's just write on the little code here and just show you this at work here。

 so let me open a putie here and let's just go to。Sure， mainframe。Pack the mainframe range。

Eventually， maybe it's already been hacked。While we wait。

 I will parallellyze this and go to try to haha explain faster。啊。Or not。There we go， okay。The class。

 it's not a Ben hello。Now thiss the least interesting see program that we could think of。

What is the least interesting see program you think of thinking of the same one as me？Hello again。

 Adam。好。Okay， so I'm just going to create an executable from this， right？

How many people are comfortable with Linux or Uni。Okay。Most of you good okay， if you have questions。

E heard is right there。Great， okay， so what I've done is that I've taken this 77 by its C file and I've made a binary and the binary is like 6。

000 insane if I run the binary， it says hello again。Now。

 what I wanted to do is to show you that actually you don't have to get the binary straight we're going to be calling this magic minus S。

Operator and we're going to see what happens intermediate。What's happening。

 we've actually seen the intermediate assembly representation。Of hellello world。

 most of this is this complete bulldos。 Like who cares about see if I start parking。

 I't even know what they're supposed to do。 The most important things here are things like。How put。

Wster says。Pall put Street。So most of the workforce behind what's happening in this program is in our routine goals。

There's Prince Street。So all it's doing right here is saying like， hey。

 I want to take that string over there and I want puts to print it out to exit and I want to exit with return to zero。

 and that's the next instruction what it。So it's beautiful sound here in the background。Okay。

 so that's an example of intermediate versus。Now what happens next is that you create。F object。

The final object is a series or sequence of instructions that going be written。Greatい。

That's actually not the end of the story there。😔，Because。我这。好。好好。Why。

So there's a thing thelinker which is like， oh， you call something like printnte or you called or you called one of these built in library pot。

 well， let me link those things up to the libraries that are moving to。

So that takes the binary object over here creates an executable that knows how to find something like。

And there you go that's how you move from seed program to。好会。

So I'm doing I know this is either painstakingly slow for some of you and all this stuff or really。

 really， really fast for people have done all this stuff， I'm recording all these lectures。

 I will provide all the slides of all those stuff we can think about it。

The exercises that I'm giving you guys will actually。

Prompt a lot of questions that have been coming up in class， you're going to be like， oh， yeah。

 I TP and I see this instruction， what was this instruction get， well。

 let's look at kind of the reference materials going put。

Well we'll we kind of go into this in two or three lessons。

 and then we'll end up in a place where we kind of feel slightly comfortable with what as samplelar and so forth。

 we start to create our own jail closest。Here's an example of a slightlyly trick to your sea burden。

What does he do？Actually going to do。All right。It's the sum routine。

 it takes two things in x and Y and it returns the sum。

Now let's essentially look at what happens here。边个新。So somehow there are six。

Things that it needs to do， but in fact， we only care about a few of them。

We don't really care about this first two push and move operations。

 so we don't care about the latter two， the pop and the rent。

 that's just for setting up a so called stack。Really。

 all that's happening in here is this move operation and this add operation。本け白だ。

This is how we obtain it，' called GCC， we called GCC that we wanted it to be a pretty twoid binary。

 but don not to optimize it too much。I want the assembly first。That's what these flags are going。

So that's how this was retrieveed。No。If we're talking about。

This operation is move L and add L on theception。We're going to need to start to introduce something that's fundamental to us sample。

 which is that it has a few data types。这个。Can't be something like an integer。

The integer could be one bytes from be two by could be four byte， could be eight bytes。And。

Everything pretty much is an in here when you are as far as assemb is concerned。Even memory accuracy。

We're kind of forward by。Now why do fourified adver suffice for others？Very。For today system。

 they don't， they don't。No， they going to limit you whole。Yeah。4 billion4 gigabytes。

The four bytes means that you have 32 bits， which means that you have 4 gigabytes of plate。

 and if the world is 32 bits， that's fine， that's all you need to be able to reference so your addresseses are four bytes in the third2 bit world that we created。

In the 64 mid world， this is what most of your production running right now。There are eights。

's no fundamental difference you what happening since of the eye versus so long。

And we're hoping we don't run out of those just yet， 2 to 60 who fairly big。

Don't quote me on the damn I recorded。No thing that we have at performing point there。

 notice how absent from this list is a notion of a string or an object or anything like。

 I'm couldn't have anything like that in。It'sAll these numbers。All of this understood me or whatever。

So we have one with the， we don't even have as。For structures and classes。

That's just compound it by the way we access the sequence of data。So if you want to have an array。

 you really to allocate a contpiciguous chunk。も客。Now what can you do with this？Data these integers。

 Well you could do something really， really fun like it。How them up for。

Multiply and the way you do that is that you take something from your register and you multiply with another register。

 maybe something from memory。The way it's set up is that you can。Transfer。

Stuff from one of your registers to memory or back forth， or you can do arithmetic on that。

The only thing we had to do in Losb is it came。Transfer control。

This means that if you're a program counselor somewhere and you've been executing for a while。

 you could。Jump to a random of place。Not friend， like a particular other place。

For for instance you've been right into the loop， and I mean you should continue to loop so you go back a few steps and you keep things in your again again。

你 know反。So there's some transfer of control moving that for compound。

This is all you need to implement all modern software。This is what runs in your seat， it's amazing。

 which so powerful as instruction。So， here's。Alaly， even for the gar of the hood。

 representation of the programs should serve。Instead of showing just the assembly representation。

 this is the binary code behind the song。And if you're really， really lonely， you could see like oh。

 the first one， Ox 55 is to push EBP， OX 89 e5 is movie used the EBP。

 and we start to recognize the thing， so I want to see three is return。

There's only a handful of this， this is how the CPU organist is different instructions and you'll see these instructions here on one。

 two or three bytes， and they could be up to that 10 bytes long。This whole thing。

 adding up to number。Because would be 11 bys。The binary ex who worked is what？20 maximize。

I have no idea why there's so explode and whens off， but really。

 you can do a lot of stuff in very few number of devices。超票。So then we have the linker。

 and the linker is responsible for when you're making the program， when you're compiling the program。

Figuring out that like， oh， you're calling this sink mal。You or print。

Or you're in something more high level， I need to know where that is so that I can call it and put in the right spot。

Okay。So let's go back to this example a little and just delve into it。

We're going to be on this kind of assembly express chain today。そう。we're going to add to numbers。

我俾你做지好。We need to get。呃。We need to get the result。And to some places so we can return it from them。

欲しいと。the way that works in assembly is that you move it into register called PAX。

It's just one of the few registers that we have to play with。So this is assembly。

FL As of ETP with EIX。And那在。Really， what's happening over here is that the assemblymb is trying to do the hauling。

 it's starting to say like， hey。I have this in circle the。I have this pointer here for GDP。

Qu everything just a memory address。And I'm going to take whatever is Act EBP。

 but eight bitetes away from it。Or two four by intes away。So I'm going to take that thing over there。

 and I'm going to add it into the edge， no matter what was in the actual before。

 I'm just going to add it。That's all expressed in this compact notationary。So if we bring it thumb。

 it says I。Whatever is eight bytes away from the UDD pointer。To whatever from EX， we store it at EX。

And the apple hair actually implies working long， meaning working 32 pipes。

But they't too bit increments。So if I had substitute an L here with saying B。

 I would have been taking a bitete， one the bites from this me adver A would P。And added it to the。

ごさい。Will kind come time forward the question？They were hear question only in my mind。被上诉。嗯。This。

So it's an binary quote。So like the ad and the push and the pop， all those calls this comes from the。

No， so。This is actually the assembly language itself。

 it's this few primitives that are things like MoOC add。Push off。

so forth when we're in the seat of representation things we're calling methods or functions or procedures or whatever and call them that are things like maloc or something like that。

 those exist in external leverage。So for instance， when I was making my see program earlier。

I included something called that。From key map， okay？I included standard I at this stage。Why do I do。

 because I know that center I contains prints？So here I'm in the sea world。

 so to make everything resolved in seaW we need to lingerr in the assembly world。

 we just have a few commands that we can work with。More questions？This just makes sense， right。

 everybody？How many people are still with there？这こね就つ。这だの。ok so。Here's the actual some tugon。

 so what's going to happen here is that you have these object over here， this is the S over here。

 and here's the kind of。higherigh level representation of that assembly code。

 so these two things are equivalent。We have。Sp decor here is the interpreter of something。

 Sam that thing。If we wanted to see this at work， this is what we would do would open up a Dbuer known debugger so let's is actually code this up here for fun。

 let's change our hello program let's add a little sum to it we'll just say hey like int sum int X and y and then in plus T x plus y we return T。

没O。As hello than as hello seeing as optimize once。And excellent， let's make a 32 it。

And then I do GDP hello Oh wait no。W to do differently。 I don't want the assembly code。 I want the。

Pinary。GDB hello， this as main， this has some here I'm disassembling an actual section from。

And what results。Stely similar。To what we have on the slide。Right。That's pure luck。

It's different addresses， and that's just because I had some other stuff in the program。

And what they recommend here is that you can actually look at this this part of the program called S here and I can just get it in I can examine it。

 which is the x method over here， and I can get 11 bytes from sum。 Oh I want it in he。Here's the。好就。

I'll just showing you what's in afin。You can us through windows。would work， whatever it want。

 you can do this in anything。I can take。You know， LS that everybody captured written and you type L。

 la la la， GDB， bin LS， disassemble main， disassemble start。

Thisassesble what connect disassesemble here in this assemble。

Anything that's in here that's being called's。Fe。So far。

 I can just start investigating how a program works。Is that run。

And I can start here where am I I'm running and start， I can disassemble where I am。

And I can step through it sorry， one instruction at a time。

 I can step through and I can view all my registers。This is my entire register file。

So the stuff that I' shown in our slides already is extremely powerful and we'll be doing that for our bomb when you're taking away the bomb。

 this will be remarkable。When I look at a crowd and everybody looks like this。啊去。

I'm so good with nobody idea what's going through the height。对。

So reactions are good so this is underload here。Do like a breath first search of assembly。

 so I'm going to be kind of coming back to some of the topics again。Well this will be the register。

 we have a few of them and they're called。EAX， EX， EF， EPX。AndNow the OCD people are going to like，W。

 this this a betic？Another is ESI I， and there's this really archaic reason for why it's not alphabetic。

I'm not going to tell you because actually it used to be that you used the ASX register for our accumulation。

 if you wanted to add stuff up and you used to see which there's a counter and there's like someone vercade recently。

Because you know， Intel back in the day， the myth is eight bits。

C then everything there was effectively called A and C。

Tractically a 16 bit CPU and then they were like， oh。

 okay we need to be able to accommodate something more than that so they like enlarged it and extended it so they have all the legacy stuff。

Still in our CPUs， you can still run。An 1988 hackman on your computer in like native mode。

 it's backward compatible and sync， so there's like actual real estate on your CT you guy being dedicateddi to stuff that nobody on the planet is running right。

Because if they were to remove it。Five people would furious。Don would call and complain。

So people have seen that like Microsoft try to do this and like kick out driver support for like。

Printers that are like bigger than your house， say' like maybe not every single computer you set a driver for this type of a printer and then just like people with bananas would pro this on the street is like。

 why did you cut support for this thing， so yeah， Microsoft my this conference support for everything in the world。

你と最。So anyway， so we're perfectly compatible with the8 bit， the 60 bit mode， this is the 32 bit mode。

 and what do you think happened when we went to 64 bit， yes？

Everything came along with all the old baggage， we have all these old registers still in our 6 orbit architectures anyway。

We don't， so actually when were writing programs， we can still reference things like pHH。

Which would be the third bite。And你。So you may see this when you're moving spec for instance you say if I'm moving15。

 I have nothing to be dealing actually with things like BL and BL something。

 but they are part of the register called PDFDX E。I have thing called the source of the destinationination Reg。

 it says ESN India and they're still used to cells， they're really used for array manipulation。

 and then they're the kind of don pass。还个。Sack long and the basement。We do not mess those。

 we just use this because theyre part of our bookkeeping of where we are in the program。Of course。

 this is a hacking club。Yes the room is many our path。Yeah。So， okay。

 so let's talk about some of the stuff you can actually do in assembly， you can move data。那都。

How its going well okay so we're moving we can move stuff from a source to destination and keep looking at the order of these two so I'm showing you the at0 syntax sometimes when you look at assembly you'll see the Intel syntax which。

Is of course the exact opposite， just for clarity。It's a good thing about standards。

Is that there are so many。😔，诶。So。Here we take whatever in the source we register and we remove it to the destination。

Which could be a registered if could do something else So for instance you could take。

What it's got an immediate value， which is just the constant and I'm going to move OX 400sation 400 to a register。

 let's open up like a notepad here to show here， I can do Mo Mo， OX 400 to EX right？

Now I could also move between the register and say， he hey。

 I want to move whatever an EDX and I wanted an ESI。Make sense， right？Source destination。嗯。

I can also reference memory in the way。呃。Well， the notation that we use for Memorx is。For breakfast。

So this means。All the point。Is there somebody here who has night pressure book pointers？Oh not did。

You're over right。You will understand pointer so well for this course。

We're going to be ticker with them all the time。Really， all pointer raise。

There's a registered and let's say EAX， and it has the value Ox， like 08，04， 12，3，4。

 something like that。Its just it could be a value。But if we interpret a value as。A pointer。

 meaning that it is。Referencing something that's in memory and memory starts at the like 0，0，00。

In this case here it ends at OX something， then it just means that if we have this parentesis notation here around here。

 it's going to be like， oh， the value that I want， it's not actually in this register。

 it's in location OX080412 to 34 and here there are four bytes。

But I'm going to retrieve and I'm going to do something with it。So if I write something like Mo。

 whatever scenario Act to say HebX。What's going to happen is that the CPU is going to ask the memory to like retrieve these four partstes over here and it's going to move it into the EPSX register on the register file。

 so the register file is actually it's physically on the CPU right next to we're doing these operations。

 it's like the fastest possible memory you could have。

It takes nanosecond to move stuff into your to access your memory。It's 100 nanoseconds。

That's like the cache memory right actually， sorry， there's a cache memory that' 5。

 nanoiseconds and then there's like the D of is 190 seconds。

You know only it takes to get something from disk。Like your hard。

And how much slower is that just four of magnitude？😔，3 for。

We're not about hundreds of millions on that。😔，So in other words。

 you see you're doing all these amazing things that it's like，I have to get this stuff from disk。

In the sense the request that it is a。Waiting， in fact。

 it is so eager to tell this stuff that it actually。

Fulate about what's going to come it's going do other stuff。

 I'm going to assume it's going to be a zero and I'm going to keep going all the stuff。

 and then eventually like this co goes to the data can get to the stuff and many eons later。

 it gets the data here's the data master and it's like it was zero to scratch everything that I computed because it wasn't what I expected it's no on again machine is actually specululating because your memory so slow relative to everything。

This is why cast is very important anyway， so that's theour a little bit。So， we have。Nmor X is。

 so let's look at exactly what you do with more。W number and8 X。How much you at this in？

What would be the kind of C code representation of doing the interactive？So pointer involved here。

 did the re for。It现在。Some variable gets the value for。

we're also dealing with the value of for here that's the dollar。They could also move it to memory。

We need a part of my thing。 What could this be？Yeah， or is my？1二。Fmal1 or start P。

 or whatever we want to call it？Follow some pointer and give that member location the value minus。

Does it make sense， so now instead of putting it into like directly into EAX where put the button here。

 what we do is that we follow what's in the EAX， we show it into here and lower。起son。

What's really going to cook your noodle is that we can actually have another memory address in here you want it to。

One， two， three， eight。we you going here and if we express an assembly that we want to actually follow a pointer and then we're going to follow another pointer show。

 well we can， we can make a chain of these and see there would be two stars。You could say star。

 star P or something， that means going here， retrieve something， that's another member address。

 find that member address， retrieve something or write something。I new makes sense。好好。还还是。Poiners。

No on like。吔所叫什么。Yeah， so in fact， everything that's multi oriented is almost automatically giving pointers to point。

Because you want to have so called smart pointer so that like they can be access from multiple locations and they themselves contain fun directional memory。

坐在这看看。Three way kind of finests that are more rare， they're an endangered species。

Or like they're just like a tious species you're really don't into it。You can move between registers。

W and C would be something like。日ほ对。Tamp one I come to， please don write codes like this。

Now looked the coat that I wrote as a cavee。And there's like， oh't no， ink bla， bla worm， blow tube。

 let3， fl with an H。I'm like and you're like， I have no idea what this code is doing because the names are comparableable。

 but throw have temp2 on temp1， it's like maybe what it's doing， that all。O，我。Some hereと。哦。

IRemember official pointed to by you next。Wheres the start？な更れ。A herald is fragment in thought。

Can somebody express just like a little statement that would be a C statement that will do something similar to this remember source destination？

这个特别。所说。Yeah。You the。So。Remembering that this is the source。

 this is the actual value over here and this is where it's going so it's kind of like exactly the case here above。

 but of course you could have them start the way because go the other way around。In which case。

 it would be something like。Thank you for sir。Take whatever it to be， follow it， get the value。

 the this in headstone。Now， there's something mysteriously absent from this chart。Why is I memorysな。

Why Earth couldn't it fix something a fear memory， moving somewhere else to them？开个盖。

Why is this prohibited？What'。Yeah， so the thing is that you're taking some different memory and you move to somewhere else。

 whatever is taking it， it's kind of acting like a register， isn't it， right？

So why wouldn't it just be a special register just for that， right？Well， they're expensive。

 so you might as well expose it。And the real reason it's one of the reasons。

 another reason is is that actually moving something to。

From memory to the register file that's right there。

 because you can imagine there'll be a special register in memory or something like that。

And then moving up， really， this is dominated by the cost of actually having to access memory。

And then you're doing it again， right you're having two small kgis， right？

So like the additional overhead of touching a register on the CPU is minus comparison to the extra methodologyt they required to be able to implement this direct。

now this was the logic for a long time and then people realize like， well。

 actually we're remaining something called direct memory access EA。

Where maybe you can just have a device， like a USB statement。

 that's just directly copying stuff memory without touch theQ。So for our purposes though。

 we can't do this。You just get an error in your sample when you took a move from one memory。

This also means that we're always shuffling our register oh。

 I have this beautiful value in EDX and I'm out of registers。

 and I'm going to have to push them into the stack。You have to get this stuff of memory。

 put it back and stuff back from the statue， so you do a lot of kind of mini position。

So the 64 bit architectures they actually added up as a register because it's getting a little bigger。

そ。Over here， this is the number address。So remember that I've just used this parenthesesis meditationnotation early to say like。

 hey， I just want to read something from memory， right？So in this case here， here's EAX。

 and I just wanted to say like。I'm so Northbed over here。I want to see a move。Yes， too EDX。

But maybe what I want。It's not here。But here， right？We wanted to talk about this。

What do I write if I want to get the value that's not imp to by X， but something that's close to it？

Yeah really。You go on an offset， you say youre like， hey， I don't want。Yeah。

 IX say I want something that's like eight bytes away from or 12 bytes away from AX 16 bytes。

Makes sense right， so that's the notation effort。And that really just means I want to get the memory register plus the of there and then we can go a little bit further than that。

 Okay， I won't do it just here， but then a little bit little bit。

Do you have everything we need to go back to our example。So。

Here's an example where we take two pointers and we swap their content。What is pressure。

Can you do this without any temporary groups？たり外。ok。So anyway。

 what we do here is so we create two w variables plus called t0 and t1。

 we move the content into them and then we take them up so what the assemblycent here is doing is suppose。

Moer a。那我能吃员。Let's dissect this little and we're going to grow all this blue stuff here because that has to do with stack and we're not going to talk about distance。

Okay， so let's dissect the thing。We害啊。F registers are going be doing work， and this is the main code。

Here's the meaning of the code， so I want to ask you questions about I have what's happeningping over here。

 you can just read it off here from the slide。不さ应该。嗯。Just the swap protein itself makes sense。

 I taking X and Yping and don't want to swap at the point。是我不领。啥东西。Oh we actually did this。ま moral a。

第一点。When I was looking at our EQ register well which points to this value we' 104 so we follow 104 and our memory。

 we see this we here。三め度は。If funds through 104。So how do we do this RE？Method over here。

We add8 to this， right？Which moves us further up。我个睇啊。So we take this value over here， orx124。

And what do we do with it？这你咧从1三这些。对可都理解说对呃 one to four。And what do we do next？Which is what value？

That one20。 yeah，それごめ to。over great， okay， and that would we do。Someone in this right hand collar。

気ち吧。喂我。What is happening next this？这个。You think what it was media is what is one that always os to four and you view an assay。

As an address， yeah， it's a pointer to be looking memory to see what's at voice to for。

And what is that？you you。What the罪。And we move it to。对面属于这S当我就认。And now the next one。

If can follow similarly， do what ECX might do， which is the value。先週五月。Yeah actually't something4。

And never。The value to what。To what EDS points Stets this。Adver one before。

 which is where currently we have。So we overrt the one to three with cor6 and actually two copies of cor of memory plus of cake because we have our temporary a。

And now the last one is going to right。你个 bB我都佢。To what EC export do is arts。2 is up there。

 which4 the second one is。Well done， we have swapped the values one the three4 our century Mary。

This is what your computers in often， what a boring job。Makes sense， right？Great， okay， so。

Here's the down the session that I was show you before now instead of just having an offset。

Just to make things a little bit more complicated。Let's see。 So instead of just saying X T。

 whatever I wanted to say like， well， I don't want just the 60 bys of me X。

 I actually have another value and want add to it。 I have the value。Of EX El out there。

What does this mean？This actually means go to the memory address at EAX plus ECX and then add 16 bytes to it。

 and that's the memory address that you。What do you want to get stuff from？

And then they were like oh yeah， this looks very complicated。 what do we do。

 Let's make it more complicated。 So they added one more thing to it said like， well。

 actually I don't want just ECX I want like four times ECX。So now we have this notation over here。

 so people look at this first and then like。Yeah， I'm just going to go back into that。嗯。

So this thing here。It's the most general thing that you have。

 which is that you have displacement at the beginning， you have a base register with RB。

 you have another index register， all right， and then you have a scaling factor。

AndF weer have their number one，2，4 and8。And多 order。Yes。

 so what is the reason and this is the size of the im and why on earth would you be restricted like that？

就到6号之间。What you value the top？備される。Yeah， but if you got a weird character or something。

 maybe you could conceivably want a different scale， you've been negative of it， and like that。

Metric is easy， so there's actually two reasons one of is that the purpose of this thing here is to make a race easy to do。

Because in an array you have a base of your array， which is where you start。

 and you want the thing that's 17 array elements。AndThere is only compression things that are outbied for words。

Com on。Or。Actually。So we get just say I want something that's 17，8 pipetes over there， so we won'88。

 and we do it 17 times， 17 is in one of your ra stairs， and so it's becomes we' easy。It's also。

 the other reason is that if you work to make this arbitrary， first of all， you make it slower。

 second of all， you' actually occupy more if you take up more silicon in your CPU to be able to accommodate on this。

Every single instruction you see here takes up physical space。The more of those you have。

 the more heat to generate， more expensive your CPS become， the more harder it is to defect plug。

 there's all sorts of things that work against if you want to keep it as minimal as possible。

So anyway， that's what we heard to do， so's actually this is the general formulation here are the special cases we have where we just say。

 hey， I want to be able to move。It shouldnt be allowed to type again， here we go， Mo， what's in EX。

 EDX。图地上。What would this mean？What is the memory of just on the computer？CfS yes， so in。

 the implied scaling factor one if it's not specified。

And the implied opposite of it's not specified is。Listen， with this no residue。

 it's just inplasmosis x。So I could do this and I could even say oh I want like eight times this one here。

 so I could add an eight and I can even skip this and put a five in here。

 an offset from minus5 so I can do whatever I want， right？Yeah， so one of my students actually。

So to my courses， this is where two dimensional arrays。

 which is kind of what you can reference using this。Unfortunately is an error。

But I never told that person， I say oh， I'm recording this。嗯。对，O。Anyway， so yeah。

 this are the data representation so notice something interesting here。

If I'm working on 32 bit registers， and I say that I want an in。I get a four prototype type。

 if was say I went along it， he didn't get a fourpi type。

If I get a character in one bite to play around bit，s actually implemented a four by that。

Because you。Aflo is fluorified double was eight， long double still eight。And the care pointer is。

Four bys think very good bits。It but。不知道的。So the whole when we talk about 32 bits and 64 bits。

 that's the width of the memory that we're talking with talking with the number of bits that you have to represent an at。

2 to the 32。Maring events and's also 3 committees。Forば。えて？

And so you' want going to be able to reference all of your 64 bits。You need a by。没有， so。

That's super any。So now we talk about about registers and we feel like we really understand them we're ready to take and examine them。

 right？Right， yeah。No， yes， good。I have no idea to interpret what they， I see thumbs up。

 this is a very good signal，'s a very clear signal。I don't know if that thumbs down。

But please let me know if I'm going too fast or too slow thing。What is。Computational is different。

So I showed you how you can in a single move line。就看到们。

Indirectrt reference to a different part of memory。Now we actually have something called Le here。

Co room here。We're not go where we can take。we could just actually end up with a pointer that we want。

嗯。When I say， move， really what's happening。Instead're removing something from a source of destination。

 and the source could be expressed as this convoluted thing like this guy over here so that would be the source。

But I can actually now do something slightly different and step back a little bit and say。

 well actually I'm not so interested in just moving stuff， I just want to know where did I end up。

So I could say， please let EVX be a pointer。That is the result of this competition winner。

In other words， just take theIX。The work comes to ECX， add 6 input， come me what another。

It's called loan effective address， this is just point to arithmetic。

Why am I showing you you this well？It's because that's not how it's used。😔。

So some people figured that' like， well， actually。For instance， if I want to multiply by 2。

Then we built in asseer methods for integer multiplications kind of slow。

So what I'm going to do instead and this is what most of your compile will do is that。

 I'm just going to do this， I'm going to take the value， we'm going to load the address of EAR。

Except yes， not even an address its just out。交括诶。To itさ。我了问的。🤧That's right。系。Triple bit。

In a convol way and I what I do， I shifted arimetic life。To bit。

Which is equivalent to multiplying it by。Or to two。对。はいお週さもね。

So this is actually what you're going to see if you're one over to 12。

 because also means that you're going to be looking at something of else simply like， what？

And its because this is actually significantly faster than calling the integer multiplication。

So bear with me， there's a lot of legacy to go for time。So we do this and。

 let me take this step back here at this time， have you guys do this competition here。

Expression O8 of ETX is one address。Is there anyone？当先。でね一ぱ。So right？What is the next one？

There's destructive interference。727230 right。We have ES， port ECS。啊，跟住。食做么好好。Oh no。We're in hack。

 right。What has you been。That's saying two times。Yes。実際対かあれね。

But things that were working in has a decimal， right， so seven times two is。Very。Yeah。All right。

 guys。我十分。Yeahや。We're fig out that index。It' 14 was N Col Aladden Harris。He sounds good， doesn't it？

How could we figure that out really quick？We don't remember15 is F。

 you can think about it Ox 10 is 16 because it's 16 then right so you can subtract to I one to do it。

 So it's like， oh， it's not 10 iss F E you can do that right This is something So the overall we。OX。

嗯。They good。Great， does makes sense， right？This is why youll bring calculators till the final I want to。

😊，Oh yeah。 Just means that the。It's impliedliant that there's nothing here， there's just no register。

 it just means don't add anything as a page， but add two times whatever is here。

So it's just one of the special cases。没 sense。Good， okay。More arithmetic operation we。

wasnn't we be really excited we would just add stuff。喂。

Fortunately we can do a little bit more this past stuff， we can also liquid good soap especially。

 but we can subtract things， we can multiply them， we can do shift here， we can oh。

 we have three different types of shifts。我。Ire the three。This is。should really be two。

So you only like you shift to the left， shift to the right？跟嘢。大一。I money。Yes， in one of them。

 you are doing what's called arithetic。Which means that it's like， oh， if there's like a leading bit。

 you want to carry that through。我部分でね。What？Negative numbers。

 this is where what's called two complements， so you guys heard about two complements。Yeah。

 as you remember right， but when I have a negative number and I want to like shift it by two which is effectively dividing it by four。

 I want to make sure that I give a number that somehow posted that and therefore I maintain but I also have an unsigned number right。

 which means that if I shifted， I don't care about the top order bit。

So both of these are implemented like this， so in other words assembly。

Absolutely no differentiation between signs and enzyme sometimes。

 The only way you find out is by looking how the data is being used。

 So if you see a shift arithmeography， you're like， oh yeah， it must be a sign number。第son。さとまね。

And more an external stuff， so remember that the source of destination like this。

So the latter one is what tape the thing and the continues。So destination shifted by shore。

 so this is five come out destination。Cool， and then we have increase by one， decreased by one。

 negate。And not。What's the difference between negating and mom？

But take a number and they negate it and then take that same number and then they' not it。

 have different other the results。Well， the thing that assembly is just going toccrue the ability。

 I'll just imagine your assignment just like tennis everything but it doesn't care。这就。

Takes everything in flips it， right？And it's not like it's just like，Oh this picture。

I'm going to throw an exception you're in the CP and you say。

 I'm going to cross if you do something like that， right？うん。咁到。就这个就。1。Because if I wanted the verse。

 I wanted to negate something。In do supplementments。

 remember you can ne it by fruit chopping all the bits。But then you one up。

 why dont we one up in those governments？Why shouldn't education and doing or not。

 why shouldn't it be the same as？Yes you want10 right Do you guys remember this discussion from when I said the class if you don't do that then you have oh I forgot to check if it was negative zero。

 could imagine coding and you're like oh I have to check both zeros。But that't make no sense。

But this also means that the with really roots iniosyncrasies like you have more negative numbers than positive numbers。

 so if what take， for instance， the number。好位。1，0，0，0，0， Well over many bits， right？我 is。

F of it's like the smallest negative number， da negative number' depending on your sign that I could represent。

 so let's say it's minus 2 billion， right？明没。And I want to do anonous。

 so let's say that this is my number y to this， and I want to do a minus y。If I print minus y。

 what do I get？I think minus2 billion going to do。咩几度。Can you see it in action， exit？

Let's check our poor little Hlo program and do one more thing with that。Hello again。

 and I is do print D， and we're going to do Y and just to here。N y equals O x1。This one over here。

 Okay， this is just printing out the actual value here， May hello。哦哦。H来。Oh， that didn't work。

我 to three。哦呃。Holen， it's age that I want。 sorry， I'm confused here。hellello。

 the smallest negative numbers。8， because I just want the higher order。Okay， so this is the number。

 minus2 billion， 2。1 billion， right？I want to know ni it。

Y equals minus y what do you think will be printed？嗯。0。

Positive to billionion would be what you might expect right mean。

 there is kind of the answer to every math problem right or somebody ask like what？

This whole thing results to zero。In't number minus1， which would be like2 billion so minus1 right。

 let me show you something really， really weird。Yes， they didn that。

I can't represent this number with the positive numbers。

I had more negative numbers than I had positive numbers because of zero。

And this is the smallest negative number， and I can't have note。

Physical way of representing it is positive。 So what happens is that it's just like oh okay。

 I have like if you look at it and just fits this binary right here's what's happening This is a better number and we're going to do。

When mean， to get something， we flip every bit。And then we add one。Not very fruithu。

This actually is a bug in MysqL， by the way， if you use this number， you'll freeze MysqL。

 you're going to really be faster。Okay， that's it for today， thank you。



![](img/73a9759b80afefaf8759f3be423ce936_12.png)