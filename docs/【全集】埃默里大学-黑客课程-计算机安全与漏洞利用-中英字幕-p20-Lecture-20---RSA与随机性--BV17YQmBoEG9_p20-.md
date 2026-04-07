# 【全集】埃默里大学-黑客课程-计算机安全与漏洞利用-中英字幕-p20-Lecture-20---RSA与随机性--BV17YQmBoEG9_p20-

Okay， it's time to get started。Whatever your leanings。

 whatever your thoughts are from an eventful few days since we last met。Pious sometimes。这。这来个。So。诶标竟。

There么 new来吧。はか食べてください。Justけま。So this is the Web Security La or top pen。観測のものは。

So this is supposed the smallest exercises the test diversity of skills。

Please do all the one except2 one panel sL injection， I have a special sQL injection lab。

We're coming probably tomorrow where you have to do。

Graade is linear in the number of things if solve， you solve all of the ones that you're supposed to be solving。

 you can110% to this part of this part of word 7% be great。诶。

I was within a PowerPoint presentation that talks up with some of the other stuff that we haven't worked about in OA1。

不准。かし不。就是。All right。Without further ado。Let's talk about。



![](img/dc272a560458e7a3e297415b7df7e44f_1.png)

さんて広となるねそせでごえま。So。I'm going to do it for a little bit。

 so I'm going to talk about several different things that the space today in。嗯。Well。

 let me motivate it a little bit。 Suppose that we wanted to have a。Secret communication come。

We want to talk to our。All is in Russia。Or want to talk to somebody like。

Ibody want you to know what you're talking to， we've mentioned this in the concept of。W with them。

T going men in the middle。Do remember the concept？You're trying to secret exchange but because you had to exchange keys as part of it。

 and you didn't know if youre exchange the keys to the right parties or somebody who pretended to be in the other endpoint。

Weve became this intermediate note that has a decrypted end to both of the other parties。

It seemss everything。ItOne of NSA's favorite tricks。Iuppose are one of the have。

Secret communicationvocation， even when there's an adversary who can do this man in the middle of us。

 how do we do that？So here's the picture from before he was trying to intercept Alex and Bob。我道但我个ば。

ちとら。都诶。One of the things that I mentioned in passing was that。

If you wanted to have an exchange of information。The best thing that you're possibly to do is to have already exchanged。

A giant book， a running character。Two identical profits。

 you have one and that other party in Russia has the other one and then everything single will character that to do and that you experience。

 you will exO with an next character that， you will never reuse anything as soon as you re something。

That's when you using dec cryive reviews for the one time time。

perfectlyectly secure that is perfectly secure。And completely fact。都。唔声。We we're trying to rely on。

Some mechanism by which we can。January。Something like this Greek book of character。反正就个。

We want to use randomness， right but with something that's random， ideally。

 like doing something like with digital wireless， it has a seed that's unknown and then just random information come out。

There's this problem that。Computers are inherently determinative。

I give it some input and they oh excuse me same outfit。そなせ。A really messed up computer here。我想个。Okay。

So how do we overcome the fact that machines are in here？

this is important because if we want to do encryption with computers， which we're doing all the time。

The strength of your encrypted challenge depend on the strength of the randomness that you can do。

So that's why we're going to be talking about。So the building back of on encryption isendous。

It's also the thing that machines are worse at。So。First off today， we're going to talk about。

How we would have secret communication if we just assume that we somehow magically were able to get random numbers。

But there's some oracle， some little lava lamp for something that's just providing us with bits and bits and bits of random random information。

 how would you do the actual communication across the3%？We've talked about RC4 ciphers。

Today we're going to talk about the actual key exchange。

So today you're going to be learning about RSA， how many of people already know about RSA。Well。

'll just have some more trouble。Okay， so part one， we're going to be assuming we have round numbers and then two these secure messages。

And then the part two we're going to go back to the assumption say like， well， how do we get this？

How kind a computer？Create。And then we're going to talk about of course， as we're a hacking course。

 some pitfalls of these random number generators， so hopefully well get to that so we'll talk about specifically the vulnerability in PhP a couple of years ago。

 as well as an internal impact on RA。

![](img/dc272a560458e7a3e297415b7df7e44f_3.png)

对。Let's go to Mar thing， so how would you compute the number five today？いが few months設さし。

The lollipop population not big enough to block all nutrition。

 What do you mean to is multiplication is swearing and a multiplication。Yeah。

 one square is a multiplication。This is a number that。

So you're talking about a computer or computing this。

 right so you're telling me that better the multiplication。

So you want to do five and five and five times five。Right。は。So you do five times5 and then plus3。

 and then you can do that number times the2， an only a5 to the four。

 and then you can do that number times the tell linear58。Yeah。不真。No。

 because now you're reusing something， suppose you're doing it up to like 256。I I'm doing five。

T five， I'm not at five squares， and then at five34， I at 8， 16， 32， so forth。So我。

5 number multiplications that I think doing five and 500 collect256。This is different。

 so it's especially of linear。All patients are just log in。

It's the same as difference between x and e to the x。It's an exponential divide。So yeah。

 first of the I， so this one over to five five squared。like。thirteen。But你 said。We have this trip。

Weve got5 squared， and then we equal the five squared times five square。

 and we at the fourth and five is the eight to get five。Multiply function before us to get Okay。

 so we need the three multiple that。O，这个先上的是这个。Let me take the number eight， whenever you might need。

And let's。Let'sか。A这个就。So it' the15。Well， right now we've on a method so we can do it using only K。

Did you still that？effectively keeping to repeat the number that we get out and multiply it with itself。

So this is a pretty good improvement over the to the came and this one operations ahead。不。错了部分。ピさ。

So part8 was great， to part two， we love part22。I think。Okay， so how would the project？

Yeahre something like that， right？So would you use to repeat the square， but then I ran up with like。

I little bit boring。But yeah， maybe we can add subtract。

 of course we have these numbers at this process。I times by I look for times by that。哦嗰即系。诶。

So this is 12。It onces we doing。I here right，3。In other words。

 we've just created all the numbers up something slightly bigger than we need。

 but then we pick the ones we need to add up the number， right？What exactly is that。

 which numbers are we picking numbers？We had to you one year。喂， so。

30 is8 plus4 I think about is exactly that was 3 and dozen0。This fine。うんな。

So this tells is weather enough to include。Five or five spirit5。그。

Now we have a method which we can say like oh generally like a the5 is going to be whatever sequence there is of and we can produce every single one of them using only this repeated square。

小方这个。So it's still more important。Now in general， if I want to take any over A。And computerで。我是对。

But it is， suppose we just happen to have them divided between2 to decay and2 the this one。

 so case is actually log。A it square4， buts keep doing this until we get A okay。W is this little。

So just3 to the query until we get almost up to the size of the number。And I was just。

Pro us have a distinct power two， so now we break up the binary representation of the value n into I12。

AndSo this is the pit string over here。收啊。Well we choose from the set that we created。어떻 순。

So we need a K multiply this here。And then another。How many。冇的特系。

So how many fits could it possibly have。all that。あ对。我听。Long ago the size another， which we know is。

But nonetheless， they've been to pay。这我。How many people are still with me？我哋我个。我听噶。

How did that count this？So suppose you have a。Any number here？嗯。It''t take any number here。

We can those like 13 or whatever。そす。And we know that that's going to be 1101。Now。

 what is this number of bits that we're seeing like in this particular case it's for in general。

 we're going to take any number on here and the number of bits that's going to be in this。

Representation。It's going to be blog based。😔，See年。Make sense。Because if I take two to this value。

 it get roughly up。This makes sense right so we just did that so we did our repeated query everybody's cool。

 this K multiplies we had this trove of squares it's fantastic and then we're going to select some of them and we can select the most k of them which would be like all the bits or set and now we have 2 k multiplies together and。

We were able to go here today today， so this is the kind of stuff that we need to do if you want to implement like math library。

I don't know if you' received from the US and create your own column in。

 you have to put your own computers with。takeは方。So another问题。

We have a really efficient rate now of computing。Ours。But what about if we want to do something？

Modular N， and remember that every number that we represent in C and then most things in the computer have a bounded width。

I can't just take any gigantic number and say like， hey， if its your， take this gigantic number。

 we know what happens right it flips around and all this。くってした。So。

I'm bounded by some giant numbers like 232。For good。In general。

 if I wanted to take a giant power here， all I wanted to do is modular sum number10。For Mo。

I could use this method here。And they get two pay multiples。And then I' just dobar that yeah。

So there two of them， this is the same that's case。So that's good， can we do any better？

For notice that in every single kind， we're doing a multiplication。

 we like we're thinking along space。To of bits together， so that's the size of this。It's really that。

都。なたことだけて夏半てしましい。So let's take again number5 to the 13 and when I do mom11。

 let's supposed tickets this。Is everyone comfortable as modular arithmetic？

It's like looking at your clock and be like， oh well it's like two hours from 11 well that's one。

 well what did you do when you hat you。11 plus two modo。Well like Jupi。一这个。

So suppose it hike 5 to 13 which is some dying number and I do with modular 11， right？

So what it could do is。I produced this method that we had before so at all  five to 13 that's I's like this method that we just did this is cool and it would take five。

 a square if I4 about a and then I'll do five to 12 by modify these things together here and then Ill multiply that by five。

 it's start with it to the midstream and I end up with this down number here and's this good thing over here。

No this big thing going to reduce it by Julie liver。Does make sense， right？

So look at this and probably Cat as well， actually in Mo La you consists sort of like a trick with my think alternate bit。

是さ。嗯。Those are four。The whole gross is real。We could have computed it pen minute。没听为什么条件没有。

Can anybody think of a better method than what we just did？grinningOh， I see five square。

So what are you doing implicit to what you're doing what you're saying says， well actually。

Taking the module off at the end here。You might as well take it as you go， it's no different。

Within three。こ idea what goingか。嗯。So let's think about that。Let's keep reducing answer。

 let's say five， okay， so do the same thing as we did before，5， five squared， that's 25。

 what's 25 mod level。if you， well， that's going to look three，1。Okay。

 so then if I want to compute spot of the four 1011， what do I do？I need to square this number。

A square this， it's the same as squareing by square。take this in the square I'll give eye。

 and that's not this work， and now I can keep doing that again if' want five to the8。

I can square nine again。I third。He， Mo 11 is。4， right，77 plus4。

So get anyone in know that that reduces the。All these somewhat much simpler numbers to deal with aren't they right now I can go back to my old check I'm like。

 okay five to it's plus factor to4 it's up to 12， so that's the same9 times four which is。

Thank you which is welcome mod 11th。236， I got three，111， and now I'm almost done I'm back 13。

 so it's multiple this。冇 by你翻去。把那个。The same was this。Oh spoke the answer right。

 instead of getting this giant multiple， we just took the answer that sense more simply right。

 it's this story？You see the things sharing。Using concerns about。帮开时。

I don't think I could bring in this floor and I have no harm。诶备好嘅。So that's the whole trick right。

Let's go back to this in just a little bitm。Put a notation on you here。I said put a recall。

I don't know if you will recall this or you have never seen this before。

 please recall this is the John the German words were the ring of integers or integers。

 suppose you have the set of the first，And if you're starting with zero， let's going Z。

But I can define a group， if you have heard this word before， you'll know I mean be younger the。

I developed group here called ZN stock， which is the multiplicative ring of integers the set of。

The first and integers。Sense that they are mutually primed。这看。あせに。Thank about theか see。对い。Okay。

 so let's set0，1，2 three suppose what not the star of it。Z is。One number。The number one in there。

C of one and eight is。2。Two has a factory common with paint。Therefore， excuse D is not one two。

Previous comment。3e。G four。拜。喂。Six and eight sefactors。And then oh， and so forth， here's the A。

 it's just one， three times six and Z 11。So's look at what's in Z 11。

one is in it because there's no prime factor in common。

 two is in it because there's no prime factor in common， three is there。

 for everything is there because it shes no prime factor in common with1。

It shouldn't be Z star and there's a starish let's just fade it away。It crackses。M star。嗯。

From this latter point here， can somebody derive more interesting law and more general law？Yeah。

 if I have any prime number here， then the Z star of the prime number is going I contain million another？

Oh。So it's going I contain n minus1 numbers so the size of it。It's going right。

throw some amount of algebra。No。Awesome things we didn't make what we do。All right。

 so here's another。Function， of course， Ouler， I told these stories about oiluler。Okay。

 let me tell you story actually let tell story but a guy called。Well he started doing mathematics。

 his first papers at 18，vis spent his entire line doing mathematics。

 and he was doing mathematics for 23 hours a day writing papers。

 he went to the movies once in the middle movie started like learning papers and stuff and he didn't live anywhere。

 gave away just traveled like called that any other mathematician be like my brain is open he just moved it to their house and became so exhausted from having there that he moved to the next house any type of prayer so he able to sustain this for 23 hours day he would pay friends and dreams there's a kind drugs teacher away for the one hour that he slept。

 somebody had to be reading math to him for the one hour if he would stop he going go on so he was doing mathematics。

 he published something incredible vomit papers and of course if you start doing drugss early what happened to you。

你大啲水。So you listen to 83 doing mathmatic。For all this work。

 he's still only the second most prolistic mathematician in history。Second to order。

ho was absolutely out of this world in terms of how much volume of mathematics he published he had like 20 kids and he was like blind for life but he was just never more prolific than when it was blind absolutely crazy guy so he published so much stuff that he put it on like a stack remember stack from CS101 the published person run into place and big stuff from top of his stack and it was so eager that he was putting stuff on it that there were results at the bottom of the stack I think he published into much later that were were reced in someone his work so someone his work didn't come out in the right order because it was stack in queue stack he meant to graph there it was also almost insulted by how easy the problems were obvious because the number of odd degree emerges。

s that oiluler yeah so this is one of the like conceal things that we named as the orderer。

 including E to whatever par e is then vector orderuler thing so this is one of the things but the phi function So phi of n is the size of this ring that you just find out that oh wait a minute if it's prime then we kind of know what it is if n here is prime then the phi of n is going to be。

Yeah， minus one point because we don't include zero1。So he prime， C ofP is P1。

Or generally if I put in multiple primes， you can do a little bit text here， but it turns out that。

Pi of the multiple of France is going to be here as well Cuba as well。Make sense。

 if you look at all the numbers， they either have some number in common with they either have a pra factor come with P or with Q。

Well possibly both but that really happen because there's two primes。

 so this is the number of things were get right？那す。哇O。Great， so that's go back to order。

 we're saying let's take some five and put it into some like absurd number， like oh， five two。

 my phone number mod1。Let's have a little bit。The best way we have on far to calculate。

 right currently the best thing we have here requires 64 package。

So we have to divide up this whole thing as a bit vector。

 and we have to get to the number five to what are this hang。Still doesn't scale。

 have all these tricks， still doesn't scale。Until we figure out that we you owner stuff。

 the answer to this one is all the floor。How do we know that other than appearing on the slide in the。

他微 to打。So it turns out we can use this fine thing to do things better in particular we have this rules here which' I said for anything。

 any number in the。Miply the ring off an integer in the ZmF star。This a an a according power X。

It's going to have the same residue modular n as thinking that X and reducing modular filing。

What's that how of things to think brother？What does it mean。

 it means that I can take a number like this， five to that my phone number or something。

 and I can take this power here。And I can reduce that number modular five of。

I want is end here and is whatever I wanted to reduce it So it's five of。发个。明。Anybody on work？

Some very knowledge， kind more chocolate， there's chocolate summer， which now we finish it。当然。Okay。

 so this is up here first right。So this we can do that。嗯。

The key thing that we get from this is therefore。It's older steer， which said， in fact。

To prove this thing that I said before。A to the power of five n is going to be one modular n。

For any number A that's in this ring。In particular。

 this means that if end here is a fine of multiple times。We get something called Fst middle the。

 Fmost theorem。It says a take over here。呃。詳さて youかね。

So a for the prime power minus1 of the one mod of the prime power。

So if stones gives you a little bit eccentric reary for you're wondering why on Earth。

 I'm showing all this stuff。But。This is the basis of our thing。ですしたそれペジシツにある。

For one classroom we' see the advanced for。So on theem， remember this one， how many us in that sound。

そだ。Yeah， okay， so to take's assume what on that。

![](img/dc272a560458e7a3e297415b7df7e44f_5.png)

note here all right， lets let's use this result here。So give me some numbers here， let's put onoles。

11 okay， I equal 11， then I can take any a from Zm star and what numbers are those？

So I could choose a is anything between。One contend because it's a prime。

 therefore this contains all the different numbers。不对。So suppose A is I don't know。6。

So I'm going to take care。Okay， so take this and then take。That equals6 this says that6 to the power。

Whoa， what's violent？1en， because it's a prime conveniently。6ix to the power 10。Its equal to one mod。

Anyone， what's in？11 this is kind of what the result says。

 Now it's basically very random when I put the numbers and I got some my carpener results。

 but it can also work the other way and say like I happen to be doing reductions module 11。

And I have this number here that I'm trying to exponentiate。

And I want to reduce the power of that on， so every time I see a multiple1 care。

I could just one instance。Let's have a look in the context of the， does it make any more sense？

Let's take an example here。No， it's not。Let's take a some other example here。

 let's take that five to the whatever power here。P is far， I don't know。Something like this。Moud。

What's go down here。嗯。7even。All right。Then what does the result tell me， it tells me that well。

5 to the power of phi of n and phi of n here is。six。This equal to so I know this is true。

 now that2 the6 is one modular 7， right？Now， then I can look at this when I can start factoring it and say like。

 well， actually this thing here seems to be multiple of six， I guess。Is it。Might be。

So I can say five to d， six times。Whatever factor station I have of this thing here。

 so what's the factor？2。呃。Oh， this is why we have calculators。It was a calculator。不有。Fk to later。

So one，2，3，46 divided by。Six is 25，76。So I consider see this is times 25 and6。1 to7。

 so I know that my original result here。Is equal to this， which is equal to now， I can do this。

 I can say 5 to the。25，6， thanks。What7， why can I take the last step？

I'm just taking in this big number and I reduce it dump to this number， and' I can keep doing that。

后叫啦。Because five to the six。换。There shouldn't you say one based to the。40000。Yeah。

 so I can factor it out so I can do this thing here I can say like this is kind of like saying five to the six times five to this thing here。

 both mod to six， so I can do modulus as。对。Like it would be great。You're right， let's see。

 So what am we doing here， this is six times that。Yes， yeah， you're right， you're right， right。

 what am we doing。嗯ふふふふ嗯。How do you use this thing here it raise stick。

And then that's rate says 20000。Yeah， I'd have to factor it a different way。

 I have to factor it into things where I can keep reducing it。 I could just do the moding here。

 right。So I can do this thing here， modd。6。喂。And that's like putting it into power one。

So I just have the residual modular 6， right？嗯。

![](img/dc272a560458e7a3e297415b7df7e44f_7.png)

Let me come back to this because I think there's an example。Later here it wasn't there。Okay。

 let's do it with the RSA thing in here in mind， there's simpler numbers here。

So the idea behind ourte is to use these scripts that on here to exchange messages。

 so the way where she said Alice ofner is going to create her own privacy。都是pre。

In the artist is scheme。You're going to be picking。Two giant pipes。For our calculation purposes。

 we're just going to pick two small ones。And we can to multiply it together。

 and the whole premise of me state is that if I multiply two parameters together。

And end up with a result， that's actually really hard for us to factor back。

think about how you would do it yourself right， if you have a big number in some desk you' like， hey。

 what are the prime factors， you kind of have to try a bunch of stuff。

And nobody's found a better method to it， nobody's proven that that there's no better way of doing it。

But for 30 years now， nobodys found a better way to。

Move from a multiple into prime factors without going through。But those present are big。

ThisTake a lot of competition。However， going the other way， multipleing together no problem。

 that' what anybody here can do。So。This multiple here we're going to say is kind of safe。

 so we're going to publisher， this is a part of our public key。

This is that what other people in pick up。And we're also going to publish another number here It's going to be。

A random member care in Z of5 that kind of the technicality here。So what is this file end here？

Because I miss multiple plans。It is according to W I the multiplau。F the time services like p1 is121。

 which on thisworth。So I'm going to publish some numbers here in this room。

Pretty much you can think about this just being an of。There technical， I' make to work that。

So this is something called E and N thing make up here。嗰度。

What I'm going to keep for myself is the inverse of now what is it inverse？When you have a group？

And I have a number here。嗯。确晒系个。ああ。s常 small嘅。So seven times something is supposed to be one。

Once say that we're working in11。Question is。What is the number？That would make this whole true。

So if Had do seven times one， I just work at seven， seven times two， we'll get 14。

 so we'll get three mile 11。Some number here。That's going to make this trip。

 It's going to be only one number， and I' put the inverse。Anybody find what it could be？嗯。Hi。

 some of us we have is 35。Which is。Twoまでだな。嗯。Sometimes this is 56， which it's one times1。But eight。

 so seven and eight are。Yous all this inverses in this inverse。

So we're going to have the inverse here in this。Aing here with the ph。co币。

Why is this not the important tactic to， so we're going to keep this state for ourselves。

 we're going to public speed。Why can't people just find the property？Yes。当时几的。What well。

 it's because if we were just working in the city of N， then anybody could do but say no end。

But they don't know it。Sorry， they no end， but they don't know pilot。

The bioM is slightly different numbers p minus1 times two。

So it's actually a completely different number。So B times B here is going to be very different from quality the inverse within。

So they would actually have to factor1 to get this number。我 balls done to same attack。

Now let's look at the actual scheme here， the time here。

We feed into the run pine to pick this random。Expoed。E then we've on here within this ring。

 we multi to apply these primes together， that's our n and we're going to publish that and we find this D thing here that's one modulo filing so it's the ingress in this ring。

 I'm going to send an n from an E show it to the world， that's somebody matter who's listening。

I'm going to tell people use this information to send me a message because I alone can decrypt it。

Okay， so here's什么 guy。So this is最 information想か。I said， hey， Im agree。

And this person wants to say something to Alice， this is Bob， Bob wants to say something to Alice。

What does he do。It takes this message him。This is to the power for you which is a part of this public duty。

And it send the message back modular at this time。But he actually can't read this message。

We only notice that what he put into it， it just gets a random member back and sends it over。

And then I， what she can do is that she can get the output of this calculation here。Take that。

Thanks went here。对呀。佢对对对。I then。You you。This is actually pretty cool， so why does this work？

First of all。So。嗯。To the E， to the power D。What do we know about the circumstances here。

 let's go back to the question we have before about how do you use this lasersteral owner earth theem？

What do we know？What's the times be？嗯。One so D。嗯。Yeah， so we have something that says that。

And then one。one。换了呗。Some do only known by Alex。That's really hard to figure out because inverse。

Nverse yeah， and you don't know what the ring is because phi of n is different from， it's11q minus1。

So you have to factor N to get to that。So when think about this， and this is the same thing here。

 this is modulo。诶 n路就。So let's look at this。 well what does this really mean here to put in some terms。

 and this is where the theorem comes in every。 so this is going to be equal to。我聊天。

It' going to be able to m to some multiple or5 n。 that's how modulus works actually。

 It's going to be some k times。5 n plus one， right？

That's what this thing here means we don't know case， there's just a case， that's this is true。

And this is again， modo。嗯。OK，那么 the。Plus so don want。So this thing here is now equal to one。

It's like saying I to the。fi文。To the bar。冇知道。嗯。And what times。嗯。冇等。

I was just thinking the one upset set here。Can you even pick this inside here because's how multiple has worked。

 so I have your m to the phi of n。Modulular and decay。One n which is equal to an r1。

Does little familiar there？Anybody remember。This stuff。It's one， there whole thing here。ワそ反対応した。

In other words， all this extra stuff cancels on we get the message back let's do an actual example here with numbers。

 let's just do it， we're going to pick here a few primes。

 we're going to pick here p equals a 11q equals3。So let's do that。So if p is 11 and  Q is 3。

 then n is equal to。33。What is P N？20， what 20。Yeah， so pretty much one much。Two times  two times 10。

Okay， good， and E with arbit tuition here is three somewhere in this ring。不的。

So what do I send to the outside world， what is my public key？This is my public here。33 and3。

 I send these two numbers to the。Would you want to send me a message？Use his numbers and me。さて。

All right， sos that suppose there's a message that wants to be sent here。

And we can encode asking and so forth to the topic numbers but messages for what version 7。

 that somebody wants to send it。Okay。So message is seven， so what do we do？

What was excellent sense was to keep this list private to Alex。开雨晨。Yeah， seven， Okay， so I send。

Send M so 7 to the three mod。33， okay， what is that？what seven two three。Oh we can， we can。

We can do it like this， so' that seven squared， so seven times7 squared， mod 33。

 and what's  seven squared？But sometimes7。49， so that's what month 33。16， so that's like77 times。16。

 Mo 33， what sentence 16？112， okay， and what's112。Moud 33。嗯。13。

So taking a limb so how would we find this out to3 to 30 to by  two would be 165。

 so this would be three。Should be 53 less than that。Reipite。Im3 yeah think so。If I added 13 I end。今ぱ。

拜拜呢。99 is0 not3。That's right。That's perfect， okay， so that's 13， so we send 13 on the wire。Hello。

I want dec crypt it。So Alice now gets the Messes 13 back。So now what she to do。R to the D part。

 what's D？Oh， we haven't calculated D yet， so let's calculate D。ハカクネティ。the injured。Yeah。

 so want E times D to be one mod what。5 and 20 ratess， so e is3， so we went three times something。

To be one mode 20。 So these obviously。7even just happens to be the same message。 so coincidence。

 So D is 7。嗯。我不下。This seven here， okay， so this is what we're trying to solve。

 we know E and with three。And we wanted to find the inverse in the ring modlo。这什意？

So three times  seven is 21， which is1 more 20。And that's the only number that actually fulfills it because we've constructed the ring here。

It actually means that I can't pick any methods at all。

 like I can't just pick complete the arbitrarybit message this。

 it has to be one that is in the group modular5 end。This is maybe not all the numbers。

 but is it multiple two times。And then this is the unique interest。Okay。So。13。

 and so now I think we're number 13 and do well with it。こ生で。I rise to part 7， and modo。王中声。我。

We're back to 33， right？Tomato。Okay， so as to that， what's 13 to the 7 module 33， what's 13 to the 7。

 how can we attack this？Well，13 squared is what 169。 So this is like 13 squared。Times 13 squared。😔。

13 squared and times 13 right mod 33， so each of these is 169， 169 is what4 modular 33。

 so this is like 4 cubed times 13 mod 33。So it's like 165 is five times3。So this is 169。

 so it's four above them， so's I got the four， what's four cubed？It's like two to the6， so it's 64。

64 times 131 33， so what's 64 module 33？So we can look at that as being minus2。

Because there's no reason why we can't， right， it's like6 to6 to zero0 minus two is。

We can just use it like it does。Because either the way around the clock as we like。

 minus is two times 13， 33， and that's equal to minus what 26。us 26 month， 33。

 which now if I just add 333 to both sides。诶。So， of course， you do it with the calculator。

 but that's the message that we intend to get， right。卫身。あとたと。嗯。This one hereYes。

Yeah I'm just doing calculations right， so I'm saying here the 13 to the seventh month 3。

 so this is this is fine right， I'm doing the description step great。

 I'm breaking this seventh thing up into just like two plus two plus two plus one。Okay。

 and I think each of these and say like， hey， this is actually equal to。169。159， part 33。Cubed。

Times 13， month 33。169 is to6 squared， 169， what 33。 It's kind of like saying 165 plus four。No。Help。

😔，65 was4 month 33。Third times13。Justs my key out there and so I can just reduce it down to full because 165 is multiple3。

No you。The farm cube is just a saying two to the case。I64。And that there's kind of like 66 minus 2。

 66 is about to degree。I can move please down to high。Since I was saying 31。

 31 two or and that's I can dis a multiplication here because I it course I'm up with minus26 to feedback back on complicated。

So it's kind wonder if something think has this going to affect you a little。Back you little。

All right， so we're back to the message， which is kind of cool。

So we've actually just did an exchange here。R though。Now， of course， in the reality。

 what's going to happen is that both parties are going to be exchanging their public keys。

And then when you talk to the other side， you use the publicly key to give the messages。

And they can along can decpt it and they do the same thing to you。In reality。

 when you do SSA or sell something， you're not using this for every single message。

You're really just using this key string to then exchange a symmetric key that you're going to use in progressescence session。

Which is faster。Any questions about this？Okay， so how long this is the crack？Well。

 if we can practice their products two large primes yes。The key is made up by the userer。Under that。

Yes， I to the user。Yeah， the network is just remember end to end， it's just doing stupid stuff。

Doesn't do any computational besides， if you were to trust like。

 please give me some security to guide my private data。

 can you imagine how many attackers they'll be like，Yes？Okay。

 so what you fact photos do those skin correct？哦是这个。

Do you have your quantum machine that factors members。当知得。Yeah。You factor or you factor them。

Suppose I've seen a key extent， I've seen N and P from some party， I'm listening oh， I've see in the。

Now I have my giant machine here on the side to think factory victims， how do I using？そに。じけ。

W don't plug into the machine？You can put in a number in this machine that's been held in contractor。

那就。But then right， so then I have P and Q， because how does it help me？You're what。

Do can getD how you get啲。Yeah， so we find that we have E。

 and we know that phi of n is p minus1 timesq minus1。

 so then we can find e times d is equal the1 modular5hi of n。

So now we have the D and then we can do exactly the same thing Dallas。So again。

F they members with the break。Did we know end in filing， can we crack it？

It produces to the same thing we could。Again， I's find D by looking at the inverse of the Monro pilot。

And in fact， if we look at n and P of n。The difference between them some combination of people's children。

It kind of clinic said， how do you recover PQ？And the five。Okay， now what put the other way。

 if I can crack all you're saying。Doesn't mean I can then？Dctor becoming。No one knows。不得嘛。这个人 게好了か。

Well， the things that we don't know that。For a fact， that all known tests have had to require。有者官。

I think。Something equivalent factor。😔，But there may be an as of unknown mathematical thing that could it attack our in a different？

This would mean that we went done necessarily。

![](img/dc272a560458e7a3e297415b7df7e44f_9.png)

Com on。Okay， okay， so part， how do we create these random numbers Any questions about our say before what？

All right， okay， more candid for you guys。Or remember it's the post Canyon。好ry。Okay。

 how do we create random numbers， so suppose you have a computer and you want to create random numbers。

 what do you do while the call rat， which is a cup up？Well， if you can create random prime numbers。

 you can create random numbers in， right？So S one。But members will fine for now。学しが。Oh， yes。

 So how do they work。你迪史。Yeah， so they you run this from somewhere else。因。嗯嗯哼嗯哼。Very good。



![](img/dc272a560458e7a3e297415b7df7e44f_11.png)

can't generate those random numbers that R is completely dependent on we going about some attacks let me show you a video here from Con Academy I。

Runner number generouss。See if this works。I don't think I have even sound and everything。

And it has a really wonky soundtrack， so it'll be dismaye。嗯。



![](img/dc272a560458e7a3e297415b7df7e44f_13.png)

Fun music。Okay， let's get to that。And。When we observe the physical world。

 we find random fluctuations everywhere。Yeah，'m be able tell， here we go。

We can generate truly random numbers by measuring random fluctuations known as noise。

 When we measure this noise known as sampling， we can obtain numbers。For example。

 if we measure the electric current of Ps satellite over time。

 we will generate a truly random sequence。🎼We can visualize random sequences by drawing a path that changes direction according to each number。

 known as a random walk。 Not as the lack of pattern at all scales。 At each point of sequence。

 the next move is always under theable。🎼Brandom processes are said to be non deterministic。

 since they are impossible to determine in advance， machinesch， on the other hand， are deterministic。

 Their operation is predictable and repe。 In 1946， John Voon Noo was involved in writing computations with the military。

 specifically involved in the design of hydrogen bomb。🎼Using a computer called the Nac。

 he plans repeatedly calculatedulating approximations of the processes involved in nuclear vision。

 However， this required what access to randomly generated numbers that can be repeated and needed。

 However， the enac had very limited internal memory， storing long random sequences was not possible。

 So nu development and algorithms can canly simulate the scmbling aspect of randomness as follows。

 First， select a truly random number called the C。 This number becomes from the measurement of noise or the current time in mill。

 Next the C is provided as input to a simple calculation。

 multiply the C by a cell and then output the middle of this result。

 Then you use this output as the next C and repeat the process at many times as needed。

🎼This is known as the middle squares method and is just the first in a long line of pseudo randomdom number generators。

 The randomness of the sequence is dependent on the randomness of the initial Cd only， same seed。

 same sequence。 So what are the differences between a randomly generated versus pseudo randomly generated sequence。

Let's represent each sequence as random wall。They seem similar until we speed things up。

🎼The pseudo random sequence must eventually repeat this occurs when the algorithm of a see it has previously used and the cycle repeats the length before pseudo random sequence repeats is called the period the repeats that happen because eventually your number is going to run into the same part of the pseudo random sequence so the same C and you'll do exactly the same thing from that point it is strictly limited by the length of the initial C for example if we use a two digit C then an algorithm can produce at most 100 numbers before reading in a seed and repeating the cycle theditency can expand past1000 numbers before repeating its cycle and a four digit C can expand past 1000 numbers before repeating if we use a C large enough。

 the sequence can expand into trillions and trillionions of digits before repeating。

Though if key difference is important。 When we generate number pseudo randomly。

 there are many sequences which cannot occur。 For example。

 if Alice generates a truly random sequence of 20 shifts。

 it's equivalent to a uniform selection from the stack of all possible sequences of shifts。

 This stack contains 26 to the tower 20 pages， which is astronomical in size。

 If we sit at the bottom and shine the light upwards。

 a person at the top would not suit the light for around 200 million years。

 comparedare this to Alice generating a 20 digit pseudoran sequence using a  four digit random seed。

 Now this is equivalent to a uniform selection from 10000 possible initial seeds。

 meaning she can only generate 10000 different sequences。

 which is a finishing a small fraction of all possible sequences。

 when we move from random to pseudoran shifts， we sh the key space into a much much smaller seed space。

 So for a pseudo randomdom sequence to be indistinguishable from a randomly generated sequence。

 it must be impractical for a computer to try all seeds and look for a match。

 This leads to an important distinction of computer science between what is possible versus what is possible and reasonable amount of time。

 we use the same logic when we by by block。 we know that anybody can simply try all possible combinations until they find imagined opens。

 but it would take them days to do so。 So for the hours， we assume as's practically safe。



![](img/dc272a560458e7a3e297415b7df7e44f_15.png)

With sewer random generators， the security increases as the length of the seed increases。

 If the most powerful computer would take hundreds of years to run through all seeds。

 then we safely can assume it's practically secure instead of perfectly secure。



![](img/dc272a560458e7a3e297415b7df7e44f_17.png)

As computer get faster， the seed size must increase accordingly。

Sor randomomness3 is Aliison Bob for having to share their entire random shift sequence in advance。

 instead they share a relatively short random C and expand it into the same random looking sequence when needed。

But what happens if they can never meet to share this random see？



![](img/dc272a560458e7a3e297415b7df7e44f_19.png)

我。Nice， so that's a little bit proceed seeds， all right。

I't they if you want to create this initial run numbers， you could do something really exciting。

 first， you could go ahead and buy a book on Amazon that has a million render digits with 100000 normal des。

 zero edition here here and look at the reviews of this page here almost perfect it's a terrific reference so many shame didn't sort them。

Find the one you were looking for， print version good。

 so expect to publish on own audio book version。Sloppy there's like a bulk of each space is random enough。

 but at the lower left and lower right part alter changess。

 the numbers front to come directly If you want to look at this actual paint here。

 it is actually just a whole bunchns of random numbers。Like this is。Okay， first surprise me。

 surprise me， yeah， there you go， aren't you surprised？Right。So yeah， you can buy a book like that。

 how other the waste can you get the true pseudo random seat？诶，お。

What are the things I actually learned， you mentioned the view about that them。

 you didn't mention that though。This is more relevant in the And though this was something you just carried around with me。

Or diver con which is never prepared carried to the cohort war。

 which is just picking up kind of background radiation and it happens which seems to be a random as a fully random process。

 not two practical stuff right so instead what we do is that we。

Dead input from a variety of things it's like how you type in on your keyboard。

 like the timing between the or the packet you're seeing on the network or heats。

 characteristics or noise or something like to pick up from your microphone。

The thing that's going to externally， going to kind of feed into this giant and pool here。

 this is a lu kernel here， that they're going to try of extract this entropy from acid which is the measure of howendum the thing is。

So then you have two devices coming out of this in the critical dev random have that random is something that tries to generate totally random numbers。

 but you may have the block until you have enough randomness to generate it。

So you're on pseudoarendum， meaning that it may be out of this pole here doesn't misd the gender pseudo random。

Using some seat that depend。So this will never walk。Anyway， so in general。

 this is what the super run number generator looks like the most common of these textbooks and I thanks fun is called linear cong generator。

All that things that， hey， the next number that we're going to get。

 there was the old number that we had multiplied by something and you add something and it's like。

ペさて。And then to keep it。都诉你。这是是。The partner was kept talking about the weaknesses so she't run with the generators。

 right？Suppose you get something that's actually generating a sequence just no way we tell it's actually around the place。

There surveys were the end of time。嗯。Anyway。The fact that it's so hard to find。Soud random。

 find seedss for you pseudo random generator， and that the security you off your pseudo random generator is dependent on your see。

 there was a really interesting experiment that was run by two research groups。At the same time。

 hilariously so you know how。If you connect to a random device， suppose to connect to your。

 I don't know， your router or connect to。周边个只会发。Well。

 if I have the states into it or try to have an encrypted communication with the US SSSL。

 it will send me its public key， right？And it's hard for me to crack the public not to find。

But what if I disconnected to a whole bunch of these machines？And I end up with。A whole bunch of。

Public。And then I look to see if there's any factor in common between those。

Now that's actually something is。you please algorithm。Maybe some啲去。200 years old more。

somethings in long time， so we can try to see if two numbers have any factors in common by using the GCT if they do。

 that must have been a。快。当 know我。你放点得啲啊。So the remember number。that's on the machine， I can actually。

 I can give the full private key and everything。So here's kind of what it looks like， suppose it。

For some whatever mysterious reason， two devices end up using the same prime。

Then here you have a case where like there's a key that has the prime E and S。

 and here's another one that has E and F， and then just happen to have E here in common。

 so like EF and ES。就比大学。Now， why would this happen？devices come up with the same really long。Yes。

 so the see for them must be bad。Maybe they just used the time when they put it。As the see。

 And then if we vote at the same time， have the exact same state chemistry。

Or they just don't have enough packets so that you end up with kind of an empty pool。

There are not too many things that are random about some of these devices。

 they don't have a keyboard port necessarily or somebodys clicking。

 they don't have a microphone if the environment demo。They're pretty limited and it turned out that。

A whole bunch of rawish firewalls he tend up with had really weak things like that。was like。

 I don't know how many percent right， so tool of entropy， to generouskey。嗯。There was。

If just of all the snow in our relations， there was this famous backdo that was put into the standard for。

Cryptographic protocols。By a body was missed， so anation took over the body and it created the standard and that standard had like effect。

So2 and Mgen was designed in 2002's all curves， which is involving like two factors that are impacted by called P&q。

 but was shown in 2007。But in a particular。The sign here is book U ECVRBT。

 because it's so easy to say。If somebody deliberately created those values this P and Q。

 they might know everything they need to decrypt。Traffic based on seeing only if few random them up。

So if to see a sequence or random numbers from the owner de generator。

 they would know the seat because they would basically go back。

 turns of that that was exactly what happened。RSA got several million dollars in NSA to make this a defaultive practice this a company RA。

And。Other places like openness Health is highly out to USA， NIST standard I， communities like。

" a minute， this doesn't look right。And there was a。

So offense is paid for just a showed after saying， we're not saying in showed。And then in 2013。

 the leaks and so and reveal that in fact， that's exactly what happened the fe lawsuit to how。

So now when you're creating。呃。Numbers for your pseudo neuro generator or for your cryptographic algorithmth and whatever it is that you do。

 and you have some constants in there。The standard now is like。

 it have to be kind of melting off my sleeve number， meaning that these numbers。

 they're the first few numbers in pi or E squared or squared of two or something that's kind of like obviously not。

Created by you deliberate to birth and security justice。我心你嘅端下。I have some stuff here about cookies。

But I don't know how muchs time we have， we already talked about how cookies work。できないだ。

This is our lab。The cookie stuff。But it just's company quickly。Maybe I'll defer to to the next time。

 I'm going to talk a little bit about how we generate session ideas in practice appropriate。

 we talked about kind of at that hypothetical level。

 but we will talk about how it really is done next time。Actually no。

 next time Albany is going to come into the law picking。Whenever we meet next class。Sounds good。

I have officers not one if anybody wants to talk about anything， we needs to hug or something。

Or if you have any questions about this in this lab， let's open it up。

And how are you guys Thanks going on。Oh no really。两分。こ度は。Biness， okay。

 were going have to talk about that。

![](img/dc272a560458e7a3e297415b7df7e44f_21.png)