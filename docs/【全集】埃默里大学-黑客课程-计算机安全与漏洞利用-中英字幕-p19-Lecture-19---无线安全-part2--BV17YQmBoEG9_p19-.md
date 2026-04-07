# 【全集】埃默里大学-黑客课程-计算机安全与漏洞利用-中英字幕-p19-Lecture-19---无线安全-part2--BV17YQmBoEG9_p19-

All right， okay， so first thing first。澳门。就是や。你。Okay。Any you question。I just。So the looked at。

I've never seen fewer of you thoughts。This is not related。Any questions oh。

 Richard shouldn't probably go through the problems just yet？

You just haven't figured out anybody else hasn't taken it for whatever reason。Contact me anyway。Cool。

 okay， so the things are outstanding？Re is are we going。

Only many people started the presentation stuff。Okay， two people。Stars with presentations。

 they need to be awesome to go to Craig。Like they're going on the Internet。な終ペ。Yeah。take over you。

有没理よ。系。So it need to be really obvious， not just say， yeah。

We're really grateful you need to really dig into whatever it is that done。就是。やろ。Any questions？

It sorry。So this not should out shortly should actually have been announced today。

 but we'll see how that goes， so it's the webt security。So what the感。

Anybody remember what we were doing to？有没有。Not a single person。It wasn't wireless。Yes， it was。

 wasn't it。 Why isn't the duplicate。嗯。嗯。嗯。So again。The。Is that on？Sounds remarkably like it's not。

To stand by。好的，room下单。那个能放热。スて。Okay。Re。S I one one。I'll just speak upal。Where way。

And we remember these concepts， what's authentication？Yeah， make sure you are who you said you are。

 what's authorization then？所以这就是这个。Yeah，role that。Hes no bus up do。

It's like there's hiding any construction going on。Yeah。

And then there's access control and what's that？That didn't help any， didn it？show啊。

This is the mechanism by which or the implementation by which we checked out。Let this thing here on。

那。ね。喂唔该。No， the big question is is there the input to。哦。嗯。How but that done。Yeah。All right。

 so and then we start talking why are those stuff right with respect from this at this point？发生过。

It minutes。And they couldn' remember what we were trying to do。

We motivate this thing from a wireless network， which is like when you can just like sit with your laptop and your Facebook without having like a cable。

 long， right， it's amazing， you're like just broadcasting until the air。

 like incredibly all your life and stuff。喂。And of course， because you're sending it all over。

 you want them to be somehow a little bit more private， a little bit more secure than it。

So people came off tracking in the day with just st what？

AndWe're going to talk a little bit about how broken it it。这是投。嗯。Well， we have decided。This handshck。

 if anybody remember this handshake we talked about。Instead of just being like， hey。Here's the key。

Oh， thanks for sending everybody the key， that's awesome。WeDidn't do that。 What do we do instead。

 Because that's good。聞いてるそいなか。Instead of sending everybody the share key for a wireless network。

Remember， it was like hamster is ridiculous， but that's how creative we were。我系。

There's notice shouting like， hey， the key is hamster， like， okay， yeah， you can come in。

Do you know the记。I am sir？We' did something else。 What do we do instead。そ you。

I guess you asked for connection they said。Paash your password with this number and you send them down it's like a following handsshake instead of it's like。

 hey， the secret password has seven digits or seven characters in it。Yeah。No。Yeah。

 and then you can come in right so it was kind of like a hash or some information about the string and that wasn't enough again because then that becomes the new password passing the hash remember。

Here happy that and then we said well， you what about what if the client decide on a number。

 well that also us so because Andreas can then decide on same number， but final version was。

The server says like here's a number for you， great you if you give me the number。

 take the number put in front of the key that you know and that we both know is hamster and then hashtag and tell me what it is because then a new person come along you be like yeah。

 so we' going need a new number and I don't know what to say minimum。This is how we'll end again。

 awesome， this is what it does。F step challenge response。これ。No。

 we're going to talk a little bit about that right。

 so remember that we have these people here and they were trying to like talk and stuff and they know this one password from its seven characters and it's ridiculous。

So I wanted to sort be able to have them have an encrypted communication channel between them so we don't want to just。

The word hamster not encrypt anything after that but not just take also the string hamster， hamster。

 hamster hamster and make that our password because that's also ridiculoustic and it's really easy to crack we'll have a whole lecture on that。

So instead， we have this other thing called。But RC4 S。

 so the thing we're trying to getting here is like we haven' a lot to say， we were like， blah blah。

 blah，h like this like that or something just on on Facebook。But we don't have a really。

 really long key encryption but。Does someone want to create pleasure？十六日？

What is what we're trying to accomplish here， we're trying to say that everything that Alice here wants to tell to Bob。

She has to take every character of that plain text。cry was something。

And that's some things to come from somewhere， and it can be abit long。😔。

So what we want going to be able to have is to have。The ability to take a short key。

 here's a very nice。The个得。And keep getting characters for our long， one long cu。我们这个三。

Why is it useful， would we use that for？We had this thing here， like a stream cipher。

Ts of characters that's coming out of the machine。Seated with justpo， character work， therapists。

 outcomes， like。这个。A fountain of character。What is this useful。

So now I want to have my encrypted communication channel on liking those political stuff on Facebook。

 but take everything I want to say and think he's and encrypted with the one that's coming out of this。

Ser running over Virginia。The first character took the E and I tea and game and so forth。

 but what's nice is that the other person on the other side。Also knows this key， Bob， I knows key。

 no stir， right， but he will also plug that same thing into the sewer run number generator。

Because computers are inherently deterministic。嗯。Stream back。Suppo hacker。How would you。

How much trouble would it be for you to try to hack this？Sity。

But you're listening to the communications， your ease over there。

How many different things you need to try until you know everything you need？

See all encrypted things， it's like somebody sings a message that's been encrypted with his long stream on hair。

You know exactly what pseudo the generated is， but you don't know the key， right？

But if you could guess the key。You would get this exact same sequence， therefore。

 the strength of this entire thing relies on the strength of the key。

 which is why password is a paravisor。This is the first thing you'll test。Or with zero and， oh， yes。

 everybody else thought of that。唔肯。Right， okay， so this whole thing we purpose on this key thing pretty。

Now this here。So the stream have， the particular one that's used for。Or web。

Wass the only thing that they could export at the time from the U so it's incredibly wy so that Dan can readily crack it so RC4。

But if I put something else here black， I get a different few effort but the same thing。

 but I'm back to the original。即 good say。那。We have this component。有一 thing的。

Al was involved here having comments for their knowledge of this。Streringing habit。But they're she。

So somehow in this communication channel， they're going to need to rely on that information。

It's the only private。So we're going to try to make like this stream size for key somehow。

H on this time。We'd like to reuse this as a key for。So we just we just will showho the web key。

Correctly into the around general。What if I just use hamster？For my4 seconds。你只眼瞓。大觉啲。

I lock the door。Asters pretty see the get。你咩你。What information I can do？Yeah。You mean， like so Alice。

 theyre both used this string hamster and somebody's seeing this encrypted communication channel that's been encrypted with the word hamster。

 although like that's seated our。Now， what's the problem of that？😔，Well， what is the broken？So。也许是。

When you're communicating？有生 impact。And as we've seen。

 parts of those packets tend to be pretty systematic。In fact。

 a lot of traffic is almost the same thing over over。

 you're suddenly like I want to authenticate here I want the new IT address like there these headers I really don't know。

 so somebody authentics。Well several people tend came。

You can kind of guess exactly what they're going to say。

Nific can cancer accept what they're going to be saying。

You have a much easier time of figuring out what be。What the seed was for this。That's about。in fact。

 you as a hacker can now say like well， it's not that I don't know what the encrypted authors is supposed to be。

 in fact I fully know what it's supposed to be， now I can just look over my dictionary。

 all the words in the English language and be like when would I get the packets that I expect the hamster created exactly what I want？

I， I've been pretty sad with。So the more I collect about people authenticating， initially。

 the more information I have for hacking the wireless network。All right。

 so I maybe it a slightly harder， instead of a seating always with the same thing。

 so you effectively have a replay， and put some other stuff in here and put like a number。

 just like we did before with the hash， remember？Butut a number and then the web key。喂。

That's something near me， so not if it gets。don't to guessing over。

 but at this you can't just look up。Exactly what the practice of must be。

 don't have identical communication patterns for all the different people who are authenticating against the c。

And that's what Bob does。I that。Yeah。Ner decay across the， how do you say that。

You don't really have any private information to rely on。

 you' are just justeveing over there now does that strengthen the security in any way？Doesn't really。

 right？We' still still just the word hamster that's kind of the secret that's shared by Alice boss。

 now I'm putting the number lot of the packet by the way than'm using this number front of that the packet The only thing that's different is that。

The suppose that nobody is enough， right？And I just happened to be a hacker and I've seen a lot of different networks。

 in fact， I've collecting information about all these different kind of。Passwords that people use。

What I could do is just to say， okay， I know that as a part of the initialization or that' a part of kind of syndication。

 these packets always take place。If you encrypt with the word。Aor。

Here's what the truck should look for was the word。

Aon or I'll just go through my entire dictionary and I'll just preplay all the things I should expect to see and whos Ja dictionary and I want to drive past pound and I see someone authenticating and I just look up him a dictionary and say like oh this one over here。

 I actually know what the password was because it's so simple right？This must be artwork work。

 they just go in there。Did you you know what is。That dictionary grows quite a lot once you have this。

Thats to was a training。そめた？It's called a rainbow table。

 having this lookup of what common encryption words encode entry。喂。我呢个调喂。This of course you do for。

Every passionate background there， and I'll show you your input was just later in that。

Now this is the original web over here， so number here is from a niization metric is to make it sound complicated。

 engineers love acronys。It's an ID right， it makes her worth feel more aified that it's complex somehow right it's not。

 but they don't know that。Soオ。Here we go， here's RC4， this is our thing from before。

 and it's just shov on all these kind of characters and I'm just going to look at them as effectively things because。

So the idea is that you put your IV almost was an IV we've already forgotten and sounds complex again you're like oh this is antitimidating of course IV is this this number that we've decided on right and the key this is our hamster right here。

 that's our seat we showho it here into our art4 box and I' come this mo that extreme of things。

And we're going to use every bit that and we're going to ex it with whatever it is that we want to say。

These are package， now comes the suex and they get some rocketucus all over。

Anybody can pick it up and record it in fact that they do too。So， there's a local that that。

Gen Sukuku was driving around with her older self driving cars， right？And so they picked up。

 of course， the math address of every router that they drove past and pinpoint that the GPS coordinates are where they work。

 so now when you're dialing and you don't have full GPS access， you see somebody's access point。

That they actually look up the Mac and they can correct your location on Now while they were doing that。

 also when they found an open network， they would just listen and record what you were saying just because。

And somebody who cut weather of that， and there was this injunction。

 I think it's like FC now monitors everything Google does from a privacy standpoint for 20 years because of that。

 there was a massive several billion losses that was in the dollar lawsuit。I the backた，Right。

So 우리 ourオケー。Here's way to get the out， now why the uses is director we talked about this。

Was is the number we？Okay， so now another thing we also want to do here remember our cr of all。

So yeah， it would be nice if you just get the thecipher text to record it down and it doesn't decrypted if anything that's good。

Fits tend to be flipped， do you remember how like wireless traffic and just like bos up the wall and you garden and stuff。

 so they put a little check of ICD here just to make sure that things don't split really bad within the scene。

离婚。So far very similar be that Man this is sent all over the place。Now。

 let's look at encryption here。So。As you recall， there was this8 211 frame inside of header。

 it's like who am we talking to， what is the route want to talk to and then the entire payload versus the second1%。

This goes into the CRC， which is the thing that thanks the ju some。And because there is open pay。

 you just have this sort of approved bias。It's just a。就是咗咩様。那40么点可。老公。D realize。

 that probably wouldn't be a good idea to just have leg。声用。Ass of people's home。

 you don't want it to say， hey， it's this hamster， and everybody who comes to visit knows that it's hamster。

They said like haha， maybe people want to share more than one key because people are so secret to them so to your spouse。

 you're telling you actually thats part。And then you have the ham thing for yourself and now if you' have a divorce or something you can remove the artwork or key and everything that was the intent for this thing。

 how many people use that？That's right。Just the people it， I guess， anyway。

 you can have up the four keys for your web thing here。Now， each of them has this wimpy 40 number。

And in order to exchange or do the encryption， you have to p the protocol with some these far keys areas。

 she has to with a key number。唔咁。Be president。是。Can they specify a key number in this default key？Oh。

 that will be nice。It's not the case， at least not in my knowledge。😔，Now。

 we is something that you're trying to era radicaldcate like malaria。It's the worst protocol。

 still prevalent， but yeah。Anyway， so yeah， you's bit have a key number within this index and they're kind of coming prefil unless you specified。

the pre planning is pretty。Can you you the samples。

So one of our key is selected that's 40 bits of information。

 and then you have a keyn number yourself。一个。A对。都话边。等下。Okay。

 so we have an IV and we have a ch8 bits oh， there must be a lot of zeros in there all right。

So我 that边。We take the talking sacrifice box。We take this nu number that we exchange， it's our IV。

You take our key。Im Sir。But 64 bits that we put is input here in O4 so the upper limit Now the way we've constructed it。

 of course， is lots of zeros to kind of make it easier for a attackers and its a and stuff。

And now we're going to park using this box， so we put it in our paylet and the texture them。

 we put it into the RRC4 box， and we get this blue thing here。

 the blue thing here is the encrypted version of Cypher text。All right。

 so this is how we show it through there and then we put it over the wire。说 far是。

Now when we show it out， we have our header here， just a send of a， and this isn't the clear。

Clear text header， the IV， the initialization number。

 because we're not even trying to protect that because the other person would know what to decpted with。

The key number we're talking over using key number one key。

And then you get this encrypted payload and text it。

Now I'm building this up here so as we can systematically smash it。嗯。

For most of you are now receiving an encrypted frame encrypted1 frame， how do you decryed？

kind of do the reverse of all the separations you go in here and say like， oh。

 there's a key over here， I'm going to tonight。I here。 I' just saw K up one。

 nothing K one in my my bigger here。 And I have this 40 big gear。

And then take the initialization vector from the packet， which was in the clear。

And this key that I know， you get the next four bits put into RRC4。Enncrypted， Cypherte。

I there a box and I get downsymmetric。哎。なすだよね。Allright。そうでて。No。The emissionization vector。

 as we talked about， is intended to prevent reuse of key。How many， so we have a 24 bit number。

 how many numbers are？It's 24。电女诶。7 million。得て。This big。没有。系系 you thing。Ro。That's not so much 2024。

 if you're think about your computer。The computers working that supposed computers not working at 2 point4 gig。

 suppose it's working in one gigertz， what does it mean， that means that it's doing an operation。

Every。Thank you night。it's like one nano is that appropriate。So， I can do。

A billion operations per second。And so if I'm trying to decrease something and I'm trying to find the number。

 like I'm manrating something and I'm going to find something else。Due to the2 floor in the space。

高さに。5 reference。Three of them？How many seconds does it take？就。赵。I have a scenario where like。

I can do 10 to the nine。Obsspec Sagan。And there is a state space of10 to the。嗯。食食咩啊。So。

 let's convert design， what is this in phase two？即个对一。

how do you find that in general Yes exactly remember the2th to the  tenth， which is exactly。

4 is roughly head of the three。2 then error are 2。4%。So you're going to say like okay。

 this is kind of like 10 to the three to the third。

 So that's the I'm saying2 to the 10 to third right Okay。

 so two to the third is the operations per second that we're executing on our computer。

 supposeupp I have what due to the。24。Things to find。What do we call this like suppose to keys。

 right？And suppose I need some new operations to work in Turkey， suppose I need like 128。他是说你。

108 operations is perkin。W is did这个。비싸咩。So with this。

 how many seconds does it take for me to recover to you this is the setup just to kind of give you a ballpar estimate？

This like in physics just magically adds up really nicely， I if you put it it。You get the units。

 right。P a second。But about thought these two together。或嘅。Some number operations right。

 and then we get divided by the number upwards per second to get the number second。

So this together is about2 to 31。And I can divide by that this is what ops。

And then I have put to the 30th over here。Oice for second。Excuse me。2 seconds。Now。

 that wasn't very long， was it？Whi is why as say the 224 isn't such a big number， 2 of 24。

 60 million is very small for computer。Buth force is an extremely potent force。Think computer Peter。

You can go really far fruitworth。So it's3 four goods。

So if I somewhere magically an algorithmgraph it requires only 128 operations to be printed。Yeah。

 you can't even read this from there。Now， so how many seat does this go around under generators of the 60 million？

So we have 60 million different RC4 staff students per key。そらは。I could in fact。

 go through and probably nowhere else？So at any point。I have the same initialization vector。

Like the reuse。Then the x sort between the packets that I see becoming like the X sort of the plain text message。

goes here I have a Cyphertex is the encrypted thing I'm seeing。Pull the wire。

And here are the plain pick pattern， things like the things that you're actually saying。

So notice that because of XO。呢块。X or the twocitex together。

 and I happen to know that they had the same IV because the IV is held nuclear clear。

That by exing together， I actually actually the Is together was。And I get the answer。

This is whykiius is of danger。You reuse the key。If you're doing Xor， then the P cancels out。一个精身。

I'm doing very different signals for people。嗯，自。I sense confusion。Remember from the DNS scenario。

 right？They really were definitely different。Different。IV is thing， but only have 16 bits of I。

And if at any point， two of them conjo， we had identicalism factors。Those was enough for our attack。

Here we're saying like， well， at any point？There's a reuse of these20 cor numbers and the cybertexts。

 even if it's fully encrypted， have had these two cyberts that all it together and then the extra of the thing。

 which I can then probably used it for what they were。

So I guess one thing that nice is I can obtain another so how long？You'll have to wait。

Until this happens。For reuse in this。う。咁回。ャてなんけ。That。なんか。So remember hadley thing here。

 2 people in room， and only to way for late。Weve put a few people in room like it' the person likely in a two your birthday。

We generally have this formula here， and then we reversed it remember。

 which is the math that the front that was kind of like a。Square relationship。Forder square land。

so many。How many packet you't need to see in please？



![](img/7f5a04ddd9c19078b4c21858776a8835_1.png)

With these numbers there。60 million are N。什么时候？It see 50% chance。Well。

 let me plugging that into our formula here。We get that it's 4，000 agram factors set Z。

Each packet is about 1500 bytes so how much data is。This is thousands and there's like four megabyts。

 it's about6 megabytes。That's all of that， we allt know that way。You someone that for。

99% condition of 12% damage， three times more。So that's about8 mega。てか。Please you start， you favor。

呢个嚟法。So you're operating at 11 megabytes per second which is the old split numbers。

 so like as slow as you can get today， that's three seconds。So in other words。

 what we'ar for tell here is that if you're monitoring a network that keeps in recycling its IVs。

 you'll have to wait for three seconds if it's fully operational on the network and it's fully utilized until you see the reuse to IVs。

 in which case。You can ex the packets that you saw together to know what to thinkfish for。

I can actually give you rather of interesting information。

So the idea is that we'll start listening on traffic。

 sniff the traffic and cryed traffic from somebody's talking then the wrote device you stuff that looks an outs and you put supposed outfit that machine or USD port similar。

And thought， you'll eventually need。You've get all these or like as many of these chicken in the Is。

And you can actually。key for the。What basically。There's another factor here it's even wearing called the FMS attack。

 which allows you to actually recover the time because the way they initial was more sad I to you me and here's another thing I'm like because here if nothing is like over。

Please did your name or whatever is that thing。Or you can just lose at whatever rate you want。

 then you'll get a phone some ID。Even if nobody's there， you can invent your own traffic。

Let me show you how this person back。But here's a typical kind of YouTube demo of somebody just like cracking lip now of course I'm not encouraging you guys to do it it's just going to show how it works。



![](img/7f5a04ddd9c19078b4c21858776a8835_3.png)

I've muted the sound here because the sound is like so I'm like。Tackno thing that I would put on。是。



![](img/7f5a04ddd9c19078b4c21858776a8835_5.png)

No， it's not even a technical thing， so let me ask just read it， right。Allright。

 so I'm going to put this at。我 happened here。I want this to be full grade。

But I don't want this on top。And I don't want this to be at this speed， there we go。All right。

 so what is happening。This is the base stationation ID over here。

 this is the power that independent strength here， and here's a number of data packages that they got and here's a person who cant remember stuff and they're putting stuff down into notes。

Okay， what are they doing？Let me get slightly better。Resolution here， if possible。No扔。So arrow them。

 so they're trying to say like， hey， don like instead of you hopping between channels to see what networks are available。

 pin to this particular channel over here and just see the information about this particular basis。

 I'm trying to have that particular route。And you can see the Sp coach。

 which is just like the wireless the saying like， hey anyone， anyone， do you want to join me。

 I'm like this guy over here I'm very guest。And then no data package and this so good。

 so you want to get that up and there's a web encryption， open authentic。And yeah， okay， so and then。

What's happening here is that they're going to replay packets。

 so they've got some packets from the network and they're going to try to them。Try wait until it's。

If get like a data packet， and then I can start replaying the data packet back to the source。

So you know， theyre bleedinging， you're in your car with the primal thing。

 hoping nobody much spots you。And packaging you're waiting for。

So you' already got the data package and now you're injecting the packet back。

 so you can see that the data effects are also starting to scatteroc it。

 which is because you're injecting it using your velocity and with that in mind you know。

They're not collecting different IVs。そ生そなの。And if you have enough of them， then yeah。

 using this kind of current episode before is Es curve。

 you'll start to be able to use your aircraft to something that。

Reverse is the process of a copper body and actually also incorporate the pack that I mentioned the show me at Lueria。

So now I's just going to be here checking different keys。

 kind of like what you've see in the movies and like this like a bomb that's about to go off and all the stuff regimens back kind and。

 put one up here so let's it。Here at the end， of course， I was playing at a double speed。There。

 let's go。So you can see that in has like。S， this is how allow its matching over here。

 this is like how likely it is that this particular character is that particular this particular location in the he string is that particular character。

嗯。use got so 30，000 ish， and then when it's done here。It'll eventually say like， okay， I have not 1。

5 million keys， so it's getting closer and then eventually it's just going to say like oh okay。

 the key。This is the entire key here and in R it's this one here。

However long was not deive because of the reuse of the items。对不的。Now， of course。

 if you have apps and stuff that do this for your new phone now this is。Practically in the clear。

 you can imagine it right now。So that's what， right。O。So that's just state。Of what， right？

But that's not what people are using today。So the consortium that's deciding on all these different things。

 deciding on what wireless networks use， and send it to mean up and say， hey。

 we're really to improving this whole web business。Thisch is terrible we know。And're like， okay。

 so should we。Try to make it better using all the hardware that people borrow。

Should we force everybody buying new hardware？嗯。That's just a book。对关了。それだけので。

Public PAA weapons officially decommissioned 2004。You know how like you still see it when you're roaming on people didn。

Anyway， so there's this WiF alliance a nice name for this engineer。Rble sounds like a superhe。

So let's think of a forward thinking answer here and then's something that's back compatible so came something called about acronyms。

Right was seven cart。So it's effectively something that you can take your existing old router and you can flash it with this kind of new protocol and get better security those intent。

Now it by itself the produce a key mixing between the identity。

 so it's trying to somehow get some of the private information from the key and make that a part of the IV so that you can't just collect IVs to figure out to do the crap that I。

I also add something better than the CRC thing， which is just like a circular check zone there something called that integrity check。

 this is very similar to what I talked about with respect to methods authentication codes you never match。

Everybody。😔，Yes， you can inject seven package the wireless button and report the theion。

 but they're not going to fix for you。After that so this is okay。

What also came up with a support thinking solution called WPA2。

 which you may have seen when you've been connected to different networks。

Now that's a little bit more elaborate for a handshake， it has a group key also。

 so that instead of you having just like the private key for your wife if you're about to divorce or whatever。

 you can have actual groups and authentic， make it completely enterprise to do you can have various types of sats like TKFPs。

 CCMP and whatnot。And the variants here are WPA2 personal。But just just blows up the topic。

Well I'm bringing up a WB A2 functional。Now here for you and then there's a WPA enterprise where instead of it being like a key that you write on a giant corporate trick。

 it just has you authenticate so you enter an humor and what is your out password？分かってる。

So this sounds familiar， right when you're just affecting the here？

So that's probably the an enterprise。Now， if you want to set it up frankly。

 it's actually pretty tedious。You need to have a radio server being synced with the wireless network word by the butter phone。

I didn。No。What this also means is that when you're log on to WP an enterprise。You're giving somebody。

 you're giving the wifi at some point。Your credentials for that enterprise。What possible。喂。这个这个打回。

So there's also a fun flaw， if you know， WPS， it's this thing that you're going to push a button and it creates a pin and somebody figured out that you did this。

It reverse pigment be best taxes for that。AnywayWhat was embarrassing about it was that it worked even though he disabled。

So yeah， you would need to hang out for seven hours。喺。So。

Even with all these changes that were made to the wireless authentication protocols。

There's still this premise of for sharing teeth unless we're using that radio service stuff。系。

Not buying off itself is kind of a problem which when we talk about about greenville table' disturb。

 its explode a little bit mud， so all these things Wapp and Philips with PKpi and private the pres team here。

好我啊。It's effectively the。thinkingking啊。Taking a password and Hh in some way。

So people actually came out with this thing called cow Patty， which are rainbow tables here。

 let me show you Lucy。

![](img/7f5a04ddd9c19078b4c21858776a8835_7.png)

So you as a malicious person， was your' not。You go in here。And。Download 33 gigabytes tarball with。

Yeah， most common S set these， most common passwords。 You even get a DVD。 That's how old this is。

 right， DVD here， like with some shipping here off like all the different。



![](img/7f5a04ddd9c19078b4c21858776a8835_9.png)

Pass and so forth So here we go， it's been over whilePA peace was vulnerable to proof force attacks。

problem is the very slow process each passage has 4000 times a shallow on and so forth so what they did is that they just did it for you they just all the passages that people tend to have。

And they did all this hashing conditions to run into some of the resources in Amazon or something and just figured out what would the hash look like？

If the passwordover were Arthur。Third， third， this went through every single so this cringbple table now when you see。

 oh my hash is this。You just lift up at the rip table and you the password。不个。

An inverted function second half hour。A correspondent。Okay， and here's some people that。

 of course are known by names like Thorne， who provides moral support。And what not。

 I don't know these people， but。Probably good yeah， so this goes to cowpatdding by。And。

 so let's do that。The point I one to highlight with this stuff is people are like why we need strong passwords who could possibly guess my passwords like it's a word nobody uses and assignment like it's been crack like people have a lot of time and a lot of stuff to put into it right and also this is why you don't have to reuse passwords right because if I know your hash from the Twitter hack or whatever that happened right and get your hash and I just either find it in I but people already crack it who I'll guess what I'll try and all the other user kinds of places that have the same email I'll try that other password you who could push guess it。

嗯有。The way things' that of it is that it does take longer to crack。

 which is why we trying to remember difference。So now let's put in sense gear to look at the most formidable of these enemies here。

 the enterprise hack， the radiod service stack， right？

So now you're hackers and you really desperately want to get into this secret。

Bank that has given you permission to hack you， right？これけどね。Where do you start？How doた？嗯哼。

Keep in mind that anybody will have the gate。So your enddi network is effectively using their credentials into that network。

 so once you have those。You can just walk into the place。保障。That's a pretty bad thing。Right。

How would you do？You're doing wireless， right？要 going beた。嗯Yeah。Oh。

 could you take our existing connection？No。You could if you had enough information about the key because of the encrypt that's going on。

 now if you definitely have somebody who's already to authenticate and affect their connection。

 you might be able to take over it per saying but you may be able to say like this connection is over to it and like send reset packet and like。

With your powerful plesome head。S so you can definitely disconnect people and that may be a useful thing to know。

我他。嗯。这过。openpen up your laptop。Most of your laptops。

 I can guarantee are set to automatically connect to the network that says，I'm Marie Gasler。

 I'm Marie' student and whatever it is。Orrange。Or Starbucks。喂。Right。啊哈有真啊。ok。So as an attacker。

 how could you？Take this information and use it to your advantage。And。Yes， could you be Starbucks。

 name Starucks， shouldn't they be our Starbucks？It's attorney coverage， right？There's no difference。

 right you could just be stardge and the company like， oh'm roll， Starboarducks is。嗯。

It's not like you've downloaded a certificate for self is it if going install one painstakingly through the personton？

啲空调。In fact， the instructions where a lot of these scientists is like， oh yeah， by the way。

 just go in there and disable the AS certificate dialogue because it's annoying。

That's usually what they say。y so。This is called WPA8021x。

Because it wasn't complicated enough as WPA to end right。

 so this is what you see in the bigger Wifi settings slide Paul right。Im up here or what。大个医括。

So you have the radio server， I use something called E， which is the actual authentication。

 this is the extensible authentication protocol it's one that kind of。encapsulates your username。

 does the hashing and stuff， send it on， I if those are really crap。No。

It should do something called E PlS。So is the best thing to that right it's considered the most secure variant of this setting I have。

 but of course， most set views something it called the pe。あり。Soでね。Yeah， so like okay。

We'll get to it so look at the configuration office when we're in say Windows 7 or something。

 we're trying to connect to super secure。I have this thing here you guys on。嗯，哎嘅谢谢谢。

And intel Connect settings or。Some people would put this like even it's a broadcast and you shout have just say。

 Starbucks， Starbucks， right？It's easy to profile people permission you know exactly what hotels they be？

Okay， so here's the complete thing remember my credentials for this connection。

Each time of worked on。So no as soon as you see super secure article。Ari。

You're not just going to be like pump are correct， I'm going to pack that and I'm going to use my credentials and just advertise them。

Against the possible code because at the point did you go into the advanced status and？All right。

 which would have been this one here Valley it server certificate。

 you have your root paying now the only thing that you may have seen from this menu option here is if some administrator or some Jackson told you yeah。

这是这是个说。Do not prompt to offer a。So other words， if I just buy a certificate from anyone I can also just。

I can play the game without any style。I get to be like， oh I'm Starbucks， okay。

 I don't if I significant on my Starbucks。That the drag or line，3 bucks。

Because there's somebody who added it that this was a significant problem exactly that theyre may。

Great， okay， so here's what we're going to kind with。Here37。

Now this is the gable person here on the left。And here's a poor person who's trying to authenticate against their network here。

 and of course they automatically connect when super securitycur is part their cases in New way。

And what we have here is this equipment over here， we have a packing injector that meet this car's powerful enough that allows us to inject packets。

 we have our access point here which is it antenna and it's just really powerful and kind of dominate its anything in the room it's like that alpha male' like ra ra ra like so this thing is people will not chunk it because it's a really good signal and then we have evil access point。

So this is our super secure medium Ra Eldo winner we'll get to that。So。

Here what we're going to do is talk。This person even normally when they go to feel like， hey。

Here's my corporate network， the super6 one， okay has the right SSIT and has WT to enterprise spread。

 I'm just going to send all the connections， but what you will do is that I see that you're connected。

So I am going de authenticentation。Now I can say packet like that。

 anybody can I can say I see your connection。Thisかた。

So you' sent that thing and this computer is now named， oh。

 I have been called the deal H from the supers super head。And then the company going to be like， oh。

 is there anything here I want to connect to， like super send it a pro request and you respond， yes。

 super security is right here， it is also WPA2 enterprisepri。So you're like， oh， that's great。

 this is the four we had。Well happens screen before answerer？Yeah。

 it's authentic in this specific case， authentic with the record exit， right？收啊。

You might see something like this that're like， hey。

 that's kind of a weird certificate server unless you put that do not prompt in that。

What will everybody click here？Terminate or connect。

You'll think about it for approximately 20 milliseconds。You say this on okay， oh connect， right？

Great okay， so then you send your I miss Chapers and two ones it the crappi is passing encrypt I009 sending over here。

 it's recorder over here and the host window over here， and what are you going to do。

 do you have you put to here with another radio server and everything and thought yeah？Yeah。

 very much。Now， of course， what you think just be a man in little and just forward is information to that expert。

So the first is that they try to connect and you try to connect and they' be like。

 well here's the number and then you point up the number， wow， the number is this and they go。

 the house just this， how this this。あ。That's what they do in airports as way you' can be connectinging to your secure stuff and airports。

 especially when it says I'm right at some random airport。诶。

But first because you're shouting out all these different SSs this you will red X funder here。

 so I just want feeling， oh yeah， I'm not I am Starbucks， I am super secure。

 I remember we out everything right everything you say will be like yes， let's to it。Yeah对是对 okay。

So of course your devices are even more。They're even more sad about this whole set of things because they try to connect you at any cost。

The wind this one for instance says they and let you know when there's anything or a certificate of it except I correct it。

喂。呃我都的。Yeah， so theres even like some leg institutions that didn't do this properly。嗯。

I was putting that too。どよかってたら。Now of course， this requires you to be physically present。

 but of course you can get this mega antenna in China across city and to see a person。

If you' going to prompt the defaults and most of us it' like， oh， to do a certificate。

 well must be good。そい書いた。So here's the evil access point there which is what described there。呢边就系。

P purpose。对。嗯。So of this is what I said before is that this red thing here can just respond to any SS ID that your computers constantly are sending out for your phones and just be like。

 yes， that'll be mean。I， am Starbucks。Okay， so here at the you know you're like。

 I'm watch what guests， I'm free wfi I Xfinity Wifi I' never everything right but you're like。

 oh that's great I' good that Trifinity Wifi I'm done。这面的。Okay， so just do a kind of。

We have ample threats here ands wireless I hope they've shown you。

So to talk about that so in terms of confidentiality， you remember the CIA trial from first class？

So a company salary， what has be possible？What is wrong with the department？Con。

Is there anything wrong with？You come but given the fact that I have a colon ring。嗯。不从二。

Then have one thing of all the factors just went through， that's how of into was。What was going？そい。

You can record all this hashes and stuff you can record the handshakes and you can offline practice。

 you can read stuff and like later I can know the key， you can know what people are talking about。

 can lure people to your Starbucks or。Bake Emory and whatnot。There is poverty。

Like example we most of the talk confidentiality integrity wise， I know I can tapist。

 that I can replay packets and just shoov it back in。

Inject packets that were let you sent at home point and record them later。

 so I going use your credentials， maybe but picture I can then do men a little。

Availability I can have frequency but， it's wireless， I can turn on the microwave。

 or direct like my directed microwave like lifestyle。How to build your。

I can actually be fully honest you， I can fake my Mac address。I can be located somewhere。

 I can leave an antenna and then connect to an antenna， it's pretty easy to be to subvert。就非这个办。So。

 here is to be。So in the proximity， you can do a lot of things to get there。Soけ。

very interesting this particular can point。There's probably been this。

Crack that against open exit points。He'd like to have people email or at newsletter their Mac address blog somewhere。

So that you can act as anonymous。This is what。It's implicitly happening a。

We just have an open access client who is on it， who was on it？

Well was there mechanism who are there， so that's what found。Of course， it still proof。

For time we not to explaining people。This was back in the undergroundgroundne in the moon。

But it growing up， something that took place in we can talk about a' hearing on ethics plan was。

The viewer particularly the Far hacker？What you would do with is that you would hack。

So we want to be newbie hacker。And use their platform at a sta ground。

Because if they could tracked all the way back there。They have no possible deniability。And我're hack。

So even if someone in that said just like， I didn't do it， I'm like you all this hacking tools。

 but I still't do it。A人。Re really tricky place on the internet。

So you you can even frame all this and，Oh， your magnetga dress is here all over the Lord。

 and I was in the behind us。好几快。赵月，那是这样。Any questions about wireless？All right。



![](img/7f5a04ddd9c19078b4c21858776a8835_11.png)

嗯。I hear that silence again。There it is。It's haunted me。So I wanted to。

Sos go a really quick rundown on this presentation here I think I uploaded。

I recorded method it and I have the spikes in the chair。So we're going to run this other？



![](img/7f5a04ddd9c19078b4c21858776a8835_13.png)

And I spent a few moments here looking for buck。So here。这不有。数字吧。

Notice that user space is the place where evil lurks。Obviously。

 there's something wrong with having this stuff happen。So the return that things are invalid。

 this is。还是度。う。Yeah。So what would we have to put here， Well suppose there。真神。We're still in trouble。

No， they're not because it is fair， but。I think paint sc is not under your control。

 not just not under your control， pizza st under there is。Yeah， you just make something big enough。

 right， it big enough this sum here technical to represent Institute sort of wrapped around。Yeah。

 so没保。So what put this one here？I'm just showing a question bias uncovered。

This is the flow steering part of the kernel to share that things。I part your brain。

We going to count thing from user to space， obviously if it comes to big。不家先系点解啊。真的我的。The out mirror。

It's going to depend on this thing in， the size of structure。喂。Very。🤧。There's a check here。

 making sure it's not bigger than just 30 is。So there's unsigned so there's no signs base that's too clear about。

 right？Size of gives you for a given structure of for a given height because to how many bys are required reference。

It's an un beside。Because you can' really negative。我。后跟住再。Well， how big should it be for this to be。

一 can。So over to。都是飞个轮位。Yeah。Because this is been多。Then this is 2 to the 30th times 2 to2。

 it's a 232。B rap。And indeed， it's input。So this is insufficient so as' a check that's there because it's supposed to prevent overthought。

 but she's not。Good。After don the time。Hereson电话。Here you have an office three user fit and look they're like。

 okay， if office less' zero， yeah， that's so good。Or if about this greater than the biggest onside long maximum that could be here divided by this number I'm about to multipier it。

 then two stuff， make something equal to opt。長く。Possibly to the issue and that's very sure。

I' tell you that 30 stupid architectures， there's no problem。他对き很见。聞て状。你觉咩。I think lot。

So what are we check？嗯。We're checking if this wy little thing here think of it's greaterer than2 to the 64 divided byton over here。

Probably not， probably not true。And then what sponsored by。

So we didn't check the right type while on here。Idom robots check is indicated。Oh。

 here's the fun one， here's two one actually in a row。There's a 32 bit inte， you 32 32 bit uned。

It's only you get from the newar five packets internet。

And then check if yes is greater than the problem is not to go too bad。

 you know of course you don't do go this right， do it in the kernel。

 unfortunately so if yes is greater then you're allowing mass to verify this thing here we're going to do k molecule or this stuff。

What's wrong of that。など。Well， this here。Oh， yeah， you saying thing this before， yeah。

 do you like that。helello。I tell you this is a problem also the exhibit it。这不か。

Because it's very difficult unless said same thing。L Ka Malek who still tried to be somethingless。

Yeah， because this multiple here could be kind at the maximum， then you add the size of art to it。

 so should never allocate it。Space for。Yeah， and then the wrap ser。Exactly。

 what about the second one over is here， somebody tried to do something too specifically。

T about that， right？So if none is greater than。You along max divided by 64 bids。嗯对诶。Sting here。

Did they。I think think is an word of operation。哦。Yeah， youre at a known。

 do you math correctly right if you want to check。This is the big for heat。

You got attacked in expert rate on the nice。Enger should be this one。seriouslyiously。

This is a car program。そっ。对。The first one here is to forgot the whole sense of our business。

It's kind of like doing this here with A。I forget what they。Whi is important because you get it fund。

啊，翻。News are funny one。So similar to one my I think I've shown you a similar before。

Here's like the three status thing unsigned character that comes up。

 it fits here and so forth and you check if become was actually been minus long。

Stillill the stuff in the citizens Bruland， there's no I to， some of an exploitable woman village。

Now， we on earth would stay as we might as well。Well we mean that re status was minus one。

 this is what this thing here is， but it returns to。And then a bit thing。This is very negative。

So you'll get， so this is how the folks come un yourself。I have a whole this more here。

But we can now。We can leave it that since we're out of time questions before we leave。

Office Officer March proceed agree if you want。Just examples of course university。

Thank you I think Professor。

![](img/7f5a04ddd9c19078b4c21858776a8835_15.png)