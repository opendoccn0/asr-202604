# PrismaticaDev【中英⚡虚幻引擎开发｜5-Minute Materials】 p31 P31 顶点插值器 __ 优化大师 [BV1SwAPzEEHL_p31]

🎼Hello and welcome back to five minute material to show where we demysify everything I forget how the intro goes today we're going to be looking at the vertex interpoator node now this one's a very mysterious node。

😊。

![](img/9684b776949f347ffa76840f113bf08c_1.png)

🎼And it is actually。🎼Very， very interesting， it can do a lot of different things so。😡。

Let's jump into the session。🎼And you can see here on our test object。😡，🎼We have。

🎼UMe giving everyone run a thumbs up when we plug these in to the vertex interpoator node。

 they are going to。🎼Kind of die， so let's get this。😡。

🎼And get our vertex interpoator node now it's one of the very few nodes that is this color。

 it's a very special node， this kind of bronze color。😊，🎼And if we do this。

 compile it and now we look at our。🎼Thing ice？🎼It's an absolute nightmare and you can see with this cube。

 it just looks like pot shit with this character， it's again。

 it doesn't look anything like it used to。😡，🎼But what is actually going on here？😡。

🎼Is that we are actually。🎼Running this at the vertex stage using some extra data that's on the vertices so using a vertex interpoator actually uses up one of your available UV channels so with static meshes you have up to a UV channels so you know you can use kind of overlapping UVs but with a different kind of layer I'm not even going to try to explain it but basically it just uses a UV channel in order to move something from the pixel stage to the vertex stage let's see why this can be useful first of all it can increase performance so if you think about a texture that's running at the pixel stage then for every pixel on the screen here。

😡，🎼So for example， if we， I don't know， take a screenshot and we crop it and and we see how big it is so we go like resize so this is like 350 by 350 pixels which is that's like 120。

000 pixels I think it renders in like groups of four or something so maybe it's like，🎼30。

000 times that it has to。🎼You know， kind of。🎼Figure out what's going on， however。

 if this was vertex interpolated。😡，🎼Now the pixel stage isn't going to be doing any of that stuff。

 it's going to be calculated per vertex， which means for this object which is 550 verts。😡。

🎼It's only going to be running this 550 times as opposed to I don't know，30。

000 times now that's not a very technical explanation， but I hope it kind of，You know。

🎼I hopepe the vibe is there now obviously there probably is some overhead with actually using this in the first place but more often than not it's going to be a big a big juicy gain a big gain of juice so you're probably thinking well this is kind of you know it kind of fucks up the texture doesn't it if we were using something with a higher vert count it would be higher resolution which you can kind of see by this cube it's just the corners whereas this sphere has you know you can see one。

2，3，4，56 blah， blah blah where can this be useful well if you are using solid colors？😡。

🎼This can be a nice little juice game， so if we had like green。🎼Instead of calculating， you know。

 green for every pixel， this is now green for every vertex， technically more performant。

🎼Now I use this in my character shaders a ton， so if we look at my characters we actually use vertex interpolation for kind of layering the colors on top of one another and then we use one texture sample to actually blend between them so you can see here you know the difference between this colour and this colour is per pixel but the actual colors themselves are per vertex so in practice that would essentially be。

😡，🎼You know， we've got some color stuff going on， but we can vertex interpolate。

🎼Both of these or whatever's going on and then。😡，🎼Lurp between them using a texture clouds。🤢。

Checkuck that in there。🎼putut that in base color I chuck it in the immissive as well and so now you can see we're blending between two vertex rendered colors with a pixel stage。

🎼Texture so in my。Character Gia， megachad material。🎼We do a lot of。

 we basically do like a procedural atlas， however， this is all running on。😡。

🎼Vertex and then later on it gets blended between using。😡。

🎼You know a bunch of textures and noise and blah， blah blah blah blah so another weird quirk I guess that you can use vertex Interpoator for is with instance objects so you might have seen with you know foliage and you know instances and that kind of stuff sometimes you'll go to use a node like pivot point to do some sort of offset mask or something but it will be acting as though you know the actor is one big collection of things which it is so for example if we go into our foliage painter。

😡，🎼And we're just going to paint some stuff。Then we're going to put some。

🎼Over here where it's like lower lower down and then we're just going to go to this material this little setup here is getting the world position of each part of the foliages then it's getting the pivot point and subtracting one from the other divided by some number is going to give us a gradient between the bottom or the pivot point and you know however high this number is so there should be a black and white gradient that is 200 units high So if we hit。

🎼Okay， you can see here in the preview window it looks， you know， how we would expect it to。

🎼But you can see with our foliages， our foliagess， the gradient is going between the entire instance collection。

 that's just because that's how it runs at the pixel stage。😡。



![](img/9684b776949f347ffa76840f113bf08c_3.png)

🎼However， if we grab this and we eat it into a vertex interpoator chucking it into the base color。

 then。😡，🎼We will get a gradient that is per instance this can be super handy now keep in mind。😡。

🎼With the well position offset stuff that I am doing for the trees。

 you don't actually need to use a vertex interplaator because anything you put into the well position offset is being done at the vertex stage anyway so this example here is only kind of applicable if you wanted to visualize the mask you know of your well position offset or if you wanted to do some sort of。

😡，🎼Pixel stage effect。😡，🎼On an instance so you know if we wanted to color these based on a world space gradient from the pivot point of the meshes so basically to recap what is this useful for well it's good for performance。

 it's good for some particular effects in terms of performance it is just moving instructions from one stage to the other rule of thumb the vertex stage is always going to be multitudes cheaper then the pixel stage so if something doesn't have to be pixel accurate。

😡，🎼It's better off in the vertex stage so as always if you found this video educational and or entertaining make sure youre comment。

 make sure you subscribe like YouTube stuff if you do want to support monetarily you can do so through Patreon for as little as $1 per month and if you need help with anything Unalga devev/3 related join our Discord server which is always in the description。

😊，🎼If you do want to see me doing these live on Twitch and developing Prismaticica and other games。

 follow me on Twitch。tv/prirismatica devev and just a quick shout out to all of the patrons who make this video possible so I guess with that。

🎼We say goodbye。Goodbye。🎼，🎼，🎼。

![](img/9684b776949f347ffa76840f113bf08c_5.png)