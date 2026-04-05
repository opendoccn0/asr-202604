# PrismaticaDev【中英⚡虚幻引擎开发｜5-Minute Materials】 p02 P2 加减乘除（着色器数学） [BV1SwAPzEEHL_p2]

🎼Hello and welcome to Five minute Material， The show。😊。

🎼we demystify every node in the Unal Engine material graph。

 so we're going to be taking a look at basic math operations， add， subtract。

 divide and multiply and what they actually do before the texture sample when we're dealing with the UVs and after the texture sample when we're dealing with the actual luminosity values。

😡，🎼If you haven't used Photoshop much before or you know you're not really much of a visual person this can be really tricky to kind of grasp I guess the best way to experiment with it for someone that's just sort of you know doodling around would be to use linear gradients and to see how it affects other textures by using add subtract divide multiply so let's draw a little a little graph basically this is like an input output graph kind of I don't know what they're actually called this is zero this is one this is one so this is a value of the texture and this is the value post the operation how we're gonna to visualize this is we're going to have a line that goes perfectly diagonal and this just represents that when a value is zero in a texture zero being black then it will be black and then when it's one。



![](img/bc17fb7cbcc8b28bb80bf66604226873_1.png)

🎼That it's one you know it's fully white if we were to say add a value to this gradient you can see as I increase this。

 it looks like it's shifting up but what's actually happening is that it's just getting brighter it's just an optical illusion but you can see there's a little artifact right here can actually see the clipping point of the white by adding to the value let's add 0。

5 so we're gonna to shift this halfway up and what happens is you can't actually have any values above one if you've ever used cameras before you'll know what clipping is if you've ever used audio before you'll know what clipping is basically what happens is that all of this just gets truncated。

😡，🎼And the final output is。😡，🎼This， which is why we get that sort of。😡。

🎼That line right in the middle， like this doesn't get any more white after this point。

 if we go back the other way and go to 0。5。😡，🎼Or negative 0。5， sorry。

🎼You can see that past this midpoint it doesn't actually get any blacker and that's because the exact same thing。

 if we were to get this and shift it down halfway， you can see that at this you know 0。5 point。

 it doesn't get any blacker， it can't get any blacker so our final output ends up being this。😡。

🎼Hopefully that kind of makes sense same thing as UVs we're offsetting by adding and subtracting and multiply and divide do what you'd expect they sort of rather than move the whole thing up and down they stretch it multiplying by two would stretch this up to like here your black values would still be fully black but your white values and now double as bright and that will get truncated about here which ends up being 0。

5 If you've done sort of elementary school maths you know you can count from 0 to one and do some basic addition subtraction but where it gets pretty hairy is when you start overlaying textures on one another So let's say we've got this linear gradient again the texture sample we're going to be using is just a cloud noise texture and you can see it's got some zero values it's got black parts and it's got some one values which are these white white parts Usually when you multiply a texture by another texture you're using it as a mask。



![](img/bc17fb7cbcc8b28bb80bf66604226873_3.png)

🎼And this is linear gradient multiplied by the cloud texture。😡。

🎼So up towards this end it gets fully black and that's because in this cloud texture。

 regardless of if they're 1 or 0。5 or 0。1 or something if they get multiplied by zero they become zero which is why up here it's like pitch pitch black so that's sort of what multiplying is usually used for it it's basically to mask things if I had like a radial mask or something and then multipied that by our cloud texture then you can see the edges are still black but because。

😡，🎼Cud texture has zeroes in it where the black spots of the cloud are。

 it's making the white part of that gradient darker So when you add two textures together it basically does exactly what you'd expect you know down here we've got。

😡，🎼White on the gradient and also some white bits in the cloud texture。

 but because you know where both the gradient and the cloud are white would equal2。

 you can see that it's kind of clipping the texture， you know these white parts don't get any wider。

😡，🎼In the middle， it sort of looks flat if that makes sense。

 you can see up here the gradient is zero。😡，🎼And so it's basically just showing the cloud texture under it that one that one's pretty selfexplanatory subtract is a kind of difficult one to kind of get your head around at first it's different depending on you know。

 are you subtracting this from this or this from this The way to think about it is you've got a value of one down here。

😡，🎼So we're going to subtract one from the cloud texture。

🎼Which means we're going to end up with darker down here normal up there， you know。

 regular unaffected up there， whereas when we added them together it was the opposite。

 it was no effect up here but brighter down here If we were to go back to subtract and flip them around so that we're subtracting the cloud texture from the gradient。

😡，🎼You'll see that it's completely different， so wherever the clouds were white。

 we're subtracting that one value from the gradient， so the white parts will become darker。

 but the black parts of the cloud won't affect。😡，🎼The gradient texture at all so you can see we've got this gradient and then if you look at where。

😡，🎼The black parts of the cloud are。🤢，🎼You can see that they let the gradient through basically now the next tricky one。

😡，🎼Is divide？🎼So you can see that when we divide the gradient by the clouds。

 wherever there is a zero value in the clouds， it will be very。

 very white in the output because as you approach dividing by zero。

 the value approaches infinity if we were to do this the other way around so dividing the clouds by the gradient then you'll see that up here where the gradient is usually black like this。

 the clouds approach infinity brightness。😡。

![](img/bc17fb7cbcc8b28bb80bf66604226873_5.png)

🎼，🎼If you confuse at what UV means U is basically just x coordinate and V is just y coordinate The reason that it's not xy is because this is a 2D vector because in three dimensionmenal space we use X Y and z but apparently in a 2D space we use U and V So what this is doing is it's appending a coordinate together so this is x and y or U and V this is going to be the U or the X and the y is going to be zero so we're only going to be shifting our texture horizontally by using the add node so if I compile this and we take this parameter and we shift it。

😡，🎼You can see that it's moving the texture along， so as I move this texture along。

 you can see when I approach 0。5。🎼We're exactly halfway through the texture tiling once as I make it all the way to one。

 you can see that we've completely wrapped around again now we're at。😡，🎼1。

🎼To two instead of zero to one because we've done a full wrap。

 I hope that kind of makes sense If we were to do basically the same thing except use a multiply node instead of an ad。

ve got to make sure this is one because multiplying by zero not a good idea and as I increase this parameter。

😡，🎼You'll see that it squishes the texture in when I go to three。😡，🎼You can see we go。🎼00。511。522。

53 We've squished in the texture Now that might sound counterintuitive and it did to me at first in your brain you think I'm multiplying it shouldn't it be getting bigger it's actually the opposite that is true The explanation that I came up with for this is if we jump into paint and I grab my crayon So this is。

😡，🎼Zero， this can be three。🎼And we'll putting midpoints in here all right。

 so I've drawn us a little texture and this texture is mapped from zero to one UV basically。

🎼So when we add to a UV coordinate， what we're doing is incrementing the actual UVs values。

 so this would become 0。5。😡，🎼This would become 1。5， this would become 2。5 and so on so forth。

 we'd expect that by adding 0。5。🎼That this first part of our texture tiling would now be at 0。

5 and so if we go back to our texture， this kind of explains why when you're adding to the X UVV you would expect it to move in the positive x direction basically but it actually goes the other way and as I move it to 0。

5 you can see that we exactly halfway through the texture the bit that was our far left side is now in the middle it's at 0。

5 so that's how adding and subtracting seem to work to me at least for UVs if we go in here and we look at multiplying if we apply that same concept of we're affecting the UV rather than the texture。

 say we're multiplying it by two so one would become two two would become4 would become8 how we can visualize this is we're actually stretching out the UV。

😡，🎼So now we've multiplied the UV by two basically， and you know， if I was to draw under here。

 this would still be zero because zero times anything is still zero。😡，🎼This is where one used to be。

 this is where two used to be， this was three this was four and so on and you can see one times two is two two times two is4 the texture stays the same but when it's actually viewed if we squished it back down you'll see that it's actually the texture that has become thinner or smaller it will tile the texture and whatnot so I sort out my texture for one that's closer to my example here we start to increment this multiplier to two from one。

😡，You can see。🎼When we reach to that we've got two repeats of the thing in the Xax Xi which is what we expected from looking at this so multiplying by a big number will make something really small dividing by a big number will make something really big now this is going to come in handy when you're working with like worldl line textures some object you're using uses like a topdown projected material you're going to want to be able to scale that easily。

😊。

![](img/bc17fb7cbcc8b28bb80bf66604226873_7.png)

🎼That's about it for me today I hope that that kind of demystified a little bit of what all these operations actually do what they're actually doing This is obviously a very broad overview but I thought I'd make this video so that in other tutorials and stuff I can redirect people to hear to make sure that they understand what adding subtracting multiplying andiding do in terms of editing the UVs of a texture and also the values of the texture output and stuff As always if you need help with anything unrealrelated then jumping our discord we have 247 support for everyone whatever your problem is you know we've got someone that can solve it and I'd like to give a massive shout out to our very first Patres patrons Pats of the Patreon Dennis and your sandbox if you don't have the means to support us on Patreon liking this video and subscribing to the channel is super super super helpful as well the YouTube algorithm。



![](img/bc17fb7cbcc8b28bb80bf66604226873_9.png)

🎼is optimized to keep people on YouTube so showing that you enjoy the video or that you're interacting with the video by liking and subscribing gives it a huge boost of reach and helps get this information out further into the unreal environment so with that。

😡，I say goodbye。🎼Bye。🎼は。🎼The。

![](img/bc17fb7cbcc8b28bb80bf66604226873_11.png)