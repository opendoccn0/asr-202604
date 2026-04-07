# 【全集】密歇根大学-基于C++编程的数据结构-中英字幕-1080P-p06-Lecture-6---栈与队列--BV1KfNFzrEtd_p6-

Happy Tuesday here got everything set up now I think on this laptop sorry about that last time around that。



![](img/b2126b3ac604e611deb65ec0b95636fa_1.png)

嗯。Visual Studio and Viual Studio code。I still， I don't understand why they picked the name。 but okay。

 Microsoft does fun things like that sometimes。 So I got the right tools installed in the back of the laptop。

 I still haven't even mailed it in。 I got to go to the FedEx store。

 I'm like I don't really want to drive to a FedEx store。

 so hopefully maybe on the way back Did they I can stop mail in my old one get that repaired so。

Back to the nice laptop。 This one is slow， which is sad， but it's okay。

 So we need to talk about stacks and cues here， searching and sort of we can get to on the third。

 not too worried about that。 we should be in pretty good shape that okay。

So we'll talk about snacks and queuees today and then we'll talk about searching and sorting on the third。

 and I think we'll be all back up to date here。 But I've been told。

 apparently we learn better by writing。 So I think instead of writing code on my computer。

 I'm just going to use the blackboard here。 I'll write all the code up on the blackboard。

 Does that sound good。It's April Fool's Day， I'm trying here， I'm sorry。

I I started back in 2016 and I had one of the guys， he's not really nice guy here。

 but he would give his tests on paper。And half the test was writing code。On paper。And he's like。

 oh if they know it well enough， they can write it on paper。 and it' like。

 and he would mark them down if they didn't have semicollonons and curly braces。

It'sLike no that the tool does that for you。 like that's not the kind of thing you need your mental head space for。

 It's like， no， they can do it on paper。 I've been doing it for 20 years on paper。 It's like， yeah。

We don't have to anymore so I don't know but thankfully I don't do that I don' I have no control over what other faculty members do for their tests so but we don't do that because that's dumb so we've gotten our nice tools we're going to use our tools and i'm assuming。

You know whether or not there's a semicolon is not the end of the world。 If you write something down。

 So， but some companies still do whiteboard interviews， which are terrible。

 And everyone knows they're terrible and。People admit they're terrible when they still do them because I don't know why。

 but not everyone does， we're hopefully getting away from that in the industry and not being so terrible here like writing in the algorithm on a board。

 so can you communicate an idea with pseudocode I think is useful。Can I give you， hey。

 here's the steps of an algorithm here and sketch it out and communicate this process and design with someone yes。

 that's good we want to have communication skills， that's why we have all of the other supporting classes here。

 you go to school to get a degree， computer science。

 you also take communication and English and these sorts of things here。

To learn all those other soft skills and go and it here it's not useful if you're a genius coder but can't talk to people it's not going to work well for you you have to be able to work with the team。

Which is nice and it's much more fun to work on a team too。



![](img/b2126b3ac604e611deb65ec0b95636fa_3.png)

All right， so I got a project started， I actually wanted to make sure it ran first here。

 so I've got this one here， I don't need that Mar how do me turn this view off here。Goodness this。

 this is。options is this layout should have imported for me here， but it's not oh。

'm because I'm not signed in。 That's why There we go。 Once I sign in。

 I can sync my layout and it'll look back like I'm used to here。



![](img/b2126b3ac604e611deb65ec0b95636fa_5.png)

Let me get logged in here and it should fix it for me。

I think he wants to do all the new copilot things， too。 I'm like， I don't。It's fun， it's good stuff。

 but I don't need it right now。ItSecond work。As's we can just get a stack in queue so the idea with a stack and a queue。

So I've got it on the screen right， Oh good。Is that we're limiting what you can do with this data。

Now， it seems a little bit silly here， but when we're solving problems。

 we have different tools in our toolkit that allow us to solve them differently not everything you're going to run into needs a hammer because not everything's an a。

 So we're to look at different ways of storing data working with data interacting with data and a stack is a sort of structure in which the only thing you do at the stack is you put something on the top。

 you take the thing off the top or you can look at what's on top。

 So it's a very limited way of dealing with data here。

 but turns out it's a useful thing for a lot of problems， not all problems， but a lot of problems。

 you can be you can use a stack to solve things and it works out very nicely and what it does is it forces people into interacting with the data and the manner that we want them to。

 which is the stack。 So if you have a vector， you can get at stuff at the front。

 you get stuff at the back， you get stuff at the middle， you can add stuff at the front。

 you can add stuff to the back and we know it's really slow add stuff to the front because you have to bump end things over to make room for that item。

 So it's slow。If they use it in that manner。 So if we。

 if the only thing they need to do with this is interactive stuff by putting it on the top of the stack。

 working what's on top of the stack， great， we're good to go。So we can limit the API。

 we limit what they can interact with。To get better performance out here。

 And that helps to solve our problem。 So we can write a class for stack。 should put。

' all put in a phone file here。 Let go add another header。 Oh goodness。

 I do here another header file。So， at a。Stack。Each。And we'll have our class for stack。

We'll have a private section。 We'll have a public section here。 Now， behind the scenes。

 we're actually going to use a vector here， because this will just make our life easy。

 We could do this with an array and resize it and keep a bunch of knollles and nuns and around。

 That's just a big hassle here。 So we're going to take advantage of vector。

 So we're going to include。Factor。Here。Our namespace standard。So a private。

Storage here and our stack is going to be of a given type here。

 so this'll be a template class here of type name。Tpe name。

TSo it's a templated class that can hold any key thing we want to give it here。

 And we look at using templates。 And that's why we start talking about templates。

 so I can make a stack of integertures。 I can make a stack of floats。 I can make a stack of strings。

 I can make a stack of the student class。 and we can make classes and put them into the stack。

 whatever tea we give it is the tea that we have。 So we're going to have a vector。Of type T here。

For my items here， I'll have this internally private wrapper here。

 but I'm not going to give them full access to it here。

So I'll make a stack constructor and doesn't need anything here， so it makes items。I's a vector of T。

Here。And now I've got items right it exists， I'm going to go ahead and add items to it here。

 and then things that we do with a stack is you can push something onto a stack so you push an item on。

That takes our items and we're just going to push back。でないの。just add it to that effective items。

 you can then pop an item off here， then we'll give you back the last item。

 so that's going to take our items and we're going to use pop back here and we're just going to return that one here。

 So the vector itself can already give me the last item here。

So we're just going to use that one whatever' is at the end here。

 give that to me if you want to add something to it it goes to the end if we're only working adding the antinot taking from the end we're a stack here and the only thing you can do is you can peak here this is a T sorry。

Avoid and then a tee peak， you can also look at what's on top of the stack。

This is items now we want the index of right the items do length or about size。M-1。

So whatever's at the end here right the size there is no index at size。

 but there's the last item at size minus1 if we start counting at zero like all normal people do01，2。

 three four5 so we'll just show you here's the last thing here we'll just give you back that item so this is our stack here。

So we can add things to it， we can take things off by pushing and popping。

 and we can also look at what's on top here now's other things you might want to be able to do here and you might have it like is empty。

And this returns the items dot size。Equs0。Or this one even hasn't empty？Yeah， items are empty。

 Nope that does empty it out。 is empty。I don't okay。

 it doesn't have it here It do size is zero so if we have no items we empty so this sort of way we can like loop through our stack as long as we're not empty。

 we can do something with the stack just gives us a quick way to be able to interact with it。

And in terms of performance here for these things， how fast did these things go。

 remember we wanted to talk about these generally the time complexity。

 how fast it is in terms of how many n items I have， so if I have n number of items in a vector。

 how long does it take to add something to the end？Right on average， right to our average。

Old performance is going to be constant because。Eventually， it has to do that resizing。

 I think we looked at that a while back， right， we looked at our dynamic arrays versus vectors。

 eventually you have to make room。 But on average， we get do our fancy hand waving math and say the amortized average is constant because most of the time it's super fast。

 And when we do have to double， we're able to do that at this geometric doubling pace so that we still average it out to a constant time here。

 So our average speed for pushing is super fast， which is nice， right， you know， the worst case。😊。

Is O N， which is unfortunate here because you do have to do some doubling， right occasionally。

You have to double your storage。But that doesn't happen very often here。

And then to popuming to remove signal off the end here。Which is taking the last item out of a vector。

 Nothing has to shift。 Nothing has to resize here。 Now。

 eventually you want vectors to be small enough。 So if you add 1000 things and you take out 900。

 you don't need to keep room for 1000 things。 So eventually behind the scene C++ will do some resizing here。

 So it does have a worst case of O of N because occasionally you have to shrink your storage。

 So we're not oversized。 But again on averages works out really nicely for us here。

 And then peak then is always an O of one operation here。

A constant time operation because we know exactly by index。

 we can get to that location by index and go'll read it。 Here's the value。 Always oven。

 Best worst average all the time， always oven for everything here。

 And then is empty iss an old one operation。 We're just checking the size here。

 We don't have to count anything。 We don'd have to loop throughed items。 We just get those items。

 So this works out super fast for us， which is really nice。 So if want to include our stack here。

Stack class here。😔，One stack。 H because we wrote our own stack here。So I can make a stack。Here。嗯。

Stack， stack。Is it not？Oh， stack of that's right， type how about hint here。

 stack of int for a stack here， we can add a bunch of integers to it， right stacked up push。

 we can add you a 10 and a 20 and a 30 and whatever we want here。10 2030 and then while my stack。

That is empty Well， it's not is empty， right， so not empty。Here， we'll see out。Stacked up pump。

Let's take those values back off here with the that line here so we're going to get them reverse order and if I put a 10 on first that's what we're going to get last with a first in last out or a last in first out kind of thing so we should be able to get out a 30。

 2010 if we did this oh goodness build errors。I'm missing a。Where what the hookck？

Oh missing a semicolon， see， we want the IDE for this sort of thing here。Really。

 more build errors cannot convert void。Where。And almost caught back。Oh， that just removes it。

 shoot okay， so popback doesn't actually return the value here。哎。

It'sJust giving you back of void here， so I need to get this item here。TItem equals this one here。

Then call pop back here to remove the last thing and then I can return the item。

So I thought vectors were nicer than that here， so grab the last thing， remove the last thing。

 and then return the last thing。

![](img/b2126b3ac604e611deb65ec0b95636fa_7.png)

![](img/b2126b3ac604e611deb65ec0b95636fa_8.png)

And 302010， A works。We're happy， so this is working well for I don you tell world here。

Okay so I can put things on take these off， look at the items here。

 it's a very limited view of what we're doing right。

 but turns out remember when we did the recursion we looked at our stack trace or we looked at our call stack。

Behind the scenes it actually uses stacks like and when our code works， which is really cool。

 so if I put a breakpoint in here， we can see the call stack。



![](img/b2126b3ac604e611deb65ec0b95636fa_10.png)

Is actually a stack structure here that C plus plus uses while our code is running。 right， Hey。

 we were at line 16 of Maine。

![](img/b2126b3ac604e611deb65ec0b95636fa_12.png)

Then we went to line 25 of pop here。 And this one， hey goes and calls vector at， you know。

 So if I want us to step into。Whats on my buttons。 Oh， no。I have too many toolbars here。

Where's my stupid？第八个。StOh， sure， I can use this one。 step into oh， it's not even doing that。 Okay。

 that's fine。 I wanted to step into vector， but I guess that's not going step into vector for me here。

 into wanted to see another call we call stack。 But you've seen it。 you can get， hey。

 here's the X function。 Here's an X function。 Here's an X function all the way through。

 That's a stack。And we work them from top to bottom。

 You can't get to the thing underneath until you're done with the function we're currently in。

 when that one's done， we come back。 So， that's all。 I don't even have the stop button。

 I have way  too20 toolbar here。I had to remove buttons and I just turn them off。

This is not a wide screen laptop and I'm sad about it here， that's fine we'll just stop。

In those ones， O， cool。That's our stack。 And this one's pretty basic。 It works really fast。

 which is nice。 Now， the Q is what you're familiar with in we in English or in America。

 American English， we call the line， British English， the Queen English， it's still a Q， right。

The first person in front gets served first。You show up at the end right you add to the end of the line here。

 So we called a line， we called a Q， which is fun， and it's also fun when you think about the word Q。

 which letters are silent in Q。喂。Is it a silent？U E is an silent Uy U E。

AndIt's just the letter Q at the front， or it's a QueE。Which one is actually silent here is fun。

All right， so this is a class for Q。It has a private section and a public section。

 and again this is a templated class， right so it's a template。Of type name T here。

 so whatever T type you want， we can make a cu of that given type now。

There's a couple ways to do this， and we're going to look at the bad way first because it's。

Illusstrative here。 And then we'll look at a better way to do it。

 which is still not the best way to do it。 And then we'll look at the best way to do it。

 That's not okay。 All right， which is a bit tedious， but it is worth， you。

 for the sake of the exercise here。 So we's use a vector again here。 So let'll include vector。

Include with a pound sign and I tell you this is an octothorpe is the technical term for this。

 if you like being pedantic， you can tell people that's an Otopthorpe。

I called the poundun sign it's only a hashtag when it touches a word right have I gone off and a crazy ran about that because I'm weird。

All by itself is just the pound sign。 when you attach it to a word。

 then it becomes a hashtag because it includes the word that you're including。

Otherwise it's just a hash symbol right okay anyway。

 arguing with people for the sake of arguing is lots of fun right that's all why we're at college so we can argue with people and tell them how smart we are。

I try not to argue with people on Facebook because I know it's pointless here。

 but some lady was going nuts here about crazy things。

 and she told me that I should go do my own research and look it up using chat GBT because it will tell me things that Google will not。

And I about died。Like I generally don't throw out the fact and arguments that I teach computer science and I'm a prophet。

 you a relatively well respected school。Right。But to tell me that Chay Bt will give me information that Google will not。

Like leading。You know， these tools just make crap up， right？They hallucinate。

 they don't give you real information here and just wanted none of it， she's like， no。

 Google's just hiding that from you， they're hiding hiding the truth from you。Like。Oh， my goodness。

 I。Oh this was just some crazy lady on Facebook， they were not a student。Yeah，But I。

I know a thing or two about how these tools work。 You know， I've not written my own here。

 I'm not that smart， but I know how they work and they make stuff up。 And she's like， no。

 they're just hiding information from you on Google。The big tech companies are censoring things。

 and she's like。You must be one of those deep state actors here who's like converting our children at university。

没事。プベ長はやめ。Last weekend。有问。And。Always love ask。So like started coding and we needed to。

We needed a single line of code， which I was like manage。才le就就可能。政部が？The cannot to computer。I有。

Oh yeah， great great to come up with code examples， these sorts of thing for sure。

If I use it to write the full code， it would probably mess me。

You just have to vibe code your project， right？I don't know， I feel bad trashing out it all the time。

 but it's throwaway code， it's not good enterprise production code that we're going to maintain for years and years and years and years。

It's sad。II kind of find it here。I sent it in WhatsApp to my buddies。

 it was like that the meme with Michael from the office and handhaking with somebody and it's always like this sad funny face and this chat UBT or a GitHub Coilt that wrote my code and GitHub compile that's revealing my code saying you did a good job their' handhaking is really funny。

Alright。We're going to need to invest in some good review tools as we get more auto generated nonsense。

Just by the end here， yeah， anytime we want to get the quizzes in， it's fine。Yeah， yeah。

 I'll go through and score。 They should mostly I' go score。 I think I have to go through。

 there's a couple of answers that I have to go through and fix up after you put them in。I'm sorry。

 yeah， yeah， those ones， if I turn on auto grading for them， the auto grid just doesn't work， right？

Yeah， I'll punch those in later this week when we're a lab we'll be able to get caught up on a lot of those too。

Well love in business。

![](img/b2126b3ac604e611deb65ec0b95636fa_14.png)

No， we still lab， we got lab tonight， I will have lab on 48 and probably 415 we'll do our ethics lab。

 but that'll be really short we have lab got lab tonight lab 48， lab 415。Do we have any questions。

Not true to me by submissions。We'll have a new lab assignment yeah we'll have three more lab assignments。

Y and they'll be then in the labs 415 will be a short one just on ethics， yeah that's okay。

Good project。Yeah， pairs， so you don't have to work as a partner with a partner。

 it's not a required outcome here of these things， but ideally you work for a partner。

There's not enough work for a group of three of you know if you're to work in pairs great。

 if you want to do it by yourself， you're welcome to do it by yourself。

 you'll get to group projects eventually here in school。It's a tree。

Exactly the same date and time they have。final exam of the other。

It shouldn't have happened the way we scheduled things， but。

Because it's based off of when classes meet now unless I picked the date wrong。I do have。Yeah对。这箱。

Okay， yeah， so is it maybe we're starting it？I think we started at three， right， Wheres the。就可然后。No。

 that's fall at once。It's the bad link here。This one。Distation dates。这。因个。Yes， it should be。は没さ。

But that wasn't didn't have the list。 Heres this one。就这是。对的。p top right corner， you just。

Wesamp schedule。I almost never use these internal searches as they suck。

 but apparently this one works。Printtable for。That's calendar。Scheduling final examples for fall。

I found it earlier because I found the date in the schedule here。Why is this not working for us here？

Final exam schedule here to final exam schedule， I just have to scroll down on this page。

 that's what it was here。

![](img/b2126b3ac604e611deb65ec0b95636fa_16.png)

So it should be based off of。

![](img/b2126b3ac604e611deb65ec0b95636fa_18.png)

Yeah， so our class meets right we're a Tuesday。330 class， so we should be code O right。

 we should meet。For。Tuesday the 24th yeah three to six so hopefully we don't have any conflict occasionally happens with online classes。

 but let me know， but yeah so the idea is。You can plug into the HCMI port or I can pull your code on my laptop goes run it。

 show us the output I might have a question or two about it the Piite galleryery might have a question or two about it it's five minutes or less per presentation10 if you really want to talk a lot here most people don't it goes relatively quick here but we do have a pretty full class still with people who need to present so yeah preferably with the pair partner。

If you're not， that's okay what I mean， it's actually there's more work involved because you have to coordinate with each other So like it's not actually much less work to work with a partner。

 but it's a better experience I think you get better results， typically working with a partner。

s very。Yeah， yeah， definitely。就。Yeah so we've got those and then the I need to give you the if you're working with a partner I've got a review you can use to review each other。

 but not everyone is doing it so but I've got a fun little。

ReI stole from somebody I forget who it was years ago and I've been using it ever since here。

Some school put this groupyve out here， which is nice。

So if you're working with a partner you can do the group youve here if not it's okay you don't have to。

 but this is nice you rate people across a couple different categories， right your quality of work。

 problem solving skills， teamwork， initiative communication， time management。

 and I hate to burst your bubble but being average is okay right you all understand math here we're probably on a bell curve here for talent most people agree with a standard deviation of the mean。

That's okay to be average， Not everythings can to be exceptional I really hate when groups turn in eils are like everybody's a five across the board and。

 no， they're not。 you're not going to have a group where everybody's exceptional。 I just。

 it's not going to happen。 must's be honest here， It's an average for a reason。

 So don't feel bad to rate someone on average。 That's really okay， right occasionallycca。

 they're good。 rarely they're exceptional。 So averages are fine here。

 And this is a good chance to reflect on hey， how was that。

 Maybe your partner sucked to time management。 You can tell them they did a poor job of time management。

Don't get offended here。 That's a chance to like reflect and be like， oh。

 maybe I could do better as a partner next time eventually you'll get to your senior design project where it's a year long。

 two semester long， know，10000 hour project here。 I don't know 1000 right。

 but I think it's about 100 hour project， which is a significant project you can put on your resume and talk about。

 And this is one of the selling points of our program here。

 you've done something unique here And that's someone comes in and pitches on idea of her project and your team works on it for two semesters。

 you got all sorts of cool deliverables， all sorts of cool things you can talk about。

 That's a unique project。 It's not the hey， I did the traveling salesman algorithm that literally everybody does in their algorithms class。

I don't care。 No one needs to put travelling salesman algorithm on their resume that I was just immediately flagged。

 They have nothing better to put on here。 We would throw it out when we were interviewing people because。

Everybody did it。 right It's not a unique， interesting thing to talk about。

 So our senior design capstone is really cool for that， which is really fun。So we'll do that。 Yeah。

 rate， rate each other。 Aver is okay。 don't feel allowed to rate one average。

 So I put that one out there。 I'll put a note in there as well。 if you。

 if you're working with the partner to do that， you can even review yourself， you know。

 take a minute， do a little selfrelection。 If you did by yourself is good here。

 tell me how you did for that。 So back to Qs。 right。 So if we have our Q。

 and we have a vector of type T here。 Now with the Q right。

 Here's our know our data or items right again here。 It is pretty easy。

 We'll make our constructor for Q。

![](img/b2126b3ac604e611deb65ec0b95636fa_20.png)

That actually creates this instance of Q here， so my items is a vector of type T。Here now with a Q。

 you can N queue an item， so it's a void function to add something right， you add to the line here。

 A T item。All we're going to do is add it to the end of the vectors， well take our items。

 we'll push it back。在了哎。Sure， I can add to the end。Don now。No matter how many items I have， again。

 this should be on average。Here O or01 operation， because averaging that across。

 we don't have to double all the time。 This is usually pretty fast here。

 the other things we do then is we can deque an item here we can take from the front here。

 Now Dq with a vector is going to be really slow because I have to go get the thing at front here。

 So here's my t item is my items at zero Always the first thing Nice and easy to find。

 but now I have to remove that front thing and end things have to shift down to take up its space。

This is going to be terribly slow to go remove that item here so I can get the items what up front is my。

Items the iterator。呃这。ア？Pum start。Come on。Aut can leave for me here。 I don't stop。

hy do I like your睇板。Really。I broke my vector。Theyど stop。No members of board， no members available。

I get rid of this line， stop confusing it。don't start。Tell usce， is it working？All right。

 maybe this is why。We don't need to rely on our tools so much。 It's like front， isn't it。

 we do our iters， the front iterator。Why did it break？We just build。LetJust Bill for a second。

See if I can shake it loose here。 pay thems dot。Really。Aero time。We didn't use the namespace。

 using namespace。Now it's going to work for me items dot。 There we go。 Hey， okay， beginning， right。

 here's the front iterator here。 So here's my auto type for the front。

Is items begin here right give me the very first thing at the front then to go remove from it。

 It do remove was it here to does it delete？E racese。The race says， okay， where are we erasing here。

 what's the iterator here， so I'm going to erase the front here。From it。

 and then I can return the item。Right get rid of that front item here and then give it back。

 So here's the front thing。 Now this is where it's slow， right。

 erasing the front thing means I have to shift over as many things are behind it back into the front place here right And then the thing goes in the first index needs to move and the thing for the second needs to move and things the third that needs to move。

 So this then is always O then here。Oh of and operations， which is bad， That's slow。

 We don't want to be slow， but it is for our purposes here。 And then a key front。

 If just look at the front thing to just return this item。 Here's really fast。 we get to say， hey。

 here's what was in the front but not remove it here is much faster So again。

 this gets to be slow for us here。 We're not going to notice it slow because computers are fast until we've added like 10000 things here。

 but eventually it will slow down for us here。 So maybe we can say let's include Q。Iclude Q， H。

 and'm lets make a Q。Q Q。I think you。Querery， oh my goodness。

I should have just named it with just the letter queue， right？How does it got work for me？You。Really。

There's going on。Type， thank you， thank you， few of it sure。Thank you。 Al right。

 Now let's make a much start a  for int number0。Number is less than let's do like 100，000 things。コスま。

Let's take our Q we'll Nq a number Now this should be fast is right it'll have to double occasionally here。

 but this should be pretty quick， but now if we do our is empty。

 let's go copy that is empty method again here。So his arms were not empty。Let's go Dque something。

And while my knot cu is empty here。Let'sSee out the Q dot。第址。And that mind。

Now we should notice it's getting relatively slow， but it should be in order， right。

 when I added  one to 10000， we should get back out 1 to 1000 because first in， first out。

 right usual for a line， but it should be relatively slow for us here。

 Let's see if it acts kind of slow。

![](img/b2126b3ac604e611deb65ec0b95636fa_22.png)

Oh， we don't need debugging here。 let's continue。Hey， look at that。 It's going。Kind of slow。

Not super slow。But， I maybe it's the output that's slow here。

 We're not actually seeing the queue itself be very slow， are we？



![](img/b2126b3ac604e611deb65ec0b95636fa_24.png)

But eventually， it'll be slow。 if we can get enough items， even we have to shift。

 maybe a million things or something， we'll notice it being a little bit slow。

 computers can do a million things relatively quick。But。

Slow is bad right and if we're trying to optimize things， then this is not good for us here。

 so can we do better？I'm so glad you asked we can do better， Yes， amazing。

 who knew we could do better。One way that we can do better here is we can just。

Not actually remove things here， right， So what we can do here， let's。

 let's actually copy this one here。 So we'll call this the how about we call this one a slow Q here。

 the rename here， call the slow Q。This is my S queue。

 let me go add another class here then to this file。And let's have this be a。Faster Q。

 So to be a faster Q， what we need to track is where the actual first item is。

 I'm going to have an int for the front index here。So when I start， then my front index。

Will be actually it's like negative one to really start。

 And then every time I add something now I can take my front index plus plus。

Right so every time I add something， let's add to it。

 So when I add my very first thing is now0 and then one and  two and 3 and on and on and on。

 So we'll start that negative one。Now， when I want to deque something， it's not the items at zero。

 it's the item app the front index。Yeah。喂。😊，And actually， I'm sorry when I unCe。

 I don't add to that one here， shoot。I want here。 so I'm going I'm only moving front index when I deque something here。

 shoot so。Maybe we'll probably start at 0 here。 If you Dq and you're empty。

 you just screw up and we just won't worry about it right now。To do you。6 D Q when empty。 Alright。

 let's， okay， I can check real quick，y if。Is empty。Is empty。And throw。

What we have to include our exceptions or something here？Standard exception。

I feel bad leaving it ugly speaking。Thrown you。Invalid argument invalid argument。

 I don't particularly care which one we're throwing here。Why is my coloring all off here。

 I should have the green cube here， shouldn't I？Official studio is just really off today。

 that's okay。When it's  zero， right， the front is0， great。 we'll take front index。 Now。

 every time we deque something when to take front index plus plus。

So the first time I de you something， I'm giving them  zero， the next time I'm giving them one。

 the next time I'm giving them two， the next time I'm giving them three on and on and on and on right so I'm never。

Removing anything here。 I'm just incrementing where I'm looking here， right， So eventually。

We'll run out of things here。 So we probably also need to check if we're not empty here。 This is not。

 This is never even really going to work for us now with this one。

 because we're never changing size once I start removing things here。 So really， I need to say， hey。

 does my number of items here。Or front index the front index is it。

Is it greater than my item's dot size？Here if so if I have three things， I've added three things。

 my size should be three， this should be greater than or equal to right。

 so the first time I Dq something， I'll give you the next zero。My size is still 3。

 The next time I do queue something I'm giving you 1。 My size is still 3。

 The next time I do queue something。 My size was front index was 2。 then it moved up to 3。

 So now I'm officially empty until they go add more items。 So if I add a four thing here。

 then my size is 4。 But my front index is 3。 There's something there。 I'm good。

 So we just kind of change how it is empty。 So what we're doing is we're we're sacrificing。

 and this needs to be at the front index now。Yet we're sacrificing space， the memory usage。

So I'm never going to give up that memory here to make my cue faster。

And this works this will be a faster cu here， but turns out we can even do better than this， right？

I'm so glad you asked， yes， we can do better here。 So this should work。

 We should test it out real quick。 Let's try a fast queue here。😊，Ask you。All right。

 then I call it past Q。Faster Q。 There we go。 faster Q。 That's why I had the construct wrong。

 so faster Q。Let's call this one a faster Q。So this one should work， but we're never resizing。

 but again， it's going to。Oh goodness， what do mean。I an argument。

You have to give it something I they you have to give it something。



![](img/b2126b3ac604e611deb65ec0b95636fa_26.png)

没有个。

![](img/b2126b3ac604e611deb65ec0b95636fa_28.png)

So sure now it spits out again， it's a little slow just because output is a little bit slow。

 but we can get our queue filled up and use it so seems to work okay。

 right Maybe we try just 10 things right， make sure we don't blow up。10 things。

 should able get out 10 items。

![](img/b2126b3ac604e611deb65ec0b95636fa_30.png)

嗯嗯。

![](img/b2126b3ac604e611deb65ec0b95636fa_32.png)

0，24，6，8。I think we missed some items here。Oh， I was not changing my。ThankQ。DQ。No。Front index。Oh。

 we were still erasing oops。 We don't actually erase anything ever， my bad。Sorry， there we go。

 don't actually erase anything you're erasing。

![](img/b2126b3ac604e611deb65ec0b95636fa_34.png)

With the faster one。Now I get okay， now we get all the numbers out there we expect。



![](img/b2126b3ac604e611deb65ec0b95636fa_36.png)

Faster here， but we're trading off memories。 we can do better here。 So let's do better。

 So we can do better by reusing that empty space here。 Now this gets to be a little bit awkward here。

 but it's okay。 So we're going to make a circular cu。So a circular queue says， okay。

 if I were to have room for1 things and I put five things in。s 1，2，3，4，5。 I've got five things in。

 I take a couple things off here and I add a couple more things。

 and I take a couple things off and add a couple things instead of doubling here， saying oh。

 I've got empty space back at the beginning。 So instead of going from 9 and doubling here。

 me just go back over the beginning and put the next thing at 0。 The next thing at one。

 the next thing at 2。 So you say， hey， the front is at 7 and the back is at 3。

And now when I take something off， I'll move front and move front， move front， head up to the end。

 start back at zero。So I'm going to reuse that empty space here then， so we'll have for front index。

 we'll have an infer back index。So we'll start at zero and zero back index。Is zero。Here and then。

Every time I add something， I need to change my back index here。 So if I have room in my vector。

 I can change。Where I'm putting it then。 So when I addvi on， I'm not pushing it back here。

 I'm going to resize this thing here。 It gets to be a little bit messy。

 but I'm going to add like 10 nothings， essentially， so I can add。

We probably want like no pointers here， but that can be really messy here so we can say， hey。

 make this of size 10。Here， I've got room for 10 and then put in 10 nothings。

This is to be really ugly， I don't want have to write all of this here。

We need to change this to circular Q2。So we'll essentially put in 10 nullles here， so I don't know。

And index is 0。Index is less than 10 index plus plus。

 we'll take our items at zero and we'll sign it the value of give it a no pointer。

 I think I give it an no pointer。That might crash on me here we'll see， and then we have no front。

 we have no back because we're empty so when I add something instead of pushing back。

I'm going to see if there's room， so if there's room here。

 then my front and back index aren't the same。Because I've got some empty space here。

Only works if they're not zeros， they'll shoot。So I want to make sure that。I have room。

We people check， oh's want to say， hey， if my。Number of items。Is less than my items dot size。

 So if there's actually a room here， then I can go do it otherwise。

 or I guess maybe I should say if it equals my item size， then we'll go resize。Re size。

Like a little private helper function for resize。Then I can go and add my item so then I can take my items at the back index。

嗯。Plus， one。喂。And assign it the item。So over the last item is here， so if I have five items。

 my back index should be four， the last item there。

 go add after that at index five I know I've got room here because I haven't reached my capacity here。

 so I have to track number of items。Items。Nple zero， so add in the number of items。I know。

This is a lot of work here to reuse a little bit of memory， right？It's okay。

 I promise it'll it'll work for us here。 So we'll make a vector， put 10 nothings here to start。

 So we're essentially trying to manage our own memory。 kind of like we did with our dynamic。A raise。

 we had to manage it ourselves。 We had to double eventually here。

 We did that same sort of thing werere leaving a bunch of space empty。Here， to make room。

 and as I use things， I'll put them in here。So we in queue， if we run out of space here。

 we have to go resize here， otherwise we can go add our item here once I've added my item。

 I'll take my back index。Add to it。But it's possible now that I've added my last item and I'm out of space here。

 So I need to go shift that around at the beginning here。 So the quick math for that， I can say， hey。

 we'll take back index equals back index。Moulus It dot size。And really。

 we can just do all that arithmetic right in one so the back index plus one here I don't need to have a separate line for it。

So add one to it and then go modulus in size。 If my size was 10 and I got to index 10。

I'm going to reset back to zero。This resets me here， which is really nice。

 so really quickly puts me back to where I need to go， always based on the size of my storage here。

So for resizing then， I'm going to have a new vector of items。 so this is a vector of T。New items。

Es a vector of t。Sized to items about size and we'll just double it here eight times two。

Then I need to go copy all those items out into this new vector then so for now I'm going to start at the front index going to vector size to get start from the front to wherever I was and I'll go from the back to the front so then for int index。

Start at my front index。As long as the index is less than items dot size。You take index plus plus。

And let's go copy items over， so I'm going to take my new items。I need a new item index to。

 So a new item。New item。Index starts off at zero， I'll take my new items at the new item index。

And I'll assign at the value of my items。 at fee。Index， so wherever the front index was。

 hey index 3 is now the front here， let's put that at the beginning of new items index here and we'll take our new item index plus plus。

So we're going to copy off from the front all the way to the end here， whatever we had，Then。

Now we need to if there was stuff at the back， So if back index was like three because we went from like 7 to3。

 we kind of looped around here。 I need to copy those last couple items here and so for it。

Index is zero。Index is less than my。Ex you have to do this if the back index。

Is less than the front index。 We should check that first， right。

 So if my back index is less than the front index。So if we've looped around。

 we're in a state where we've got more in them at the front of the queue。That we haven't process yet。

Then we can go through and say， okay，4 int index is 0。Index is less than the back index here。

Index plus plus。And we're still using this new item index， so we'll take my new items。New items。

At the new item index here。Equals the items at the index。

And I'll take our new item index and we'll add one to it。So if I've looped around， so if I was at。

 hey， I've got the front index is zero， the back index is5 and I have room for 10 things。

 I'm just going to copy from the beginning of the end。

Now that's going to happen here because my back isn't greater， but if I've looped around here。

 I've taken advantage of some of that earlier space in the front here。

 we'll go copy those ones as well， so I don't miss any here and this will put them back in the correct order。

Then once all of that's done， then I can say， hey， items is equal to my new items， right。

 replace that vector with this new one here。We can get rid of that one and then my front index is zero。

 my back index is then my number of items。Minus one。That should be where the last item is。

 should be my size minus1， how many so if I had seven items。

Right I still have I know from zero to  seven， my last index is six here。

That one should work out for us here。All right， so we got our Q， we set our fronts here。

 or N Q at our back index plus one， add one to back index moduleulus by our size to Dq then and again we can check if we're empty or not。

 we'll take the item at our front index。 We'll add one to front index and we have to do that same arithmetic right because front could have gone over。

The size here， I to go back around to the front here。 This is my front index。Then add one to it。

 modulus and size here。So if you took the last thing and you took index9 and I had room for 10 things。

 let's circle around back to the beginning here of zero。

So the front then is our front index now is empty， isn't less than or equal to size。

 is empty then is going to be when my number of items is0。Number of items is zero。

 so we should take away number of items right every time we Dque we'll take our number of items。us1。

 so every time I add something， we'll take our number of items。我 one。

So you should be able to add or remove from it here and have it reuse that space。Here， eventually。

 we'll have to double here。 right。 If we add enough things。

 we'll double resize our vector to be large enough to store all these things。 And hopefully。

 this one works for us。 Now， let's try it and see see if we can add to a circular queue。Here。

And Q and D Q， it might break。 we'll find out oops， no， cannot convert。From a null pointer。

 oh goodness to an int。 Yeah， using thesenollles is obnoxious shoot。Do we have to do anything。

 We don't even have to do anything here， actually。I think it might just size fours without the null pointers because I'm saying。

 hey， give me size 10。

![](img/b2126b3ac604e611deb65ec0b95636fa_38.png)

我 see if it doesn't。

![](img/b2126b3ac604e611deb65ec0b95636fa_40.png)

Oh shoot in Subscript。Sttop up。Out of range， okay。Doesn't this size it form of size 10 vector？



![](img/b2126b3ac604e611deb65ec0b95636fa_42.png)

Doesn't give me the resized vector？I can't type， but hopefully it knows what I meant here。

 The constructor。 Yeah， look at that。 Give me the right ones。一次。The space here， It size。Likector。

And give them size。I don't actually want the beginning one， right， I just want。

Empty no elements and elements， yeah。So shoot。

![](img/b2126b3ac604e611deb65ec0b95636fa_44.png)

I'll resize， maybe I can use resize to 10。Let's try that vector。Those dot resize。10。

So then I want to make my new vector then of。Items that resize。In that size。Times 2。



![](img/b2126b3ac604e611deb65ec0b95636fa_46.png)

And if that it'll work for us。

![](img/b2126b3ac604e611deb65ec0b95636fa_48.png)

It's still crashed， okay， where are we here then， we're unqueuing？

What are we unqueing the number nine， Okay， so we we don't have room at 10 shoot。We're adding。

 we have nine items here， but our size is should be10。 we didn't have to resize， right？

But I can't get to。9ine plus one， you do that wrong？Just back item， what are we have items， right。

 we've got。No。One have two zeros。seems wrong。Why have two zeros？Oh， because we never added， okay。

 so this， I think we just add to back index then。Itband of the back index。

 that might do it for us here。 stop and rerun it。Because when we're empty。

 we should add it at position 0 here， not at position 1。



![](img/b2126b3ac604e611deb65ec0b95636fa_50.png)

I think that works for us。Hey， look at， it didn't crash。



![](img/b2126b3ac604e611deb65ec0b95636fa_52.png)

Right， we take a couple things out and a couple things in。 so let's just do a couple here then。

 So we added in 10 things， so let's go and just take out two or three。

And then let's go add a couple more here。let's add from 11 to 20。 and then stake out the rest。

We should still get them out in the right order if we did it all right？



![](img/b2126b3ac604e611deb65ec0b95636fa_54.png)

Everything but that last zero looks good。嗯。OhNo， we got out a couple extra zeros here。So we got out。

0，1，2，3，4，5，6，7，8，9。And then we're missing 10，11，1213。 Okay， this was not good。 This was close。



![](img/b2126b3ac604e611deb65ec0b95636fa_56.png)

We got close here， so let's see so when we go， we de cubed。

 let's go and see what happens when we Nq here。The DQ was good， right， we got the correct numbers。

 but now we need to go add in 11。So let's step into。Where's my button step into his F11。

So we've got our items。Right this has， I don't know， I've got a step or more 11。Okay。

 so we don't have to resize， right， we're okay so far， we have seven items left。

 so the back index is。Why is it zero？The back index becomes zero。We never moved back index， right。

 shoot。Now， it should have added plus one mods size。If we added 10 things， do we resize。

 what is size here， what is items。Size is 10。Thank you。Rememberever vitaminness。Back and back。Oh no。

 zero is right because we popped off the zero。 this is good。

 it should be putting it at zero right because we've already。Print it off those ones， right。

 We printed off the 0，1 and 2。 So we should be back in。 Okay， so this is correct。 That should be 0。

 So we go and add the item then at 0。Still。11。And then we add one to back index modular size。

 Now back index is one， which is good。 Add one item。We're good so far， to be N queued 11。

Then Q 12 then puts it at index 1。Sos what we want here。Good so far。

Now we're going to N queue 13 that should have room， right， because we want to overwrite the two。

 right， We already pop the two off。Now back index here is still okay。Here number of items now is。

10 and 10 should be our size。 So now we should be resizing this next time here。 So we N queue the 14。

 We should have to resize。 right， numberumb item of it is 10。 And we're going into res。 Okay。

 so resize is when we screwed up here。So we make some new items here， resize new items。

So the new item size is 20。 All right， cool。 it's working out so far。

 Now we're starting at our front index of three。Here， copying everything over should be good。

So we've got new items then。Is all empty here。 And we copy into all those spaces。

 right Looking good so far，3。4，5，6，7，8。Oops， 8，9， okay， good so far。

 but now back index was less than the front。 back wasn't less than front。Because we were full。

 it spend less than or equal to the front。Right。Equal to the front。Okay。

 that was hopefully was our problem here， let's go ahead and stop。Let's give it a run again。

 see if it copies off okay， and we don't need the break point。 that shoot and take that out。仲要啊。



![](img/b2126b3ac604e611deb65ec0b95636fa_58.png)

And where's our output？119， we don't have we never added 10， did we we do end right to 111213。

 There's no 13。14156 it's getting closer here。

![](img/b2126b3ac604e611deb65ec0b95636fa_60.png)

Well we never added to  ten0， right because we stopped at 10s， we should have started at 10。

Does that look a little better， let's see。

![](img/b2126b3ac604e611deb65ec0b95636fa_62.png)

10，11， oh we're missing a 12， though，13，1450s。

![](img/b2126b3ac604e611deb65ec0b95636fa_64.png)

It's close。 So we're missing one number。 How are we missing at 12。 So somewhere with that circle。

 we're missing it here。Let's go back and Dog hint。 as we know we're missing 12。

 right That's when we started resizing。RightSo I think somewhere in resize is still probably the wrong。

Fit here。So let's put our breakpoint in resize here。Let's continue on。So we resize， okay。

 so we're ready to resize。So we've got this has。The 12 but somewhere are missing the 12 right。

Items indexes less than or equal to the back index， we need to get to back index。

Hopefully that was it and now we can take that break point out。Let's see。



![](img/b2126b3ac604e611deb65ec0b95636fa_66.png)

Did we successfully copy that one？No。

![](img/b2126b3ac604e611deb65ec0b95636fa_68.png)

Still missing the 12。All right， we were closer though， but I right point back in here。All right。

 so we're resizing here。Lets go。We've got our current items， right， 10，1112，3，4，5，6，7，8，9。

 so we should copy new items， then right copy over into new items。You should have three。4，5。s，7，8。n呢。

That should be it。 Now we're saying， okay， now let's copy the back index here。 so now starting at0。

Go back to the back index less than or equal to3。 Let's take new items add the new item index of 7。

That should be my new items， right， index of 7， right。

 We're going to copy over items at the index of 0。 Here's the 10。Now， copy over indexes1。

 copypy over the。1even。Index is less than back index， right？Copy over index again， right。

 index then is 2。copyied over。The 12。We had the 12， okay。Copy over more things， back index is three。

What do we put in here now。We went too far， so this was too far。That didn't work for us， new items。

Incrment because yeah， back index， this is one further than we actually have for the back index。

 So that was too far。But now， why are we getting the wrong one， My back index is my number of items。

-1， is that incorrect Then， My back index should be。10 minus1 should be 9。When I add things。

 I'm adding them。A am I adding them here， I'm adding it at them， because I'm overr my last item here。

So my math isn't working out here， so there should just be number of items then for my back index。

Because we were said before we were putting it in where the last one was。

 there wasn't anything AP back index， so we had the wrong number there。Let's try that one more time。

Hopefully now we get all the right numbers out。

![](img/b2126b3ac604e611deb65ec0b95636fa_70.png)

0，1，2，3，4，5，6，7，8，9，101112，13，14，15，1671819。 think it worked。 All right， Go through all of our bugs。

 We love the debugger。😊。

![](img/b2126b3ac604e611deb65ec0b95636fa_72.png)

Nothing else spend time debugging things， promise it will be worth your time。

 You want to be familiar with debugging things。 helps out a ton here。 Now。

 turns out this is still occasionally slow right， because it has to do the resizing。So。

Average o1 still， but worst case we still have to resize。 So can we do better than this？ Well。

 thanks for asking， Yes， we can if we use linked objects。A linked list here。

 you can add to the front， add to the back。Constant time， you can remove from the front。

 remove from the back and constant time。 remember we did linked lists。

 So if we use a linked list to store this， adding to the end， always instant， adding to the front。

 always instant or removing from the front， always instant， I say， hey， the front thing is now here。

Right， the back node is now the back one。 So we can do this super fast with linked nodes。

 We'll do that one last time here with a class for。Liinked Q， so we'll call this one our linked。

Now we don't need a vector now right for this one here， we're going to have an inner class here。

 we don't even need a front index or vector， we have a front and we have a back。Like node here。

 right， front node to back node。And I still want to know my number of items。

 this is probably useful here， maybe here， we never need to resize here。

 which is super nice to get rid of a lot of code there， no big headaches here。

 We don't need vectors right we gonna make one by front node。Here's a null pointer。

ch is technically zero， which is fine， that's okay， back node is a null pointer。Here， zero items。

So we need that private node class or this inner class for node。So'll write another class for node。

Then of type T， right， this is a template。Of type name T。Here so I node then。Has really。

 all we really care about is this public section here。 We don't need any private values。

 This is just this inner working class here。 So we'll have a T or node of type T。Right for the next。

 we'll have a node of type T previous and we'll have the T data right that willll make a constructor of node of T。

AConstructor， then that takes a T data， and it takes a T node of T。啊T。Next。

 we'll assume is a null pointer until you tell me otherwise， and it takes a node of type T previous。

 which will assume is a null pointer until you tell me otherwise。Right， so then by this next。

Is the next by this previous。Is the previous， I can spell that right？And my this data is the data。

Back to linked lists， remember we don't going to forget these things。

 we're still going to use them here so then。KNoll pointers for those when I went N queue something again。

 we could use the circular。 we do a circular linked list。 those would be nice。

 Don't need to worry too much about it here。 So wed never have to resize to N Q。

 We just always add to back So the only thing we have to worry about is if my back node is a null pointer。

Then my back node equals a new。Mode of T。Given now the。If I had nothing， I don't have a next。

 I don't have a previous their noll is fine here。 so I just have to give it the item here in my data。

And then also now my front node equals the back node。Because the front is the back if I was empty。

To Nque something otherwise， then I just add a new back node。 right， So if it wasn't null。

 I have one that exists。 So I'm going to make a new node。 So my new node。Note of type T here。

 new back。Then equals a new。Note of type T given the data。

 and then it's next is null to what it's previous， then next is a null pointer。

 its previous then is going to be the old back node。I have a new back node。

 and then my back node can equal the new back。Add then。

 nothing comes after it because it's the back here， this thing comes before it。

I can end you pretty quickly here。 then to deque something again， we could check all these things。

 we don't have to do most of that stuff here。 We're going to take the T item。 Then is my front node。

Dot data。Grab the data out of the front node here， we know what it's pointed at here。

 it's got its data， and then we just move the front node to the next one here。

 so my front node then equals the front nodes next。Maybe you want to check to see if we're not empty。

 but that's okay， so we can return the front nodes。F nodes data。The frontronier is empty。

 The items is zero sure， Oh we should probably remove it。 I then， right， So my number of items。

Minus minus number of items plus plus。Rightiteums。Plus， plus。Front node。 oh。

 because those aren't its here。 There we go。 node of type T。

Note of type T here for there Now those hopefully light up a little bit nicer here。Right。

YouGet notes here。The link to queue。Liinked Q， okay， now， all my colors are lighting up here。

 once I fix my errors here。 So this one， then， because we're using linked objects。

 never has any resizing。 So it's always O one here。 It never has to do the resizing。 It's very。

 very fast all the time here。 D Q of1 all the time。Because we never have to do any of that。

 we should have fixed some of these before here， right the DQ then with a circular is o of1。

RightOn average。Because we're just removing occasionally the worst case it has to to resize here。

 but's always going to be better。 And for our。This one is also a one for the DQ because we're just using space here with our faster one。

And we had to fix those。 so this one should work for us then using nodes。

We never needed to know the difference， right U the queue on this side。

 we didn't care what kind of queue was。 It had the same API。 You can N queue， you could D queue。

 you get the front。Right， the same public methods here， same public functions。

 the implementation details we hit。 that's setting with abstraction。

 You don't need to know the details of how it works。 Now， we care how fast it is here。

 We want to know that it's fast， but that's for us to fix if it's slow。

 That's an implementation detail， we get aff here。 So if I use my link to queue。

 then that one should work for us here as well。Q and D Q， Oh goodness， build errors， of course。

Uses a linked。Of。Int， which is being defined note of T Next， note of T previous。Oh goodness。

 what is it here？Its being defined。Where are he complaining now？Noude。Liked to int。

Note of it is not allowed。It not。I'm missing something here。 I don't know what I'm missing。😔。



![](img/b2126b3ac604e611deb65ec0b95636fa_74.png)

our previous have to go back and look at the previous nodess how we can do that。

Look at how we did that。Linkked lists。😔，Yes。It doesn't really matter which one， right？

Template type name T note of T pointer， there we go， T pointers。



![](img/b2126b3ac604e611deb65ec0b95636fa_76.png)

之。Pointters， pointers。Does that fix it for us out of the build？What is this one here。Oper。



![](img/b2126b3ac604e611deb65ec0b95636fa_78.png)

No conversion。What we do wrong here， private。

![](img/b2126b3ac604e611deb65ec0b95636fa_80.png)

Oh， the node pointers in this one as well in the constructor。 Goodness， gracious。

Pointers all down the path。No。Still the same error。I 1，71。That snow。

Note of tee pointer Not of tee pointer T pointer。Right hand operator type Li Q in of no T pointer。

If I need pointers for front and back here， is that what this is， pointers in my class？

They any pointers in the class？Oh， it's close。 It's close。 Okay， different error。Must have data。

 T item。Front node。Arero data。Arrow next。It is the arrows all the way through dying。

Does that one work now？We're so close。Couldn't。 Oh， it got worse。 It got worse。 It was a new node。

Convert all the argument types， note of T。Pointer， new back。 There we go， Pointers and。So close。

 so close， this one here。Note of tea。I don't need the T they're doing， right， Yeah。

 I don't need the T here， okay。We are so close friends。 This is why pointers are fun， right。No。

I turn you back。

![](img/b2126b3ac604e611deb65ec0b95636fa_82.png)

Al right， how do we do our new note of T pointer。You know of tea。

This is getting to be not fun very quickly here， adding fun， adding back。



![](img/b2126b3ac604e611deb65ec0b95636fa_84.png)

Back node。It tee pointer。You know。Overload function。We all the argument types。1，92。

You want have T given the back node。All right， I can finish debugging it later。

 I will fix it for you。 This has quickly gotten to be not fun。 I'll find out。

 I'm sure it's one line here somewhere for me。 I'll fix that。

 But I think we're going with stacks and queuees。 So we'll come back on Thursday and we'll get into our searching and sorting and then we'll be all caught up here。

 Does that sound good。

![](img/b2126b3ac604e611deb65ec0b95636fa_86.png)

![](img/b2126b3ac604e611deb65ec0b95636fa_87.png)

All right， awesome， if you got any questions， let me know if not， I will see you for lab。

 we'll do our lab tonight。Actually meat for that， it's been a little while here。

 sorry I kept getting sick on Tuesdays。We'll do our lab and it'lls be a lot of fun。次つ内。



![](img/b2126b3ac604e611deb65ec0b95636fa_89.png)