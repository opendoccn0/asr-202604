# PrismaticaDev【中英⚡虚幻引擎开发｜5-Minute Materials】 p45 P45 使用DDX_DDY的程序化法线（及更多！） [BV1SwAPzEEHL_p45]

![](img/9ff94f098c9c5b06f4178d10fae1c5e6_0.png)

🎼Hello and welcome back to5 minute Ma， the show where we demystify every node in the Unreal Engine material graph today we are talking about DDX and DDY Now what is DDX what is DDY how do you even spell that so DDX and DDY are the partial derivative or we really need to know as you know as lay people？

😡，🎼Is。🎼What does do what it does do Let's just focus on DDX。

 which is going to be using the X screenspace coordinate so the side to side left to right if we make a new material and we put it on this cube and let's just get a texture so let's get a texture of these these flower petals you can see that this is white and this is black。

😡，🎼If we put this into the base color， then you see we have。😡，🎼Black we have white However。

 if we plug this black and white value into the DDX node。

 then you'll see it does something kind of funky， you can see there is this white outline on the right side of our little flowers if we actually absolute this then you'll see that there is actually a negative value on the other side so。

😡，🎼There we go Now what is this actually doing so imagine that we have some pixels and in the case of our flower texture。

 it's pretty much just a white texture which has some black values in the middle。😡。



![](img/9ff94f098c9c5b06f4178d10fae1c5e6_2.png)

🎼Let's ch a little 0。5 here just just for you know a bit of fun bit of fun so what the DDX DDY functions are going to be doing is telling us the difference between the pixels going from left to right or top to bottom or it might be different in unreal because of you know unreal does some weird rendering stuff with like coordinates and whatever。

 blah blah blah blah blah so let's start with the top left going from one to one。😡。

🎼Is zero and then going from one to one zero， one to1 zero1 to1 zero keep mind this is just the DDX going from left to right and so then this next line going from1 to zero is going to give us negative one then going from zero to zero gives us zero。

😡，🎼Then going from0 to  one gives us positive one and then we're off the edge of the screen but we can presume that it'ss more ones。

 you know， off the edge so that would then go to zero and then down this line we're going to go 1 to 0 that's negative 1 again 0 to 0。

5 is going to be 0。5。😡，🎼0。5 to1 is also going to be 0。5。😡，🎼And then one。

 you know presuming we've got more ones blah， blah blah and then down here it's just000 and zero oops I' just realized that's supposed to be zero because the ones continue on blah blah blah so if we just go and we color all of our zeros in as middle gray and then we go to the one that can be you know white and 0。

5 can just be you know gray this can just be black although if we absolutelyd like we did just previously these would become white so you can see that we have this white color。

😡。

![](img/9ff94f098c9c5b06f4178d10fae1c5e6_4.png)

![](img/9ff94f098c9c5b06f4178d10fae1c5e6_5.png)

🎼On either side to the left and the right of our black value so remembering that our flowers were black and the background was white going from zero to one gives us a value of1 or just a positive value if there's a bit of gray in the middle and then over here these were negative we can also just visualize that if we just add1 and divide that by2 smack that in there so you can see these dark values represent the negative values the gray represents no change in luminosity and the white value is the increasing values now you might notice that this kind of looks almost a bit like a little bit like a normal map and if we actually got the DDX and the DD Y and we appended them together X Y。

😡。

![](img/9ff94f098c9c5b06f4178d10fae1c5e6_7.png)

![](img/9ff94f098c9c5b06f4178d10fae1c5e6_8.png)

🎼The fucking。

![](img/9ff94f098c9c5b06f4178d10fae1c5e6_10.png)

🎼zero no fuck we just ch that in， then you can see we have a normal map。🤢，🎼With silent G。

 so one anomaly that you might run into when you're using this node。😡。

🎼I if you have something that has some like gray values in it so let's use like a cloud noise texture and let's just pump the strength of this up so you can see here we've got this nice look normal map sort of thing without you know derived from our cloud noise texture however as I zoom out you can see that it kind of gets more and more strong and it also just looks super pixelated now the reason for this is as we look at it you can see that there's this white part here there's a nice like gray gradient and then there's black here but as we zoom out those gray values kind of disappear and because it's screen space。

😡，🎼You know partial derivative from left to right， pixel by pixel then the values are greater we get less of those steps from 0 to 0。

1 to 0。2 and it's basically just going straight from 0 to 0。

5 to1 that's why as you zoom out and as you zoom in the effect becomes more and more。😡，Bad。Basically。

🎼Now another thing you might notice when you're using DDX and DDY is that everything looks。😡。

🎼Kind of pixelated so pixels are always rendered in a two by two segment called a quad and pixels。😡。

🎼Can't actually really you know compare themselves to anything outside of their own quad so in practice what is actually happening is we're actually just measuring the difference within one quad。

😡，🎼Of the top left to the top right， that's our DDX function and the top left to the bottom left and then that will actually give us the value for all for。

😡，🎼Pixels so we never actually use the bottom right pixel and so the value returned by these comparisons fills the entire quad with just one value so we end up with a very cose。

😡，🎼Measurement？

![](img/9ff94f098c9c5b06f4178d10fae1c5e6_12.png)

🎼That kind of looks like it's at like half resolution or quarter resolution so that's why everything looks like it is quarter resolution compared to everything else on the screen It does take the textures mappingping into account。

😡，🎼Um， but it itself doesn't mip， which is why we get this。😡。

🎼Crazy result from a distance you might notice that in unlit mode where there's no aliasing or anything whatsoever that this。

🎼Look super pixelly if you if you are in like regular lit mode the you know the alien are saying will you know make it look a bit I don't know smoother blurer all right so you can see here we've done our silly little screen space normals derived from the screen space partial delivery delivery partial derivative but you'll notice that you can see these bits down here are highlighted and these bits are shaded but as we move around in a circle you can see that the shading is also changing and that is because as I said before we are in。

😡，🎼Camera space we're in screen space so in order to get our derived normals into tangent space。

 the best way that I've found to do it is to put a zero into the Z。😡，🎼Now。

 the only reason we're doing this is so that we can then use the trance form node。

 which only takes in a three vector。😡，🎼We're going to go from view space to tangent space。😡。

🎼Then if we put that into the null， you'll see that it gets a bit angry because there is no B value。

😡，🎼Or there isn't a proper B value， so we're then going to mask that and then we're just going to append one into two our。

Now dude dad。🎼Bm bam。🎼We do that。🎼Everything looks decent and we're going to put this into there and you can see now that these normals are still shifting around。

 and that's because I forgot a very extremely important step， which is really dumb。

 but we need to flip the X value around。😊，🎼Um， so it's showing us the right to let its。

 it's to do with like the way that。🤢，🎼You know， the the UVs are like zero to one the b anyway。

 this looks good now we've got like this this nice。🤢。

🎼Like pink here and the pink is always there and the blue is always here and the highlight is always here and the shadows here。

 no matter what way we look at it， we now have some tangent。🤢。

🎼Space normals derived from a black and white texture mask All right。

 so with our little Schmobly doubly。😡，🎼We still have that issue from before。

 which is when we zoom out， this gets like giga Str。😡，🎼U and as we get really close。

 it gets giga weak Now the way that I've opted to do this is just to get world position。😡。

🎼And then get the camera position。🎼Here and position wel space， we're just going to get distance。

 so distance between。🎼The world position and the camera position。

🎼We are going to divide that by 100 so that it's less impactful this is just a magic number。😡。

🎼But you know， I am a magic number and then we're going to add 0。1 so that we cannot divide by zero。

 so we put this into here that into there and essentially now we're just going to be。😡。

🎼Dividing or lessening the strength of our you know， normals as we get further and further away。😡。

🎼And then we're going to slightly increase it as we get closer and closer。

 so if we look really close， it gets really strong if you're finding that it's too strong up close。

 you can just adjust this kind of minimum value。🎼And then as we get further and further away。

 it will fade itself out until it is nothingness if you're finding it's fading itself out too much。

 you can divide this by a bigger number。😡，🎼And。🎼And I mean， in essence， we now have our。

🎼Normals from a height map or know a black and white mask。

🎼From any distance and it's it it's quite simple， quite simple to set up and very useful Now there are some other functions called perturb prepare perturb normal Hq and perturb normal。

😊，🎼P perturb。😔，🎼Normal HQ。🎼And you' got to like do this into there and then there and then into there。

 and then you get this into there and then this is the。🤢，🎼World space normal。

 which you then transform from world to tangent bam。🤢，Bam。🎼And then if we plug that into the normals。

 you can see that there's not really any difference aside from ours being slightly stronger so we can just like turn that down a tiny bit。

 let's like switch between them。🤢，🎼Yeah， not really different， the only difference is that this one。

🤢，🎼Results in 140 instructions and the version that we did just earlier results in 130 instructions wow we saved 10 instructions an instruction count is so important blah。

 blah， blah blah， blah anyway。🎼This one here， it's kind of just like black magic。

 it does DDX and it does the thing and then in this one it's like you know。

 DDX DDY again from world space so it's recalculating the normals。🤢。

🎼If it's doing well position DDX DDY other then it crosses that it just like it just uses a lot more stuff it does a lot more calculations Oh no my landscape oh no my landscape is red all no my game something something right so if we took all of this stuff and we just collapsed it into a function I've called mine Priz normals from DDX DDY you can see that we've just got everything from before。

🎼And we output it here。🤢，🎼And we can now just get any black and white value and just get normals from it。

 which is。🎼Fantastic， so why would we want to be deriving our normals from a heighte map or from a black and white value well the main？

😡，🎼Draw for me is that you can do some procedural texturing and generate normals from it so if I got some s waves and we were modulating the text coordinates in I don't know the our channel and we just chuck it into the Sy boy period can be 0。

25 so we're going to have like lots of black and white lines like this we can then get our DDX normals DDx blah blah blah blah blah chuck that in there。

 put that into the normals and you can see now that we have normals a normal map。😡。

🎼From something that we don't even have a texture for this also works if you are combining textures or adding contrast to textures。

 so for example if I get these clouds and we put these clouds into this cheap contrast node and chuck it up to 10 or something and then we put that into our doad and so what you can see is that we're getting normals for the resulting texture modification or you know the resulting result。

 the resulting result so this is a really good way to get normals where you usually wouldn't be able to。

😡，🎼You can imagine this being really handy if you were doing like a cloud you know panning cloud generation texturei doad so we're just going to get like two cloudies and we're just going to make them pan so you can see now we've got our two clouds panning over the top of one another and then we're just adding an offset and then doing some contrast but then we are calculating the normals from the result of these two textures being combined so you can see that as they kind of combine and make these extra little you know clouds at the edges and whatever the normals are all being calculated on the fly and this is very cheap because the DDX DDY value pretty much just is readily available for the pixel shader you know to eat up so yeah this is it's a super duper handy note I'm a big fan of it and just as one more example where this。

🎼normal map derivation can be really handy so I using things like flow maps which I talk about in another video called introder flow maps coincidentally but you can see that this foam it's a combination of a bunch of different textures they all get added together and blended and uses distance fields and all that good stuff and then we can use the DDX DDY method to give the foam a little bit of bumpiness a little bit of depth so if we go to world normal view mode you can see that the resulting foam can have its normals derived which is super du handy let's imagine for a second that you are doing some kind of gna wave or whatever I'm just doing a procedural noise node 3D noise it's just like panning downwards and I'm just using that to do some upward deformation this could be like sine waves this could be gna wave calculation whatever whatever The point is if you're doing world position off。

🎼set effects you will notice that the normals do not update and if the normals do not update then the lighting do not update so if I just put in a color you know blue like the ocean then you can see that this looks completely flat if this was casting shadows which I probably wouldn't want it to be because it's like super glitchy and whatever then you would see some shading but that's just from cast shadows which is why it looks like super pixelly and it's super buggy I'm not a big fan of it so I'm just gonna to put this back to single layer water but without cast shadows this would just look like a flat blob so we have this wave generator wave WPO thingimig we're doing that up and down in the Z direction and that is going to our well position offset what we could do is get this well position offset value and just put that into the scalar input。

🎼Our normals from DDX DDY this is going to be going from like you know0 to 100 and like negative 100 and whatever it doesn't really matter but we can just get this and chuck that into our normals and you can see we now have a result which is calculating the normals from you know our completely procedural combination wave generation thing of magicji Now one thing to keep in mind with the method that I'm doing which is slightly cheaper and simpler these might not be a00% correct as in like this angle you'd have to do like crazy math and stuff you can probably use the perturbed normal HQ function it would probably work better and this may or may not be more accuratecurator that looks pretty much right So if you need high quality calculated normals especially if you're doing something like well position offset where。

😡，🎼You know this needs to actually be accurate to what is happening You'd want to use this one here。

 the perturb normal HQ with all the magic that it does under the hood but if you're just worried about textures and applying textures and stuff then this cheaper version may be sufficient for your you know your style of game and as you can see with our wave example the normals are being updated or calculated so this is just a really good way to get the normals back when you're doing you know well position offset effect so the other thing to keep in mind with this effect is it will only actually give you the correct normals for WPO if the WPO is only in the direction of the vertex normals so previously we were just doing it up and down and that's because this plane was just facing straight up so it didn't really matter but you're just gonna to make sure that you're using the vertex normals to do the default。

🎼So that if we look over and do this like on its side you can see that you know these bits that are now supposedly facing up they look like the up facing you know up dogg so just another thing to keep in mind Allright one last little thing that I've used the DDX DDY nodes4 is for some really scuffed edge detection or like edgewaretering so this is our you know we're starting with this this is a mega scans asset the geometry is a little bit all over the place but what I've done is we've gotten the vertex normals so we're looking for the difference from left to right of the vertex normals in view space we then get the R normal Chucket DDX we get the G normal DDY we're going get the absolute of them so we just get this red one and we put this into the base color you can see。

🎼this so like in this crevice the difference reading from left to right on the screen where the normals essentially changing at a steep angle is white and same would go for any outer edges and whatnot you could not do the absolute so that like the cavities would be a different color to the edges anyway so we're doing that in both directions within adding them together this is just a strength value you'll see what it does in a sack this is just our you know regular old camera distance hack nice and cheap to like make it so it's not as distance dependent and then I'm just getting a noise texture and multiplying the result by that texture and then we just add some contrast and then we're just going to use that to lurp between two colors and then you can see we have some very kind of scuffed polygonallook edge wear obviously if this is used a lot more subtly than。

🤢，🎼you'll have better results especially if you use more texture to kind of noise it up and whatever but you can see that it is it's getting something done which means that you know ideally you would want to be baking in this kind of detail to like the vertex color or potentially if you hate having disk space you would make a new texture for this and then sample another texture just for the edgeware for every single model that would need this thing but this method it's kind of quick and dirty it's not perfect because you know the way that DDXDDY works it doesn't seem to be able to access like the smooth normals so if we just like looked in world normal and had nothing plugged in you'll see that the normals are all smooth but DDXDDY doesn't seem to pick up on that you might be able to dig into theturb pertubi boy and you know do it all from there。

🎼But it's a lot， so I'm just happy with my my little scuffed version。

 I don't really need much else if you do need more than that， then start my problem。😊。

🎼Now with our edge detection stuff it seems like the vertex normal is actually really quite stable and I think what's actually happening is maybe at the point of the vertex it's doing you know DDX DDY sample and then applying that you know kind of to the the whole vertex I'm really not sure but。

😡，🎼As an addition， we can also try using the Pixel normal worldspace。😡。

🎼Which is going to give us a very kind of noisy crazy result we might try tone it down a little bit You can see that we don't really get the。

🤢，🎼you know the kind of edge， the edging we could also try using our normal map itself。

 so we're essentially getting you know the curvature like the edges and cavities from the texture that we're using again it's not perfect and it is still quite shimmery and unstable so I would recommend if you're using you know either pixelix normal or the texture itself。

😡，🎼To just add， you know a small amount of it， maybe like 10% pixelix or normal that way， you know。

 you can get a little bit of extra stuff going on。🤢。

🎼But it isn't going to be like completely overbearing and that should help fill in some of the。

 I guess like the pixel cavities。🤢，🎼And you know， pixel edges。

🎼Instead of just the the vertex edges and so again， you can see that in onlit mode。

 it is super shimmery， super noisy， but you know when we're in lit mode and we've got temporal antialliasing and all that kind of stuff。

🎼tThen it kind of chills out and we are left with a decent result So just a you know quick dirty edge detectiony sort of dod very handy very cool it's a nice little bit of spice and it means that you know you don't have to bake it to all the models and that kind of stuff so I can just swap this model out with a different one you know quarry Cl 07 whatever whatever and you can see that the edgeware it's still there if we go to a different different one you can see it's got edgeware so it is procedural and it is quite cool as they would say so。

🎼There we have it， DDX， DDY， Dd's nuts。😡，Did easy。🎼That one's not real I hope you enjoyed my few little scuffed examples keep in mind I am no expert。

 I haven't really used this a ton but in essence DDX is giving you the difference between the left and the right pixel and you can use that to generate normals you can use that to correct normals on you know vertex normal based will position offset effects such as gsna waves or just s waves or any kind of。

😡，🎼You know Flobbery blobby and lastly you can also use it to do some edgeware Now my edgeware version is like supers scuffed someone out there may have a more robust version that can somehow get the smooth normals with the DDX DDY that person is not me one thing I did think of is that if your model was using object space normals so you essentially bake the world normals of the object into the texture and then convert that on the way out and whatever whatever you could use those normals as long as they were like smooth normals to do edge detection on the fly but at that point if you go into that trouble you may as well just like bake the edgeware mask into the vertex color or into another texture and then obviously you'd have more control over it and all that kind of stuff with the DDX and DDY you don't really get。

😡，🎼much control over the size of things because it's it's just the you know left to write pixel or pixel Quad values so if you've got a texture that is just pure you know it's a white line and then a black line you're not going to be able to kind of smooth out a normal between them what you get is what you get speaking of what you get don't forget to like and subscribe and if you do want to support these videos monetarily you can do so through the Patreon for as little as $1 per month which is always in the description of the videos as always thank you very much for watching and with that。

😡，We say goodbye。Goodbye。🎼，🎼。🎼。🎼。🎼，🎼。

![](img/9ff94f098c9c5b06f4178d10fae1c5e6_14.png)

🎼。