# PrismaticaDev【中英⚡虚幻引擎开发｜5-Minute Materials】 p09 P9 像素法线WS节点 [BV1SwAPzEEHL_p9]

🎼Hello and welcome back to five minute materials。 The show will we demystify Every node in the Unre Engine material graph。

 Today， we're looking at the pixelix normal world space node。😊。

🎼So let's jump right in if I was to grab the pixel normal world space node。

🎼And plug this into the base color and maybe the immissive we're feeling generous， you'll see that。

🎼Hm， it looks exactly like the vertex normal worldspace node and in a lot of ways they are extremely similar。

 but if we were to go and add a normal map， then you'll see。😡，🎼Hen。🎼Much more interesting， much。

 much more interesting So what this is returning is the normal of the object。

🎼Taking into account the normal map So what can this be used for one of the most useful things about it is using it as a mask for something so if we were to mask this in the B channel being the Z channel being the up and down channel。

😡，🎼You can see that now only our upwards facing pixels are being selected I guess or being masked so the upward facing pixels return one the sideways facing pixels return zero and the downwards facing pixels are returning negative one Now I use this in conjunction with the vertex normal worldspace node so if we were to do something as simple as mask both of these add them together。

😡，🎼And then subtract one because these will combine together。😡。

🎼To equal2 at maximum that's why we're subtracting it by one So by doing this we get the upwards facing pixels。

🎼But only on the upwards facing vertices， not the sideways facing vertices so that's just a quick little trick and obviously you can use this to you know cover your objects in snow or moss or whatever I do this myself a lot for sort of procedurally covering objects so that you know these have sand on top of them but。

🎼Always facing upwards rather than being statically you know textured onto the object there are hundreds upon hundreds of other uses but this is probably the most common one you can't use this to do any vertex displacement well position offset stuff。

🎼So that is one limitation of it but yeah it is a really important node in sort of bringing your game world to life and making it feel as though it physically exists so that thumbs up for today as a reiteration the Pixel normalmal Wellspace node returns the normal in the RGB channel/ XYZ directions of each pixel on the object that it is being applied to so that was a nice and quick one I hope you found that helpful useful educational entertaining as always if you enjoy what we do here on the channel make sure you hit that subscribe button ring the bell and drop a comment below of what you personally use this node for and let everyone else in the comments just so we can spread that knowledge and get as many use cases of this node as possible So with that。

😊，I say goodbye。Goodbye。🎼。

![](img/972c51eedc96e1340e2378faa3d47eda_1.png)