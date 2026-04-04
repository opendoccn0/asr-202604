# PrismaticaDev【中英⚡虚幻引擎开发｜5-Minute Materials】 p11 P11 抖动时间抗锯齿节点 [BV1SwAPzEEHL_p11]

🎼Hello welcome back to five minute Ma， The show where we demystify every node in the unrealal Engine material graph today。

 we are looking at the dither AA node。 This is one of my favorite most handiest nodes that I've ever used before。

 especially using a cell shader like a global cell shader where translucent。

 transparent additive materials。😊，🎼Don't really play nicely a lot of the time let'。😡，🎼Jump in now。

 as you can see， I have a translucent material。 So if we were to look down in this bottom left corner and select translucent and then we're going to plug this gradient into the opacity。

 you'll see that。🎼Okay we have a gradient but if we look at our shaded complexity。

 you can see that although this is a very extremely simple material。

 it is rendering everything twice translucent materials aren't as performant as opaque materials obviously so what we can do to combat this is instead of using translucency we can select our blend mode and go masked which I'm sure you've used before and we can go dither temporal AA so if we now。

😡，Have a look back。🎼You can see we get basically the same thing right but if you were to look really closely and this will be really hard to see on YouTube because of compression instead of being transparent it uses a dithering pattern to sort of poke lots and lots of little pixel sized holes in the material so that you can see through to the other side and it does it from no holes being poked in it and then a few holes and then you know a few more holes until eventually there are no pixels left and it does this in screen space So the little dots are the same size no matter if you're out here looking at it or if you're right up close So now if we were to go to our optimization view mode and check out the shade of complexity it is in the bright green it's very。

 very green one sort of artifact of this。🎼Well， one。

 your shadows will be going crazy by using the shadow Pass switch node。

 which I have a tutorial for right here。🎼You can bypass that but。🎼More importantly。

 if you're using temporal anti aliasing where it takes an average of the aliasing between frames and yana yada yada。

 you will get some ghosting behind the translucent object Now a lot of the time it isn't very noticeable and I actually use this to my advantage sometimes so for example my。

🎼Falling sandshar takes advantage of that to make it sort of seem grainier and mistier like sand is and I also use it in my waterfall sections of my river material I also use it in all of my particles to create that sort of blurry mistiness and I'm using it here a ton as well to create actual mist and that's where that ghosting effect can actually look。



![](img/897535fbd014f78778a70559c9cf8890_1.png)

🎼Kind of quite nice Another thing to mention about this is you can set it to use a random noise pattern or a sort of static more grid noise pattern This is kind of just comes down to personal taste each one can be used for different things for example my occlusion system uses the non-random dither noise because I want it to be as least intrusive as possible whereas things like this foamy water and these particle effect and that kind of thing I want them to look sort of grainy and and noisy so I use the random pattern for that one thing I forgot to mention is you can stack these as much as you like and it will still sort of obey the translucency you know settings that you've put into it because it's a screen space dithering you don't actually get any sort of overlapping like you do with translucent material so if I was to go back into the shaded complexity mode。

🎼You can see that these are all still bright， bright green。🎼So。

🎼That's been the dither temporal AA note once again what it does is creates a dithering pattern to sort of fake translucency on a masked material so the material is still opaque but you end up being able to sort of see through it via literally pixel sized holes in a certain pattern kind of like comic book shading it can introduce some ghosting behind the object that you're looking at but it is multitudes cheaper than using translucent materials if you found this educational or entertaining check us a like and a subscribe it really helps to get all this info out there if you really really enjoy what we do here on the channel consider checking out our Patreon in the description below and with that。

I say goodbye。Goodebye。

![](img/897535fbd014f78778a70559c9cf8890_3.png)

![](img/897535fbd014f78778a70559c9cf8890_4.png)