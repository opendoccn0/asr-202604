# PrismaticaDev【中英⚡虚幻引擎开发｜5-Minute Materials】 p46 P46 最小值与最大值 [BV1SwAPzEEHL_p46]

![](img/8397cd7abab050de6647c7c005a2dc7a_0.png)

🎼Hello and welcome back to another episode of five minute Material today we're going to be looking at the min and the max nodes so Min and Max what are they for Min？

😡，And。Max。🎼Each of these has two inputs。😮，🎼Essentially what they will do。😮。

🎼Is min will choose the lower of the two inputs and output it on the other end and Max will do the other。

 it will choose the higher value and spit it out Now if you're doing something like zero and one。😡。

🎼And we chuck that into base color you can see that we get one on this on this plane here。

 one white is one and for the men if we have zero and one we get zero as the output so thank you very much and now I'm just kidding。

🎼Why dot I always say that， it's not even funny。😊，🎼What can we actually use these for well if you are familiar with the clamp node？

😡，🎼Also the saturate node which is just a kind of hard coded zero to one clamp that is cheaper essentially what max and min are are one way clamps let's say we had some value that was going from like negative 100 up to positive 1 thousand0 maybe it's like a world position coordinate or some you know effect that we're doing and we wanted to be like okay well I don't want any of the negative values I want to truncate the negative values you could use a clamp and set the max to like you know super mega giga high but that's a bit of a waste that's a bit of a waste of well space and it's also a waste of a computation because obviously you know it has to clamp it on the upper end so in the case of let's say we've got a gradient I'm just gonna grab a linear gradient。

😡，🎼We're going to get the U channel and you know， let's say it's our input and we're going to put this to base color and let's also just set that to zero and we'll put a parameter in there for now as we change the parameter。

🤢，🎼It kind of gets darker and darker， you can almost see this optical illusion line forming。🤢，🎼And。

 you know， obviously that then goes down to zero， so this is just clamping it on one side only。🤢。



![](img/8397cd7abab050de6647c7c005a2dc7a_2.png)

🎼ussing a you know like a static global value， so the other way that min and Max are commonly used if you're familiar with Photoshop and the layer blend modes。

 min and Max essentially act as lighten and darken so let's say I've got again this gradient here。😡。

🎼And this gradient here， which is black on this side， the other one's black on this side。

 So if I said max these gradients over one another。

 then it's just going to choose the higher value from both of them and if I did min，😡。

🎼It will choose the lower value。😡，🎼Out of both gradients， So this is different again。

 to multiplying them together。😡，🎼Which would give us。🎼A different looking， you know， gradient。

 you can see that that kind of clamped line diagonal disappears。

🎼And that's because when we're multiplying down this end， so we're multiplying this one's 0。

5 by this one's 0。5， which is 0。25， which is why we get this sort of darker region in the corner。

 when we're using min， it's saying， okay， we've got this gradient 0。5 and we've got this gradient 0。

5。😡，🎼We're just going to choose 0。5， which is why we get this kind of diagonal optical illusion line that isn't actually any brighter it's just a weird。

🎼It's just a weird optical illusion Now this does work for textures so if we have a texture sample let's just grab like a noise texture we've got the R noise here so the way this differs for our multiplying if we just get one of the gradients and multiply it by this noise。

🎼And then we compare that to min of the noise。🤢，🎼And there is min。

🎼And then obviously we can do the same with Max it's just going to be the opposite kind of thing bam bam bam and there we go so again this is just choosing the higher value of the two now you can plug。

🎼You know， colored values into。😡，🎼，🎼The min and the max？😮，🎼And what it will do is just。😡。

🎼Essentially break it into three and apply it， you know， one by one for each colour。

 so it'll break it into。😡，🎼RG and B max each of them or min each of them and then give you the result whereas in Photoshop I believe it would desaturate everything first then apply you know the the masking and stuff so somewhere that I use these a lot is in the the psma escape upcoming update like the the rivers and the foam water update stuff so each sort of type of foam has its own mask there's a lot of masking you know in here a lot of those masks are。

😡，🎼Maxed over the top of one another so you can just chain a lot of maxes together instead of necessarily adding them together which can you know let's say you've got a lot of masks that are between zero and one and you want to combine them all without going over one you could max them all together and it will just choose for any given pixel choose the highest value of all of the ones that we've combined together rather than adding them all on top of each other which increases the values you know further and further so that is the min and the max node very simple very useful。

😡，🎼And very cool so thank you very much for watching if you do want to support monetarily you can do so as little as $1 per month with the Patreon in the description and make sure you are subscribed for a very full prismatic year ahead。

😊，🎼So with that， we say goodbye。😮，Goodbye。🎼ね。

![](img/8397cd7abab050de6647c7c005a2dc7a_4.png)

🎼，🎼，🎼，🎼。