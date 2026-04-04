# PrismaticaDev【中英⚡虚幻引擎开发｜5-Minute Materials】 p05 P5 正弦与余弦节点 [BV1SwAPzEEHL_p5]

🎼Hello and welcome back to five minute Mater， The show where we take the mystery out of every node in the Unal Engine material graph Today we're going to be looking at S and cause S and cause Well then。

😊，🎼Not like that， but anyway， an example of what you can achieve with a sign node can see this pulsing where my player's feet are on the ground that radiates out that's using a sine wave and I'm going to cover sort of how that's achieved in this video let us。

😡，🎼Get stuck right into it Let's take a little look at what sine does first if we have this gradient here that goes from zero to one and we plug the gradient into a sine wave you can see that it remaps the values so zero is still the same。

🎼But then 0。5 is also  zero and then it dips down into the negative blacks。

 but we don't actually see that and then by the time it gets back here。😡。

🎼It's zero again we can visualize this a little bit easier by dividing it by two and then adding 0。

5 and if you're unsure why I'm doing that， it might be worth checking out my math。😡。

🎼Tuttorial right here if you're interested and now you can see that it starts 0。5 here。

 which is gray and then it makes its way up to fully white right here and it dips back down to 0。

5 in the middle and then it will dip down to 0 and then back up to 0。

5 and if we go into the sign and we halve its period。🎼You'll see that it doubles the effect。

 so now it does two cycles before it gets to the middle value and then back and if we went to you know 0。

1 it would be。😡，🎼Very， very stripy， but underneath the sine wave is just。

🎼This simple gradient so sign is a really powerful node for making repeating things。

 so another really useful way to use the sign node is to use time and put time into sign and then put this into you know some sort of effect。

 maybe it goes into a lurk。😡，🎼A three color lampp apparently because all my my shortcuts are bugged。

🎼We'll put that in the alpha， we'll get three colors and we put these into the inputs here。

 blue into C， red into B。🎼Yellow into A。🎼I guess and we'll pop that out into the base color and I'll put the sign period back to one so this will make a full cycle every one second if you're not sure what time does I have a video right？

😡，🎼Here。🎼That will explain it for you。😊，🎼We click save on this。

 You'll see that it's cycling through those three colors because the value of the lup。

🎼Is fluctuating between zero and one and back down to zero and so on and so on and you can see it's making a cycle every one second。

 so sign is really powerful when used in conjunction with time where you could also add a texture。

🎼It's a time before the sine wave so if we go texture and I'll get some clouds and it is party time you can see it's kind of cycling through the cloud noise like we saw before with the gradient how it broke it up into bands and stuff and if I went into the sign and went。

🎼0。2 or something， you see there's more bands just like last time。

🎼So it's pretty pretty trippy if we wanted more bands but to go slower。

 we could divide time by a value which would slow it down。

 you know we could slow we could slow time down to 110th and still have all these crazy sign bands we could even go even further。

 this will get very messy but I just want to see what happens。🤢。

🎼That is fucking terrifying So yeah very very interesting effects you can achieve with s I do a very similar thing in that example that I showed at the start。

 it's a very similar thing going on here I have like a cloud noise texture which uses a sine wave to make these kind of pulses around the character's feet very cool。

 very cool So if we were to take this sine wave and replace it with a cosine wave you will notice。😊。

🎼That literally nothing is different， it is the exact same thing as a sine wave but it's just offset it starts at a different point which can be useful for some things so with a sine wave it starts at zero。

😡，🎼And it goes up to one， goes back down。🤢，🎼And then it ends here where it will repeat and you know do it again if this is one up here and negative one is down here we find out that negative one is a pretty useless value when we're working with textures and stuff most of the time so ideally what we do is we divide it by two which will squish it it'll bring one down to 0。

5 and negative one to 0。5 and then we add 0。5 which brings it so that the negative 0。

5s are now 0 and the positive 0。5s and now one and so we've remapped that so it's much more useful where textures are concerned Now a cosine wave while it is very similar to a sine wave starts at one rather than 0 and then it dips down to negative one and then back up and does a repeat you know we were to take this cosine wave。

😡。

![](img/3d01c40e190b911e90125c3232c0d922_1.png)

![](img/3d01c40e190b911e90125c3232c0d922_2.png)

![](img/3d01c40e190b911e90125c3232c0d922_3.png)

![](img/3d01c40e190b911e90125c3232c0d922_4.png)

![](img/3d01c40e190b911e90125c3232c0d922_5.png)

![](img/3d01c40e190b911e90125c3232c0d922_6.png)

🎼And flip it vertically。🎼Like this which would be equivalent to multiplying it by negative one then we divide it by two bring the negative one to 0。

5 and the positive one to 0。5 and then offset it by adding 0。

5 and you can see now we have a wave that starts at0 and goes up to one and back down which might be much more useful than starting at 0。

5 like a sine wave does once it's been offset so cosine is often the better node to use so just as a really last minute example you can use sine to make something glow back and forth if we multiply the output by 100 and plug that into the inmissive color you can see that。



![](img/3d01c40e190b911e90125c3232c0d922_8.png)

![](img/3d01c40e190b911e90125c3232c0d922_9.png)

![](img/3d01c40e190b911e90125c3232c0d922_10.png)

![](img/3d01c40e190b911e90125c3232c0d922_11.png)

![](img/3d01c40e190b911e90125c3232c0d922_12.png)

🎼It's it's glowing back and forth， it's you know it's bright and then then it goes down a bit and then it glows again。

 it's sort of pulsating could also put a color in this by multiplying the output by a three vector。😡。

🎼Maybe we want it to glow gold or something。🎼And then we plug that into here and then this multiply will determine the intensity of the glow。

🤢，🎼So once that's plugged into the omissive color you can see it's glowing gold it's bright and then it dies back down and then it's bright again and you could use this for like pickups in your game or some sort of magical item or whatever and it's really powerful because you're not actually using any CPUU logic to do this it's all in the shader it's very cool alternatively you could use a lup instead of multiplying it by a color so we could plug that into the lurp plug the lurp into the omissive color and then into the inputs of the lurp we could do some like you know red and。

🎼Blue。😔，80。🎼嗯。🎼AndSo that will glow between red and blue back and forth with different luminosity values and you know looks it looks cool。

 it's very interesting， it's party time yeah。🎼Hope that kind of demystified what the sign node can be used for there are probably a million other uses that I haven't covered in this video if you have a use that I didn't cover please drop it in the comments below I would love to check it out and I might make a follow up if we get enough extra things that we can do with the Sine wave but to reiterate what it does rem zero to infinity and it creates a continuous backand forth using values so if you found this educational and or entertaining like and it really helps get these videos out to people that you know need to see it if you're having any trouble with unrealal engine to your game or shaders or any of my tutorial specifically jump in our discord DM personally and I will help you out with whatever is going wrong in your unreal life if especially enjoy what we don't be afraid to check out our Patreon's in the description it really really help。

🎼Out with keeping these tutorials and videos just pumping out， just pump them out so with that。

We say goodbye。Goodbye。