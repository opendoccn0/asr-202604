# PrismaticaDev【中英⚡虚幻引擎开发｜5-Minute Materials】 p27 P27 使用自定义数据优化 [BV1SwAPzEEHL_p27]

🎼Hello and welcome back to five Min Maters， the show where we demystify every node in the Emre Engine materialial graph today。

😊，🎼We're looking at custom data now this sounds kind of complex custom data。

 but it's actually quite simple and it can be a very。

 very handy tool when you're designing your levels and when you're trying to optimize and you reduce your draw call count because we all know that draw calls are the devil so。

😡，🎼Jumping straight into it， we can see that I have a lot of props going on here and as we can see here I have these colored bottles。

😡，🎼And the naive approach would be to create a new material instance for each colour of the bottle so you know we'd have material instance。

 bottle number one， purple and bottle number one。😡，Fucking。🎼burgurgundy。

 but if you've looked into optimization and particularly dynamic instancing。😡。

🎼You would know that you can't instance two objects together that have different。😡。

🎼Materials but if we have a look here at what material this one's using。

 it's called MI Tware A bottles and we go to this one and it is the exact same and we click on all of these。

 they're all using the exact same material。😡，🎼So how did we get different colors on each of them。

 well， that's where custom data。😡，🎼Comes into play so if we have a look in my props material。

 you can see up here。😡，🎼I have a little switch called useCustom Data 1 for Col01 or this you know could be used custom data for base color or。

🎼And we have two parameters here， but one of them is a custom primitive data parameter Now the way that we actually create。

A custom data input for our material。🎼Is。🎼We go and we create a either scalar parameter or a vector parameter if you just hold down four。

 you get a four vector if you hold down one， you get a constant float and if you hold down S you get a scalar parameter but we're going to get a four vector we're going to right click that convert to parameter now this is a regular material parameter so what we're going to do we're going to click on the parameter that we want to make into custom data we're going to go to the custom primitive data little section and we're going to click use custom primitive data fantastic so now this is a custom primitive data parameter。



![](img/4f7e9bbe3dd89068d4ba8ce0c8bde6c4_1.png)

🎼And we can just plug that into you， let's just plug it into the base color for now。

🎼And also we need to specify what index this vector appears at so this has four floats associated with it and this is where we want it to start and so because of this you kind of have to be a little bit cautious of。

😡，🎼How many custom data floats you're using and in what order they are。

 you kind of want to put them in an order of which ones get used the most you know。

 if we have some floats here for the color and then let's say we have you know even more colour that are only used some of the time and then all the way down here we have one that。

😡，🎼I don't know， determines whether something is inside or outside so that it's not affected by。

 you know， rain， material effects and that kind of thing。🎼All of them need this one in order to say。

 hey， this one's inside or outside but not all of them are going to need all of these colors so you want to kind of put them in the order of which ones are like always going to be used and always going to be different and then have optional ones down here Now this will become apparent when we go to let's say these barrels or something。

😡。

![](img/4f7e9bbe3dd89068d4ba8ce0c8bde6c4_3.png)

🎼And we're going to go to the details panel， we're going to search custom data。

🎼And you can see here we've got custom primitive data defaults。 We're going to click 1，2，3。

 and now these are going decide what color you know， our， our thing is。

 what color the parameter is inside the material。 But you can imagine that if I had one at index like 10 that I wanted to use。

 then I would have to add。

![](img/4f7e9bbe3dd89068d4ba8ce0c8bde6c4_5.png)

🎼All these extra ones in order to get to 10 so that's why we kind of want to be a little bit conscious of how we use this but anyway back to the video so why do we want to use custom data for little things like this There are three reasons that I use custom data variation performance reasons and also it just saves a lot of time so let's go over these right now。

😡。

![](img/4f7e9bbe3dd89068d4ba8ce0c8bde6c4_7.png)

🎼If I had a busy market area in the game， you know we wouldn't want all the market stalls to be the same color。

 we'd want them all to be different and unique you know maybe depending on what they're selling and that kind of stuff and so by using custom data we can get heaps of different colors without having to make heaps and heaps and heaps of different materials Now the fact that we're not using extra materials ties into reason number two which is performance reasons if you have the same static mesh appearing multiple times in your scene or on screen at once。

😡，🎼And they have the same material then they will get batched together and sent to the GPU as one draw call This is called dynamic instancing if you're just placing static meshes and stuff or if you're using things like you know the foliage tool or you're using instant static meshes then they all get sent to the GPU as one one batch as well so as a little example here we are just going to place a bunch of meshes。

😡，🎼Everywhere， as you can see here， I've created a Tesser act。

 an interstellar Tesser Act of market stalls。🎼And if we go to our debug and we go stat。🎼Unit。

 I think， will show the drawers。Okay， cool。

![](img/4f7e9bbe3dd89068d4ba8ce0c8bde6c4_9.png)

🎼So you can see with dynamic instancing enabled， we have 196 draw callss， but if we go dynamic。😡。

Insttancing。

![](img/4f7e9bbe3dd89068d4ba8ce0c8bde6c4_11.png)

🎼Space zero。🎼You can see that this jumps up to。🎼不。🎼2700 and。



![](img/4f7e9bbe3dd89068d4ba8ce0c8bde6c4_13.png)

🎼Something's it's fluctuating a bit if we turn that back on。😡，🎼Dynamic instancing one。

🎼Right it's back on way're back down to 200 draws but as we start playing around with the custom data and making them all different with all of them set to different colors our draws is still at 193 and so the last point it saves time and it saves time because we don't have to create you know right click duplicate material make new material oh we want to change the color of this one you know go into the material。

 change the parameter and that kind of stuff so there are huge benefits to using this and you know I've just been using it for colors in these examples but if I wanted to do something like let's just say I wanted to add some parameter。

😡，🎼That adjusted you know how dirty something is， so you know， we'll go scale a parameter。

 this will be called。🎼Diriness， this is going to be a custom data flight value。

 The index is going to be。🎼5 for this example， we're going to put this into here。

 this is just a little height lup if you want to learn about heightLp， check out the video here。

🎼Then we're just going to get a。🎼Noise texture， I have one here。

 cheap contrast and then we're going to put this into a linear。🎼Interpolate and just， I don't know。

 the color of dirt。🎼Right， so we've saved it， we've got this at index5 if we go to here and we go to custom data。

 we will need to add one more here and now we can lurp between。

 you know that that brown color and the other stuff using that noise texture by using a custom data flow so you can use these to drive。

🎼you know parameters and stuff so that is custom primitive data at least on a very basic level there is heaps more to dive into I'd recommend you know looking it up looking at the documentation if you want to learn more about it and how it works and why it works and all that kind of stuff this is just a very quick little showcase of what it's capable of I guess adjust colors with it you can drive you know effect parameters you could even change textures if you use a texture atlas and use a。

😡，🎼You know， a custom data float to you know shift the UVs or whatever So for example， you know。

 you could have all of these crates and you could have a different texture on them。

 but they could all be instanced together and that's very powerful and it can be changed very easily at runtime so you know if something catches on fire you can drive up its。

😡，🎼you know burntedness parameter without incurring you know extra draw callss and without incurring the cost of creating dynamic material instances on the fly and adjusting them and all that kind of stuff so so I hope that you found this video educational and or entertaining and if you did make sure that you subscribe for future little tidbit videos like this if you do need help with Unal engine or anything related to game development join our Discord which is linked below also if you're looking for more content more frequently I do stream every single day on Twitch。

tv/primaticev which is linked below and also if you do want to go one step further in supporting the channel you can do so on our Patreon which is also linked below and you can do that for as little as1 per month anyway I guess with that。

We say goodbye。Goodbye。

![](img/4f7e9bbe3dd89068d4ba8ce0c8bde6c4_15.png)

🎼。🎼。