# PrismaticaDev【中英⚡虚幻引擎开发｜5-Minute Materials】 p16 P16 凹凸偏移节点 [BV1SwAPzEEHL_p16]

🎼Hello and welcome back to five minute Ma， The show where we demystify every node in the Unal engine material graph today。

 we're going to be looking at bump offset so bump offset is the cheapest way that we're going to be able to fake depth in our opaque materials and so what we're going to do we're going to grab a texture sample we're going to get a texture of we're probably is like a grid or something。

😊，🎼Just a grid texture so we're going to get well positioned masked in RG and we're going to divide that by how big we want the textures to be so let's just go 500 for now We are going to add another one of this exact same texture。

🎼But before we add them together we are going to get the bump offset node like that into the UVs Now the coordinate is this So what I'm going to do with this one I'm going to multiply it by 0。

5 which will just make it a little bit darker and then we're going to use a max node so when two values are put into a max node it'll just choose the highest one now something that I completely forgot is we are going to make a parameter。

🎼And now the default for bump offset is 0。5， which I hate， I wish it was zero。

 but now what we're going to do is we are going to change this height value。😡。

🎼And you're going to see that it's creating some parallax and so you can see that the bottom texture looks like it has。

Some depth。🎼And you know， we can go really， really big with this and。

🎼Get some really weird effect and obviously you know。

 the deeper you go the the more sort of distortion there's going to be so it is best used subtly you can also go out the other way which is really。

😊，🎼Confusing because it kind of looks like it's floating above the。🤢。

🎼The thing now this isn't the intended way to use this node。

 the intended way I believe is to plug in a height texture so I'm going to use one of my brick samples we're going to get the alpha of that put that into the height and we are also going to get the base color from this wall yep。

😊，🎼And we'll just put that straight into the base color and now if we look at the bricks here。

 you can see there is some parallaxing and so you can see this is the regular texture with no bump offset applied。

🎼And then if we put the bump offset into the UVs， you can see these bricks really start to pop out of the ground a little bit Now this is super super cheap because it's just distorting the UVs So if you're just trying to create a little bit of parallax a little bit of bumpiness then this should be your go to and if we wanted to go one step further we could get our normal map that matches up with this texture and also use the bump offset set for its UVs and then we're going to plug this into the normal。

🎼And all of a sudden we have some very， very convincing。🤢。

🎼Bricks that have some height like you can see here， especially it looks like。

🎼It's actually got hyp to it but if you look at a very very steep angle you can see that it's all fake so just as another little example of what we can do with bump offset so there's a shader in mortal shell which is also an unreal engine game and there's ice in one of the levels and under the ice there are these floating souls floating bodies under underneath the ice and so you can see because I've used bump offset as we move to the side you can actually see parallax between。

😡，🎼All of these。🎼These floating souls so that's just one one little I guess。

 creative use case for bump offset So it is a really good way to create depth and sort of。

🎼Volumeric in your materials and stuff so that's gonna be it for me today to sum it up bump offset applies parallax relative to the surface of the object that the texture is being applied to it can be used to create parallax between two textures that you're adding together or layering on top of each other and the intended functionality of it is to create parallax using a height map for a texture so as always if you learn something new make sure you like and subscribe and ring that bell if you want to stay up to date with every video that I put out about materials or animation or just other stuff in general and if you really really like what we do here on the channel make sure you check out our Patreon below so with that I say goodbye。

Goodbye。

![](img/c45fcda52a7dedc6e1809e2f3aeb9d0c_1.png)

🎼。

![](img/c45fcda52a7dedc6e1809e2f3aeb9d0c_3.png)

🎼う。