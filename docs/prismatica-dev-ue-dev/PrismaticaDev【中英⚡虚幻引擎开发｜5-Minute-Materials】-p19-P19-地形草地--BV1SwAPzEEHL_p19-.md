# PrismaticaDev【中英⚡虚幻引擎开发｜5-Minute Materials】 p19 P19 地形草地 [BV1SwAPzEEHL_p19]

🎼Hello and welcome back to5min Materials Landscape Edition Today we're going to be looking at landscape grass types and the grass output node and how you can procedurally place grass and other small foliage onto your landscape wherever you paint certain layers so the first thing that we are going to do is we're going to create a new asset it is in the foliage subsection and its landscape grass type。

🎼Let's call this Gr tutorial tutorial apparently， so if you double click on this。

🎼And you'll be greeted with this big empty look screen。😡。

🎼But you'll notice there's a little plus icon here。

 so this is going to add an element and then when we expand that you can see a lot of properties so we're going to grab a。

🎼Grass and so now I've got this grass here it's a really wonky color but we're not going to worry about that for today's video you can set the density of the foliage so anywhere between zero and a thousand there's a bunch of other settings like cull distance and you'll especially want to play around with this。

🎼Because obviously having a lot of triangles on screen at once can kill your frames per second there's scaling so you can set a minimum scaling so let's go like 0。

5 and2 just so we get a huge variety of stuff random rotation you'll want on。

🎼All of the time most of the time align to surface makes it sort of always orient out from the landscape so if there's a hill on your landscape the foliage will stick out this way or you might want it to go straight up then we've got receives decals we'll keep that on for now cast dynamic shadow we want to turn off for grass because it can cause a lot of issues and you don't necessarily need dynamic shadows on huge dense grass so now in our landscape material which we set up。



![](img/fcf2d3d7419bfdd02d37d4b020c0bcfe_1.png)

🎼Last video。🎼What we're going to do is get a grass。🎼Output node。🎼And in this grass type。

 we're going to get our grass tutorial layer。🎼And we're also going to hit it again。

🎼And expand this thing and let's make one for our dirt layer as well So what are we going to put into this node well all we're going to do is get landscape。



![](img/fcf2d3d7419bfdd02d37d4b020c0bcfe_3.png)

Laa。Sample。🎼And we're going to type in the name of our whichever layer we want this to appear on and so what this is going to do and this is important if we were to get this grass layer sample and just plug it into the base color。

🎼Then you'll see what we end up with is a black and white mask。 So wherever there is grass。

 it will be white。 And then as the grass starts to turn into any other layer。 So dirt or sand。

 It becomes black。 and then eventually it is completely black。

 So keeping in mind how these samples actually work is really important。

 And we will be using this in a lot of other videos。 And then we just plug the grass into the grass。

 we hit save。 and we're also gonna put a zero into the dirt。 My bird。 Okay。

 so we've got the grass assigned and we hit save。 and。🎼What the fuck？🎼Okay。

 so I've done gooft and I set my scale to 32 apparently I just wanted it to go to two There we go All right now you can see。

😊，🎼We have grass everywhere。🎼Except where there isn't the grass layer。

 so it isn't going to be on the sand and it isn't going to be on the dirt。

🎼This is obviously a little bit too dense， so we're going to scale it down to 200 and while this does look completely ridiculous and I would not ship this game。

 we can see that it is functioning now we could。🎼Create another grass type。

🎼So this one's going to be called， I don't know， whatever number two。

 and on this one let's get some rocks or something， we'll get some rock small。

🎼And let's get another one so you can hit plus again and it will create another one so you can have multiple meshes in the same grass type。

Let's get a。🎼Let's get some bushes so then if we were to go to our landscape again and into here we sample our dirt layer and you know what just for the sake of this video let's get our dirt layer plus。



![](img/fcf2d3d7419bfdd02d37d4b020c0bcfe_5.png)

🎼Our sand layer so you can add them together and so now that we've plugged them in。

 we have to go to our grass and make sure that the thing is selected that we've made before。

 so grass tutorial one， you can see we've just got some rocks everywhere。

 we've got these bushes just juttting out。🎼In both the sand and on the dirt so there are pros and cons to using this procedural foliage stuff obviously the main pro is that you don't have to paint this by hand you can just sort of paint your landscape and it will place you know a selection of foliage that you've set up。

By itself。🎼Now the downside of this is that none of these meshes can have collision and so if you did want to place down you know big rocks that had collision you would have to do that with the foliage tool so just keep that in mind when you're using this this is designed for things like grass and bushes that don't have collision you can't use this for trees or anything if you did want to paint things on just a specific layer of your landscape with collision let's say I've got all these trees here。

🎼Down here where it says inclusion landscape layers， I can type dirt。

🎼And I'm going to set the density of these to one。🎼And now I can just paint in big broad strokes and it's only gonna paint these trees on the dirt layer so that can be very powerful and these all have their collision enabled so a player can you know bump their head against this that's the grass output node all summed up that's about all the uses you can get from it it is quite limited but at the same time it can save you a ton of time when it comes to designing your world and stuff like that and because all of this foliage is placed procedurally you don't actually have to store the location of all the instances of you know the grass it will procedurally generate it every time you know you load the level or something so if you think about it if you've got like you know a billion grass instances that would cover your entire landscape it doesn't have to actually store any of those locations anywhere it just generate it as it needs to So if you on this educational and or entertaining make sure you hit like and subscribe to the channel to stay up to date with all the new videos they're coming out。

🎼about landscapes and materials and animations and if you do want to say thanks for the tutorials we do have a $1 patreon here now so feel free to check that out in the description below if you have any questions about these tutorials or you need help with Unreal Engine 4 or5 in general feel free to join our Discord it's full of helpful members from all around the world and we always try and solve everyone's issues so with that。

I say goodbye。🎼Goodbye。🎼Yeah。🎼。

![](img/fcf2d3d7419bfdd02d37d4b020c0bcfe_7.png)