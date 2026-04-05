# PrismaticaDev【中英⚡虚幻引擎开发｜5-Minute Materials】 p39 P39 贴花入门 [BV1SwAPzEEHL_p39]

🎼Hello and welcome to my video about decals within Unreal Engine 5 today we're going to be talking about how to place decals。

 how to make custom decal materials and all of the other options and optimizations that come along with。

😊，🎼Deals we're also going to be talking about the downsides of using decals and what the alternatives can be so without any further ado let's get stuck straight into it so the first thing that we will want to do is to get a decal actor now a decal actor is just an actor that contains a decal component so you can use decal component as part of you know one of your custom actors and whatnot now first thing you'll notice is that this is looking quite terrible it's all stretched out as because by dec the decal is going be facing upwards so let's just rotate this bad boy and like that and you can see that we're printing something to any mesh in our scene that is set to receive decals now by itself this is kind of useless this isn't really doing anything it's just making everything look you know a dark gunmet green。

🎼What you will want to do is to make a new material right click material then we're going to double click on this material and we're going to turn it into a decal material now the way we do that is we go to material。

Domamain。🎼And we're going to turn it into a deferred decal bam we get an error straight away using deferred decal domain can only use blend modes translucent alpha composite or modulate so we are going to go to blend mode we're going to go to translucent and you can see that we have all of our outputs back so let's experiment and just get I don't know red and put red into the base color hit save。



![](img/77d34bc4402a846b4937f73f4e1a4554_1.png)

![](img/77d34bc4402a846b4937f73f4e1a4554_2.png)

🎼Close and let's go click on our decal actor and we're just going drag our material into the decal material over here and see bam everything is very red very cool it's doing exactly what we asked to Now again this is quite useless so what you may want to do is to mask this out using you know like an alpha texture of some sort let's just do you know something really common you know game designers love blood they love blood and guts and soda gamers you know games make people violent etc。

 etc ce so let's grab a texture I'm just gonna find one of mine called explosion decal texture。

🎼And it is going to go into the opacity and now we can see that this decal is blending into the thing that it is projected onto we could make this you know a bit more convincing by using a method called height lurping where we get a transition value so we're just going to do a parameter called opacity。

🎼And we're going to subtract one from the texture， then we're also going to multiply our transition phase by two。

🎼We're going to add them together。🎼And apply some contrast， cheap contrast， bam bam。

 we'll put this at like I don't know five or something。And put that into the opacity。

 So now we have a really hard edged。🎼ABod splatter thing。

🎼when you know when it isn't zero now this is gonna come in handy later on because we can actually make decals automatically fade in and out if we're using the the decal actor aside from just outputting a color value to print to you know any other mesh decals can also send through normals metallic roughness specular amissive so if we just go to our normal and we put in001 which is just an outward facing normal you can see that it is overriding the normals of the thing that it's on so the normals here are completely flat and you know the wall has its its usual normal textures the other things we can change are the specular。



![](img/77d34bc4402a846b4937f73f4e1a4554_4.png)

🎼And the roughness， we can put the roughness down to zero， and let's also put the metallic up to。

 I don't know。🎼One or something Blood is very metallic it's got lots of iron in it and now you can see that this is actually reacting to the light you know in terms of its specity and its roughness different than the thing that it's been placed on we might want to not affect the base color and only you know maybe we want something to look wet or like you know damp or something so we can just take out the base color and our wall will use the same color you know as it usually would but now we've just changed the specular and the roughness of the wall so decals can be very powerful when it comes to you know doing like graffiti and grunge textures adding extra little details to you know a city or a landscape by just adding extra little bits that aren't actually a part of the underlying materials you know material but they do come with one。

🎼Significant downside and that is that each decal that is on screen is one draw call Now the keen eyed among you may have noticed down here we have a bunch of settings for the decal actor I believe these are actually a part of the decal component we have something called sort order we have the fade screen size we have the fade start delay fade duration fade in duration fade in start delay and destroy owner after fade we also have the decal size in here but usually you'll just be you know doing it manually。

🎼With the actual like scale of the actor and whatnot there's also a decal color option which isn't actually going to do anything unless you specify in the material the decal color node this is very similar to how particles sort of interface with their own materials Now the more important of those red nodes is the decal lifetime opacity。

😡，🎼So this will actually automatically fade in and fade out the DL component if you've set you know a lifetime fade。

 you know， those options that we just went through before。

 so we can multiply our opacity you know that we set up before。😡，🎼Multiply bam。

 put that into here and hit save if we just set the fade in start duration to 0。

01 because there is a bug it seems if it's set to 0， it will default to 0。

1 and it will also not fade out properly but。🎼You get the point if we hit simulate or play then you'll see that this will just fade out on its own。

 we don't have to touch it and then after it's finished we've said it to 10 seconds it should yield itself from existence there it goes I didn't I didn't touch it。

😡，🎼No hands， no hands so this can be really handy if you know you've got like a like gunshot bullet holes and stuff you just want to shoot them around everywhere。

 you just want them to delete themselves after a certain period of time because again the more decs that you have at any given time on screen the more performance it's going cost because each one of them is going to have to get drawn to the debu each frame if you've been around this channel long enough。

 you'll know that，🎼Draw calls are our arch nemesis Now someone in my chat did just remind me。😡。

🎼That the decal color node。😡，🎼can actually be used to transfer data from Niagara into a decalL material so in Niagara we'll cover this in a separate video but you can natively use decals in a Niagara system so you could have like little particles flying off everywhere and then on collision they spawn a Niagara decal and one of the only ways that you can pass in custom data to those Niagara decals is with the decal color input so you don't necessarily have to use this for you know RG and B color you can just be like okay let's use the R to do I don't know the amount that the fire embers are glowing when they spawn the decals and then the alpha can be the opacity I'm pretty sure the decalL lifetime opacity still works in the Niagara decals but you can basically just use these for any arbitrary values。

🎼You need to pass into your materials， so if you've watched my particles and materials， video。

 Niagara materials， something something， this would essentially replace the dynamic p。😡。

🎼Noode for your Niagara decals right， so let's talk about how do we stop decals？😡。

🎼From appearing in places that we don't want them Now you might think oh well surely there's like decalL channels or something。

 but unfortunately there is only one decalL channel which is the the de buffer we're going to talk about the de buffer in a followup video but we can disable the use of decals in two places and two places only one of them is in the mesh itself so the primitive that's in the world we can go to receives decals we can turn it off so that's just going to exclude this mesh from the de buffer pass but we can also exclude the material of the mesh。

😡，🎼From receiving decals so if we go into my you know my props material and we look over on the right hand side I'm we look over on my right hand side underneath my big face we can search up decal and we have the decal response de buffer so this is just the default decal response and we have a few options here we can see none so you can see that now the decal has disappeared completely from this material even though the mesh is set to receive decals and we can also just change it to just color just color and normal just color and roughness blah blah。

 blah blah bla so if I just set color only then you'll see that our shiny effect from before isn't going to be there and it's just going to use the underlying materials roughness and specular and metallic you know values in the output so let's set this back to color normal roughness。



![](img/77d34bc4402a846b4937f73f4e1a4554_6.png)

🎼the time being and we're good to go now another thing about decals being in places that you don't want them to be is to do with the actual decal projection box so if I put another mesh right behind this one and we make this decal projection box really large then you can see that it isn't exclusive to the thing that it hits first so decals go through stuff。

😡，🎼And so what you'll need to do， you know， if you're doing level design and whatnot。

 you can just make this really， really thin。😡，🎼So that it only sits right on the edge of the wall that you want on you can see in this case I've said it to be like giga thin there we go now you will probably want to disable decals on all of your characters because you know if a character then walks up to this wall they're just going to get like a face full of you know this shiny red fluid which is going to kind of look weird because then it's just going to immediately disappear when the character moves away from the wall and that brings us to the alternatives for decals so one of the main downsides of decals is the draw call cost and also the sort of uncontrollability of you know what is interacting with them and kind of how they're projected and how they're placed and all that kind of stuff。

😡，🎼One of the most common alternatives to decals in terms of level design on your static meshes and whatnot。

🤢，🎼Is to use vertex pain so this moss and this you know， broken stone texture， these are not decals。

 these are actually a result of。🎼Vertex painting， if we go to mesh paint， we can， you know，lah， blah。

la， blah， blah。🎼Now the downside of vertex paint is that it needs to be predefined in the material itself so we wouldn't be able to you know have moss and stone and blood and you know two other effects because we only have the RGB and a channels to use as data to lurp between you know a set of predetermined effect whereas something like a decal you know we could put like a graffiti tag on this wall and the wall doesn't need to know anything about that graffiti tag in its own material Now another benefit that decals have over a vertex paint is that decals are rendered on a pixel level so even though this part of our you know our wall mesh is very low poly we still get the pixel details from the decal whereas something like vertex。

😡，🎼paint we're limited by the density of you guessed it the vertexs Now obviously that can be broken up by you know height lus and you know other sort of material blending effects but you won't be able to you know paint again like someone's signature on a wall using only vertex paint Now another advantage that decals have over most other forms of you know editing individual meshes and stuff is that they are very easy to just spawn at runtime so you can just make changes at runtime without having to you know have a plug or an extension that can do runtime vertex painting you don't have to set up you know a render target for a mesh that gets hit and that kind of thing decals are just very globally available That's sort of the main thing that decals have going for them is that they are just very simple and。

🎼Easy to use something something line trace。🎼Ler trace by channel， you know。

 just imagine this is your your gunshot or something get the。🎼Output， break that。

 get the location we're going to spawn， I think you can just spawn a yeah a decal at location。

 it already has it kind of all set out ready to go。🎼We do this。

 the size is whatever you wanted the size to be and 1000。

🎼10d location the rotation I believe is the impact normal I think it's rotation from Xt don't quote me on this this is just a very general you know sort of do that you might just have to play around with what you get the rotation from in the in the decal but then just select a decal material test decal lifespan 10 seconds if you wanted to change any of those other settings at runtime you can do it here where it would be like fade you know fade duration fade out fade screen size blah blah blah blah blah and that would just spawn a decal at location so to summarize decals they are very flexible you can spawn a lot of them super super easy they're very easy to use you can choose which channels of the materials they override you can use them to just alter the color of。



![](img/77d34bc4402a846b4937f73f4e1a4554_8.png)

🎼Something just the normals of something just the you know roughness and specular of something using the decal actor or the decalL component you have a bunch of parameters that will automatically faded in and out and also delete the decal so they're very easy to manage and you can also use the inbuilt material nodes。

 the decalL color and the decal lifetime opacity nodes just to make them interface with materials in specific ways especially if you're using Niagara decals which we will talk about in a future video that's about all there is to know that's sort of the basics about decals in unreal 5 if you did enjoy the video or learn something new make sure that you are subscribed because there are plenty more videos to come and a big shout out to all of the patrons who support the channel for as little as $1 per month you guys are。

🎼Very， very cool， I really appreciate all the support and with that。😊，We say goodbye。🎼The。Goodbye。



![](img/77d34bc4402a846b4937f73f4e1a4554_10.png)

![](img/77d34bc4402a846b4937f73f4e1a4554_11.png)

🎼，🎼，🎼，🎼，🎼，🎼。