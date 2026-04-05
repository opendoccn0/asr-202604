# PrismaticaDev【中英⚡虚幻引擎开发｜5-Minute Materials】 p08 P8 线性插值 [BV1SwAPzEEHL_p8]

🎼Hello， welcome back to another episode of 500 Materials the show we would demystify every node in the unrealal Engine materialgraph。

😊，🎼Today we're looking at the Lp node， probably one of the most used nodes in all of materialism if we jump into our example here。

😡，🎼You will see that using this lurp node， we're going to blend between two textures plugged into the alpha is just a scalar variable as I take this variable and I tune it up to one。

 you'll see that our texture blends smoothly between another texture So we start at this one and then as we go forward you can see if we put this to 0。

5 it will be halfway between these two textures and as we get to one it's at our second texture completely if we didn't have this saturate node here then it would start to extrapolate rather than interpolate if we were to go above one。

 it would start going beyond our plane of existence and you know kill us all So let's break it down the lup node otherwise known as linear interpolate is a way of interpoating or blending between any two。



![](img/6bf5820b5e9db3036129ad8366c3ade4_1.png)

🎼Values， whether that's a scalar value and another scalar value or it's you know some two vector colors or three vector colors or a texture sample with you know RGB and alpha or a normal map literally anything can go into alert function the lurp is driven by an alpha usually you would be putting in a scalar value so just a zero to one value you can also put a texture into the alpha so if I was to grab a texture sample。

🎼And let's say we're lurping between just for something a bit nicer。

 lurping between red and blue if I was to get a noise texture， let's get my packed。🤢，Clouds？

🎼And I'll use the red one and we plug that into the alpha you can see it's using this texture which has one values where it's white and zero values where it's black。

 It is using that as the alpha for the lurp and driving between these two colors red and blue so we chuck that back into the basically column remissive。

🎼And today we have a blue and red texture that looks amazing， this is a work of art。😊。



![](img/6bf5820b5e9db3036129ad8366c3ade4_3.png)

🎼When we have a graph that looks like this， this being zero， this being1。

 a is for alpha and then on this side here。🎼This is our value for our texture or our you know our colour or something so let's say we're lurping between purple and yellow。

 so purple has a value of one in the blue has a value of one in the red and it has a value of0 in the green channel and then going to yellow。

 yellow has a one in the green a one in the red。😡，🎼But a zero in the blue channel。

 as we go from zero to one in the alpha， the blue goes like this， the red goes like this。

🎼And the grain。🎼Goes like this if this was at 0。5， this would be。

🎼Prety ugly colour it would be mostly gray and washed out and so that's why you often get washed out colour in the middle of alertp Now the reason that I say to clamp or saturate your alphas is because if the alpha was to go below zero or above one then you can imagine if we got this line and extrapolated it outwards I mean the red isn't really gonna do much same with the green and we you know extrapolated outwards then if we were to put the alpha at two or something then our green would be very very bright it would be above one and the blue would be in negatives and that can cause problems if you're using amissive textures or you might sort of get like negative colors when you're lurping between two textures and stuff so clamp your damn alphas you can also use animated things in the alpha of alert so if I was to get this。



![](img/6bf5820b5e9db3036129ad8366c3ade4_5.png)

🎼and pan it or something then you can see the texture is animating and still maintaining those colors We can also go another step and you know do a sine wave after this and if we were to get time and add that before the sine wave then we would get some very trippy results where you know lups between them and still the whole time wherever there is black it will be blue and wherever it is white it will be red you can also use a lurp if you're really lazy and you don't like doing maths and you need to get between two values so let's say I needed to go between zero and 100 so that I could make my cube float up and down or something plug time into the sign and put that into the alpha it will linearly interpolate between zero and 10 or let's go 500 just to make it a bit more obvious if we then hit save then our cube should be floating up and down。

🎼Yeah。🎼Exactly 500 units up and down which is fantastic so anything that outputs a0 to one value can be used in an alpha if you're worried about it going over one you can saturate it because this side node goes from positive one down to negative one and then back to zero and whatever this will make it look like it jumps up and then stops abruptly。

😡，Like this。🎼Look， if you want to know how to remap a sine wave or a cosine wave。

 or if you want to know what time is doing， then you can check out my tutorial here。😡。

🎼And also my tutorial here。🎼I use Lrps in my grass， I use lurps in my trees， in my bushes。

 in my landscape， making an auto material that goes between grass and cliff automatically uses a lurp。

🤢，🎼Everything here uses alertp the snow on top of these rocks uses alert lup this house has lurps in it somewhere you will never escape lups Lps are the ones pulling the strings okay something that I literally just figured out then is that you can actually put a three or a two vector into the alpha and it will lurp each individual channel based on what the value is so if I have this starting at000 and it's lurping2111 but I have the alpha be red1 then it will only do the red channel between these that's just something that I just found out so that about wraps it up for today to sum it up lup linearly interpolate between two values when you're going from zero to1 in the alpha if you go below zero or above one in the alpha then you end up extraolating which can get really fucking mess。

🎼So saturate or clamp your Als for the love of God saturate or clam you this educational share this video're any trouble that。

😡，🎼I say goodbye。🎼Goodbye。

![](img/6bf5820b5e9db3036129ad8366c3ade4_7.png)