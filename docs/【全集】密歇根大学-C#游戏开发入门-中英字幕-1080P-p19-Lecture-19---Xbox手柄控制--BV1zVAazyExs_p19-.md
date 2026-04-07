# 【全集】密歇根大学-C#游戏开发入门-中英字幕-1080P-p19-Lecture-19---Xbox手柄控制--BV1zVAazyExs_p19-

All right， so we're back in the game labb， I've got the controller while you're into my computer should work well。

 I hope I'll see if we go。 so when we're dealing with the controller。

 we're not dealing with this key up key down mapping。



![](img/1b428c9e7365adeff30e8a35830691c6_1.png)

We're not saying hey， whenever they push a button， whenever something happens。

 we want to trigger a response， so what we're going to do is in our loop here， when we update。

 we're going to see what is the controller doing。And then we can go affect our game based on what the controller is doing at that tick and remember this is about 60 times a second or so for this update function。

You probably aren't going to do anything crazy where it would ever get slower。

 but there's a chance it might not be 60 times a second exactly right。

 this is going to be limited by how fast we can process things。That that all work。

 so let me go steal my controller piece here。U。This is。I have that。

 I don't remember where I put it now， let's see。In my game update， did I put that in there。

 let's see。Goodness。s my pg glass here。There we go。 So we have a。I put it all one file that's bad。

 I'm going to do that。So there's just a gamepa class。Then we use and we can say， hey。

 how many of them are there right for multiplayer mode。

 you probably have more than one depending how many you want to connect here。

 So we're going to look and see what happens with this game pads。

 I'm just going to steal all of this code essentially let's bring it over to Zel Hongong。

 So in update then。That's the ball， this is the paddle here。So somewhere around you。

 we'll just do it at the end here， we'll throw it in at the bottom and say， okay。

 if there's a game pad。I want to do something with it right if I detect any that are connected here。

 So I'm going to say， okay， let me grab that controller now I only need this here。 I didn't need it。

 I don't need it as a class level variable， so that's okay so I can add this in as a game pad。

For my controller， is that not right？No gamepad。Game pan。It should be the type of the game pad， Oh。

 that's not lowercase B， sorry。So I got my controller， and then now what I can do is I can move。

Based on what the left thumbstick X。Is doing。Now I also set it up and you can move the why。

 you probably don't want to do that， but the way I could like move the paddle up and down for fun。

We're probably again not going to use the Y code over here right now。

 so just can to leave that commented out here。But that's my players's paddle。

 So I'm going to move the， that's the bottom paddle is the player here。

 And I had a better name for it。 So be my bottom paddle。

t X and we're going to increase it by the reading of the thumbstick so the thumb stickick reading here if you just hover over the help tax。

 I don't know how you can see that， it's going to be between negative one and positive1。

So negative one being it's all the way left， positive one meaning it's all the way right。

 so it's actually really easy for me to just add that to whatever the x value is。

We'll just go as far left as you want to go as far right as you want to go again。

 we don't have any bound checking yet。 we should probably do that right to make sure that whether or not we collided with the wall we should go you know we could add more of that here。

 We had to do that for the keyboard input so we can need to do a similar thing for bounce checking so maybe it makes more sense to see hey。

 if it collided， let's just change their X rather than just。

Not doing that I can just set their x to a particular value so it can't get further than this if I want。

I think。Maybe we'll just pull these out when we get to it， so we'll leave it for now。

 and then I don't need the obstacle， but you can say， okay， to see what buttons are being pushed。

You use the controller reading， which is the git current reading from the controller and you go to the buttons collection and you ask it if it has a flag set and this uses an Eum of here's all the different buttons。

 So individually you can say， hey， is the A button being pushed， Is the B button being pushed。

 Is the X button being pushed， I the Y is the trigger button being pushed。

 I this And you know every button that's on the controller here is' got the Eum for So our gamepad。

Buttons dot， right？And you can say， hey， is the deepad being down these sort of things。

 the shoulders， so any of those being pushed here， we can check on you're using the air flags and see。

 okay， if they pushed this button now I want to do something with it here。

SoIn this case I threw a random of bricks， but you guys are doing brick breakers。

 so I didn't want to do all that demo code for brick breaker。

 but you could go and read a reading here。 I'll just leave that comment out here for how you would check to see if a buttons being pushed essentially here so that should be all I need now So if you're doing multiplayer mode we'd want not just the first game pad right is this is a quick little link to give me the first one out of the list here。

 you need first and second or index 0 index one those sort get the different readings we're starting low with the demo right there's work for you folks to do for fun。

That's what we call it right when I only give you a little bit and say。

 go figure out the rest yourself， that's fun。Yeah， okay。



![](img/1b428c9e7365adeff30e8a35830691c6_3.png)

So let's see if what works， let me give it a run。Now a couple controllers occasionally。

 hey look at that， moving the joystick， have a little bit of drift。

 depending on how old your controller is and if it's been beaten up or not。

 it might be like permanently just ever so slightly to the left。

So just be a little bit cautious on that and you could check and say like， hey。

 if it's more than like 0。01 then I'm okay to do something with it so like a fraction little bit of drift isn't this。

Like it's not always gonna to be drag to left that the Nintendo switch controllers do that。

 the Jocons right they have that drift issue So I think the Xbox controls are a little sturdier than the switch ones。

 but occasionally you'll get that drift and we can just compensate for in code right You probably don't ever want to move just a tiny bit at a time here。

 So make them really jam on the joystick to go left and right But now I can actually do both right I can do my keyboard left and right one pixels at a time per。

Per tick， or I can actually use the controller， and I did five times because the 1 x speed was really slow。

 I don't know if you saw on the code here this was。



![](img/1b428c9e7365adeff30e8a35830691c6_5.png)

That reading times five because it was just moving so slow otherwise。

The weird thing with the why readings， so if you do the up and down readings。

 pretty sure this ended up being inverted。I was confused。

 so for some reason I was multiming by a negative five to undo the inversion because。Going。

Up is the negative value， but the y value going lower means you're going to the top of the screen。

RightSo you want or whatever it happened， I think up was the positive up and the positive and down was probably the negative but that's a pretty quick easy thing for you to flip if you want to be able to move that around and if we want to turn that back on we can do that why not we'll just play with it。

 take our bottom panel。 It has a Y attribute we've never changed it before but now look now I can change my Y panel。



![](img/1b428c9e7365adeff30e8a35830691c6_7.png)

Right now I can up and down go hit the ball now our collision detections probably not great here and I'm gonna run into issues if I mess around too much with it here。

 but if I keep it pretty still I should be okay like running into it kind of got it confused right but again that' we just sort of it's a bad collision detection and we haven't changed anything that says the paddle can't run into things right where we could fix all of that later if you wanted say hey now my paddle can't run into the walls can't run into the ball you could fix that encode you don't have to allow those sorts of things so just give me some options here this gets to be a little silly but kind of fun I think a lot of the。

Space invader games， you can move up and down a little bit with the ship right。

 you don't have to and it's okay if you just want to do an X axis but if you'd also like the Y option。

 that's really easy。いや。😊，We're got to figure out the like it should speed up more to the left and right depending on my angle here right I should kind of draw this as a bit of an ellipse and have a curved puck to it or all sorts of fun options here。

 so that's using the gamepad controller。

![](img/1b428c9e7365adeff30e8a35830691c6_9.png)

It's pretty fun。嗯。All right， let me commit that here， so here's the game pad。I don't know controller。

Toone。Controller button handling Sure， I'll put that in， so I'll get that out there for you as well。

I wasn't going to spend time redoing this in a class for pong and then holding everything that way。

 I feel like it's a bit of a waste of a time now where it'd probably be better to just work on the project is that。

That okay， like so my other， I can show you the other version real quick here。

 like it had a pong class and then the pong class had， okay， here's the paddles。

 Here's the list of things I had power ups I had。Bricks and things I added some other stuff we got a little further with the demo probably spent a little bit more time on it here and we didn't make it to the state playoffs last year。

 which is okay。U。So and that's when we figured out when the game was over to go to an end screen and had some additional logic。

 right we't。Maybe we've cut a couple corners on the demo I apologize for that so this would go in and look for this so the controller then I'm sorry the class then could accept the image because remember we have to load the image in the Zl page with that async thing so it would pass it Tupong and then it would have its list of things it would add the ball。

 would figure out which way we're going， set up our directions here。

 do all that sort of stuff we're doing in the Xl page code but in its own class just to kind of organize this clean it up a little bit nicer here。

 all the logic。Is fine。 It works in your Xaml page。

 but it's a little bit ugly to have all of this in your Zl page rather than here's the class that represents my game and it has all of its objects and we just didn't separate it well that's also again there's no points for doing it that way but life will be easier for you it'll be easier to break out work in your group to say okay hey let's break it into a class here and you get to take these ones here and I'm going to take these ones here and then we'll put it together later if you're all trying to update your main page Xl CSs file it'll go a little harder so again that helps us when we design it and divvy up the work and say okay。

 let's do these pieces， it's easier to do a piecemeal like that okay。All right。

 awesome so I'll go ahead and stop recording we can hang out in the lab b。

 we got the Xbox you want to play with those you can just do my new laptops or the computers here if you want and then for next week we'll plan to just meet in here anyone who wants to show up and work we got the whole night to do that I can hang out and answer questions that would be a great time to bring questions。

because I'm here and I've got the time to do it I'm happy to work me with you。

 we can do zoom screen shares and things like that otherwise if you're running into issues。

 but like if you don't come next week and then like in two weeks on Thursday at noon and you email me or call me and say Eric it's not working。

I'm much more limited in my options here。 Okay just want to put that out there。

 I'm not gonna to tell you to go away， but I'm much more limited in what I can do if you wait until the very last minute。

 So all right， it's been a lot of fun。 I love C sharpp。 It's a fantastic language。

 We can do all sorts of fun stuff with it。 I'm sorry we didn't even do all of the really cool things。

 We can do web stuff with it， which is really cool。 but we got a whole web class。 So I skip that。

 the database stuff is fun。 I think you probably watch the video。

 I hope you watch the video when I was sick。 We didn't do the project on it。

 It's not the end of the world。 If you just play with it。

 run a little demo and you can tell someone you've worked with it is good。 Again。

 when you build out your resume and you're saying a lot of your skills are。

 don't call yourself an expert。😊。

![](img/1b428c9e7365adeff30e8a35830691c6_11.png)

Everyone knows you're not right that very few people get out of school at the expert level。

 that's okay， but like hey， you know I've been introduced， I'm at an intro level of this or。

Intermediate level of this， or I've done what we'd like to see in resumes when I was on my hiring team is we'd like to see stuff that people did。

Everybody who gets a computeruter science degree has a computer science degree。

 I don't care if you've done the traveling salesman algorithm。

Everybody does it right it's not a fancy thing to put on your resume， don't put it on there。

 tell me about a project that you did that was interesting so you can talk about it and I can see your approach。

 you can tell me what you learned， you can tell me the things that went wrong。

What did you have to do， that sort of stuff is interesting when they interview people and makes them stand out and be distinct。

So that's my tip for you， so put your poker game on there if you were proud of it even if you weren're super proud of it。

 like hey you know and then you can say the next things I would have done if I had more time here's what I else I had in mind。

Software rarely ever done， done， right Were a lot of times you always going to be modifying and maintaining and making our stuff better。

 better and better as we go。 So should be a lot of fun。 So all right。

 I'll go ahead and stop and let me know what I can do。 If not。

 I'll see you in two weeks for presentations。 We'll do it here in the game labb。😊。



![](img/1b428c9e7365adeff30e8a35830691c6_13.png)