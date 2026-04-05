# PrismaticaDev【中英⚡虚幻引擎开发｜5-Minute Materials】 p24 P24 每实例淡出量 [BV1SwAPzEEHL_p24]

🎼Hello and welcome back to five minute materials， The show where we demysify every node in the unrealre Engine material graph today。

 we're going to be looking at a cheeky little node called the per instance F amount so。😊。

🎼Jumping straight into it what is this node used for Well if you're using any kind of foliage in your scene。

 whether that's a part of your you know grass landscape grass type output and stuff so this like you know generated grass and whatever or if it's preplace foliage in your scene。

 then you'll know that you get this cu distance setting which has a minimum and maximum value so why I get my bushes here。

😡，🎼And I just say to them， okay， your minimum is going to be。

🎼1000 units and your maximum is going to be。🎼I don't know， 3000 units。

 you will see that as we start to move away from these。😮，🎼They just kind of disappear， right？

🎼Looks kind of garbage not very useful they're not really fading out so what we're going to do is we're going to go to the material of our foliage or whatever is you know fading out and we're going to grab the per instance fade amount node。

😡，🎼Wow， now if you're smart， you won't be using translucency for your foliage except in very rare cases。

 but what we're going to want to do with this 99% of the time is put it into a dither AA node。😡。

🎼And then we're going to multiply。😡，🎼Our opaci mask by this。

🎼So whatever's going into our opacity mask， you know。

 you might have some texture for your your foliage and whatever。

🎼We're just going to multiply this by that end result， we minimize and have a look at our foliage。

🎼And it looks， you know？🎼As normal， but you'll see that as we get out to a thousand units away。

 that these are going to start fading out smoothly。😡，🎼嗯。

🎼And by smoothly I mean it's using dither AA and this is based on distance as well not by screenspace So if I zoom in here and see that they fade out until they kind of pop out of existence the reason they pop out of existence like that is because the dither pattern by default in unrealal doesn't have a very good pattern on the lower end of it it might be better if we set this to not be the random pattern and instead use the more uniform pattern so again if we go here。

🎼Okay， that's better it's not perfect but。🎼It's better than them just popping out of existence so if you were a player and you had some foliage that was really far away or some grass that was really far away。

 it really helps to make the the popping in and out less obvious I guess So what this is actually doing this node。

😡，🎼Is that it's returning a1 to zero value？😡，🎼Based on the the cu distance that you've set in your foliage so you know。

 we could use this for something dumb as well just to demonstrate we could have。😡。

🎼Our foliage going from zero to one in its color， so now you can see as I go from you know。

 being close to it。😡，🎼It's one and then as I reach here it'll turn black and then it'll fade out because it's reached the end of its cu distance The reason we use diered AA is because it's super super cheap and you're going to be doing this on a lot of overlapping foliage and whatnot and the dither effect is a screenspace effect if you want to learn more about dithering check my video out here now if you wanted to do this to our grass all we would have to do is go to our landscape grass type thing。

😡，🎼And go to our grass。🎼And then all we would need to do is go to the start cu distance。

🎼3000 and cu distance5000 and we' just smack that in here so that's gonna do it for today that was the per instance fade mountain node Basically just creates a one to zero gradient based on the cu distance that you set in the foliage tool or in the landscape grass typespes if you found today's video educational or entertaining make sure that you like this video to get it out to more people subscribe to the channel if you want to stay up to date with more tutorials and videos and me just kind of。

😊。

![](img/d0ce975b7852b5f1818ed00e99700a0c_1.png)

🎼Rammbling for a few minutes and if you do want to go one step further in supporting these videos。

 these tutorials， you know the entire YouTube channel。

 you can do so for as little as 1 per month in our Patreon which is linked down below so I guess with that。

I say goodbye。Goodbye。🎼St。🎼う。

![](img/d0ce975b7852b5f1818ed00e99700a0c_3.png)