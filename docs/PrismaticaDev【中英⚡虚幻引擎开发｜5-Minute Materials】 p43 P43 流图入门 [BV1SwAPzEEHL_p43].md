# PrismaticaDev【中英⚡虚幻引擎开发｜5-Minute Materials】 p43 P43 流图入门 [BV1SwAPzEEHL_p43]

🎼Hello and welcome back to another five minute materials video todayre going to be talking about flow maps What is？

😡，A flow map。🎼And what can we do with a flow map， why is a flow map？

🎼Let's explore so one of the things I've been using flow maps for recently and what actually drove me to make this video in the first place is this effect here and you can see that it's essentially a map。

😡。

![](img/fca4c73322d03a966133ef976593f9c2_1.png)

🎼Of where something should flow， right， that's it。 Thanks for watching the video。 And with that。

 we say I'm just kidding Now this is very much different to。🎼A pan。

 we're going to actually explore how they differ。🎼In this video and when you should use each of them so you can imagine this is a really useful effect for things like wind。

 it's very commonly used in rivers and like bodies of water to deal with things like you know the direction of the river can also deal with like foam on the edges of stuff and in my case I'm using it to do foam from movement and interaction in water bodies and it's also commonly used for things like water dripping down a surface just so you know it goes in all of the sort of crevices and whatnot so。

😡。

![](img/fca4c73322d03a966133ef976593f9c2_3.png)

🎼Without any further ado， let us begin the explanation。

 let us begin learning so to start off with let's discuss why a pan。😡。

🎼Can be a bad idea sometimes so if you're not sure what a pan is， essentially if we get a texture。

🎼We get a panner。🎼And we plug it in to the Uvs。🎼We chuck them into the base color。

🎼And we just set the speed to， I don't know， 0。01 or something。

🎼We hit save and you can see that we now have a texture。🎼That is slowly moving sideways。😡。

🎼You can see if I just make this a bit faster。🎼It's going to be panning in the direction that we specified at the speed that we specified now the way that a pan actually works under the hood。

🎼Is we get？🎼The original texture coordinates， so our original UVs。🎼We then get time。

 which is the game time in seconds。😡，🎼And we add。😡，🎼An offset to the texture coordinates for example。

 if I just had just a two vector and we're just going do it in the X direction and I just had a value so we can essentially skip through time we're going get this we're going multiply that by this add that to the text coordinates。

 put that into the UVs then if we hit save you can see that we're not moving but as I increase this value we are panning the texture so after we've gone through one second of time we've gone one whole UV space so if I keep doing this you can see。

🎼It's just panning through and essentially if we were using time instead of that parameter。

 then this would just keep moving at one tile per second so this looks like it's doing what we're telling it to do。

😡，🎼But where does it go wrong so the first place that this is going to go wrong is if the direction changes at runtime or sorry if the direction changes gradually at runtime so for example let's just get this we're going to normalize this value so you can see if I just punch in another variable。

😡，🎼You know， it's moving diagonally， if I get rid of this， it's moving vertically。

 if I make this a negative value， you can see that it will go in the opposite red direction。

 but if I gradually start increasing the red direction you can see that。

🎼It just it skips over a bunch and it gets very jerky and it's only when we stop changing the value that we get the effect that we wanted in the first place now the reason for this is to do with the way that time works so if we just go back to having our static value。

 then you can see if let's just say we were 0。5 seconds into our session as I start you know changing the red value you can see that from like the center offset it's kind of swinging around in an arc。

😡，Like this？🎼And then as we go one second in the future。

 you can see that that arc travels more distance。😡，🎼And then obviously。

 if we were like several minutes in。😡，🎼To our session。😮，🎼You know。

 maybe we're like 100 maybe we're two minutes in。🎼Then as we start changing the value gradually。

 it's just going all over the place Now this limitation also applies to changing the speed of time at runtime so if we just got time multiplied by a speed value and then multiplied by the direction you can see that if time was one we get this if it was two it goes twice as fast。

 if it was 0。1 it's less fast but you can see that if I tried to change this value gradually over time。

😡，🎼It's going to do that same thing where it like skips a bunch of values and looks absolutely terrible。

🤢，🎼So if I had a wind， for example。🎼And the wind， I wanted the speed of the wind waves to speed up。😡。

🎼I wouldn't be able to just use time and gradually speed it up like this because we wanted to go from 1。

5 to2。😡，🎼Then it's going to jump through a bunch of other values on the way。😡。

🎼To there so if we had a graph that was distance over time， so imagine just by default。

 it's one second。🎼Per second， one unit per second， you can imagine if we are all the way over here。😡。

🎼And then we change the speed。🎼We jump through a bunch of different values in order to get here and then from that point onwards。

 it's， you know， it looks good at this speed， but then if we wanted to change it again。

 change the speed。😡，🎼We jump through you know a bunch of other values that you know kind of like almost still like a different parallel timeline if you want to think of it that way and warping to that other timeline causes all this crazy you know Sty Ri like this Now another place where panners fail us is if we wanted to pan different parts of the texture in different directions So if I got another texture。

😡，🎼I'm pretty sure there's one just called wind game Wind noise。

🎼And we just mask that in the RG so you can see if we're using a texture to determine our panning direction。

🎼Um， in just， you know， a bunch of random directions。🎼At the beginning， it looks like it's working。😡。

🎼You know， it's panning them all in different directions， but then as time goes on。

 it just becomes an absolute mess。🎼And then as we approach infinity， it's just absolute， you know。

 monstrosity， oh my gosh。🤢，🎼And so this is one of the things that flow maps are really good at so just as an example I'm going to get my Priz flowm secret source which is a custom flow map that I have created you'll be getting it at the end of the video lucky you but I'm just going do this same thing using the flowm all right so you can see here I've got my flowm set now you will notice this isn't really good for actual like texture textures but if I was using something appropriate like a cloud noise then you'll start to see that yes this is moving in a direction。

😡，🎼Determined by a texture and it looks pretty much。😡。

🎼Semless so you can see here that we have our clouds flowing in different directions and you can almost like follow the flow。

😡，Continuously。🎼You know， we're going along and blah， blah blah goes this way。

 then it's here and you don't really notice any artifacting。🤢。

🎼Now the other example where we had our changing direction over time。

 so you can see here we now essentially have a Pan equivalent with our flowm。😡。

🎼But the difference is that。🎼You know， a few。🤢，🎼Minutes， even hours into a gameplay session。

 we can change the direction relatively smoothly。😡，We're not getting that jumping between， you know。

 jumping between values and stuff。🎼So if you were to do this really slowly。

🎼It would just naturally look like it is changing direction。🎼As you can see here。

 how I so the other really cool thing about flow maps is that they can also actually change the speed。

😡，🎼At runtime So if I just go to the flow map， we're not going to normalize the direction and I just start increasing it from zero。

😡，You can see that， yes， it is， you know， it's flowing。It's flowing。It's flowing。🎼Still flowing。

 it can just smoothly slow all the way back down to a complete halt so another property that flow maps can do。

🤢，🎼Can does do is you can have variable speeds in the flow map， so for example。

 let's say we've got our regular old this one， you know we're saying flow in this direction。😡。

🎼What we could do in theory is say。🎼Get the let's just get the text coordinate and we're just going to get the G channel this is just going to return a gradient from top to bottom we're going to multiply our speed by that value All right。

 so you can see here that we are going faster and then it's slowing down gradually and coming to a complete halt at this end。

😡，🎼The other way we could do it is if we were using the R channel。🎼Then。Kind of like a river？

🎼It is flowing fast at this end。😡，🎼But not moving closer to the shore or wherever we didn't want it to to move we just go this ran it through a sign with a period of two。

 then you can see that it would just be going fast in the middle but not at either end。😡。

🎼And if we had just a period of one it could even go backwards here and forwards here and it looks pretty much seamless so there we go that is why we prefer flow maps over panning now we need to look at how does a flow mapap actually operate now you don't necessarily need to know this to use a flow map but it is always a good idea to know how a tool works and the kind of theory behind it as well as it'll just give you some more insights into shader effects in general and how you know shaders are constructed and whatnot so let's。

😡，🎼Jump back in to the scene。🎼And the first thing we need to kind of know about is the frack node。😡。

🎼So if we had time。😡，🎼And we put it through a frac node， frac is just going to remove。😡。

🎼All of the you know the integer like anything left of the decimal place。

 so it's going to return a zero to one value， so you can see with frac plugged into the base color。😡。

🎼As time continues， this value might be in you know the hundreds， thousands by now。😡。

🎼As time goes on， it's just returning zero to one for each second so if we looked at a graph of this。

 then it would be turning this value into something like bam and then it would restart here and then restart here and then restart there so this would be。

😡，One second。🎼Y。🎼This would be。🎼2。🎼This would be three。🎼So on so on。

 so you can see as the speed increases， the actual like speeding up and down of it looks fine。

But it doesn't loop。😡，🎼For you know， this is looping 1。6 times before it resets back to zero。

 so what a flow map does？😡，🎼Is essentially creates multiple of these。😡，🎼Where they。

 you know they go a certain distance and then reset back to their original place。

🎼But it layers them all on top of one another and then it will actually ping pong between each of these things so you can imagine so you can see here now that I'm using the flow map。

😡，🎼You can see that it's just getting multiple things。

 multiple different samples of this texture and panning them and fading between each of them。😡。

🎼And it just so happens that the moment that let's say this face right here fades out。

 it resets back to its original position like we saw when we were using a pan。😡。

🎼But it fades in and then it fades out and resets while it's faded out and so we layer three of these。

 in my case， three of them on top of one another and if you remember when we were adjusting the speed using a fract time pan。

😡，🎼The actual transition of speed looked fine， but it's just that it wouldn't loop the whole way。

 it was breaking the sort of loop when it was like not you know， an integer number。😡，🎼So with this。

 even if this slows down all the way to， you know， close to zero。🤢。

You can see that they're just panning a little bit。🎼So this one's panning over a tiny bit。

 then it resets back to its original position and then it。

🎼Keeps looping that Now as you can probably tell， this isn't the best way to do panning like a real。

 you know， like an important texture that needs to retain its visual quality This is really useful more for things like noise So you can see with this noise pattern you can barely tell that it's kind of flip flopping between a bunch of different texture samples。

 especially when I start you know distorting it and whatnot。😡。

🎼That like breaks up the tiling and the sort of flipty floppty。🎼And then as we start， you know。

 changing the values， it just， you know， looks pretty decent。 So if you have unreal engine。

 which if you're watching this video is probably the case， there is a built in。

🎼Function called flow Mas you can see it's a little bit bigger than my flow map function。😡。

🎼But size obviously isn't everything。😡，🎼Coium and so if we jump into their flow mapap function。

 you'll see that it is a complete and utter， but if we just go to my function instead you'll kind of understand a bit better how a flow mapap works look at that so you can see here。

😡，🎼A difference between my flow map function and the built in one is that。😡。

🎼There's users two samples。🎼Whereas mine uses three。🎼The reason mine uses three。

 and I actually just show。 So you can see here in the unreal version of the flow map。🎼Do that。

 you can kind of see that it's just swapping between two textures back and forth。🤢，🎼Um。

 and it's kind of really obvious because the texture kind of looks like it goes gray。🎼On and off。

🎼And the reason for this is that it's literally just going like this one goes up and then down and then up and then down and then the other texture goes down and then up and then down and then up and so these bits in here。

😡，🎼You just have like a 5050 blend of the two noise textures， which。😡。

🎼Usually just result in it being grey。 It's also just a little bit obvious what's going on using this one here you can see that it's just。

😡，🎼Flipping between two different。🎼Two different textures so mine kind of uses three overlapping textures which are in a pattern of this。

 then this， then this and then。This。🎼And then this。🎼So as big Imp from Twitch chat。

 shout out to Big Imp。🎼Has so kindly set up in Gratoy？🎼This is essentially what our。😡，🎼Our try。😡。

🎼Fady any Audi function looks like， so if you imagine this line here is our current value。

 at least one is always fading out。😡，🎼At least one is always fading in。😡。

🎼And then at least one is staying completely steady so this is why mine tends to look a little bit more stable than the unreal version All right so let's deconstruct a flow map step by step we understand the theory we understand the use cases let's actually construct it so the meat and the potatoes of this function is the triple sampler。

😡，🎼This takes in a texture object just it's just an easy way that。

 you know they can all share the one texture reference。😡。

🎼Over here is where they all get blended together。😡。

🎼So we multiply them by their opacity value and then add them together。😡。

🎼So what is happening over this end， well， we have the actual flow map input。😡。

🎼Wwhich is the RG value this doesn't have to be normalized the flow map determines both the direction and also the speed of the flowm I multiply mine by negative one just to invert it because it it was going the wrong way basically then we have the UV's input so if you wanted it to be tiling more or less or you wanted it to be world aligned that's where the UVs come in this down here is just some extra noise to break up the tiling。

😡，🎼So that's why this distortion amount goes into here if you've watched my time video。😊。

🎼which you can find on YouTube somewhere， you'll know about distorting time using a texture。

 sounds very， u very technical but simple thing onces you understand。

🎼And so you can see essentially we've got time， we've got a distortion， and blah。

 blah blah blah blah and then we frack it， so this is our zero to one value。😡，🎼Then over here。

 because we have three samples， we need to offset this fracrackt value。😡，🎼By a third and two thirds。

And then frack it again。🎼So that essentially it's turning a。🎼Uh， you know。

 a graph like this into either。😡，🎼Moving forward and then coming out。🎼Here。😔，Until it， you know？Rets？

🎼And then another one， two thirds ahead， which does this and then comes out here， that's very wonky。

🎼Comes out here， which lines up here。😊，🎼And these are our three kind of timelines so we then get each of these timelines and we multiply it by the amount that we want to pan the texture by and then we add that to the UVs which essentially moves it in the direction so after we have panned the textures by adding values。

😡，🎼To the UVVs we then apply an offset to the second and third sample。

 essentially what this does is that it makes the texture kind of appear in a more random location per like each sample so you can see if we don't have that kind of randomized offset if you had something going at a really low speed。

😡，🎼It would kind of look a little bit freaky for something like you know， a panning noise texture。

 this kind of creates some weird repetitive patterns， so it is usually better to have。🤢。

🎼The random offset so the only other element to discuss is this little， you know。

 train rail switcher down here。🤢，🎼The essence of it is taking that zero to one value。😡。

🎼Subtract05 multiply by 2 and then absolute so this little operation here is essentially taking our0 to one value and we're offsetting it down by 0。

5 which takes it to here this is now negative 0。5 this is now positive 0。

5 this is 0 in here at time 0。5 and then we multiply it by two so it's now bam back up to1 at time1 but it's a negative one down down here off the screen then we use an absolute node which makes all negative values positive which then creates a V。

😡，🎼Right a nice a nice V over a period of one and so this is our fade in and out function。😡。

🎼And we're going to like we're going to overlay a bunch of these， that's why we have three of them。

 so we need to one minus it so that the V actually goes up。😡，🎼This way。

🎼Like that and then we multiply it by 1。5 because we want to essentially truncate the top of it。

 so if we multiply it by 1。5 it would look something like this。😡，🎼But then we use a saturate node。😡。

To clamp。The top of it。🎼So we essentially end up with a kind of a trapezium and the reason we choose 1。

5 is because this is one third of the shape， this is one third of the shape and this is one third of the shape and that's what we overlay when we do our you know。

 this goes there into there and then like that so we take all these three values multiply our three texture samples that are panning with their little fracky dude ads with the offsets。

🎼and then add them together and then we just divide it by two because at any given point in this weird little shape we have going on for example here we have a value of one and we have two0。

5s that adds up to two so it's a constant luminosity function we divide it by two so that it's the original textures value and so that's how my little little cute little triple flowm extravaganza works hopefully you can kind of understand how and why it works as well so now that we know how flow maps work let's actually look at a few examples of things that can actually be used for and then we'll actually go through and look at how you can start applying flow maps to something like a river now it isn't going to be to the extent of this shader that I have set up right now but it will kind of go over all of the basics this shader。



![](img/fca4c73322d03a966133ef976593f9c2_5.png)

🎼That you see here is actually a part of the Prismaticscape plugin so you know if you you want to dissectctor you want to use this then you know where to find it essentially but it basically uses distance fields and some other factors to actually like change the flow map of the water so you can see as an example when the water is deeper it runs faster and then as it becomes more shallow it moves slower just like water does in real life so there are a lot of ways that you can use flow maps to create interesting and very dynamic shader effects All right so let's look at an example of。

🎼How I use a flow map I use it in my plugin Prismaticky which is for sale on the epic market plate so you can see here when it's stationary this is all we have and then if I start to move it around you can see that it changes direction using the flow map so the other thing that。

😡，🎼I do in this case usually is that I actually use the length。😡，🎼Of the flow map to determine。😡。

🎼Where the effect gets revealed So in this case。😡，🎼The you know it's blank and then where the flow map is the heaviest。

 the heaviest flow it then reveals the effect now this would be really handy if you were doing like a river shader for example and you wanted foam to be where the river was moving the fastest there was another little example I've got this little this little racetrack setup we're going to turn this into a river using flow maps。

😡。

![](img/fca4c73322d03a966133ef976593f9c2_7.png)

So this is what。😡，A river might normally look like if you were using pans。😡。

🎼There may be like discontinuity between the you know， the spline meshes。

 you're going to have like a lot of weird speeding up and slowing down based on the spline itself and。

🤢，🎼The texture is going to be panning slower on the inner edges and faster on the outer edges。

 let's just start with。🤢，🎼A text object we're going to grab our prismatic noise we're going to check that into the texture。

 you can see that if I just say red direction it it's absolutely terrible but if we get the red direction and then transform tangent to world space。

🤢，🎼I'm also just going to nullify。🎼The B component and then normalize it again。

 let's just say we plug this into the base color， you can see that when the river is going up in world space。

 then this value is red。😡，🎼As it's going this way in worldspace。

 you can see with our little widget arrow， the value is green。🎼Over this side。

 it looks like it's black， but it's actually negative red。😡，🎼And over here。

 it's actually negative green because it's going in that direction。😊。

🎼And so if we now put this into our flow map， you can see now that we don't have those weird seams in the。

😡，🎼You know， in the texture because we're taking our world space noise and we're flowing it in a bunch of different directions Now。

 the other thing that you might notice is that。😡，🎼The speed on the outside and the speed on the inside are identical so the other thing we might want to do with a river is make the water flow faster in the centre so if we actually just get our text coordinates。

😡，🎼And we just get the R element， or actually now maybe it's the G element， let's see。Let's see。

🎼This is out yeah， okay， so if we get this， we then run this through a sign boy。

If you don't know what sign does， check out my sign video。

🎼We then have a gradient from no movement to movement to no movement。

 if we then multiply our flow direction by this value。

 then we can see that the water is flowing faster in the center。

🎼But less fast at the very edges now obviously water wouldn't be completely stationary you know at the edges but you can see that this is looking more like a river than the example you know at the start of this little sash and so now that we have this flow mapped texture doing its thing we can essentially use it in a height lop if you don't know what a heightlp is check out my heightlp video coincidentally so our texture minus1 our transition value multiplied by two。

😡，🎼And put that into the contrast and then that goes into here Now our transition value is going to be a combination of things we're probably going to get the length of the flow map。

🎼and saturate that and then put that into there so essentially what we've done here is where the river is moving the fastest that being the center and on slopes where increasing the obviousness of the effect and whatnot now you could just do this manually using all of the factors so for example if we just did our vertex normal world space put that into here then we're only going to get the effect on steep slopes we could also then just get the。

😡，🎼Middle of the river。😡，🎼And just add some factor of that。

🎼To our equation and then as an extra little treat， we could use a distance fields node。

 so if we just grab。😡，🎼I don't know， any， any shape chuck it in there。😡，🎼We go into our material。

 we get our distance field distance to near a surface node and our distance field gradient then we could essentially get this flow map to redirect so let's actually go back to our flow map visualizing our flow map so we're going to add one divide by two just so we can see the negative values。

🎼There we go Here is the final setup right here， and then you can see that we are。😡，Affecting。

🎼Our flow direction of our river by the distance fields， so let's actually see how this looks。😡。

🎼When we actually do our flow function， so this is our final flow map here。

 let's just do the original texture。🎼Just to see how it would be flowing， it's very cursed。

 let's get this and chill it out a bit。🎼probably has to be yeah there we can probably look better if it was not a cube oh that's quite large okay。

 so you can start to see that this is affecting the actual direction of the water。🤢。

🎼Now this isn't like the best solution obviously the water would divert and actually go off this way this is just an effect that kinda makes it look like it's sort of。

🤢，🎼You know， diverting around it。🎼Like this this is obviously a very extreme example。

 it'll just make the river kind of seem a little bit more reactive to its surroundings and then you could use。

🎼This here to feed into you know this this contrast value thinger， well just ch that in here。🤢。

🎼Bm bam bam and you can see we've got just some foam around things that would be obstructing the water Well there we go。

 I hope you enjoy this video about flow maps we covered what they are。

 what they use for when to use them versus a pan。🎼I gave you a few little examples of how I'm currently using flowmaps and we also built our own flowmap or at least we covered a flowmap function that I created I will be providing a link to the flowm that I created in the description of the video so let me know if you find it useful or not if you do want to support monetarily you can do so for as a little as $1 per month through the Patreon which is always linked in the description you can also support by buying the Prismascape plug in for $3499 Thank you very much for watching。

🎼And with that。🎼We say goodbye。Goodbye。

![](img/fca4c73322d03a966133ef976593f9c2_9.png)