# 【全集】埃默里大学-黑客课程-计算机安全与漏洞利用-中英字幕-p12-Lecture-12---堆溢出实例-格式化字符串漏洞利用--BV17YQmBoEG9_p12-

Okay， so when we start just quick announcement， so next homework should be up soon。

 I know we're heading into fall break。Which means that you does get to。进来。开咗个闭。对。

Look at the beauty of all the stuff you learned so in all your courses。Like oh。

 youre like halfway of being a hacker， you're a hack， so eventually be a hacker。So。The next one is。

ItCom work quite a bit， both lab has four components。People were thought， oh my God， you pay success。

says pain。So name。Why is name painful， this lab。😊，Okay。

 well have jewelry lab here and it includes joyful things like formal stringerlets。

 I what they they'll have return orientationiented programming。

So other listful activities like keep overflows。诶。Pturn to lips。I it like question。

So similar to last homework in terms of a number of things you need to do。

 a variety of different techniques that needs to employ， slightly more attempt to do so。诶。

Start early， you've now become， youve now start to trust when I say。I absolutely agree， right？

Is that everything okay？That's it so because of fall break。

 there's going to be a class on Monday that will resume on Wednesday。

 so youll have a whole week to ponder everything you said today。要 have啊。Some reaction to this。Oh。

 you're just like， a， Mondays。嗯。就是这个。So said for Wednesday， yeah， I know week to。

 so we get built back here。talk about jury left。

![](img/9cda435fb363f05440a0d2a4162703cb_1.png)

嗯。Nothing I wanted to do was to write a key or for you guys， which I'm not done here apparently。

Plic building。呃。<|OTHER|>So my question to myself here is， do I want to， no that's not in？十ワツで十ワサツ。

Here we go， do we want to start off by writing a he more home into learning newsletter？

just to kind of put this into the fairest possible perspective。

 I haven't done this for a while so I'm going to be hitting walls here but maybe similar to the walls that you might be hitting。

I've done this for like half a year or something。RightMaybe a year。

 so I'm just going to kind of speak out loud about the things that I'm thinking。

And you can have a zone out and like clean your。Nils or do whatever you do or go online。

 which is true for most of the people in the back there or what's what I'm doing。

 which is going to be not so dissimilar from the process that you will have to go through it's up to you duplicate I wanted to restart the session。

This session is today to start。Go。Why is it that。Screen when it's next。Does teach up about screen？

I didn't mention at one point。Just to mention a second point。

This means that I can log out and come in from a different computer， different network。

 and I'm back into。The environment that had before？So。Stack will not have shifted。

 things will not have changed the environment available， which be the same， extremely convenient。

 you can even have something funny， which I can show you here。



![](img/9cda435fb363f05440a0d2a4162703cb_3.png)

![](img/9cda435fb363f05440a0d2a4162703cb_4.png)

Which is that I don' know kind of duplicate the session。I go in here。And up bit la la la la。

 now I'm going to do a screen minus x31，55， hello。啊哈呵。😊，See what's happening so you could in fact。

 join someone else' the screen， it's kind of fun。呃。I'm sure if found'm Hillary， never in mind， Okay。

 here we are。So I'm his director here called HeEAP。

 which mysteriously seems to have a program called Heap doti， now what is Heap dotsi？It seems to be。

Some sort of a though thanks for to talk a look before this like a never line over here。

And there's a copy argument over here， copy argument seems to be suspiciously similar to things we' seen before。

Right right，'s copying stuff out black。So。This is a buffer that has been allocate。

But I think not when using the in Ma using。A special implementation of knowledge is also in this program that you also to given the faculty you three or four different versions of knowledge。

Different kinds of properties， wonder which， at least is going to be exploitable。We can get the two。

one of them I think。And there's some sort of buffer over that's going on here in this copy argument。

In fact。I get to do。I get the overflow buff here and there's some other thing called Buff2 that has been allocated here of 64。

And Buff gets freed later。You guys remember what we were doing last time？Like how this all work。

 like why is free a bad thing to do here if once there's an overflow what bad things will happen right？

Because optimist out， you have to a thought again。The compiler doesn't actually know that M3 is subpha in particularly significance。

 it doesn't understand this in antisate because it's not a built in all function。

 so it will actually execute it because it doesn't know what it does。

But because there's a global allocation of member resources。

 three here is actually important because it does change the state of all things are。

 so three will not be ultimate that here。But what benefits will happen is the things that are in this argument over here are too big。

Greater than Hol。Yes， I。哦。So if it's barely in 128， why are we overriding？But two， yeah。

 but there's something in between， right？There were some of the control things。

 what like the end and start of yeah， there's like this footer and the header and all stuff。

 this is coming back to you。It's been two days right we have this。

There's chunk over here and the way the chunks are laid out is that you have the kind of pre size and there's this bit here that we want to。

F blue width and then there's the size， another 32 bits， and there's look here。

And then there're stuffing。So it seems that we're overiding things here from F。

And there's this buffer tube over there that's allocated。

And it's probably going to look something like this， there's going to be a continuum of fives。

 but here there's going to be a bus。Look at right here。

 there's going to be some system data and then there's going to be bus。包括这么还。He said。

 we get to override in this direction。What diamond are we planning to do？Tell me how to export。

If you right。All right， so this stuff here is the size and the curve size， so where do I jump。

 what is jumping？What is the address？A is just a bit that says whether or not it's allocated。

It's free or not， so we could affect that。So what do we want to affect it so right now probably allocated here is going to be one。

Pretainending to this time there， there's also going to be one。So to the next， both， nobody to。

And now there's a call to free， so I'm3。Is going to。Look at this term here。

And it's going to and it's going to see that it's in fact。

 allocated by looking at its header over here， right？Because I had her。

It's actually a header right here， allocated here is going to be one and it's going to see the size。

嗯。Here's theulnerability， What's that thing saying？使だ。For me the sensor。

 so is it using this size here for anything， let's call this here， this is kind of floater size here。

And here's the。It's called actually crowdsize for this firm。It pertains to。

And then there's a thing called size here， which pers above two。And I can make it whatever I want。

 I could make a negative something like that， but how is it going to get used？Most importantly。

 what are' we trying to accomplish later， right， we're trying to pretend that this term here is。

Legage delivery all lot。嗯。What are you trying to do with this buffer area？う。我们。

It's the thing that you will be in a few days。系。嗯。嗯明佢。ItSo in a beautiful place working on to that。

Do this lab。Ps jo up in this， fine okay。We want it to be free right。

 so how do I make this free or look like it's free？What are one of these figures？喂对头你。

Okay and then let's work on the why， you go right to bed。3 into zero。ok。は。

So there's been a student company that has already to change this to zero。

 and now we're calling free on this check over here， what will free do？I think was so inspiring。

 right？Yeah。Any that's buffer and when it gets the negative。skip over it。

 otherwise it's not going a holiday。It's going to look and see like， hey。

 there's a free bus over here and oh， there's another one adjacent to it， but it's also free。

Let's make them thread。😔，かまし。I they're adjacent in space， right？喂。How do we call it this？是。好，到。

So where are they going to keyboard？嗯。So there's coalists that's going to happen in coal。到 right。

And the source thought exactly how this works is in there we can actually look at it if you want。

 some poor students who are now free。嗯。Implemented a memory allocator here。 Where's the thing， B lip。

Does it's called purple？就。There's a heap list， free list， extend free。 This are。

 this is actually the the artifact of some students who have to。Pastakingly。Killing my computer。あござ。

嗯はは。I hate pocket love so much。 When don't we commit it to。Okay， let's go to this here，Or all。fine。

So it has some information about what's contained in here， pad， header， footer， header， and a， prep。

 all sorts of stuff in here that's in the heat structure so you can look at this。Implementation。

 so this is the initialization， something about what needs to be what free list need to be maintained。

 Here's what happens when you call malloc， check for the size and so forth。So in of course。

 at my old university， this is what they had to implement。 and then they had to had to hack this。

 which is kind of fun。 So obviously， this is actually kind of tricky to implement。

 So they have all sorts of things like this。 Check make sure it's still alive。 Everything is correct。

 They can make a lot of things， but。You may have to look at this pretty closely as you're making export split because right now we're following some logic to figure out what is the previous chunk。

 what is the next chunk kind of like what we're doing in the slide last time and then you're putting in here the header and the footr checking things。

Bla bhla， right， Real you don't have to do。Extend heap， This is to make things bigger。Place。

 this is to。Put in a new block when you mall it。Find the next three coalesce。

 this is what we look for。Get outlook。F。Fliter pointer of previous block of BPP。

We're given a frame here， Go， and this is supposed to tell us how many filess frame？

How many things for the next next one？诶系家。It actually。

You're expecting look that these un positive numbers， is there a positive size that comes？

In which case， if it's both allocated， we arens doing it， case number one right？Or if is。

One of them is not out an extra where its coalescing， which is exactly the situation we're in not。

We we look at the size。Of the header of the next block。So this go over here。

And that's the size of the day and we look at we just the next pointer over here by looking at the powerbone size and we get the pointer to that now we're going to be putting there。

In our header punch or foot punch are pack。The aggregated size， if we added the size plus equals。

 and then we do something with the。ないてって。And that's where the weird things happen， right？

So remember that if we think something is free， we expect it to be。Everything is a teacher really。

Yeah。Okay，This is the next。you the Red andmore？Okay。Thisus is mind nightmare。诉讼请求。

There is some X pointer， there's some prayer pointer right。

 and then we're going to try to un link that from the list so we're going to try to follow the next pointer and put its press pointer into the well previously data there and vice versa。

 right， you remember this was a weird pride。Given this information。

We're not going to try to write and exploit。So。Tell me what to do。I have this thing here called。

 I have something here called Heap。And it takes an argument and lookve added all sorts of debugging information。

 it tells me things like I think the previous fund is here and it's this size and I'm trying to call this it's very useful information that Malck doesn't normally tell you that be very useful for your homework actually。

So。Let's see I'm putting two chunks here。'm sorryrry。

 I just need one so I' taken one argument and that's what's copied and that's what's put into the buff。

 so how long does my argument have to be here for something interesting to be happening？啊。每个走。

What do I do from minus see plane AX 128？嗯。Well， it could be， let's have a look。

 this as copy argument。Now where are we doing things here？Move 80 to ESP。

 that's some sort of assisted atromal， and here's a string copy thing。Where is our。Fer。

What on earth is that？Oh。O。Very extreme coffee run。the red。嗯，对。4 BX is being。This is to。

Quick look at this one over here。 FFFFD or C。那s D to就这。Okay， that's a frame pointer。

 so that's not useful。So second winter and then here should be our arguments， right？嗯。Where sister。

Okay， let me run this with something that's easier to find here， run。We're not in string copy。

 and I should be able to next that。And where am I now， oh， I see， I'm not even in the program yet。

Okay， that would be why。Okay， I'm in copy argument now， great。Okay， so somewhere on my stack。

 namely here， T 7， a 4。 I have a whole bunch of as。 and this is about to get copied to。

Some place on the heap。And I think I'm even given this information as a print out here。

 Let's just continue here。 Here we go。Oh， it exited。Breg M M3。Go run again。Continue， continue M in3。

 So now we should be able to find where this thing lives on the heap。And it's right here。

 this is what things look like on the heat right now。都到の。我经。こやさでし。How he given to me as an argument？

And it prints it out。 it's upward there。 So I can find where it is。

 let me see if I can find something more like head information so we can just get a better sense for what's going on。

 here we have the number 21。不过。They湾。What is the size of that。他。3 three。At least 128， right， because。

Okay。So we know that there's a path sign as a size。Right。

Let's just make sure that's true by looking at the implementation of the。Yeah， that's should be on。

Something that tell us you exactly what it is。Get so get is it's allocated if the bid is set。

 so it's figure if it's not set。And let's have a look at header pointer is here and link okay。

So it's next and then product。 So we've written that correctly。 And where is the。The size thing here。

Haerpointer， photopointer。Yeah， okay。 so it's。Pri size and size the way it's data it's actually not like this。

 there's actually a folder specific thing， but that's fine。 it looks the same way。

 So if we look at the heap that we had here。This thing here。

It's the size and it also has a one bit set there， the one。For the A1。

 which says that it's allocated。嗯。So the science must be。Under 60， said a。Okay， that's exactly right。

It must be。Ox a0， which is。Al， is there around 60，10 times 60。the chart that we asked for？

Ofite hundred twenty eight。件もおしえさです。So now let's again， let's try to trigger an awful again。

We're going to try 160。So far nothing interesting， right？

Why is there nothing interesting happening with that？都回。Yeah。

 so what's the next thing I should be adding here？Next thing I should be overwriting right now is the size of my current chunk。

And then the size of the next chunk。 And that's the one I wanted to make。Not allocated， right？

So it doesn't quite matter what I put in here， I'm just going to put in here some number that's going to be fine。

FC， F， F FF to something that's big enough and something that I can write。

 so that's the prep size and then I want the size for the next one。To have the allocated bit。こなって。

Yeah， but Im I'm going to put any size here because it doesn't matter just as long as the least significant bit is not set。

And I'm just going to start to see what happens here。

 and I'm going to add some ABCD stuff here just for。Good， good effort。Oh， wow， that was effective。

What happened。We put in here a bunch of A's， and we put in our extra stuff here。

 and yet nothing really。Happened。Arguments 17 and6。Instead it was a land here1 36。嗯。

Why is this the case A the。Let's make this D Oh yeah， it's because I mess this are on the Wi B Fc。嗯嗯。

So it seems that we're not actually hitting。What we wanted。

 so let's have another look at what things look like here。To did behave。Run。

 and then let's just run it with these arguments over here。

And then I'm going to just break at MMm3 and just have a look at what things look like。

So64 printerer。You say。Prety uninterest， right？这有。Let's see if we can trigger any overflow here。

And this is something that we kind of this is why we're called hackers， right？Because we do rightきた。

And that wasn't good enough。 Let's put a character that doesn't have any。Bet。Oh。

Can anybody explain what this happened， why I triggered an overflow？When I put in。This O X 40。

And that's when I put in a 41。对。Good it。One， yeah。So somewhere I overwrote。

A pre pointer or another pointer here。 I look at what it's trying to do。

 It's trying to follow a pre pointer off Ox 40， which is。This stuff over here， sorry。

 this stuff over here。So it's almost we miscalculated entirely， so we missed it。

So let's see if we can do a better job here。Let's make this Fc here。

Let's see if we're can find exactly。How long this is supposed to be，160 wasn't enough。

Well maybe this way， Oh okay。end。Maybe a is smaller after all。36。做 the包。

So we're kind of just doing like binaryary shorts here， so it's here。嗯。This is right。

That's not right。嗯。Anybody noticeds anything useful happening here？そ見ってるあカてとか。It seems that the size。

 the prepoint which were in a completely different location， oh。

 it must be because when we come to 160， that's including the header itself。

In of science11 off 152 over here。还有。I Philip the bufferer。

 and then I have a process and then the next test， but both of them I have allocated a bit un。

 doesn't matter from the personal one， but the second one is important。

 and then I had here ABCD ABCD， and Luke what I' was trying to do。え。This is like。たこ待ってるよな。Yeah。

It's so cool。It's because it's adding four to it， remember from before。

 it's looking at the next point there and then it wants to write。

 the next thing you remember there's like plus8 to plus 12， and this case here is plus four plus8。

 it seems like in this implementation。So if I wanted to overwride。

 let's say I wanted to change my EIP to go to Neverland， right？Then what two things do need to know？

Sさされた。 what things work。The address never land， but there' never。And the board open。

Whatever you have。いで。Well。I need to change the control flow somehow'， so I need to override。当。

Turn address for instance something that's going to become part of the control。

 whether it's a function planer or if it's a return address so when I find the address of a return address well I have a court dump right here。

So， that's very useful。Cos sorry I get this one， so it's heap core 20，575。

 and I can hear this as where is Neverland。I guys want to remember this one with me and then also。

 where is EPP？So here's an address of a return address， this one plus4。So， here is。Thetel address。

right， here is the return address。And。Here is never。Now， is this going to work suppose that I。

Most of I succeed that I do my kind of override。So we're doing people right。

Like unlink one way and then I' also unlink the other way will that work if I put in these two addresses over here why or why not？

I'm fine to override。Thanks here， this is the staff。What is this？包有扣。This is not a right second。

The way that I'm doing Heb first。Because there's this double right that happens。

 you you right to un link to the right and then you unm to your previous lecture one。

 definitely the right to both of these apple。So this is actually a knocking work。

 we're not going to be able to put and network one， but instead let's just throw on a shell cook。

So let's inject some shell code in here。What do I do， How do I inject out them。

 Where should I put it。AndI could put it in buffer， so they would be on the heap somewhere。

 I could put in an environment。I get do whatever， right。If I put it on the heap， then。

As they change things in terms of size， it may jump around the little bit。

 depending in the heat or sort on the environment， we know exactly。

we're not facing any protections or anything like that， so we're good。In fact。

 I just want to double check this， yep it's executable stack。And I want to find some shallow coats。

 let's see if I have some shallow codes just lying around。Oh， look。Soer。That。Okay。

 that's not a very useful shotcon。Cat labs。Export。Okay， here's some jump。Okay。So export。

 let's call it an egg， an egg。Was the She cook。I write my own material。 Does it show。嗯。

It just as a Pon， Python。同し。Paint this one here times 4000。And then I also want to print。小镇。

This is my egg。嗯。YeahOkay， I have exports here， let's see， oops。

Export have a giant pack over here perfect。 And notice what I did for anobbslet。

 What did I do for an obpslet。规话。关呢个事件。ここれ。So that I'll know than hit an up and that I'm not that there's some random other things I'm incorporate it also means that I can see whether the shelter this is fine。

 and also I can figure out what happens with。Right。

That happens that kills our shell normal lifetime time。But like wherever your sub is。

 four or eight ps of lift up， there's going to be this address。

So you overre and you could have to jump over the district。收不是嘅是不是。2外。

This was on the slides for the paper。So we have the egg over here， and let's run everything again。

Here's our stuff in Se faults。 Let's get the core， heap， core dot。S， seven， Okay， so he。

 of course seven。Let's find our shell codes which over here in the stack。Oh， look where。 Okay。

 let's go。Here's a jo。And then we also want to know a return address， Okay。

 so that's easy you can just look at a frame there。Tell me the address of some return address。う。

Remembers basic。So it's for recognition because a frame pointer always punch it on the frame pointer。

有没是 very point。And here is you finger there the episode of those four plus the simple。Good， okay。

So that means that we have this one here is the cell code address。

And then we have our return addresses here。And it's we need to add C to do this well。

That was pretty wrong。So let's make that happen。 So what do we need to write now？嗯。

This is completely justatiical with the of advice that people are not really following what I'm doing。

ItSome of you definitely are， but I don't know that everybody is， so if you are not。

 please ask questions。Because we're going to building on and on on。这。Where it感东し。

But youject the square what we're trying to do， we don' to half this paragraph feet right。

And we have one argument we can put into and this argument that going make really long。

 it's going to overwrite our key and our key passes we layout where we have the sizes that we're trying to manipulate if to manipulate the sizes correctly by setting the red pit。

The he thinks that there's two pointers in place next and present a part of its control information about what things are free。

's part of the free list compared to the last time。If we put in weird address on of the free list。

When it turns to unlink this track over here from the freelies。

 itll right will each of the two addressess be specify。

So if we put these two addresseses' something completely ro。B is halfway right。10 the night。ぱそですね。

The only thing in the count being is that this like at an offset。

 it's like you take one mattress and you add four to it and you write the old one into it and then you add eight to on to the previous。

That's where we' are right now， so if we figure out everything that we need。

We have overridden and charm because it's completed before， we've set up the sizes。

 we've set the bits， set is spot allocated， and we finally have this ABCD。So I was true to。

 there's like four fights over here， that were the two addressesdsses that the keep allocators thought were the frees。

 unless we were craft last time。we've even injected of giant nobs that。Th3。

And the shell code into the environment where it is， to know where this an atmosphere returnation。

 we're almost there。What do me drive back。So you and then put the address。Yeah。

 so we had one address over here and one address over there that's like if I just run this。

 it's going to try to write a to address B platform。So what should I instead of A and B。

 what should I write？お大。お願いします。Yeah， something like that right， so what do I right？嗰啲有水。

I've been an export of or something， so it's in the environment every further I to I to be this environmental miist by eggshe。

400 banks。We have an address for the environment that you have Yes at the bottom of your stack。

Only found we had found that and that's when we were looking here before here like we went through this and we just like we just scanned the stack until we saw like this giant trove here of CC。

And we can pick any of these adverives， right？Where is the nuclear assets demand export？Yes。😊。

I think that that be。I'。The expert command looked like this explore。Next word， just put an called Ek。

 and it's the output of this program， this program is just printing being fourclo speciess。

 and then the Stan out program。So far to？I got the return address by opening up a core file。

Of he crashing when it was trying to do that right over there。And I just looked at， okay。

 we're trying to put something in there， suppose we passed this test。Well。

 our current frame pointer is going to contain。Like it's going to contain。An address。

A point a frameer is going to point to another frameer。

And next door our going to be a return events that we haven't yet returned to。So in fact。

 our three points are plus four。These valid return that if we override。

 it's going to become we could in fact， keep going and we say like， well。

 instead of looking at this one， let's look at this frame point over here， FFFF， C574。

Here's another in fact， that's what GDPDB is doing when we have where yeah here's coal and's name thats what it's doing here coales。

Tracking the the big。嗯。So we have found an address of that it is。This one there is four bytes more。

When you did the size as part of here， when you were over buffer， why was it a random？Why think have。

I can put whatever there because the way the memory allator works is that it doesn' really all it does with the size is that it just adds it up。

 and that becomes the new size of the curve。It doesn't actually follow it。😔。

The sizes that we've already indicated。Right， because。

The size that is over here is of a chunk that we already know the size of because it's our chunk。

 and we got the sch from the header。And the science of the next tank over here。

 well it's not like we're trying to find the footer that buffer。

 we're just trying to find how big it is， so we just add these things up that if we however pick。

 this make sure that whatever number we come up with， if you try to follow the pointer。

 it's still within this region。Because it's the number of minus four， right？

It's just a nice number for that， and the only thing that was important with the number was7。

The least thing was pit was zero， in fact， when it wasn't set like that。

 I initially did the soil and had all this A's。We didn't trigger。都个。But to this aman collect。Axine。

 which had not the least thing with the。So everything started work。

That's probably the most frustrating thing but people are opposed just to the F right。So we're。

More questions about。How we got to where we are right now and let's see how we could get further。

So would have started to address this here for me。We were in the middle of changing AAA and Bbb。

And what we knew was that this is a Shecut address， and this is a return address of a return address。

我啦去。the。Sure， so right， it doesn't matter because it's symmetric， right？

It's going to write suppose these are address to A and P。

 it's going to try to write a to B plus4 and it's going to try to write B to a plus a so it doesn't quite matter so we can pick one。

So let's pick one。 So tell me what I right。2 C， D4， F， F， F F， and。You see C5， right。我。Yeah。

 so let's see what happens here exactly， right。Rather there nothing crash， Why nothing crash。

What did we do？There nothing here， though it did raw。😔，I didn't put in a space it kind of。Oh， okay。

 we must not have hit an actual。I'm going to put in here like an unrelated address specific crisises and it does crash。

So what am I trying to read， I'm trying to read。This address here。Into that address oh yeah。

 it's because my offices are off here so let's this figure which is here。So， the。

According to our note here。This is what we have。So what did we actually do？We wrote the number D42C。

 which is our。T put into。It's not our pretty kind friend。And we want a return address number。

 which is to lead use into our shelter。So what would it change to make this right？关那子。

What did we want to over？What is the only place to want us over it？It'sThe place of the return。

 which is at。To see here， right？We wrote to。That's plus four right direction over。

Things that just after through thes， which is a part of some stack from the nuclear territory tend no crafts。

So in order to compensate with this plus four thing。4，How do I do that all right？To aid exactly。

 so2 four from this number。嗯嗯。What does that know4 Oh the wrong one？

The the wrong one return of this is on C5。 Yeah， never mind to see。Two this one， two， eight。So say2。

8。Oh， what not happening What is happening right now， Where are right now。Were not enough that。

 that's why we put the CC in there because it gives us a unique indication that we're actually getting something that we control because nothing else will put in a trace trap。

は的 three。So how do I fix it， how do I make this all work now？Change it the 90s， right。

 so I'll go up here。She's my giant trademark export thing here。Pch is somewhere。嗯嗯。Okay。

 if you can't find stuff in your history。Good knows to this history grab。

And then I could just add exclamation point 66 to8。

 and it will get the line number or sister number 66 to8 and it's just kind of like，opop。Materialize。

 very nice。So here's our egg。 and we wanted to change it。 We want to change it from being C to being。

90， right。Is that going to be enough， so let's see what happens now？就这个。Like let me take hands。

 how many people think this will work， or just not work。I would think， okay， is this going to work？

ok。B would half the class。This is not going to work。Some people， okay。

 for the people who think it's not going to work， why do you think it's not going to work？

Because I'm asking。going together just people area on the background because。You reed that support。

I read did the but that overall the act2 dis as long there's two same the same it's exactly the same length and that's something that I am implicit to hear it's extremely careful about。

 but as you're running air splits you will run into those problems and you're like oh I got it and then you add fours to your input and I shifted your stack by eight bytes or something you're like throw you keep away。

You you recognize this though， this is why you think they so much probably sorry just a message。

So I'd be very careful to like not change any length of anything， so this is not always thank you。

There was one little pickup， remember we' were doing。

The wrote theres overr over photograph and then it did something else too， right？

We put the return address into our shelter just four parts away offset four。

 right so it means that we have this beautiful nuch set of four knoobbs that and some crap right and then put some knobs。

So our computer is not going to try to execute the。Op code for the return of expenses。

Go crash probably so I'm going to pred the crash。Illegal hardware instruction court mount。

 and you can be like， why， why， why， oh so close。 Okay， And you go to your core file。

 I know which corephy now core。's 16 something， okay heap。

 you do co fine and you're executing some complete garbage， you're like what， illegal instruction？

What are you trying to execute bad and it's just like complete nonsense， okay。

 and then after all this complete nonsense？Back to the beautiful， graceful。Its kind of like。

Totally tranqui。What is our remedy？Yeah job。Yes， because we have these， if we look at this。

 not in just the terms restrictions， but like。And8 B So like where we're executing， look。

 it's actually started over here。In fact， let's just look at PCc minus 30。

You see exactly what happened， right？Beautiful， beautiful， everything is like so symmetric in eyes。

And then it becomes this kind of kafkapherity right here。

 everything to expose bananas as this turn dress and all of a sudden gos and middle park。

We don't even have to jump eight。Itsuffice it worse to do jump。Or？Okay， so let's have1。

 let's do that So now we're going to add instead of having oh this oh that's the wrong one。

In our egg here， instead of just having a whole bunch of O 90， we're gonna need jumps。

If there's only somebody who remember of the output for a near jump。理。そ的。我嗯。What is say？帮我设店。打个话俾。

We can go through the 25。AndSome of saying E E89 E ate this call and it was like a four financial version。

EB yes。Why don't you guys know this？Okay， so EB is a near jump。

And then that specified from the end of the instruction， how many bikes on out。

 which would be in this case。Okay， so ever do this。うこ。What's wrong？あこいです。

Oh now I've shifted everything again。 all my offsets are going to be 2000 bytes away right。

 so instead I now have to。Yeah， 2000 right， is this going to work？

How many think people think this is going to work？Nobody believes this and。Okay。

 since you're also going and talking to work， why not。

 so if you jump and then it sounds you could jump for， what if you land？You land at port。

Is that a problem14， what you mean Le4 like when you go into your knot that wouldn't come in on oh instead of EV so because the address that we specified was even。

 okay right？And so we've maintained the parity throughout here， it's a very good point。I just kind。

Brush that away， but not running into that trouble， right？Does it make sense。Okay。

 so we have this what will be the problem right now？

So we're going to have like this leappro line line， somethinging forward forward forward。And then。关你。

爱音乐。我。I just because I don't exactly know which not I'm learning it。No， but it doesn't do anything。

 it's just popcorn right doing stuff before you your。You can't be doing whatever， it could be a。

 which is just increasing a register because you doesn't move it as long as see whatever code happens before your shotcut is not impeding you from actually running the shotcut。

Anything goes you can have a random sequence， in fact that's what people do today because guess what intrusion detection systems are trying to look for。

The bookss are nos and what you do if they use any different effect or a random variety。

You can use ABC， but this is increasing rental registers。そう。this will fail， and I want to know why。



![](img/9cda435fb363f05440a0d2a4162703cb_6.png)

Let's see how it tail。这这这种。뽀。Everything is awful。😔，我还很。I。ToC。

So here's the things that I don't think the issue was。

So let me let me just go back here and let's just make sure everything is still okay。

 So instead of having like EB04， I'm doing transits back to C just to see that I'm still actually triggering it overflows that haven't changed anything substantial。

T job again。I go back， and I try。You be again and around it and I'm ready to quit。What's道。照不用的看。不。

したんだかまては。What could possibly that？What doing 24。But then I don't get past my four final those。

But I don't know exactly where the address it I could try and find it out and be more accurate about it。

 you you had it and then you have to address it just before so have knowledge that consumer middle is the address that I've chose to be the point to return to。

And I don't know which one it is， I could tell to enumererate or。

 that's actually a few trick but that to try a actually writes like sequential numbers and then figure out where you land at and then the number determines your offset。

你多分。Let sense so if you go there and execute get instruction 0x67 or something， you know that you're。

Over67 phone。But let's say that we just don't have that liberty right now。What could be。

So let's think about what's happening， okay let's just look at how things would execute right now。

Let's see if I can connect GDP to this。嗯。It's going to be tricky to GDPD now。 But okay。

 let's just look at what it looks like。嗯。I'm going to put in here EBs over here。Okay。

 I'm going to do something else here。 I'm going to instead of the first EP over here。

I'm going to put in a CC。 What will we expect to happen right now？jump pad， those start。

We missed the beginning of Ra shelter， we were just like the shelter country really weren't jumped straight into it。

And interpreting whatever array is can to happen for instruction from the beginning， which is。喂。

We like saynos。that okay， so EB again， we've got back to our jump thing that's in here and I want to add a few knobs here。

 you say。And it's just post 9 name and how many do I need？所以。65。Four， four of them， okay。

 and then I have managed the in。Yes， I need to be careful not about alignment。

 I'm subtracting for it here。喂。Oh， yes。Buttter understand your math， get your math on， okay， good。

 right？So we're still okay， let's try this on。来。你点出。Wow， cool。

 I'm glad tove got this over with it only a few minutes。I said what form dreamss？Yes， about that。

3 slides。Yeah。嗯。Are you're ready for a very accelerated version of Fostreams and if you wants the more paste up version on the other recordings essay。

 they're good because then if you do the actual exercise for that。For the homework， thanks good。

 awesome。Let's。Get to it。

![](img/9cda435fb363f05440a0d2a4162703cb_8.png)

Pro so。Yeah， this just the alignment former assurance。

 remember you have print that and all this stuff and see you can print that， how does it work？

What does pretty good work， right？So print that you can actually put in an arbitrary number of arguments。

 you can say print at% D% 8% D， and when you keep specifying things you want to get printed， right？

没先。So we have a whole bunch of these types of functions。

 we have things like SiismO and Seprono or Ein printer。

 they're all part of a family that are called variable argument things。

And this support something formatcing。Now this is near and dear to my heart because this is the actual patient stuff here and something that I coed when I was a kid。

And so this became a really big thing， and so this is my claim to fame and when I can retire。

So here instance print that because they really heard this here you too。

So the question D is going to get interpreted， and' get forward to it。Tectctor。

 service sector tra is the food。This is the form string when it's a variable number arguments。

 whenever you see a percent sign it's going to see like， oh， this's an extra argument。

 I'm going to fetch it and I'm going to interpret it as a string because that's what the S is。

Or F means a floating point， and this means that it's going to have certain precision。

I have two before the decim and then four upon。It supports a whole bunch of different。

Types of variables。 So if I want to print my variable as a hebeimmal。

 I just put X the pointer put P which printed in a whole length。

I even have Pri S that's going to interpret the thing as a string。

 it's going to follow upon or the whole string，' person N。

 that's going to say take the argument that you have and write to it the number of bytes you currently output。

Which means for you to figure out online and things like that， how long your stream has been from。

什么是本？So's look at coat， if you look at this coat you'll see that like well。

 here's esin printf and it has the right size of the buffer so there's nothing funky going on right here。

 in fact it also makes sure that it's not terminated。So the first three lines of this company。

 there's no book。嗯。It's a and this looks so innocuous that a lot of programs actually just choose to do it because they're lazy。

 what is the problem？If your username is Imer， there's no problem。

If you user your name with Sped bid。嗯，我嗰边你。因月。Administister has been very clearical。Just try this un。

SO expects a form stream。And then the arguments the。

So it's an actually going to interpret this method as performance string。

 which means that if it convince the character。Percent， then's going to be like， oh。

 I see a percent if you're use them is percent P。This thing here is going to print。

Instead it should supposed to be a this， it supposed to be frequently on a string and that string is everything on in the buffer。

It tries to interpret stuff that you put into your mission。Does he make sense？

So what we do you try specify of B and you can create this up2 and then from random address。

Notice that didn't have any type of exception or anything like that because in C。

 we don't have those things right we any protection to tell you all this insufficient number of arguments to print them。

 happily it's just going to go and fetch the next argument， remember how hads arguments and C。Aデ。Its。

6， it's just going to keep going。This' just going to go into the hand stack frame and borrow stuff for as long as you love。

theャた。If you can read， this is an example of an information disclosure on of it and I remember when I found this first I was like the FP server that had this go to the STP server to do this and I was like there must be shown way of doing more than just reading stuff。

And then at the time around this， it actually wasn't possible。

 so this is all so just uned this line making a little something。

President everybody had this running， so this is like I gaveway into any if you type said exec and9 percent it would actually print out moreandum stuff。

A pointer。So I have a form string。소크학。Now， I've actually given you all the ingredients that need to be able to overcome this time。

その就有。好。We have all these ways of reading。From memory。What。没我。Right。嗯 thank you。啱啱。さは組み。

How do we write the memory， we have this special thing here， right？

P N which for myization was implemented later after I fund this like oh this will be helpful to hackers there's like right number of bias in the number of right so we use that of course it has serve no other purpose and to hackers in fact when this removed it。

So what does it do， it writes the number of biass that they currently printed out as an inputer so normally you use you're like。

 oh I'm printing a complex number here， I don't know how long my number is exactly and I want to know how long is by printing a then。

 it doesn't output anything thing， then if this shows the number of biass currently printed into some or any input。

Clive rise。For my value is they。SoNow this contains the number of fights output for the string。

Of course most usual。There's no we have a lot of redundant arguments。

 supposed to printing on a graph right and we have something like this。

 so we're going to print out the user of as ads so as as and it's like user user neighbor user it really boring。

So the implemented is something called。The dollar qualifier called perimeter direct access or direct perimeter axis。

 where you can say， couldn't get out the first argument and then the first argument and the second argument and run again。

The first argument use with all are specifics。So a whole bunch of stuff you can do with forestings。

 right？So that's do a little demo a simple binary。And this is the impression we're going to give today。

I'm going to put print an ABC， the ABCD percent B， percent B。咁啱。Actually， let me show you this。So。

 we have。Something open here， here's a shell， I'm going to close it sadly。Format ball， I guess。

PSo I'll just keep printing stuff out， right？Actually， what am I printing out here under the end？

No time from I grass here。And then what is he。Let me make this a little bit weirder。嗯。报走。我。

I'm bringing out point at pointner and the point plan， one of these points is ABCD。He。Yeah。

 I'm pretty up myself right， weird。Why is this it's because if you look at the way a w works here。

 so we're inside the printf stack frame and w here happened to have a buffer where it put in some forming and then it called printf on it。

 this is the vulnerability of right here。It means that the next spectrum have to print up is the old buffer。

We're repeat out ourselves。Well， that's pretty useful， isn't it， why？

Suppose that instead of printing here， so I this one over here。Not， not that one。

I this one over here。O。So it's instead of printing out person P， it's supposed to print it out。P S。

Well， what happened。哦。I tried to read the string of location。对知。More worryingly。

 if I' putting here percent n。What am I doing。I'm writing some number。

 Let's look at this core fellow here。是。Just like I've done this before。A year ago， exactly。Okay。

 so I have， what am I trying to do， What is my insert trying to do。

 I'm I'm trying to move the number E D x， which is the number 26 into the address of。啲系咧。

I'm trying to write the number0 26 and do anything that I want to choose。Now。

 this sounds very enticing。嗯。对。How can I use system？Yes， the a over return to that， right？

And I'm just running the number 26 input it。I originally were you。What is the numbertime？这没有反。

It's the number of bytes that have been printed out so far， so if I look at things here。

 so like instead of person down I'm going push be， so it's the number of bites all the way into here that have been printed out。

This is 26 of。621。So if I wanted to not have 26 if I wanted to have 28。

 I could just go here and this one wants a down and continue like。

ha ha or like I'm going to add it four to it， right？😊，And present N。

And then I could look at the latest core here。And what is my EDX now 30 instead of right。

 so I can control it but just printing will crap up。对呀。This is been what could I do？另外相关。

So I just have a gigantic4 gigabyte string。That sounds like it's not going to work right。

 you're not going to print all out four gigabyte to get the address time when you get to send down that doesn't going work。

But there's nothing that precludes us from doing more than。1 end。啊。So let me show you a hand start。

So here's what things look like on the stack。 So we have our。

Are you going to a volunteer to produce print and printer is thinking that like the。

It's actually printing stuff out here PCD， then percent P is going to try to print that first thing that's in the volunteer。

And then I can even go there and I can use my。So now I printed something more out here of 400。

 and now let's say I'm putting in。The direct forever actions I can go here and I can say let's print out something else here。

 I can even print out stuff that's useful to me like what's the freight point because we know't when to print always points to a。

C pointer， which is4 by from a search pointer， so know the address of a search pointer a return address。

对。And then we can do this what is this percent for anything。

So going back and I'm going into the fourth argument there was this inside buffer was it not being interpreted as。

你视电。Right。To make sense to the beginning of the buffer is the person the called print。

But is this part over here？Currently， we have 355 printing。

So we're going to turn to right 35 into the address 4443434， right？

Since you guys don do this at the bottom of the slide。不是。you wants remember， that's so point， right？

So the technique that we're going to put in。We're going to pop enough things to be able to reach a place called Place。

 and then we em the location of return gas， and then we have to increase our al counter。

And then what we can we do what we can use padding instead of doing just percent， I can say。

 can you pad my number that I'm about to print with？18，000 zeros versus time okay？

So it's going to increase our comfort by if impossible we。No， it can't go wild。

 we can't go up to like 4 billion。我。You might be able to name。 So look at this idea。

It then just running。But suppose this is the number that you're right。It's the number 16， right？

Those I rate 16 to the average I went to over at here。And then I write。

So I write another sheet bites out and now I have the counter up to the 2032。And now on right。

 not as return to， but one shift in recommendations offset one。还们没见等没见。I can creative any。

Hres that open。本当に。States right。はい。喂。Well， I don't have to go it before billion I just go to。

Four times to the safe and I done。I don't know's not the problem。Prohibits this。

So heres the actual routine that this word automatically。And here's my beautiful slide here。

 we want to write to Teedby。This is our She locations our road forest。You put there four opposites。

And here's what we want to do， and want to to override。诶。But I just here remember。ま。

So heres what we're going to do， and we're going to say here。I want to。这啲啊。先長？四分这种。More delivery。好。

So what I do， I have to write some number here at theA so that a number of things in the print department。

 which is 16， so4 represents。Add up to。咩啊。話tract thing。No number。

I's not going to get the number of OSV if its going to be printed into aform。

 that going be printed into here。There's a lot of beer highlightss。你啲。

And then I want to write my second amendment， so I want to do the states right。

 so we'll put them here。Pson five。The Queen said I'm actually reaching the second。I address in my。

Dctor。Which means that I also need to， I'm not reing the number。16 plus whatever put in here。

 plus whatever put into this argument over here， but I want it to be one X。

JustDoest make it sense thathu。What am we trying to do。

 we're trying to write in a state fashion that。F or three episodes over here。

One of the time and the first one wrote this。Yes， those are comfort。

And then because we want to write。The numbers here that are smaller than yet。

 we have to actually wrap around to 56， so we have the number one E。

And the way we figure out these numbers， A， B， and what's going to become from C and B is I'm just thinking of how much that have we printed out so far。

How much do we have left different print that other weeks and number we want？

And the other thing that introduce it is just telling it to do present Adams to write it into the memory location funds by this atmosphere。

So this now species or10 to this location right here。

We put in a CC so that we end up with the number ADD， which again， is the wrap zero。

And front the six I， which is chapter3， prints8 over here。But I'm senting over here and look。

We have written as fear。Its to some location of America。Sure， we know。

 we annihilated something fun of it but happened。你生。This is what a former。Okay。

So we can talk about this next time about some of the trickies we could do with it。

 but there's a whole slide right recording about this that you guys can watch。In your peaceful break。

As you think about。Joge。Cool， have a good fall break， thanks。By the way。

 I probably won't have officers not， does somebody want to talk for officers？That was gonna。

 you want to start。 Okay， let's start a little bit now。 because have to catch up plane。 Okay， thanks。



![](img/9cda435fb363f05440a0d2a4162703cb_10.png)