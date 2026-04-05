# PrismaticaDev【中英⚡虚幻引擎开发｜5-Minute Materials】 p35 P35 光照函数 [BV1SwAPzEEHL_p35]

🎼Hello and welcome back to five minuteute Material， the show where we demystify everything materials。

😊，🎼Unreal Engine today we're going to be looking at light functions Now these are again another very mysterious feature that a lot of people don't really realize the power of essentially it's a material that can be put on a light source so you can see here I'm using well I'm using multiple light functions to put my big ugly face on a building。

😡，🎼So we're going to look at how I actually achieve this and what we can actually use light functions for in the first place。

 so let's start by creating a light function Now the way we do this a light function is actually just a regular material we're going to call this tutorial light function。

😊，Tutorial light。Fuckunshin。🎼And we are going to go to material domain and set it to light function Now you'll see all the inputs are grayed out except for the omissive color which is exactly what we want What we will do let's just grab a texture let's just grab this pattern here definitely not a a mu album cover let's tile this in worldspace so we're going go world position mask in X Y so from top down and we're going to divide this by we go200 unit so each tile of the texture will be two meters so we've now created a basic light function and the way we actually apply this is we are going to go let's go to our directional light so like our sun light and we're going go to the light function light function material and we are going to put this on there now you can see straight away we've got some wacky some wacky。

😊，🎼Stuff happening So what this is doing is it's actually choosing places to emitmit from the lighting pass from this light so these bits in here those are the exact same as though you know the directional light wasn't visible at all so if we actually go to directional light we go to effects world if we turn it off this part here isn't changing color like in the middle you can see if we go right here。

 we turn it off。😡，🎼Nothing changes except for the bits that were lit， it's lit。

🎼So you might be thinking hey， this is kind of a really obscure and a really niche light function what can we actually use it for and I'm glad you are one thing that I use light functions for is to kind of fake cloud shadows so let's just go back into this one instead of using these these scary fells we're going to grab some noise we're still going top- down projector I mean you could project it from the light source itself but just for the sake of simplicity we're just going to do this what we will also do is make a duplicate of this one with a different tiling I don't know maybe 800 or maybe like 2000 or maybe 2731 and then we are going to add these together and then we're going to divide it by two。

😡，🎼And then we're going to apply some。🎼Contrast Now this is kind of similar to a height lup which I have a video on Also if you've seen my video about particle materials where we kind of do some some noise stuff and make like fire particles this is essentially the same method the other thing we're going to do which I've forgotten to do is actually pan we're going to use a panner so're just going to chuck some pans in here this would be like the direction that you want the clouds to to move we're just going to say 0。

1 and 0。12 and like 0。002 here。🎼I feel like these should be going before the divide。

 but we can edit out me fucking everything up that's no biggie final compilation someone should make a movie。

🎼A horror movie about Unreal Engine？🎼calllled final compilation All right so now if we look at our scene。

 you can see we have these clouds rolling overhead。

 they're very dark and they're also quite contrasting。

 not very realistic so we can reduce the contrast a bit。😡，🎼You know， like this。

 the other thing we could do is。🎼Add a clamp or like a reverse multiplier I'd probably go with a reverse multiplier just to keep those nice gradients so we will get this we're going one minus it to turn it upside down then we're going to multiplyier it which is going to change the kind of luminosity scale of it and then we're going。

🎼Turn it back up the right way after we've multiplied it， which means as this approach is zero。

 it'll kind of approach。🎼Late maximum brightness so now if we have aganda as this goes to zero。

 the like the cloud's strength gets reduced。😡，🎼Yeah I mean look there you go that's it that's that's one thing that you can use a light function for So another thing that we can use light functions for is for point lights or spotlight or anything like that so what we're going do we're going to darken our scene a little bit all the way and we are going to grab a point light I'm just going yield it into our scene let's make it like really bright just for the sake of you know being able to see what it's actually doing we have a point light which is a light that emits from a point well let's grab another material this one's gonna be called tutorialial point light function and what we'll do is just again look up light function I'm just going to eat that onto there it's not doing anything at the moment because it's an invalid material type so we're going to go to material domain。

😊。

![](img/8c6b04590213c326011de6e055ef1f2b_1.png)

🎼Light function so if we just put in a texture using like the standard you know text coordinates with a point light it will actually kind of radiate it outwards using like this sphere is a pretty good approximation of you know what's going happen imagine that this sphere is like a lamp shade that is on the point light and so yeah you can see that's like the kind of it's like a sideways sphere by default so you're probably thinking okay what what again what can this actually be useful for well I'm glad you are something that I really like to do with my my point lights is to get a noise node or even use a noise texture if you are so inclined it's probably more performant to use a noise texture that you're already you know sampling elsewhere and we are going to use a constant of000 this will actually just be a00。

🎼And then we are going to add time to this coordinate。

 essentially what we're doing is we're using a texture and we're kind of reading from a single point on that texture。

 if both the X and y axis are the same kind of scale。

 then we're just going to keep repeating over the diagonal。

 whereas if we make one slightly more than the other， we're going to end up you know doing this。😡。

🎼And it like will kind of loop back you go what I mean we end up covering the whole texture so we are just going to very slightly。

 we're just going to offset one of the directions before we chuck it into the adder so this is like this is like a ghetto pan this is like what a pan is under the hood and then we're just going to have a multiply here which is going to be our flicker speed。



![](img/8c6b04590213c326011de6e055ef1f2b_3.png)

🎼And we've just got a random noise texture once again we hit save compile， we wait like 50。

000 minutes and now we have a look at our finger then you can see we kind of get this random flickering like a candlelight or like a campfire and this is all just being done on the GPU you know in the material itself rather than needing to like do this in blueprint or something Now obviously if you didn't want it to you know go all the way down to you know zero we could do some math after this point we could either do like an inverse multiplier or we could do like a clamp I'd probably go with like an inverse multiply so like one minus multiply one minus and this is the flicker intensity flicker intensity。

🎼And then put that into the imive color， we're going to chuck that at one for now and now if we scale this to zero。

🎼The flicker intensity will not be there so if we put it at like 0。

5 you can see that like the strength of it is quite weak which is separate from the you know the speed so maybe we want it to like flicker really rapidly kind of like how a candle would flicker versus like a big bonfire and then obviously we might not want it to be as kind of violent to kind of。

🎼Preserve people's eyeballs Now what we'd need to kind of complete this effect would be to make the light you know red red ish orangeish and just get like some bloody I don't know fire particles All right today today we have a raging a raging fire using light functions and it just you know it gives it a bit more light that's another use for the the light function now you're probably wondering okay how did you do this how does this work this is a prismatica experimental experiment which I would not recommend because it's very costly so light functions can only be in black and white they're only like a gray scale zero to one value you can't put color in a light function at least not right now maybe they will in the future or something so what I did in this case is I just put down three identical light one for each color and then。

🎼In each of their light functions just masked out you know the red of this texture and the green of this texture and the blue of this texture you get it and that kind of creates like a projected image which it's just it's a bit of fun the lighting complexity is off the Richter scale the lighting Richter scale but I mean you know if you really needed a projector and you know it was like a small room and there wasn't much going on then you could probably get away with doing this with you know like a video or something the benefit being that if this was just a decal then a decal obviously can't cast shadows。

 decals kind of go through stuff and so if we look you know behind here。

🎼There's a little bit of like bleed through and whatever I think that's actually from this one which isn't casting shadows。

 but like if we get a box and we yield it over here， the box will cast a shadow。

🎼Over this glorious masterpiece which you know might be Andy you even get a little bit of chromatic aberration for free Wow I think that's just because there's yeah they're slightly misaligned if you want to kill your computer then this might be exactly the thing for you So anyway look there's not really much else to talk about that's kind of what light functions can be used for basically it's just a material that gets projected from the light source meaning that you know if you're using fake cloud coverage you don't actually have to render like volumetric cloud bull crap and have like clouds in the scene that are casting really long shadows and whatever and they're also really useful for you know things like torches and candles you could even like kind of fake shadows being in cast so like you could put like a window texture on a spotlight rather than actually having it cast shadows which can be expensive for you know lights in the scene you could just have like a fake window。

🎼You know what are they called window you know these ones you could just fake them and not actually have it casting shadows in the scene but you still get that like effect of it casting shadows so that's it for today I hope that you learn something new if you do have any questions or you want to learn more about Unreal Engine join our Discord which is linked in the description if you do want to see me do this kind of thing live you can follow me on Twitch。

tv s Prismatica devev and join in we stream like basically every day for many many hours working on Prismatica and filming videos like this and lastly but not least if you do want to support monetarily you can do so for as little as$1 per month in the Patreon which is linked to the description thank you to all the existing Pats you guys are pretty cool and with that we say goodbye。

Goodbye。

![](img/8c6b04590213c326011de6e055ef1f2b_5.png)

🎼，🎼，🎼Yeah。