# 【全集】埃默里大学-黑客课程-计算机安全与漏洞利用-中英字幕-p10-Lecture-10---整数漏洞--BV17YQmBoEG9_p10-

系嚟。See so many of you。So， I you put。That the number of solutions I' received。 so somewhere。

Because let raise your hand if you've solve any your neck。Yeah啦。I've thought， of course。

 like seven times I've never had to nothing。Are you guys faith？

Or is it like a huge midter week or something that's imped progress on the amendment this is one of the hardest I'm in the class in terms of time consuming thats in this like two days until the deadline and I've seen no solution so far。

あの臓具はい。Do us need more time？저。So I wasnt interested spend a little time that on like getting you off the ground。

 do you have any specific questions about the homework that I can help address this from get trip？

Other than more time。还一分钟。ここあ。是时 else不。系。系 g。顔でわし。啲好来俾你讲我哋。中。Two things about that。

 but want to understand。When you do to be that happy one， it shuts all of this privilege。

So it's not going to actually execute anything beyond your current privileges。

Solves the exercise within community。It's course she do recently。Because the reason simple。

 if I could just go to Suu， just G Suu， and then I'd break on like Maine。

 and then I'd tell Suu to do something completely different， like Spwn and shell is root。

I could just own the machine， it'll be absurd， so that doesn't happen。

So the reason why you guys have overflow one and a one， there are fine that are completely identical。

 the only reason for why you have bothgen is because you can do stuff with overflow one and get a cor。

Whi tells you the state of memory when the crashs and you won't from attacking one because it has special privileges。

So's is so you work with over for1， get it to work， get to work with outside of TB and everything。

 and then you just change the string over for one to attack new one five。

A reason for why there's exactly in the same number of characters in overflow one and that happy me one because I don't want to shift your stock at all。

 right？Second thing is that GDP by itself， in search of your patients the environment table。

 so it shifts your stack around few bites。You have to have the confidence that that when you're running your air split code outside of TD just in the shell。

 you may have to adjust the options。So this is why it's so handy to work with cords。

So I'll tell you a trick。So I think we。I think came up， but may have gotten forgotten。

 which was that if you've seen a crash and you're just wondering what's happening。

Let me just start out。Re session here。It's go to Triton。D mask， Do you guys remember this？

Suppose it just kind a cycle。Now I'll give a course file in a can fire GDPDP binary and core。

 unlike like the write core。And I can see where it crashs and what it was doing， that's very handy。

But sometimes you just want to know like， do that hit the structure bun your？

Was they executing what were they doing， and it's so happy that the colon has its own mark called the kernel ro qua which you can read using this command he mess？

So what's happening here is that I've taken them para and I'm just taking the last one。

 tail of a log warm light。So if it just crossed， this will tell me that the last person was executing stuff。

In this case groupm student with this practice ID， this is the instruction point there when they crashed。

And what memoryory was trying to access was this single year， which looks to me as if it's 08。

04 then some two other restrictions just misaligned by two bytes。Very hand for you。

So this would tell me how to fix that student problem， like they can shift the basic。

So extremely hard calendar and just spent right a few back。

When you open up GD and you open up the binaryry and the core file。

 you're in a position where you can actually not just see where it passed。

 but exactly what is on the stack， what is in the key。

 what instrument all the registers do and so forth。

 so you can in fact see okay I'm here and I don't even know where my buffer works。

 I don't know where my shelter have took。I go check out something。A0houand fives before PS keep。

You'll probably find here。It's actually very handy to work。Other questions here person。いわの？嗯。

So it's a little bit more complicated so I'll start with the intent of what your guys are going to be doing in terms of cell codes is just use any cell code you find we made one in class。

 you're free to use that one， I put one on the piazza， there's troves of them in the internet。

 you're actually free to use whatever resources you want to solve the remaining exercises in this class because there are no solutions posted for these exercises that I've created。

 and for of course this overflow tool I think it was that has often emerged。

 youll won't solve it without using the internet to find poly generated often your shell codes。

So in order to create cell codes， what were doing was as we we realized that if we just write a see program and try to do certain things。

 that the binary itself relies on so much of this environment。

 it relies on having libraries that do system and doaland and so forth。

 and that means that it's an extremely unbe piece of code。New portable un。Not horrible。

And so we set to kind of just like data on that idea and start from the very scratchs of talking directly to the current。

 which is why we started writing an assembly at one time。

And we created a She code together that I can share with you and opposed similar one of Piazza where we just talked directly to the colon saying。

 hey， I have a request， my request is that I wanted to start to run XecB or execute。

 and here's what I want to execute， here's the argument string here my this is by saying the registers EIX。

 EX， BCX， BPX。And found that I ined in policyacy。All that means is that you're running your program and you're executing those instructions and then inter happens and it's like doing a call。

You don't notice that something happened but all of a sudden your program is taken is that it's completely like changed。

 everything is thrown out， it's replaced with an entirely new body， which is。

Business age and now you're writing。Michelle， you've been transformed。

Normally what happens when you execute something in Uni is that you first call fork。

 so you have two identical copies of your child in school。

 and then're going kill one of them like take its body。

 change it to whatever it is that you want to execute。

 and all that is in other process running whatever is with this。本身。

So if you guys are stuck on your She code not workinging。

Find it cell just pop it in and don't worry about it。If you are going the shell code route。

 then you will have to overcome the obstacle of setting your UI before you run business H。

And I posted on Piaz so some hints about that， there are several approaches here。

 one of the approaches is don't run VSH run V DSH， that's a simple thing to do because it doesn't prove。

Second thing you do is write little code at the beginning of a shell code that changes your UI to the UI that you want to be。

 which is your username underscore O on。有确清楚。So set your ID or set your SOI。

So it's a kernel call and then it's followed by an exit duty kernel call。

Third thing you can do is to write your own see program that does your or sorry。

 cetu and ceN then spawns the shell， and then have your shell to spawn your program。

So let's say your program is called block， and you just have X media y。

 y is a binary that can your CP file， and block called central ready and then calls XecVfinage。

You're done， right。We're trying to take this kind of simpler approaches to both。

There's yet another simpler way of doing all this， but I will let you guys unfold that we are。

But let's let's exercise， this is over for one that I'm describing American。Now。

 the thing is that both for two， three， and four are all harder than over for one。

 and so that's why I'm worried about the timing of it。

Maybe I should pacee this a little bit better in this future how exercises do more frequently。

 but it's good to know that this ist。They just kind on the deadline and' like， oh my god。

 I' like crowd。Other questions？By the way， and I've had some questions about this。

 this is a set of exercises that is just looking at executable stocks。We're just。

For our and running that we're not doing any return to Libse， nothing return to programming。

 were not any of this fancy matrix， that's next time。な最近が。If I extended deadline to Monday night。

 is that acceptable？I heard many not。In fact， more activity than I usually get in。

 I'll think that as a solemn yes， good。So more questions about the homework。Yeah。对。

The objective of the homework， Okay， so let's make that very clear objective of the homework is the following suppose here's just that's it as a back serve like what we're doing what we do。

Suppose you have gained access to。Suppose you've been given access to a site like a servant。

 like the lab service running here or some Uni service so。And on the server。

 there's lots binders that you have access to， including some that have extra privileges like this SGID bit ifre parking。

And if you were able to exploit these bins。You would actually gain additional privilege on the machine。

 you can start sop or on files so you could get people's。

As to say it's keys and then you can really start hacking the world right so this is something that was very common back in the day。

 maybe less common now， but this is a very kind of simple way of thinking about。

How you escalate your privileges in control setting？

So the binaries let meve created that this overflow along and heectomy on and so forth。

They are just examples of that， there are vulnerable binaries that have additional privileges。

 so the objective is that you are an emmer。And I'm going to compromise another user whose name is Eran for01。

 I'm going to hack the guy。Now this to be a colonop。

 but we'm going to hack with that normally they don't have access to any of his stuff。

So the objective is to actually create a file in his home directory called Succs that a wouldn't have permission to do。

 and I'm going to do that by running a program owned by him。

And exploiting running up a shell and getting these privileges and then writing them file。

 that's the objective， and that's the objective for you're going to take over four people。

 say E underscore 01， under 02030。Does that make sense in terms of what we're trying to accomplish or are you thinking more about the kind of？

What's the strategy for getting them？Yeah， so this is the why。

We you talk about do you have a question？Oh faintly related， but。When looking at the Genen password。

 that area I noticed。In addition to the ones that are like your name underscore01。

 it's also ones that are underscore F1。あまでさら。So that's all set up for the question。

You don't know about unless you won。There were other questions。

 but I to of raise their hands over there。No， okay。So get good to go with the homework？

I have office articles one if you guys wanted to sit down on office。

And hang on get started or something that done would be useful。Good job off the ground。

How many people would be interested in cognitive proper size lung？Okay， yeah。

 you probably do in my office。Cool， good， okay， so hopefully that's a little bit clearer。

Maybe just since I on this note。Often numeric shell codes。

So one of the things that is in this assignment here is。

That we were given restrictions on what we can put into the binary。And there's this really fun crap。

was created， which is to use the very restricted set of I've say to six instructions。

So I have all also toary about。I mentioned this before for outputs。

 but it's just amazing that this works。So now you have to kind of think about this。

Suppose you had only a handful of。Instructions， so let me just find the list of。



![](img/59d0e04d4c2fca8bc97811cccee9e9de_1.png)

Oh， here's a Wikiped， that sounds very useful。嗯。How to ride， Sure okay。

 let's look at one of these guys。

![](img/59d0e04d4c2fca8bc97811cccee9e9de_3.png)

Here's this is Frac magazine， this is used to be the under it actually still is the underground magazine of like or the hackers canvened so for instance。

 the one we talked about this basic bufferalo overflows， but something that I think was from issue。

This was 47 something that time， it was pretty。P late。For fun and profit， much fun profit。

Sming the stack of profit。We6 million。It's pretty late in the fing。No profit here。

Frac smashing the stuff of fun and this is what really got people interested 49， Okay。

 this is what really got people interested in exploits is that there were this sound。



![](img/59d0e04d4c2fca8bc97811cccee9e9de_5.png)

This is Alice one article over here which's talk to But He yo。

 you can write Bo flows and all of the stuff that we've been doing is right here。

 so it's actually useful to read。Anyway， so this is the Under magazine。

 and it has here an article from probably not so long ago about。Of New works out， so F 57。So。

Here are the instructions you can do。If you think about this。This is a pretty limited set。

this is the characters。Zero to nine， A through z all the instructions that have only characters from this include things like the push stop and you can decrease stuff。

 or increase stuff。T really good to point first month。You extra operations。周快。

know if this stuff does bound and stuff it's like something about segmentation and then there's a few jumps over here。

 jump is not equal and it's all just eight byte register series。

So we don't have any new instructionss。So't any hours。

We just have a very limited set of extra store here for doing stuff。

But somehow with all of this stuff。你没 다 빈多し。Some you going to turn me make a shelter out this。

So I ask you， given this very limited subset。All things that you could possibly do。

How on earth are you going to make a shell cook？放就下。And as a bonus question。

How could you automatically solve this？😔，That's actually something that Dar find others are very interested in how do you automate？

And working really hard on this problem actually made scary progress。So it's clear。

 if you look at this， it's clear that we're not going to be able to write our very traditional shelfbook because we end even even have things like into dating。

So what would be an impossible approach？の教。We have an hour with。

If you have been summoned at gunpoint by someone who wants to write an exploit that's purely oftenary。

 how would use from hive？What's theI'm looking for a trick here。

 what is the trick that we could possibly do to make any type of parkism as well？If we could do。

90 tell the time。So have this self with this， then piggyback on stuff that's already in memory that could be very useful。

 except all those addresses tend to not be Al American。All the office has been within the program。

 right？We're really restrict， right？But we need to somehow be able to do stuff that has。

Non nonprofit American characters。Let me simplify the challenge。

 suppose you're writing an email client and you want to send messages to other email clients。

 but some email plans have no idea how to deal with stuff that's not oftennumer and you want to send this giant zip file which this mail or something but that material you want to send the zip file to some of your clients there and they can only receive often youary。

要。Yeah， how do you translate。 What do you do。I mean， one idea would this people say。

 let's just write the hex code like4，1，4， one， that's often American。

It's so simple we can do it even better by saying like let's look okay。

 we have eight bits for a character， we're only going to take like six bits or something that we can represent within A through Z upper lowercase。

thing and then we're just going to break up just eight bits into like six bits and six bits。So for。

That's called youu encoding。So in other words， we can encode into a numeric she which just effectively。

Compressed our code， right？So the whole idea behind oftenphmer shell codes is that you create a routine that frantically tries to decocode the rest of itself。

 so it is like there's like a decoder at the very beginning that works on the rest of the buffer and subtracts all this space and does so is that within the bounds of reasonable bowl what we can do is often America and thephers the rest of the shell and then executes that。

Other by jumping to it， using this limited jump operations。

 or just because that's the next instruction I this。This one。That's coolhu。And in fact。

 this is what viruses do us about， this is why virus detection is so hard。

Because a virus is not just going to be like， who on this program and destroy your computer cannot come in but the virus is going to be like I have this payload over here and the payload is encrypted in payload all sorts of reduce sometimes the payload is polymorphic meaning that every single instance of this virus is different because it has certain intent but it can do each of the operations in different ways。

 for instance suppose it wants to clear register， only it could just move zero into the register。

 it could move zero into the different register and then that into the register you want。

 it could x of the register， it can have different strategies of accomplishing the same goal and then just randomly pick a bunch of these new are。

You can have a fingerprint or a signature。It's like， so this is in that same ballpark here。

 you have a deco coating routine。So that's what often this creation is all about is to see how do you write a decoderism only this？

Because that's a much simpler problem， all you're doing is you're taking something。

 you're reading a bike from somewhere and you're trying to expand it somewhere through。

Make sense right。Still very tricky。And it's not something I expected to do for Gda。

 but expected to be able to understand what you need to do。

To be able to run off in the American shut。In particular。

 or something that's going to be an obstacle here is that。

It necessarily relies on knowing a lot of what it's in it relies with for instance having an address in ECX or in any register of where it is located because it's going to be modifying itself it can't do a call because the call is no appropriate it can't do like a push it has to do a call be to take out of this relative location anyway。

 so you need to provide it somehow unfortunately in overflow too， you have space to do this。听 feel。

But。Does that make sense？I'm know if you've looked at this problem in any detail。Hopefully。

 this will make。本当にご。I was meant to bring my charger。屌。可能。ok。It' just that。Oh， okay。

 director is just。It's falling asleep， This is not good， Okay picture mutute， picture unmute。

Okay sos's nothing and then there's the changing of different things in overflow three and then overflow4 you're going to be looking at。

A very short shellcut， so you're going to have to figure out calling she up that sure。

Probably not going to fit your entire shelter out into。What space is provided so yout have to be？

So remember exploit tov。com， it's a whole list of。

![](img/59d0e04d4c2fca8bc97811cccee9e9de_7.png)

Those output puts are do very different it's worth reading about。Nice tricks there。



![](img/59d0e04d4c2fca8bc97811cccee9e9de_9.png)

Cool， okay， so that'ss enough about the homework Ryan Any questions before we commence our。请地址。通这透。

How do I find the address of。即系以为。All the things， good like make a program I called it。



![](img/59d0e04d4c2fca8bc97811cccee9e9de_11.png)

So it varies by the program， so if you're attacking a particular binary。

 it usually is just helpful to just do an object down from like， let's say。Ben let's say user bin Su。

 grab seating。嗯。I I have permission to read it。Let's speak out。不是です。Of the time and。Good is。OT。

Is that an obligation because this is precision independent execution code？In general。

 GDPDP will help you also。 so let's say we have overflow and overflow。Here， GDP effect may1。

 dis security。This system。这啊。Stre copySo if it's actually called， it will know that。

If you want to know the Lipsy address， which you won't need for this exercise right now。

 then you have to run it， so break main， run this assay， took it。

 no you can access to the lipsy variant I'm loading。然后就买。And then we faculty。

So what was the command get this right？I disas。Thisasse symbol。Or key print se。아。

More questions like this？What is most confusing right now。

 you guess just that you don't know how to start or you don't know how to make progress or is this just like always coming up new things that fear start？

I'm just curious they how to best help you。😔，Starting， I think。So。

 so if you're from starting to show up for my upper one， then you cost。We'll get the started。それそい。

You know they assignments is a really long kind of functions。Yeah， like document， Yeah。

 you become a little bit more tourist when that it writing up。て。嗯。Yeah， maybe I should try to。

Or something up in that， the idea is though that the book has chapters on what we're doing。

So if you can find the boat， read those tas with Park。

Exruciating be on how you vote of D and how many you said very point to knowledge different things that we need for。

So the idea is that you could speak back a little bit online。你想。嗯。第二。So over one letter protection。

No them all up， so why would a shock go that？我。That's what's happening。

So I think there's something situation specific you have to look at， it might be。

 so here's something that does come up and this will come up in the course at some point。

 it's that if you're in your cell code and your cell phone is using the stack。

If the stack is at the same location as where you're executing。

 you may be pushing stuff over yourself。So if you're moving stuff onto the stack and that's where you're executing。

 you're going to get this weird error。It's really a hard thing to track that so just make sure that。

To fix it， what you do is that you shouldtract something from ESP and that's where you push all your stuff。

But to detect that this is happening， just put a break one at the beginning of the show。

So remember the trick that I think I mentioned to you at some point？Use the instruction， OXCC。

The anybody remember anybody remember？What's this thing。Its。

 it's actually how you meet those break pointss， but in your cell code。

When you're injecting stuff into your program you have annpet in a cell code。

 there are two things that you're trying to accomplish。

 one of them is to actually successfully jump to the KnPstead。

The the second thing is that you're trying to successfully execute the shelter code。

 and when you're debugging can get really confusing to know which one is happening。

So what you can do instead is to replace yournx that instead of having OX 90 or not。

 you have OxCC so that if you。Successfully jump on to any of them。

 What's going to happen is that your program can print out。Or like。

I forget about the exact it's not the legal instruction。

 but it just says that the program was trapped， do you remember this from what I was giving earlier？

It's a different error message， it just means that I was trying to execute your OXCC instruction and I stop right away。

On a break question and nobody' just watching for the break。

So now you know that you're in yourn that， so the next time we need to dis back the knos and try again。

 and now you know you should do the shot code。You can also use this at the very beginning of your code。

As an instruction so that you can。C， you step through your sheltercut as you go。

 if you run them to the G and you have OCC， you'll automatically get a break fund test the Shecut。

 and then you can just step by， step by and see what's happening with registers。怎么看。Okay。

 more questions。有咩咧。

![](img/59d0e04d4c2fca8bc97811cccee9e9de_13.png)

嗯。So let's them get into some of the more modern stuff over here。

So you guys remember we're talking and this is like I notice this is that incredibly interesting illuminating right can see。

え行行。So cool right now of course， the fact that this is kind of boring。

I's what basically something that most people don't know about。

 which makes it a right target for exploitation。The weird details of an idiosyncrasies of programs are a hacker specimen。

 so if you want to be a good hacker， you shouldn't be afraid of appear like okay。

 there's no documentation on this stuff， let's go， right you have tore going to figure out and fit it on so friends and you'll find weird stuff when you have that mindset you look at your limitation of examples like people look at their。

Apple battery。They took bio their Apple laptop was like how does this thing work I just to talk to the machine and they discovered it they' like oh okay when you plug in the battery there's actually a protocol that turns to the kernel over there and in fact you could。

Send weird messages from the battery of like I am 100000% charts so you could do all these things and the kernel would just accept it because it just like's the battery。

 how bad could it be So if you actually replace someone's battery in the rope battery。

 you could own their Mac。That's just like the hack way of thinking right same thing for a USB like I mean USB controller is like all this undocument stuff that's going on。

 yeah， go nuts and people are going not shut down they're finding that you walk into somewhere you put in like a USB stick and you completely own the lock computer。

This is how it works because you have almost direct communication with the kernel。3 years before。

Now none of this is particularly fun and to read about as an engineer and if you're a coder you would like you dread your work you like cry in the shower and the water and you're going and you're right bike your used be dry and you just hate yourself and then as in the strong end up with code that's terribly insecure in nest。

そ。You it。And of course the what' defend is that you have to actually go out and read and understand how you can defend these guys。

So here's an example of one of these things that I always。It be more fun。

Let's go through this and then let's look at some examples of what I'll just bring。

So remember we have this fun flowchar and I know everybody loves flow charts。

 what is the not to level for flow charts， man， it dispels party， right？What other them。

But it's not too much about market， it's really just a short code of like three and that's something we recall。

So remember we had all these cases of how do we compare to it？And if you were。

 for whatever mysterious reason in a position where you want to write your own compiler。

 this is actually something you would have to think about。Of course。

 if you're in that acute situation， you would enjoy thinking about this。

But and so it's something that needs to happen whenever a compiler looks associate program more。

Several other unfortunate things， it's how do you compare stuff？So。Let's take this example。

Here I have an unsentar A， B and Z。The今日的。三个电。And I do a initial series like， hey。

 is C greater than 300， in which case I'm going to print text。开会盒。And why。新たけで。Okay。

 so in terms of our flow chart， what has happened so far？サーでスト。

So I think this happened interesting was first of last here。就是说。An operator A plus B。我还不说了。Yeah。

 I think time so the done done， right？But it means that resolve is also the same type。

 so nothing else happens because both the plus operator and then the assignment are separate。

Promotions activity and then goes now it's C， this is all design and cha。

 and I'm just going to silently trim off the extra bits。What are very close there？这是。

B up with the number that。What number do I help this？Just worry。Yeah。

 so this is kind of like minus one， so it's kind of like you can't end up with effectively minus1。

 which is 254， right？Because it's always mod to be safe。Yeah， I right。

It's always mod 1 plus the size of the pack， right？まささい。

So here the comparison now we're looking at our unschar， here we're looking at a number。

 and we're comparing them to it and we said， why， okay， I have been over here 354。

 it's separated on 3009。Of course that's not the intent of this code。

 code was supposed to be able to represent the summation of the two and it totally failed。

 so here it was not printed。So AviA promote integers， plus operations performance。

So something is' turneded into the narrow type of a plain chart。And we。What about this one？And why。

Do you think that。Is there any difference。It looks them both imagess when it adds them。

It's never actually going back to an ons site。Unsigned parts that 300。

 so it should exactly theyre promotingd to institutes is trying to represent the times and so we will try to promote things to in。

Or if it's something statement that meant your address the promotemor to whatever big。

But the promotion is still integers。The plus offers performed and you end up with the number。

 well it is 5111，10。And there's1%% compared to 300 yeah。Thanks credit， so big print。

So notice how there's no narrowing that happened there。可。But let's take more example。

 one of this one over here， here's an int and a long and a long one。嗯。

You could imagine that this keeps going， but not for a while。So there's this implicit hierarchy。

 actually， I think it's pretty explicit， explicit hierarchy in C that says that a character is smaller than a short。

 which is smaller than。An int which is smaller than a long smaller than a long that's the hierarchy and we always trying to see like okay。

 when we say matter high for same and something this is referring to the hierarchy but here even though 32 big computers in and lung are about 32 bits long is viewed as being。

one关。I'm 64% is。So what happens here？What what's going on to promotion？How many promotions have？基中？

First one is。Yeah， so it was B gets promoted to。好 on关我。Yeah， so they are not the same type。

 but they are the same scientist， so it carbon work the types of water type。

In termsative it didn't actually matter， but there are both viewed that long。

 so 6 programs wouldn' have matter。So they're both not long later。

 and then the second promotion that happens is。Yeahah don't think you comes sir。忘了。Just same reason。

So in to water has to be plastic performance which are the type of a long interest current to a long one。

 by the way， long the long in are difficult。Now here's something that's kind of closer to our security mindset。

Does this thing here printex？谁先。Right。But this is viewed that。And size off。

It's this built in operator and it's supposed to tell us how many fights there are in some particular here。

😔，第个睇。Does it make any sense for that to be assigned into？Like G you only four fives for this。

Negative numbers make no sense first five。嗯。So it's actually an unsigned type， so what happens then？

Let's look at the flow chart。Yeah， so now you're comparing these two numbers is an Einstein。

In here and signed in。sent。So fact啊。So now we're in is the un wider or staying with？ァ水さた。

We're the same way。So how do we opportunity break the tide？Yes， it becomes。将近。And therefore。

 is he going to print thanks？No， it's going to be like， hey， it's $4。

2 billion because that's done four。Okay， I'll skip this。This is what we're looking for as hackctors。

はは哈は。Go on， give one over here。So here we we're， here's a long long answer but here's an unsung so we're taking this particular type here where remember this special case where we're like we were able to represent the range of the unsung integer within a sign form。

It's a very special case。So here Chris， we're looking at and be by there we're adding together。

 and so happens a long one in。It's big enough that it contains within itself the full grains for our non。

ItA long on in orbit。And that actually includes all of the zero to2 32 Valley。Uns can't contain。

 so to preserve value， both of them are converted to。How long long it assigned， long long is？收啊。Okay。

O。ここれ。Did I say to you this， I think this is wrong。Oh， Rick okay， this is okay， sorry。

 Im just on inside ahead。Some smilinging it good， okay。

 now raising this one out here and the answer comes better。So here's some one。

 this is the final case， it's another enzyme type。So here we have an unsing and the longing that have them together and yeah。

 we tendt preserve the value because there are so many numbers in the longing here that could be negative and we can't fit them in there so arbitr that choose the onset。

So there's going to be an un long。不是说。微son。Co， let's see some more real examples。

So recall that we have all these libraries and these libraries we use daily when we're using when we see programmers。

 I don't know many people program and see it regularly， but。你边食仔。So do you remember？

Here are good friends in obvious string in package of course， drinking stuff fs is buffer， mallc。

I'm talking things between places。And then reading from a health deor。

 either reading from a saet or reading information。

All of these functions here assume that there are other numeric arguments， size P。Is。

What you might be best。三人。何。Because why would it be my？古て学。这 the没事。이 어니까。So the。In fact。

 there is this thing called S seism， which is a science test。I was doing a contribute for。

It was a credit card。Dpatching stuff like that where there' was a bug exactly this that were like。

 they havent。Science T， and we were reading an error already from something in open SSL。

 and it could have been minus one， and then second it was minus one。なさ。

No way youre going have a minus one in。So that never checked error so that you would write over whatever any。

So this actually crops up in modern software。So。Let's have a look at what happens on that you call these library。

 you're going to implicitly convert whatever you have into。I'm unsed go order the。So。

 that's an example。What happens here？And do we need music？

I'm seeing if few' face like please numb say， Okay， let's not hear music guy。S staring。

Just a imagine using。So reading something from the thought descriptor。

 it's the length of homo supposed to read， goes into a length variable there。It is more than 1024。

 well， obviously if don' want overflow buffer， we're going at this stop。Otherwise， we disc into that。

エの。So I as an attacker。我的。this is the kind of problem Ive been putting on an。いうんでしょ？嗯。

What is an I sign in？Oh， here you it chipping on saying？Yes。Yeah。

 so the things that because it's not， it'll be automatically cast as。

Whatever you put it in here is going to be cast。could you。어。ButBut if you have a negative number。

 what will happen here？でそこにたれまさいで。So in some sense， this thing here is being viewed to set up。

Signme number。If this was actually an uns number， what would it happen？But like that on。嗯嗯。呃呃。Yeah。

 serve me right。그。一放声啲嗯。Yeah， I should bring on charge。呃。Can you bring the。I think I have keys also。

It's hooked into the dark station' in the piano。Deltata。Yeah。

 so what we're seeing here is like an example where we're comparing two things。

 they are similar with， one is time。The one's also signed， so this conversion the。

So this is going to ask guys， hey， is minus one， is that great than than question before？

And then it will cast that negative number an uns one without giving you any warning of this。

Pro really specifically asked query， and you're going to read how much。

're a fish split you can have the longest shell could ever overflow the entire program。And yeah。

 so those a very happens， so really expect size and it's untime。

Things would be viewed as a big positive value as an argument theory that we havecycl。So。

Here's a assign extension of vulnerability。So here's SN print。

 SN printeth is something where you write into a buffer a form of a string。

 so here it says like take the string argument that follows， so put that views with the string。

 take the output of this conversion and put it into your destination buffer over here and at most right length flight。

The link there is going to be。嗯安细。So if we get a length field from。

The user post language this is the same character。Then what will happen if it's less than zero？

What exactly happens in？度用电。But it's only a character so far， right？Ultimately， yeah。

 it sounds to end up being an ontime inth， which is actually enormous， but it's because。

It had a character then it had to。Silence center， right remember it was like。It's mind wine。I。在。

And now it's going to become an integer because me。

And now that integration will be viewed as an uns integer there's 4 billion。

So innocently a one by thing over here， turn into this。まか。Make this effort。系咩。

So as it takes a test to make the sign we'll be widening me a assign extension。

 100 becomes 4 billion， everything is terrible。Okay。So let's fix。纯那是上这个。

Hopefully we going recover a little theme for here that fixing is not easy。

It's so common to see fixes that are completely inadequate。好会 time。And Hartley。

 I think some of the first pictures for Hart was completely。My want uncle called Bach。

 anybody remember Shell's shock。There was this thing that swept the internet that it could put in arguments that made f to whatever you wanted to。

It was a very bad vulnerability， but there were so many variants of it that they kept trying to patch it there was a fundamental flaw in how they decided it that all the patches were ineffect。

Much later。So let's try it this， let's just say， okay， well。

 I want to make sure that length here is an uncendient。They I fix the problem。

And according to Bedford's law headlines。Okay thank you。That appreciate。Okay。

Let's get some juice here。So。How would I say Well actually what happens exactly is is there any difference between this and the prior？

Same things happen right in fact， this is implicitly what happens， we just made it explicit。

tell the same broken thing， how would you fix it？what。Yeah， that's all said。あではない。So。

Something is wrong with the fact that we're moving from assigned character influence the beginningner。

 right？So the safes， if able to modify anything here to。追楚。Yeah， it's a type link to。分份。いた。

Because then there's no layer of disagree， which is just going to get widened。😔，嗯。就。service first。

And let's look at this advanced example over here now we're reading something from Osak。欧洲女。あ有。

There should be a declaration for end summer。Next one。Okay， but then we wanted to。零系啊。

Then it becomes。So it short。😔，Two bys yeah， so it's a 16 bit high and it's signed。

And so minus1 is perfectly fine there if we a comparison here between us。

A sign short and the same how does that compare to？Yeah， sure we'll get white。

 so they're both sort of integeratures and then the comparisons there and still just minus one， yeah。

 oh that's clearly we not turn in the before proceed。咁样。What happens here？先たら。This thing here。

Here's a short， and here's the earlier number that's going to become。The big sign， is it your first。

This is just going to add up on this one and long is going come。Zero。

 and then it's cast in the nine sign because that's what myonic wants and my has be like， oh yeah。

 I'll give you this penalty chunk over here。Hoapply or happily oblig。

And then we're going to read into this very， very small buffer， how many paints。

The short here is not to get sub murder and go。Extended so it was going to be like first assignment in。

It minus just one， that's the epithet of this， and then that's going to be realized as an unsign。

 so that's all4 billion of them， so we're going to arrive 4 billion。

4 gigabytes into the  zero byte buffer over。That's the problem。the。

And me just write to the bur somewhere。그 yes。我少年。やでいや。Some of you mean when you thought。

I forgot that fight， yeah， that's right， so the re length that we here actually return an uncenssure。

So we read the link just properly as a two byte thing and returned it。

It then gets passed into the shore， so what happens？If I put in something that's。Like if it's 65。

 plus1 34。So'm going to get out of my rethink。That's看呢。Or four and become -1。

And we the that's important。We're definitely back and forth we're always going of what happens really is that we're moving the perspective of being kind of this is a sign number or an unsigned number that's where we're moving the bits really don't change a lot because they can get an hour and a1 and so forth。

 but really it's just like is this number here signed at the moment or is it unsigned if we're talking back forward you'll see some really unexpected。

そでなで。W can you have。If this so what mo your face？No no is doing it I show。瞓着灯。

On the extension happens been to。Do what it is Jimmy was。

You're saying this is because we beginning through that that on。系咩问定。

So what will happen is that you read that there going to read the two biastes。

 if you're going to return these two bys， it's going to be in the range between 0 and 65，000。

 and then you're going to think that number you're going to look at that as being a short so you're going to interpret half of that range the one from a 32。

000 to 65，000 is being from minus is 32，000 to zero so a big number beyond 3200 is going become negative as a result of this assignment in care。

た thenあでし。So while we fix it， how we to fix this code？系。Yeah， be， why not。

That's how we're working with it， most of。有位。Right。Yeah no we so here's what's three at the BethS Mr。

 La curated the search for turns one， think screen verse 24 and that is fine because completed 22 274。

So that was a promotion of have inside extended up Iranran， Malio， it's a about percent zero。

 so me reading like4 billion by。So here are the actual vulnerabilities that have symptoms。

Here's one of the more famous truncation books is from。Let me move from a white to an aad。

I remember this being one of the most exciting things。

One of the most exciting things that I was very my this year。嗯。

So this wast a time that the effectively made you walk into any。

Computer on the planet everybody in the States， nobody kind of will it。

 so this is a remote explanation。过来は。And the book works that follows us。There's。

People realized that there was this attack against SSH， so there's encrypt version of talent toia。

Conion with the remote server。嗯。So what would happen is that even though every packet was encrypted。

You could take a packet and can replay it so somebody who was like monitoring the traffic and then back and forth between say you and the lab service what then could take one of your packets and then inject this over text。

 so if you type the letter like L， they could have L。

Or they could select things out like for instance they could feel like I know that person is entering their password。

 I'm going to save those things and then when they're like chatting on RC。

 I'm going to inject the packets and they'll write their password you can think about E stuff like that so this company called core SDI is that it the write code to mitigate this double pack so they added to the D pack so they added something to make sure that there was like a timest that was with every single packet and just some mechanism to prevent re。

そして教た。And this is their coat and in their code was what。

over gllaring in the sense that nobody founded for years。But like in hand， it was。Such a huge thing。

 and the personed funded but took this。I'm going to log on the SS States let sell rude the long username and the SSAT server crashed。

I'm sure， this is one of the most organizedized software I can use。Anyway， it worked't the smallest。

 so I'm going to time you look at the code and this o over here is the length of the packet that we coded from the latest SSH transaction。

So you control l。周咩我咁唔多啊。So this is owl owl。There is one girl now。変だ。It's just a bond terrible。

your allocation。Because n equals L and n is just。できあ。Yeah， as it trims things off in the lane。

 then like gets a much smaller。So value is like 65，036。N becomes zero， X knowledge becomes zero。

 this is the same thing as before， but a tiny term。

 but of course there's a max I want to work tools to actually turn into a real exploit。

 including it to do like a binary search of like where you are in the anchor space and some one and。

 but man that was a powerful thing。It was featured than one of the Matri movies was exploit。So Mr。

 Ste， we would like freeframe it。这也是关。诶 anyway， so。Comparisons to。

The same thing so we're when we're looking at terrificy types and we're doing comotion because we're adding stuff something things。

 same thing happens for comparison。So let's look at a few examples of how comparisons can。

But take a look at this。Ex here here are somebody who' trying to do the same thing as before reading information from aocket。

 which is a very traditional thing to do in any type of network protocols and they're even bothering to check to see if this stuff is negative。

What's this wrong？It was an un。对啊。Something happened here happened' here。그 like converted。

You had a native life in begin。So we want to get both into the same tie， remember。

 a little bit our flow chart， so we have a sign。Sure， know I'm saying。We' comparing them。

 and then we're going to compare that against like what's effectively the assigned。

That do what happens。 So you look at our culture。そなほら。嗯。不要也的过。Did we pass this one here。

 unstimes wide or similar， so it's an un in versus a sign story。Although。

 it doesn't quite matter it' the same endre。But what happens if the signed offering gets converted into the un。

AndSo we now go from our minus1 to whatever not short to having1 billion。And we do minus。细所。

So this like core billions。Pinus four。Go for really us。

And that's now an I'm signed n and here's a sign one， what happens there。It the same way。

So so it's asking， this is gigantic number here unless equals zero。Oh， no， really。In fact。

 what's going to happen here is this' is actually going to get optimized by by compile it。

 they're like actually not it enough because it could be zero， but worth asking is less than zero。

 it's going to be like， it's an awesome thing like it's never going to be less than zero done my as removed right？

And then there's an old actually here it's brain greater than max size once my max size。说身份。Shor。

people this assigned in the。So they both the。And then， we're looking， well， it's my one。

 is that' pregnant class25。And， so it just passes through that well。No， be words， but all。

What happens here？そしかなれか。被说证。Yeah， so this thing here just like over here becomes this is a short。

 and it's an unseen inch， and so we promote photoum to the unsstein inch so that the reion is like 4 billion minus four。

 but still 4 billion is。So we're doing and。Alread the1 into。

 we don't have to do any further casting for read and we read in a whole。

Trove information from our favorite one。So to be favor。先坐。What regard to that is by。

So the masses that going。Okay， so there's just the explanation， expression。

 lateness promote assignmentment， and murder enzyme。

 and then it subtract with the ambulance from zero until the check is ineffective。

 so let's put double zero。And then wave for one。タスタマこの。These things are forward。放翻个。

In this situation。Another unfortunately， Cric。是边算。What about this one there？Yeah， my。

I'm short Karen length。There's a science story。Yeah。

 so the same thing that we theory didn't provide those in， right？呢个啲当冇啊。

Why are they looking because that's what just' the type that。

into your promotion the try to get off to me's man。So。我。

Let's look at our full second with un short and the short so happens here。先他。二全部？

Psant time wire or same with the design time。What un short and short， man。ちと我の会。台案。So implicitly。

 what happens is that。S is an entity the condition and the to strength。嗯。好。

So we're going to up at a situation where。あ。Yeah。Sous where the comparison here is going to be。

 oh okay， everything is unsny， therefore this is going to a big number and this is going to be a smaller number。

あそか。So other thing here。Those kind the same thing happening again and again。

 we're slipping through some number， usually anyone number or number that's too big and then it gets cast and looked at it something conclusion The points I trying to make here is that making the tests work out for you is actually a little bit tricky。

Because all these things are happening。And it gets even more confusing when we start to deal with compiler reference。

the very first class then said it' over and hopefully I'm posteding slides for a full lecture on that hopefully to go there。

Of things that the compile facilities。Sly frustrating。啊。Yeah， so lay the Max store In。

 let's look at promote assignment in。Maybe about9 delete it the length check。

You move from minus to put like F of F to F of F， so now you're comparing minus minus to max。

So you pass that， youre go to read the length。it's still insurances going to get converted into an uns in it becomes。

啊，对对对对。For。And I think this is the last one now。Cl to fill in real quick。

Anybody finds the vulnerability right here？没有。It relates to something I mentioned earlier。あま。

We're not reading anything anymore， we're doing something slightly different。嗯。Yeah。

 so HY is asked to in， so it looks at the de in and it returns。被个三人。Does you agree on number。

I like this passenger， an engineer here。他做了。So if I read in what number？

This seems to be a pretty stringent check here， right。

 to make sure that N is in the range of zero 2024， right？Yeah， so let's see what happens。这 why。这こ。

So we thing here should never happen。あれってかすと反罪なんで。没意见。我。And here's a bit have an website from time。

我他自己。好。We put name number there's going this gynormous number here。

 and I'm going to look an unsend less to zero， and that's obviously going to be fine because it's40 not less than zero。

不も。不。Wait， this because was because sorry。あです。Yeah， it returns negative1。And it's an in over here。

 but what happens here？And this sign is very unsigned over here。

 and therefore this check here is completely immaterial。That's a check that's faulty。

So now it snapped that he went there， it realized that something faint buckcker was going on。

 but it didn't quite catch it so it's not into a them on buck。How many times。$4 billion right。

 this is going to taxes on。Okay， thanks so much， I'm with homework。

 and I guess I'll see you before the homework is due on Monday。Office hours at one in my office。



![](img/59d0e04d4c2fca8bc97811cccee9e9de_15.png)