# PrismaticaDev【中英⚡虚幻引擎开发｜5-Minute Materials】 p30 P30 噪波节点 [BV1SwAPzEEHL_p30]

🎼Hello and welcome back to five minuteute Mater so we're going to be looking at noiseise the node。

 it's noise the No the movie。😊。

![](img/10ffcf76dbda72314dc0fe5f7925849a_1.png)

🎼So we are going to jump straight in to our session and you'll see we have some models set up here。

 let's jump into the material that they are all using。😡。

🎼And first thing we're going to do is we are going to search。Noise。

🎼Now you'll see that this isn't like a texture sample right， it's not a texture sample of。😡，🎼Noise。

 and we're going to get into why this may be more preferable to this。😡，In this video。

🎼So let's just go ahead and plug noise straight into our base call and you'll see it's very small。

 it's very small， it's a small beam。😡，🎼Now if we click on this。

 we can change the scale in the noise node， the other thing we could do is we could actually with its position。

 use world position or any kind of UV thing I believe this can be yeah two or three dimensional and it will just kind of figure it shit out。

🎼But if we just ch that bad boy in there and then we can scale using。😡。

🎼A multiplicative of the wheel position。🎼USo if we， you know， do this and， blah blah。

lah blah blah so。🎼What is this node actually doing well depending on which function you are using。

 it may or may not be using internal textures or it can be completely computational now you will notice when we do change each mode the instruction count changes now I always I always preach that instruction count you know very unreliable metric but。

😡。

![](img/10ffcf76dbda72314dc0fe5f7925849a_3.png)

🎼In this case， you can kind of just see which one's doing more shit Now why are we going to use this over textures？

😡，🎼Well， this has the capability of being a three dimensional noise so if we。😡，🎼Go to。

🎼Fast gradient 3D texture， we can also change the amount of levels that it has。

 so this is like how many octaves of noise are being。🎼Genrated or shown or whatever。

 rule of thumb the less levels you have。😡，🎼The cheaper the cost is。

 you can also change the output range， so if I wanted this to be zero to one instead of negative one to one。

 which is why this was so contrasty before。🎼You can also again do that after the noise control however you'd like there's also the level scale which is going to change the scale of each subsequent level so if this was set to one it would just be overlaying the same noise。

🎼Over itself whereas if this was you know 1。5 it's going to offset each noise level by this value and then last but not least there's this turbulent button usually I like to have this off because it just it's just wacky as hell when it's turned on so we're just going to switch that off for now and you can see we have this nice little little noise pattern now why is this again useful compared to texture noise or if we actually look at this in the world then we'll be able to see that this is actually a three dimensionmenional noise can see that there's a little pocket of darkness let's look at this one for example as we move up and down we are kind of seeing a slice of that dark spot if we went over here then we would see。

😡，🎼That dark spot from this angle， probably better to look at from。🎼This side， there we go。

 that's that dark spot， what this really means。😡，🎼iss that this noise function can function entirely independently of the UVs of whatever the object is so for things like spheres that are almost like impossible to skin properly you know this would work perfectly it works across UV seams it's just it's just good let's look at a variation of this it is called noise 3D no sorry vector noise you'll see that it is kind of the same same but different and this is。

😡，Basically just three of these。🎼Overlaid on top of one another now I'm not sure what would be more computationally expensive this one doesn't have as many options for remapping stuff。

😡，🎼However， we can remap it after the fact so let's plus one divide by two that's going to remap our negative one to one to0 to one the reason this is handy is that you can just break out。

🎼All three channels。🎼And use them as。🎼Three different noises that don't kind of overlap with one another so let's look at a few examples of。

😡，🎼how this can be very handy so as you can see here I have a character model let's actually just look at this if we were using a noise texture。

🎼So we grab my cloud noise， then you can see here that the noise is different depending on the UVs and you can also see you know for each of these bits of the the gauntlet it kind of doesn't tile or anything things that are UVed you know they take up more UV space。

 the texture is smaller and things that are smaller in UV space have bigger texture。

 you can also see that for example here where the UVs have a seam down the middle。

 this noise doesn't carry over if we just switch back to our 3D noise。

 then you can see here that it is more consistent across the gauntlets obviously because they are slightly offset we don't get perfect tiling but then for example up here。

 the top of the hood， we don't get any seams， now we could be using this for。😡。

🎼A bunch of different things we could you know， have our character who can be some color and we will grab a dirt normal I'll probably skip most of this。

🎼In editing。🎼So I did a little bit of off camera mining。🎼And this is what we've ended up with。😊。

🎼And it's just a height lup。Using the noise as the。

🎼The driving value I forget what it's actually called height lurped lurping between a kind of rocky normal we're also using its height map in this height lup so this is our character they're now caked in mud or maybe they've been like。

🤢，🎼Stoneified， but you can see that this carries across our UV seams。😡，To some extent。

 obviously this texture is。😡，🎼you know being skinned onto them。

 but the actual like transition values are in world space so another thing that I use this kind of 3D noise for。

😡，🎼Is for our our rain effect， so if I go to scalar parameters and we turn the wetness up and then we will turn the rain value up。

🎼Then you can see we kind of get this like pitter pat of rain， however， when we look down here。

 you can see that the rain is you know going。😡，🎼Dwards now you might think， oh。

 this is like a triplaner， blah， blah， bh blah blah。

 but this is just a simple one dimensional well one channel 3D noise so what's actually happening here is that。

😡，🎼The noise is moving downwards in world space， just using time and， you know。

 subtracting from the Z in world space， which gives the effect of。😡，🎼You know， when it's on top。

 it's just。😡，🎼Cycling through all the noise， but when you look at it from the side。

 you can see it kind of。🎼Dripping downwards so there's actually no masking going on here it's just a descending noise pattern which I think looks pretty fantastic it's also hell a cheap So if we look for example here rather than moving the texture you know up and down we're going to move the。

😡，🎼The object through world space， and you can see on the top。😡。

🎼It kind of just looks like random noise is happening but on the sides you can see that。

 you know because they're facing straight up it's like they're dripping down so that's a nice little use of noise that I've come up with obviously this is on an angle you kind of get a half half so you still get the direction that you know it's moving down but you also get a bit of like。

🎼Extra noise。 So yeah， that is。🎼Noise that's the noise node in Unal 3D noise pretty good as always if you did learn something new or you just enjoyed the video today make sure you leave a subscription and press a comment button if you do want to support these tutorials you can do so for as as $1 per month through the Patreon which is in the description below and if you have any questions about Unreal Engine or any of these tutorials or any other stuff join our partnered Discord which is also in the description。

🎼So I guess with that。We say goodbye。Goodbye。🎼，🎼，🎼，🎼。



![](img/10ffcf76dbda72314dc0fe5f7925849a_5.png)

🎼，🎼，🎼，🎼，🎼，🎼，🎼，🎼，🎼。