# PrismaticaDev【中英⚡虚幻引擎开发｜5-Minute Materials】 p26 P26 对象枢轴点 [BV1SwAPzEEHL_p26]

![](img/a27abf4555cf5410cfd82cbf18b392a5_0.png)

啊。🎼Hello and welcome back to five minute Ma the show where we demystify every node in the Unal Engine material graph today we' having a look at the object pivot point node now if you have used this node before I can absolutely guarantee you that in this video you're going to learn something new about it so let's get started with it what is this node or you can see that it's actually a material function。

😊，🎼And basically all it does is it gets the zero point of local space and converts that into world space。

 so if we were to have a look at my little diagram that I drew earlier here。

 we have our object pivot point which is right here。

 you know it's local space up here might be 100 or 100 over here。😡，🎼Sorry that was my peacock。

 but in worldspace so this is our world origin over here。

 then these values are completely different so basically we're just saying let's get the object pivot point or its origin point。

😡。

![](img/a27abf4555cf5410cfd82cbf18b392a5_2.png)

🎼What is that in world space How can this actually be used well one way that I've been using it recently which has been super super handy for me and my endeavors is actually using this node to propagate the color of a texture at the pivot point throughout the entire mesh so for example you can see I've got a weld aligned texture here you know this circle is inheriting the entire texture you know based on its absolute weld position but if we instead plugged in the object pivot point。

😡，🎼Fuck I did the wrong one， but if we instead pluglged in the object pivot point then you can see that this circle here it's a solid color this three dimensionmenal circle you can see it's a solid color and as I move it along it actually changes color based on what part of the texture it's on top of if I move to this blue bit over here the circle will become blue basically kind of reading from the pixel at the location you know wherever it's pivot point is and obviously I'm only doing this in R andG or the Xy axis so moving it up and down isn't gonna do anything so this could be kind of handy if you were doing like some runtime virtual texture stuff。

😡，🎼And you know you were using that to propagate up to you know let's say a bush or something。

 so obviously my grass inherits from the runtime virtual texture for its color but let's say we wanted this bush here to be the same color as the ground underneath but we didn't want that color to change across the leaves so you know we could make it green throughout the entire bush not brown you know towards the path and I also use this in my foliage bending system so if we actually go to this bit up here。

😡，🎼And we go to the pivot point。🎼And we get this ahuh。🤢。

🎼we put it into the base color we also have to vertex interpolate this and this is something that I'll be covering in just a second and now we have a look at this。

 you can see that when I run into this foliage I've got black being it's not bending out of the。

🎼W and white being that it's fully affected but you can see that it's actually happening per object。

 it's not like per region of the object it's the entire object all at once is lighting up and you know bending out of the way and so the alternative of that is this here and you can see that the leaves get all really stretched when I kind of。

😡，🎼runun through them and they're all squishy and bendy and you know it's not really the effect we want and you can see these kind of smooth gradients on each object as I walk through them which isn't ideal for interacting with them it is ideal for some bits like you know these bushes here we want to be able to push them out of the way per leaf but for taller foliage I want them to all bend you know uniformly so that's one use case that I'm personally using this note for the next thing we're going look at。

😡，🎼is actually using the pivot point as a mask like kind of like a bounding box UV mask。

 but for individual instances so let's say we have an object this is a bush but obviously without the alpha and stuff and let's say we want to make a mask from bottom to top in in this material so what we could do in most cases is get the bounding box based UV node。

😡，🎼And if we just plug the B in B is the Z axis， if we just plug that in here。

 you can see that we get a gradient from zero at the bottom to one at the top of the bounding box and now this is a static mesh you know I can do this and it's pretty。

😡，🎼Pretty good， we could use this to， I don't know， multiply by 100 and。🤢，Make Flight 3。

🎼And put that in the X axis and then use wheel position offset。🎼And that will， you know。

 kind of bend them this way， but this can get very iffy。

 very quickly if we were to actually place these with。😡。

🎼What the fuck if we were to actually place these with the foliage tool because a foliage tool is creating instances of a mesh。

 so if I placed this foliage here，😡，🎼You can see， you know， it looks basically fine。

 it's doing exactly what we told it to before， you know， with that gradient。

 but then if I was to place one up here，🎼You can see that this one's changed and if I do it down here this one's changed and you can see that their you know their well position offset is changing and that kind of thing if I put one all the way up here again it's going to change and that is because the bounding box actually encompasses all。

😡，🎼Of the objects within the instance so the bounding box in this case is like you know this big so you can see that here we've got black all the way down here and then the one that's at the highest point is white so this just simply will not do if instead we created our mask using the pivot point and we position and we mask both of these in B b being the Z axis and then we will subtract one from the other now I might just have to brute forces because I can't remember which gets subtracted from which so this is basically going say this point。

😡。

![](img/a27abf4555cf5410cfd82cbf18b392a5_4.png)

🎼Here on this mesh is this many units in the Z axis away from the pivot point。😡。

🎼And then what we can do is divide this by a number。😡。

🎼hi we're going to call foliage max height divide by that and put that into the base color。

 so evidently I've screwed this up and it should actually be this way。

🎼And there we go cool so we now have our black at the bottom white at the top based on you know this max height that we've set up so it is something that you kind of have to I guess balance manually you know you have to say okay well this foliage is 100 units high but if we actually go and look over here you will see we're still running into that same issue with the bounty box now what we actually have to do if we want this to work for individual foliage instances is get the pivot point at the vertex stage so we want to get our vertex interpolaator and if we just plug that into there。

😡，You will see。🎼If I fucking set this correctly。🎼That we have our pivot point gradient actually working once again and so you know we could balance that to thearrow or whatever and now per instance of this foliage。

 we have a gradient which you know maybe we have some tree sway and we only want them to sway you know more at the top than at the bottom but we're using foliage so we can't use bounduning B UVs。

 this is what we'd be doing instead if we do want to do something in the well position offset。

 you don't want to use the vertex interpolateator node we might actually just put that over here。😡。

🎼And。🎼Bing that into there so we still get the color representation but now we're using the well position offset blah blah。

 blah blah blah so if I just put a parameter in here Co and now I can make each of these little bushes you know do their own thing based on their own pivot point location so this can be super super powerful I've been using this for my wind system like for all of my trees so if I put the wind intensity up you know you can see all the trees you know blow over in the wind they're all getting pushed by the wind and stuff that's using object pivot point and a maximum height and that kind of thing if you want to learn how all of this wind stuff was done you can check out my wind tutorial video here and when you get to the point in that video where we use the bounding box UV as a mask you can instead use the knowledge that you have gained in this video。

🎼And。🎼Have a setup like this instead and another thing to keep in mind with the pivot point is if you are using it to do world position offset stuff you don't need to use the vertex interpolaator it will just obviously do it at the vertex stage and it will do it at the pivot point of each instance so it's only when you're doing you know pixel stage stuff like base color metallic specular roughness amissive normal all that kind of stuff that's the only time that you'll need to use the vertex interpolaator when using the pivot point with instance foliage or instance meshes and stuff I reckon that's where we will leave it for now and if you did find this video educational or entertaining just make sure that you hit the like button and subscribe for upcoming videos if you do want to go one step further in helping out this channel you can do so for as little as 1 per month in our。

🎼is linked below you do have any more questions or you need help with anything make sure you join our very friendly and helpful Discord which is also linked in the so I guess with that。

😊，I say goodbye。Goodbye。🎼Oh， if long last， I'm free， give me the stone butter。



![](img/a27abf4555cf5410cfd82cbf18b392a5_6.png)