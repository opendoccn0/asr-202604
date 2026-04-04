# PrismaticaDev【中英⚡虚幻引擎开发｜5-Minute Materials】 p04 P4 菲涅尔节点 [BV1SwAPzEEHL_p4]

🎼Hello and welcome back to five minute materialster。

 the show where we demystify every node in the Unreal Engine material graph today we're going to be looking at the frenel node so what is the frenel it's very commonly mispronounced as fresnel we just chuck this into the base and a missive color no matter what angle I look at this sphere it it has you know this sort of halo around it Now if I was to go ahead and change this to a cube you'll see that it doesn't really have that outline around it but if we look at this from an angle it's white and if we look at it dead on black so what is actually going on here if we look in paint and I grab my trusty old crayon and we take this sphere for example we're going to look at it in a two-disal view first。



![](img/ec8887b69f4766672a1ef5aebfc8bba6_1.png)

![](img/ec8887b69f4766672a1ef5aebfc8bba6_2.png)

🎼If this is our camera over here， so when the normal of the object is dead on with the camera。

 it will return zero， but this angle here。😡。

![](img/ec8887b69f4766672a1ef5aebfc8bba6_4.png)

![](img/ec8887b69f4766672a1ef5aebfc8bba6_5.png)

🎼We'll return one because it is。

![](img/ec8887b69f4766672a1ef5aebfc8bba6_7.png)

🎼At a right angle to the camera's normal down here also returns one and the backside would return。

 well， you never see the backside so。😡。

![](img/ec8887b69f4766672a1ef5aebfc8bba6_9.png)

![](img/ec8887b69f4766672a1ef5aebfc8bba6_10.png)

🎼Nobody knows， it remains a mystery to everyone。😡。

![](img/ec8887b69f4766672a1ef5aebfc8bba6_12.png)

🎼On the earth so how can we use this to affect well really common use for aphernel is to use it in the alpha of a lurp。

 not a cur。😡。

![](img/ec8887b69f4766672a1ef5aebfc8bba6_14.png)

🎼Linear interpolate we plug that into the alpha we go into the base color and we get like two colors and we just go ahead and we plug them into here you'll see that the edges around it are you know a cool different colour This is kind of the effect that you'd see in dark souls with the phantoms and stuff they have a frontnel effect that is like red or depending on what kind of phantom they are so you can change what the sort of。

🎼Intensity of the effect is with the exponent value， if it's infinity， then it will be all。😡。

🎼A all zero。🎼And as you bring it down to zero。🤢，🎼It will become all B or one。😡，🎼This one。

🎼Another cool thing about this note is that it uses the pixel normal in its calculation。

 so if we were to put a normal map in here， you'll see that the effect is it's sort of the same。😡。

🎼But you've got these bumps in it， which are acting you know。

 in a specific way and as we turn it up and down， you can see。

🎼It's a lot more sort of broken up it's not smooth anymore and that's because it is returning the normal of each pixel of the normal map rather than the vertex normal。

 which if you need to know about vertex normal I have a link to a video right here So another cool way to use for an L node if we were to turn our material from opaque to translucent and then in the translucency section here。

😡，🎼We're going to click surface translucency volume。🎼And we're going to lurp between one and 1。

54 or actually now I think it's 1。52 for glass and our opacity is at0。

 we click save and you'll see that all of a sudden we have refraction you can see the edges of the ball makes it look like it's made of glass or you know water or anything like that and the cool thing about using this because we're using the frenel we can plug something into the normal slot。

🎼Like our rock texture from before we have a very roughlook glass because the frenel uses the pixel normal rather than the vertex normal very cool effect very handy for you making cool materials basically I use this a lot you could also plug the fnel into the opacity so that the edges become colored or you know opaque which can make it look a bit more cloudy I guess very。

 very neat effect another thing that you could use the frel for in this material that I use you can see as I look at it from a shallow angle it's that sort of bright blue baby blue color。

 that icy color but then as I look at it from above it goes dark blue and you can see all the effects underneath it you we've got the lost soles and the stars underneath but as I go shallower and shallower。

 they all disappear。🎼That's just using a frenel that basically multiplies these effects by zero as it approaches this angle so you can't see them at all here and then as we look at it from this angle you can see it all looking very。

 very spooky so it's useful for things like you can plug a frenel into your water surface because water tends to be。

🎼See through from above but then as you look at it on the side it becomes you know you see its color and also the reflection of the sky and that kind of thing so you could plug the frel into the opacity of your water shader or something like that so that's about it for the frenel node so to reiterate what the frenel node does is it returns a value between zero and1。

😡，🎼Based on a pixel normal of the object that the camera is viewing relative to the camera's angle。

 so on a sphere the middle point will be zero because that's looking straight at the camera。

 but this point up here，🎼We'll return one because it's facing 90 degrees away from the camera。

🎼You found this educational and entertaining and as always I'd love if you could hit like and subscribe and if you've got any weird tricks that you use the Fnel node in please drop it in the comments below because I'd love to hear about and I think everyone else would if you need any help with Unal related things join our Discord full of lovely people and get your questions answered 247 all around the clock we've got people all around the world in there and if you really really enjoy what we do here on the channel don't be afraid to check out our Patreon which I will link in the Schneel so with that。

😊，We say goodbye。🎼Bye。Thank you。Hey goodbye。🎼。