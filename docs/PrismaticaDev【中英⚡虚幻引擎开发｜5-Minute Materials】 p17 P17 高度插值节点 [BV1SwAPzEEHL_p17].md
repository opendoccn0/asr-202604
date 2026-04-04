# PrismaticaDev【中英⚡虚幻引擎开发｜5-Minute Materials】 p17 P17 高度插值节点 [BV1SwAPzEEHL_p17]

🎼Hello and welcome back to five minute materials。 The show where we demystify every node in the Unal engine material graph Today。

 we are looking at the height Lp node， So let's jump straight in So you can see I've got the material from the previous video about bump offset So what we're going to do is we're going to use this height Lp function。

😊，🎼And we're going to use it to be able to paint grass or moss on our rocks using mesh painting so there are multiple ways that this height lup function can be used but I think the best way to do it is to only use the alpha output rather than put in the A and the B and get the results First thing we're going to do we're going to get a height texture which is this brick pattern the alpha of the brick pattern。

🎼Put that into the height texture this can be anything this could just be a random cloud noise texture or something then into the transition phase we are going to put vertex color for the sake of testing this really quickly we're going to put in a parameter and then the contrast we will also have a we'll just put in two for now Now the real fun starts to happen when we get the output of the alpha。

🎼And we use linear interpolalate which if you're not sure what it does。

 I've got a video right here that you can check out and what we're going to do is we're going to lurp between this brick texture。

🎼So that's going to be our zero。🎼one is going to be a grassy kind of color and then we're also going to do the same for the normal map。

 so the brick normal map goes into a then we're just going to grab another one with similar coordinates。



![](img/31d2700ff559c371497a0428d02ff23d_1.png)

🎼And we are going to get a grassy ground normal map， we're going to put that into B。

 we're going to use the same alpha into the alpha of this normal map so that means that these two things the A and the B and the A and the B here are both synced up together so we're going to hit save。

🎼Now we're just going to play with this parameter real quick and you can see straight away that I've really dipped this up because I believe this needs to be one minus。

 one minus did。🎼If you don't know what one minus does， I have a video here， check it out。🎼Okay。

 so now as we start to move this parameter up you can see that we're lurping between these two sets of textures based on the heighte map so at zero it's fully just the bricks as I move up a bit it starts to fill the cracks in between the bricks first and then as I move to one you can see it's fully the new texture so now we've proven that it can work now we're going to put the vertex color into the transition phase so if we were using the vertex color because vertex color is one by default we can just rearrange all these so that these are all around the other way because we want to be starting with the brick。

🎼You can experiment with this yourself but if we now go into modes mesh paint mode paint and I'll just expand this a little bit and now if I was to start painting this with my mesh paint you can see that it's changing between them and you can see it's still adhering to the height blend so what we are doing by doing this is we're using the vertex color which if we go like this you can see。

😊，🎼We're taking away the red channel we are using this as the transition phase of the heightlerp Now you can also set a paint color we could set this to 0。

5 and you know it won't go past that so you can use that to be like exactly at the halfway point or whatever specified point you want。



![](img/31d2700ff559c371497a0428d02ff23d_3.png)

🎼so that it isn't completely you know covered and this can be used in a bunch of different ways this is probably just the most applicable way to use it Now as another example I use this in a few of my shaders if you remember this one from long ago。

🎼You can see in this shader I have it doing the same thing。

 I've got snow texture and it fills up the cracks of the ice first。

🎼And I also do it in this lava shader， it reveals the tips of the rocks first until eventually they become completely solid and I also use that same vertex color channel to stop it from being you know wobbly dobbly。

🎼So you could use this to blend with your landscape seamlessly if you use the same UV coordinates and same texture values for this texture here that's in the material and a texture that is on your landscape so that's going wrap it up for today this was the height lup note to sum it up it creates an alpha for a lurk。

🎼It factors in a height map that you specify and it will lurp the lowest points of the hyp map first eventually getting to the upper parts of the hyp map and it can really help to blend textures together really nicely So if you learn something today and you reckon that you'll use this node because I use it absolutely everywhere make sure that you hit subscribe hit like on the video so that more people see it if you do want to stay up to date with all these tips and tricks and stuff make sure that you ring that bell icon so that you get notified when I upload a video and if you really really enjoy what we do here on the channel then make sure you check out our Patreon below so with that。

I say goodbye。Goodbye。🎼あ。

![](img/31d2700ff559c371497a0428d02ff23d_5.png)