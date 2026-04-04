# PrismaticaDev【中英⚡虚幻引擎开发｜5-Minute Materials】 p07 P7 世界位置 [BV1SwAPzEEHL_p7]

🎼Hello and welcome back to another episode of5 Min Material a show where we demystify every node。

 the Unal Engine material graph Today we're going to be talking about absolute world position so let's jump straight into it if we were to grab a texture and were going to put that into the base color and the emive just because and we were to get the world position which comes up as absolute world position and we mask it in the R and the G being the X and the Y we're not worried about the up and down and then we chuck that in to our texture sample and what we notice straight away is。

😊。

![](img/4a15d9ded3b46a5f506eeb2609460c89_1.png)

🎼It looks gray at first， but if we zoom really far in。😊，🎼Really far in， you can see that。

🎼That is our texture。😊，🎼Right there。😊，🎼And because we're using the world coordinates to do this。

 each tile of this texture。😡，🎼Is one unreal unit， so one centimeter in real life units。

 This is kind of useless until。😡，🎼We divide this。😡，🎼By a number。

 If you're not too sure what dividing this is gonna do， check out my math tutorial right here。

 that'll set you up for the rest of this。 So if we grab this and we divide it by 100。

🎼Then every 100 units， one meter is going to be a tile of this。😡。

🎼So you can see each one of these is one metter very very cool and so likewise if I was to divide this by 1000 the texture would be even bigger now you might be thinking okay what's so special about this you'll notice that when I move this cube around the texture itself doesn't actually move at least the upwards facing one because we're using the X and the Y coordinates to essentially project this texture from above anything that's on the side sort of gets stretched out really funky so if we were to turn this on its side it would be less stretched and so on and so forth so now you're probably thinking okay this texture is bananas what can I do with it Well something that I use it for as you can see in my landscape I have the sort of different colored patches of grass who've got darker green here and a sort of yellower lighter green here and the way。



![](img/4a15d9ded3b46a5f506eeb2609460c89_3.png)

🎼That gets done is I take a cloud noise， I'm using the red channel of this packed cloud noise。

 we divide the UV by 26，000 in the R and the G positions and so then after I've applied contrast to it that goes into the alpha of alertrk。

🎼Which lurps between two different colors Okay， so if we go back look at the landscape。

🎼You can see if I had said it to be red then it would be red where the cloud noise is white and green where it is black and if you were using you know a texture that tiled about this big this would overlay on top of that and make the tiling a lot less noticeable Now another cute little trick that I use this for is in my leaf material we get the absolute world position we mask it in the B which is the Z axis up and down and then we run that through a sine wave and the signs period is set to 1200 so every 1200 cent it will do a cycle from zero up to one down to negative one up to one and then we divide that by a number to make it like softer and then we plug that into a lurp and so if we take these oak leaves for example and I make the color completely different you can see there is this sort of banding that。

🎼appens in the trees and with that dividing variable you can change the sort of softness of of the banding when you make this you know more subtle you can get some really nice variation in the colour of your leaves and you can also see down here I do the same thing with these flowers so as the flowers go up further they turn red。

🎼And then as they go up even further， they turn yellow again。

 So this is just an easy way of kind of breaking up the colors of your scene a little a little more in a nice stylized and smooth way。

 So one of the best ways to visualize what this node's actually doing is to put it at the world origin and just plug the absolute world position nodes straight into the base color of the material and as you can see this just kind of looks like a printer ink cartridge packet。

 but if we take a closer look you'll actually see what's going on Now you probably familiar with this widget here。

 which has the X Y and Z coordinates So based on this if we take a look at the red direction which is X you'll see that all the colors on this side of the cube have red in them。

 we have magenta which is made of red and blue we have red which is made of red we have yellow which is made of red and green and we have Y which is made of all three primary colors if we take a look on the green side。

 which is the Y direction we have can Y。🎼low and green which all have green in them and if we have a look at the blue direction or the Z direction。

 we have can， we have blue， we have magenta and white。

 which all contain blue as well and then in this desolate corner over here everything is in the negative so。

🎼It's just it's very dark so if we were to divide the absolute world positioned by a thousand。😡。

🎼Then we'll get a nice smooth gradient which if we're looking at the green direction。

 the Y direction， then if this middle point is y zero because we're dividing by a thousand then this gradient won't end until  a thousand0 units later which is about here and so that is why dividing the absolute word position will make your textures appear larger if you're using it in the UV slot for your textures and so this kind of explains to us what this node is actually returning so it can kind of be difficult to wrap your head around。

 but if you were to put your finger on any object in the world at any position。

🎼The absolute world position would be telling you these are the exact coordinates of that position so that's the world position node all done and dusted it can be used to project textures onto objects so that if you have multiple objects that need to share the same tiling if I had a cliff and another cliff with a different model or you know same model but different rotation but they both had a grass texture on top which were projected using the XY coordinates then however I laid those two objects over each other those textures would always match they'd have no seams they'd always line up with each other you can also use it for some really nice color variations like I explained before using the sine wave and it's also used in a quadrillion other shade of techniques but these are the very basics this is that one weird trick that you need to know doctors hate him as always if you found this educational entertaining please leave this comment a video or。

🎼Like and join our subscribe in the Discord below， so with that I say goodbye。Goodbye。



![](img/4a15d9ded3b46a5f506eeb2609460c89_5.png)