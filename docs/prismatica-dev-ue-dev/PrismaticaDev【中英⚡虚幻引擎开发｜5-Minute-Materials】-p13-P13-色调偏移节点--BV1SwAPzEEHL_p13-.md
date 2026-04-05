# PrismaticaDev【中英⚡虚幻引擎开发｜5-Minute Materials】 p13 P13 色调偏移节点 [BV1SwAPzEEHL_p13]

🎼。

![](img/30379d0b7d2f3b71f62d11f40bead586_1.png)

🎼You're going to say hello？🎼Youre going to sit with me this time？

🎼hellello and welcome to five minute materials the show where we demystify every node in the Unre Engine material graph Today we're looking at H shift so the Hugh shift node well very similar to Hugh Jackman node but not as good looking is used to shift the hue of a color value so if we plug our color into the texture bit and the Hugh shift percentage in S so this is a zero to one value if I was to slide this over。

😊，🎼You can see it cycles through all the colors。🎼And when it reaches one again， it'll be back。

 we're it started， so one and zero。🎼Same thing we've done a 360 if into the Hugh shift percentage we instead put a time node which goes into a sign then we add one to bring it from negative one to one to zero to two and then if we divide it by two。

🎼Then we've got zero to1 so this is going to go all the way up and then stop and go all the way back down in a sine wave fashion if we wanted it to just go continuously through all colors then you could just plug time in it because this percentage here the zero to one value it will wrap around so if I put in two then two would be the same as putting in one or zero or negative one it gets back to its original position Now if we wanted to do something a bit more subtle we could use the sine wave but after we've offset it by one value we can divide it by a bigger number。

😡，🎼So this will sort of only shift between red to yellow a bit green actually。

 we can go even further， you know divide it by 25。🎼This will sort of only alternate between you know red and its nearest neighbour if we wanted it to go from red towards purple and blue。

 then we can just make this a negative so you know。🎼Negative 25， I guess。

 and now it's going from red to blue and back or red to purple and back。🎼We could divide this by 100。

🤢，🎼And it would be super super subtle you know nice little shift between colors so this can be super handy instead of using a like luminosity variation in a texture let's say we just had a cloud noise texture and we can just plug that into the huge shift percentage Now obviously this is super drastic but again if we were to divide this so that the ones become 0。

1 so divide it by 10 then we get a very much more subtle variation without having to lup between you know two colors and also the benefit of this is that it gets all of the in between colors whereas a lurp tends to be more gray in the middle sometimes because it's actually lurping straight between two values this one is shifting between the color wheel so let's just say this was a bigger tree or something I don't know it's just it's a huge ball it's a long ball long ball。



![](img/30379d0b7d2f3b71f62d11f40bead586_3.png)

🎼And maybe we want to change the colour really gradually so we could do something else like weld position。

 we could mask it in the B channel then we could divide this by a number and we run that into a sine wave and let's offset this sine wave so that it behaves how we expect it to and then if we just put this into the Hugh shift percentage we this number a bit and now you can see we've got a big Easter egg kind of dumb。

🎼So what we can do is again， divide this by a more extreme number。😊。

🎼And we get some nice hue variation based on world position。

 we can also make this you know softer by dividing it by bigger number。

🎼We could even make it more subtle once again divide by 25， you know。

 really really subtle variation there if we wanted it to go the other way so we wanted it to go from red to a blueer one once again we'll make this a negative negative 25。

😊，🎼And now it's going to go towards purple Now this might look stupid on this big long sphere but when you think about it in terms of you know I do something similar here with my trees and in my my new fog system which you know I think looks pretty spectacular just for a little extra variation instead of lurping so if just if I just zoom out a bit so you can see I use it here by getting fog color one which is the sort of the sunny side of the of the fog and then I hue shift by 10% to get this purple otherwise it doesn't sort of blenders nicely like obviously this blends fine but it sort of goes gray in the middle but by using hue shift。

😡，🎼We sort of bridge the gap between the orange and the blue by shifting the hue so that there's a bit of pink purple in the middle and that sort of bridges the gap and turns it into you know a nice color rather than being gray if it was like a two color lu so yeah that's another advantage of Hue shift is that you know I can just have two fog colors being the middle and the outside one and then I can use Hue shift on one of them in a three layer to sort of get that extra color in the middle without having to actually set that anywhere I don't have to have a separate you know time of day curve for that so if I was to hit simulate and go to my time of day manager。

😡，🎼You'll be able to see that as my sun goes down， I'm changing the colors of these fog values。

 but this middle one here being the purplely one or the pink one， this is now you know。

 deep lavender purple and this is sort of a gold sunset color。

🎼This middle one here is just a Hueshifted version of this color right so that's the Hue shift node basically to reiterate it just shifts the hue or the color of any given texture or color that goes into its input can be used for color variation as opposed to luminosity variation it can be used for you know making your leaves look nice and varied if they're all just a solid color and it can also be used to sort of eliminate those gray values in between when you're lurping between two colors you can hue shift one of the colors a little bit put that into a three color alert as the middle value and it will lup between them a bit more artistically so as always if you you educational and or entertaining don't forget to like and subscribe and you ring the bell and blah blah blah and if you are fanatical about what we do here on the channel make sure you check out our Patreon in the description and if you would like to learn alongside me。

🎼A bunch of other people I do stream on Twitch mostly doing a lot of just shader shenanigans while I work on my game and the visuals of my game and so you know a lot of people find that really handy because they can just ask questions and I can just answer it on the spot and give them an example and whatnot so I hope you had fun and learned a lot but with that I say goodbye。

Goodbye。

![](img/30379d0b7d2f3b71f62d11f40bead586_5.png)

🎼。

![](img/30379d0b7d2f3b71f62d11f40bead586_7.png)

🎼The。