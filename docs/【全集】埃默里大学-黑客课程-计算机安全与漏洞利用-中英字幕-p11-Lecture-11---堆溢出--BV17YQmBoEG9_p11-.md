# 【全集】埃默里大学-黑客课程-计算机安全与漏洞利用-中英字幕-p11-Lecture-11---堆溢出--BV17YQmBoEG9_p11-

2。Threeeting。So first things first， let's see everybody brought their laptops。Yeah， I guess so。

 how's it going。I don't give me a look。I need a bodyguard if think that would。How is it going？Orally。

Poly， okay。Anybody disagree with that？I haven't even checked， but I will check not just。



![](img/2d192abcb7cd965a14bf41b58b5fd80b_1.png)

In front of you guys just to kind of see how things are going。

 let's have a quick look here let's just have。480。Find overflow， grab success。嗯哼。So don。But anyway。

 nobody did over4 three。One person who than before。What on earth this a fake success？Yeah。

It's not that a count over profile is called success， you know， fake success， Okay。

 we need to talk Okay， so it's going a little bit。Do you feel like you're learning？

OneSome of us have brought into issues with three where we're just completely stuck。

I like when people moving to the third person。The future that of mine So theyre to promise with three。

 What's wrong with three。What this problem。At least what I've run into。

 so we used FarmBuild to build put in a whole size shell code。

We use the exact same code as we use that works in attack one， return to it and then。

When we use it all attackctic your overflow。It just ends quietly， it does no cr a shell。

 it doesn't give any error message， no cor。Whether theres nowhere to go from there okay。

 lets something to take a look at them。Should I have extra office hours today， would that be helpful？

Would people shop up for that， Let me see when I'm available。



![](img/2d192abcb7cd965a14bf41b58b5fd80b_3.png)

Of， I'm recording on this。Calendar。I just went， here we go， calendar。嗯。Yeah。呃。330 to 415。So okay。

 because this is not material okay， 33 to 415 today， I have extra office hours， okay？

So if you guys have last minute questions with just some of you mind。We can go through that。

One thing about OFal3。Expect you to have。Arguments it effective they have a checkup right？

Is that something that's botherton？Ma。How have people been tackling this？I changed。

No a static expression surprise， so I altered the C file and recompbeled it such that it prints out the actual sunness。

 so I just changed my he spikes too。But then you're attacking a binary that you've changed， right？

So the actual turn address I would have to get from the normal one but I would just use that one to check model program to tell you what the checks I' supposed to be and yeah that's a good idea so every time where you can make a tool to make a lab easier it's probably worth it。

So having a little tool where you just like put in the arguments， that's the open assembling。

 and all that does is print those arguments back to you with one extra character。

 which is the thing that will help you to keep the。We very use utility。As for why is crash is a firm？

I don't know， I puter。There could be a variety of different reasons。

 but we could try tack down one good way of debuing things like that is you have your shell code。

 put in that backless XCC but in three things just to see if it's actually executing your shell code。

And what you also see from there is that whent you open your cell phone。

Is it in the right format does it gets waxed by some internal process？

You even put it right before you can even place in OX80 with just OXCC and see all the arguments set up from with use。

 because one of the things that happens when these cell codes is that。

If your staff point there is at the same spot as your construction plan？And whenever you do a push。

 you're overriding a part that you're executing。Your。

Sting on your own coates it's very important to have enough stack so use vanilla shell codes like the one we created where we use the stack excessively。

 you have to make extra space for the stack if you use standard shell codes like there a jump and a crawl and so forth。

 you don't have to worry about that。Does it make sense。Okay， so。

Any questions about the homework though？I like to have a few more， obviously。

Anything that was going to particularly。Ununderstandable or iss just kind of like a function of work。

pen and block。你说申请。No， okay。Do you like more of these？嗯。Because I have a whole bunch more。

I want to open it just， let's give it a couple more of days。But the next one is called Ttla。

 so it's going to talk about some of these more esoteric。

Approaches to exploitation that we'll be discussing today。

 and we've been discussing a little bit in the past few lectures。

They going to include something like this。But using the heat。あ先。



![](img/2d192abcb7cd965a14bf41b58b5fd80b_5.png)

Yeah so so far we've been talking about staff works， right， so when you have a program。

You could put everything that you like on the stack。And in fact。

 their program like the premiums only do that。But normally， when you're programming。

 you tend to want to have something around for more than just this local spectrum。

 you want to have a local variable of some sortr， or you want to have a data structure that lasts to the design。

Yeah。Thank you。装。In fact， this is the normal state of programs。

You're using premium as always as mallc or new or things like that to keep practically the airport in people don't really use the stack。

Or anything useful anymore。 So at least after we' should talking about。

 they're a little bit an endangered species。However， this that。law has been coming done a long time。

Let's talk about keyboard books and I'll talk about two different kinds。

 one I think is kind of slightly rarer kind， but just kind of show you that this can fail in a variety of different ways。

 I want to talk about the static preference being on the book and then we'll talk about malic。

And we'll talk about the intricacies of mal。So let's talk with stack at buck up。Suppose。

I declare static。Now what is a static buffer？そです。If I have a declaredatorative function and I have a buffer called but。

 and this says static component。Or if I have it as a global variable。

What does this construct compiler？It serves in a special section of the called ESS。嗯。

Which is an area where。Your buffer just gets to live on and linger and have children。

 whatever it wants to do for the rest of the slide， it's always at the static location。

 which is what the keyword is referring to。It means that if I have function with the static buffer。

 next time I call the function， the same stuff is going to be in the buffer。

 it's not going to be a different buffer。使てとく。It's reallyally nice， actually。

 if you havet and do something you can keep coloning as to get into it。

So these things have global names。I suppose that you have a buffer ohal and a buffer。But is start。

That means that I'm overriding what after I。とは。Yeah， over all the stuff in thisis。

 there's no return address。So it'd be easy to conclude than're like， well， I no return this this。

Doesn't know， isn't that。好喂。But there's actually a lot of stuff on the aesthetic process。

So here's a view of the program and this is address zero over here and we move upwards here。

 so remember we have our program here at 0804，we have initialized data。

 this is like the strings that hard code into program or the initialized values to put up various things or arrays and stuff。

 and then we have our uninitialized data which is the BSF static buffer that are you going to be using right here。

You're going to have open of statements dedicated to maloc。

And then up heres the user stack and remember the stack post？Good。Solic can media or whatever。为生。So。

What can we override in this there's a whole bunch of stuff and these are going to be probably feel a little bit esoteary to you。

 but there are internal things that are being used by things like printef and scanF and if you want to open up a directory like open three and so forth。

 there's just internal types that are stored in there because when you call printef it needs to manipulate the stuff that is printing up and so it keeps a few static variables。

When you have to open there or you want to scan there， what means that you're opening up a folder。

 you want to see what files are in in， you're going to keep some state about where you wear。

But stay this happening。There's also。RRPC complexplex， wind complexback F exit。

 so if you're making say of Gi。Normally when you're making a graphical offering just a graphical interface。

 what you have is that you have a giant look。All this stuff is doing is to be like did something changed。

 did somebody move a mouse or did a key or was there a packet at the can on the network so this's a giant dispater that then goes to and say like oh there's a click on the mouse。

 oh okay so where's the mouse okay it's right here I'm going to find what program is at that particular location and I'm going to tell it or an event that there was a click on its surface so that's what this dispates this is what Windows is doing all the time with X Windows is doing and so far right？

So these callbacks， everything construction of as callbacks。

 are the things that receive the events that we're dispatching through these types of the metal。

So these window compact packs actually also live in PS in properties， RpC compactback。

 same thing for a network if somebody calls be like， hey。

 you have this remote procedure call that you need to be executing on your machine， also start there。

blue there at exit， little handlers that say like should I be doing something special when I quit。

 for instance， should I be saving things to disk or sending a signal to Sla or some system administrator when I quit there's a little handler。

 a little function pointer that's near。Maoc has a special exposure point for debugging like a hook。

 that unt its own environment table as a look there， it's called the EME andP。

Hemp name for memory names， when we start the program when we end the program。

 that's also something called CA and heatarin is located right in there。So there's a whole bit。

Stuff you almost never have to。Fddle with a live in program。

 even though you never physically put it there。But it's implicit when you make it and this stuff here just over at some it。

 some of it has really nice function practice this。And if we override a function punch。

 what can we do？What is a function point？It's just a pointer to code。

 like where do you want the next code execute？So we could just point that too。不头。喂。

so let me clarify the model herere we're kind of back in the mindset of like things are executable but we're not。

 we're not over the running stuff on this stack。And then we you get back into the more of a perfection account。

Anyway， things are not excutable on everything things that so that we could just change the central point point to something control if we don't do that the other。

The way for instance is， if you have a function pointer。

 the way people exploit it if things are non insputable is that you replace it within an instruction exchange。

 some register that you control for whatever reason。Maybe it was the buffer that was been used。

 it was in DC， actually because something exchanged up the ESP。And then return。

So now you set ESP to be something that's user controlled， and now you can just start torup that。

Does that make any sense？To tilt the program like， oh， okay， to get to Mallock。

 you actually have to execute this instruction over here。

 it's the exchange ESP list I' registered by choosing。都是证据。

And that means that now when you do return， you have a stack pointer that is in some part of remember that you control。

 which is a series of Ro pointers。So we're going to generate what you want that's how we tie that together But for now let's just imagine other things that do and in the exercise we'llre doing and these things are going to be managed。

All right。So we can over a country punchers， it means that whenever somebody calls it country pointer。

ふじすると。So that's all about下。What I wanted to talk to you about， which is a lot more elaborate。

 iss about malloc。And for me to talk about how we overwrite things in the memorymial indicator。

 I have to talk a little bit about how it works。咱们这个。

Sometimes sometimes thinking about how well often free or new and believe。Well that actually works。

点啊。嗯啊。GoodOkay， is this something in particular you learn from this， you could share？可以。

We are like going to get rid of。That's right man， you smile it， you take up the space， your screen。

 do that the way。So the question is that suppose you would pass somebody in a world where there is no mal for free。

And all you can do is you can ask the parent likeGive me a go of memory。How would you example。そまさい。

So。The colonel。Has this thing called BK， which is just， hey， give me a ho bunch of memory。

 a continuous slab of let' say hundreds  mega memory。

Now if you had the program and you wanted to be like， oh， I want to get 245 for my structure。

 I want to go mallock of something small， you don't want to have to talk to the kernel。那种。In fact。

 the kernel is only going to give you something that's at the boundary of being a。

Dvisible by 48 di by。配。In other words。We're doing transactions here and you're talking themre like。

You're talking into IMF， right you're like， oh， I need some change right I'm the IMF and get along。

 right？So instead what we're do is we're going to have create like our local band thing。

 which is our mallic unit， which is something that loose user space。

 and that can talk to the I to get a loan for some big number and then administer small transactions building。

 that's what we're trying to do。So do you right remember。How啊。How the interfaces。

Here were set the heat here， we're trying to do this red segment。

 we'll kind of try to figure out how much how to allocate space within this red segment。

 and all we want to talk to the kernel about it is，About growing this。😔，Hey。

 can you add 500 makes for that， if decrease freeze it by 500 eggs。

 that's the tri at which we want to do time。所以生嗰哋。下ら extraで。So two functions we want to implement。

There's single mallon。What we tell it is how many buys you want？

And his other going to tell I have no such thing available。Any was Richard no。

Or it's going to give us a pointer to memory that's guaranteed to be ours。と来た。Now， of course。

 when I say we， we're still working within the premises of a single program。

 so technically we own all memory that's there， it's just that not all it has been actually allocated。

And when I say we， what I mean is that when you call maloc inside a function。

 no other function gets the same memory， not stepping on somebody else's toes when you call maloc。

 you have a check that's exclusively for you。And it also means that if you ask what time you provide it。

 you might get something that's。500 bys， you don't know that actually。But the hit could be at least。

No number yes。五十さ。And then when we're done using it， we're supposed to call free。

So we take the same point that we return from Aec， we call free on it。

 and that means that we're done and it can be used for some other part of the program。Okay。

So let's see let me just take a sample， like here's a program we call here character pointer is equal to character of mallock of say 200 bytes。

 right？And then if there something pointer， I can say a pointer0 close to like I don't know，41。

 I'm just going to。Doing some random stuff here。And then when I done， I call free of Pr。

And from this point on。Should not use pizza。This is a standard see program for flow。你告。You're touch。

Just tell me how I would implement。Maler and， that would have this。あそですね。三问题。Starting了。もっとこな。そう。

How would you implement balance？So the first malllo is probably going to be like， well。

 I need some memory to start with。So we can call BK currently oh。

 here's50 records look at all this money， look， go， I have it。And I really， okay。

 somebody called Malla of 24。How what is there？ How do you manage there。手在さ。We having an。

If I just do that， it would just randomly take 24 bytes here in a market that's being in use this better。

 and then this just going here and so forth。Will I run into any trouble。What would I like to have？まて。

All of that。だ。Yeah， it wouldnt be efficient but first 24。

 I need that on our next one we would take the next unless people are calling Malck。

They're like stupidly like if you're like， oh， allocate me 24 and then you're like， oh， well。

 actually I need like three more on top of that。你 you好屎我豆翻嚟。Yeah。

 so there's in fact something called re out， which is to say like，I mean， I was wrong more。

Please fill off my allowance which case you need consecutive spacer。

 but it's really just like saying， hey， I'll look at 24 oh actually don't eat if this' 24 anymore I need 48 right and then going the show you have mallow free mallow。

So you have a sequence of these malllos and freeze coming in and on and somebody want to be efficient。

 what's efficient， it means that we don't want to be in the case that they're saying mylo。

 and just like， oh no I can do that memory。We' to check in later this year。

 like were going to be like instant。I'm want to be able to say heres your memory because that doesn't seem called inside looks。

Sa thing for free， we don't be like， oh yeah， but we're not using this memory anymore I'm wrong。

Com long， later just wait， wait and feel， you， successfully like it's no safe to turn off your computer type okay thing。

 we don't want to be waiting for some process for freer amount， it should be instant。

So order one operation。三个那个是。If I start to like eat it like Swiss cheese and I'm taking in just random mattresses。

 then I'm not really using memory efficiently， I'm like I have all these holes in between and then I'm like well。

 I'll just need more， cu me my memory， come on right？That doesn't work either this。

 some of them would be fact about how we lay that。So today we're going to try to create。Effactively。

 what people have implemented today and with doings。Colllect BSD and Linux。Okay， so this would be。

常号当。Normally， what I think this course， it because people have been taking a course talk about how you implement things like that so they will have their own malic implementation。

 and then my exercise is going to be like to take your malic implementation and hack it to threats。

系啊，我 doing嘅我 give you。Several malic implementations and you have to have dentist trust。

 and they were implemented by former students at this point。So。Heres situation。So we would like to。

At least somehow we need to know the number of fines that we have allocated right the mal has like。

 oh， when it was 24 bys， it probably needs to somehow keep state to know that it was 24 bys。小号是你住的。

しと。Every everybody looks basic Chris？哦，那就是。How should we track that？Yeah， okay so text me the answer。

不对。No， it's incorrect。嗯。so。How do we track this？Tle on the heat。the。

So you have something on the heap that's just it's like a telephone director that says。

 this chunk of there， it's 24 byte。And let's check with the rest everybody。That's fine。

 and that is one design。And that's something that like would be very natural to do。

 but the thing is that now we need to somehow take into account that。

We have all this heat and we are administering the hip and we're taking memory on the he for us。

And then also for the user。And now we have to be careful about like， oh， I've actually used up 75%。

Of the heat period for my own data structures。喂诶。So it means they don't only have 25% potential usage to use。

 that's pathetic。So then like once I free it up on economic sure then I can reuse the child。

 somehow have something like the stack of the heat principle to grow in inurrection。

 it gets really hairy。But here's the thing that there's nothing that says that when we allocate stuff。

 that we need to just say。If you ask for 24 pointss， I don't need to give you exactly 20 pointss。

 I could even use person。What if I just go here and I say， hey， I want four fights。

4 into whatever so I'm going to go ahead and be like， yeah， you only five， yes fine。

 okay here's five， but I don't tell you about that person because I kept the size in that。

The the size。Part of every chunk。Except the unit doesn't know that， you just sees this point to P0。

said he or she has at least four ins of data or spots of data。But the size sort of。

So that's cool right， that's another way of just embedding it in there？Okay。

 so what are another challenges we need to tackle？So this also means that I want to call free。

How the free work。Free gets in just a point， right？How Jim from the trade knowing that。

One invite you before the point？Back， just they go。

Michael Jackson thing moon horse back here like oh and then notice set ofs here and they could just release it so now here look at the colors we have this gray and we have this white。

真的。G here means allocate it。喂。Notice that there're in presentation if I words to ask them for。

Three bys， I can to it here， can to it here can do。We're not of liberty here to move things around。

And that's something that's pretty peculiar， that's something that's not true for modern program nes where you have of those smart point。

Here， if I move stuff around， somebody has a physical pointer to a memory advocate。Right here。

And we can't go through the program and update it。Once we've allocated something， we're committeding。

So here， if I ask for three bitetes， I cannot。U these four long contiguous。

Thanks for here throughout here， I have to take you from that。

I have an own window machines they used to be just color this。Thatmental。

 So with that kind of just like， could you do something like I just go periodically and like。

We bunch things together and change into everything who has run T here？It's fun right。

 doesn't take any time so not annoying right yeah so few grants here about defect yes in crap operating systems with crap power systems you can run defectEC to rebalance the trees that are used for your file system right this means that you do nothing else on the hard disk or in fact on your computer while this is running right？

You have to squeeze early there， you will want the prize。Here， we're in a program。

And we don't want to be。In the state part you're running your。这样的就。I didnn't sure they know。Right。

 it's really right。So now going to start the program going， okay， okay。

 everyone stop stuff up now we're going move things on to incidentdentally， Java chose this design。

Java has a garbage collector， it does effectively this。

D Brexit has like oh this reference to be like， let me just sweep here through a memory and see if something's not in you。

ちょどうだてノでしなんとそうでした変なで。Sometimes linear youre。It's really just like you actually stop the world。

 it's really boring when you're playing games。Anyway。

 so and see you can't really do that for two reasons。

 one of them is you can't move pointers once you'm committed to it because you would have to actually go through the entire program and find anything that looks like a pointer and goes through this memory and even so it wouldn't be a safe thing to do because something could look like a pointer if it's not。

And so no way of going back to seeing like who has represented。But in deel。On our systems。

 you also have double pointers and we have persistent state。

 but here inside memory or the operations you're doing are。

Everything is supposed to be faster because it's in around and you don't have the liberty of going back and forth to there's a 4。

0 y notion of debt everything is just，There is a number。So。

Defect doesn't related it Now another thing about defect is that modern power systems don' need to defect。

They are smart enough to know how to structure themselves so that they don't need to be rebalanced。

 they are self rebalanced。They use alarm。Itさ来。我我。我不。Okay。So this is quite work， very promising。

But at least， we know how to implement Maequin free using this。This choice side， right？Okay。

 so that's cool。So if I want to know Co Malock and want to find something， what do I need to do？

So if I ask for here about friends， it's Maloc3。And this is state of memory。

 what do I need to do if I'm my life？Three bikes in the road that。咁其都我就。是。

What't that go against our goal of being？We have logs and lots of memory right， we I'll be like。

 hold on， hold on。もっととかばち。收听。I might want to be a little bit with。我对。

Marage of state and countries society。Did you exercise this sentence here？Oh。

 so you can be here and be like， well， okay， this is a think of size two， is size two， size three。

You can go with this， right？So your scan will be more efficient because again build term。喂。

That's true， no in order to be better， right？Yeah， so let's try some。Something like that， right？

So we want to be able to efficiently find a challenge for a given size。So instead of just having。

One list， like what you're describing here scientists， that have several different lists。

And they're going to be for a chunk of approximateism size。So imagine you had like。

 we can just take examples here。can instead of saying like I want chunks of exactly size 1713 right I can have like。

List of zero， it's like chunks of size one to 10 list of one is chunks of size 10 to 99 right so good do something like this。

undred to 99。So this is this thing here。It means that if I start to look at list number one。

It's someone going to tell me。The next available。Sure。Theresrup this。Will that make sense？

So now if we call Maloc of 37， what do I do， I go and I look at this number one here。

 like Li was going， and I just find the next chunk there that's at least 37。

It could be that sub size 10 and that's not good enough， and the next one was 40， so it was like。

 great。that one。どか。Where lists free something and when I free something。What do I need to do？

Back list， put back on the list，Right。Just put it back on the list that's an easy operation and when I want to ballot something I just find something on the list and they're all roughly of good enough size for me。

 so you can just pick one up thing。And of course， it don't have to make the multiples of10。

 it could make a multiples of anything else to optimize the pain， to remove hours of two。

 or whatever。Okay。So that's cool。 So we list of three cost of given。 So here right。

 that means that in the free plot itself。We're using that space has not currently been used。😔，こポ。等我。

This is actually important so one design of doing this is that we keep like in summary and deep a massive array of understanding exactly where all the chunks are。

 again we' at this piggybacking on the space and we already have unused to say this is a free block over here it's a size five and the first thing you have to used to be data。

 we're not going to recommission that to be a pointer to the next chunk of similar size。

So points to here it says， hey， there's another chunk that's roughly five it's different six。

 so it's six partss over here and then so on and so forth okay。

 we don't need anything like that for the things that are available because as soon as somebody frees them。

We're going to see the first of so those three here is that who look at subsidise four。

 I'm going to go to the list that contains the things subsidized roughly four and just add it to there。

No's a noise on。So far so good， right？But suppose it did free this guy over here。

Do don't even think peculiar about the layout of memory right？

You have a three block of size 15 but it's think you have37 Yeah it's all becoming like change right I don't have any big bills I just have tos and tons of coins right I just have like oh okay if I want to ask for a block of size 15ll be like they're not。

There's nothing here， right？That's notてれ。Right。So why should we try me to？

You could have blocks of fixed sizes for like。They point to each other essentially。

 so like if say they want 150 bytes and each block is 50 bytes。Okay， let's say six so。

 we have room four reporter。You would then give them three of them and the first one I and would point to the next one。

 so even though they're not strictly contiguous， it would be three that are。

So it means that they're contiguous right， the like that because we can't be like， oh。

 here's 15 in the two different continents， right it has to be actually consecutive。收。

But the fact that we have three con preb over here of small size means that we could also instead have。

One big one somehow， and rather divide that big one up， for instance。

 if you have a big one to somebody asked for three flights。

 we could just take three flights and then leave the rest。But's back from the freely。Right。

But how do we ensure that we？Mo up of these things。All。我要 say。

The block before is free at the block average。That's beautiful， right， I that？

So in other words like if I'm freeing this guy here and I just chat and say like，" hey。

 it's the guy in front of me， is that guy also free or about this one out here to me oh what's free。

 let's make a mega chunk here it's about 15。喂。不。Don't I also have to check what are the things do in front of me？

It for or2 or3 x or something like that。Wouldn't that be done with the one to four years three exactlyact right？

check。Before and after。The invariance of we maintaining here is that。

There never are two consecutive three terms。Remember， because if there were。

 then at the time the latter of them was free， they should have checked the other one and consolidated with it。

時間なんで。So in other words， we tried to maintain contiguous free changess being as big as possible and then rather when somebody askeds for smaller things。

 we just divide it up。That was good， right？So far we're pretty close to what。

 one of the things that we did though。Was that so we could a free to this plunge over here。

And we mentioned that like， okay， well we want to know if the next one is free and that's easy。

 we say like， okay， this plus that number over here， that's the next chunk， okay。

 and that's of six slides， but how do we check the pre views？

What would we need to do given this design right now？To find the this guy aircraft not did5。

 but 5000。Can we just？And backwards and then look for a number of boost state。

 which's probably not going to fly because there could be anythings at those chapter。

We can have a do living place to buy water right。Right。

I' tolds the first rule of government spending，And one my tune twice。One of two。8。Stop， stop， help。

三分认出的。So回对家当认对。Is that enough， so what does the level of risk do？Poins breakfast right。

 so we can go back and forth on the free list right， but hold on a second。

 we're not using the free list here because this is mego size4， but this could have been $5。

000 and this could have been $90。So it could be that these are totally different free lengths。

So we can't just find this template here because we're looking for something that to say。Scially。

Look at the tenify， but the list would be all over the place。So we it a way of getting backwards。

That the question。Allocated content memory， the gos are there and you on the lens that you took。

 but how do you know the previous elegant T， how did you find that？Well。

 but let me have to scan the list。I need to find the address thats closest to the one。あなんてかたで。喂。

Now you're right， you could go through some fear list things like that。

 but there's a more efficient way of doing it。And this is the don proof。

Imagine you're walking this direction what's nice here is that at the beginning of every chunk here。

 there's the size of the chunk which you can go about Now imagine you're walking in this direction。あ。

😮，Instead of just having a header of the size。Also， but it is the footer。

Thesymmetric that know restrictsurction you're going。The the side two places。

Oh not a turkeys has consult by before。That'So there versus four。Yeah， you actually at six。

 and let me say。Or six or1 number this two representative data， if it's theO social intent。

 you would have it here， and then you would have the data and then it would end it with the another。

哦。ナイ。Okay。So this is what we come up with。Its to down here， person。

Yeah there's two things going on here， this is the contiguous kind of scale of memory。

 and then somewhere to the side we have this kind of logical lists of things that are approved I'll get to it in the next slide。

 but we're using。The part of the memory that's on the。呃。It's in a free block。

To put off similar design science three plus together， so they can be all over memory， right。

 there's no reason for them to be con。So first one is get rid of the congish part。

 the spatial in here， but then want to be able to say like efficiently finding a block of similar size anywhere on the heat。

So when a thing is allocated， when a chunk is allocated， this is what it looks like。

 is that the user gets to see this green address of an air resistance from particular size。

 but what we have done as mallc is that we put a header out there both the size and also fooder。

And when we free it up， what we're going to do is we're going to add into this linked list of roughly the size of this term。

可。Make use of what was previously appeal and it's no longer in use。Find two punchers。

 so next the previous part of some linked this of。It's called the Free list for。不能。

And we would of course， also maintain the size here of the in traverse memory。这款是。This is my。

And we maintain the variant that there are never two or three chunks contiguously and they was consolidated。

So perfect good。So there's also this thing here called A。A little bit here。

 at the very end of the silence。All it says is was this term？In years。不行。

So when you're going and you're free and you're checking， if the next turn is allocated。

 all you have to check。Is the eighth on the following 10% amount？

Instead they when you go backwards and you look at the fluluuter of previous node is the a consent。

 if it's allocated。What would up a good thing， it's not allocateative。

 meaning that it iss actually in use。まで。感ちうけど。微生。哦。

So here are these free lists that I'm sending by so the idea here is that。We track。

 and this is a luxury， we track a doub in place of all chunk of similar。But in reality。

 it's going to look physically something like this。

 there's going to be a chunk here called a with size 4 and it points to the next chunk which is B。

 this is also size 4， and I could then point that points to another box C。

 which is over here exactly。P space。We don't know how things are going to be layouted physically。

 but couldnt be all over the place。And then we can also go backwards， for instance。

 if by just the most day， I can go backwards。Sorry from B back to。这这都是。说话证。Cool， these are called。

Forwards。Backments of。All of this will become very important as we start their exploit this to remember that we're not to make stuff。

TheBs。So here's a coalescing man， how do we get big blocks span and we already talked about immediate coalescing？

Here's P and it's being freed and I realize it's like， well， actually， this thing is freed after me。

There's two bumps over here， but this could be a part of this thing。

We don't even have to overt this tool over here。😔，しか。It's just a part of。PloadX payload。

这 thing going啊。交。So now when we freeze stuff， here's what we need to do。Well， we need to。

With just three this yellow original here， we need to check。The chunks ahead of us。Before us。我。

And if we don't， what we're still going to do is that we're going to add this chunk to a freeance。

And the way out of to is actually matters in terms of how much fragmentgmatication you get the memory or use a life bulb books last in verse。

 and's going to be fun。So there's some Ruth here that says the first。

F on this free list over here is this type over here。

And this thing here point0 to the next chunk that was previously that had。

En and then there's a backup appointment。So' have to change a few pointers how we do this， right？

So suppose now we'vere in the case where。We're calling it free， but in fact。

 the previous tank is Oregon。That means that the previous tank is already embedded in some。Freeist。

 right？So what must we do？嗯。But to removed that one from the list because it was in the list of things that were studies for or something like that。

Now' going to be a part of our big chunk care incentive in the list of size。

그게 different privilege of。So we remove it from the list。

 which means said we move this point into the front over here and that point is front there。

Just look for only。Re really。And then we take the head of the list that we need to go to and make that point to our new big consolidated chunk。

And the lead point on to those previously to head there and make that one point backward。嗯。

And if we have the case where I think are behind us， again。

 we own link here on the right hand side and we add a this， and if it's on both sides sides here。

 we may have to unlink each other them， but to unlink the tras ahead of us， and that success to us。

And then after pro。We created this megat over here。嗯，对啊。こて。S。小粉啊。

Your effect implement is a perfectly good implementation of mal。Scool there。

Pably like 20 minutes cents front。So excellent implementation patients of。Mafeal。

 they're totally different， but the most common ones are something like Doley glipy。

 which is what use some limbs。In your libraries when you call Malc。

 pay implementation is so we use and that's the one we're going to talk about。

There's something called， I don't know that pronounced this， not obscenely， PhHK， we'll say。

 which is used by PhD and Mac， and so some others， there's a tree best used for solars and irrics。

 which are often systems that I'm sure。You have never heard of unless you've logged on one of those department machines。

Its kind of like locking onto the museum is a really， really old death。

Bothld School of operating systems。And then it's the RTLP。

 which is pretty similar to the Linux one that has a few more thousand whistles。

And that's what we does， and so we're going to focus on first one。

 but all the idea to buy equally elsewhere。So。In Darley's Gipsy。

 it's almost exactly what we described except instead of having a header。Somrry。

 it's under having a fluer， we kind of view it as a part of the header。

 so the first thing in the chunk。It's the size of the previous guy。And then that's。

 so it actually looks the same in memory， it's just a question what do you call the beginning of the chart？

SeeAnd there's another big here that they says， did I actually get this term by calling M。

 which is a part of？欢迎第二K。そのたで thank。That exactly。And when things are in use。

 we just don't have the next in the。好，好。Good。So let's look at the actual implementation。

Readaider for this。So this is just copy pastes from the actual code， so you're looking at system。

What's going to happen there's some purple code here， some purple in the source。有啊，咁。啊。

The problem code here is they're trying to deal the things that are going backwards。

 so it's trying to see， hey， the thing that was before me， this is't part of read。

 was that what for you or not， this is checking was the previous one in use？If not， it's free。

 and I'm going to try to figure out how big it was by living at previous eyes。😔。

I'm going to find the chunk so have a little macroical chunk that offset but just looking at the previous item just。

Going past the security side， and then I add that to my size because now it becomes bigger。

And then there's some stuff we don't have to care about here that the last remainder with what we call un was open hearing。

My room or something hear red color。And then we do the same time we before forward work to see is the next one in the use。

 if it is， we add that to our Mega chunk size lab called SE， lesser manner don't care about。

 otherwise we can unlink the next chunk from its free list。And then we set the head。

then everything gets said there with no say that' like， well I have a chunk and it's not in use。

And the previous one。Yeah， so we put here， we saidthe the previous one is in use because we know that it has to have been use。

 otherwise would' have two three ones in a row。And then the previous size is going to be harshed with just putting the head around。

And this is the。This is the actual mutation knowledge。

 so you could kind of look at it and move through it and see that you kind of understand what's funny。

Let's look at the macro company。同样ly it takes an。Backer puner for puner， and it just says， hey。

To remove something from the list， remember I went through。To follow。How to remove from my double Li？

You have a tank I'm the tank right here。Okay and I'm removing myself from the list so。

I have a backward pointer， and I have a forward pointer。

So after going to move to this cover here and tell its score point point to mining。Forward。

So then I do same to go forward and then tell that backward pointers instead of pointing to me to point to my backward。

The hormone point is back one is not ours， back points is2 and so on。俾食水。

've shown me this now in excruci in detail， why。Yes we are going to messsses up。Soで。

That you have program。We just looked before it in a stack。

You have insecure functions like Str off or something， so the interiors might be something like this。

 there's a check on P。It's only size 24 and somebody coffee stuff over something that's too big。嗯。

Now， let's think about this design of Mars。Well we created this mallic。We weren't thinking about。

Security at all。Should we have。Is there anything that's unsafe？なとや。

So all of the stuff that you're storing。that still there。嗯。加了。

maybe read something you're not supposed to。But is there anything more than that。

We're kind of we have data now intermixed with。Boootkeeping information with our control data， right。

 it's not a return address， so it's nothing just as blatant as that。

But theres stuff in there that is actually。Theyre useful what specifically can we do？

In this circumstance。It seem like their new lots are free when they're not。What would that be useful？

It's allocating new memories for a buffer， but reality reality your' upr。

That's a very good point this is actually called a use after free vulnerability so sometimes you can trick a program into thinking something that's previously to free。

 so now two parts of the program are allocating the same chunk。

Usually one of them is under your control and the other one is just under somebody else's control。

 and that can mean that you can kind of camoufl what's in that buffer。

But there's something a little bit more near to work here。

A return address on the stack is freedom is like a pointer， right。

 it points to where we want to resume execution。We also have some pointers here， don't we？

What are those planners。So forward and backward punch。So imagine that somebody cost now free of P。

 or can also analogously have a similar situation where somebody calls3 of Q where  Q is a successive chunk。

好的。Whats happening， suppose this is our what we' called Ma， this is the check that we werere given。

 there's some header here and then there's the data and there's 24 bytes of data。

And I now overrate more than 20 pertes data， what damage can I do？嗯 your thigh。What would that do。

Whos specifically uses size right now？There's still in the stream copy over here。

 but then later it's going to across street。So three of P is going to try to like， hey。

 is the next chunk？So okay。How doesn't check that？いとに。Mir。Some part of the size。我问钱。

I' try to see if it's in use or not。啊系。I controlled this。So I'm going say that， well， actually。

 it's not in here。ちとか出して。喂。原来低嚟。开zy。Rightい。This is interesting。Because if something is。

Not immune use if it's free， and I'm free this one here that I want to create one big megach and want to create in one big megach。

I expect this free chunk here to have one in it。Where is the drink。

This is going to be two point here， which is the what free list does this thing cue here belong to them？

Except during my string coffee， I overroose that too。

 in fact maybe there weren't any appointments at the beginning， but now there are。系。うん。the about跟啦。

Okay， so here's my big。攞个嘢啊，系。This is what I'm barping into the program。Okay， and so here's data。

And I can pretend the second block is already free。And if instead。

 if this whole thing was about free queue。I could also。

Well we're at this pre a and pretend that P was free。So what if I put something like this？我都到。

For and size I just put in some number like this， well I'm going to put in a number like this。

 why it just like。There are 24。Well three， is going to look at this。Sizes and by3 of P。

 I'm going to look at this size of。And it's going to try to add to its current point or that size。

And能。It's going to look at that as being。那我。Yeah，s minus-4。And in fact。

 it doesn't much matter what is here， except the aI has to be。嗯 set。

We just want this not to be allocated， and the reason we've put F series instead there zeros is because probably content zeros。

So just put whatever you and if there are checks inside maloc of。

Seeing like is something plus the size of the other one is that still a valid address。

 instead of that segmentation faulting， which is putting random stuff in here。

 this is pretty guaranteed to be safe space because it points to isn this。Whatever。But crucially。

 we're putting zero into the end。We been paid this thing。It's free。

 which brings you have a next pointer and a proof pointer。And now we' think a little bit hard。

 we put't say a next purple。Remember how we were dealing with next rep， we were calling this unlea。

I think share my heart。The钟。对见。あごいます。Oh we've been in there， thank you too， next President。

We were put in there we're trying to half this program remember we just had an overflow we found this awesome thing like our hardest pounding。

 we're like oh we were attacking the thing with our break to threads。

 we've overwritten the data we' already written all this stuff we put in a fake allocated fit over here who says that this thing here is free even though it never was doesn't matter what it is but we say that there's an fake excellent and fake pointer so want to assume control of this program right we'd like to actually good shelter we don't have any return system over right but we do have this next what could we do。

Yeah， so we could put it somewhere。And pretendtend that's a part of our nuclearcle。Some。

 this is definitely。Useful because we're writing something into memory at the locations of our control。

We control exactly what this locations are， this going right。Thiss a part of the outline， right？

I can't be un。So figure out what it is， right？Or if we want to do the free Q thing here。

 then we're setting this block up here to be the previously。The one that's agree。

So let's look at the unlinked macro sector here， so we have next and and look at the color coding here。

Purple and green。Reasingly mass， right？So we're going to take this pointer。

 this is our forward pointer， this is the next。And we're going to。

So we're going to get a copy of what。PBK， so Bk now becomes just PE。Or it becomes that。

Now we're going to do this thing here forward。If we follow the forward pointer。

 we want its backward pointer to become。This valley。开さ。This is the fact that the happening here。

 if we look at the state assemblyly under。The unlinked macro we doing this it's going to say I look at next here。

And I add 12 to it， which is the fact that I like this next F over again。

So follow that one and then write into it the value of。Next speaking。Which is just。

This is not a background or our pre address。And here we take the program address， we add to it。

Depend the right address within the search。I going think that qua。So what could we possibly do it？

お前たらな。Yeah。这就是这了。When you go home， please make this awesome when you look at it and're like， oh yeah。

 that's crazy it's like， oh， I'll be treadm even I fall off， right？

So this is't actually exploit against it so whatever we were doing here what we can do in here is that we can put in a think next point there which is this the point we want to overwride which could be。

The actors have a return of this。Right， so I was die。And then what do we want to s into it。

 well we just put in the fake。Aver's just the a of our shelter，'s。

So we kind of linked in like this obscure our shelter just linked into our return address it's all kind of really morphy。

 but really if you just look at the memory addresses we're doing here。

 other things that take this in the green here， the location of where I have a return address and it actually is 12 bytes before I have that。

 that now contains the address of my shelter。Just that line does everything we need。

Now what's peculiar here is that then also we have eight bytes from where。My short code begins。系 do。

The return。That's a little bit awkward。Let me draw this just just so it's bigger， all？Memory here。

 somewhere。Okay， and let's say that this is the stack right。

 so on the stack we have all the stuff we have buffers and all them at some point we have here。

 let's say at Ebuine we have a say PIP， we have some other stuff right？

And let's say that I know the address of it， this is OX。This is like some some stuff here。

This is Orx。At0 C。And this is on c。さんい。你这会儿不变了。嗯，你问。So this is some memory。

And then some else memory we have。好 friends。o x nine zero nine zero nine zero。B b one f。嗯。S Sheko。

Let's see that this 90 address over here， this is an address OIX。啊诶。嗯ello。いエ点。没有。

What do I do with this macro？What is FD here so I'll put it in the next pointer here and that's going to be one of these addresses and the pre address is going to be the other one and whichs one to switch。

佢 what would happen。It doesn't matter， it's penicsymmetric， right？So I'll just put one on the other。

 so tell me an address。と？Of the two that are written on the board， take one。Thank you。De。

And then here。Okay， was it F0？C。He%。Okay and now let's look at what the macro does。

 so the macrono says。At address。诶诶诶。Good plus。Well。Just to make it here， let let make it that。

 that's when you need D0。Everything think works a little bit better for us sir。

Plus 12 becomes the address。But what microphone is。F0 c8。Okay， so what do we do。

 what happens the memory here？弄 the高。哦。I found them border of job。Control。What happens？

Tell me what this is the first thing that have would say。So I write one to where。这个是这。

Where do I right to。咁。I'm writing to this address here plus 12。

So 2ifieds from where this started here。Heres2 by4 and zero here。

 all of a sudden I write four characters and the characters that I write are what F。At zero。私理。

This is。This is terrible， right， I just overrodes mynbs slapb。

So monoop that is going to execute in 99 and then it's going to get some addresses is's going to crash。

That's bad。But at least on a redeeing note。We also have this right that happens。Oh exactly。

The other address F0 C。Plus 8。It comes what？The a zero and what does look like in the picture。

That means that I think not this stuff over here。😔，But eight bytes from it， so here is zero。

 who's four to eight， tied over at this part here。So I put in an address that was eight bys before where I wanted to go。

Right？So this becomes now F F D EA0， which is zero， right？If this was the only thing that happened。

 this makes us really happy right， this would just solve our problems and all our work will be done right but hack all the money with retire but this thing here is。

Terrible， it killed our shelter somehow。Any remedy that we could have？How did we fix this。

 can we still make Duke？Somebody just dumped this here onto our Sheco like a four orified address。

Could like the before that address， you have a jump instruction to go a couple bites Oh I like the so instead of having 99 you we could just have like an EB which just jumped near。

16 or whatever。Right， that execute， execute， execute， execute a， tele。喂。So in fact。

 our sled is probably going to be closer to being like e， E， EbitT1 or something like that， right？

And then we have to be careful to have some oxid here so we don't jump into the middle of our shelter。

 so have some cushion， makes sense。Coolhu。Look at the exploit， what do you notice？哈哈哈。😊。

Here's our shellcut and it hasn't you'd be 12 here。And here's just a return address。

 and here's a pointed to over at the location minus- 12 because of this stuff here we had to move。

Backers a little bit。Does this make sense？Any questions about this， I was going to show you a that。

 but I have two more minutes。I would also talk myself for two minutes。课文。

And quality TF here is that because of the jump that we have in here。

 which we already did Now this can also come up when you're calling double free。

So if you want to protect against this。第は。Make sure that when you freeze something。

 you set it to norm and make sure nobody else is using it。There was a bug like this in Zalib。

 which is the thing of the compressor stuff。Everybody uses this？

So that means that the path like the mars rover。Its susceptible to exploitate。

 please don't hack to much over you would be the worst person in history you know you can't access as much over on last size but you know because somebody hacked them in put like a website at theha have to over not right？

诶。Yeah， the language are often， I'm sure the the structuress are only called ws。

And so the summary of what we do today is that there's lots of vulnerabilities that they not。

That are of the nature where you're modify this the heat。

 this is very common today in these types of books。

Most of the Internets blur on at police that come out every day and involve some sort of heat magic like this。

Staticbacter hospital be blooded， they're not very common。

 I you explain how mal it works but I know how all it works okay and it can be triggered by things like double face and even by the frame point ro end that we talked about before because now you may be calling free of。

A different address。 And so it could be something。Any questions before we close？

We'll turn over at demo one next time let out。Suspect that would be helpful。So okay。

 so office hours what did I say， 215 to3 or？Second。



![](img/2d192abcb7cd965a14bf41b58b5fd80b_7.png)

I hear different numbers。I'll just confirm this myself。 It's at 330 to 415 yeah。In my office， okay。

 so if you want to ask office hours otherwise the way sit's due tonight at midnight， and good luck。

