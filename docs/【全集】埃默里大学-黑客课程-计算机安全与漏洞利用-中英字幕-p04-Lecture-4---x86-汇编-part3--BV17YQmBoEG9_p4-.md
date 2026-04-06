# 【全集】埃默里大学-黑客课程-计算机安全与漏洞利用-中英字幕-p04-Lecture-4---x86-汇编-part3--BV17YQmBoEG9_p4-

Splldent， welcome back。 We back。So first thing's worth。帮马。还一个。こて。法。Yeah， which was' it too fun。

I've had people I just say I have to know nothing else。诶。Was itて formula like決。

Thank youre doing it hard at first。Yeah。对啊，那现在还是也拍了。And stuck to seeing like， oh。

 very fun and stuff through what's happening。I not。So now you're more familiar with the subject。

Itcom more friends。Good， we' doing a lot of our assembly。はい。俾你。いな教材。おたで。I feel like。まに。いか。

And why you seeing the parents？You know I you see。Yeah。

So the thing is that intent is for you to just kind of go through the assembly step by step and kind of do the work is probably you could be like。

 oh，ber notci。Everybody has that you unique bomb， by the way， so you all have different problems。

So some people may have that with people not。What a very move again。So。We can go over things。

 but the thing that so what we're going to do is we're finishing off assembly today。

 like get it all over and then we're going to go into actual exploitation where we're attacking a program and then we'll have to use D toP to do stuff so we'll gradually learn more about GDB in the style and so forth so this is kind of more like we need to start pushing into like thats when we holding our head down。

그 그。ちっとそれ。So the next slide。I'm hoping for release tonight or so， we called bus lab。

 which is similar structure for the risk Co important。

 except the point there is subject for employment program。And there'll be got along。

 there'll be a document that goes with and those are the two very structure of that so remaining us it' justs going to be like right up exploit against this thing。

对有冇要人。有了。も少品。Yeah， I mean， it's not a question， but its just took a while to get you to。その長が。

Youre used to in or usingas allowed。Oh， yeah， we're using 80% decline。this Monro has one。Yeah。

 so' there's three different things here there's the Motorola assembly。

 and then there's X86 assembly from the Intel and there's the Intel syntax for that and then there's the A andT syn for that where you's the18T synt for X86 and you're saying that's different from Motorola and yeah it's a difference in there structure use a lot you used to risk assembly effectively which's some reduced instruction sets there's only a handful of things people must be able to do。

 there's a huge debate like people are all like at conferences baing as other had said because no no risk like complex in the instruction set versus just reduced instruction sets。

As it turned out， all the reduced insurance has ended up being really complex at the end and all the complex ones started to incorporate and test and make kind of converse the same spot。

 but people still have bruises from there。Now everybody kind of these next to the safes。

 Apple folded their own architect way and now that just speak activities the safe。

 like almost everybody else， so then was。ItOh this market。

And then mobile phones came along with RM and I even feel of extrarambling to do。嗯。So。

 any other comments or questions？Yeah okay， let me just look at the scoreboard just to celebrate you guys a little bit here oh goodness。

Fox plot， whatever at bump starting。I made it so hard for me to do not this work。Ton。So。

Oh I told there were six phases。一。All those the jury with you have so upset。

What do you think about the secret good， fun？It's easier than than the else。Yeah， okay。

I actually shuffled them for some people。It may have been that the hard phase ended of being faced。

And yeah， 66 and so forth， we decided on a policy where every 24 hours after the deadline and to begin you lose 15% in grant。

 but can still submit， so if you guys are laid or is there respectful accommodation。

 this is still open。So if you want to spend a little bit more time on it， it's fine。

I this somebody whos like completely had no idea of what was going on over here。

 I have office hours at one。And if you have any questions or something that you think could needs to explain a little bit better。

 happy to talk to you guys。So let's get back to track herem about some stack stuff so this is something that by now you guys are so familiar with from your explorations into binary bonds that you。

That you may already you know， but anyway， I'm put to review。This is是。

I remember we talked about this kind of weird locker analogy that I proud to present to guess because I went through the effort at some point to make slides for it and if that makes any sense。

 is I have the slide and I' was like， well， I'll use that， here's the actual thing。

 here's the actual way stack is structured and activity done。

If remember one thing that it grows down， the Australian stack， right， it's like。

 I want to add something to the top of my stack， it means that I'm like shov it in this。

That you think purpose。Now。At every point in time， we have this registered ESP that's pointing to the next thing that we can be do。

It's like the lowest word on the stack is what it points to。不的。

Which means that if you want to get some more space for through local of variables。

 you would need to move。Ster。Fromute or RSP or whatever is that for're using。

Exent if you want to release your stackend to go back to another place。嗯。我什么可坐置？

There are some built in instructions in X6 that accommodate this kind of stack behavior that is used by C and O length。

上更点。ちょっとしたとこいポシの悩み。So if you're going to push a word， you would say push hell。There two big words。

 you would say tell what rightster you want to push on this or if you're an immediate value。

 you can also put that cr。And what it does is automatically decrease ESP by4 and show in the pipes that the specified of your source on the top。

Make sense right， and then of course we have pump， which does the opposite thing。And when you sayP。

 it means that we're actually taking the thing and we're putting it back into the register。

 so there's like you can sayP L and then what register you want the data and you've gathered it。

You will look at this and be like， you know， that's very interesting。

 I've not been use this for a while， and later the Christian Miller。

 oh my God will use it own much and this is going to be very pivotal through some of the shelters you。

We also have this thing。But this is a word I'm going to be using over and over。

The the reason I'm using is because it defines the class of vulnerabilityities we' can be talking about。

 it's called control flow vnerabilityities。So remember that。

When you structure a program in see assembly， you have data on your stack。

You also have some things that are not。Part of the。They're part of it it's controlful。

Like what do we put in this stack？right so it's there bundled in with all the stuff that you're using you shovlving in your like Pokemon gold achievements and stuff and pokemon this stuff and then you also have this like returns intermingled in between so if you're like Pokemon co characters too big or something you might。

けさのよしたらあん。The impression here looks into the room and comfort。

So that is actually the fundamental mistake if you like， in the design of this architecture here。

 is that we're taking data， substance from malicious users and control flow that the computer needs to be able to operate properly and diing it together。

 and that's just the rest of before mistake。We will see this come up again and again at different sense of blue in of web where you're like。

 oh， look， it's the person's name happens to have an HD tag inside of it。Or JavaScript。

 right or look， it's a PDF has。Take over of your computer easier。

So there are only states that can happen， So this is an example of。A control flow motor。

 is control flow， it is this methodology of saying， hey。

 I want to be able to in some location of the program and call a procedure or a function or a method or whatever about。

And come back without having everything changed。It's really boring to go through a program and everything's just jumping here and there and so forth。

 I want something a little bit more flexible because that's how we think about programs fair programming is about you do stuff and then you abstract away this notion of like。

 hey， I want to call it get like a square root or something or I want to call and print something up and I want to come back to where it was。

That's what the call is。And you see this now in your box。 can call this。So how does call work？

What would call me to do？Some part of my program， and then I'm going to get back。

What do I need to track to be able that？Add of the first line of that program。Yeah。

 so there's two things I need to be able to specify where're going。

And someone needs to be able to track how to get back and I think that's what you're articulating is like I need to be able to know that when I'm done going to this address the of the program。

 I must return to here。So this is the return， so in fact。

 call pushes the address of the next instruction onto the side。So there's an implicit push operation。

Also know that if you work at the point just know where you are executing in the program。

You can't just kind of move。EIP is a register。That operation doesn't exist。In next86 December。

 because you should never be able to use it， there's no wasted silicon not being able to take EP andmin。

 the only way you manipulate the insertion point is through things like call and return and other the things that are specifically designed for controllable。

微信。Some people looking away like I look at them and really。75 on the law。跳个顶。So confused that。

Okay oh no done。Okay， let's resume this So notice the。Just some fores shouting over here。

 let's look at the binary code here， like the head of the little code behind the。

Coopration what are you doing？我觉得。Who knows as far as this them？没啊。That may come up with impact。But。

Where is this address？In this instruction。LikeHow does this instruction know that this is where to go go？

跳过大分。你 안 know。途京で。上て。Displacement， so what does that mean？that。Thats relative to what exactly。かては。

Yeah， and where are we now。So get the special in this program， where we go。发嗯。あこ。Yeah。

 we must have been executing this destruction。So it takes the instructions if I add。

This was like a big number。So like here's the E8 which's been called far。And here are these four pie。

 but look at these pipes。But look at it's like 0804 and I don't end up in 0804。Yeah。

 it looks like the number that I'm spendinging here is veryhand。doesn't呢。你在问嘛。What explain。

So is it reading times six that you add？2 times things。Oh it would be so interesting to find，Yeah no。

 it's like you kept to integral off my。对。Make it as easy as possible。

 complex instruction set exactly it's very easy， it's the coefficients of the Fourier series of this et。

😊，嗯。No， I mean the thing said sometimes that's the answer， something like that。Of course。嗯。

It's not the answer， though。Oh yes， I think that things are backwards when you're looking at assembly they are in fact。

 it's exactly backwards if you look at it， the number is actually in little in。

The number itself has a。Most significant bio zero， zero。0ero six。

So if you look at that number and now you want to when look at the current address over here。

 suppose we actually look at it relative to this address over here。

 now let's add 3D and we can add 3D here。Compared it to thisab best okay。I see。No okay。人分な。Here no。

 I'll do better， I'll save us the verbal and just show you how to do the math so that you'd never have to。



![](img/303a00feae23a2204d223292d6a3a114_1.png)

Let's go into some machine here。따。App that session， we can try it in so many different ways。

We could do bash， we can use Pyon， we can use PC， we can use the built in Microsoft calculator。

 let's use PC。In base 16 so I'm going to type in 08048553 plus。OX， what is it， 0，0，0，0，06，3D。

Oh great， oh base 10， 10 is now 16， given that I changed the base of my thing， Oh， look at that。

Look at that address， doesn't look familiar。Yeah。Of course。

 you are all required to do this in your heads for exams。



![](img/303a00feae23a2204d223292d6a3a114_3.png)

Oh no， did that make sense？I'll just add it to the number。Just imagine。

 imagine you had like 16 fingers right， and you in count and you've always got one。

 then that' would be very easy right？

![](img/303a00feae23a2204d223292d6a3a114_5.png)

Oh sorry， yeah， this is called PC it's like a binary calculator。

 I guess like the input number be specifying here could be 16 relative to so not the world changess that everything you type in but that' been。

But then when I say like， I want the output base to be。16 as well。

 except autota about type 16 now that everything that I attach just takes a decimal。

Thatセ time sixteenの。あ个。Let me try a different way of doing this because this is maybe different。

 Look， we have a calculator built into into pass to plus3 is。That's what I thought。Okay， O F。

 so we can do OX 08048553 plus OX063D。嗯，下嗯行。嗯。う、最初く。I would always use BC here。呃。

Very going I use O base 16 and then type it in Sorry， this is cop odd。I don't know。

 how to it make fast return something in？おめさ。Sure no these are calculators so let's good back track。



![](img/303a00feae23a2204d223292d6a3a114_7.png)

So。What would we want to do。Push the EAC after this what significance will the EAC have with this？

We have a special contact。It's the return value。The term that address now has already been popped on so it was pushed by call and then the last thing that did was that call through which the processor over there remained called Re。

 so it actually popped off that district was done also an identical state that we look before except。

Yeah not。The return value of the country if it unfortunately returns to anything。

 it will be stored in NBAA。卫生。Hello， you know。What。中？Yeah， we don't do that then say。

If we left it on one， if we're in Ps and things like that。

 what you're returning is a point to a structure of contain to all the values and people and whatever address it。

It's all， I mean， those that are interchangeable， it's a four by of whatever you please， I know。诶。

You can interpret this in the hack， I interpret this on。这 weather。

We also have come with you like for。The function here would be allowed to mess up some of our registers and there's like a set of them and I'll get to the later in the past that you can mess up so like if you really want to keep those values。

 you would have to just push them onto the stack ahead of time。

And then pop them up just to them paper。And there are some instance that these functions over here are not allowed to touch。

 so they themselves have to save them onto the spec at the beginning of the call and then they're turn。

 they pop them back up。So're trying to do as much per。Sa the register。对。And what。

Like what does that like。The compiler， yeah。All the sample code that you'll be seeing in this lecture and for most part has been generated by a compiler by taking the C program and all the conventions around C compiler should be how C program should be run by a CPU。

 and get them into the right assembly that corresponds to all the protocols。

 like save these registers， put in a call operation。

 save it to a particular memory does all this work for you， right？

So how do you type your GC see anything and so forth， in order to the final。包括多。Now。

 it's very interesting to think about how you make a compiler like that。

 and that's the subject of a completely different course。

It's kind of fascinating to think about but how you write up。Compiler steros。

 super optimized the third。It's kind of like it was really， really cool in like 197。

And there some people still think it's cool but it's kind of cool。

 like probably you go probably yourself， high cool。

 but those people are in good or like the high summer anyway？

We have the corresponding thing for a call here book the return。So right。

 all of this is pop off the address from the。す。So if I want to change the EI。

What can I do tell me how I can change the EP in the program right now。

 I want to change it to an arbitrary address， I want to change it to the hexadecimal address OX。你真屁。

This is where I go。我哋写。How do I do that？How doWhat operations do I have to get this stuff push and then this is correct over here and then。

Brett。Does it make sense？Bret has no idea it wasn't an actual call operation that's tilt on the stack。

 it's just like probably there something on the stack， takes it off and then goes there。

 moves it into it。嗯也。Cool， okay， so let's take an example of is the。snippet of a program here。

And we look at the memory here as being in blueoo， and we look at progression kind of happening from left to right。

We have our instruction funder exactly the address of us executed， so let me do the call。

What happens？We push。唔认识。Following instruction over here is the1 I53。Onto the stack。

 the stack point has been decreased by4。The profile address。

There such a matter has a change to whatever it is someone was called。

Or it takes the next address and the adds the offset that the specified purpose call。那是6。咪分。

And then when you want returns， you turns to the Congress， you add forth to the USP。

I mean just the E。Some corresponds to the address that you saw here on the staff。여说的 not 프리。

how would we clean up， right？Its like the 1970 philosophy。Well picnic， see this stuff。

So' like like actually your stack， if you have a long program of stuff in that。

 run up and down and returns， you actually have a lot of old stuff in your memory。

All those stack brain various pressure on。Why， well。

 because hopefully you architecting your program well enough that you're never going to run into any problems with it。

And hopefully you remember to initialize。Bffers and so forth so that you don't run into problems of。

That big may， and it takes a little bit of time to clean it up。

 honestly we have call operations that are like pouring zero pipes all over your all。

In terms of secure programming， there's a lot of very interesting information that you can lean into if you're able to read stuff that is left over on the。

You can learn a lot and we at for those。Here。So when we talk about。什么意思？

How to use this call operations through internal operations。

 we're really talking about a philosophy of how do you create programs？就。

The reason why we have this layer right now is because。

You technically could look at a program and say like， hey。

 I know exactly how deep you're going to go， I don't know you're going at most call fire functions and then go back you could make like maybe I'll just have a buffer that says exactly how hard youve gone。

 you could think about taking up if you register and be like you call this function and then that function and that's something else but it all becomes very tious and breaks once you start to think about recursion。

Just like everything， including your mind break anything with the person。

Everybody's mind is broken already all'll then lets tell you add that again if you want to support of person you actually do need to have a staff because you don't know how often things are going to be called if you want it to infer often you'll be called you' already be implementing the personion so that cicurs。

嗯。Coode in general， in these type of languages that support this needs to be US called 300。

 you need to be able to kind of execute it and once you arrive in a function you need to be able to have the same view as if you had been called from any other place。

So。The same call can be called multiple times and all in this call in return pair enables you to just have。

The same disability， every single time it granted to。都。As a part of the deal。

 as part of the call and pop， we often need to provide some environment。

 some information to whatever we called whereas instance' like it's rather than you just call a recursive procedure just for the holiday you tend to call it because you're computing something。

Hopefully， you're doing something interesting。Like I want to find the peanut number the water。

 which it means that it meets input， it has some parameters margin。

I told we haven't really talked about how it works。

 we've actually seen it before though in our previous lectures。

 how arguments are used in C and in those related languages， Do you remember what we do？

If I want to call a procedure and we' provide two arguments， what do I do？我得呢个 call婆。At some point。

 but I need to provide two arguments。我做右。In reverseverse war direction。So that A EBP for that。

So method is the first one。12l is the second one。ush him this， if you think about it。

 that enables recursion。他新のす。First second is key pushing arguments with this that。

 key pushing doing the call and how do we like a huge。hugeuge chain。

That our correspond to the competition center。你哋分。Calling Carly。

 eventually I'll actually fill up all of my stacks that I have and I end up with with folks stack over。

 so if you've seen stacked overflow something in programs or games when that break for something you're wondering what a particular that is。

That's whatで。Unbaled re personion or somehow the number of。

The number of stack rooms that you ended up with was greater than the among number you allocated to that。

Okay， so let me have some like proposed rules of discipline so we intend this more stacker to be this eemal。

 this temporary state of the program right just like local variables like a buffer and you sho something in you doing it and then you're dump it you don't want to use it again it's not a global thing that may be use later in the program it's just something that's just you doing something dirty right on。

So， we have。particular。Rules focus that I mentioned just earlier， which are that。嗯。

What you call something。So the way the stack builds up is that the lowest spectrum is low on that current。

 we're never modifying something of an earlier stack。

So we have like EBP and ESP and that is our world。And if we want to look at arguments。

 we know exactly where to find them and that's kind of it。中。If I am done with a particular。

Instaniation of a method。I need to clean up this document before I proceed。

 so that's the contract that we enter。So this ends up with something looking and little bit like this once you have this little program。

 it's really stupid called。It has a little method called view who calls who。

 so a you who and then who calls am， but it does it several times。

 and then am is this ridiculous program here that's recursive。

So let's look at what the stas would look So you have a call chain the tolipathy。

 you to recall who going to call am twice， but now I' at the same time we call am and then later another am。

And each of these am is going to call itself， you're going to end up with another stack painting So the way we kind of look like is in terms of several frames here so if this is the top of the stack over here。

 we're going to end up with。Iiliations of different environments for all these different procedural calls。

So。一般。We are in a predictive procedure called。Let me have our stack one。

It's the current thing we're doing， so we know the stack1 is at the very face or at the very top of the stack。

We know what Franklin responding to。Where we started？

So everything between EBP and ESP is our local library if I wanted to add one more。

 it just called push or subtract from ESP。En large。喂。中。

This also means that for every single procedure you have the setup code and the let's called the epipilo。

 this is something that we saw last time but we can kind of skim it over。

So what it's going to do is that it's going trying to create an environment tolish like this。You。

It's good to create- it's going to have a spectrumrum here where it has the base monitorer。

 it has the stack point over here， then goes who the chances both into P and ASP。

When he keeps going like this， up down， there's an am， here's the recursant call。

 just having food the stack times it's coupon and now this sub。

Proces here is done so it's going to clean up。It rules of DVP upside off and then it gets the old DVP and now the ESP is in the right place。

 the best that it can again。Now this guy here calls some different method over here。

 it's MI again and goes back and all the way up。So it's just like this is the intent of the staff to look at。

So everything that's in the color over there， those are local variables。滚。

Not depicted here are the returns。Actually， where would they be。

 returning Justice if you look at this？La it over here。Yeah。Yeah。

 so somewhere there's going to have to be returning this between these things， right？

The the other part。Where do they go。So're sharing this CBT over here。

 and then the next address above it is the return plan。There's always this pair。

And we're going to see this variable。一。Good。So if we dig into it a little bit more。

 so this is what I was to， we have this caller ri， the method that called us or some of us somehow。

 it has a set of a bunch of arguments we hear that is for this，For she that I wants to call。

 then pushes， it doesn a call， which pushes the return of your something。

And the first thing that the new method is doing is to。

So we do it's the first thing that we need to do if we're going to set on we're in like a new like new method。

 new procedure， like very new world going want to like say cool I'm going to like。

R some money and some kids them instead of a stack frame。喂。

There are always a glorious fruit that you can do with so you send suffering。不是。

We're about to modify EBT right， and we need to have some means of getting back。

 so we push it onto the stack。And now we're like， oh cool。

 I' not kind of it's money I'm going to create some like gls like 2000 byte buffer or something for me。

 right， so you just subtract something from me you feet。No， like you could be like， oh。

 I a coffee of people and before you create a little spectrum and so it continues。庄女。

Be your spectrum， you're going to have the old frame points right here。你后。

Save for register is it's like oh I really really want to modify EPX and I know I'm not allowed because somebody else would be using。

 somebody in this green， a what of a color is this undefined color up here stack frame this is going to use EPX so I'm going to push the old value of the stack before I start modifying it and then later when I'm done with this thing I'm going to pop it back off。

And then I'm like， oh， where's my buffer and my intes and my whole family of variables that I'm playing with then eventually。

I'm going to be like， yeah。I'm gonna call诉。My可 of个。Of the process or other procedures like that。

 so I start doing the same thing， I' course the arguments in reverse order of this stock。诶住 a call。

And you're like， hell， I'm in alive now， I'm going to push you to stack。Create some barriers。

 it's going to be fun， right？So that's the natural progression of thing。嗯，下出来。他这个太不够。嗯。それけまさ。

By looking at this， what is a frame pointer always pointer？

If you you're annoying GDP and you're looking at you to see a frame point your at。

 what does the frame point you' always point to？Which contains what？

So frameer always wants to do an old frame。This proveds immensely useful。

So it's just it's like a movie I'm doing all these like foureshattering elements。And like。

 oh I thought this kid of like weird're dev like I using the movie search a particular corsome and being a plot device。

This popular will come into hand later when here's the day。

Very pleasure to be very useful form seeing that。Oh， okay。

 but everybody anybody respond to those one。Veryurg cool， so now we know what's insideisfactory。

Let's say look again at this swapth procedure。做。Here we have a little methodote called Colal。

The dis setssive all the arguments for this familiar routine argument。Remember what often。

The pointers takes the values that the playing field and just switches the mark。嗯。

Let's look to help this would look back in。And nice should be。So if we look at what Col is doing。

It does there a sub。what is the trying to do？Chris space forward。Yeah， two local articles。

 but it's using them as。As parameters， it's like arguments for the sron it's just creating。

 it's like， oh， I need like， I need eight bytes here and then I'm going to be sh into these eight bytes for the time the two parameters that I want to specify for call。

Alternatively， I of。とませで。We the registers well in 32 pit assemblyly we're expecting this to be a part of the stack for months in 64th we actually expect it to be a part of register because we have so many。

So if we wanted to be a part of the stack， how could I have written this green plot over here？Yeah。

 we just pushed it。こし the大院。会我。It's just that as sample here decided like， oh。

 I want that program to be aligned at like 16 by boundary。

 so that means I'm going to take a slightly longer。

Assembly routine to do this so that I end up with right alignment because it' set of for cash and all things。

It's doing weird his iterations that it completely mental。去啦。

So that's the reason for some of the weird stuff you' seen。So what's happening to we that。

 here we have our stack lender， and instead to subtract it by eight。So we's down here。

And now I'm shoving into four ESP。Which is。Well， sorry， Chris done into here， four ESP is up here。

 of course two， this director here， and this ESP is right here。And now I do a call swap。

 which does what？W is to return it address and that and change the EHB。

 soB' done to rental with this resulting stack。Yeah。Cool， and now if we look at what Sw was doing。

 remember we looked at this before when we going to analyze what's going on here in this register。

 let's look at this setup and this finished part。The pro organ epipiloggue。What is happening？好似 b啲。

Creating a restock print， so we're getting a copy of oldDBP because we're just about to modify it。

And how do we modify it？Movevie is between what is the accomplish exactly a movie is between whatever about that。

I've created a new phase of my thing， right now I have like the smallest a in the world， right？能听到这边。

And I'm like I'm really really let figure。も回。So you。开时。So here any。

 we're not creating any significant factor。The only thing that we put onto the stack that's log GBx are you to be here is。

W where we push UV？It's one of the- now all the parameters are stored here。

 we're going to modify EBX and we're not really allowed to。

Our parent functions will be really mad if we modify CPX。

So there's the notion of caller state registers， the call these said registers。

 so in order to prevent us from messing up EVX or water computation of the parents，Procedures doing。

 we push it up the side， and then we do us with the magic and we use CPX and we're really happy。

 and then when we're done， we pop it back up。つらいください。And now。At this particular moment over here。

Where's ESP？Theyre present the same thing， and they're point through what。

To put to the old frame planer， right？So the old spectrum we want to get back so the crop operation decreases PSP by force。

 so now we're putting into return address， and EVP is now whatever value was previously back into our old spectrums if we have a return address and then return。

Let's pop that back offSB and we're back to the way we were。啊这个。Yeah， it's so cool right man。

 this is all your computers work， your phones， I it's how your phones work， like the new generation。

I actually taught someone who had never used a laptop。Not a lot。I had an iPad my whole life。So。Yeah。

 okay。Anyway，This is what it would look like， that's just  animator a little bit so here's our push operation we have here's our stack when we set things up。

 we talked about how this is get up to push these two arguments。

 actually pushed so we moved these arguments onto the。

EB and four ESB that put the turn address an our entering swap right what happens we push the old E this stack。

And notice how90 you here is planning for some spectrum up there。And ESP punch right here。

 now the next thing happened is we move。因对对。But you can be now point to what east be 20 right here。

 so this's just the tide the little stack I on here。And then we push Epx。

 and I'll use these down here not likely because of push。Hence we have all BX。

Well you were about the modify， we have our new frame， everything is happening here right？

We do all sorts of stuff。So what do we know？Remember this from the。Get the two variables。

 so although we get the variables although it's almost ADBDP and 120P。

 which not makes sense right because we know that the fairper is here and it must get past an old。

 it must get past the old fairper and the return address and then end up in the。

Last arguments for something that。And then the next one over here is 12 Ben1 A and so forth。

And then we do all our stuff， and then finally， when we're finishing up。We're going to。

Be in a situation where we pop off the EVX over here， so here's the EVX。And we pop up the EBP。

 so here we pop up EPX， we pop up EBP。And now he used speak quite a very address。Here's the thing。

Here's the caller says and call these things have to。G bX。So we don't have to go to EAX， in fact。

 we're expected to monitor the AX and as is said the avoid function。

And DCX and EDX would monitor that will so if the parent function wants to keep those。

 it has to push those things on this sacrifice。Okay。

 so here's the full disassesceptible 12 at the beginning of the course。

 shown you a slide like the do can you go it。喂。反正。Or whatever it is of other thing right so now all of a sudden I'm like。

 oh， firmly makes sense and you're like， oh， this is so cool， this is when new life。

so you can go through this systematically in your like GDP in your mind and it will make sense。

Was that just like a。You just have a your kind of reaction if I ask a very short question。Okay。

Anyway， so。Now that about。诶。Constructs we just about how memory works。The whole course that then。

Any questions so far？You feel kind of well versed on， right？So let's look a little bit more at。うスタ。

もうちょとかだ。そう。If I wanted to allocate some memory for。

And the interior that I'm using that not part right theister or even like a little bite or something。

系咩人度。Sotract something from mine。From a second here。So imagine this is the code。

 you have here a code called Ad 3。It's the most boring code you could probably write。

And completely load it because its only purpose is to add three to some number。

I have no idea why it would be useful， but suppose this is what you did and you said here he。

 I want to add have this local variable here from local X。

 it's a copy of the input variable and we know four by done and then's look at the thisassecent and what do you notice？

Yeah， it's being completely experienced， it's like an am executive right it' just like。

 don't mean let's just get 24。It's like the first rule of government spending， like why if I one。

 when you buy two， why is the price。喂。So yeah， we just decided to arbitrarily e 24 vis for our four by。

Sometimes does it makes sense。Ofice is。It has to do with alignment and other things that the compiler is thinking about。

 but there's actually a little bit more that's happening here so it's using part of this for some other stuff on this stuff。

 so let's have a look at what that is right。Notice how。It references this variable。

So we have a choice here we could say like， hey， I want to reference this local ex as speaking something relative to my current s。

Actually， what would I write if I wanted to make there to my current stack， how would I reference so？

wasn my。嗯。So 24 bys above ESD we know we have。你てて。这 here。This allHello。So there must be 205。

 so I start to say 20。this is USB and our would get。Or people deal it，' like， hey。

 I have this frame over here which is kind of clicked here at the very bottom of this acrom。

Remember this is Australia， so four months away from that is my local variable， so if I say here。

 hey， minus4 DVDbT。I'm representing Copo。When you see this in code， it all makes sense， right？Okay。

因为 so。Let's look at some other things， here's some， here's the college maybe， the increased case。

I noticed what it's doing here in the assembly。So this increased state here is supposed to accept。2儿。

And Im starts to slowly。Unfold itself， why we。Why would use 245s， why would we use use four or push？

We needed a little bit more， we didn't maybe need 24。

 but maybe we need a little bit more what we're doing here is that we're settinging up the arguments for the next call and we're doing it without calling push。

In fact for doing what？What that happens？We put three into four yesterday。这个。

F bys above various these。So that's the first or second。Second right。

 the first argument just going ESB。And that's what we do here。

 we here we get the effective address of what is system remember this？The address of。多出来。

And then we move here into theX， and then we're going to move EX enthusiastic。Remember。

 we don't have memory to memory operations， so we have to use the Act as an intermediate stock。

So going theX and then I one the DSSP， and now we've put tier two arguments in reverse order onto the staff。

But we already allocated another which。三咪。可。不是。不佢。I see one person running ahead。

 I you wanted to meet people asleep。I love to see people that are staring。P what you doing。边个新温。Okay。

 I'm hoping we have some people to think out and then when we're done here， what do we do？

Get the return value， which is in register。Yeah， okay。I know we actually。

 there was no real return money from the increased pay we're kind of create return money。

 so in some whatever was in E axis is going to be forgotten but。

Weve program about here to see program but we're returning our own because we're a three。

 we're supposed to return inteture， so we set up AAs to include。

Whatever it ist what they do is this local X。So we take the value for local collection remember our friend minus is 215。

 who lose theX。The return。It's an upper called lead。你啊。你诶。Partデピ just。とおしたけとは。

I'm sensing abundance of energy。Anybody else with here？That's soでね。Yeah ok 好。

This will be far more fun， I'm just going to set in the pillars for。用了。

So this is second last thing we're going to do in assembly， so in fact。

 we are doing three lectures worth of a full course of assembly。

This is supposed to be kind of like a lot of stuff so who're just like， momom， this is fine。

You're goodcha。Good， if you're like absolutely。嗯。Very。And this will all real。

So one of the things that we glossed over was。These kind of compounded data types。

 remember we had like this ins and possibly flows and so forth。

 But what if you wanted to have an array right， And now that you've done bomb lab。

 you kind of have some idea about how arrays work right Some of the phases had something were going on where they were using。

ESI and DPX from aho and all that stuff they you're like what's going on and really what's going under the ho there is that it's accessing a array right？

So there's some assumption that you can access a sequential memory。Its a part of un array。

 the money actually represents raised and no。我时。I asked for an inurable day that has 16。Bights or in。

Whats it mean。You have a pointer to the first address。forため。Right in see， what does this give you。

 does it give you 16 bytes for four integers？这是。64， so it gives you 16 integers worth of data。

 so it's 645s。In success。All with this one。嗯。This goes knowledge。look at numbers from the heat。

 we'll talk about the heat on large。This gets 256 consecutive buys from somewhere in the heat or tenth point of good。

 you would call it C。So remember the basic data so I about knowledge on this one。

 the basic data types are in bias and character and so forth。

 and now we can try to compound them together。So in general。

 when you learn an array in C is's going to look something like this。

 there'll be something called a or something， this going be a length， and there's going to be a type。

So what I will end up asking the compiler is to give me a consecutive array of consecutive sequence of Al。

The size of my data to like four5 or eight%。哦。For Car during 1， I'm asking for 12 characters。

 so I want 12 bytes in memory executive， and I want to point it to the person。And here in25。我。

can reference like this。If I want a double， three remember what that was。The double was。你班脆嘅食。

Three of those and why did this one next？嗯。Okay， so three character。

And each of the compared to be assembly is four bytes。Veryで。

So if I did the same thing on the sense its for architecture， and I'll be trying to provide the data。

Co。So， heres什么。I figured you'd be asleep by that， so I try to scramble and make some。

To impressions of walk。Anyway， so if I reference model of four。

What is the type of this thing here and what's the value？ポてワク。It's's an integer， what's it all you？

それそれいいすね。What's that over here？Whatする。In pointer right in pointer， good， what' about you？Heい。Okay。

 and round plus one， what does this mean？Yeah， I'm just referred to this file here。我。

As was before because it's like in terms of inship， right， so is it what happens？

In pointer in points2。Ex plus four， okay， what about about 5% vow two。Thank。

It's another import error because this is the adverse offset thing here because an import error that good。

 what's the value？Ex sayOkay， round5 is an。And what happens it's just an injury。

 what happens when I type and see that I want battle five？It's， I don't care， right。

Gpopular not very popular。So it' it's gonna be fine。 so the value would be。Okay。

Let about start off this one。Is an vintageteger in puner？In you're in。哎 yes so good what's outよ。翻。

い机费で。It's fine。 Yes， so it's the second one here。 Okay， one design is。咁张后你。Good。X plus。before。Okay。

 so what about the right here？Let's say that I want to make it a little bit more complicated。

 I created a data tab here called Zt， which is just a five integer。

 just a zip code written in five integer。 is。是。I will say that appropriate a lot in this class。

Just because I don't want to do something。So let's say that we have CMU MT through California。

 Berkeley， here in the zip code for fund institutions， and then I'm just going to find into race。

So suppose they are located in memory links。There are 5， 16 so4， and then immediately after 536。

 there's the next zip code and then sampling thing for the work。所。When I type this down。

 when I say type de， really what's happening is that the preprocessor sees to look at it been like。

 oh， zips in you mean like in Sam5？Five inches are thick that are representing zip but same。

There's no guarantee that these things are going to be actually aligned in memory。

That these three zip codes are actually going to be consecutive， so the 36 are here。

 could be entirely different， you might get misalignment so。So if you think about。

 now the operations that we have presented here in assembly。

 and you think about this arrays and the way we're representing again。

 now it starts to become a little more clear when we had this weird notation for address and direction。

The idea is simply there's some beginning of an array and there's going to be some register here and then of course instance we have like four element array of it right so it's like four integers in a row so I'm going to have some register here that's going know the start of an array usually it's like ESI that's say depth for now and then I'm going to have some offset which is going to be how many integers do I want to go to like go past to get to my index it's by index。

买不。啊。So if I want to access an array， suppose this is my method over here， it's called get digit。

 gets theun digit from the Z that you provide。So like the third dig from does the code。Right。

二のか持って続したな。So here's CMU or whatever participant over there。In memory。

 here's what the assembly code would actually look like。Really compact。 first there。对，就是。

Take the pace of the array and takes four kinds your index。

I'm going to return that into EAX because that's what you're going to return and that's it。

That's the entire limitation of this。So natural， right？So wasn ba。

 this is what it the said and let's look at it now mean like an array loop for instance here we're going through every single zip code character and we're adding well。

 why？我な。So let's look at what this would look like in assembly here。你听。Some ra。

It's going to be our iterator here EX start this part0。We add one to。This后 thing。

Just look at this plan， how much you accomplish in that one lamb of code and the one lamb of assembly。

You add one to the address that consists of register that has the rate base plus four times the index。

H up， and then everything else is just boil the fed stuff like add one to the AIX。

 you could use the increase operation also， if you compare it five。

 like am I done with my little pole， I'm not done with my little place to go back to liver pole。

An alternative way of doing this。So years point。Instead of the， so suppose you look like this。

 there's some end point here。嗯。There's some way for us to terminate this look so what we're going to do we're going to start with Z display through the first dig。

 which is what unraal has done。I we just be increased。What it points to so the digit itself。

 and then we increase the pointer so we go to the next page。

We we're going to do this until we've hit the file dig of ZNter。こ時は参歩にとしてもた。

How does it compare with this？😔，Be lo and behold。This is what conversion actually happens in the hood and end up with this。

They looked remarkableably。Whats the difference？こでこ。Yeah， so what money？因为我摆了。

Which also means that we don't have a four thing， we have to multiply this by four。

 and how do we do that？Yeah， if by increasingly quite， that's going to want。

Just everything scaled by four， everything else is done for。But in other words。

 pointer arithmetic can C an actual arithmetic over recency almost looks the same like they ago。こ啲。

So there's a duality between lawyer。Any that walks up the room and write a corner way。

Now here's another question， how do you think a twoD？And tomorrow moment。

 suppose we have the superal right here it' new part3。I guess to make a choice。

 how are you going to take this nine things over here in place money？Athronum is incorrect， right？でい。

The array of red。C。It could take diagonal the compiler feels like？Yeah， like today， I'm grow major。

 really real major today。And I know like feel like。This not our accessible。

So It going to make an arbitrary choice here。For whatever reason they chose that it should be a ro g。

 so we take the row here and like， what on？Sp of none here so they're going to be consecutive in memory。

 but robot。Now， if that's the case， how would we traverse or find an arbitrary cell？发括 to do。都没什。

So烦 figure the way。My favorite graphic。So it's probably a dunk meme by now。嗯。So。

Here's a little way to express。Well we're doing， this is our two dimensional learning。

 it's a bunch of zip code figured up right so is this causing kind of win the re structure。どうしたく。

We have a first code and then immediately following that there's the next one and so forth。

 we guarantee that there's going to be something。不到我。I want to find cell I。

What is my formula for finding out like one day？Well， let's start with something slightly simple。所以。

The current role， right？租。Recall that we could think about the zip code stuff as this being a two dimensional。

 so I could actually write in EGA 45。And it would say it's four， five elements digital。到。1，2，34。Okay。

嗯。そ么谁。Here's the more general not for it， so this is our you got the array， in word packed。

 we have a row， we have our columns to so forth， we keep going。

 we can have multi bit dimension array row。And we're going to need k bitetes for every single。

So we can't here what the。今天咪。Whats size of this。ペコピ。再次。走。The million in a。

So now I'm going to take this beautiful yellow thing over here。

 and I'm just going to change it into what。C uses to refer to different variables So the top left corner is going to be  a00。

 and the bottom right is going to be a of R minus1 c minus1 start cutting from 0。

 and so let's the last number。Still looking for a formulaly at the P D。So I。

What what we would need to do。If understanding standing right through for the beginning of this spray over here。

 every single little cell here is paint bite。さ村さ社はで。いしさん。There's something in that order， right？あ。对。

What some of all the suggestion。Maybe ever？这问这人。Yeah。

 some like I think youve got heard of kind of if you stare at it for a few seconds。

 I'm sure you allll think the figure out， let's just do it okay。

 so let's just start by figuring out how to get to the world well we started to find the RA base here which is capital A。

And we have to walk。A bunch of ropes。 How big is that wrong。Yeah。

 seems okay okay there's see calling and there's paid for sell in there。

 and I have to do it one I of these I have to do it at times， but keep super sharing。

So in other words， here's a， here's my arbitrary role that I wanted。

This person here is going to be eye。Item C A plus At C times in this case4。Okay。

And then I wanted to find the James element of that row。This date column there， so I just add。对他退了。

我得得得得啦。他それはやね。So is the first one I have。So不てい。I simply go over here for finding two dimensional axis going。

Finding actually here it's a computational different index， and that's going to add that。

 so this is how you would access the index element of under here。

So we've found the general purpose over here， so in other words。

 the cell that's located at IJ is at this location here at memory。



![](img/303a00feae23a2204d223292d6a3a114_9.png)

Do you remember the tattoo from that earlier person？



![](img/303a00feae23a2204d223292d6a3a114_11.png)

That's that one just slightly you wrong。そう。That actually covers anything I really want to teach about assembly。

嗯。s a right of time for questions， I'm sure you're offend， oh on，'t。What is it memory dream？Well。

 is it or why is it not but why is the memory not green but by PC programs you have to register？

The whole thing is kind of supposed be green， so you're saying that because of the second harder sub。

I'm going to take this as kind of like a late tense。

Passive aggressive criticism of my PowerPoint skills and happens to the guts。

Is the uniformer not decide by getting yours to OD taking in？

It is probably supposed be supposed to hear at 1 AM。When they were scrub to make a lecture。

 you may not have noticed this little red do here and you thought it was like a primitive thing here。

すな状ア対スく。And you President of Grey Co？咁告翻。Or describe me an anonymous note next time。

 make sure you've put everything to。嗯。More coming。Happ to is any type of common。Yes。so back to the。

I noticed that like when that you're changing。In functions that'll add。there's all this extra？そですた。嗯。

So I've been trying to fund the。Actually answer to that question。

 because there's a component number of reasons for it。 a big in is alignment of the program right。

 and the alignment has to do with the fact that if you think about。好。Operations happen in your CPU。

 you're retrieving your program as any type of data from everything， and if you're retrieving it。

 you're actually trying to achieve a little bit more than what you're doing because you think that things are going to go in sequence。

 you think you're thinking about the locality of access， right？So's you true of the whole stuff。

 you put memory and you want to make sure that it's aligned enough so that when you're executing things youre。

You're not trying to do special instructions to kind of like let me get these third bite from that structure。

And you want something that's kind of more working at the A or 16 by boundaries of work because it's more efficient than CPU work with that operate。

So the part of the compiler optimization framework is trying to make sure that those things are aligned like that just to make all the operations simpler。

 to make cat more clean and the effort to make everything faster。

So that's the kind of long lineed answer， it's kind of the it's the mechanical output of a very complex optimization problem that's being solved by both the CPU as well as the compiler that results in this ridiculous science factor。

Now that's one part of the answer， and I think there are more parts to。

 one of them I think is just pure gl。He's like， why not？2000 bys right why？I don't particularly know。

 sometimes I look at it feeling like that is so absurd， make good say extortion。

 it feels like you're doing time America。It's like really。

 I don't understand the full research butve been at least online， the part of it this very。そさ。No。

 no no， I no no no， I'll put it on the exam， but Peter said was going。One does。So Iison。

 this is a great question。I'll take a look at a bit more。我不是。No， okay。

 so stay tuned for several things， one of them is。Possibly change in corruption to an alternate location。

It's not materialized yet， I haven't seen any updates on that maybe that we move to one room adjacent Jason keep up on Piazza。

 feel free to ask questions it was very lonely there but both me and Aaron we were just there with like a big bowl popcorn linked。

Nobody asking questions， feels read to ask questions it's fine， it's supposed to be fun。

 there would be a b love coming out hopefully when I to my bed and we'll have a similar kind of a PDF explaining what on earth you're supposed be doing。

I've updated via that there's a shared Google Drive that has these PowerPoins that you can access so that when I make them they're competing in the folder you can just see it right away。

 there's a YouTube playlist that other like who adds videos as I upload them。

 so you can see the most recent videos but you also access to the previous playlists period or incarnation of this course you can。

You scout ahead and you're going get all the oxygen you go into class。It's like E E。Or yeah。

 do whatever you want with it， other things to look forward to。没有。

And office are today warm to show up， and Aaron is hosting something on privacy and H medical。

Any questions before we close？あ今日わけしなんだろ。多尔过。

![](img/303a00feae23a2204d223292d6a3a114_13.png)