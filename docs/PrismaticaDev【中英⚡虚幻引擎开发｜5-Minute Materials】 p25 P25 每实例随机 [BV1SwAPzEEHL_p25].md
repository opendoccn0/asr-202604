# PrismaticaDev【中英⚡虚幻引擎开发｜5-Minute Materials】 p25 P25 每实例随机 [BV1SwAPzEEHL_p25]

🎼Hello and welcome back to  five minute Mater the show where we'd demystify Ever node in the unreal Enginement Thegraph today。

😊，🎼We're looking at the per instance random node so jumping straight into it let's say we have some foliage this is all instance foliage which is you know what gets placed when you use the foliage placement tool that you might be familiar with this also applies to anything that's using you know an instant static mesh component and it also applies to landscape grass types of which。

😡，🎼Mine is not showing up at the moment for some unexplicable reason。

 so if we jump into our foliage material and we get our per instance random。😡。

🎼Doubli do then what this is going to do is return a random zero to one value So if we put this into a lup。

😡，🎼Al right we're just gonna to roll with alertp3 color because all of my search functions are all out of order so if we just get three random mask colors and we put them into the A B and C of this threeLp and we put that into the base color and we have a little look at our foliage you can see that it is all different colors it's a I guess random colors you could see basically this can be used to create a lot of variation in your foliage without creating different materials now you don't have any control over you know which is which so if I really wanted this one to be blue。

🎼There is no way to do that as far as I'm aware so the last thing I want to talk about is the fact that this doesn't work with non instance thingmjis so for example if we just went into our foliage bushes。

😡，These ones。And we just smacked one of these down。

You can see that none of the randomness actually applies to this。

🎼This little foliage because if I get another one， it's red to and another one。

 and at this point I don't think it's a coincidence anymore。

 so what we could do instead is going a little bit out of scope of today's video but。

🎼What we could do instead instead of using per instance random。

🎼We could instead create our own pseudo randomness by getting the world position we're going break it into its float3 then we're just going add all these together and then what we will do is probably the cheapest way to do this is to frack it if you don't know what frac does it basically just removes anything left of the decimal place so it's always 0。

0 up to 0。999999999 so basically we've got the world position we've taken all three coordinates added them up so it's like a ridiculously big number then we've just truncated everything left of the decimal place and then we put this into the alpha of our。

😡，🎼You know， just me Bly dolies and then when we hit play， I've actually made a grave mistake。

 we're actually going to use the pivot point instead of the absolute world position。

 I don't know why。😊，Right， pivot point。🎼Object pivot point Anyway， if we have a look at our。😡。

🎼Actors you can see that they are all random colour now and if we move them， you know。

 they'll just kind of flash different colour until they stop moving so obviously you don't want to be using this for anything。

😡，🎼That is moving stationary objects only please。🎼And yeah this is just a nice way to get some random variation or pseudoran variation between static meshes that you've placed in the world so yeah there you go if you're not using instances then this is just another way that you can get a you know per instance random into your material so what did we learn today well per instance random returns a random number between zero and one per instance index of your you know your foliage or your landscape grass or your instance static mesh components inside your you know actors and whatever it can be used for literally anything that needs randomness you can also use it to randomly seed your textures if you don't want your textures to all be in the same position if you're using like tiling textures or something on your foliage you can just basically add that to the UVs and it will offset it by a random amount for each foliage？

🎼t so that's it for today I hope you enjoyed the video make sure you like this video and subscribe to the video and if you want to go one step further in supporting the video then you can do so for as little as$1 per month in our Patreon which is always linked below if you do need any help with anything unrealentrelated make sure you join our discord which is also linked below share out to the current patrons you guys are。

😊，🎼Pretty fantastic and I guess with that I say goodbye。😊，Goodbye。



![](img/cdea230c09bfc295e6ed4f18b3a89f64_1.png)

![](img/cdea230c09bfc295e6ed4f18b3a89f64_2.png)

🎼。

![](img/cdea230c09bfc295e6ed4f18b3a89f64_4.png)