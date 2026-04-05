# PrismaticaDev【中英⚡虚幻引擎开发｜5-Minute Materials】 p12 P12 世界对齐纹理 [BV1SwAPzEEHL_p12]

🎼。

![](img/be0c12bf3bcb07883ba35a752185356b_1.png)

🎼Welcome back to 500 Materials， the show where we demystify every node in the Unre Engine material graph today we're looking at world aligned textures。

 let us jump right into it。😊，🎼In this material I have a node called worldline texture Now what I'm going to put into it is a texture object Now if you don't know what a texture object is。

 it's basically just。😡，🎼An object that contains a texture and you can put this same texture object into multiple texture samples you know。

 if you wanted to and if you change it here it would change it for every sample but that's irrelevant Now the reason this takes a texture object rather than texture sample is because this is actually going to sample the texture for us and let me just change this to a cloud texture Okay so now if we look at our end product you'll see that it has textured it with。

🎼You know， this texture that I specified doesn't look very interesting at first。

 but it's until I start moving it around that it starts to。🎼Sts to make sense what we're doing here。

 so if I was to only move it in this axe。🎼You'll see that it isn't changing the position of the texture。

 the texture stays where it is as the object moves along in world space， same with up here。

🎼Same with over here。🎼Very， very very cool So what this node is it's actually a material function that just comes with the engine and what it does is it maps the same texture three times one in BG one in RB one in RG So if we draw this in。

🎼Pain。🎼As we do。🎼That's our Y axis， this is our X axis or the red axis and this is our Z axis blue axis。

 so it's using absolute world position， which I have a tutorial for right here。

🎼And it's masking one of them in Z Y。🎼It's masking one of them in Zed。

🎼X that's masking another one in X Y and so this one gets splattered onto this side and that the side behind here this one here gets splatterted onto that side and this one gets splattered onto the top side and so it's projecting all those three textures at once but you can't just blend them all Will nily they'd all overlap each other and look absolutely crazy so then what it does is it uses vertex normal world space which I have a tutorial for。



![](img/be0c12bf3bcb07883ba35a752185356b_3.png)

🎼So what it does is it takes the vertex normal， it masks one of them in R and then it absolutizes it which is going to make all the negatives positive but keep the positives positives so that looks like this so each side on the red axis is white zero in the middle one on either side and then it applies contrast and this contrast parameter is adjustable and so that creates a sort of a bit here then it also takes a mask in B I believe I believe。

😡，Absolutes it。🎼and has contrast and then it uses these two masks in a lup which I have a tutorial for here and this one goes first and we're just going to say lets let's do our axes colors so we're going to put a red one here we're going to put a green one here so if we were to just look at this。

🎼Then we're looking at。Out red and our green。🎼and then it overlays over the top of this one。

 another lu， so the blue is going to go in here， this one's going to go in here。😊。

🎼tThen that one goes into there and so you can see by this that we now have a set of masks that's going to let us know。

 okay， we only want the X Z texture to go here and here。

🎼And we only want the Z Y texture to go here and we want the XY texture to go up here so that's sort of the like how the back end of it is is functioning it's just a combination of vertex normal world space and textures that are projected using absolute world position so with that out of the way let's jump back into our world aligned texture。

Thing。🎼We're going to pump that in to the base color again and let's go through what all these parameters do。

 so texture size is a takes a vector 3。🎼And this is going to specify how big the texture is for each tile in worldspace so the default value is 64 by 64 by 64 we're going to go with 500 by 500 by 500 these don't have to be even you could just put in a scalar value and it would go you know the same thing if you wanted them all to be uniform and so this is going to make our texture bigger now world position you can apply an offset if you get your world position。

🎼And you add a vector 3 and let's just have a look at this。🎼In real time。

 so if I was to add let's say， 40 in the G， then you'll see that this moved over 40 units in in the G axis or the Y axis。

 I could move it up in the blue axis。🎼And you know this one moved up。

 that one moved up but this one stayed the same because it isn't being affected Export float B is a boolean that's just going to output a four vector instead of a three vector so it's going to have an alpha that's not really that important。

The world space normal。🤢，🎼You can adjust the actual。

🎼Ans that this is getting projected on it's a little bit too much of a rabbit hole for this this video and then we have the projection transition contrast so this is going to you can see here there's a bit of like blurriiness between where each one is projected if I set this to one you can see it's even you know less contrasty I us to set this to 100 you'll see there's very distinct lines where。

😊，🎼Each each texture is projected so you want to do this to taste obviously you don't want it too hard and you don't want it too soft and so when you rotate an object around if it's at specific angles you will get sort of a fade between them so bad luck so you're probably wondering okay this is cool and all like but what's the benefit of this The benefit is？

😡，🎼If you are a lazy prick like I am。🎼You don't actually have to worry about Uving your objects this can work really well for like natural objects so if I had you know a big rock or something I was going to use it to make you know a cliff if I was to start you know mashing all these together and。

😡，🎼You know， doing this and you know， let's put another one over here and we rotate it this way。

 you can see that all of these are blending together seamlessly because you know， from this view。

 the texture lines up perfectly between each object and if we look at it from this angle，🤢。



![](img/be0c12bf3bcb07883ba35a752185356b_5.png)

🎼You know they are they're lining up I couldn't even see where the seam was okay so the seam is here and so this means in your 3D modelling program you don't have to worry about Uving or you know making sure little the textures tile if you know that you're going to be doing this in advance and it also has a benefit of you know you can。



![](img/be0c12bf3bcb07883ba35a752185356b_7.png)

🎼Put anything at any angle， you could even use like different objects， maybe I can grab one of my。

Cliff。Assets。🎼And it is going to line up with this， you know？😡，🎼Perfectly。

 you could also input a normal map， so instead of using the wordline texture node because normal maps have very。

Sort of。🎼Specific ways that they work since they are you know directionally mapped。

 you would want to use the world aligned normal node instead and so what this one's going to do。

🎼Is it's going to make sure that your normals are all functioning properly at each angle Now there are a bunch of other world aligned nodes。

🎼You've got world aligned B worldline normal worldline reflection world aligned texture and they're all used for different things but they all essentially function the same way So that was the world aligned texture and worldline normal notes just to recap they map your textures in a tryplaner fashion using vertex normal worldspace and projected textures using world position it's super useful for having a bunch of objects that you want to share a texture useful for landscapes。

 things like cliffs it isn't gonna work for anything that is moving you know you wouldn't be able to use this on a skeletal mesh unless you you were going for a very specific effect because the texture would stay where it is as the character is moving across the screen or would look a bit funky so I hope that that kind of demystified what this node does if you've already been using it and if you haven't been using this node I hope that you know this is another handy trick that you can have in having your tool belt if you need any help with my tutorials or you've just got some unreal Engine。

🎼In general Jo our Discord weve got 247 support all around the clock ready to help you and if you really enjoy what we do here on the channel feel free to check out our Patreon so with that。

I say goodbye。Goodbye。🎼い？

![](img/be0c12bf3bcb07883ba35a752185356b_9.png)