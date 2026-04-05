# PrismaticaDev【中英⚡虚幻引擎开发｜5-Minute Materials】 p14 P14 钳制节点 [BV1SwAPzEEHL_p14]

🎼Hello and welcome back to five Min Mater the show where we demystify every node in the Unre Engine material graph today we're talking about the clamp node so let us begin What does the clamp node do if we grab a clamp node？

😊，🎼And we've just got this cloud texture here， you can see it's on our sphere， on our circular cube。

🎼And we put this in there， we put this in there and。😊。

🎼No difference absolutely nothing Yeah that's because our default settings are zero to one so if I put in a parameter or two。

 then you can see as I increase the minimum from zero up to whatever。

🎼It is affecting the black parts of the texture and so what it is doing is it's setting a limit and so it's not letting anything go below 0。

25 and anything that is below 0。25 will become 0。25 now I'll go over this in like a paint diagram at some point and so if we were to now you know lower that one again and do the same thing with a maximum then we lower the maximum you can see it's doing the same thing but with the white values it's not letting them go past a certain point now this has a lot of utility functions so if we were to be using a lurk。

😡，🎼And maybe we're lurping between two colors， those colors being like a nice sort of。🤢，🎼Desaturated。

 I don't know， lavender color and also lavender colored blue， I don't know what color lavender is。🤢。

🎼And let's say we were using this texture， but like multiplied by two or something or three。

 let's go three be bit crazy so the alpha in this lup is uncped and you know it will give us interesting results that are unexpected so you can see here that this。

😊，🎼Red or this kind of brownie color。 This isn't what we specified。

 This has gone beyond what we wanted it to。🎼If we were to instead clamp this。

🎼Then you can see it tames that now that we've clamped it it is no longer extraolating information it's only interolating between these two values if you are confused at what Lrp does and why this happens you can check out my video here but essentially clamps can be super super super useful for this very reason if you are using a clamp 0 to1 you can just use a saturate note which does the exact same thing they're identical except this one apparently is free on most modern graphics hardware as it says in the tooltip there but I'm pretty sure that a clamp0 to1 would just get optimized into a saturate when it gets compiled so I wouldn't worry too much about that so now the fun part of the video let's jump into paint so we've got a graph here right we've got0 down here one up here and let's say the value of our texture is doing this you know0 is0 one is one so we could put the max clamp at 0。

5 and so our。Graff would end up looking like this。🎼But then we're free to do whatever we want with this now and this truncation will remain there like if you see my basic math tutorial here then you'll know that you know when you multiply something into the base color or any of the other channels other than amissive it will truncate up here like it won't output anymore but it's only doing that at the output so by clamping something before it gets output it we could get this and we could you know add 0。

5 or we could add 0。25 or we could multiply it by 1。

5 and then subtract it or something and this sort of clipped part of the texture will always be there definitely one of those nodes that you know you should just experiment with and see what it does and if you start to think about luminosity or scalar values in the way that you know I've showed in paint you can sort of think up a lot of really useful ways to use this node other than you know being safe when you're plugging into。



![](img/bbb01c311bf7e4acf00fdb5c51ab4d94_1.png)

🎼als of Ls and stuff like that So that's all for me today I hope you feel enlightened now that you know what clamp does and how it can be used to some degree if you did find this educational or entertaining then make sure you subscribe to the channel to keep up to date with everything materials and animation and you know Prismatica in my game and if you really enjoy what we do here on the channel and you want to support us further you can check out our Patreon below so that's it from me and with that I say goodbye。

🎼Goodbye。

![](img/bbb01c311bf7e4acf00fdb5c51ab4d94_3.png)

🎼三分な？

![](img/bbb01c311bf7e4acf00fdb5c51ab4d94_5.png)