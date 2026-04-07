# 【全集】密歇根大学-C#游戏开发入门-中英字幕-1080P-p09-Lecture-9---Win2D图像处理--BV1zVAazyExs_p9-

![](img/9fda0a802e4f8428a14f70531caa6078_0.png)

Sweet， so happy Thursday again。 We are on our last night of new content。

 So I want to get to graphics dealing with images， pictures and things loading those。😊，哎。



![](img/9fda0a802e4f8428a14f70531caa6078_2.png)

Okay， sure。I don't know why Cands is upset with me， that's fine。



![](img/9fda0a802e4f8428a14f70531caa6078_4.png)

And then a little bit of how we design our programs to work。I don't know。

 Or it well and think like in an object oriented manner for dealing with our game and doing all these update functions and you know。

 not having one giant method for， hey， this is what happens every time in our app， right。

 we need to run and go to。

![](img/9fda0a802e4f8428a14f70531caa6078_6.png)

This one here， right， our app am。嗯。My Sam will load？Not the sound。 here's my coat。

 and here's my coat， right。This is not a main page。 That's what I was looking for。 Main page。

 not the outline one， right， having one giant update function feels a little bad here， right。

 if all of your game logic is in your update function。You know。

 one of those measures and rules of thumb you can look at is like。

 if you have to scroll up and down in a method。It might be doing too much。😡，That's a good clue like。

 hey， I could pull this out into a sub method， just break it down a little more， you don't have to。

 but that's one of those things we can look at just rather quickly to say， hey。

Kind of break this up into small， a smaller piece。 So， okay， maybe now I do this piece here。

 Let's move my colllables。 Now， maybe let's move the these things here。

 now whether maybe you do this piece here and not make it be one giant method。 That's all。

 So trying to organize this a little bit more。Compactly and and put stuff into game logic where the game classes do the game things and they know how to draw themselves is one approach。

 So not too much tonight to get through and then we want to look at the Xbox controller how we can actually get input from the controller rather than rely on key up key down events and this is actually going to work differently because we don't have a event trigger for it or we typically don't use an event trigger for it because。

When you game， you're like holding down the button。Often， or when you're moving a joystick。

 the joystick is just always engaged。There's no like。Hey， they moved the joystick。

 and then they have to resenter， and they have to move left again， a resenter。

 and move left again at a reseter。That's just not how it works right so what we're going to do is you grab a reading of the controller in one of our functions and say。

 okay， based on what the controller is doing at this tick， essentially， let's do something。

And it happens generally fast enough that hey， we'll catch that they push the A button here。

 which is great so if they hold down the A button， we're going to do it a lot。Um， if you want。

 then to make sure that they can't like spam shoot if you're doing like gassteroids game or something。

Then you need to have some sort of control over that， but it's not。60 times a second。

 they're going shoot it out a Miss。 right， Whatever your control happens to be。

 you can do a bunch of delays， You can say you can only have one missile on the screen at a time。

 whatever approach you want to take for whatever makes sense for your game， you know。

 we can work with。 If you're doing things that give you power ups and that should change。 Obviously。

 you want to plan for it to be changeable。 If you say you can only have one bullet on the screen at the time。

 and then you drop a power up that says you can shoot super fast。

It might not go very well for you right because it's still limiting to one not so those are just things to think about as we start planning for how this should work with our code right so whatever that mechanism is for controlling it。

 great we'll run with that。So let's do you do images first so I thought I'd given you the sample code I apologize I don't think I did So one of the things we need to do with this let me open up my other project herell just shamelessly steal from last time is you have to load images asynchronously because all of this drawing stuff happens on another thread things get a little bit awkward here。

Let me pull up this one here。So what we're going to do is we're going to add the images。

As in our assets。 So we wanted to say， hey， this is an image and this is an asset we're going to use in our project。

 So you already have the assets folder。 they gave you a bunch of garbage just because it is a Zble app right we got a bunch of things all written。

 So we're just going to add stuff to our assets folder here， So if we wanted to say。

 I think I used the picture of a soccer ball for fun right And you can actually double click these in visual studio。

 which is fun。 And if you want to edit pixel by pixel by pixel you can go nuts。I don't recommend it。

 but sure， you know， go for it， draw your stuff and paint and have fun with it if you want。

 whatever level of interest you have in images is great。Now， given this is our final project。

 it should probably look。Adequate。Again we're not looking for a mate that doesn't have to look like a polished 2D amazing game platformer that you'd want to sell right this is okay。

 the bar is not high， but we should probably have a picture in here some images here and it's not just squares and circles。

that makes sense， I don't think I actually put that in the rubric。

 so I apologize that there wasn't in here for that。

 but just in terms of what your final game should look like， you know， did I add a rubric？



![](img/9fda0a802e4f8428a14f70531caa6078_8.png)

Oh， it's right here okay， I just put it right inside here， I didn't add the actual piece here。

 multiple substantial commits， we still have time to get this done I had a couple people haven't formed teams yet that I'm aware of so we still have two weeks right to get 10 substantial commits in and if you have a four person team that's like two and a half commits a person。

Not actually terrible here right if we can break this up and the planning that goes into working in a team is work right there's a lot of work involved in organizing who does what。

 how do you break it up， you have to design things before you can build them， turns out。

Ho at this point in your coding career， you figured out you can't just start typing。

If you don't know what you're doing， it's not going to go well for you。

So 10 points for the game running on Xbox with the controller input。

 So if it only runs on Windows with keyboard input。

 that's okay you just won't get all the points here。

 but that is an option for you if you want there's points here。

 and then the game functionality itself built with glasses using our 2D library uses ouram pages has directions has credits。

 these other sorts of things here this is probably where I put the points in that it's in style game doesn't have to be pretty but know something adequate here for game functionality right。

I think does that sound okay and again， 10 three points just for being a good group member。Right。

Again， please tell people if they're not being a group member。

 this should not be a surprise right and what I'd like everyone to do is just commit your word document to the repo。

Drop it in and commit it and say here's my groupieve， none of it should be a surprised。

 the goal of this is constructive feedback。Hey， you know。

 you could have done better at communicating with us or you could have done this。 You know。

 we had to go and update some shouldn't be a surprise， right。

 They should already know these sorts of things， but this is sort of a retrospective。

 When the projects done， let's evaluate how did everyone do with this group Eve doc。3s are okay。

 It is perfectly fine to be average。 right you're not losing points for being average。 Okay。

 So exceptional should be rare。 Honestly， I don't want to see you giving everyone fives。

The chance that you have four people who are all exceptional across all of these。

AreProbably pretty low right let's be honest， Okay so average is perfectly fine。

 don't feel bad if someone scores you average。 That's okay。 scoring someone poor。 that's okay， too。

 right I'm not not going to necessarily penalize them if you give them one poor。 hey。

 your time management was poor。 That's good feedback for someone to know。 right， that's okay。

 You know， if everything was poor across the board。

 then I might having to start looking at taking some points off here。 they tried。

 they sort of communicated with us。 They sort of did a couple things。 They came to one meeting。

 That's not great。 You know， that's okay。 but hopefully they will know that they've been a bad team member by that point。

😊，That makes sense。こ。So we'll do that， just commit those there。

So I'll tally those up and then what we do in two weeks， I think。We have。

Think we'll have enough room in the game lab， I might need to have like one group sit out in the hallway because of the fire code technically or just stand in the little room that's not a room inside I don't know what we'll figure it out here but I'd like to try and do it in the game lab so we can actually download my Xbox and not have to carry it because it didn't work last time I took it out of the room and I think I broke it。

Had to factory reset the thing。So we'll try and meetet in Game labb to do demos and that is going to be 630 because of the final exam slot in two weeks right so next week I'll show up or maybe be able to meet in the game labb too because we want a chance to run them on Xbox make sure they work with controllers if you don't so next week we' plan to just meet in the game labb for anyone who wants to come and work on the project we got the whole night for it。

No one knew this class was going to be I would offer recordings when you signed up for it so everyone should have Thursday nights free like if your teammate says。

 oh no， I'm busy Thursday nights tell them they're full of shit。

 No you knew you had a class Thursday night， you know。

 at the start of the semester thats that's not a good excuse like show up and help the teamwork that sort of thing so。

If we can get them done next week， I would be thrilled。

 and then you don't have to worry about it for final exam week because you folks have other lives and other things going on。

 So if not， that's okay， we do have one more week to get them polished。 That's okay。

 final exam week is crazy for me though So it is difficult for me to find time to help you with things。

 because it's final exam week and I've got all sorts of other things and exams and things I'm giving and everyone has final projects in my classes because I like projects。

 I hate tests and that's sort of my own fault selfinflicted， but。😊。

Please don't wait until the very last minute to ask for help okay I guess that's my ask there。

But than that should be fun， and then we will take a vote on the best game and the team with the best game gets an automatic A in the class。

 just as a one more incentive to make your game have a little bit of polish。

I'll just give the people in the group an A automatically because they have the best game。

And then we always get better games too because people are。

Trying a little harder if that's on the table， so we'll do that as well， and that'll just be a vote。

Generally， there's like two or three really really good ones。

 maybe there's one that really stands out， but the teams who just did adequate gainful vote for the really good ones。

 let's not everyone just votes for themselves。 people are pretty good at that voting so it goes pretty well。



![](img/9fda0a802e4f8428a14f70531caa6078_10.png)

All right， so for images， so we're going to grab our image。

 let me go and copy this over to my assets。Oh， we' got to do it this way， sorry。

 let me open up this in file Explorer。Andll open this one in file Explorer。

And we'll copy it this way。We can do it the good old fashioned Windows way。Nope。

 I wanted to put that in asset。Assets， all okay。Now we got the ball in my。

Now I have to add the assets。 I'm going to add an existing item because I dropped it in。 There we go。

 And I can go find the ball here。And then I do want to copy this to the output directory， believe。

 copy always， so there's a couple options， the copy always will just always every time I hit run。

 copy it。It's supposed to work with the copy of newer option where if you change the file。

 it should do it， I usually have better luck with copy always。

 And unless you've got like tons of megabytes of graphics。It's generally pretty quick。

 so if you're having trouble with the copy， if newer just change it to copy always and it usually works a little easier for you here。

And then to load the image when the game launches， we need to load the image here。 So we had。

 Where is that in my game code here， this was。Game page， example。うん。

There's a async task for create resources we can use。To create resources。

Let let me go put this in my other one here。don't have it And if we look at the am page。

 so the actual。example。St， did anyone get the designer to work， is it just me？

Versus just the Zmo view。I'm on 11。 that's the weirdest thing。 Okay。

 so one of the things you can do with animated control。

 you should be able to give it that option here。 So I think it would work better if I had the design mode。

But in my exam all。Here。You give it a create resources so it says， hey， when this thing loads。

 what function are you running， just like what's your update， what's your display。

 we're going to give it a create resources function method。

 Here's the name of the method here I want to call when I create resources。

So I'll post the sample code as well once we're done， but kind of grab it while we go， that's great。

Some's drop the same and say， okay， here's what you when you draw。 Here's what you do。

 and the update。 Here's what you do when you create resources。And then in my code。

 I need that create resources method。And then this one is an async task。 we did a little bit of time。

 a little bit of work with Async before we didn't spend a lot of time on it here。

' see that's inside the class。 Okay， there we go。Let's drop it down here。So I need to say， okay。

 I want to load from my assets directory。 Here's the ball Jpeg right and I can just load it as a bit mapap works out pretty well here。

 but I need to store it somewhere。 So a couple options depending on how we want to work with that here。

 I can just make a class level attribute for it。 and that's perfectly fine。

 I think that's just a bitm。 Let me go back and see what was my ball image again here。 Yeah。

 Canva bitm So we can have a class level attribute for as you want。

 or when we start refactoring this and putting it into more of a game design here。

 we can change that。 but if it's a canvas bitm about this is the ball image here。And then I can say。

 okay， let's do this inant oh await。Because it has to load but I can't really do anything until the image is fully loaded。

 that's why this happens asynchronous， it'll get kicked off。

 everything else is going to kind of happen， and then it should load relatively quick。

I don't need the demo， things here， anything like that， okay， so that will create the ball image。

So then when I'm drawing my circle， then I can either now my circle class could take an image then to draw if I wanted。

 we did。Oh， certainly we're looking at drawing here so I could give it an image。

If I wanted to hear or when I make my circle， I could give it something instead。

 I could use the image because I already have a class。

 the class already does all the the collision detection， those sorts of things。

 If I want this class to also have an image， I could do that。

 If I wanted to just completely get rid of this class here and use just the image。

 I could do that too。We got a couple options I sort of like the idea of this just drawing the picture on top of where the circle should be I think that's going to be pretty easy for me so I'll just add in a canvas bitmap property here。

publicublic。And the map。Image。Getting set。And then when we draw up caplon。Excuse me。Now。

 instead of drawing the circle， we'll just draw the image。

 so we have a draw image option and we'll give it the image。Oh， we need to tell it where though。

 sorry image， we give it draw image， here's my X， here's my Y。And then oh， the image first。

 the image。Then the X， then the Y。Capital X， sorry， capital X， capital Y。Now。

Thing that is going to catch us here。 Now if you haven't had chance to play with it， that's okay。

 with circle， we gave it a radius。 So the circle was centered on the X Y with a radius that went to the left and to the right。

 When you draw an image， if we look at what draw image does it says it will draw with the top left being here。

 So all of our calculations that say， hey， but now we can add the radius。

 we can subtract the radius don't work。Right it's all going to be based off of a certain size here。

 so we really need to now be knowing how wide this image is。

This gets some other sorts of issues here， the easy way for me to just do that is to just open it and look at it。

 I'm sure there's other ways to do it too。The image on the side me。あでビなさん。Not it。

 there was somewhere in here in the properties that you can see right here， so it's showing me。

 it's kind of hard to see， but in the I'm pointing at my screen like you can see。

In the center bottom， just above on my taskaskbar， there's like two numbers and x and O Y。

 so this is a 40 by 40 image， looks like best I can tell or 40 by 39 image。

I believe each one of these is a pixel。So it's about 40 by 40。

 I'm going to call it 40 by 40 because I'm lazy right， so this is probably a 40 by 40 image。

It's painful to do it this way it'd be nice if you do some other options when you draw images and grab images。

 you can do all sorts of manipulations too if you want， if you want to get fancy。

One common approach for dealing with images is you load a single image known as like a sprite sheet that has all of your images in a single file and when you want a particular one you say。

 hey， from that image file， grab me pixels from here to here。

 I'd like draws a rectangle and like snips it out。It's faster that way， right。

 less file IO is generally faster， let's load one thing one time and we'll just take subsets of it。

That's well and good。Our computers are fast enough I just don't care right so that's probably the right thing to do to apologize for being lazy I'm just going to use one image per and that just makes my life easier this way if we had we did the poker game if you had a single image with all of the cards on it。

 you know each card height and width， we could have done some sort of arithmetic to say hey you know if it's the nine of diamonds okay it's a diamond go down three rows。

 it's a nine go over7 that would have been nice。And that'd be pretty handy to do some basic arithmetic to get images that way for our game we probably don't have that right unless you're like。

 okay enemy level one is here， enemy level two is here enemy level three is here。

 you could do something cute like that you got lots of options here again。

We're just getting something workable， we're not necessarily the best way here， interestingly。

 one of the outcomes in the class。

![](img/9fda0a802e4f8428a14f70531caa6078_12.png)

![](img/9fda0a802e4f8428a14f70531caa6078_13.png)

We're supposed to talk about here is explaining algorithmic tradeoffs considered when choosing a particular means of animating a game sprite。

うん。Excuse me。Now we're sort of just cheating here and saying we're going to use the Win 2D library and not do any of that ourselves。

To actually animate sprites like by hand is a big pain， so if you want to quote animate your sprite。

 you can alternate between a couple different images you can have if it's like someone swimming。

 you can have them with their arms up， you can have a image with their arms here， their arms here。

 their arms here and just flip through the images really quickly。

That's one way to animate something right We don't need to work with individual lines。

 I don't have to draw the lines and do all sorts of geometric stuff to say okay。

 where should these things be we can use images So you get lots of different options here Again。

 we're sort of cheating and using the T2D library because it means we don't have to do all that sort of stuff。

 which is fun。

![](img/9fda0a802e4f8428a14f70531caa6078_15.png)

Allright， so we're going to draw the image here for the ball now again， this changes our bottom edge。

 so the bottom edge then will be y plus 40 here， the left edge is just going to be x。

 the right edge is x plus 40 and the top edge is just y。

Because we said the image is about a 40 by 40 image。 Now， this is probably pretty bad。

 I wonder how do image do。Is there a。Bounds of the bitmap in independent pixels。

 DPI as a Windows rectangle bounds dot。There we go， bound up height， top X Y。With。

One not only only height， right， height。So， height is。A double， though， that's obnoxious。

 so let's maybe cast that as an end。Here。There we go。

 so let's see if we can actually use the image itself， this will be I'll feel much better about this。

 so then the right then will be plus my image dot bound dot width。

I' not all of that as an int as well。哎。Maybe this will work and let's see。

 like that's the only change I made so far and let's see the runs。Maybe we can get an image here。O。

 create resources， do I not make the function？Funny， dude。 Did't you make it？Detain the definition。

Oh， goodness。 I put it， I put it in main page。Not my this is main page。Didn' I do that。

 create resources？What was my error？Doesn't have chemistry resources， No accessible methods。

 accepting argument first type of。Main page can be found。What did I do wrong。

 How did I screw that up？On game page， give us great resources。And here's the C resources。

One reference。Oh， okay， I'm sorry， no， I。I did not copy paste enough apologies。

I need a second function here。That actually does this thing here。Sure， so we're going to。

Track and async action。Calling our Cate resourcessource function。As an na task。It's ugly。

 it's fine I copied this online from somewhere else。

 I'm sure so this is what gets called and then it will call this function as an async action here with this fun track async thing。

All right， hopefully that'll work now， let's see。Object was set to in。Not okay， so it's null。

 so didn't load yet。ああ。O。So we want to say image。好温。If we can handle the null handling here。

 otherwise it'll just add zero。And might do it。No logic must have a。Value。那你。Senoable。Okay。

 so we want。Image。If it's no， not null colon zero， is it？What was a fun syntax for this？那's惨那's喘我自己。

Allright， so if。The image is not null。Then we'll return x plus so I image bound。的 with。As an in。

Why we have to do all sorts of cheating， that's fine， and then this one too， if image is not dull。If。

 my image。That's not。Turn this。Otherwise I can just return why because who knows what else？Try that。

 keep it loads for us here。Doesn't fall within an expected range。Oh， probably because it's null。

 okay， so if image is not null， sure。If image is not null。

 we'll just have to do a null checking everywhere， right， why not？



![](img/9fda0a802e4f8428a14f70531caa6078_17.png)

I don't have the image now。

![](img/9fda0a802e4f8428a14f70531caa6078_19.png)

Okay， so it just never loaded。That's unfortunate。And I don't need that one。So it had the X and Y。

 though， it just never got the image。Now， I as a property。I never said it。

I set ball image that's all I ever did with it here。

 so now we're going to make our circle then have that as the property。So this is our constructor。

 so when the circle is done， we'll have a circle attribute， so I can say circled up image。

Mmch equals the ball image。Let's try that， let's actually try and set the property。



![](img/9fda0a802e4f8428a14f70531caa6078_21.png)

That might be useful。Under half all that not all handling wasn't needed。 Hey， there's the ball。Okay。

 it bounced， seems like it's colliding。I really should speed this up。

Colliding seems like it's going pretty well。All right， I think we did it。She'll give with our image。

Again， it's not pretty， it's okay if you wanted to trim it off and use like a transparent one and all sorts of cool things you can make your images prettier。

Don't sweat too much about it here right but you can right can you can do all sorts of other fun things here if I didn't have dark mode on。

 you wouldn't see the white border right because it'd be on a white background。

Because I have dark mode， sure。

![](img/9fda0a802e4f8428a14f70531caa6078_23.png)

は。What do you think for loading images， do you think that'll work？

So you can load up all the images in your createate resources task， go load them all。

 set them all here， so this is 297。Ball image。Is there any。A fishing way you know of them。image。



![](img/9fda0a802e4f8428a14f70531caa6078_25.png)

Because I'm doing like directional them then you know what it's like。

 Yeah to I have your character face whatever direction we。I had I think you can rotate them though。

Bitmps create scale bitmap。This is hand。try that。That's rotate text。Rotate image in win2D。Wow。

 that's neat。嗯。Canvas rendered her oh goodness。Mattrix transform， Okay。

 looks like you can do it some sort of matrix transformation。 That sounds fun， right。嗯。Yeah。

 definitely doable， and this then could give you that animation of just rotating if you want' to do it that way。

So maybe the set， you know， you know， is facing a direction and then you should go to rotate based on that or something。

Nice。This one any better is that's the same question， shoot。



![](img/9fda0a802e4f8428a14f70531caa6078_27.png)

This one have。Now here's the Gitthub A in2D， which is nice， too。I don't think it's。Rotate。

Does we have anything in here？Oh， look at that。You can actually look at the code to see how it does it。

That's written than C++， you folks can read this， right？Well done C+ bus。

It sounds like what we want to do。Canvas virtual bitmap create a new one all right anyway。

 sorry that's a weird rabbit hole okay。

![](img/9fda0a802e4f8428a14f70531caa6078_29.png)

So we're going to do controller work and then refactor stuff to work as a game。

 so I don't have a controller handy， should we take a field trip over to the game lab。

 grab a controller or do that and then refactor it to work as a game class That sound good。All right。

 I have one umbrella， sorry。But if you walk through the UC you get a little bit less rain on you。

 we'll call that okay。马上根。All right， so let's head over there。

 we can grab the controller play with the Xbox there and get our demo working on that。



![](img/9fda0a802e4f8428a14f70531caa6078_31.png)

All right， let me stop this， I'll do another recording for the controller stuff。



![](img/9fda0a802e4f8428a14f70531caa6078_33.png)