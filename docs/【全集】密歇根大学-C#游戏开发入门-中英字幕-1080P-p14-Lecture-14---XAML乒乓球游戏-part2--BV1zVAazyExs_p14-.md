# 【全集】密歇根大学-C#游戏开发入门-中英字幕-1080P-p14-Lecture-14---XAML乒乓球游戏-part2--BV1zVAazyExs_p14-

All right， welcome to the ELB。So there's our pong demo here。Now， a couple things。

To connect to the Xbox， you have to be on the M wireless network， not the guest network。

Andm worthless。Hopefully you're already on that one because it's better anyway。 Now。

 to target the Xbox in the bottom right， it shows you an IP address。 I don't need the whole URL。

 I just need the IP address there。 So I'm going to pick on remote machine and it says what machine。

 So it's like one。 can you read me the I address， sorry。103。

 and you want this universal unencrypted protocol。So great。 So we're saying， okay， let's great。

 We'll select that one。 That's the remote machine we want to deploy to。 Now。

 the first time you deploy to it， you also need to put in the pin。

 So if with the controller on the screen there， there's an option for show visual Studio pin。

 I've already done it。 So it's gonna work for me。 But the first time you connect it one of these computers or your laptop or something to it。

 we have to put in the pin。 It just pops up and says hey I need a pin。 Yeah Yeah Yeah。

 as long as you're on the M wireless network。You have one what？今あてば。No， no。

 so IT set it up so the Xbox are on the same network that we connect to。

You just need to be on the same networks you can get to it yeah。

 so if you've got weird firewall stuff or something， it might be tricky， but。

 so homeax boxes are fine you to put it in dev mode。嗯。This isn't true anymore。

 You don't need this dev mode thing。 this doesn't even work anymore theres a。



![](img/8a4c893755b14b0e6bd2267e1a5a46ff_1.png)

Yeah。See。Hang on。呃。I had to Google it because it stopped。 Okay， so yeah， So here you go。

 So in settings， you go to console info developer settings and then。If it's not showing， do left。

Button， right button， left trigger， right trigger， just make the developer settings show in the UI。

Then you can go set it up here for Xbox one， so a couple steps to get it into this developer mode screen that you see over there that way it can turn on for you The next thing you need is you have to be logged in to an Xbox account。



![](img/8a4c893755b14b0e6bd2267e1a5a46ff_3.png)

If you have an Xbox， you probably already have one。

 it shows the accounts over on the right so but they're not logged in right now。

 so if you just go over to my account， the Ericchnakili。com， I think you can just check it。

Youre going to grab the controller， Eric。Yeah， so over on the right there。

 there's a list of test accounts。Yep， so just go down to mine and check it。

 I think it'll just work because I was on it earlier。Do you have to sign in okay， all right。

 so if you got to sign in so you got to sign in so hit the Xbox home button on the controller and I can log in。

因我在。That was your。This is my I talked my。Yeah。so I did have to log in if you've got your Xbox account you can add it with the home button I'd rather not you log in as me I had trouble with the test account it didn't really work very well。

 There is like a CIS test account but I had trouble with it so let me know but once you've done that and then you have the pin we put in the IP address now I should be able to launch on the remote machine so I say I want to run on the remote machine。

Ope， deployment of errors。Oh， it doesn't support targeting x86， right it has to be 64 bit。

 so it does change from x 86 to 64 bit mode。Put in again on remote machine， was at 141，2？2158-103。

Right and then deploy on remote machine。 it takes a little while。

 It's not the fastest thing out there。 Oh thanks for getting the door。

There's also no beverages allowed in here。You break it， you buy it。

So it'll be it deploy started for a little while， it should communicate with it if you get just a random error。

 it's probably because you're not logged in every so often you just get like failed and it doesn't tell you anything but it's because you're not logged in。

But it should go through， let's say it's thinking hard about it。Still working on。

 still trying to deploy。Come on Vis Studio， you can do it， I believe in you。Yeah。

I'm glad they decided they realized the circle is a much better loading thing than a loading bar because it just spins forever like the loading bars would just completely made up and like it would be at 90% forever like this is just much crap one second。

Oh， De succeeded。All， so I should be thinking about it here。It popped up on the Xbox screen。Oh。

 we're off screen now， though， I think we were too far with our 900 with our usable space here。嗯。

Let's see how far Oh yeah， not too far off the screen。 I'm pretty close。 So I think was。

 I think I did half of my usable space wrong here。 So let's go change that a little bit here。

So let's put that to， I'm going to move this one back to like， say don 50 or so for the left wall。

 put the right wall at maybe 800。Is there a way to change the resolution or scale of？

Scren the X displays or。So the Xbox display will always be。

 I think will always be the 200 scale of a TV right so when you looked at the main page。

Why this doesn't reload， but 1920， 1080 at 200%， so half of that， I think it's fixed。

 there might be ways to change it， I'm not aware of them and I haven't tried super hard。啊。

Essentially， that's what we get。Trying to get here。

So if can get our and this is why it's good to be able to like test on an actual Xbox。

 we can play with it and see where stuff actually shows up。There's ways to make it adaptive。

That's a lot of extra work that we don't really care to do right now。 Yeah， it's already。

 it's too tall already too。 So let me bump this up。 maybe put this at like。50 and 50。

Because I think the 500 was a little too far。Just try to find the nice borders here。See。All right。

 do we see the bottom of the rectangles or now not quite all right， we're still a little too tall。

 All right， so maybe maybe we'll do like 450 for the height。At 450 for the height。

Because we got to leave room for the paddles。Still， goodness， okay？do 400。400， it should be like。

Hello。Half a 960。That's only。没有。48 okay， yeah， so if we're starting at 50， go down 400。

 hopefully be close enough， let's see。So once you've deployed once。

 it's a little faster right there's not too much that's changing behind the scenes for thankfully。

 hey okay， so we see the bottom cool， all right， so now let's look at。

What I want to do then to make these things essentially like。A little easier to draw。

 So what I can do is I'm going to add。An interface， I want a drawable interface or eye drawawable。

So with an eye drawable interface， if our classes implement this， they'll have a method。

 so we want a void draw given a drawing session， a canvasva drawing session。30。It's called this。

 So if we implement eye drawawable， we will have a function called draw or a method called draw。

 so rectangle then can implement eye drawable。And then we already have our drop method here。

 what that lets us do in our game essentially now I can have a collection。

 I can have a list of eye drawables。Drwls， sure draws。

And then I can put all these things in my drawable list here， so drawables。Not add the left wall。

And drawawbbles add the right wall。And then when I want to draw things， I'll just go through my list。

 So for of our。drawraw drawbble。In ds。In。For each， sorry for each syntax is always different than each one。

Draw aable dot because it's the interface， right， I only get methods defined in the interface。

 which the only one I care about is draw So I can draw given my art drawing session。

So anything that I want to have drawn here， I just throw in my collection of draws。

So I could have my rectangle class， I can have my circle class， I can have a brick class。

 I can have any other classes I want to make in my game， anything that should be able to draw itself。

 those gummy worms。Those are amazing， I just noticed sorry。That's so cool。

 we'll be able to draw with this draw function， so I don't need to track them separately and I don't need to like it。

I've not saved a whole lot of code， but now anything else I want to add or if I wanted to like， hey。

 I'm going to generate a bunch of bricks I'm going to randomly throw things in here。

 I want to throw in power ups I throw in bullets or whatever I want to do。

 I just throw in my jaws and now will draw it on the screen because it has defined how we want to draw。

So I can add more classes then， like think we're going to do our paddle， right？

Or panelals essentially a rectangles， we probably don't need that one， but how about the circle？

I think we're going to do this once we're going to have an int for our public in。X。Get them set。

And the public hint why get and set。And then probably just a radius， right。

 because if this is a circle， I don't need a radius for x and a radius for y。 super easy then。

 so this we can say implements strawawbble。And it says， no， you don't and they say， yes。

 please implement it。And then we can draw so session。Okayness。Session draw circle。Oh， they circle。

 I thought we had a lips here， draw a circle， there we go。Given the x， given the Y。You're the radius。

And then we need a color too， right， so a color。Like color， color。And then the color。

Of capitalap R radius。So you capital see color， I guess it should， if it's a public property。So。Cool。

 so let if circled this drawable， it draws itself。So I can make my circle then instead of having X Y and all those things here。

 you just make a circle。Circle， circle。Circle equals a new circle。Given。X is let we say 200。

Y was 200。 and then the radius was 20。And the color was colors that white。Weheat。

 there's a wheat color。 That's cool。I can't spell my goodness。

 trying to type too fast here right and now I don't need circles separately anymore。

 I can just add that to my draws。And the circle。Wine is it add it twice？

Sometimes the type ahead is not the smartest now you can get rid of that line of code。

s super exciting to delete code。When we run it， I should be able to have all of my objects drawn。

 then oh my update logic， nope， I forgot。My x and y variables don't exist in our rate circle dot x and circle dot radius。

Circle dot x。Did it really work， it shouldn't have worked？Oh maybe I didn't delete the variables。

 I probably didn't delete the variables out， okay， anyway， just stop， just stop， come back here。

Circle dot radius， circled dot。Radius， circle dot， radius， x。

 and now it's circle dot x plus plus and circle dot x minus minus just now we're using the attributes of these classes of these instances here。

And hopefully now my ball moves left and right and hits the walls。Oh， troubles is no。Oh， I never wow。

Draaws with a new list of dbble。There we go， so I don't want to have a null collection that might make things a little bit nicer here。

Is that it then， maybe that was it？I can do it should I just do it my computer。

 it's not super exciting to see in the Xbox anymore， is it？Hey， hey， all right。

 so we got a circle cool， we got the walls， hopefully it still bounces。

 let's just make sure it bounces real quick。Wejo students in that spot。Yeah， yeah。

's it's in cursor mode， there's a thing we can do to get rid of the cursor here。そ。Co。Yeah。

 and what is there's a we do here in one of these。It's in the app Z， I think。Okay' see us。Yeah。

 so requires pointer mode is when requested。So Xbox will not request a pointer。

Because you don't usually use a pointer to like go around on the screen and click things so you can add this into your appaml line here。

 So in my。Appam will sees here。 you just throw this line in。In your app here。

And maybe I'll add a note here。Disable pointer。F。All right， so let's try that。

Turn off that annoying pointer。Hey， the pointer is gone sweet now the funny thing， if you hit B。

 if you don't bind the B button of this， like kill the app。

Unless you tell it to do something otherwise， so the default behavior on Xbox is B kills。

I don't know why but sure that's what it does so later when we get to using the controller make sure you've set B to do something otherwise when you press it by mistake it just closes your app and you have to redeploy it takes while again。

そそす所。Yeah， we want so that was one of the things with the couple of requirements we had but you need a couple pages。

 that's the last bit here for the final project you need essentially the menu page。



![](img/8a4c893755b14b0e6bd2267e1a5a46ff_5.png)

Then you have directions and you have credits and then the game itself。

 so that's like four pages there at least。Depending on what you want to do with your game。

 you can make different pages for different levels or you can make it all be on the same one however you want to go about it's fun that's Google So built。

啊。不是。Like the original 2Ds Eldas screen it was another name for it。

 but essentially they built something like that and there's like a ghost you had to run away from and you could pick up a sword and fight things and it' like this is really cool。

 but that used multiple pages。Yeah， that's right， so on the Xbox。

 I mean the recording will be dull for a while here， but over in the Xbox you can run them。でブす。

Its basically。不完。We grab this， it's be fun， right。

![](img/8a4c893755b14b0e6bd2267e1a5a46ff_7.png)

で婚。

![](img/8a4c893755b14b0e6bd2267e1a5a46ff_9.png)

嗯。😀へへ。😊，IThink I might just like throw it on the marked screen here。Let'sSee， where's the monitor。

You can sort of see it all right， that's about as good as it's going to get。So heres somes。然。

If you get head role people。这是算。Details， right？I don't actually know what all people are。

 I don't remember by the name。Oh asteroids， but this was a good one。ろ。the trigger。for sure。

I should go back to the menu how to play。X button。 Oh， X。 Okay， that's a weird。

How much the question to being。对对对对。So similar idea just so that was that one。What's my God。

On to the right， it's like oh' no stop。See what this works。Yeah。

 depending out how fast you make the thing really hard to control。Here go。OhWellow。あいか。sound effects。

They do， the ways they do sounds， I don't know if the volumes down low or they just don't have them。

みすみ。Theres just some sort of。So it's the same way so with images， just like images。

 you have to load them asynchronously， but once they're loaded， you can go and play them。

Someone had some cool sound the three one it was， some of them had some cool sounds。

I don't know if the volume is just low one。I don't know what this one is。All right。

 this is maybe just a demo。They might have been on this one， the other textbox had more。那我们说俾啲。

And that was sort of the idea with that one all right。He。These wheels are so nice。

IFor my home office， I'm in the basement， I got the cement floors。

 but I just replaced my office chairs with the roller blade wheels and I feel like I can just glide everywhere it's so amazing with the roller blade style wheels。

Bly，I'm sorry。Oh geez， we broke the Xbox。Like you didn't even start。对呀。中。あと。

One working Xbox has been。I guess I only got to reboot I never actually deployed anything on that one。

All right， so we're working on then now that've got all these things that draw。

 how do we add in our paddles and see if more things collide？Turns out we could use an interface。

Right， why not， so let's have an interface for I collidable。Collideable， collidable。

 that's probably close， I don't know how to spell these things so。Call that close no。

There's probably better ways to do this again， I'm not entirely sure what's the best way to do this here。

 but essentially we want to check。As we're moving in a direction。

 we're just going to do a basic bounce。 so if we were going to the right and we hit something with our right side。

 we'll now go to the left。If you're going to the left and you hit something on the left side。

 you're going to bounce to the right。You can check both directions and just say， hey。

 did these two things intersect， but then like flipping the directions also gets tricky。So I think。

Probably the easy way for us to do it is just check for an intersection。Like does my grid。

 essentially my XY coordinates intersect with your XY coordinates or did they touch at least here。

 so we want to check for some sort of intersection。So if you are collidable。

 you should be able to tell if something else collides with you。If it has these attributes， right。

 So we need to know what our attributes are。For these collables， right， So maybe we'll have a in for。

Our left edge。X。I don't know left edgex， right？As a now we can't have。

I guess technically you have properties， we'll call this the get left edge maybe。

And in for get right edge X and in for gi bottom edge Y。And for。Top edge。

Why so you can get all these different values out right so if you're going to be collable you need to tell me what your bounds are essentially this doesn't work super well with circles and we're just going to punt on that and we're just going use some straight shapes because otherwise math gets hard with things。

 you can figure it out here， but like with curves and things that gets tricky。

So if you're going to be collable， you have to determine what your bounds are。

 and then you should be able to collide or determine did you collide with another object。

 so some sort of boolean of did we collide。Did collide。Allide。With another eye colllidable。😡，Other。

 right。No not eye collection， eye collidable。So if one collable and given another colllable。

 we should see， did they collide， did their sections intersect？

That's what causes a col if there's some sort of overlap or touch on their bottoms。Right。

So if we want rectangles to be collable， we can implement the colllal interface。And it says， no。

 we don't implement that， okay， so let's implement the interface。

So to get the left edge is return R x。Our right edge， then will be our。X plus the width。

get our bottom edge for the y， that's the return y plus the height。And to get the top edge of the Y。

 let's return。Why。So now I know the four corners of my object， with these things。

Right from the top and the bottom and the left and the right。

 if you got to draw a box essentially for this one， and I'm going to draw another box。

 I'm going to see， did these two boxes intersect。

![](img/8a4c893755b14b0e6bd2267e1a5a46ff_11.png)

Right。And really， we can just ask the chatbot here。Determinine。Yes。Two rectangles。Inect。

C sharpp code， given the， I don't know what the four corners。A beach object。

It's probably going to give us an answer， we'll see if it works。

 and then this should tell me if I've collided with that out here if there's any intersection。

Hopefully I phrased it the right way。I thought it was just going to tell me you could implement the rest you look at this here。

Interesting， okay。If the left。Is to the right of the other。I feel like that's not correct， though。Oh。

 okay， here we go left right， top bottom。Is it to the right？Is it below， is it above。

 and if it's not any of those， they must intersect？嗯。A separating access theorem。

 that sounds like fun。So you're giant， see if it works。tra。



![](img/8a4c893755b14b0e6bd2267e1a5a46ff_13.png)

Let's see， so this is our did co， let's steal this for a second here。So。Without R1 and R2。

're going to have our own x and Y， essentially。So let's steal this。 Put it in here。

And then so R1 is going to be us， so this will be our left， so this is our left， get left edge X。

And then the right is the other dot get right edge X。Right， and then。R1 is us。 R2 is them。

 so that's other。I get left edge X。And this will be our right edge so get。Right edge X。

And then our top here is our Gi top edge。And their bottom is the other dot。Get发。H。

And then our bottom is just get bottom edge， bottom edge。Versus their top as other do get top。好。

If those aren't true， we didn't collide。So if our left edge is。Greater than their right edge。

 We can't。Be there。Right。So our left edge and their right edge。

 because we're further along in the side this way， right with our left edge and their right edge。

 so we haven't hit those edges， we expect those to hit first。



![](img/8a4c893755b14b0e6bd2267e1a5a46ff_15.png)

Okay。Let's try it， so we got a cir source here too， right， what we do here。



![](img/8a4c893755b14b0e6bd2267e1a5a46ff_17.png)

GPT。全PPT。Essentially， that one。So that to determine if we collid it or not。中。

In my list of objects now， right， I really just sort of want。A bunch of objects here。

 and I want to be able to loop through。 So this is in the draw Now in the update。

 I need to find out if they collided here。Now， essentially。

I can go through all of my draws and see if they also implement collible at this point。Right。

So I can say for each dable and ds。Before I try and draw， I can say if my。

What do I want to do for castant trouble？And we want to cast it first， so we have a。I collidible。乖的不。

Equals and we'll get normal as I colllable， so we can cast it as I colllable and if my collidable is not null。

If know， let's see if we collided。Now， really， the only thing we're checking here is going to be the ball right did the ball hit something else at this point because that's the thing that's moving if we have multiple things that are moving around。

 we could check other things to see if they collided with something in here at some point。Right。

 but if it's not known if it is collidable， then we'll check and see， did our circle hit it。

 So our circle then should probably also implement i colllidable。

Great to see if this collided with something else。Our circle did。So let's implement the interface。

So R。嗯。Oh my goodness， bottom edge Y。T my mouse。 Mouse is freaking out。Bottom edge Y。

 so that'll be our。Y plus the radius our left edge should be x minus the radius。And again。

 we're just pretending we're a perfect rectangle and ignoring the circles here because this is hard。

 right， is that okay？All right， cool， this will be R x plus the radius。Overturn， sorry。

And then get the top edge is returned。Y minus the radius of the our top edge。

So then if we collided with another collidable， it's the exact same logic。

This eyecolllidable that we did in rectangle。不水。あ。We're going go into the circle here。

Tappping from rectangle。FromGBT2。Sure。Just try to be good about highlight my source here to see if we collided。

So then I can check to see if my ball collided with one of these things， so if the circle。

Did collide with the collidible。I want bounce。So we'll essentially we can just flip it here。

 we'll say I circle my moving right。Equals。Not moving right。If it wasn't moving be， right？

Stop moving right if it wasn't moving right， start moving right if you cl know， again。

 this isn't fixing up and down， this is only the left and right at the moment。

But we'll see how all this works for us here oh I did it on an Xbox again。

 I should just do it on my computer。I can't stop until it's done thinking there's like literally no way to cancel。

Control C does it no， control C doesn't even cancel it。Hit the be button。We're thinking here。

 all right， stop。Okay， here we go， back our local machine。



![](img/8a4c893755b14b0e6bd2267e1a5a46ff_19.png)

Oh。It's wiggly， something's not right here。 It's going back and forth， back and forth back and forth。

 let's see。

![](img/8a4c893755b14b0e6bd2267e1a5a46ff_21.png)

嗯。Oh， yeah， yeah。 okay。 so we don't want to see if ball hits itself and we don't need the other logic in here。

 right， Okay， thank you， Yes， we don't want ball to hit itself。So this is if。

Circle does not equal the collidible。And。It collided， I guess。I， this seems a little silly but。

So we're not checking our do we not collide with ourselvesself。Let try that。



![](img/8a4c893755b14b0e6bd2267e1a5a46ff_23.png)

Hey hey， thank you。Good catch。We'll see if it bounces。It worked， I'm like super excited。

 usually doesn't work the first time。

![](img/8a4c893755b14b0e6bd2267e1a5a46ff_25.png)

I bounced， all right， so we have bouncing now again， this is only checking left and right。

So if I hit anything， I'll just change my direction， which you might not necessarily want。

So like if we're bouncing off the pedal at the top and I'm going to the right。

If you just change that， you're going the other direction again now。Right。

Just because we have collided here is not really the best check of that necessarily。Right。

So when we add the panel， so if I add some panelddles in here then for rectangles。

 let's add our panel。So we'll add a rectangle for panel。A rectangle。Can you go for top panel。

Ire there two Ds in panel？Thank you。So my top paddle then will equal a new rectangle。

And we're going to have our x is what probably right at。

A little less than 50 right because we want to have our x plus the height B at 50 for to be the top of the wall。

 so maybe we'll say 40。And then our y， well maybe we'll start at I don't know。

200 or something will set a height of。10， we'll set a width of。50 to start。

And then our colors will set it in white。And we'll add that to our draws。Let'll add our panel。

So we have this one going here。 And now if we just want to cheat and make this one always be where it's supposed to be。

 we can just start changing that paddle。 So we'll say， hey， my paddle， the top paddle。t x。

 let's just change it to our circle dot x。It'll just automatically follow the circle。

But really we want like the center of it right this is the left edge is I guess the left edge following the center of the circle should work out pretty nice。

As this is the centre of the circle。 I'll probably be pretty close。

 So we should now have a paddle because we added it drawwall。 It should draw itself。

 and we're updating it， Oh。Nope， what did I do is I my why wrong？Why for the paddle。Yeah， no， okay。

 the Y was wrong， I wanted this one at 40。This one of like 200。Sorry。

 my why was was where I want at the top， You guys will let me do dumb thingshu。

So this all be at the top right so 40 plus the 10 should put the bottom edge of the paddle right at where the walls are essentially。



![](img/8a4c893755b14b0e6bd2267e1a5a46ff_27.png)

And it looks like it's following， so the left edge is following the center of the ball。 yet。

 it's not exactly what we want。 probably want the center of the paddle to follow the center of the ball。



![](img/8a4c893755b14b0e6bd2267e1a5a46ff_29.png)

But we're following right， we're getting close， so we want。The top pedal X。To be。

What is it our width？嗯。Linus half of the width， maybe。Top pal。不。Dvided by two。So回。Is that a question。

 sir？Right， so this should center us， I think then right。

 should take our width to divide by2 and offset。Hopefully be close。Yeah。

 that looks a little better right now， we're kind of center。 That's still a pretty short paddle。

 Maybe we want to make this one a little wider， So we make our paddle a little wider。Say a width of。

 I don't know， 80。It's probably me a little nicer。

![](img/8a4c893755b14b0e6bd2267e1a5a46ff_31.png)

Okay， that looks a little bit nicer for a paddle。Yeah， this one just follows the ball left。

 and it seems to be the computer's paddle， you can't beat the computer at some point。

Andless we cheat。Now we're still we're going further than the wall so we can fix that too with some logic as we go。

 but now we need the ball to go up and down。

![](img/8a4c893755b14b0e6bd2267e1a5a46ff_33.png)

To try and catch it， or we do the bottom panel， let's do the bottom panel。

Let's add another panel here。The bottom panel， rectangle。OurBotom panel。

And we'll make a bottom panel。Now we want this， okay， so the Y has to be。The bottom of the wall。

 So the wall is 50 plus 400。 so it should be 450。For the why？This is the bottom panel。

So we want this to be 450 for the y height of 10 with the 80 color white。

 and we'll add that to the draws add the bottom paddle。Alright， now I need to add some key handling。

 though。 So I can actually move this thing left and right。

 So I want some sort of event handling here。 I'm just going to go steal what I did here because I don't remember how I did it before。

 So in our zel， we have。Did I do in here？Com。Okay， so we just add a key down event so when a key is pressed。

Let's steal this here。Where is it even referenced？What reference。No we did add it， okay。

 so the key down， oh I think I probably did that in a design view， Okay。

 so in design view you can add these event handlers， our design view is broken right now。

We should try on one of the other machines or see if it works for one of you guys at some point。

 see if that works， but so for now we'll just add those in here。So hey， if you press the left key。

Then we need to figure out what we do with this。And I've got speeds。

 we won't worry about those right now， so if you press left and if you press right。

We want to do something here。うん。You sort of， if you just press the key and let go and you move over one pixel。

 you're going to be really annoyed to be like。To move over a bunch of pixels right so one of the things I had in here was this idea that the paddle was moving。

So if you press the left up until you let go of the key。

 so there's two different keys you can do on key down， you can do on key up。Right。

So if we bind on key down。To do something and then I key。Up to to do the other thing。

 so we so we'll have some values here again， I moved them into a class leader we'll do that a little bit。

 and this is time for now， so we'll have a boing user paddle。Going right or something。 I don't know。

 And then a。あ。User panel。These are。Hello。Now this one just can't be a true or false。Because。

If you're not going right， doesn't mean you want to be going left。

Sometimes you want your paddle to stay where it is。Right so you could be stationary。

 you can be going left， it could be going right， so I'm going to use two different values here as we go and' to set both of those to false to start so our user panel。

It's false。One user paddle。Its false。And then on key down， then I'll say， hey， let's say， okay。

 you press the left key， let's take my user pa going left and set that one to true。Ongoing right。

 we'll take the user pa going right and set that one to true。

Then when the key comes up and you let go over the key， I'm going to undo that。

So when you go over the left key， when I will say， hey， that's false。嗯。过。

And when you let go the right key， you'll stop going to the right。Does that part make sense？

That way I can hold the key down to go to the left instead of press press。

 press press press press press press press， so then when I update then I just need to move my paddles so if the user pa going left。

We'll take the bottom panel。Dot x minus minus。If we're not going left， check if we're going right。

Take the bottom panel X++。Otherwise， don't do anything with it。So if this is true。

 so those variables will be set when the key is held down。And be changed when I let go essentially。

 so they should let me move the paddle left and right now with some keys Oh I got to add the keys events that are not referenced yet sorry。

Goodness， so in my app， Sam is in my app Sam。 Sorry， where do I have this in here， This was in。やだ。Oh。

 okay， I just added it myself， I guess， sure， we can do that。So in our constructor。

 then for our main page， we'll go and set these up here。To bind these events。

 I guess we didn't do it in the design view， sorry。

So we're saying like these are these event handlers who are registering。Just function with it。

AndThis is some of the advanced stuff that was fun that we skipped， you watched the videos up。

 of course， right， everyone did that。Smi and no， okay， thank you so we can say， hey。

 here's the function I want to run here， right here's the delegate essentially。



![](img/8a4c893755b14b0e6bd2267e1a5a46ff_35.png)

So now that my button should actually do something。Left。And right。Now it's a little slow。

Because I'm only going like one pixel at a time， every tick essentially。

 so I'm probably moving 60 pickles。PicksPixels a second and again there's no checks to make sure I'm not going out of bound either。

 so we got to add some out of bound checks。

![](img/8a4c893755b14b0e6bd2267e1a5a46ff_37.png)

No。Adding the collide thing is not super useful here and they don't actually collide based on where we put them。

 right， because we put it right at that edge。So if we want to make it collable。

 we just need to move it up a pixel maybe， or because this is checking specifically if we are greater than or it doesn't check for equal to。

So this doesn't check for touching， it checks for actual overlap here。

 so I could either move them and check for collisions。Which might be probably the easier way。

 or I could cheat and just check the X and Y's against the walls。

I like the idea of them sort of being using the logic though， right so if we want to use the logic。

 I need to just move them up a pixel。that is that silly。

 I should able to take my top pa y up by one pixel so it will collide with this plus the height right I'll hit 51 in my bottom paddle down one pixel0 or up a pixel right to 49。

So that。449 hits the bottom of 450。Where that one is。RightFor the bottoms of it， I think。

So then if there's a collision， then I shouldn't be able to go left。

so as I'm checking for collidables here， I need to check if my panel is colliding with anything that's collable and they can not go or maybe just check if it's hitting the left leg。

So before I take the x minus minus， I want to say if my。Bottom pa dot did collide with the left wall。

Really， or if it did not collide with the left wall， then I can take。X minus minus。

Because if we did climb with the left wall， don't keep moving。

Don't keep going left right so I can still use the did collide because they are colliding here。

 and I don't need to manually check my x's and my Ys myself here。 we' do the same thing for this now。

Did climb with the right wall。Right wall。If it did not cl with the right wall。

 we can keep going to the right。

![](img/8a4c893755b14b0e6bd2267e1a5a46ff_39.png)

So it should stop me from going left and right as I go here。So I keep going left。

And it hits it collide。 so it stopped。 No notice there's like ever so slightly an overlap， right。

 I don't know if you can notice that it's real small there。 sorry， if I go to the right。

 Oh my goodness all the way to the right。All the way to the right， we should speed this up a little。

We collide and we stop， so I'm holding down the right knee and it's not letting me。

So far that's working pretty well。

![](img/8a4c893755b14b0e6bd2267e1a5a46ff_41.png)

Right， so now we need the ball to move up and down。

Now we should see if the ball can hit the paddles essentially。

 so we need a going up or going down right。Maybe should this be ball moving right， let's say。

All moving。No， good。哦。Moving right。 Okay， it's true。 And then how about ball。Moving down。

So if the ball's moving down， let's start going down。Where is it here so if the ball？All moving down。

 nope。哦，路兵。Did not make that a variable， I didn't make it a variable。All going down。Moving down。Okay。

 there you go。If the ball is moving down。That means by。Circle Y should be going up at that otherwise。

 the circle Y should be going down。Because down is increasing your y value with the 00 being in the top left。



![](img/8a4c893755b14b0e6bd2267e1a5a46ff_43.png)

s what that does。Hey。Oh， I didn't catch it in time。嗯。It is，'s yeah， that's gone bye。Try that again。

Move， move， let's catch it， let's catch it。That was a little weird， not what we expected。



![](img/8a4c893755b14b0e6bd2267e1a5a46ff_45.png)

嗯。Well， we never had it change up and down， right， We only had it change the left and right。

 So it collided and went， and then it got really confused。

 So we need to check to see now if we collide， we also need to change our up and down direction。

 But now every time you have a wall， you don't want to change up and down。 If you have a panel。

 you want to change your up and down。 If you have a wall， you want to change your left and right。

This can be a little silly at this point， right？嗯。二つのこ。Well， so like if you hit。

 you only want to change your vertical。So like if you're traveling this way and you hit the paedddle。

 you probably keep traveling that way， though， right like you bounce off。

 otherwise you're just going to come back the exact way you came。

So if we just flip that if you say ball moving down。It not moving down。

 we'll just go back and forth forever。

![](img/8a4c893755b14b0e6bd2267e1a5a46ff_47.png)

Go'll catch it here。And it's just going to reverse its direction。Back that way。

So I think we need to be a little smarter about which one it's hitting。If that even hit。

 I don't know if it did or not， I can leave my paddle here right and it's going to collide。

 we just go back and forth forever。So at some point we need to differentiate between the left and right。

 okay， so it hit the left wall is what it was there。



![](img/8a4c893755b14b0e6bd2267e1a5a46ff_49.png)

It's not the most interesting p game yet。So。Not quite as easy to just say to decline with anything。

We need to differentiate between which ones we're hitting， which directions we're hitting。

So our did collide doesn't。Really worked the way we wanted to right。Determiness if it collides。

 but we really what want to know is did I hit a left boundary or right boundary to know if I should change my left and right or did I hit an up or down boundary to change my y value？

RightWhi which way I'm moving So we can add those in， right。

 We can change the how we want to be collable。 did collide is fine。 But then we add a boolean。

Did collide I don't horizontally or X。Given an eye collidable other and they Booleing did collide Y。

Given the other so we can check them specifically。To see which one's which or。Or we can add them in。

 Or Maybe we want to track them separately， right， So maybe we only care about。没异议。

We can change this here， so maybe we have a list of collidables then that we check for up and down。

 we have a list of colllables we check for left and right。I colidable here for。upp and down。

Up and down collables。I mean we have a list of those we check for left and right。

I'm not saying any of this is fantastic， this is a little bit embarrassing color。

 we're working through some examples here as we go。

So then I don't need to see just does it cl with anything or I could。

 or now I can check to see specifically， is it going to clide with just these ones that I care about rather than checking every single thing out there。

 which is a little bit nice。So now I can have my colllables then。So I got to make those as new lists。

 right， so my left and right collables。Eistic lidables am I up and down。Quliables， newistic libables。

 okay。So then I can set those ones after I make them all here， so they're all dable。

 but then my left and right collables， I want to add the left wall and the right wall。

My left and right collibles。When I had the right wall。And then my up and down collibles。

And down collables， I want to add。The panel。Top pa and bottom paneled。喂。てて。

So not I can check them separately， but I don't need to check everything here。

 which actually is a little bit nice in my update here。

 I'm just going to check the other ones so for each。Are collable。In the up and down clivables。

If the circled up。Get collide with the collable。Because these are my up and downs。

 I want to change my up and down， so I'm moving。Down equals not moving down。

Because I collided on something up and down， I should change that one。

 and I'll do the same for my left and right。Left and right collidables， if we collided。

 let's set my ball moving right to the knot ball ball moving right。Excuse me。



![](img/8a4c893755b14b0e6bd2267e1a5a46ff_51.png)

Oh， come on， catch it， catch it， catch it。So now bounced， right， it only changed by that direction。

Hey， it bounced off that one， right， it bounced the left and then it bounced it down， which is nice。

좋？We're getting there。Now it's not super interesting。

 maybe it'd be nicer if we changed like the speed of the X or the y。

 probably the X change right based on where it hit on the paedal， so if you hit further on the edge。

 it speeds up or slows down or you can do all sorts of other fun things with it。Yeah， as yeah。

There's all sorts of crazy things you can start adding here with making this more interesting than this。



![](img/8a4c893755b14b0e6bd2267e1a5a46ff_53.png)

Essentially we're colliding now， which is nice。So that seemed to be successful。嗯。

What else do we want to do here So oh we got after eight now shoot we're running out of time。

 but that's right with so we've got next week to talk more about graphics using images and things we'll have to load them asynchronously right you don't need fancy graphics now you can just have circles you can replace them later with graphics when we go those sort of things that we start building this out incrementally a little bit by little bit by little bit and then last little bit I wanted to talk about was game programming the idea of putting it all together in a game class so that it works a little bit nicer here so building it out as a game itself like so the other example I had here like I have a pong class and then all you do is draw the game so p has a method for draw it does all that pong has a method for update it does all of that so the class itself manages all these things for me essentially if I start putting them designing in this way。



![](img/8a4c893755b14b0e6bd2267e1a5a46ff_55.png)

![](img/8a4c893755b14b0e6bd2267e1a5a46ff_56.png)

You don't have to， but it's kind of a nice way to group it all together and separate it so that sort of this idea。

 right the UI， all it needs to do is call the game class and say， hey， I pushed a button。

And the game class gets to respond to that right so again trying to separate those concerns as we go。

That sort of idea， that makes sense。

![](img/8a4c893755b14b0e6bd2267e1a5a46ff_58.png)

All right， cool， let me push what I have here again。

 please don't laugh at my terrible demos just for fun here， 297。So here's Samal Pong started。s。

 the last thing we need to do is game over， that's right。

We cant even do that tomorrow next week right so figure out if we went out of bounds if we got a point if we' got to keep score we're going to send it back to a menu page or we'll figure out the page navigation later too as well right starting to get a little late。

So by the start of next week， hopefully you've got a team。

 your team has pitched me an idea and I said， yeah， that sounds like a great thing to do。

 probably an Atari style game。And if you want to be more creative， go for it。

You don't want to aim for anything crazy because you won't reach it you know you can be as fun as you want。

 And if you need to cutback features later you can that's fine here。

 but you know just simple 2D game should work out pretty well for us and we've got four weeks to work on it essentially if you get it done by 418。

 you have nothing else to worry about for finals week you can actually focus on your other finals where you have actual exams instead of just get to play a game and demo for people so if you can get it done early great if not that's okay。

 you've got more time if you need it we don't meet till 630 that night the way they do their final exam slots。

 So I think we can pack most people in this room we'll figure out what the capacity actually is it's like six per pod we got four po or six pods it's 36 it's close to everyone in the class so we'll be pretty we might need to keep like one team out in the hallway for something for a little while。

But should be pretty good questions， thoughts， concerns。Awesome。

 it's been fun and I will see you next week if you take the lab safety quiz， send me your PDF。

 I can get you access to the game lab Oh we locked them out， sorry。



![](img/8a4c893755b14b0e6bd2267e1a5a46ff_60.png)

![](img/8a4c893755b14b0e6bd2267e1a5a46ff_61.png)