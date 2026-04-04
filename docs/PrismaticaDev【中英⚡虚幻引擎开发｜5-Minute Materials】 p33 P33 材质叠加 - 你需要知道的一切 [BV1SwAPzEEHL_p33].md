# PrismaticaDev【中英⚡虚幻引擎开发｜5-Minute Materials】 p33 P33 材质叠加 - 你需要知道的一切 [BV1SwAPzEEHL_p33]

🎼Hello and welcome back to five minute materials Today we're going to be looking at a new feature that was introduced in Unreal Engine 5。

1。😡，🎼And it's called the material overlay we're going to take a look at what this system encompasses what it does and also when it is a good idea to use this over you know implementing something in the shader itself so we jump into our little scene here you can see that we have a character there's a character with a super super complex。

😡，🎼material look at all these parameters wow you know I'd hate to add yet another piece of code to it so what we can do instead is use an overlay material to basically render the the mesh twice。

😡，🎼But with a different material each time so in this case I'm just adding a shader that creates an outline like like a procedural reversehull tune outline shader and you can see you know as I go around it it's still you know outlined and over here we have just a pretty dodgy example effect of you know some sort of debuff or maybe it's like a cursor selection apologies for for your eyeballs how does one use the material overlay themoji well if you click on any mesh in your scene whether that's a static mesh or a sc mesh and you just search。

🎼Overlay。😮，🎼You'll see in the rendering section in advance， there is the overlay material。

🎼Do that and this also has a culling distance， so if I don't want this to bother rendering after like a thousand units。

🎼Then。🎼If I go here。🎼Bam it disappeared and that is distance based， not not camera space based。

 space based， it's based。😡，🎼It is base I don't even know that fucking means Now if we did want to access this in a blueprint。

 all we would need to do is have a reference to again any mesh， all you need to do is drag a pin off。

 go overlay material and then you can either get or set the overlay material。😡，🎼So you know。

 in this case we would go， okay， we want to use you know cell shading outline blah， blah。

 blah as the overlay material， so if you wanted to have an effect where you hover a mouse over you know a unit or something and it you know flashes or like kind of highlight itself and you wanted to do that with a material overlay effect you would just do you know on mouse over or on unit selected or something。

 set whichever material you had set up and then when it's finished you would just say set overlay material to none。

🎼which would clear it now we're going to take a look at the basics of setting up an overlay material so if we just go to this material let's just remove everything let's just grab a texture and we're going to chuck that into the opacity mask and we're just going to get a cloud noise cloud noise baked's let's like make it brown so it looks like dirt or something if we have a look at our character。

😡，🎼You'll see that。🎼Nothing is appearing and that's because the order because both the meshes are in the exact same spot。

 sometimes you know the material won't appear over the top of the character so what we'll need to do is get the vertex normal world space。

😡，🎼Um， and usually just plugging it straight into the wheel position offset is enough to kind of bring。

😡，Bring the material out。🎼From inside the mesh so you can see now our character looks like they're covered in you know mud or something if you look really closely。

 you can see that this is actually being rendered。🎼One centitre away from the character so that's something that you should always consider when you are working with these material overlays is that they do have to actually kind of come out from the mesh very slightly otherwise you're going to get things like Z fighting and you know just just wacky stuff like that so when do we actually want to use the material overlay tool well。

😡，🎼I would argue that anything that you think is a。😡，🎼A novel and temporary effect。😡。

🎼Is suitable for a material overlay so a good example would be a debuff you do have to consider that this is getting rendered twice it also is an extra draw call and you know we cry when we hear that word。

😡，🎼So I've set up this little material for just an example of like you know。

 a temporary debuff on a character， this might just be you know defense lowered or speed lowered or whatever whatever Now the reason that we do it in a material overlay is because if we look inside it。

😡，🎼There's all of this extra shader code and usually we would have to actually go to our character material and we would have to just stack this on top somewhere。

😡，🎼And this would always be running in the background because shaders are stateless and whether an effect is visible or not doesn't mean that it isn't being computed at all times so that's kind of。

😡，🎼The main use of this material overlay do that is so that you can offload you know novel effect。

 you might only see them like once or twice on a character in an entire play session， so why put it。

😡，🎼In the character material if it's not actually going be you know getting used very often Now while we're on the topic of novel effects why not learn how to write a novel with the sponsor of today's video Skillshare Skillshare is your one stop shot for learning absolutely any skill that exists upon the earth lately I've been looking at expanding my writing and worldbuding capabilities and I came across Lincoln Michelle's class science fiction and fantasy creating unique and powerful worlds which so far has been absolutely fantastic and I think this skill in particular is very relevant to game design because most of the time we are creating new and fantastic worlds for players to explore so if you do want to support this channel and you also want to support the development of your own skills then check out the link in the description of this video and receive one freemonth trial of Sllshare so think you once again to Sllshare first spot this video Now back to the。



![](img/23746c7c07041aadf63705b3fc4461a7_1.png)

![](img/23746c7c07041aadf63705b3fc4461a7_2.png)

🎼Material overlay system。🎼Now， another benefit that this has over putting everything in， you know。

 the shaders themselves is that you can just kind of。😡，🎼As the name suggests。

 overlay it over the top of literally any other material or mesh in the scene， you know。

 we can apply this effect to。😡，🎼Any other material so this just means we don't have to you know if we have some kind of you know debuff effect or damage effect or whatever we don't have to go into our props material and factor it in there we don't have to put it into our character material and factor it in there we don't have to put in our foliage material and factor it in there it's just you know overlaid over the top Now one thing that really。

😡，🎼Annoys me is that the material overlay and this obviously this might change in the future and this maybe this has changed by the time you know you're watching this video。

😡，🎼But you can only have one overlay material at a time and I think this is kind of a weird decision even for the first iteration of it because what this is doing under the hood is just getting that same you know mesh with a different material each time so like for example。

 if I just got this character material here，😡，🎼And we just like put him right here we've got two effect laid over the top of each other obviously this is triple the you know。

 triple the draw calls as usual， but again if it was temporary then，😡。

🎼This is kind of what we expect to be able to do so why would we want extra slots and stuff Well basically if we've got like a debuff on a character but then we also want them to be like selected like that little example that we just saw we have to choose one or the other which I don't like so if any of the unrealal devs are listening having X amount of slots and also being able to name the slots。

😡，🎼So like to input a name or even just an index or something so that you could just say， you know。

 set material overlay， this is the cursor tag。

![](img/23746c7c07041aadf63705b3fc4461a7_4.png)

🎼and give that you know the thing when it does the thing and then be able to clear the cursor tag overlay material anyway that's just a little side rant of mine but hopefully in the future we'll be able to use multiple at once So one thing that some people have been a bit confused about with the you know the overlay material blah blah blah blah blah is how to actually set parameters on them at runtime so if we look at our character which I just turned into an empty blueprint we can just have an event called damage taken。

🎼And you know this this could come from anywhere that's up to you to decide what we will do is create dynamic material instance。

 new material six， fantastic and now we've actually created a dynamic material instance we have a reference to it here which will just set as you know overlay。

😡，🎼The material， overlayme materials。🎼And then we will get our character mesh or whichever mesh you know we want to effect set overlay material。

 we eat that into here， so now the overlay material is using a dynamic material instance so like a runtime material instance。

😡，🎼And then we can set parameters on this material， so we're just going to go。😡，🎼When you know。

 this character takes damage， over five seconds， let's get。😡，🎼This material。

 we're going to set a scalar parameter value called opacity。

🎼And the value is just going to go from zero to one over five seconds is just here， opacity。

 multiply， this is just before the dither opacity mask， blah， bh blah blah bh blah blah。

 so if we now trace against our character，😡，🎼Like that。

 you can see that the effect fades in over five seconds。Fantastic。

🎼Now you can do this with you know any kind of parameter you know you could change the color of it at runtime。

 you could change the speed of it， you could you know based on how you know heavy the debuff is or something like that and this would be the way that you do it so two cool little bits of info about this system and you know how it's working out of the hood is that it will actually read the same vertex color data and the same custom data as the mesh that you know it's representing so if we just get our you know funky little debuff effect on this wall which has been vertex painted and let's just set the color to be the vertex color then we can actually see that the vertex color gets applied to both of the materials so the main material and the overlay material usually this would be an。

🎼If you were just duplicating you the mesh have to somehow copy all of the vertex paint over which could be a bit of a pain in the ars Now this also applies to custom data so if you are a custom data iner like me then we can actually say you know if this was custom data if we change the custom data values on the mesh that we're overlaying the material on top of it would change it on both the regular material and the overlay material or both materials pulling from the same mesh which again if we had a duplicate mesh this wouldn't be the case so just two little fun facts about how this is kind of working under the hood Now with this knowledge that custom data actually gets read from you know the primitive into the dod we could actually bypass needing to create a dynamic material instance because we could just say。

🎼Overlay material， what was it like material six or some shit， there it is？🎼And we could just。😡。

Get the mesh。🎼We could set custom data， primitive data float。🎼On update， you know。

 lup it from zero to one， so now in our material， this is now a custom primitive data do that。

🎼We can set this at you know any。🎼Prerimitive data index as long as it doesn't overlap with other ones。

 we're just going to set it at zero for now we go up to our character。

🎼We activate it and you can see that the effect is fading in over time by just using the custom data on the mesh rather than using a parameter in the material instance dynamic blah。

 blah blah so again a nice little way that you can use custom data to affect things like this One other thing that I wanted to explain is how you can sort of use this system with instance meshes essentially what we're going to be doing is applying this overlay material to the static mesh instance so like。

All of them at once？🎼And then we're going to be using per instance custom data to actually change the opacity on you know an individual instanced object and you also have to get the you know the index of the instance that was hit from the line trace or the hit event or whatever so if we have a look we can bam put the effect on this one bam we can put the effect on this one we can put it on that one we can put it on that one and these are all instance meshes and in the material this is what it would look like per instance custom data data index0 default value 0 and we're just switching this to one when we hit the instance Now let's look at a couple of creative limitations if you're using any kind of world position offset on the mesh like underneath the overlay and let's say we just wanted to like balloon our character out a bit。

😡，🎼By like five units or something and we put that into the well position offset and you can see now that the overlay effect is now underneath the character because this is you know in the shader if you're using well position offset for like some wind effect or like body transform stuff or damage or whatever whatever then this is something that you'll have to actually factor in to the overlay materials so in this case let's just copy paste。

😡，🎼This might be more complex it might have all the wind effects and the body transforms and whatever whatever we would just need to put that in the overlay material and then add that to whatever the overlay materials effect is Now it matches up with our character now you can see here that it's broken or at least it's two exaggerated on all of the other meshes and that's where you would have to you know kind of do some planning so that you had one for you know some meshes and one for others that use WPO it would be really cool if somehow。

🎼The shader could read the well position offset from the first shader in like a stack somehow but that would kind of require some runtime compilation bullshit so we just did a little bit of testing slash profiling whatever you want to call it with these overlay materials i've got 800。

🎼Cates in this scene and as you guys might know， Unal does some automatic instancing of meshes that are all the same mesh using the same material and the conclusion that we have come to。

Is that these？🎼Overlay materials only add one extra dropal so they don't actually break the instancing of the object you can see here we've got 188/lash9 dropals and if I grab this crate we add just a random material over the top of it。

😡，🎼Go back in。🎼Durn that off， wait for it to kind of sort it chill out。🎼Now we've got 189 slash 190。

🎼Drops， therefore， if having the overlay material。😡，🎼You know， broke the incing we would expect。😡。

🎼Three extra drles， one for the crate mesh， one for the you know the wood material and then one for the overlay so this is this is pretty good knowledge to know that it doesn't completely break auto instancing and the other thing is if we got all of these crates all 800 crates。

😡，🎼And we went to their overlay material and we set it to be。

🎼You know that debuff material that we had earlier， then once this calms down。

 we can deduce that the overlay material itself can be instanced together because we have 160 draw holess。

😡，🎼Again， right now the mesh and the wood material and the debuff overlay material are all getting instanced into one batch。

😡。

![](img/23746c7c07041aadf63705b3fc4461a7_6.png)

🎼Thumbs up's that's fantastic now I do have some good and bad news if you are one of those sickcos that uses meshes with you know a million different material slots。



![](img/23746c7c07041aadf63705b3fc4461a7_8.png)

![](img/23746c7c07041aadf63705b3fc4461a7_9.png)

🎼So with the material overlay system， you only have to apply this once and it will apply to you know the entire mesh however。



![](img/23746c7c07041aadf63705b3fc4461a7_11.png)

🎼It will require one draw call for each slot。🤢，🎼On the mesh so this mesh has like 17 different material slots and you can see that we've got 87 drawers in total that's you know with everything on the screen。

🎼And then if I get rid of the overlay material then we have 67 drawers so that's going wrap it up for today's video I hope that you've learned something new about the material overlay system how it could be used why we're going use it you know when not to use it we now know you know about its properties with autoinstancing and how to kind of apply it to instance meshes and all that good stuff if you do have any questions about this system feel free to join our discor。

 the Prirismatic learning hub which is linked in the description and if you do want to support the continuation of this channel monetarily you can do so for as little as$1 dollar per month in the Patreon which is linked in the description so I guess with that。

We say goodbye。Goodbye。

![](img/23746c7c07041aadf63705b3fc4461a7_13.png)