# PrismaticaDev【中英⚡虚幻引擎开发｜5-Minute Materials】 p15 P15 纹理变化节点 [BV1SwAPzEEHL_p15]

🎼Hello and welcome back to another episode of five minute Materials。

 The show where we demystify every node in the Unreal Engine materialial graph today。😊。

🎼We are looking at the fabled texture Va node。🤢，🎼Let's say we have a texture for it to UVs。

 we're going to be using world position masked in RG。

🎼And divide that by how big we want the texture to be， so we want it to be 500 units for one tile。

🎼And plug that into the Us now if you don't know what I just did there。

 check out this video right here。🎼And it will show you so now if we go into our scene and we plot this on there。

 you can see we have a texture。🎼But you can imagine if this was your landscape material。

 then players would start to notice hey， why are all of the bricks all facing north so what we can do to combat this？

😡，🎼Is use this texture variation node now it does require a height map value。

 so for that we're going to get a texture object。🎼And I'm going to get my wall base colour of which the alpha channel is a height map or a displacement map so the reason we're using a texture object is because this node or material function is actually going to sample this for us Now the UVs are going to be what we wanted before Now this is important。

🎼The mask channel， because I'm using the alpha channel of this texture。

 I need to put one in the alpha channel and put that into the mask channel height mapap influence we can just put a parameter in there。

 set that to one variation levels we'll make a parameter。🎼And the default of that is six。

🎼Variation scale。🎼Is 3。24 Use dither I am pretty sure that's on by default but we're just going to get a boolean and we're going to set that to true random rotation and scale let's just put a boan in there Okay so that's all set up。

🎼It looks like a big jumbled mess， but that's just because I'm very lazy。🎼And the shifted UVs。

 we are going to put them into our UV of any texture that we want to sample。

 so if we wanted this to match up with， let's say we actually use the colour from this。😡。

🎼It'll look terrible with my sales shader， but it's life now if we go ahead and look at it。

You can see。🎼All of these bricks are going in。😡，Seemingly random directions。🎼Which is very cool。

🎼And it was as easy as that now this is a little bit expensive。😊。

🎼Although it does scale pretty nicely so the reason that I say it scales nicely is because in here we're doing five texture samples make that six so this itself we use six texture samples but you can imagine in your landscape the other way to do this。

🎼Would be to basically have a texture that is a cloud noise and you'd sample that in worldspace and basically you'd have a custom rotator and basically you would rotate one of these sets of these and then you would lurp using the noise texture that you provided and this would only provide one rotational variation so you might have the original texture and then another texture that is at 45 degrees to that one so you wouldn't get as much。

🎼And you can imagine if you had to do this for every set of。

🎼Textures it wouldn't scale as well as this one would which just shifts the UVs so I'm not going to go into how this actually works because that would take another 10 minutes but essentially the output of it is just a UV distortion which is really cool okay so I've got a little light set up in the middle just so we can see the texture a bit better and what we're going to do is just start playing around with these variables and seeing what they do so this one is variation scale if this is really small。

🎼You can see that each sort of patch of different rotation。

🎼Is getting progressively smaller and smaller Va levels is going to determine how many separate levels of variation there are。

 so this is at one。🎼There will only be one extra level of variation。

 so you can see these tiles are going this way。🎼And these tiles are about 45 degrees offset。

🎼And they're the only two variations that are going to be there， so this one's straight。🎼45 degrees。

 45 degrees， 45 degrees but then the higher this goes the more different angles you will get from your material so find a nice midpoint I think the default of six is pretty good so the next parameter is the height map influence so if we set the height map influence to zero then you can see the height map that we put into the height map slot。

🎼Isn't having any influence over the sort of blending of all these variations So the higher this hypm influence。

🎼Variable goes。🎼You can see that the height map which matches with the bricks that I've got set up there'll be less points where you can see the dithering pattern here and this will be dependent on what kind of texture you're using so if this was like a dirt texture that you wanted to be randomized you could put this really high but because I'm using bricks if I set this super high。

🎼Then some of the bricks are going to merge into other bricks and if these bricks were all laid around like this。

 then there would be some sort of。🤢，🎼Do it in the middle or something。

🎼So we're just going to set this at one for now so now we're onto the Boolean values。

 so this one is the used diithther function。🎼If we disable this。😡。

🎼You can see it gets rid of those lines that were in between the things， so if we zoom in here。

And I disabled the dither again。🎼You can see we get these sharp lines and these sort of kind of just ugly seams along the variation Now。

 when you' zoomed out， probably not going notice this and keep in mind that it is cheaper to not have the dithering Next one is random rotation and scale。

 So this one。I mean。🎼If you're using this node chances are you want random rotation and scale otherwise if this is turned off it's just going to be changing the position of the texture and kind of varying the tiling of it I guess and the last one is HQ edge comparison so basically this one will change how the height map is sort of calculated against itself。

🎼So this is without it。This is with it。🎼If dithering is turned off。

 this is without HQ edge comparison and this is with HQ edge comparison。Not much of a difference。

 it's a trial and error thing， try it with your texture， say what happens。

🎼So that covers the texture variation node， just to go over it again。

 the texture variation node is a node that varies a texture。

🎼I hope you find this node very useful it's an absolute banger and if you're ever having any trouble with Unreal Engine or you need to know how to do something in Unreal Engine or any auxiliary programs make sure you join a Discord below because we have 247 support unofficial support of course and you are more than welcome to ask any questions there if you really really enjoy what we do here on the channel feel free to check out our Patreon in the links below so with that。

I say goodbye。Goodbye。

![](img/b1216868bd0821043a6e9372ba04fad6_1.png)

🎼。

![](img/b1216868bd0821043a6e9372ba04fad6_3.png)