# PrismaticaDev【中英⚡虚幻引擎开发｜5-Minute Materials】 p42 P42 视差与凹凸贴花 [BV1SwAPzEEHL_p42]

🎼Hello and welcome back to Fman Mater today we're going to be talking about。😡。



![](img/e34a054532650272d965348652f5ed8c_1.png)

🎼Paraax， decals， POM decals， decals POM we're also only covering bump offset in decals because it's notoriously difficult so。

😡，🎼As you can see here， our end result is a decal。🎼That has some beautiful。Parallax effects。

🎼You can imagine this is probably useful for like you know bullet impact。

 some like crazy effects where like the earth is like caving in it's like a portal to another dimension or some shit essentially just whatever you can do with a parallax occlusion mapped texture but in the form of a decal this is sort of a continuation from several other videos particularly the decals video and also the parallax occlusion mapping video and also the bump offset video so if you're not super familiar with any of them then this video isn't really going mean much to you so let's go over。

🤢，🎼Why this is sort of difficult you can see that I have a custom function called Priz parallax occlusion decal if we were to just use the regular occlusion mapping and we just you know copied all of the inputs into this one and then we got our。

🎼Shadow。🎼And parallax UVvs。🎼And we hit save。🎼Then you will notice that something weird is happening with our decals。

😡，It's an absolute nightmare on the top。🎼Our decal isn't too bad。

 it looks pretty much just standard as we would expect。🤢，🎼However。

 when we start to rotate it in particular directions， you can see that it's just not。

🎼It's just not happy Now the reason for this is that the standard parallax occlusion。😡。

🎼Material function operates in tangent space however with a decal。

 it's outputting its normal in world space to be read by， you know the the material underneath it。

 basically when it's rotated like this， it just gets all messed up and the same goes for like being down here。

 even if we rotated this in any。😡，🎼Direction I think it would just be completely messed up if you've tried doing parallax dec。

 this is probably where you've ended up if you've decided to watch this video and I'm going to teach you how to rectify it so the first thing that we want to do。

🎼Is find the parallax occlusion mapping function， we're going to hit browse。😡。

🎼We're going to find it in the engine material functions。

 we're also going to go to our second content browser， if you don't have one， you can go to window。

 you can go to content browser and open up a second or third content browser and then just grab it by the tab and just Y it into here。

🎼And then you can just have two of them open so what we're going to do is go to whatever folder you want to chuck this in I'm going to go to my dump folder decal parallax video we're going to drag this into here。

🎼We're going to copy it very important， you copy it into here and then just rename this you know POM that doesn't suck and then we open it up and you can see we've got the standard old bloody you know absolute spaghetti monster that is the paraox occlusion mapping function however we can make changes to this one that aren't going to like destroy everything so what we need to do in our new parallax occlusion mapping that doesn't suck function。

😡，🎼Is we need to essentially change what the camera vector is and if you do want to use the you know the shadow rendering in the POM。

 then youll also need to change what the。😡，🎼Light vector is， where are you？Hello。

🎼Here it is light vector bam so the easiest way to do this is to get out camera vector。

 let's just copy paste it here， then we're going to use a function called inverse。😡。

🎼Transform matrix， the vector to transform is going to be the camera vector and then I'm just going to copy paste this from the other one。

 but you can just you know， look at it。We're going to get our negative X vector。😡。

🎼We're going to transform it from local to world space， we're going to get our positive Y vector。

 transform it from local to worldspace， we're going to get our positive Z vector。

🎼And transform it from local to world space Now this getss a bit confusing。

 We're going to put our X vector into the Z。 We're going to put our Y vector into the Y and we're going to put our Z vector into the X。

 Then the transformed camera vector。 We are going to save this as a named reroute node we're going to call this custom。

😡，Camera。🎼Vectctor then what we're going to do is we're just going to recall custom camera vector and any place that we find camera vector。

 we're just going to y this motherfucker into it so we're just going to copy paste that。😡。

🎼Shuck that in there， put this there。🎼We're going to copy paste it。

 we're going to just I swear there's one over here somewhere， camera vector。🤢，🎼Um， also feel free to。

 you know， if there's like a bunch of outputs that you're not really using。

 you can just like get rid of them， but。🤢，🎼Let's just be pretty thorough。

 pretty sure that's all of them， oh， nope， hold on。😊，🎼There we go All right。

 and then if we did want to use the shadows， we would just do the same thing but we would be transforming I'm just going to copy pastes so it's easier。

 we're just going to transform the incoming light vector。🤢，🎼And then just put that into。

 I think it only appears in one place， so just going to chuck that in there。🎼And。

🎼Even if you copy paste this， it's just going to optimize it all into one call。

 so don' don't worry about having repeated nodes and stuff the compiler is quite smart so we just hit save。

 we can go into our material， we're going to go to this。🤢。

🎼And we should be able to just look up PoM that doesn't suck and the nodes should all line up because they're。

 yeah， by name， then we're just going to hit save。And。🎼Bamage。

 if I didn't actually expect that to work first go。

 but you can see that we now have our parallax occlusion mapped decals and。

🎼As the material function name would suggest it doesn't suck so as you can see we can rotate this around and the parallax looks fantastic and you can see that these ones down here look great and if we got the shadow output and multiplied our resulting color by that shadow output。

🎼Then you would see that we need to invert our light vector。

 you could do this inside the material function， but it can kind of get a little bit confusing so。

🎼Let's just eat that into there。🎼All right， so now you can see aside from I've got different colors in here now。

 you can see that we have the fake shadows。🎼That we covered in。😡。

🎼The paraox seclusion video this also is accurate when you know they are on the sides of things as for the actual sort of masking that I'm doing in this material I'll just run you through it real quick we're essentially just getting the resulting texture and we're doing a height lup so if you don't know what a height lop is check out my height lop video。

😊，We're chucking a bit of contrast on it and then we're putting that。😡，🎼Into the opacity。

🎼Of the decal output。😡，🎼And that's how it kind of， you know。

 looks like it starts over here a little bit and then it gets stronger and stronger into the middle Another little trick I'm doing is getting a radial gradient so that's like a gradient from the center of the the decal to the outside。

🤢，🎼And I'm actually using that to change the reference plane of the decal what the reference plane is is just where the sort of midpoint of the parallax effect should be so if it's0 then it will be only going up if it's one then it will only be going down and if it's 0。

5 it's kind of a mixture of up and down so 0。5 is the default but what I'm doing is taking that 0。

5 and then adding，😡，🎼Part of this radial gradient to it and so essentially what that's doing is it's just like bulging it downwards。

 but only in the center， not you know， around the outside so that can just kind of make it look like it's really like。

😡，🎼A bowl so we've covered parallax occlusion mapped decals， but。😡。

🎼What if we wanted to use bump offset for the details。

 what do we want to just like a cheap but less sort of fidelous result， what we could do？😡。

🎼Is we can use the bump offset advanced node， so regular bump offset is this bump offset advanced is just。

😡，It's literally the same thing， but。🎼It's just like manually done so if you wanted to know how bump offset set works under the hood。

 this is it what we need to do is instead of just camera vector being the default。

 we just need to do that trick from before where we get our。😡，🎼Our vectors。

 we transform the camera vector by it and that goes into the camera vector。

 everything else can just be the default， you know it's basically the same as the the bump offset stuff and we just get the UVs。

😡，🎼We can smack that into our texture sample and now you can see that we have our bump offset effect。

 which again doesn't look as good。🎼As parallex seclusion。

 it's best used subtly but it is better than nothing and again we would have run into issues with you know rotation and having things on the side of you know walls and that kind of stuff we would have run into the same issues with bump offset as we did with Parallax occlusion mapping from earlier。

😡，🎼There you go that's how we can fix parallax occlusion mapping and bump offset set within decals keep in mind you can also combine this with the the D buffer decals for some very。

😡，🎼Interesting effects I guess you can experiment and find out what works best for you for your given situation so I hope that you learn something hope it's fixed a few little issues for you if you did enjoy it make sure that you liked and subscribe how do I out again if you want to support the channel monetarily you can do so for as little as1 per month in the Patreon which is linked below or you can buy my Prismescape interaction GPU fluid Sim plug the $3499 from the epic Market I'll checkuck a link in the description and with that。

We say goodbye。Goodby。

![](img/e34a054532650272d965348652f5ed8c_3.png)

![](img/e34a054532650272d965348652f5ed8c_4.png)

🎼。