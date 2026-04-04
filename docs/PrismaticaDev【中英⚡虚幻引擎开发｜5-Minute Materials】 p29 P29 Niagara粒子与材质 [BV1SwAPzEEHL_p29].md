# PrismaticaDev【中英⚡虚幻引擎开发｜5-Minute Materials】 p29 P29 Niagara粒子与材质 [BV1SwAPzEEHL_p29]

🎼Hello and welcome back to another。😊。

![](img/8fc347a9f80fd5623b2f55eecdad1438_1.png)

🎼Particles video I'm going to give up on'm trying to think of a catchy name Today we're going to be looking at the way that particles interact with materials it's like a it's like a crossover episode you know？

😡，Materials are。🎼Kind of ironically， the most important part about。😡，🎼particles， so you know。

 particles they are moving around， they're doing their stuff。

 you know whoop you do materials is kind of what takes them to the next level so we're going to jump straight in。

😡，🎼And we are going to make a new material this is going to be called tutorialtor particle ship Now this tutorial particle material。

😡，🎼Is going to be a sprite so you can see here we've got a square we're just going to say base colour you are going to be a colour blue blue is my favourite colour then go to our tutorial material particle thing on ater update we're going to do a spawn burst instantaneous which is going to spawn 100 particles。

😡，🎼And on particle spawn we're going to add velocity。

 so you can see now we've got 100 particles there're all just。😡，🎼You know。

 spurting out in a random direction now this is where it gets quite pog in the sprite renderer section。

😡，🎼We're going to click this。😮，🎼And we can choose what material our particles are going to be using Now by default。

 they're going to be using the default sprite material， pretty obvious。

 but we are going to search up our there it is tutorial particle ship。😡。

🎼And you can see they are just these。🎼Fucking blue squares that we set up。🎼In that material， very。

🎼Amazing， yeah， 10 out of 10。🎼Really good job go team what are。🎼We're going to do with these well。

 I'm glad that you asked。😊，🎼One of the most important things when you're doing custom particle sprite thingos？

😡，🎼Is they should always be circular unless you're doing something really specifically square with hard edges。

 so what we're going to do is we're going to go to the blend mode of this material。

 we're going to set it to maed。😡，🎼You could set it to translucent but as you know translucent particles or just translucent materials in general a a bit of a GPU hog I tend to just use masking and dithering so what we're going to do is get this radial gradient exponential we're going to put it into the opacity mask hit save and bam we have a damn circle Now if we go back to our thing you can see that these are all。

🎼Circular so let's go back into the material。🎼And we're actually going to have a look at all of the particle related nodes。

 all of these particle nodes， you'll see that they're all red input ones。

 all of these by my understanding relate to some custom data because particles are all instance together they're using like custom primitive data or something。

 all of these exist on the particle anyway and it's just binding to that kind of。

 so if we were to go particle speed。😡，🎼We're going to get the speed of the particle。

 so if we said particle speed let's divide it by。😡，🎼400。

 400 speed equals1 and zero speed equals zero we're going to saturate that。

 then we're going to smash that into an MF lup。😡，🎼Put that into the base color。

🎼So then we're going to say at max speed， these will be。😡。

🎼U white or maybe we'll just say they're red just so we can get some really fat contrast and then when they slow down they're going to be blue so we hit save。

😡，🎼And we go to our tutorial material particle blah。

 blah blah okay wait hold on I can I can do this I can do this I need to make them faster can see when they start and they're going faster they're going to be red and then as they slow down to zero they're going to turn blue so this is a really simple easy thing that you could do with particles let's say you had like some sparks and you wanted them to glow more when they moved faster so the next one we're going to look at is the particle color node you can see that this by default is just white now particle color。

😊，🎼Gets set firstly in initialized particle so we can go。🎼Coolour mode， direct set and just say， hey。

 you're going to be red or something we could also do within you know a random range。😡。

🎼Directly in the in the particle system we can also do things like on particle update this will be very similar to what we did before in the material but more on the particle side of thing so we could get the color。

😡，🎼Oh， colour without a you？🎼We could just say color on particle update。

🎼And you can see here it's just setting it to be white on every particle update， but we could see。

Cve。🎼Color from curve。🎼And。🎼You can see here the curve index is currently the normalized age。

 so as they go from beginning being zero to one being the end of their life regardless of what their lifetime is。

 we can change the colour so we could say as these particles get older they're going。Turn red。

🎼There you go now we do we could set the lifetime to be random range float。

🎼So we could say between three and six seconds and they'll all age at different rates。

 you can also add extra ones in the middle so we could say we want them to go blue from white and then turn red as they age or whatever。

🎼And keep in mind that the alpha is also affected here， so if we got the。🎼Oacity here。😡，And set that。

🎼So that it's opaque all the way towards the very end now you can see that these aren't。

🎼Doing anything special， but if we go back to our material， we can actually access the alpha here。😡。

🎼And maybe we could multiply this by that。😡，🎼And we'll chuck that into a dierino。

🎼Just because we're not using translucent material you can see that we have these kind of fuzzy particles now and as the alpha drops from1 to zero they kind of fade out so you might be thinking hey this looks you know pretty cool but we don't want all particles to fade out you know kind of smoothly like this so one of the most important techniques to know about particles is。

🎼Height lurping Now I have a materials video which I'll put up in the little corner that goes over height Lp。

 but essentially what it is is a noise texture so I'm going to get my baked cloud。😡，🎼Noise。

 we are going to subtract one from the texture and then we are going to multiply this。😡，By two。

Then if we add them together。🎼I'll just do these like by themselves real quick。

 so let's just say we had a parameter that's going from one to zero。

🎼And we're going to put this into， let's just put into the base color for now。

 so you'll be able to see as I put this down from one。🎼Down to zero。

 it's kind of blending through this noise pattern。🎼Going from purely white？

🎼Bending through the noise and ending up as purely black， usually you'll add a contrast。🤢。

🎼After this， though， instead of this parameter here。

 we're going to be using the alpha from our particle colour。

 the particle colour is going to go into the。😊，🎼Particle base color I guess。

 and then before we do the contrast of this， we're actually going to multiply our radial gradient exponentialoni into here。

🎼And that's going to go into the contrast So now this。🎼We'll go into the opacity mask。

🎼And you'll see we have our particle。And it's round。🎼And then if we go back here。

 you'll see that when they fade out， let's make them fade out a bit a bit slower。

 so like from halfway through their lifetime， you'll see that they fade out in these kind of。

🎼This kind of noisy way， which looks quite。Appealing。

🎼Now you can see it's a little bit jarring because all of the textures look the exact same as they fade out so you can see like the actual pattern itself is。

😡，🎼All in the same like format， it looks a bit。🎼Looks a bit silly。

 so one thing that we are going to do。🎼Is get another particle node called particle。😡，🎼Random。

 which is just going to return a random zero to one value into the particles's material。

🎼And we are actually just going to add that。😡，🎼To the text cohorts， you could do some wax shit。

 you could say particle random value multiplied by。😡，🎼You know。

 two prime numbers or something that are like big like， I don't know， 27 and。

🎼I don't fucking know just two numbers that aren't going to overlap very often and then add that to the text cohorts then put that into there and that'll ensure that there's like a ton of randomness in the actual UVs of the particles and you'll be able to see that all of the noise fadeouts are different from one another in you know terms of location and whatnot。

😡，🎼You know that is quite quite pogggers， so carrying on from having this fading out noise， blah。

 blah， blah， blah， let's just set it back to not have any randomness。😡，🎼One really useful。

🎼Particle node in the materials is particle radius。

🎼And what we're going to do is in our particle thingo， we are going to on particle update scale。😡。

Sprite size？🎼And this will be scaling over the normalized age of the particle we also have to set the。

🎼Particle sprite attributes to have a set uniform set sprite size。

 let's just set these to 100 by default and we are going to scale sprite size starting at one。

🎼And they are going to end at， I don't know， five times their size Now， if we had the color。😡，Like。

🎼Fading from the get go。😡，🎼You can see that as these get bigger。

 the texture itself gets bigger as well， which might not be what you want if you wanted the texture to stay the same size as the particle gets bigger。

😡，🎼Then you could use particle radius， we get the reciprocal of the radius。

 we get the text cohort and offset it by negative 0。

5 that's going to bring the corner of 0 to like the middle of the thing so that when we scale it it's going to scale from the center of the UV space。

 we are going to divide this。😡，🎼By this。😡，🎼And then we're going to divide that by whatever number to scale the thing image to scale the texture so if we now go back to our thing you can see that as these particles get bigger the size of their respective textures is staying the same size if we just did like let's do one particle so you can see this as it gets bigger the size of the texture itself isn't scaling at all it's staying the same size it'll be a lot more obvious actually if I。

😡，🎼I should have done this in the first place， but if we just got this。🤢。

🎼And plugged it into the base color。🎼And we didn't do any opacity mask。

 then you'll be able to see here。😡，🎼This texture stays the same size as a sprite card。Get bigger。

Very cool， wow。🎼Pgggers， pos， we could add all this shit together， we could have the， you know。

 the sprite size， blah blah， then we can add。🎼不。🎼4 we're just going to brute force it until it works basically Okay。

 so with this setup taking our you know， random texture offset thing and our particle radius texture stabilizer thing put particle color back into the base color and you know。

 we could make these look。😊，🎼Interesting， we could do something like color and start them as。

 I don't know， yellow with a value of 10。🤢，🎼Hold on wait for it and in the material we will plug the colour into the immissive color as well so this is going to create a lot of bloom because。

🤢，🎼Of a low dynamic range rendering so you can see here it looks like a kind of explodeloding thing。

 you know， wow， good job， good team wow。🎼Sow， sow。🎼So there you go there's like a little fucking explosion from that simple effect Now you can see how particles and materials。

🎼Interact with one another View lumeninated cast light from the missmissive2 that is true that is true this would work with lumen all right so this looks pretty good we've learned a lot so far we've learned about all of the well most of the particle node things if you're just  typeping particle in your material editor you'll see a lot of。

😡，🎼particle blah， bla， bla， blah bla you know particle size。

 particle size by pixel units which is like a screen space size thing you can get the particle's position in world space which gives you like the origin point of the particle in world space particle direction blah blah blah you get it lots of particle things now the most important one which doesn't actually say particle in the name for some reason is dynamic parameter Now this is an extremely powerful tool the most common way to use this node is in particle update we can go dynamic material parameters and we have the choice between these for floats to send through so I'm just gonna to disable the last three and we're just going use number zero and we can specify literally any parameter from this particle thing to get sent into the material so we can say curve。

🎼Fat from curve we could make the curve index just the normalized age as usual。

 but we can give this curve some wacky properties so we could say at a key，😡，Add another key。

🎼Add another key。🎼And just make this curve go kind of you know， wild。

 it's wen and keep in mind we can make this go above one and below zero if we want。😡。

So it is really easy to just create。🎼you know specific curves for specific effects and so now we're getting the normalized age running it through this really wackyass curve and we could go to our tutorial particle thingo and use this parameter in a lurp to lurp between。

🎼I don't know two colors for whatever reasons and now you can see in our particle thingo that these particles are alternating between blue and green based on this curve thing if you wanted the fade out of these。

😡，🎼To be more controlled rather than just using the you know the alpha from the color or something。

 we could just say dynamicating material parameters， let's just get a nice。

🎼Pulse out curve let's actually use this to drive the opacity of our particle rather than the alpha of the particle color。

 even like an up and down thing so you can see that it fades in。

 gets to its full opacity halfway through and then it fades out。😡，🎼And， you know。

 that's just a way that we could。🎼Use this in a particular way to get a particular effect so that's an extremely simple way that we can use the dynamic material parameters now you can also do this on particle spawn。

😡，🎼And this will set the dynamic material parameters as like a one off so we could get the lifetime of the particle which is like the the lifetime that's determined at the start and these particles are lasting between five and 10 seconds let's get this divided by。

😡。

![](img/8fc347a9f80fd5623b2f55eecdad1438_3.png)

10。🎼So that 10 seconds is one。🎼And zero seconds is zero。

🎼And let's just lu between again two random colour put that into the base color and amissive so now in our material system the ones that last longer are the green ones and the red ones will always fade out before the green ones if that makes sense so we're getting the initial lifespan of the particle and using that to set some value in the material。

 whether it's color， whether it's opacity whether it's anything so that just goes to show that you can set a one-off material parameter。

😡，🎼With the dynamic material parameters thing So I think that kind of covers every way that materials interact with particles or how particles interact with materials obviously this is just scraping the surface。

😡，🎼But I hope that it kind of gave you all of the tools， showed you all the tools at least， I guess。

 with that。😡，🎼We conclude the video。😊，🎼And now is the time that I remind you to like the video。

 share it with your friends， subscribe to the channel if you want to stay up to date with all the upcoming videos and stuff。

 if you do want to support monetarily you can do you through the Patreon for as little as $1 per month in the little middle and so I guess with that。

😡，🎼We say。Goodbye。Goodbye。🎼不。

![](img/8fc347a9f80fd5623b2f55eecdad1438_5.png)