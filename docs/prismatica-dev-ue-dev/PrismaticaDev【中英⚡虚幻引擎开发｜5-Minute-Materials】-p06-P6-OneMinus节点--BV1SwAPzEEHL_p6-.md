# PrismaticaDev【中英⚡虚幻引擎开发｜5-Minute Materials】 p06 P6 OneMinus节点 [BV1SwAPzEEHL_p6]

🎼Hello and welcome back to five minute Ma to the show where we demystify every node in the Unal engine material graph Today we're going to be looking at the one minus node What does the one minus node do I've got this Wackas engine texture right here this is I have no context what this is used for。

😊，🎼If we were to get this and chuck it into a 1 minus， you'll simply find out。

🎼That everything that was white is now black and everything that was black is now white。😡。

🎼Now why is this so we're going to go into paint， we're going to draw a line as we usually do。

🎼This is going to be one up here， this is going to be zero down here， this is our input。😡，🎼Values。

 they can range anywhere from zero to one。🎼And what the one minus node is doing it is subtracting the value of the input from one So what we're going to do we're going to remap this in real time。

 we've got 0。5 here and 0。75 and 1 and 0。25 blah， blah。

 blah so let's begin at the start down here so at 0 we're going to subtract 0 from1 which equals1 fair enough at 0。

25 we subtract that from one and we get 0。75。😡，🎼0。5。😮，🎼Subtracted from one is 0。5。🎼And 0。

75 subtracted from one is 0。25 and last but literally not the least。Is one。

🎼inus1 is zero and so when this checks out if I had any spatial awareness whatsoever this would be a straight line going from1 down to zero This is also known as inverting the texture so in essence what this node does is it remaps zero to1 and1 to zero so let's just say I was using this texture as a mask to offset some vertices so what this little operation here is doing it is offsetting based on the textures value the vertex normal by 20 units into the world displacement because I'm teselating this cube and if we have a look at that you can see that。



![](img/c4959233e454c7a3520a9507e2f05a77_1.png)

![](img/c4959233e454c7a3520a9507e2f05a77_2.png)

🎼All of the places where there is the white texture， it's jutting out， it's bumpy。

🎼But maybe I wanted it to be the black parts that are jutting out and these to be in and so in that case what I would do is go1 minus。

🎼Put that into the effect instead。🎼And now all of a sudden it's the black parts that are jutting out of the cube and the white parts remain normal Now this is a terrible example。

 but another thing you can use the 1 minus4 sort of inverse multiplicative functions I've got no idea what it would be called but essentially you'll know if you've followed my super simple math。

🎼Ttorial here， then you would know that when we divide a texture。

 we basically make the white part less white without affecting the dark parts so if we went divide here。

😡，🎼And I plug this into the base color and we'll put a parameter in just so we can doodle with it so you can see as I start to go from dividing by one up to dividing by you know infinity essentially you can see everything gets darker but the gradients are maintained and that's because our line here when we're dividing something。

We are sishing it。🎼Right so dividing it by two would squish it down to here。

 you can see there's still a smooth gradient， no truncation and if we divided it by four then it would go down here if we were to subtract from it instead what would end up happening is this and this would all you know get truncated below zero and so we'd get some harsh edges that's all well and good。

😡。

![](img/c4959233e454c7a3520a9507e2f05a77_4.png)

🎼But what if we wanted to do the same thing to the black values of this texture rather than the white parts。

 we wanted to bring the black parts up without affecting that gradient Now what we could do is first we could one minus invert the texture。

😡，🎼Then divide it and then one minor set again to bring it back to the white parts of the texture and black parts of the texture。

 if I save on that。🎼You see that nothing's changed but as I start to up the divide value it's the black parts that are increasing we still maintain all of those smooth gradients even though the black values are getting lighter now just as a little reference point this is what would happen if I just added or subtracted a value so adding you know it kind of looks like it's doing the same thing except now we've completely truncated。

🎼All of the white values above one and also if I did it the inverse you can see that we get really harsh edges in the blacks sna as opposed to maintaining all the gradients and whatnot So that basically covers what the one minus node is to reiterate it is just an inversion it remaps the zero to one and the one to zero of any given texture can be really useful in conjunction with simple math operations and also if you want to use the opposite end of a mask so like say you had an effect or something but you wanted the effect to effect the black parts instead of the white parts you'd use a one minus node to change the value of the mask that you're using so as always if you have any further questions leave a comment in the comments below or join our Discord you can DM me personally and I'll help fix whatever issues you have with Unreal Engine if you really really enjoy what we do here on the channel don't forget to check out our Patreon below and if you want to help out but don't have the finance。

🎼means to do so just liking and subscribing is a huge help so with that。I say goodbye。🎼Goodbye。🎼い。🎼。



![](img/c4959233e454c7a3520a9507e2f05a77_6.png)