# PrismaticaDev【中英⚡虚幻引擎开发｜5-Minute Materials】 p47 P47 UE5中的贴花遮罩（贴花通道、贴花涂抹） [BV1SwAPzEEHL_p47]

🎼Hello and welcome back to another Prismatic De video today we're going to be talking about decal masking Now what do I mean by decal masking？

😡。

![](img/f07230f7d7965ba9cb42c0d7b80b6567_1.png)

🎼So if we go into our little session。😮，🎼And let's just create a material。

 we're going to go and set the material domain to be deferred decal and the blend mode to be translucent。

😡，🎼Now let's grab my face。😡，🎼Yto mosquito and we're going to chuck this into the opacity。

🎼And essentially， we're just going to put my face。🎼I can just drag a decal into。

🎼This thing now for some reason my foliage isn't receiving details。

 I'm just going to change that for the sake of the video real quick blah blah。

 blah receive details there we go。🤢，🎼We have a decal and maybe for some funny reason。

 we want it to be this big， right， we want it to cover this amount of space。😡，However。

🎼I don't want it on。😡，🎼I don't want it on this cube。😡，🎼For whatever reason， this cube。

 I just really don't want this decal on this cube or this type of decal on this cube。

 maybe this is like a character that I don't want to receive。😡，🎼you know。

 the kind of ground ground cracking effects and stuff， you know。

 you don't want it to like show up on their shoes because maybe you needed the the decal bounds to be big enough to account for the curvature of the landscape We want to just exclude it from this thing。

🤢，🎼Now， that isn't to say that we don't want any dec to be on this。😡，🎼This cube so for example。

 maybe we want blood splatters to still appear on this cube or this character but just not this guy right here So how do we go about doing this well in our decal mask example we can actually access this is a little known fact we can actually access some of the scene texture。

😡，🎼Textures， where hell are they seen texture？🎼So these are like post process buffers usually。

 but we can actually access some of them in the details。

 so if I just plug this in it should give me an error。😡。

🎼And it says details can only access scene depth， custom depth。

 custom stencil and world normal now this should give you a little clue onto what the heck we're going to be doing with this node。

😡，🎼So the first type of masking we're going to look at is custom depth stencil masking。

 this is probably the most selective of them。😡，Now let's grab。🎼Our scene depth and our custom depth。

🎼Custom depth。😔，🎼We could get our custom stencil there is one just called stencil mask compare if you do want to know what it's doing under the hood it's pretty much just saying if a is equal to B then return one which is yes。

 and if not return zero which is no we don't want to show this so we go back to here we just say ID stencil mask number three for example then we're just going multiply our opacity by that value so anywhere that it isn't stencil mask3 we are going to get completely see through dec so now if we look again none of these have been assigned to the custom depth pass maybe I just want these two so let's go render custom depth pass custom depth pass custom depth pass and then you know stencil value1。

 nothing number two nothing number three bam。😡，🎼We're getting the decals so this is saying render the decals only if they are stencil number three in the initial pitch。

 we were saying we want it on everything including the foliage now foliage is just especially we want it on everything except this guy。

😡，🎼So in that case， we would actually want to set these guys custom depth to be disabled。🎼Um。

And especially if you're dealing with things like。🎼You know。

 landscape grass types like the auto landscape grass where you can't draw it to the custom depth。

🎼You want to use an exclusion mask instead， so we could say custom depth stencil number three。

 one minus the mask。😡，🎼And put that into here， so this will draw it everywhere。😡。

🎼including on our foliage and everything that is receiving details in the first place。

 but on this one， if we set it to be custom depth stencil 3。

 it won't receive the dec so you could exclude，😡，🎼You know。

 channel number three from your character mesh by drawing it to the custom depth pass and then it would be excluded from those particular details。

 but you could draw other details to your character that didn't have this little bit of logic in the decal material Now one thing you might notice about doing any kind of masking like this is that it doesn't give a frick about depth。

😡，🎼So you can see that。🎼This stencil value？🎼Is just going straight through this guy here it's excluding the decal being rendered on this mesh and this is because the stencil pass doesn't it doesn't have depth。

 it's just drawing you know gray scale values。😡，🎼That can then be。

🎼Mked out so what we need to do in this case is use the scene depth。😡，And the custom depth。

🎼In this little setup here。😡，🎼We are subtracting。😡，🎼The scene De from the custom De。😡。

🎼With just a little offset， this is just like a little safety offset so there's no Z fighting and then this is just saying is the custom depth in front of or behind the scene depth？

😡，🎼So for example， we want to exclude this decal， but only in the places that are behind the scene app。

😡，🎼With a little bit of safety so that if the custom depth is the scene depth， we have， you。

 five units of grace。😡，🎼Towards the camera， So in this case we would。Get this。🎼Per？🎼And we would。

🎼After our stenil mass compare， we would multiply it by that and then this one minus is pretty much just saying is it an exclusion or is it an inclusion？

😡，🎼But if we do this little part here， then it won't care。

 so if we do that we hit save you can see that yes， we're excluding it from this guy。😡。

🎼But we don't get it bleeding through。😡，🎼Like it was just previously and if we。😡。

🎼Go and just flip this so we're not one minus it， then it will only appear on this guy。😡。

🎼But it isn't going to appear through the other things， so for example， if I wasn't doing this。😡。

🎼Then this would bleed through。😡，🎼This guy。🎼Now， with our stencil masking method。

 the best approach is to use exclusion masks rather than inclusion masks depending on。😡。

🎼The application， so for example， if you just wanted to exclude characters from something。

 it would be better to use exclusion。😡，🎼However， if you wanted to。😡，🎼Include it！😮。

🎼Only on you know one thing。😡，🎼hen it would be better to use an inclusion mask The reason for that is that drawing things to the custom depth pass takes extra performance because it has to do another depth pass and the stencil value and all that kind of stuff so the less things the custom depth pass has to actually you know do a draw call for get the location。

 do the the so just keep that in mind and also keep in mind that it's really hard to access custom depth for some things so for example like foliage foliage can draw to custom depth。

😡，🎼Like that we can exclude these from it， look that's pretty overkill。

 that means we're rendering all of our foliage to the custom depth pass。

🎼So we're doing two depth passes for all of the foliage now just to prove that this works。😡。

🎼You know， with multiple singer， let's just duplicate this。🎼exceptcept this one will make like red。

 this will be the evil， the evil face。🤢，🎼And then I'll chuck this into the world and it's red but let's give it a different stencil variable。

 maybe this one can be an exclusion for things that are stencil masked to。

 so this red one drawing everywhere。🎼Including on the one that is。😡，🎼Including。🤢，This。

🎼This decal so this decal here， no matter how big it is， is only going to get drawn on this guy。😊。

🎼But this one。😡，🎼Is going to draw everywhere except on this guy San number two。

 there we go So that is。😡，🎼Stencil masking one little thing you might notice is a tiny bit of fringing。

😡。

![](img/f07230f7d7965ba9cb42c0d7b80b6567_3.png)

Around the edges。🎼Again， that's just something kind of unavoidable because of stencil masks and how they work。

🤢，🎼And you'll also notice because we're doing that little five units of grace。😡。

🎼There is a slight bleed of the exclusion slash inclusion masks so you can see here there's a tiny bit of bleeding there you could reduce that value。

🤢，🎼But the more you reduce it， the more you'll find flickering and some kind of weird artifacting。🤢。

🎼When you're on like steep angles， just toye around with it。

 you'll figure it out now one thing that we could。😡，🎼Expand upon。😡，Is。

🎼You could use stencil mask ranges， so you could like get really freaking fancy and say that anything between three and。

🤢，🎼135。🎼Exclude this material。😡，🎼Obviously you'd need to keep track of which things are in which stencil mask。

 but the way you would do that。🤢，🎼Is with this tiny little bit of math here。😡，🎼We can。🎼Get our max。

🎼Value and our。🎼Min value。🎼This is inclusive Max and min。

 that's why we've got this little add one there， but essentially we calculate the range of our stencil value so between five and two。

😊，🎼The the range is three。😡，🎼Then we subtract the minimum value from the stencil and divide it by the range and then floor it。

 so that means everything within our range is now zero。😡。

🎼And the things either side of it are you know negative one， negative2， whatever。

 and above it are just some values above one， so then we absolute so that all of those negative one values become positive one but all of our nice zero values which are what we want remain at zero then we're just going saturate1 minus it and so again values five and2 so let's go to this guy here。

😡，🎼Set our sten value to be zero。😡，🎼You know， it's zero， cool， set it to one， nothing happens。

 set it to two。😮，🎼We get our dec back in。😡，🎼Then if we set it to number three。

 it's also in there number four， it's in there number five， it's in there number six。

 it's excluded so we now have a decal stencil mask range so anything within that range will now receive this decal now you can also see that。

😡，🎼You know， this one here。😡，Evil Charles。🎼Remember that he gets filtered out on value two。

 so if we go to this cube and we want this cube to have，😡，🎼This guy， but not to have this guy。

 we could use value2 because2。😡，🎼Includes。😡，🎼Good Charles。🎼But excludes evil Charles。

 but if we wanted to have both we could use three and so you can have all these like real fucked up overlapping combinations。

 you might need to grow like an extra brain cell or two。

 this is way above my head anyway you could do ranges such as this if you could organize all of it。😡。

🎼When you're doing decals， right， let's say like I'm doing this decal and it's like。😡。

🎼I want to like splat it on a wall， let's let's make a wall， let's make it really thin。😡。

Real thin boy。🎼So I want to graffiti my face on this wall。

 but you can see it bleeds through to the other side and that isn't。😡，🎼Ideal so what we can do。😡。

🎼Is let's just look at our decals。Space。🎼By going into like object。

🎼Object transform mode so you can see that our decal projects in the X axis so if we go into our decal。

🎼And we're also doing all of these， you know， exclusion， exclusion， custom depth bullshit。😡。

🎼So we're just going to keep that over here， we have the original textures alpha going into here。😊。

🎼We can do one more masking type。😡，🎼Which is world normal masking。

 so let's grab scene texture world normal。😡，🎼And let's get。😡。

🎼Negative x0 zero and we're going to transform。😡，🎼From local to worldspace。

🎼Then we're going to use a dot product。😡，🎼And we're going to dot world normal against。😡。

🎼Our decals orientation in Worldspace？😡，🎼And then you can mess around with like the offset and hardness of this。

 but I just can't be fucked and so basically if these two angles，😡。

🎼Are the same value or close to the same value， then it's going to return one。😡。

🎼And if they are at 90 degrees to each other， it will be zero and if it's the opposite of each other。

 it'll be negative one for the sake of this， we might want to just maybe multiply this guy by like two before we saturate it。

😡，🎼Which is just going to make it so that where the dot product， you know， would normally be 0。5。

 it's going to be one anyway。😡，🎼So now let's just multiply our opacity by this mask。😡。

🎼And we should see that。🎼Everything's good， we still have our face on the wall， however。

 if we look behind the wall， it's gone。😡，🎼It's disappeared。😡。

🎼So you can see if I've got this right here。😊，🎼Okay。

 why does it just like clip out like that local space to world space Oh shit。

 one thing that we'll need to do is normalize this vector before we dot it。🤢，🎼Quite important。

🎼Because we're not we're not dealing with positions， we're dealing with。

🎼There we go we're dealing with。😊，🎼Vects like directional vectors。

 So now you can see as I turn this away from the wall， it will fade out。

 So if it's at 45 degrees it will be only。🎼Like 0。5 opacity as I get to perpendicular with the wall。

 it will fade out to zero， these would all be negative values around here and then we'll start fading it back in over here。

😊，🎼And then。🎼As we're dead on with the wall。🎼We have megamind once again。But nothing on the back。

🎼Again， it's really handy for when you're doing things such as putting huge effects onto your landscape。

 but you don't want it to appear on like buildings that are， you know， jutting up at like， you know？

😡，Right angles， 90 degrees from the landscape。🎼So there you go， another handy little。🎼Method。

 I thought we could do pixel normal， like filtering， but it would seem that。😡。

🎼The decal pass gets done。🤢，🎼Before the pixel normals have been computed。

 so this must just be the vertex normals there you go we can mask dec using stencils for individual objects that do or don't want particular stencils you just have to figure out all of the channel stuff yourself。

😡，🎼Someone in my chat compared it to collision channels and then we also saw that we can mask decals based on the world normals so if we want something to be painted on a wall but we don't want it to show up on the other side we can use the world vertex normals to do that masking so hope youll learned something new in today's video。

🎼If you did make sure you've liked this video， subscribe to the channel for future videos and if you do want to support these videos monetarily you can do so for as little as $1 per month in the Patreon。

 which is always linked below so huge mega shout out as Epic would say a mega shout out to all of my mega patrons。

😡，🎼鱼。🎼You know， I could not do this without， so thank you very much for watching and with that。

🎼We say goodbye。😮，Goodbye。

![](img/f07230f7d7965ba9cb42c0d7b80b6567_5.png)