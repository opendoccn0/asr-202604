# 【全集】埃默里大学-黑客课程-计算机安全与漏洞利用-中英字幕-p08-Lecture-8---面向返回编程--BV17YQmBoEG9_p8-

No。の期間？外边。呵呵呵。ご。啊。How is Mr。 Simon drawing？为什。そ有したけど常そです。It was this week。over the point is。

 did you like what you saw？你咩。ご startedあは。Yeah。So。嗯。

Where do we talk about some of the more advanced things that we？But we're actually left off。分 spot。

什么都没听啊。where we were。Or twoition cool stuff And anyway summarize were doing。

I think least some of you were here。Asemble intersection。先て五？

you were exploiting a buffer overflow and you would like jump back to your code and run it with some Martin that you were also passing Yeah。

 there was something more complicated。Call the system。你那个。啊，你们就是。P to own。てだ但是。Right。

 it's not a She per se， it's like just an argument to the system。

 so instead of actually us providing machine codes to the application。

We just it to use some of it's preexing。不。え？これち。Effectively like I said actually。

 you were just in the middle upon system that this rural garden。And shes like， oh stay good that way。

And the trick that we needed to do there was to say that like。

 well we're actually returning info functions that are actually calling it so we needed to worry about this shift。

Remember the shift in it food make is4 A？All right 응。就是保们。Does call in？TheYeah。

 I'll push you something at this time。还有证。いた。So we're off by four pins and the arguments are meant to be at these locations。

 AP， follow these consumers make。Things kind of look the same。Now we were beginning to do something。

More fun， remember we sat down。Or I joined you guys in sitting down。

And we started to make a little overflow。嗯。We're successfully。How the program run system？

I get to go and动 put。这个告。You didn't remember what I was going on？He is archaeology。Reca。あお。

What happened， we run system， we actually made up program and had extra privileges。帮手。And we can。

Why is the world's so unfair？Weve got no extra access beyond what we previously had because we ran this thing asEmer。

And they're like， shell humor。And yeah， could it like back。

But if we're actually running a program that run into the context of root。

 and for most of what it's doing， it's the root village。Killing anyone。

 inspired anyone do all this thing， crazy stuff。But there was this thing that when sponsor Michelelle when they call system。

 actually what system does。Its that it calls exitic V E on the following。 Sorry its mine。Note then。

It does the following exit system of like。Fluugal doo。

It's the same thing as saying S spins that I say it's minus to C Pugal dofo。 So if I say system。

Bice aids， which is what we did。 Actually， we did this。 and then some other crop here。

 It's going to turn to do businessice aids。Slay Venus H， because that's what it does。

And remember that beicess is annoying in that it's a she。When it realized thats being run。

Under kind of root context and not by a root user that is just going to shed those extra turbuls you can go back to that originally so the first pinisage over here is just going to ensure that I'm Dimer and then responsible sponsor to Michel and that She just knows nothing else and said。

 no， you're just a steammer guy。I have gained no superpower。这就这段面。我 here开 phone。Well。

 we need to do something about this， of course relentlessly we're not going to give up right。佢啲啲。

So I mean， I think how much that。こルか。We won recall that the reason why we're not running a machine code is because。

there's a protection， protection works how does the protection。那。Yeah。

 everything that we are able to inject as data is not going to be executed for machine code。诶 either。

It'spututable or its readable， never felt it once。This was kind as the way to do。

We have just started to think of away forward coming。はなてしてれ。没生。

The environmental just at the bottom of the stack， it's not only key。Yeah the they it over the music。

So the means that it's just a copy of the information that's there， even if you're read。

 it's like we can change to whatever we want， but it is not what the operation uses to determine whether or not during this user。

 it will be very nice for accurates because that was okay。

 I'm sure at some point that was okay but it's more kind of that would be like how micro cry design is off。

It's not the case for Unis。Why do you do this。It's power savinging， but I'm teaching。不行。嗯。All right。

So。We're going to need some， so that's an idea， but yeah， unfortunately that's not going to apply。

Any other idea？Backathroom。bathroom。太老。S like moving， terrible moving。I girl。

Does the row nature or column major？哎你问。Any ideas， well what can we do like so we're able to redirect the program to go to。

Places of COta already exists。You maybe like in the user。the program I uses is thein。私し一いです。

The things that we're in the particular program and we're stuck in that program context。

 that program cannot actually inflict anything on any other program in the system。

But we could run up something， well， we could call a system and then we could maybe tell it to run login or something。

 but by the time we' were there， we've already shut all the extra privileges that we could have gotten。

那怎么包？Yeah。He the edit quotes and hell by redirecting to a bunch of others。ど者はした。Very。

What are用 a piece。This Spanish out code that we here before。So you piece it together by。The very。

Dumping the different points in the he that combined with me。你啊。Very very question。Yeah， so。诶。

Should have brought my charge youhu。Anybody have with else Chashire？嗯。

Let's think about this a little bit。So we're in a situation where our expert looked。Like this。

 right we had。呃。We the systems of。The system。Under ground。And then we put our argument here for NS A。

After it's finished systems， must put something else there。What的。我 broke the name。

Iupp suppose instead of this being persistent like printer。我看个。It the system and number one。

So the code print depth and did all stuff and it created its own stack frame and it had a life of its own and everythings straight there to the left and then finally what' telling you that。

What would it turn to do next？Ultimately， print that mustard tu。All good things will die， right？

So it will return and where will it return。So however。

 we got it to print that must have tor because we returned into it so that return came up this parameter。

And the first thing that we did in print was the push。We pushed a register。So pointer。

3 point north through the sky and then all our variables close stack for we color the kind we doing a all the start meetings before for us。

 and then ultimately the last thing we did the program was to hop the frame pointer off。

Inturn where we were talking to。嗯。Ce colleges。Okay， this is going to be maximally annoying， isn't it？

这嗯。先个方样。The point is， but the point。ワですかね。So the sequence of things that happens is that this good dev art。

 new stuff came here about， this became effectively a frame planter because good push here。

 and then we popped that off and where's our return address。那报证。我嘅。The next thing on the stack。

Franklin so the four As。Is there next？不たんで。So you're just proposing that we committee maybe chain together different things。

 whatever if it didn't just want to call system and wanted to call some more stuff right for stuff out and like maybe have a little game or whatever then call system right？

首先。In some sense， we could call a function here。Theys different function here。Right。能。你。

The completely is clear。Is there anything here that would break that， I mean。

 why would that not be allowed？You guys are very skeptical is it because I'm cynal？嗯。

This is something I'm missing。So there's nothing wrong with that。

 this thing here if there's another function we would return that， in fact。

 if system fails right here。You're going to see a segmentation called at 41414 because it's trying to return to that address。

啊肯定这是矛腿。This is actually a fully flexed keyboard。If you hack this thing so that it actually sense other。

S of the key codes because it's just some of key codes for like next and Brad。

 you could actually take over so much presentation and type stuff into the terminal or rubber ducky them could of rubber ducky。

 a little USB device like a USB keyboard， you plug it in， but it pretends to be a USB keyboard。

gets plug in， it starts entering like control the escape， open a command prompt。

 down this stuff from the internet center， maller， close the window。

 happens in like a second or something， so like go to the dentist put something in and yeah。

 you want that come here。So you can do that remotely， if you will。So over this thing again。

 there's a little bit of encryption on it but。That was a little advertising break back to the subject that hand。

So we could put something else here。嗯。I this to somewhere else。How often should we do this？

would the problem mean that you have to put the argument？Yes， the next thing returns to would be。

The string inate， he adds herself were vi to look at it， so' kind of like in a weird spot， right？

So effectively of what you managed to do。Is to interleave the following here you're able to。Say like。

 hey， I want to get to like。System we can even say like first I'm going to go to like print off and then I'm going to go to system and then there's the A4 print app。

And then the arc for system， right？If I need two arguments for something I print that well。

 and I'm in bad shaped。All it。Yeah， it's kind of。It's kind of vi like this， right？

So it can call two things， the fact that it focus determines the。Right。How is the useful？

What would have like the call。FSA is going to shed privileges if the effective use already is different from the。

Bally right。So if I call the function Seu ID and say like。

 obviously I just want to be rude I dont feel like feeling。对。Its a def height of a character。

 I don't want to just be Brook to I really am。東京の育会長。So satuate the satated zero。

 I'm now fully administrator， so for public business States。

 they' this roof that wants the shoulders。So it be nice what you call sattuity。Systemally。

But the argument is accurate。The user rate and let's like four zeros，3 up。So ideal deal。

Exlo for what we want to do。 It looks a little bit like this。 Here's Heraium。In here system。

 and here's like zeros。And then arguments for system， And this is like。I guess spinness ages。

Thank you。This is what we want。And we be check。😀Yeah。Right。So。Why are we restricted by two？😔。

We it just because we running for argument。Suppose instead of jumping to these positive areas。

 most be can。An in or maybe two instructions that would get this run。中多呢度。Graciously gives us a life。

showThere are two instructions though which's going to run。Can we somehow expand and not just have？

To close again。这1就来。Yeah， if this sort like an actual shell because that's kind of what we're doing。

 we're doing all these jumps， right？But we want something similar to like a jump， right。

 what are we trying to jump over？But they're on。The start。嗯。They're understand second very。

Pop up with that， for？And we want to somehow。える。We went to silently analog。不。是我。

What does our hitman do。下边来 time。There we go。So。Our magic command。

 if we were to be able to ask some Oracle for our magic command to run， would。

Pa some of the stuff of the stack， because we can keep writing。嗯。

So hold on what does this look like to we can put in here。

 we can put in here like here's an address and here's an address and we can here's like an argument。

And we can keep going like this。不。That suppose there's one argument。

 And we would like to keep going with another。是出口。我不是。What do I need to fill it？

 So one of this is going to have to be like。嗯。嗯。Yeah， what is this。What is Park predictive？不我就是不是道。

It's meaning that it's like。It's a pointer。To some part of the program let's say pops it EBX？

Here's somewhere in the program where this happened， somewhere where you can actually execute that。

How would this be fruitful？Oneで。This means that we've already going to。

Don rat and we've done rat into this address here， so this is the next thing on the stack。

 we popped it into register。How do we get back to what two？😔，Do。So we said in a register。

 but some of we wanted to get back to what we were doing， what the of this。Go to the next。あるでしょうね。

Because we've effectively now listed a whole bunch of things and whole bunch of arguments inter between them all things we want to get done。

In fact what we didt know is that we moved into part of the program where there was at least one park operation and then whatever else。

 right？That would lost control。关会权。本と。There's pop operation after that。

 there's something that we actually want。So this pepper push， right？

You wanted to post here and that's like magic。Until it back。

Is this thing likely to exist in the program？You pop something？

Would you magically push the one value that youre？But you feel entitled to have some memory。拜拜。

So you need this？Suppose this something here， what would happen？我也不道。

So what have we done here so effectively suppose that this address over here goes to a part of the program where we have a pop。

And the return。Now what's going happen is you'll be like， okay。

 I'm going over here so all my back fundunderers right here。得得。Fox always makes this sound。

And then we're into this ad over here and we call a rat。So can return for this address。어。

Whatever you accomplished？argumentIt jumped over the argument so we can keep going with our stash of illed。

Pros of。お。You guys have dis inventedvent it。Return or program。本当？A good。Not bad from this work。

So what what are we doing， So let's take a little。Recap here， suppose to have some。

Other function over here a function。不记问。I in fact can string copy which has two arguments。

ItSt in the source。So it means that like if I wanted to return to that。

 I wanted to have a chain that looks like string copy， a1， arc2 and then。Next up，So is this correct。

 what is wrong with this line here？What's wrong with this like？

Is this going to be interpreted as argument number one？What' is missing？Something in between， right。

 something so that it becomes8 DP， right？problem。Just heard before。From student front of you。

 but we returned into it， this was the base of our。That's what our that， right？

And so now I'm just going to push EBP over here， and then it's going to go AP is the argument one。

 called EP arguments have two over， right？So we were seeing that so much of this AA if we wanted to get to next stuff。

What should the point。And if it's pop L， EPX doesn then return。

 it's going to go and it's going to pop argument one off。And then return to argumentgu。啊。找方法。Oh。

 pop up right。Coha， so now we can get past two arguments of fall， this is pretty generic。In fact。

 one can show that you can compute anyuring， this is tuuring complete。

 it can compute any computer function。With nonexecutable stock and everything like maximumim protections。

 you can do whatever you want that a computer can do you same return。Yeah， it's fun to me to have to。

This is how actualists are done today。So。Let me in in for the few slides just to give you a second view of what we're doing so work here。

呃。And Joe a few， so then we' just want to write an next with this， good。In fact。

 you're going to turn to the system business again， we want to get that system to work。

So somehow I want to get full privileges。Okay， so fitness age， this is all we're me to talk about。

 you could plant a bitus head string in your buffer， you could find it in the memory somewhere。而听啦。

Wereuse equipment of stack。So this is what we did last time。So there's something new here。

 here's the way to this。Then says over into libraries。

 so if they want to find a fixed address if that library is。If allocate a text address。

 you can just always use that function。诶。真的。是啊。you here， here's another fun thing to show you。

Because of obsessive hacking。Lux libraries and actually many others。

They're trying to make it harder to do this kind of return proipy thing。

The way they did that was so like。Let's allocate all the lever stuff so that it hasn't no button in yet。

I because。We know that。An impedlement for。So indeed， system is actually located at。そけです。

For this poison is nobody。There are a number of little engineers。Soの last。So have a look at them。

What we you do。If it so turns out that the argument。To the function as vulnerable。

Contains a pointer to the buffer that we control or contains something that's useful。

 maybe it's just not abundant to a business nature or it's probably our buffer。But if I just copy in。

Opens of As， I guess at the beginning here it has to be fitness age。

And then to put in the of the system， the last bit of which will automatically be zero because string copy。

I'm actually good people。嗯。They nobody idea that they would actually do that right when I mean this can happen。

It's more of a kind of theortic overol， right？What would need to happen here is that somehow magically。

You could。If we get by with one function， then we found that system was not enough。And the。

The first argument。So this is actually showing off an export against one of the programs that we used to use in this course。

And it just so happened that it had a really simple explanation。

Itive to show the kinds of things that came up， so the first argument the actual function contained everything that you needed as an argument to。

Is this showing that this all thing here？There are some fun trick。You remember。

 I told you that they were off by one over4？This is how they work the null right here over it's usually an old frame pointer。

 so when over the old frame pointer you've shifted all your stuff into your stack and then all the references that are made after that are all over the place。

Either in this spectrum or the next spectrum where your face once is solve post screw。

So this is kind of what we're getting where we're going。

 right we were saying that like we would like to have set you ID。We'd like it to be zero somehow。

 and then we'd like to resist them。Within the States。

And we encountered the difficulty that the centralary argument had to behold zero。

And then we found them like， well， okay， we have this thing called pop up rat or popre。

But he has be lifted。But just allows us to go in here and say， hey。

 you' set guilty and here' supposed to be one zero。And then there's a returner just working。

 and return just actually it's going to be the pop pop branch， which is going to eat this。

I guess if it's just popright， I guess， then it's just going to eat this and then go to system。

The system is going around the descent， and they thought fail wouldn just with the access first it's been really。

So。Let's。Do this。So moving my question up to you is。About these zeros over here。This is gone。

Here are my four zeros。How on earth。Oh pretty good to hear。I donな。Calling on all available。你 like。G。

You could like to try to register through something and then push that。So the issue is that。

By the time we need them， we must have returned into sattu。part our chain。

And eight bites away from EBT at that time。The it before here。We can't really put in a register。

 it has to somehow live in the right place in the staff。

And we're a little bit limited because we're kind of like。We've taken the program。

 we've shredded the pieces turning it into kind of a ransom note and we've just kind of orchestrated with the two stuff that we wanted。

A by the question of under Congress？对。这た。嗯。就。We're reusing things that are already in the program。

 so it's not as if we're going to find a research that's magically going to be like， oh。

 rather than zero at an arbitrary location on your choice and not return。

They're bound by much smaller exception。You're bound by anything that ends with。Right。

Which is a one by the instruction，3。So if you're actually look at the program。

 and you can find C3 and find anything that precedes it。

 and all of those could be potential instruction。Because you return to them。

 they do whatever they interpret to be doing and then return。And any the case。

You can chain them together， so that's where our power lies。

And we're going to chain together steps to create。4， zero。O了。不是说。こ there。経件？

If have an orura or an exclusive or if you get lucky to look at your here right？

But it'll be giving me a zero in a register。And someone needs to get that registered to get to exactly the right memory of this or somehow deeper than the stack。

And the problem is that as soon as I in my chain， start to push stuff onto the stack。

Then once I return， then back into the return mode， right？簡単から。I'm stepping on my own coat。

Call a friend。There's only live like share。我設定。Itcent。T push。Ideea。How would I tell that。

To zero into some places。If I could call whatever code I want。Any function that I want。

 any library contract that I want。So doesn' know end。各の关。What would I want to call to generate。

 let's say a singles here？去中国嘅。No copy I here How was copy。What does non cookinging do。

 so this is a good thing so' let's open up shell here。I would just with man， mem copy。

Smankovi is in the library。The amendment has to be library， these is somewhere。

 if it is used by the programmer hacking， then there's going to be a POP reference for it。

 which that's no all but the program lit。So we could use that as an actual address。

But it' three arguments。It has a definition source。then the side。So four by number。It。

And enough itself probably is the content in this one zero。😔，Otherwise， turn to copy like more that。

送结个。This is more likely。But suppose suppose I wasn on an issue。 Why would you be cop。

Find some place that has zero， which is ample， there's so many bit of full zeros。

 that would be our source。So is our destination？嗯。Where do we want them？RightWell you' welcome。嗯。

Yeah， so on the stack itself， right？So we just put in the pointer to the location on the stack where we're executing。

 where we want。To get zero。Right。This would be awesome， right the problem here is the。The sizeizing。

 right。Because we don't want to just override everything in the world， we want to keep our chain。

 we exactly 10 or four if we could。That's。特味だ。Anything else that might talk to you？我记。

We answer from the spring。佢家。What does string on？That's going on， man string copy。string of copies。

 a string。This came from some source to some destination。Now， it has something called string end。

 it's is similar to my copy， except it's not funded by zeros。嗯。So in fact。

 it's going to turn it into the first era that you see。でみます。But what does it do？Chaact memory。でて。

It interprets whatever a we should put as a source as a string， and suppose it's just fault neuropis。

So that's the empty， right？What is the emptyphi string represented？关。One open。喂。So in fact。

 they will copy one mobile to the destination editor。W three is exactly what we want， right？そう。

So hold little， we have some plan here， we're trying to tie together a number of things here。

What do we want to do， So we want to do the system business， but really what we want to do。

 so we want。Set your idea of zero and then system business aid。

And the zero thing here we're actually going to try to do like a stream copy。

Stack address number one， zone zero space， machine locations， zeros。

And we're going to do this four times， right？So we want to do this and that and then that and that。

So these are consecutive locations and then set to it end it doesn't matter what we're putting here because it's going to get overwritten by zeros。

And then we want to do system finish says， well， so we have a number of things that we want to condo。

万号とある。I think it's time for to could。A woman Co， we have music。Right。

What's most annoying about the music' two things annoying but the music， if you don't like the music。

 yeah， tough luck， I know it's annoying， but the second thing is that。

YouTube has all as the copyright protection stuff， that's like， hey。

 you used 10 seconds from this song over here。

![](img/993c0209952b00a4bb4fed19d3a974fb_1.png)

Go to jail。But that will kill us。🎼The。And will maybe be just the volume a little bit。

Coders essential music。

![](img/993c0209952b00a4bb4fed19d3a974fb_3.png)

W to oversell。😀呵呵。😊，Let's to see what this is。Okay， so far so good。Okay， that's quite a little bit。

再灯。Oh my god。 Okay， let's see。Now， I get it。We'll just fix it like this。

Well has some basic it good good okay so we're coding so what are we going to try to do。

 we're going to try to attack the same program as before right and what was our program we had a targeting。

And it happened to have a system， but a very unusual system and I had a set to string copy absolutely。

 so it should have all the things in place that we can kind of reuse in some way so what I'm going to be writing now is like an exploit it's going to have so many addresses that is going to be completely unwielding right？

Unless I。Up to the game a little bit， so should we write this in some higher level language？う。

It's a rhetoric question I'm going to be writing this in a higher level language because it's going to be very hard to do it without it so let's just tell it something what's a good name for an next play。

Keep in mind that X and exploit are both taken。ポイ2。Yeah。Yeah。Doors right there。Okay。

 any other suggestions？Tarquini is the destroyer。Okay， now that's the line， something else。呃。

LeD lead， that's right， we have to get into the lingo guys， Okay。

 so it's going to be let's make it a Python program。😊。

And parking program we're going to import everybody comfortable Python。

fewew heads and then some rolling ice， very sleepy eyes， also privacyy eyes。

I don't know if they's a yes， for on that。Stt。So we're going to have a little routine here that's going to help us with this whole addressing in little Indian and stuff now of course in Python there's some slick way doing it so we're just going to have what do we call this I'm just going to hack no hex is probably taken aver。

And it's taking an X here， and we're just going to return。Instruct that pack。Little in the of x。

And maybe we can have an optional offset here。嗯。You can do it like this， Ryan？Let me just test this。

 so we always write test cases I do this， so address off 41424344。

And let's see if I can also it with an offset off four。아。Double somewhere。Or。This is what I want。

 right？That looks pretty good， doesn't it？Somebody confirmed my existence？🎼Great， okay。

 so so this is a way for us to deal with the addresses。 Now what we trying to do。

 we're trying to make an exploit that。It consists of the font， which we're going to try to do。

We wanted the system。Let's just throw all this up here system。And then we wanted something。

 and then we wanted the PA string， right？But we want to set you anything。

 where do I want to set you anything。F our system， so set the idea over here。

 and that has to take argument， right？So the argument should be。All right。

 so this is supposed to be something that gets changed， right？

So we're going to change this one here to zero。Okay， what more do we need？

How we're going to taste it to zero？Yeah， so we need some shrink coffee somewhere early on， right。

 just drink coffee？And other just turn copy， what do we need for him？So。

 so don't do anything anything more before I？And it like something in between so that the arguments are right。

 and then destination and source。So now， I have one。I have one stringco so far。Okay。

 and the AAA thing， I have to figure out what what I'm going to do with it。

 but I have a string copy and a destination of source。And what are the definition of source？

As far we're concerned。我能一。Yeah。Exactly， so destination is supposed to be stack address of first X。

 right？Because then we've overwrittendden one of these four a's over here。To be a no。

 And then we can。Do that and I'll to call destination one because we probably need to repeat this sometimes。

What a source？is your。Ie by girl。Okay。And what more do we need。We did several times， right？

But even if we were trying to do just once， would this work？Yeah。

 and it's a pop up breath because I haven't cleaned anything up so the AA so I haven't determined yet。

They need to be pop up red， right？Right。Otherwise I'm stuck right。

 so I do the extreme group I'll look in the arguments and then I return what I'm going to turn to。

 pop up rent， pop up rent gets past my destination source and then finally returns to the next thing on my channel。

I'm seeing an extremely weak consensus here。Where did I lose you guys？Where did I leave you。

This ball that he。TheOh yeah， so yeah， poppa breath is going to 9。2。Some address with instructions。

 pop Bellll doesn't matter。花表。Something else of this matter and then red。

So it's somewhere executable with us through， right？Executable assertions。Okay。

 so suppose of stuff we need defined find now， okay， and then we have all our string campaign system。

 but okay we were not done right there's something more to it， right？没。

We were going to call stream coffee four times。それでです。Four times， right？We need this。

I'm going to put a metal thing around this in here。I' sure this is like times4。嗯。原告。やっちゃて。的内外的。

It's true but two things string end copy takes an argument that itself needs to have an nupyte because it needs to have the argument for。

 but it's an institutiont has4 by in so we can't provide those zeros and second thing is that string end copy even if you specify for it it's going to stop what the first nupite it see so it's only going to copy one manm copypy would though so in that sense it would be good but it's just a problem is the argument that you give it。

So我的就是。For my isn stop the question。不明到。It doesn't fill in the3D stops yeah。

 so it's up to four is what stringing copy means， it's like no more than four or no more than n but up to end。

So we're going to need to do this four times， so we're going to need a whole bunch of addresses here。

 so how do we find the addresses string copy？あ。U to da sounds good up to dam minus I guess D of y。

Target， cool， you all， home stuff here， I'm just going to grab here string copy。Oh。

So here's the axis string copy and PLT。Okay， so we're just going to feeling that。

 I'm just going to say that now。Strering copy is the address。🎼Here then。Cool， what else do need。Yeah。

Okay， so we need to fund zeros， how do we fund zeros？🎼And。Yeah， how did that work？🎼No shirt on this。

So the elfcan thing。嗯。Let me just show you， so Mattpl like opens up like something that opens up something that opens up Ruy and just like it takes it into the end of the universe to actually execute something。

 so just bear with it。So let's see if we can try to find here number of bids。

But notice this thing here。嗯。Oh， wonder why that's there。

It's like somebody else can do up as similar it thing is in the past。嗯。Cool， all we can do that。

 let's just do it for fun， target。Anybody for coffee？Well Ruby finishes off。Oh look，hu。

 there'st no coming in。He。Okay， so that not way。语音。Something overs EPPO here。

That would be a problem isn' it。嗯。There't not good let's start to see if there's something more here at our disposal。

 so let's do rough ga。Ha。Binary target， this thing here prints out everything that ends with。We can。

Oh and look here， oh wait， no I didn't looked in if I were。This pops EBP as well， that's no fun， EBP。

 ABP。哦。She's not looking good， guys。那边啊。Aport。Oh， dear。Push E， that's not useful。

So what are some of the things we have in here？算。So something to note though。

 is that this is probably the smallest program you could make， and so the bigger the program。

The better it is for exploitation。So right now we have program let's do that。

Has 80 cass with society minus skill number。So， I'm going to。

Cover your eyes and I' make some modifications here at the program Jesus。Parget， minus。

 don't optimize it at all。😔，The targetet on see and let's just make a 32 of it。

We can all frame point， I guess。Have no stock。That。frame pointer。And let's make it static， okay。

 how about now。So excited， the music portrays the excitement so well。

This is like lost in space existentialist kind。Approach this excitement。嗯。哦。Look， there were 10。

000 all along。Of course， now what I need to do is that I need to become root so I can give you guess root because I need this target thing to be also the higher level target here and then to give it。

Special provisions。And special mode。So now this higher level target over here is 600600 k。

This is a program that was like 10 lenss and it's like 0。

6 megabytes of code because you no reasons and that could runs root， okay。

 sore assuming we now go back in here we can even ask our old friend MSF else scan to say like， hey。

 where are the pop up Reds here？And they will tell lies。And you。对， but。See， that wasn't so hard？Yeah。

😊，Actually， now that we've done this， let's just check where through Co ended up because transit are somewhere else。

Object， what that？Okay is。I you have source for。Yeah。HowAbout that。

Oh look S company me and it's in a total different place because it's now 0。

6 megabytes of crap okay we're still leak， we're still maintain that we're elite right okay me actually at the address it's over here。

 but we found something more something wonderful something really cool what do we find we found。

A pop pop rat。this location that goes into registers that' are not going to really mess with us。

 right？Cool。So。Yeah， let's have a look。So that's poppa bread。Okay， what else do we need？

This destination bit we don't really know，hu。Because we don't know what things are。

 can maybe end with that？But what about the zeros， we were going to find zero somewhere。

GDB might be a guess here， so that's kind of G2B and actually run the program target here， run it。

 but like some string over here， it's not useful break so main。Now we're in the program。

How do I find yours， What's a good candidate？Just got EP is there？嗯。

So far it's all looking pretty rosy here。What other place in memory because it doesn't have to be executable。

 it just has to be any zeth anywhere。🎼Where would be a place that would probably have a lot of zeros。

Yeah， deep in the minds of Mo right it's like let's go into the stack from here and let's subtract 2000 look our fun oceans like gold mine zeros I can pick anything here so I'm going to pick this one because reasons。

嗯。Of course， we are always very careful that there's no null in our addresses。

So that's going to be our zero address here。Right here， this is our source of， oh wow。

 that's a little stuttery， okay。What the。What one do we need？There are two more system crossed need。

Yeah， hello and those again。Can do GB it's a different way， GDB target。Dis system。here we go。

 that's system right here。点。So let's just notice how I just put it into them。To the background。

So that's another Linux trick here is that G to be still running the suspended it。

 and I'll put it in the foureground so FG is in the foureground controll Z background。

Jobs I hear all the things that are in my background now I can also do something else you can open up another GDP of PLS and now I'm doing that Z and I have two jobs that are open in the background。

 for grand job number one oh for grant job number one。

And I'm back in here and I can justpan really cool and now I'm tired of the world。

 I'm going to kill God number two。It's like no existed，I'll die eventuallyally here。

 I'm going to shoot it。Oh look， it no existed， okay， for number one。Okay。

We were on G2B and I was disassembmbling system I still at the same place as before。

 why was the oldest system calling in？Seeptu I good， okay， that's us a good place。

So I'm going to suspend that again。I did all this nonsense， okay？still leads set you ready okay。

 so far we've done this amazing inventory oh come on inventory。Adddresses， things are looking rohi。

What more。More。Always more。We're still at our destination we're like kind of unsure about that。

 so I'm going to put in with something temporary in here。ALittle cras。

 but at least we're going to have a core follow and figure out what's going on。

So it's a destination and we still need。Business As， right？Now， how will you find that。

I saw that there was something in this MSF evekin over here that was but searching for a pattern。

 did you notice that？To the music。No， it's actually God。嗯。I want to search for。Yeah， maybe not。Ret。

Can I do this。可以。To see what I can do。So red just regular expression I can tell you I want to fund this thing here。

Oh。Well， why do you know？This address over here， so let's analysis this was D2B。

 let's see what's at this address here， I'm just going to print this string。Well。

 will you look at that？Look at our tiny little binary of punch of mud blood。Contained。

Somewhere them fixed the dress of memory， it's our old friend been his age。Ha。

 so were't even have to sho that into our buffer， even though that'll be fine。Right？Oh。

 so we've got one more address this， huh？Now。She in here。And yeah， what one we need destinationhu？

And it's not just one destination， it's actually four destinations， right？So能 going。

Somehow like get this all together， what do I write？

How do I get my shellcut out or like my rock chain？Could just print that， but what is the change？No。

Just defined by so many constants， this program currently does absolutely nailil。我的。

How do I change that I wanted to print something out to standard output， which is mine。

The thing I want to pipe into the program， okay？So if you print something like。改兵。It is not a string。

Thank。Nice to see this work here， Pyaththon late。嗯。

This is the terminal responding to some of the special characters that just printed out。

It's kind funny it was like， what kind a terminal allow you。

 I'm a putie so it did that several times。All right。That worked。But I want to print out some chain。

 what does my chain look like？嗯。It's on the street。So can I do this， PPR and Su+？Oh。

 let me hatch something sorry XD。This odd。I thinking might good。Well we said， minus d1。Yeah。

So this is what it prints out， so this is the inverted address of one inver of another。

 I think we sort of the right address is we can confirm that。So let's have a look here。嗯。

So PPR and then。I guess I want my destination。俾。But I want more than one destination， right。

So I'm going to teach a little bit， I going to say the destination is this and I'm going to say address of destination comea zero offsets。

Okay。And then what we're going to do now。We wanted four of these somehow， right？T me what to there。

We're very likely。So source must zeros，嗯。Yeah， I want to do it four times。

So I could manually it four times or I could be like， who' with Python。Any。It's intelligent， but。

Let's give it a little bit of a right here。Oh what it is， any pyths here？For I。

 how do you do it in one line to all account？Yeah。Did I hear？Quotequote that join of a list。Cool。

And then yeah， there's the forwardlet for you。Let's make this an eye here for IN brains4。Plus。

 what I noticed do， I just effectively did the same thing as saying string copy PPR address destination zero plus zeros plus string copy PPR address destination1 plus zeros plus and so forth I just merged together several string。

嗯。There are people who are staring at really odd objects in the room right now。

 and you guess oh okay or what？you。で。No， so I've made a list here this list here the list。

And this is each element of list list is this string that contains these several addressess together and my join thing here says like use this as a delimiter。

 and join it together every single element of this already。

 let me just actually show you since maybe patterns at the first time gets through some people here's hello。

嗯。Pgoだ。Okay， so here's a little list， okay， we're going to call it a。

And I'm just going to type a and I can also， I can say a plus your。

 and it is oh just going work a does't depend your。

 I add something to the list and that's longer list。If I do this， join a。

It takes every single element off the string and merges together with a delimiter。

 I could also put a space here， and then it makes a sentence， right？It's really neat。

 very convenient， right？So that's what I have not done。Okay， what we have done， right yes？Yeah。

 it's good， okay。So let's go back to it so we've just joined together all the kind of things we need at the beginning。

 but we're still short of all the good stuff at the end， what do we need？s娟啲。System。

Does doesn't matter does it， let's put something in there， any ideas？What's a funny address？

Daad beef。How original okay， take these。Bness days， that's right。 Yes， good。 Okay， okay。

 So we made an next。 haven do what we're doing we Okay。

 let's just parton this and to see what happens here。 okay， all sorts of donety Okay。

 and we're gonna just try making this as an argument to our program。 How do I do that。

 How do I make this into the argument for my program。😊，You're drawing in the air， you can also speak。

Zorro you mean less than or so you can pipe it but that's piping into standard input。

 but this program here， if you look at this poor little target， even though it's 0。6 megabytes。

 it's try to get an argument。So the first argument， I want to do like hella and this is the argument。

 right so how do I make hellello be the output of my program？

We've only done this every class since we started。How do we do it？其他问题。This notation here。

 I can see acoello look it's the output of the program that I' put in here， so what do I do？Oh。

 I can put the python。What do we call our cool program？New。确认。Py？It didn't even crash。

 why didn't crash。你小。We didn't overflow and we think， did we？

We just chopped into a buffer of size 128， a bunch of garbages and the program was going like， okay。

 and you should check this guy out， go out in the street document， right。

 probably to at least trigger the overflow， right？Okay。

 so how do we change elite leadss to be a little bit more leads？Yeah okay。

 but the things that we're never going actually do this nowob so we can complete whatever we want there。

 right？It actually doesn't matter。 We going't use it at all， So we're just adding panic。

 How do we add panic。Ce drones。前。I can say hello and then add to my list instead of hello。

 what I want。Do guys remember how big was okay， weve not forgotten this we've like we were totally drunk last time we had no idea what we were exploiting so we're going to hear in target and we're going to look at what target sell。

So it's copy argument to think。And we're here and like oh looks that looks so familiar because we've seen 6000 times now。

 so what's hear， there's a string copy and there's some buffer that's been copied to and it's off this notorious size over here。

Anyone remember yet what OX 88 is yes， it still is 136 that's right cool。

 so how muchs padding do we need？So I could now painstakingly hold on A00。36 times。I've used the app。

You going start with this and that's exactly right， so 136 and pick a character guys。

Please don'pick space or null。Anything else is fine， okay？What。B， E it is， there we go。

 capital or capital B， it is great， okay， now we were looking a little bit better okay so we overflowed that stuff。

But。Before getting something iron。 So after our 136 fights， there is。You。Frain pointer， right？Oh。

 let's just put something fun into that frame at just so that we have out little。Sp。

Tgging our programming， What are we putting up point here。What's another funding address？嗯。Lead beef。

 oh， I like that， okay， we're doing one three through seven beef， right kosher。Okay。

So we've got some stuff in here， oh， it's， that's not surprising。But the question is where andsful。

 what was it trying to do it now we're going to face with some fun reconstruction needs to happen and it needs to happen fast because we're runninging a lot of time here。

String copy failed what was string company we trying to do。

 were trying to copy through some weird addresses over here in particular had this address EDX and EBX。

And it didn't like it。W they like it， well let's see what's in the EpX。

That's an instruction that's do four bys。哦。But EX， okay， that's no fun。And then what's inside？

Actually， where are we？Something's going on here。So we have our string copy and pop up red and so forth。

 So here's the trick when you're trying to。But you're trying to de up this because， yeah。

 it will not work the first time it never does， right， unless you're like out of this world focused。

Just change the addresss to something that is definitely going to cross。

 trigger the cross where you want it。And then that's。Let's figure out how far we got Okay。

 so we're definitely getting into string copy and when we're in string copy。

 what are the arguments that are going to get pusheded off onto that？In the stack here。

 so let's look at EVP here。That's a pity， isn't it？Sorry， stack。Okay so that's an address over here。

And heres some of our stuff， so eight。Away， so so we just entered string copy right。

 We just return into it。 So the next argument is going to be nonsense， and then there's going to be。

The two arguments that we have， so these are the two arguments。Do they make sense？

Something it doesn't quite make sense， does it。It the stores。Yeahかた here。

So the first argument with destination next one should be source and what have we put in here。

 we put destination at。This and we did like an address of destination and then the offset。

I don't see anything like that here the。We have our pop up bread， which is discovered here。

 that's 7A1 D。So what's happening here。😔，Pop up bread destination so what if the pop up bread address destination then zeros we zeros。

 that's the CFf50。首先这个。In a position where。Weird stuff is happening we're returning into a road， oh。

 that's an old one。We're returning into copy in the first one。And our chain。

Just look at the chain of things that are coming ahead， some part of a rock chain。

And it's something funky， right？There's some nu bite over here。嗯。

Could it be that we put in something that had an nu bite in it？Stream coffee or。Soce is zeros。😔。

Yeah have 50。Something really weird to happen huh？So a little bit little let us。

Discover what happens。 So instead of pop up bread。Oh yeah， I think I know what happened。

To see the thing I just how。Does anybody know what the symbol is OA？It's a new lot。

And when I did my dollar question mark。The string gun interpreter is a new line and so it doesn't become an argument。

 so I didn't copy the rest of my stuff， so stopped。

So we're actually in a position where our pop up red is in a location that we don't like。

So one thing we do， we can find another or we can change it so that we're not using so just we're hard coding the argument。

So， that's。呃。Let's do it this way， Rob。You guys in stay a couple more minutes while we finish this off。

 I'll try to put on some really fast paced music that just is going to happen really really fast okay。

 let's see this is little slow what's fast here， hyper on point。Cause就是。

What's the most okay we're getting brain buck here。Bring Clark to McM。做得啊。H， Mayor。

 that should be fast enough， right？不个。Or no send us to remix。



![](img/993c0209952b00a4bb4fed19d3a974fb_5.png)

P good。I don't want to sinister roommateix， it's the real thing。



![](img/993c0209952b00a4bb4fed19d3a974fb_7.png)

That sounds good。🎼There we go。 Okay， let's do it。🎼哎喂喂喂喂。Okay， we're going to do R fast， okay。

 we're going to do rock gadget and we're going to do。We're going have to do MSF Ecan。

My name is Papa Bret of Tar。And we're going to just look at what we find。

 that's not in the address that we name in here。Masster faster Okay。

 so let's see if there's something in the different locations over。Okay。

 we're going to the beginning beginninga here something that doesn't have EBP here we go EBS this looks like a good address let's do it Okay。

 so we edit our program pop up breath is now at the different location。Go this out here。

If you know there are competitions for this rain， Python， here we go， okay。

 so now it should have crossed its implication but not as bad actually。

 so GDPB dots last Ta 2159 Okay， so let's look at what we have on stack here being。Okay。

 this is looking a lot more look better right， this is what we put in there。

 so let's just see what happens if you just proceed。Of course， what should happen if you proceed。

 this level should， maybe it a little bit of tin here。

Is that we should be trying to overwride this destination because this destination is wrong okay so what we'll do is to say0805 this is the original testt for circuitping going here。

 let's look at the mut score target core 2209 and we're trying to probably write to our xta PC。

We're trying to write to address ETX EX， so here's where we're trying to write and that's exactly right we're trying to write the base of。

41 and4 to something Okay， so we're going to inter it to something that's on the stack。

 where are we on the stack， Well where is the stuff that we wanted to modify。Okay。

 we're not there yet to think。The last one over here， dead beef， that's what we want to overwride。

 right？So that beef is a dis address， so we're just going to update our destination here and say a destination is actually this guy here。

 okay？So now let's try the target thing again。Mysteriously that worked， right。

 but I didn't get any privileges， why not？Because it didn't run the one that had privileges。Go on。

We just' at ourhears of our Ops play。Jessa was going to be in one of the homeworks。

🎼That's right go on。Awesome， okay， thanks guys， thanks for staying late。



![](img/993c0209952b00a4bb4fed19d3a974fb_9.png)