# 【全集】埃默里大学-黑客课程-计算机安全与漏洞利用-中英字幕-p17-Lecture-17---网络安全--BV17YQmBoEG9_p17-

我喂。So。2 announcements。みた見た見た。で分。Have the Mc their。这是单子上负责。啊。So yeah。

 I posted some fun contemporary to on， including two two final from。

So you can get that clue into my psche， oh， I ask questions related to what。

And when you look at these 19 to 23 page documents。

 you'll probably put those over three hour finals of their own what you experience and they also cover an entire course off of which you haven't taken yet。

 so if they presssteror and you're like， oh， you didn' learn this。Yeah。で。

So the things that you're kind of thinking are like， oh。

 this sounds take something that was in one of those labs， I have no idea what's going on。

I have an ideas do the exercise again。know， we're trying to think with on the old。

 It is pretty heavy on the。Did you do the first assignments or not had about on？It is close book。

 show no poem， no one notes， no nothing。Scrs there and as you enter the classroom。

 you can bring a pencil， chocolate， and they collectulate there。Start report。诶。I won't be there。

 but I'll be an inspired。I trying to see was going proctor for me。

But that should be somebody who can either。Answer your questions or operate a mobile device。

And call me up if there anything。是不是？Will be in class， next one。Any questions。有证。我啲生嗯。今为好。あ。

not me a class。by out。对。我's little that。嗯。1 question。All what time？Oh what topics are for the mid。

 oh， that's a good question， thank you yes。So。Everything until Wednesday thing。

 everything covered a lecture， every homework that we've done so far。That you've seen in your lives。

 all of that could be on the difference。嗯。So。If you are。Looking through the slides and so forth。

Picked up the little I those that I mentioned so I' like I may ask questions about them。

 and you'll see in this practice exam like one type of question。

And they ask the people question about like， hey， is this statement to false that I say is that something？

Sos plausible or unless you'd be like， hey， look， here's a computer and here's some information to the computer。

 hack it， you feeling right a little essay， but how are you going to hack it？

So those are the range of question。明咩。Examine is also more than 100%。

 so you don't have to thought that every single part of it， grade on my famous is 110% scale。

there's some leeway for third。I don't cur。能个。Is the right thing to do it？

Yes this is where're in the entire class。Do have high grade， better？agree。

 it's a little bit the correction that you get from firming doesn't compensate for the lack of opportunity at any limited number of things。

I don't agree。I try to precur a little bit by having 10%。So questions areとこと意識。Other questions。

 those are great questions， thank you。你 know。Being spirit go through it， you through it。

But if you jump for office hourss or something with questions from the midparman。Happy to grow early。

 or if you have questions on Piazza。question this know what's going on can you tell us what's going on I't to do it but in general I think it's more like you guys can go around with Piaz and be like。

 hey I'm thinking about this question and like what are you going to think about this？

was the lecture in this curriculum heard the crowdsource it a little bit。

 I'm happy to be involved in that， but I wasn't planning on using actual lecture time trying of through old data。

Permbs of the past slip gear go for example。getting。

everything's included until until the until the minute of the exam starts。

 everything that you learned with Proci gradient is on the agenda。Yes。Yeah即系。嗯。冇。

I always join that like I ask people been any outstanding questions people are doing okay？出来。

Everybody has started， right？Thank you like。嗯。Good， okay， and it's been kind of fun right， that。Aby。

嗯都是。So， so we were。Now we'm kind of venturing over the breadth of security so we're taking kind of different topics that constitute some of the many domains that security entails so today we're going to talk about network security so some of these obscure concepts that I've mentioned in the past may make a little bit more sense after today how many people have taking some sort of networks。

All right。I feared this would be the case， which is why I'm starting with a networking prim okay。

 the Internet is a series。

![](img/c8aa8f5a3185217f0fa65362c8ab3619_1.png)

Can we heard pre statement？咪首好。嗯。What is the internet。

 so let's do kind of like a quick cover about what it is。So。If I ask you what the answer is。

 then we have a good answer for it。再关钟。きるしら。Prety much yeah。

 it's a bunch of computers of various forms some of these computers called routers computer computer are something else that are connected by some sort of wiring with some of them a wireless but most of them are kind of wired in the backbone divide it up into this kind of hierarchical structure that you can picture that you have like a driveway in your house and so forth you have a street that you live at and then there's like highways and so forth and that whole analog also holds true to the internet So you have these backbones here So suppose you're this user hair。

 there's really ancient computer right there Now you're in your house and you're under your wireless you have a wireless connection to your home router like your wireless router。

 that one has a physical connection to the ISP a number of hops that we can skip the ISP itself has an internal network and eventually they have a fiber connection going probably some route or maybe one of these big players and then so on and so forth So these big backbone。

IP have these massive links between them but it means that when you're sending a packet。

 you're actually traversing a number of different hops， a hop heres a computer that's to saying hey。

 I've got a packet， I'm supposed to send it onward something I'll talk about what constitutes a problem just a little bit just going to show you like how this really looks let me just open up a here and just kind of show you。



![](img/c8aa8f5a3185217f0fa65362c8ab3619_3.png)

The trace route， for instance， I I got to let me just log in and yeah， somewhere here in the。

 That's fine。呃。Works。Okay， well we wait for this。没。

Probably what happened was that it was spawning up a new container for me to log on。それ这ら。HOkay。

 I'm going to。Talk something that has a name Google I's another computer then。 it's disappointing。



![](img/c8aa8f5a3185217f0fa65362c8ab3619_5.png)

Start on the machine here since。I have a few duplicate。嗯嗯哼嗯哼。

W's been most of the request for the long。The internet is slow did you get to that？Okay。

 so here we are here is I'm going to ping Googleo。com now what does it mean it means that there's actually now and we this class theres some that takes place that's able to say that all you 216。

521911。顾分睇你嘅啊。So that's an idea question。correspond it's actually not the only app correspond to Google account if I ping it again。

 I may get that。 but if I ping I dont know， Google do co， I get a totally different address。

 heres that 100。And this is actually an a that specifically chosen for me here because it's a part of Googleo that's close to where this machine is physically reed as low pro trip。

Anyway， what are I doing I'm sending a packet to this particular machine and it's responding to me。

 it sent me back 64 bytes from this node over here。

 notice that then you got a weird name back well actually this is the part of Google's massive infrastructure 100。

估个。Wch is with the。Jo number。100Anyway， so this is their content distribution network just for fun anyway。

 so we just send a packet here what I wanted to really with something a little bit cooler Rod Googlecom really。

What's up with that？嗯。s just to the。And now the packet become transparently routeed by all the places in between。

a packet that has a short time to live meaning that oh if I've traversed more than one half I'm just going to give up and die so that means that some rot in there just' like notice this' is winy packet coming into and I's just like there's a packet that died it sense to me unless I said" hey。

 I just lost a packet because of some reason it。As a part of sending that information。

 it gets to know what the problem is so。Increase that time to live gradually and get to know all the routers that are going to be touching that so we could see the route between this machine and Google。

 should be really fun。呃。There we go， trace road trace path。

 fine Okay Google route route there and then it gets two responses for good because the goes to several hops over there that similar went over Sweden for reason then Den and then Sweden and then there's no becauseing what's happening's the internal network of Google and then I guess eventually it's going to be like。

A response。No， I have to really go through that。Yeah。

 so the number here at the front is the PL the pencil lid seem like， if I want to go through 24。

 can I get it？Well it's this dark matter in the let's pick some network thats less dirconian any takeers。

 what's a good URL anybody have a website？呃。Rose rose。 co for。Okay， let's see what happens now。

I look at it the same place？ let's pick something in Europe， that just like BMWA do Germany， Okay。

 yeah okay。So now going to go over here and over here and then Hamburg Germany but notice what's happening here on the right。

 you're seeing milliseconds this is like how long it took to get a response from that internet。

All right。Adding up， right， so if you took like 100 something millise Is do。

 just get to that destination。Is it way for us to make those posture？你是不是出现了。

With your knowledge on the internet， if you were to reengineer the internet a little bit。

 could you make it faster？What is fast。There's really two things of work， it's above the latency。

 it's like how long do I send the packet， how long until it gets the Miller end？

And I'm going just put the volume of things that we send back of course if I can download one megabyte file really quickly。

 one gigabytes file really quickly or not， there's two different things and those are very different things。

So bandwidth to it， which is about the volume of traffic and you go back forth。

 that's something that we're actively trying to improve in the internet by building more cables。

 thicker cables， better connections， shorter routes， all that stuff， right？So yeah。

 you can now get Google fiber and you have like I don't know how many gigabtes per second at home make a dollar pains that you'll never need。

对。What about latency？Autronomic latency。嗯。If I'm talking to a server in Australia。

There's some limitation about how quickly I can get back。😔。

The limitation comes from the stupid guy Einstein， right it's like the speed of light。

 he like capped。Tpped all communications of speed of light， no we can't go fashionsqui。

 we can't even redefine the speed of light to be faster。

Like we're just bound by the stupid law right so that means that there's like an upper on how quickly you get information from one side of the planet to other side of planet。

But your company and you have like oh， we're making a game and it has to be really responsive with people get picked up in this stuff using the game right so how do you make the game or something more responsive if you're bound by this kind？

Players just around the globe are not service to the di。我觉得。悟空。Yeah。

 I can service closer to the user， which is why when we picked Google， it was actually in Sweden。

There's a server for Google in Sweden。Now internally， there's a big network of things。

 but Google White itself keeps a copy of everything that you might need in several places that are geographically close to their ends。

 that's how we deal with they。So that's why when you're watching the Olympics or something。

 youre trying to download it from something that's very close to your ISP and there's a huge push out to having better content distribution like that's very interesting。

Anyway， I think we got deraed a little bit， we were talking about a series of tubes and by the jo questions because this is on the information session called networking。

不。The third culture here they're called autonomous systems。

 so in these entities they're usually owned by a single company。

 they have many different routers and they're printinging together。

 but it's all part of like8 part of the Google or Comcast whatever and the way they talk to each other to know that like hey there's route over there and it's not the route over there and to know that。

 hey， Ive got to pack it in here and I'm going to try to send it one words， where do I send it？

Well that's an interesting question myself。Suppose the internet was just this giant kind of treat。

 right？Then it' be easy it to just like， oh， I'm just going to send the packet forward on the tree and only eventuallyil reachs the only path that can reach its destination。

Yeah don。认。So just that when you are。Thinking about the all I' going to this unknown place somewhere in Georgia or like driving to California。

 you have a number of different routes you could take。

So how to do kind of Google Maps for the internet， how topack its fingerprints？

It would be kind of wasteful of every single packet of there used be something event。

 of which there are many。Made it to be like， oh， what's playing？It's optimal roof right now。Oh， okay。

 okay， sorry， right？That wouldn't be very helpful。W't be a good。Pros by which。We can get。

So there are destinations。E。So the packet come in tellss that it been split up。

 and so a packet usually about 1500 bytes。Now that's a good thought though， for a while。

 they're like， oh yeah， you want to send some data to send all the data once and then like everybody else is waiting for the connection that's dealing one bit of time just just is waiting for your time。

Whatever it is to be done。So we rate big things into smaller packets so they're the most efficient enterprises and then send them but suppose you have a packet。

 the packet has like been sent to one of the computers over there and someone used to find his way over there。

And you don't want the packet to be fully aware of every single possible computer in the middle because that's a recognition and it's changing all the time。

 like somebody might bomb 18T for whatever reason and these things could be severed you' need to pick a different route。

 how you do is that。When they decide the internet， this is one of the prime considerations saying。

 oh， what if somebody from Chicago， we need to make sure the package can get around Chicago so they have a law redundancy program。

How do we have packet have information about it？我知道。They know where they want to go， ultimately。

How don'tば。本ての中です。ぱ。Or it can be that somebody's did for you already？

You're going to whole memory where。Who's your you walk？一。

I have like each of the node sort of like you a point here to where they。There you've got。

 that's exactly what they do so every single node there， every single point is like， oh okay。

 I'm situated here and I have some limited information about how the internet works。

 but I get some information about who I'm pairing with and whatever you're going to packet that's meant for any of these apppates。

 I'm going to send it from this link and for the other operatorses。

 I'm going to send it over that link。但是。So every single router is just kind of pushing packets slightlyly forward to their destination but they really knowing where it's going and there's this protocol called B2P border gateway protocolcol。

 which' is an ancient protocol really easy to attack attackers regularly attackers to disrupt the internet。

 but tries to have all these different routers， these movementnots over here to kind of talk and decide on the short route so to just runvari of taxstore algorithm saying like。

 hey what are the short route not between right now oh cool you maybe run some of these epic or over there and these stuff？

Ultimately， Peterra to source a list of things where it can make progress towards。

The destination for the largest number now。Make sense。对。Now， the messages themselves。不断て。

They're using some of the PCCP pipe， which I'm sure you've seen。How many people know what Q ofGP is？

Praaise on nose， nose。对啲家。啱。So physioi is the suite of protocols。

 which is just really how are you going to do messageation。

 so let's spend some time on thinking about what the looks like。When't that diss the internet？嗯。

Of course， what they wanted to do was to be able to have something that could。

Sert of the maximum number of applications， right？But it would be really。

 really wasteful if you would try to architect and be like， yeah。

 I'm sending bits right now and they're all just like there are voice bits for like some audio call and somebody's calling and then there's also just sort like pictures of images and then there's Intel。

 we're just showingoving it all together right and somehow it's supposed to get figured out。

Because there's so many different things I can wrong with for instance。

 suppose part of your voice pitch get lost and somebody has to figure out how to。

Do fall colors and that reconstruct the missing bases and all gets a really hairy to part the problem。

So on the architects， look good they're like， well。

 let's break it up into kind of layers of complexityion。

And so they defined the seven layers of what the internet is。😔，Where they're like。

 let's have the physical system itself， like the actual wireless， you know the actual wired。呃。

Just hardware that connects to endpoints， let's have that just worry about how to get bits over underneath underneaththannet table or a coex cable or over a wireless。

But butまで。I'm not worried about anything that's a book。It doesn't care you're playing Starcraft。

 it has absolutely no interest in it， it's just trying to shutttle bits back and forth。

this is the physical error。Then there's what called the media layer where you have a little bit more information about there may be other nodes that are kind of competing with your crisis if you're on wireless。

 there are various kind of wireless notes that are also screaming that you have to be aware at the border if you're on ethernet there may be you actually have to kind of wait and be。

So here how見。You have all these kind of visual cables that are collected。

And then one note this might be like can I and then another note start talking at the same time they're like whoa I'll just write a little bit and then I'll start talking together and they're back off all this time and it's like it's like awkward conversation with people looking at the feet and kid I know。

 okay and they just try to find a spot where they can kind of only by themselves and when they do it's like why I heard that' be cool I don'll process that information which is broadcast there's really an awkward protocol。

Yeah， so that's like media and media access， and then there's a central thing called the IP label。

And I'm throwing this kind of hour glassors here to highlight something that is really cool。

 which is this design that was deliberate here the internet to have a very narrow waste。

 meaning that there is simply one protocol that can bridge all the application level stuff that's further upstairs。

With all the more hardware oriented stuff and some。

Why do you think it would be important to have only one protocol here？大こに。

Notice how you have a bun here， bun here， and that's same thing up there， but just one here。

Those are making any changes。对诶。Suppose you all like， oh yeah。

 we have to look a different thing enough TP or something else。Oh。

 now I have to change all my drivers that run on TCP on IP。

 as to all my drivers that are on TCP on IP2 or whatever it is。

 and so that you have this kind of plethora of connections of way these things can interact。

That you would have to worry about， that you don't let me have this now this is a brilliant design。

 they have a competing design somewhere in France that didn't have this and not just kind of Dar Iranian death because of the nice。

You the nice design if you get out of this so this is the IP layer。

 all that the IP layer does here is to say take a packet that somehow arrives from any of the applications above and just slam a source of the destination on front of it。

 it's like taking it like show me whatever it is into an envelope。

 getting a source of the destination on it and just sending it down to the internet layer like please forward this packet for me。

It doesn't care if the package gets lost， it has absolutely no value for these packets。

I believeous stood。It has absolutely no a concern over where things go all it cares about is let me take your stuff and show names on it。

例对。And the things that its。On in this envelope， the stores and destination are called IP addressess。

嗯。So further up， TCP， what you heard about UTP， which you may have heard about if you played games。

 but TCP is let's look a transmission control protocol it's this responsible before sending packets reliably。

 meaning that if you send a packet and then gets stuck in a sew or somewhere because somebody was an excavator and just buried through a cable that was currently carrying your packet and lost or if somebody had an over provisionvisioned throughout or summer that's running so hot that it just like mount so packets on that so there are all sorts of weird reasons for why things could get。

Thanks for good listening to me Thursday。There's like a pair of hunter somewhere that like。Shart。

Cable that I carried most of Google's workless and they。You shown her eat it。So yeah anyway。

 almost the PoP actually has a huge number of roles that it does。

 so it waits until it has all the right packets and it's all in the right border even， because yeah。

 when you're sending even the same file across the internet。

 it can be divided up into packets and all of those could take very different journeys through the internet。

And theseB on the other end are supposed to glue them together and make sure that they're all in the right order so that ha how lo。

 whatever conversation you're having is actually fragmented corrected and if it's missing a fragment oh。

 I'm missing a packet like it looks like there're supposed to be smiley here but I don't have it。

 it's going to wait until not smiley or through Kaztan or wherever it could route it and finally arrives and then that gets transmitted upwards to the application。

Heaceki has a lot of burden of that The second thing it initially does is congestion avoid it so it is trying to slam as many packets as it can through the internet until notice is that it's kind of exceeding the healthy dose it's starting to not get packets back fast enough in which case it got a halves the bandwidth that it has and then keeps going laying early up and then we notice it hits the bar again and hals again so it creates this weird saw tooth。

Just to kind of be gentle with other people using the internet so that some consuming own。So u is。

그这 뭐。Unspoken twin of TCP， all it does is to try to send packets and that。It doesn't do any recovery。

 doesn't do any bo hours，t do any congestion with， just a packet with the equipment？

Now that's very useful for games where you're setting that so many packages about how you're killing all these people in whatever game you're playing that you're overloading whatever network you're on。

 and even if some of these things get lost，Whoho cares。

You don't want to spend the burden of doing conditional ways you want to reengineer exactly did like did this shot happen exactly in this way or is this person right exactly here or there。

 you don't care， you're just like if you this package， so be it。So games them the favor。

One thing that he ask going for itself， which we'll be talking about is a little bit of security。

And that it's hard for you to actually imitate somebody else's decent possession。

 no problems to imitate unipity and boy will really make use of that。

And then we have other N toN application protocol here called NSSMTP， ACP is over。

 one of these with parts cut extensively， ACDP， right。

 gasp and post and all that stuff the websites car， they're just working over raw PCP software。

As in piece， the way you send email， of course my protocol myself theres a lot of brokenness。

 I can send email from whom I learned I want right RP real-time protocol for media。

 a variety of others and then of course on top of that you have your email times or your pro or something and then you open up an H connectionction using a PCP let's spend fragment ID packet and so。

こさ。そぞの内容てはい。And this is what we're going to care about in the course， these legs。

 I'm not going to have time by I want to talk about tastinging， I think。

And then Mark willll take a little bit for while but let's him the next month。By the way。

 any questions shut them out？Now。Let's start put this end。

Where do they end up giant black coal somewhere the collectible your lost pocket It's actually a variety of things usually what happens is that somebodys sending packets faster than the receiving can receive and has's like a buffer and it's a limited buffer because it's like a fixed hardware thing it's like 215 megabytes of things that you can keep and then once you exceed the 350 mebytes it's like well I could kick something out or it could just drop the new thing so to just drop the new thing and not record in this limited memory in which case whoever sent it。

to still have to keep a copy of it， or it already drop by itself in my space。

 the actual send will have to figure out that like aend is and it didn't arrive right。

 so they a claim with Amazon or whatever just we send the same information。喂。And yeah。

 the mysterious version of some about doinated。嗯。我不手。Thefical， this is a really。

 really cool idea here。They mentioned you were trying to tackle on this whole pocket loss issue。

 as's me mentioned， suppose you were trying to like engineer and be like， well。

 we kind of wanted to make sure that not just that Pakistan get lost， but that it don't get garble。

What if like theres space rays that attacked your cable and injected bits into various places what happens and flip things around instead of saying law。

 you saidTI right and your conversation has not gone completely done just costsically there was something that made this happen and shifted right bits you don't want that to happen so you'd like to detect those types of things。

Quest is， where are you targeting compare what they？

And this is something that is me for a little while。That， in fact。

Suppose you have every single layer trying to the detection of whether or not something correct with just like a check somebody。

It is still the case。That the endpoint themselves。Whatever application they're using it are going to have to do。

Glu such protections。Pro themselves Daniel。喂。So if you think about it。

 applications think that they're talking to other applications right I'm just a snapchat thing I'm opening a new snapchat into or whatever。

 I'm on web browser and I connect to websites right so it's not mono that's operating underneath that there's TB it's like I'm going to be connecting to somebody else who speaks TCP it's in practice in particular order and I'm I'm doing all this stuff right and I talk to an I protocol I took the network and that's when send I packet。

It's broken down， that gets sense to some of the intermediary that understands I the brought it forward。

 and if that there's actually in that career， I'm talking。

 I'm a network card and I'm talking to my Robert also as a network card and I'm sending the bits here of this wire which right？

The end end protocol is effective in saying that no matter how you're getting information from anything in an application。

 the intermediary here。It doesn't care that you're playing stuff。😔，Ca it is an email。

 it doesn't have to be care。It is not supposed to be doing checks of whether or not the email is malformment。

 if you're missing some Star cr packets， if some location information was left。

 it shouldn't really care about anything all on just like let's get the envelope closer to its destination。

 just like T， right？Fed isn't supposed to be like oh。

 checking everybodys like that's going to fund it， but' throw it out right。

 that's too much to ask for that。And it doesn't help anyway because by， by the end。

 when you open envelope， you're going to chat。Whether or not' a smalls problem。Right。

 I would like to check credit。So the design was delivered it to have this be as fast as possible。

 it's intermediate things and to do as minimal checks as it needs to so that everybody's imagining that they just talking ends to end with one another。

 so we don't need to understand application launch on an network except and hosts much cleanerer。

And imagine how complex artist has to be is they have to have full awareness of all the applications that they could be sure。

Just updating your router would happening I that to read two days， right？Soどにしたて product。All right。

 so。I me implement this different layer， so let's look at what the packet really looks like。

Suppose you have your application message， this is your message that you're sending。

it's your data and nobody cares what your data really is。

 what happens is that they're sent down to the next layer。

 this is a P layer where it's fragmented into multiple different pathways。Its been05 today。

And at the very front of every single packet， you put a TCP header。

 this is your on the what you're going。And then happens could program is the second and it's ordered。

So and then PCB is going to talk to this I there and say。

 hey can you send this on the internet and you to look at this entire lab over here and say hey。

 I don't care what's in there I even care about the PCP header。

 I'm just going to take this data and there just not all message of the size I support and I'm going to put my IP header top of it。

The IP00 contains stores and destination。诶。第个。Here on things。

And then I just sent them the link layer and the link also set its own header on it。

 which is the Ethernet header and also a trainer， what is the trailer roots to sing like， hey。

 I'm talking， I'm talking， okay use my packet， if games I'm talking I'm talking for the ethernet's really shouting out。

我的。And so when it gets received on the other end， suppose like here's some host and notice is talking。

 here's the client talking to the protocol itself， you get this additional frame that that。

 it's talking to them the physical wireless adapt in this case here a wire adapter。

 you get sent to the router， a router is like， hey， okay。

 I see here there's like a destination that's being put here about this even a there。

 it's supposed to go to this other。Brow got this other computer that's connected to this browserr。

What it does is that this takes us header here。And change it to， okay。There。

 you's supposed to go over here。This is routing， it goes forward dimension onward one off at a time。

同。Okay， and then eventually it makes adherence to that water and when these layers gradually with shut off。

 it will open the envelopes and look at what's inside and kind of shut off these headers of add it on eventually a server there and took with just a data。

Olivious to all the misfortune that have been done。嗯。こりこね。局さ。But rather itself， yeah。

 never even looked at the data I didn't care it， because， oh， where's the next thing？Itた。怎么都问我。No。

What we just talked about here was that the router someone was able to figure out that it was supposed to go from this machine to another machine。

So how do we do that， how do we have these internal to our network address？For instance。

 if I'm talking。Wirelessly here。Varless know that I'm supposed to be sending hacks upstream and that's supposed to be on the internet versus something coming from there to back to hero to somebody else。

こそれた。There's this protocol calledArc， or a specialism protocol。嗯。I have the loop layer。

 and let me just show you this。The link there， every single machine。Has。A name。

 and the name is not an iPad the name is actually。Something like where is this？co market。

So everything single in one of your computers and your phone a feel forth。

Every single wireless card or Ethernet card that it has has a unique at of for public marketers。

And this is an example from Mac， it actually has a lot of information and tells me what manufacture it is and so forth。

Let me guess。Who collects this information for us？Yeah。

 you ever need to know where your Macverse is called NSA it's a unique event for a computer also means that for instance。

 software that wants to kind of know that you haven't pi itself。

 it's going to look at things like a Macverse to kind of uniquely identify by computer， right？

You can actually also thank these for an hobby。B so that's how this linked layer par to each other so this is T kind of just above the layer where we're descending pitch of wire。

 this is how we figure out that there's some other node that's connected to the same router and we're going to talk to that node。

We're below the  aator。So that's layer two。So we use Mac addresses that we say like， hey。

 I know that you have this Mac addresses there， I'm going to send this package to you。

 now why was that decision made， It's because we somehow know that。

The note that we're talking to with automaticmatic address has also a specific IP address。

 look in the example over here， this interface over here， you know whatever has this。

The levelvel2 Mac over here， but also has this IP address over here。电都书啊。Okay。 good， okay。

This is going to funny， so everything has two names。What are you met person？

So there needs to be something that translates between those names like I need to know I want to talk to this IP address here out in the world and I want to know that I have this router and my router is I suppose I look at this machine over here。

 what's my route here， Im going to say my default router is this IP address over here so I need to know what math address to put down to get to this node。

 otherwise nothing happened。So I mean some translation between and that's what ARP gives you。

 a translation between the names at the layer two and layer IP and Matthew。

So how would you decide a protocol like this？In your beautifully utopian world。Yeah。

 so it didn't be exactly what it。They created a protocol and works as follows， hey。

 and look at the modern computers that they had one that decided this protocol right。

 that we were really entering the 20th entry here。い thank。And with 3D itself so itll be like hey。

 here's Jessica's computer， Jessseica probably really old by now just saying， hey。

 who has this iPad you's over here， 192168045 and it just shout out as it brought us back into all these different things over here then。

Yeah， what's going happen？One of these two is like， hey， it's me。

 well it's me and this is my Maccoos over here。What could possibly go wrong？😔，不 this。你我全整嘢。Exactly。

 right。If you see anybody here who has admin privileges great okay you don't the protocols like this anyway。

 so of course you can poison our poison as well as， hey。

 there's a packet here for one and21 dead1 100 right here and here's Alice over here。

Router is like I haven't seen this IP address before。

 I wonder what machine actually has it so ask to everybody hey guys， listen up。

 who has the1 two to say 1。100 packet just like a packet waiting from them？

And then one of this is like， about to me I don't know So here's my heart address back and the writer remembers I'm like。

 oh next time I see talking about I'm sure remember that I was your。not。I the question is right well。

There's a cache that's operating here so that you don't have to send this type of packet on every single request that comes into the network。

 you will remember things a little while， so guess what you could possibly do。You can。

Some things even if nobody requested it， you can just announce it'd be like， by the way。

Tack it arrives to1 and two one if 1。 100。没。I everybody everybody come back。Okay。

 we just like write it down to log and then proceed with our life right？我再呢事。

So yeah the solid education is completely fully trusting protocol。

 everybody's friends and happy right so hackers of course have split this to like snoop on the traffic and they sniff out packets to see what you're talking about so they just taking a copy of all your packets and with education information you take of your sessions they pretend to be you so if you're in a physical land they' like oh。

 I'm Katherine at I'm connecting to the weird sites over here like then then a few just going through the window where we have suitcase。

Or you can put them out in the middle。Catherine is talking to me and I'm talking to the internet and I'm getting copy of all the juy stuff he's saying she thinks he's talking directly to the router is actually talking to me let's think about that a little bit so suppose you have。

T a machine here okay， and we're can configure I'd be performing to send packet to the people's land。

We're going to send to this one here a fake arm response because even if nobody requested。

 we're just going to say， hey。I am the router。Yeah， I've decided right now， Im tora。

Everybody say if you want to send it to your default1 and216811 that's me you send that out in order to say oh its brilliant now this victim over here this poor person is like。

 well I want to send this census documents here to Ri or whatever is someone send it like do you send it over here to the Sws"。

So's a destination that you want to send it to。What was the Macs for the router that you think there of。

 which there's actually no sense to this person over here in his ropegue？You， or however。

 is of this affect network credit。And lot of this person said， I oh， Ive put this packet over here。

 okay， I could inspect it。showhove it into by of pre and stuff。

 and then send it almost to the real router to the internet。

And packets come back and they first brought it to me because I'm the route and then it it in fact here to Alice and I in the fact here。

 this person never knows that they're not packet directly to。

Whatever is so that can authentic they can。And loves this。

They invested massive infrastructure to do that to anyone anywhere。

 they actually have physical machines inside data centers in Italy and where not where they can be like。

 oh， I want' to take our that person。Now when they took the Internet and they go to a website。

 they'll inject malware into that thing they oh you want to download Candy crush here's Candy Cru with some extra of candy and then yeah you get it back and they take over your computer that's what they do that's why they're not really so concerned about encryption。

Because they don't have to break encryption， they just have to hack your computer where you have your teeth。

到。Anyway talk more about that so men in middle this is a really fun impact it's hard to be packed whenever your SSL certificate or your SSA says。

 hey somebody's doing something nasty I don't recognize the certificate what's happening it means that you try to have a secure connection with something on the internet but really you're having a true connection connection to this person with here and they're then having a secure connection with the internet and they're seeing all the unencrypted good stuff that you're feeling in so allre connected with Gmail so oh yeah let's me amGmail right here I have here special certificate。

It means that this person astole forwarding every single package with the real team wants send things back and seeing all the intermediate information。

ね。They are built in tools in the Linux within this public。

 just you're going to show you how you do it。Okay， oh keys of key。

This is what is contained in a TP packet， so we have like an IP header right here and the IP header has the source of the destination of the To Chila。

 as well as a few other things like time to Live which we were explaining before to figure out how far was on the internet。

 the length of the packet， type of service version this is version4 until how freezes over when we start using IP version 6 the header checks from itself just to kind of make sure that we're not garblling everything in this packet and some good here and in the TCB itself it has some additional information which are the ports。

That's remember ports， right？For port 80， what's port 80？A andP， so if you have a web server。

Let me show you something let me just open up a browser here I'm going to talk to Googleo。

com I can say htp protocol and then just do w。google。

com I can do exactly the same thing especially the port I'm going to connect to port 80 just for right its because by default if I'm making a PCB connection。

For web based stuff， the default portfolio that is date。For SSHS， people422。

huge number of these ports that is' good to know， that's here in ETC services。

 these are all the ports you have to remember for the exam。Too bad it' close work。

 No I'm not that evil。But I thought about it。Fun stuff here is SMTP。

 this is how you have your mail stuff， time servers in port 37， who is is on43。

 so all sorts of good stuff。算了。Anyway， so that's actually contained in the TCP header itself。

 what was the source port what the destination port？なし選人しっくりした。I don诉 them。These are。我信のち can say。

This packet was over 789 in the session。Very cool now from the thoughts just like， by the way。

 as I'm attendinging this packet， the last one I received from you was this。One of your sequence。

I grow this part of feet。Just so the other person could be like， oh great。

 you've seen lip many packets， that's awesome then I can get rid of them。

 so I don't have to keep the on for retransmission later。う喂。Phole bunch of little flags here。

 urgentin， a S， sin act， anyone？Of course。This is things about， I want to establish a connection。

 in which get you say sin， you want to synthesize a connection。

 and then the other person will respond， oh， actually all this。

Acknowled of thing that you're trying do to start a and you start with you respond to the Sap。

 taking two things together and be like I would also like to start a session with you let's be friends and then you keep doing something finally when you tied out this person you're like yeah。

 that's going to end this thing here stuff you it's mean or whatever it is you want to say to the other endpoint here and then of course all the data is。

大学ともはなでいていただ。All right， so let's look at the TCBH in more detail。

When I want to start a new function versus with Google right there， here's what happens。

I is a crying， I send they like，Hey， yoall。Can I connect to you， please？And I send my。

 like I say that it's a synthesis of new connection， and I put in some sequence center。

 usually it should be something like one thats first patent my sequence。

Response is going to be like he cool yeah I like that yeah you should have copies and that or like right now like and to send that their own center excuse or something like one right and I acknowledge that you've sent up packet number one so you can discard that from your inventory and then cool lets party so it's like sit I right isn't this how you're most of your。

Hello， hello。This this how conversations kind of go。

 this is the most they all way of having conversations， but it's how the computer does。O。Soう。

アパティ sequenceますそでで。这什话。That actually means the de door here。

Create a connection on behalf of someone else because there's nothing that limits you from putting in any source IP or any destination IP in any packet that you please。

公式のターフ。You just inject it up pack into the internet and it just let go right it to where it needed to。

The only thing that is missing is that if you to see the response to your packetctic。

It's going to get hard it to only person you are attacking， so that's not very useful。

 so you can kind of combine an injection。Now to prevent that， people have decidedre like， well。

 maybe it's not a good idea to dispar all the sequences at won because it's so predictable。

Or if there's an existing connection going back and forth， I can be like， oh yeah。

 and then like so many texts faculty have be like， I hate you and that becomes part of a conversation。

 you can do it because you can predict。So average was made to try make decision even as not predicted。

By having a random sequence number to start with a random acknowledge acknowledgement number。

 which means that deic when they start to unpack our connection。

 you has to guess exactly they a cheapest number， this is a 32 good industry which has how many possibilities。

Whats his？播开。嗯。Me a lot。Of。At least the failure。Yes。

 really3 them and four to the package before where it would succeed within't lot，嗯。I。

So it's actually in the heart rate been for this region， UdP with no connection。哦。

If I wanted to check whether or not the port is open。

 so suppose I'm in this Nfarious hacker fit there， and I to just check to see if there a port opens on。

 I want to see if this server that I'm trying to attack here is a web server loaded or IC server or something else like that。

I could disconnect with this and I'm like， hey， I want to pass your port 667。

 which is the IC port and now they're going to respond with that， yeah。

 let's cool let's have a connection。We' get into technology or we can send in。

 then we get back on RSDP the that port is close。Or。

 you might even look at a response in this case you just deny access。No有。Let上。那这个吧他有。I。

Do something slightly different to pick on whether or not Portugal。

What can you do is just to send like， hey， we should hang out some time， oh， I'd love that。

 and then you just walk away。In which case you don't send an McDonald's man。

You just know that the port is open。You've not finished your handshake。

 you don't establish a connection to check with。这。This is about。嗯。

we'll see from more elaborate techniques， let me first talk about a little bit with TCB's Put。

So as I said， we can forge packet would come from wherever。

So so we have to guess the sequence number， and so we don't see the responses normally because we're smoothing in from somebody that we're attacking。

And so。What them。What NSA has been able to do is to do the same exact thing。

 except they see so much of the intermediate routers on the internet that they can figure out what the responses are so they can inject packets of the connections the amazing。

关灯。This is actually in fairly good hands right now。

 this sppoing business sending packets from anywhere because backbones in the part of the internet they have protection seller say like。

" hey， cool， a package just arriveds into my network but it didn't come from the right place where we're supposed to go and it's not going to the right place we're supposed to go。

あしたら feltだなてやてく。A long of filtering that happens like that we just need dress but make sure that some of these packet get little bit off。

 but intent is about 20% intense that people can inject things into your packet whoever did。O。

Do you guys remember this episode with？Over last week， when DYN was taken dump in by the NSR。

 yes for half we desperately separate from this psycho。So I know。嗯。

So here's one way in which you could do that type of a flood that was done。Could you have。生活是吧。

Sose you have to say。The package different App services and， hey。

 I'd like to connect to your port 80， low web client。And the survey respond， oh。

 that's awesome you used to only hang out。Just case supposed to respond to that。喂。

But if you don't respond to that， this server here still is waiting for like still I an open invitation has a chair waiting lonely for you to kind of come back and eventually for some time on time I good。

S show。不是 really衣服。We do this serial you're like hey， we should hey， we should hang up hey。

 we should have hey， we should hang on like you just keep sending this request the server's like yeah cool yeah yeah okay and it gradually just kind of choke up and get overwhelmed the request because you need to keep state for every single connection with hand。

That's an example of the plug， but the S plug， this was a huge dilemma on the internet for a long time。

If you sent all this in request from anyone， he would overwhel the effect of tank or all the member thats allocated to PCPD requests in the kernel and Sermon was like。

 yeah， I'm kind of overthrowing and seeing a lot of other people。

And so you wouldn't accept new connections through your website because we will be like， you。

 I'm of bothering that。It's not cool。We actually have everything we need to be able to。Overthme。

So everybody's like， oh， this is the end of the internet， find something else to do。

Until this is a weird guy。These at Bernstein。You welcome some folks too。

He's a university a professor， I think I New Chicago think。

 he's kind like this kind of quirky crypto guy experienced this bike， kind guy。

So he was working with Kpto and the US。 government was saying like， hey， hey。

 you can't export that to other possible enemy countries because this is。munitions。

 these are arms right yeah， according to our like our own constitution or whatever they're reporting。

 yeah， you totally can't do this， he's like， oh yeah。So he suits the US government and won。Yeah。

 it doesn't go thousands out of five，' spent several years just yeah， I'm going to get that fixed。

 this is why we can now work on cryptographic algorithms and export them to whatever。But it。嗯。Anyway。

 so he came up with this idea， his， he was like， well。

 actually why do need to keep any state here at this center， so what somebody connects to us？

Do it really need to reserve like a a chair at the table， right？

What about we just instead of sending these random sequences back。

 we actually encode some information in the response？

Now wouldel is the moment we get that acknowledgement later。

We can reconstruct everything that enumerate you。That's exactly what its。

 so in fact you just scroll here and be like， oh yeah， oh that's awesome， okay， yeah。

 we should totally hang out， like here's my acknowledgement number。And it's。

It's my serial number or like whatever it is that it's the number of the chair that you're going to get like when you get and then you just check about this。

And if you get an accomplishmentment， they bring back this kind of note and' like all right， yes。

 I rest haveent it， and I remember it always did so you come in here and you're just like， okay yeah。

 this looks like my handwriting kind up you have this see。O分。Really cool idea。

 so done by taking the timet before things happened with something I dont have to worry about with the hash of the IPs and the port。

 so the only way somebody could have actually cryptographically done this。

 like with cryptographic has， the only way somebody could have reconstructed that number was to be this server and have the information that's on the server。

So you can recover what's called a cookie， it' something a really cool idea。Anyway。

 so a let's do a TCP scan so happier they want to know what ports are open because each of these ports could be running vulnerable services that may be vulnerable to some buffer overflows or something like that。

That's what Patrick offense is and you try to pivot its immune machine，走。This is your reconnaissance。

 you're trying to see like， hey， there's a server here and set this network that I'm hacking right here。

 the Pentagon and there's like a server here and I might be able to get the access to more information。

Let's see what it's running。So we can send back and going， hey， he's poor8 open？

It doesn't look good right？So instead of sending the full board up to close。

You can do something a little bit stealthier about， it does us pretty noisy。

Somebody who's a network administrator is looking at the network opportunity he's like， hey。

 it's4 80 open， 81， '82， 83， they seem like this one node that's like going really， really social。

 that's kind。Let's race some the mal， let's say。So you want to bring a little bit more st in。包括那个。しせ。

ありがとうござ。います。So。Here are some ideas。You can set different flags。For instance of all these things here。

 like we've been using S and synak is have， what if could just like do what's about the Christmas kind。

 you just light up all the different flags and be like，Let send that over。

 it's a packet that nobody is supposed to be able to receive because it makes no sense。😔。

And the responsibility to get back from it is like。喺你位。Or is like？Yeah， this Port is closed。

 and I don't know what you doing。Whiis is you're gotten information along if the park was open the it kind of a really coofzy。

O。It reminds me of what his weird pocket。My brother lies， hey。

 I found this great way of I found this great way to go through a crowd of like a lot of people I think how do you just do like this and then people you through you thought about the implications of it I yeah and he' was like oh oh so let's get saying you said this really weird packet and like yeah。

 it's either love to see it or like scroll away no you said no flash just like。

And other it's going to be like， I don't know what response or we're post over here。Thanks Kevin。

 you say。I welcome yeah we should hang out or like I appreciate you inviting me to hang out it's your first thing that you said to the person。

 but it's case you're also going get hey okay but the point open you're get going to reset like this is the wrong part of the protocol like you're not following the protocol you send us in right so you get this weird kind of responses back and these things don't show off in launches first Windows scan send like hey。

 I'm willing to talk to you and we should talk together and exchange messages off zero at the time。

Which doesn't make any sense to anyone。 Mo it also get like， hey。

You get a zero n dive which close until operations。Now， okay， all this kind of old stuff。

 here's something really cool。Suppose you want to do really， really stealth scan what the idols。

I want to know whether or not this type of machine here is a perfect portal。

But I'm not even going to taxi directly， what I'm going to do is I'm prepared to send out。

A package at some machine， some victim machine of money， if was my machine that I had somewhere。

I don't know， some other candidates， right？I went in there and I sent the same packet and I got back it in that。

 and I actually guess as a part of that some extra information about called IPID。

 is kind of the serial number of the packet that this me received。

Now I'm going to screw a packet coming from the blame machine saying like， hey。

 let's say port three is it open？Machine there receives that packet。

 thinking it comes from the blend machine in response to the button chin now it's like。

 yeah cool we should hang on and this machine is going to be like what do you mean hang on I'm going to send anything like that so send the reset。

Or it's like a another packet at all， in which case。No are doing。

So then later you send another packet to the blade machine and you ask， hey。

 we to hang on and you get a acknowledge what the IPID。

 which is either going to be one greater than the you sound thing or two greater。

 if it's two greater it means that there was a response sent that you're going for you。Yeah。

 so the IP use is on this machine it has a counter of how many packets it's sent in a sensitive other packets for whatever reason。

 and whether it receives a packet here that makes no sense according to the protocols like I'm getting a syn act but I never sent the syn response I't going to talk to you who are you and we sent back into reset your connection something wrong is' coming to。

But this is a good part of。This， in fact will determineign that be starting during4 three。

But because this was sent here。Next time we talk to the blood machine， the IPID， this global culture。

 how many factors it sent would then be two higher。One from this packet that is spent throughout。

 and then one this packet sent the parking machine。Or just one higher in this case。

There must or not have been any exchange between the circuit。We differentiate them。P。あや。Okay， but嗰嗰个。

Hey everything。The operating system is actually implementing different variants of。

This gap is an enormous protocol。Windows 95， 98， they tried for a very long time to have their own implementation of these gravityP。

 which is so horrendous that in Windows 2000， when people tried to use fingerprint and they're like。

huh， Linux， actually it's PPC。Like why is Windows those limits？And then Microsofts thing。

We are borrow some code。So I just took the quote from a previous implementation。

It's very big because they own pretty broken now they have their own part of NT at the market like that。

 but because they're different underspecified things in the。Standard about how you do things。

 different operating systems reactactive in different circumstances so for instance。

 Linux by itself differs from ESSD which is what's usually OSX or the Mac。

 it differs from how Windows is implemented so you can actually send packets you get information about what's actually running on another and website site。

So can like home machines and figure out even more intricate details like， what kernel are you in？

Well I wasさ myく。you get some fun information about the。

And you can even just observe traffic and learn something a little other than you see is using syn。

One of the types to live values is that according to the other who use the windows are in BSD。

 one of the windows science is by so。So this is all part of reconnaissance that's happening to an organization。

重。We have six minutes for DNS。So just go ahead and do it， pause or any questions so far。

All this makes perfect， lucid sense everyone。No leave question。How many people have bought so。嗯分。また。

Good， okay， so we'll be recording yeah。DNS's to DNS here really quickly so most people can't remember simple things these57 I don't remember any of these that you're telling why is it a what is this so you don't really have good luck with having people remember things like IP right like sure internet just go to Google1141 that's1？

The we worked right， and they'd realized that pretty early on the internet that like this is a boomom thing so in 1984 they invented someS。

 they don't make name service so that people can save something that's a little bit more human like a name of a place and get the iPad respect so this giant director。

when it decided decided that the director should not be just like one big central yellow pages thing that was like。

 hey， here's everything， but distribute it。This is of course。

 this time that Google didn't take the heart of killing， we will be with the yellow pieces of。

So DMS was thisized distributed aspect here， so this is hi where。

You read the domain addresses from right to left， and you see that there's this big domain called docom。

And somebody who's responsible for the whole tree that serve with co in order that you could have something like foodbar。

com right and that's somebody that's a ca over here then somebody has。fobar。

com that's a particular machine or somebody owns candy at foodbar。com because you could have peanut。

 candy at foodbar。com or whatever it is。One thing about it this that you can now fragment this hierarchy down into different authorities you can say。

 hey， there's this giant root server here that owns docom and then there's a server here that's responsible food bar so I don't ask soapfobart。

com and then there's different servers or different organization that owns all the candy such candybart。

com delegate you to someone else or you can change it all around and have a different thing and say these things at the entity under the office is a foodbart。

com a separate wnu candy， it's somehow very different and it's handled by different servers。

You're going to make any changes to this tree issue you like。What this means is that。

There's this kind of authority that's gradually delegated down this street and you're responsible for everything that says。

不类。Li， that's what PNS is trying to do。Of。If you're an actor， where would you try to go？Yes。

 you turned over like a very big wood right， if you get hack goes， you can stay over the internet。

Of course， these things are in monitor 247 of my health of staff forth。Now。

 in order to figure something else， we're trying to figure out。

 we're trying to resolve some DNS request。Suppose I want to go to Cindy Sta my company we do is the program called gettse finance like hey。

 who is a sin， something happens when you's that ping Sdy or you have it into browser there's going to be a request now sent to some show to figure it out the way it's。

The way it's done is that this leveraging and opens up a concept of PTTC resolves the conences a kind of walker thing that says like if you want to find names。

 you have to contact this IP address。Or as I doesn't work。

 can that not be interesting so this one here is a local DS server。

 this one here's the Google DS server right？Okay， so you going to send an actual packet to 13023550。

 which is your local DNS resolver。And asked about， hey， who's the thing that I saying？

Whenbody works here is like a pump5 over here， which I think was was the absent today。

 and she sending a packet。From her I be joke here to the local DNS server this send it over and what happens is that's this kind of a transaction that's going on here。

 this transaction 65，6 or something like that well you to be pop grade that says， hey you yo know。

 what's this that I？But the social design correctly， the little may already going know the answer。

 it's just sense of fact that， yeah， I know what it is it's a 4321。Okay， so a U packet Now remember。

 UP is the unsaed version of。In communication because in practice are not equipped and there's no session。

 anybody can spoon it。So sometimes you don't know answer like Ra I might be asking the same question to the local dentistus at different time and say hey。

 what's interestingized and this local theus has no idea so the local theist is not here to talk to this upstream server and be like okay。

 I know I have authority of this party internet but I need to talk to somebody superior to me eventually we gradually can reach out to the wood she who should at least be able to help you on your request。

Which gives you back the upstream inS and up inS and then maybe have a response to say， hey， yeah。

 it's4 too long and that goes back to the raza and now this little NS server has a copy of S to nice and knows it and from here on it's going to cash。

Okay。So of course we can go further。We do something evil here。 if we just look at the packets。

 what we'll notice is that when we trace the packets here， we'll see that there are these。

Partractice were fact and forth there， they're always being sent here for the same。Co。放的电就是。

This is interesting， really large。And then we can sent to all these different so 53 is the DNS port。

 we sent to all these different places of different ports of Okay that's very interesting so I know this in here。

What's wrong with this picture， Well let's figure out what's wrong with the fact that this DNS service will a on source for？

So enter a hacker Aaron along so Aaron says to be mount an attack against DNS here So what's happening is that he's going to send them packet here to Lo with that saying like。

 hey， what's in this that is？And so I said one， hey，' hey， hey， what's in this。就发出人。

And this data servers I again never seen one of them and intent onwards and here of the fact it's hey。

's the hey， hey， what sentence do I？Always from the same source for。

 the only thing that's differ between them is that there are some。Run them。Transaction ID。

 message factor， everything else identical between every single population。Why is that important？关个。

Well， because what we're going to do next is we're going to say we're going to havearrowrog spoof responses as if they came from this。

S that the NS was talking to and saying like， actually the answer is just's to send a whole bunch of packets for the run of ideas over here。

Just as if there were responses from the upstream university。So worry what's happening。

 we're sending requests to this DNS， they're opening up say some K number of requests for send this and then we're sing and other K responses。

What's the chance？That any one of these ideas here will match。Can want have rec this sorry？Likely。

 likely。It's system mix。Pretty prettytty poor， right？

I'm not going to the answer we'll come back to on Monday。

And I'm going to tell you that the answer is。

![](img/c8aa8f5a3185217f0fa65362c8ab3619_7.png)

Amazingly high。