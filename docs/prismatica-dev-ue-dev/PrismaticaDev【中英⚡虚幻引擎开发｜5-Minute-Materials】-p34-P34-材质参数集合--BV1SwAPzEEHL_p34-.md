# PrismaticaDev【中英⚡虚幻引擎开发｜5-Minute Materials】 p34 P34 材质参数集合 [BV1SwAPzEEHL_p34]

🎼Hello and welcome back to another episode of five minuteute materials in the show where we do the thing and we today we're going be looking at material parameter collections Now this is something that I should have covered a long time ago but I haven't so here we are Now what is a material parameter collection well after some discussion with the chat and looking on the document documentation doesn't know anything but essentially what I figure it is is a collection of parameters that materials have a reference to and they're just reading values from this little collection of parameters now what does that mean in you know actuality well we can right click we can go to materials？

😊，🎼And we can go to material parameter collection， let's call this tutorial collection。

🎼That's it you can see we're greeted with a big empty screen we're just going you know put a scalar parameter in here called time maybe time is a0 to one value or something and then vector parameters maybe this is like our our sun color or something cool and we're just gonna hit save so let's just grab a few crates so we can actually make some material and actually test out the heck is going on here so let's grab a new material new material this one's just called material8 we're going chuck it on that crate and in here we are just going to give it some default values maybe it's like maybe it's a purple crate and in this material we are going to look up collection parameter now you can see it says unspecified so down here we're gonna click on collection we're going look for the tutorial collection bam and the parameter that we're going choose is let's choose。



![](img/990287a3b6ee506acfdbd6eefd307afc_1.png)

🎼So now we have this parameter in our material if I remember correctly it was a0 to one value so let's just put this into a cosine in this material we are just using our time parameter to kind of just do a curve and it's just going change the color of the material now in a different material we can use that same time value to do something completely different so maybe we want to make a crate explode slowly over time let's just get vertex normal world space multiplied by 40 multiplied by this time rempped value blah blah blah check that into the well position offset and we hit save and let's just apply that to this crate and so now if we go to our parameter collection and we change this time value。

😡，🎼Be doing different things on these two different materials so these parameter collections usually they'll get used for global variables like your time of day maybe like the players' location whether it's like raining or not and all that kind of stuff obviously different materials are gonna react differently to you know those variables so in a more practical sense things I use this for is stuff like the the wind amount so as we ramp up our wind intensity you can see that these trees all get windier you know their leaves will start shaking more they will start bending over in the wind and this happens to all of the trees in the scene but you can see the grass down here react differently to you know how the trees react we can also use it for things like the rain and also the overall wetness of the scene so you can see here。

😡，🎼When it's raining I'm just gonna you know change this value so that everything becomes shiny and you know this pitterpa happens and you know these are things that are global to the entire scene Now if I wanted to exclude this from you know a mesh I'd have to specify that in the material I can do that currently by using vertex paint so that's like one of the ways that you can kind of exclude on part of a mesh these kind of global variables taking effect if you don't know what vertex paint is I've got a video on you can search it up Another thing that these parameter collections are really useful for is for changing those kind of really hard to access variables so if you've ever worked with like postpro materials and light functions and that kind of stuff you'll know that you know you have to like create material dynamic instance and you know set a reference here and change the variables and blah bh bh bh blah you can reference these material parameter collections inside those types of material so for example've。

🎼Got like this skybox and you know when I change the cloud density it's just referencing that in in the skybox material conversely it also changes the cloud texture coverage in the light function which is on my directional light so you can see as the cloud density goes to 100% then the directional light is completely obscured if we put that back down to light you know0。

25 then you can see we've got these clouds kind of rolling overhead very very cool very spicy we also use this in our postpro so if we go to our foginess fog opacity so if we put fog opacity to one and we put the fog distance up then you can see that you know we're altering some values in the postpro just by using this you know this material parameter collection Now this could also be used in you know materials in the in the world so maybe we have some kind of I don't know monster that is only。



![](img/990287a3b6ee506acfdbd6eefd307afc_3.png)

🎼Visible when when the fog value is really high or whatever so you can basically access these values anywhere in any material and do whatever you want with them So with this little setup here we've got the time of day basically when it is nighttime it's going to be doing a thing and then also when it is foggy it's also going to be doing the same thing which is just going be glowing really brightly so you might use this for like lamps or torches or something around your scene and you don't want to have to like switch them on with a blueprint every time you know every update or whatever so in this example let's put our fog up to to one and you can see that this is now glowing really brightly if we get our time of day and just switch it to be you know nighttime or something then it will be glowing really brightly if you wanted this to just be like an onoff effect then you could just add some contrast you know do some math so we could do some math。

🎼Like contrast just cheap contrast with a value of 100 or something we could even do that post max which is just choosing the higher value and so now if we have a look then there will just be a point which is 0。

5 that it will just turn on So yeah again this might be really useful for like streetlight or something and it can just kind of eliminate the need to manually update things So if we want to actually change or update values in our material parameter collection all we need to do is go set scalar parameter value。



![](img/990287a3b6ee506acfdbd6eefd307afc_5.png)

🎼And it'll say collection here I' tell you know you've got the right one and you just click that。

 get whatever collection you want to update， get whichever value you want to update so let's say it starts raining and I gradually want to you know change my rain parameter from zero to one just do some math and some you know a timeline or something alternatively if you want to use a vector parameter it's just set vector parameter value and again make sure it's got collection there and then this is your linear color input same thing as as this one now you can also get these parameter so get scalar parameter value you can get this from the collection and do whatever you want with it this can be really handy if you can't be bothered sending these variables explicitly like from your time time of day manager to whatever you can just kind of grab it from here now I don't know this is best practice on it I don't know what the cost is so。

🎼ated with getting these values is， but I'm guessing that there is a copy of it on the CPU and the GPU at any given time。

 I don't know just it's there if you need it。😡。

![](img/990287a3b6ee506acfdbd6eefd307afc_7.png)

🎼So in my case you know I've got this in the construction script to update you know some stuff if we just go into this blueprint you can see on construction I'm just calling this event which is the time update event and essentially what it's doing is just you know getting the time of day and then putting that every time we update into this parameter collection same thing goes for the rotation like angle of the sun we put in the sun's position vector as well and then we also update the atmosphere color which is like my kind of fog system and also the fog color so again you probably see if we made it foggier so we chuck the fog opacity up to like I don't know。

 0。8 or something and put the distance up a little bit as we start to change the time of day it actually changes the color of the fog。



![](img/990287a3b6ee506acfdbd6eefd307afc_9.png)

🎼So there's a lot of ways you can kind of get these variables to all like interact with one another and it can really just help add a lot of consistency to your scene as well now。

😡，🎼There are a few things that I think this is kind of it's not like inappropriate to use for some cases。

 but I do see some people using material parameter collections for like you know like color palettes that are all you know like have like a grass color in the material parameter collection which like there's nothing wrong with that if you are updating that same color at runtime。

 I don't know why you'd need to change it to a specific color you know for everything but for something like where you've got like a specific grass color that you just want to put on materials and stuff。

 I'd probably use a material function that has that in it because it'll be more performanceant because you know a constant value can just get kind of optimized into the into the shader at compilation time whereas a parameter that is expected to change has you know some kind of small cost overhead what I would recommend doing。

😡，🎼However is having a value for like your seasons for example so let's say you've got you know winter spray I don't know what the order of seasons is but let's just say it goes from zero to one and like repeats so what you could do in your shader is you know let's say you want your grass to change to some specific colors in specific seasons but then you can also use that value for different things like you could make the opacity of your leaves go to zero in winter so rather than having a million different color values in your parameter collection that you have to kind of keep track of and stuff just have one value called season and then decide what to do with that value inside the shades so that is the material parameter collection I hope that you learn something new today I hope you find this very useful as well and know I found it extremely useful for you know kind of creating consistency and coherence。

🎼SeeIn you know the world the world of Prismaticica wow if you haven't already make sure you like this video and subscribe and all that good stuff。

 if you do want help or have any questions with any of these tutorials join our discord below and if you want to see me do these kind of things live on Twitch you can。

😊，🎼Follow atwitch。tv/prirismaticev if you do want to support monetarily you can do so for as little as $1 per month with the Patreon that is linked below and I guess with that。

😊，We say goodbye。Goodbye。🎼Wonna die。

![](img/990287a3b6ee506acfdbd6eefd307afc_11.png)