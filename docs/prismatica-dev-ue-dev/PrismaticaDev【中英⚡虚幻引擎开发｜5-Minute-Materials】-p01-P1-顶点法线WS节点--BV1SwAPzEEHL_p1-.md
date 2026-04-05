# PrismaticaDev【中英⚡虚幻引擎开发｜5-Minute Materials】 p01 P1 顶点法线WS节点 [BV1SwAPzEEHL_p1]

🎼Hello and welcome to episodeode one of five minute Mater， The show。

 where we look at a new material node。😊，🎼Every single week So this episode we're going to be discussing the vertex normal world space node。

🎼Now first thing we do when we discover a new useful node is we plug it straight into the base color so straight away you can see everything looks a bit colourful and the reason that it is so colorfulful is because let's take this octagon here for example。

 so if we were to mask it in the B channel B being blue and also the Z axis。

🎼which is up and down it will give you a value based on the vertex's angle in worldspace so if we were to take this face here。

 this would be equal to one this one on the side facing like directly horizontal would be zero and then the downwards facing vertices would be negative one So if we were to go ahead and mask this vertex normal world space only in the B channel you can see straight away that up here on the top of this sphere。



![](img/45b68bba790b97f8952ccb8e661d054c_1.png)

🎼This is one， this is pure white and then as we go down to the sides this is where zero is and because we can't actually visualize negative blacks。

 this is negative one down here if I grab this and I mask it in the G channel then you'll see the Y values1 negative one and in the red channel we get the X。

😡，🎼One a negative one So what can we actually do with this information The number one use I find for this is to actually use this value as a mask for blending between two textures or something so if I grab a texture sample real quick and we're going do a lup and this is going be the alpha of our alert All right so right now I've got this setup to lup between a moss texture and a rock color and you can see it's gone a bit janky because。

😡，🎼We haven't accounted for the fact that this actually goes into the negative so what you can do is just saturate that saturate is just a clamp between zero and1 but it doesn't use any instructions and now you can see we've got moss on top。

 we've got rock on bottom。🎼Which is fantastic Now if we wanted to doodle around with this a bit further。

 if I was to add an add node and a multiply node one after the other and parameterize both of them。

 this one would be called offset this one would be called。😡。

🎼Hardness you can see that moving the add one up and down it just moves this midpoint up and down without actually changing the hardness and then if we increase the multiplier it will make it harder and so you know if we now change this you can see it really clearly moving from one to the other we can also use this to lup between normal maps so using the exact same value there and now with these these normal maps setup up they're also within this lup now very cool so you could use this to procedurally put stuff。

🎼On top of your rocks so you can see over here in my snowy area of my game I've procedurally placed snow on top of these rocks using vertex normal world space So another cool thing we can do with this is we can actually use this to determine wel position offset so if we put our post-saturated value into a multiply we're also just gonna make this into a float3 and only affect the zaxxes so now if I have a look at this and I increase this parameter you'll see that our sphere grows taller based on the vertex normal world space and you can use this to make it look like things are actually piling on top of your object you can even use it for something like having the upwards part of your mesh be affected by wind only and so you know as I increase the offset you can see this is all affected by wind whereas this isn't a benefit of this is that no matter which way I rotate this mesh the actual mask stays the same even though these textures are moving around。

🎼The mask between them is always the upwards facing vertex Now you can see this effect a little more clearly with a cylinder so as I turn it on its side。

 the mosy parts facing up，🎼I turn it this way， the mossy parts's facing up and if I start to roll it around this way it's always facing up as another little example of what else I use this note in a lot I've got this explosion here which instead of using a particle system I've actually opted to use a mesh which gets a cloud noise texture。

🎼And it multiplies it by the vertex normal world space and so what this does is applies world position offset。

😡，🎼In the direction that the mesh is facing so it's always going radially out from the centre of this sphere so if we go back to our sphere example and I get this node and I grab a multiplier and I just chuck that into worldl position offset like a sine wave in and。

😡，🎼Multiply that by。🎼I don't know， let's go by 10。🎼And this will fluctuate like a beating heart or something。

🎼Um which is kind of cool。 So yeah， so that's just using。😊，🎼The direction that the vertex is facing。

 multiplying that by a value， putting it into world position offset and it's basically expanding and contracting it so as you can see we can use this node for masking certain areas of a mesh and also using it to determine the direction that we displace something by now I know there are hundreds if not thousands of other applications of this node but this is just a quick little introductory episode so that it can get your brain juices flowing and get you thinking of unique ways to use this node I've just gone over two of the really common use cases for this node but if you've got a specific use that you use it for drop it in the comments below and I'll probably make another episode of vertex normal world space covering some more advanced things or just really wacky kind of zany zany effects that we can come up with as always if you found this。

🎼Entertaining or educational then make sure you like and subscribe Liking and subscribing really helps get these videos out to more people and helps spread this knowledge even further。

 So with that， I say goodbye， goodbye。😊。

![](img/45b68bba790b97f8952ccb8e661d054c_3.png)

![](img/45b68bba790b97f8952ccb8e661d054c_4.png)