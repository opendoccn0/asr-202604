# PrismaticaDev【中英⚡虚幻引擎开发｜5-Minute Materials】 p03 P3 时间节点 [BV1SwAPzEEHL_p3]

![](img/490713dccc32025b568802c9fb28b473_0.png)

🎼Hello and welcome back to five minute Mater the show where we demystify every node in the Unal Engine material graph Today we're going to be talking about time So what time does is it returns the elapsed time since the session began whether that's your editor session or when you hit play。

😊，🎼So if we were to get a time note， I'm also going to debug it so you can watch it increment。

🎼And we also plug this into the amissive color just for a bit of fun， we click save。

🎼And you'll see this big orb is extremely bright， but if I hit play， it will start again from one。

 now the omissive color is two， three and this will essentially just keep getting brighter and brighter until it reaches infinity or your computer dies。

😡，🎼If we wanted to do something a little more useful with this node。

🎼Rather than incrementing it to infinity， we can plug it into a sine wave which is going to generate a sine wave from zero up to one down to negative  one and back to zero based on the input of the time So if I was to then multiply this by 1000。

🎼Then you can see that our orb starts to flash。🎼Very brightly so it goes up to a thousand then it goes down to zero and then to negative1 thousand and then back up。

 you know， it repeats。😡，🎼So if we go ahead and we find ourselves a texture。

 let me find just like a grid pattern。🎼Very good， we're going to use a pan。

🎼And we'll put that in there， we'll plug this into the vase color。🎼And we'll set the speed to like 0。

2 and 0。2。🎼So we have a look now， our texture is panning， you know， the way we told it to。

🎼But you could also add to time using a texture。😡，🎼Fi us to get another texture。

🎼And this one will be a cloud noise and we add this to time what's going to happen is。😡。

🎼Wherever there is white on the texture， it's going to add a second to。😡。

🎼The time function So if we look at that， essentially what it's doing is。

🎼It's all still panning the exact same way， but the white parts of the cloud noise are further ahead in time than the black ones which are just the original texture we've got adjust the intensity of the distortion by dividing the cloud texture so that the whites become gray if you're not familiar with what divide and add and subtractor I've got a video on that which I will link right here。

😡，🎼And so now you can see that it's a little bit less distorted if I you know。

 divide this by 10 or something， it will be much， much more subtle。🤢。

🎼Until it's just a little bit wavy so so far we've used time as a fluctuator using a sine wave we've also looked at distorting time in a pan or a rotator using adding a texture to it the last thing we'll look at is using time in anything that has a percentage that isn't clamp so for example Hueugh shift usually Hugh shift goes from zero to one but you can continue it onwards with great effect so this will just cycle through the colors you can make it a bit more of a party if we multiply the amissive color by like you know a thousand。

🎼，And now it's。🎼Now it's disco time。🎼And we've got a big， shiny ball。

🎼Using the time node so these are just a few little examples of what you can use time for just to reiterate the node itself returns the elapsed time of the session so when you hit play starts zero and every second it will go to one then two then three all the way up to infinity you can multiply it to make time go faster。

 you can divide it to make time go slower， you can alter it with a texture。

 you can run it into a sine wave or a cause wave to make it fluctuate up and down there are a million quadrillion things that you could do with the time node but that will wrap it up for this video I hope you learn something。

😡，🎼As always hit like and subscribe and if you enjoy what we do here on the channel don't forget to check out our Discord if you want 247 technical support with Unreal Engine and also don't be afraid to check out our Patreon if you're interested with that。

We say goodbye。Goodbye。🎼あ。🎼。