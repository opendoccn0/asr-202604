# PrismaticaDev【中英⚡虚幻引擎开发｜5-Minute Materials】 p32 P32 预蒙皮节点 __ 角色着色器必备！ [BV1SwAPzEEHL_p32]

🎼Hello and welcome back to Five minute Material， The show。😊。



![](img/cc4c8bfd1e39641f32657c0004628b6c_1.png)

🎼Today we're going to be looking at the pre skinned。😡，🎼Local position node。Let's。

🎼Jump straight into it。🎼And this is the node that we're going to be talking about so prekinned local position。

 let's chuck it into the base color， what does it do it gives us an error。

 pres skinkinned position only available in the vertex shader parts through custom interps if needed。

 let's go vertex interpoator which I do have a video on let's。😡。

🎼See what this is doing well you can see that it is a local position node so if we rotate things。😡。

🎼This will kind of move along with them if we look at the axes with the little widget。

🎼You can see that the blue is on this face the green is on this face and the red is on this face Now you're probably thinking Charlie what the hell we've already gone over this。

 it's like world position or it's like you know object pivot point or blah bh blah blah blah the reason this is good。

😡，🎼Is because as the node says it is pre skinned data， so if we actually grab our character here。😡。

🎼And we get them to use an animation， use animation asset， let's go like run loop。

 you can see as we scrub through this animation。Our character actually preserves。

🎼It's like this has been painted onto them before the animation has been applied so you can see on his hand he's got this little bit of cyan and as we go through the animation it is still in that position same with the same with everything if we were to instead use local position。

😡，🎼Not pres skinned。😡，Then。🎼You will see that as we move through this animation。

🎼It's kind of more visible here that it's getting kind of painted on after。🤢。

🎼The animations being applied you can probably start to begin to see why this could potentially possibly be a really handy tool so first thing we can do with this is we can use it to。

🤢，🎼I don't know， project a texture onto our character， you know， maybe from above or something。

 so we could get mask。🎼component mask RG texture sample eat that on there and let's just eat that into here again this needs to be in the vertex shader stage so we're going to run it we're going to run the coordinates through the vertex interpator not the output of the texture that's an important difference we're also going to divide this by some number。

Divide， divide。🎼This will give us the you know the tiling size。

 so we have the Charlielley thumbs up texture you can't really see。🤢，🎼Really what's going on。

 but it's being top projected and as we move through it stays。😡，🎼In place so again。

 kind of useless so far。😡，🎼However， you could set up a Tri planer texture projection。

🎼Another really handy thing this can be used for is for positional masks。

 so you could say pre skin local position masked in。😡，🎼B， and we could just get alert lurp。

 maybe we can have an offset using divide。🤢，🎼The shortcuts for them are just A and D and click。

 so we just chuck some scalar parameters in here， S and click。🎼And we put this into the lab。

🎼Let's say we had a character that was half submerged in water and then got out of the water。

 for example， let's say our character is I don't know。

 yellow by default or this kind of gold color and when they're wet they are， you know？🤢。

🎼A kind of darker， less yellow color， as always this needs to be。🎼Vertex interpolated。

🎼Never forget it and if we look at our character then we will realize that I need to saturate this value。

 we need to clamp it and if we start fiddling around with this so let's say like a blend softness of 100 you can see here as we move this up the character it will be applied before the animation happens so。

😡，🎼You know the the hands， the hand is wet or muddy or whatever the effect is。

 and as if the hand gets animated to go， you know， even above the head， it will still remain。😡。

🎼Affected， whereas if we look at it in just local space， then you'll see as it is animated。

 the hand over here is is， you know， muddy。😡，🎼And then as the hand raises up， it's not muddy anymore。

 so again， another really handy use for this note。😡，🎼Last one we're going to talk about。

 this is kind of a synergy with one of the previous videos。

 which is noise so we can actually use noise or you know vector noise。😡。

🎼Let's just do a 1D noise for now， but we can actually pump in the pre skinned local position as the position for the noise and then。

🎼We actually want to。🎼Do this。😡，🎼Into there as the coordinates not as the output of the texture so you can see now again we've gone over this example a million times but the noise moves with the character during their animation and it also moves you know when they're rotated and also when they're moved through the world because it is a local position obviously you can replace any kind of you know world position effect with this node and it will follow the character or the actor around and it will also take into account the skinning well it'll be pre-skinned as the node says so。

🎼Hopefully you find some use out of this one I know I found heaps of uses and hopefully you find some use out of today's video sponsor Skillshare Skillshare is an online learning platform with literally hundreds of thousands of members with literally thousands upon thousands of very high quality tutorials guides video。

 classes you name it for example you might have an old DSLR camera laying about that you don't really use you don't really know how to use it properly but justin bridges has you covered with his fundamentals of DSLR photography which covers everything that you need to know in order to operate a camera It's all synergistic and it also applies to video games and video game design lighting and framing and cinematography all very important in video games so if you are looking to broaden your Sllet make sure you click the link in the description to get you one free monthth trial of Skillshare so thanks once against a Sllshare for sponsoring this。



![](img/cc4c8bfd1e39641f32657c0004628b6c_3.png)

![](img/cc4c8bfd1e39641f32657c0004628b6c_4.png)

🎼Video and welcome back to five minute materials， the show where we。😊。

🎼Today we're going to be looking at the pre skinned vertex normal node。

 so the node in question pre skinned。😡，🎼Normal let's just plug that straight into the base color。

 you're going to see we get a an error so instead let's go vertex interpator if you don't know what the vertex interpolaator does。

 I have a video on it search it。😡，Now that sounded really snay， didn't it？



![](img/cc4c8bfd1e39641f32657c0004628b6c_6.png)

🎼Cut that base color is now giving us the normals。😡，🎼If we look at the things。

 you can see here even as we rotate the character around the normals stay the same and you can also see as we animate it as though they were in a Tpot when they。

🎼had this kind of painted onto them what can we use this for Well one thing that I use this for doing things like masking directions of the character let's say we wanted the character to kind of get wet or get snowed on from above。

😡，🎼But then when they move around。🎼You know， it kind of stays。

🎼Where it is the way we would do that is pre skinned local normal vertex interpoator。

 we're going to mask this in。😡，🎼BB movie classic and then we could just chuck that straight into the base color and this is going to return anything that is facing upwards while the character is in its its reference pose so for example if this was in its default pose。

😡，🎼You can see that anything that's facing straight up is painted white。

 anything that is facing sideways or downwards is painted zero and then when we do animate the character。

 you can see that this doesn't change so you know the parts that are now wet aren't going to change when the character starts moving around now if we were just using the vertex normal in world space then you'll see that the mask kind of moves around as the character does。

😡，🎼Now this obviously can be useful in some situations， like， for example。

 if we wanted the clothing of the character to like droop downwards if it was wet or something。

 we'd want to be doing that in world space， but for something that's supposed to look like it's painted onto the character and not kind of moving around as they do。

 then the pre-skinned，🎼Vertex normal is。🎼The way to go。

 another thing you can do with this is construct a tri planer texture map。😡，🎼For your characters。

 using the pre skinned local normal in combination with the pre skinned。😡。

🎼Position so you could just grab the worldline texture。

 material function that comes in with the engine， just eat these。🎼Into here and。

🎼There let's just get a texture。Fantastic。🎼And we'll just put that into there and now if we go to our character。

Then。🎼Yeah， this is this is stuck to them， so it's a try planer texture。🤢，🎼But。

🎼Pre skinned and in local space， so as we move our character around。

🎼Move them back and forth and as they're animated， this will all be。

🎼In the correct spot as though it was painted onto them before any of that happened。

That's kind of a quick explanation of the。🎼Pre skinned local vertex blah， blah。

 blah node just to recap you can use it for directional masks on the character that actually move around with them when they're animated and you can also use it for things like try plainer character text during so if you do find this educational and or entertaining make sure you drop a comment in the in the below。

🎼And also subscribe to the channel if you haven't already if you do want to watch me do this kind of stuff live join us on。

tv/matic if you do need help with anything unreal engine related or you want to ask any questions about any of these tutorials in our Discord which I've linked below and be shout out to all the patrons who help keep this channel alive clap clap for the clap for Pats I guess with that we say。

Goodbye。

![](img/cc4c8bfd1e39641f32657c0004628b6c_8.png)

🎼Yeah。🎼。