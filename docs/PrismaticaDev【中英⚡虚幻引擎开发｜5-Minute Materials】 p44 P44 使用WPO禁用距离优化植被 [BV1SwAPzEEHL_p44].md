# PrismaticaDev【中英⚡虚幻引擎开发｜5-Minute Materials】 p44 P44 使用WPO禁用距离优化植被 [BV1SwAPzEEHL_p44]

🎼Hello and welcome back to another video about materials that may or may not be around five minutes along today we're going to be talking about the WPO or we position offset Dis distance option so jumping straight in I have a forest of beautiful Australian gum trees and as you can see it is you know it sizable as you may also notice the trees all the way in the distance all the way at the very back over there。

😡。

![](img/2d1d71490d5bfe474b9d5ad239c770e8_1.png)

🎼A still computing their well position offset you know tree swaying leaves blowing animation even though you know realistically no one's going to freak notice that they're moving or not so what can we do about this because obviously world position offset is calculated per vertex so you know for every single one of these leaf cards and you know tree trunk verts and all that kind of stuff you know they're all going through quite a hefty calculation for very little gain so one thing that we could do naively is get the world position of the vertex get the camera position and we're going to get the distance between them then we're going to just apply an offset this is kind of like you know a grace period distance from the camera then we're going to divide it by a number。

😡。

![](img/2d1d71490d5bfe474b9d5ad239c770e8_3.png)

🎼Now this is going to give us the length of the gradient from effect on to effect off。😡。

🎼We're going to saturate that one minus it， and then we're going to multiply all of our world position offset by。

😡，🎼Whatever the result is here we can also just you know visualize visualize visually whether the effect is on or off by plugging it into the base color Okay。

 so you can see now that our trees at the front are white titanium white。😡，🎼And they're moving very。

 you know， very goodly， but the trees all the way at the back， they are completely still。

 they are just not doing much at all and obviously as we move our camera around， we are going to。

 you know， some of these are going to start springing to life。😡。



![](img/2d1d71490d5bfe474b9d5ad239c770e8_5.png)

🎼As we move through。

![](img/2d1d71490d5bfe474b9d5ad239c770e8_7.png)

🎼And you're probably not even going notice this as a player， you know。

 if you're like moving through this forest， you're not really going to notice aside from my really shitly done LODs popping in so you might be thinking oh the problem solved like you know we've disabled well position offset from all of the trees off in the distance but you are wrong you could never be more wrong and that is because the well position offset is still being computed for these ones all the way in the back and that is because all of the well position offset stuff。

😡。

![](img/2d1d71490d5bfe474b9d5ad239c770e8_9.png)

🎼iss still being computed and then at the very end we're just saying oh actually let's multiply that by zero so all of the calculation still gets done but then we just kind of throw it in the bin at the end which doesn't actually save any performance it doesn't save any vertex instructions what we want to do ideally is to。

😡，🎼Almost pre compute a different version of our shader。😡。

🎼That just doesn't have anything going into the well position offset and we want to swap them out at a distance or alternatively just disable the well position offset from being calculated in the first place for a given you know instance。

 a given mesh at a given distance and luckily for us，😡。

🎼Unreal actually has that implemented for us so I'm quickly just going to uncap my frame rate and we're going to go stat FPS I guess and you can see that I need to put down more trees because my computer is simply too powerful so let's just like let's really fuck this shit up let's just。

😡。

![](img/2d1d71490d5bfe474b9d5ad239c770e8_11.png)

![](img/2d1d71490d5bfe474b9d5ad239c770e8_12.png)

All right， now now it's chugging， oh， okay。🎼Maybe that's not maybe that's a bit too much you can see。

 you know we're sitting at about 30 Fps， then if we apply our super， you know， really smart。

 really well thought out camera distance mask， you can see that our Fps is，😡。

🎼Literally the same so let's go back and we'll just switch this to you know having them all animated because you know it's not actually saving us any performance at all We're going to go back to our foliage tool that I painted all these with and I'm just going to select all my trees。

🤢，🎼And we are going to scroll down。😡，🎼To the instance settings。

 we're going to go to the advanced section。🤢，🎼And there is now an option as of unreal five point something。

🎼Well position offset Dis distance， so let's just go ahead and set this to 20，000。🤢。

🎼And you can see that all of the， you know， all of the ones over here。😡。

🎼They're just simply not moving now。😡，🎼There's no fade out， there's no， you know。

 nothing fancy like that， but you can see now in that same position。



![](img/2d1d71490d5bfe474b9d5ad239c770e8_14.png)

🎼We've gained back 10 frames which at you know 30 frames a second is 33% of our performance of our GPU compute time so by actually disabling well position offset from being computed in the first place we can actually save a lot of instructions rather than just visually turning it off Now you'll probably be thinking this looks super dumb because now we just have these trees that as we get closer to them they're just going to like pop into their well position offset and it just looks really stupid Now I believe that this。

😡。

![](img/2d1d71490d5bfe474b9d5ad239c770e8_16.png)

🎼Distance is based on their。😡，🎼Like the actual location of the instance。

 meaning that the the pop in is happening when the pivot point is。😡，🎼20。

000 units away from the camera， so we can actually use that to our advantage。

🎼By going back to our Shar。😡，🎼And we're actually going to use this， which funnily enough， I have 5。

000 units with a fall off gradient of 15，000。😡，🎼Equals 20，000。🎼But instead of doing it per vertex。

 we're actually going to get the object pivot point and we're going to use the mesh particle pivot location。

 we're going to use that distance between that and the camera to you know turn our effect on and off so if we are all the way back here。

😡，🎼The world position offset is completely disabled but then if we move to here the well position offset becomes enabled again but it's being multiplied by something very close to zero that's why you can see that this tree is like very slightly moving then as we move closer it gets multiplied by a higher and higher value until it reaches multiplied by one and so we essentially cancel that pop in and pop out by you know smoothing it over some distance before the world position offset gets disabled Now this doesn't just apply to instance foliage and stuff you can actually apply this to static meshes go to the static mesh component and search up you know disable and then there will be a world position offset dis So the last thing to keep in mind with this you know the slow disabledable。

😡，🎼Of the wheel position offset before we turn it off completely。

🎼Is that this has to be at least less than the number that you set you know on the instance so the well position offset disabled distance we set to 20。

000 so we're giving it a you know a bias of 5000 then over the next 15。

000 units we faded out to zero and then it gets turned off if the total number is greater than the fadeout distance then you'll still get a bit of a pop so one of the annoying things is that you can't just access。

😡，🎼The you know， the distance number in the shader like you can with the per instance fade amount node。

 which if you are using the foliage tool and you know I go to this one there is the culling distance which we can set at you know。

 10，000 units away and then 20，000 units away and we can set that per individual foliage piece。😡。

🎼And then in the shader， we can access that zero to one gradient。

 usually you would use this to like do a ditherered mask。😡。

🎼To fade the foliage out before it just pops out of existence it gets cold so there isn't anything like this for the well position offset disable distance so you have to do a manually you can parameterize it and then you know per material we could say okay well the gum trees I want to fade out I want to give them you know 5000 units of grace and then a 15000 unit fade out but then for something like a little shrub I want it to be like okay maybe up to like 1000 units away and then just give it like a 3000 unit so you do have to kind of keep track of what the disabled distance is per you know piece of foliage or per material you can't just access it easily in here maybe that will change in the future but for now you have to manually keep track of。

😡，🎼The well positioned offset disabled distance Now some people out there。😡。

🎼are absolute sicks and they like to use bone driven foliage I'm just using a character as an example here because I don't have any you know skinned foliage because I'm not a psychopath。

😡，🎼But if we go to the material， there's a little trick that we can use which is getting the pre skinned local position。

 so if you get local position you can see over here there is a local origin pre skinned instance。😡。

🎼If you want to learn more about that， check out my pre skinned nodes。🎼Video。

 but if we get the pre skinned position， meaning our， you know。

 our Scally mesh before the animation and subtract the current position of the verts， you know。

 with the animation applied， we then get an offset。😡。

🎼We position offset that puts it back at its default position so back to apos or in the case of a tree that has some you know crazy bone based movement。

 it will just put it back to being you know a regular R tree and by using distance blend which is just a function that pretty much does the same thing as we made before we can just multiply the offset。

😡，🎼to zero to enable the animation or we can apply this when you know this is at one and that will then zero out the animation so if we have a look we've got a character they're running around you can imagine this is a tree swaying maybe it's like physically simulated or something and then as I move further away it will lurp towards its apos but that's just something else to keep in mind so that if you've got bonebased you know animation of any sort that you need to kind of gradually disable in the shader before you you know turn it off at the actual animation level that's just something that you can do so that is the well position offset disable distance option in Unal engine why it is important。

🎼Is that if we're just hiding calculations done in a shader。

 they're still being computed and then being discarded at the last minute because shaders are。

 for the most part stateless， you know， shaders don't branch in the way that CPU logic does where you can have an if question and it will actually execute you know one side of the branch and completely ignore the other。

 a shader will compute everything that you give it。😡。

🎼And you know then give you the output hope that you learned something new hopefully this saves you some frames on the GPU side of things in your project and if you did learn something new today you are obliged to like this video and subscribe to the channel if you want to stay updated with everything Prismatica and Prismatica dev and tutorials and Unreal Engine and all that kind of stuff if you do want to support monetarily you can do so for as little as $1 per month in a description of the video by joining the Patreon and if you do have any questions that you want to ask me I am live on Twitch a lot and also on YouTube lately so feel free to pop in ask some questions I can do like a little live demo if you're lucky and I hope that you have a great day so with that we say goodbye goodbye。

🎼，🎼。🎼，🎼，🎼。

![](img/2d1d71490d5bfe474b9d5ad239c770e8_18.png)