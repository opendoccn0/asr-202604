# Skillshare【中英⚡虚幻引擎入门教程｜Unreal Engine for Beginners】 p13 P13 01_室内概览 [BV1aiAfzCEk2_p13]

Oh， you're back。 hi， I'm sorry for all the mess in my engine studio。 Anyways。

 So I've been working now for， I think， three or four hours on my interior saloon。

 Let's have look at what I exactly did。 So here it is。 And you might think by yourself。

 Jody that you really spent four hours making this Well， there's all of work that goes into it。

 Let's zoom into the details and just have a look at what I specifically did to make a scene like this。

 first of all， right here， we've got a table with some chairs around it。

 And I already gave you guys a tip of always working with inconsistencies definitely working in environment like this where there needs to be more dirt and junk around in the scenery。

 So of course， that's gonna be different when you're creating a modern world。

 We've got some stools over here at the bar and you can see they are definitely not aligned。 Well。

 I've also kind of like rotated them around to make them appear more random here at the window。

 I've actually。😊，To added some foliage as you can see these were painted in just like we did with the landscape that way it seems like the grass it kind of like growing through that window。

 which is kind of funny。 So then we've got the bar itself off right here and you can see I kind of like reuse the table that was standing over there in the middle but I've made sure to add a rotation to it so that it doesn't seem the same so let me just quickly show that to you guys I'm going to making copy of that table So what I did was have one stand here made a copy of it like that and then just rotated that 180 degrees around and now it seems like I have two kind of different tables So the same thing with the barrels that I created here in the back where we have that little corridor also here I made sure that none of these barrels are aligned perfectly you can see the gap here in between this barrel and this one which is not the same as these Also when you put two barrels on top of each other minor details but just make sure that they are not standing exactly in the middle but always。

like slightly to the left or to the right try to look for inconsistencies that make up a world or an environment more real。

 And as you can see here in this corridor， it doesn't really look like a real saloon anymore but like an actual studio Also on the other side of my saloon I still don't have any textures here but that's okay as long as I'm planning to use that side why should I put time and effort into it if I only want to fill in like this way right here then that is more than enough。

 I also created this balcony here on top and those were again created using geometries here So weve got one plane over here and then a second one right here which is taking care of the cutout and I can't even select it it's right here balcony cutout So there again we get a practical example of how to use these geometries we also have some barrels here beneath the sta and again if you want to make it seem like get these are different barrels or buckets what you want to do is rotate them So when I'm going to make a duplication of one make sure。

To rotate the second one。 and now you get a whole different new barrel just made out of the same material。

 let me just delete these two。 And that's kind of how I went further。

 we have some more chairs here underneath the sta and something very typical with chairs。

 kind want to put them on top of each other like this。

 And again you see the esymmetrical in here they are not perfectly aligned。

 I've made an offset and rotation with them。 Also let's have a look here at the cups that I have this is like a pretty cool detail that I've worked on。

 we can see here the cups which are stacked upon each other。

 if we would just take a cup there we go and start stacking them。

 you will start to see that it looks very unnatural because they are stacked to perfectly。

 So what I did again， I've kind of like rotated them a little bit around like you would actually see cups in your cabinet。

 They are always stacked like this like a little bit slaner or something on top of each other。

 which is makes it look a whole lot more real。 So basically that's what I've done and I see that this one right here is floating。

 So let me just put that on。The table。 So that's kind of it for everything that I've made all of this came from the quicksel library super easy。

 You just drag and drop it into your scene。 The time and the effort is mostly spent in where should I place it。

 All right， Now let's talk about decals。 I've used many decals in this scene to really take the et off and you can see all of these floating widgets right here。

 which are actually called billboards。 So these billboards right here。

 they represent these decals and basically what to do is they just kind of a cast a certain texture onto other materials or meshes。

 Let me just take a new decal just to show you how exactly that works， we have seen it before。

 but I want to show that again to you because decals is a very important part of Un engine。

 So let me just take， for example， this dirt piled right here。

 Now one of the first things that you'll notice is that when we're going to drag this into your scene。

 It wants to be。😊，Pte as a material to the geometry。 I'm not sure of that as a bug or not。

 Anyways I'm gonna to hit control Z to and do that action。

 what you want to do is always drag any of the decals onto an actual mesh like for example this stair pole right here and then it kind of works then it's okay so I'm going like place this somewhere else right here so that we can see it better what's going on we can see it is arrow right here which is the cast of the decal basically that's just a flat material as you can see but from looking at it from the top it does feel like something more two dimensionmenional So anyways we can kind like rotate that around and anywhere that that arrow is pointing to it it be cast it to let me just set on my raster for the rotation let's say that we want to like cast this onto the wall right here so what we then want to do is rotate that 90 degrees this way and 90 degrees that way there we go。

 It can now bring that closer to the wall and you will see that it will be cast it onto it。

You will always kind see these stripes right here and that is because of the thickness of the box that goes around the decal cast right here。

 so let'm me just put this back a little bit so we can use the scale options to make that box smaller as you can see the casting area will be a whole bunch smaller So let's now bring that casting box again against that wall and there we go it will now reveal itself that is definitely something to play around with the first time that I worked with decals it was also a little bit of a frustration that I just couldn't get them right but eventually you will you just need to place a lot over your scene and it will become more clear to yourself how exactly they work but essentially that is what I did。

 I'm going remove this dirt on the wall as that doesn't really make sense but all of these dirt pieces here like this entire dirt here on the wallpaper let me just uncheck the view of that for a moment you can see here how that is just a decal and of course if you don't want your decal to be cast onto something like for instance。

was this decal that I had right here I didn't want it to be applied to the pole of the stairs right here because it would just stretch out the material and just didn't really look good。

 So with that selected here， this pole I can go into the details panel search for decal and actually from there make sure to uncheck receive decs if I check that you can see here what that looks like and that stretch is really looking that and I didn't want that so that's the reason why I uncheck that option So for any other mesh in your scene or 3D object where you don't want your dec to be cast on make sure to uncheck that option I used also many decals in the corners and you'll see that here at this bar because if you think about it dirt always goes to the corners as we walk into a room we always kind like push the dirt to corners into edges So that's definitely something to pay attention to I also have some rubble here around this pillar and also here in the corner you can see。

Of this dirt， which makes sense for this scene。 All right and that's pretty much it， by the way。

 you can also work with 3D models right here， I just laid down some bricks which also act as some rubble or some dirt on the floor but of course the big up that we have with 3D models is that they are3 So if we look at from here we actually see some more volume to it rather than with leaves and everything here on the ground like they are still pretty flat。

 I'm also not a really big fan of using doors as decals。

 you can see that these here look very flat as well definitely from here because these are just texture doors but I just couldn't find any good ones in thequisel library but since they are up there on the balcony which I'm planning to use in the background somewhere it's okay the problem is just with using 3D models if you want to create something like this here this is a decal but if you want to make that you actually can I think you can find all of these objects back in Esel library but you're gonna spend a whole。

lot of time creating a simple patch like that。 And then you need to wonder like is it really that visible in the back that's up to you how much time that you just want to spend onto it。

 but I also just did here you can find here as well this here is a pile of rocks and it doesn't really make much sense you can also see here at the transition between the rocks and the four isn't really that great but it's okay because again it's in the back。

 we don't see it that good definitely not when we're going to work on lighting which is for a future lesson but this is how in a nutshell I created my environment I hope that was clear it was just really boring showing you that entire process but here it is All right one last thing that like you show you as you can see I found some of these picture frames in thequisel library but unfortunately they are missing pictures or paintings or whatever you want to put in there Well we can actually go online and look for photos you can also with your camera just take new photos if you want to and let me。

Locate that。 I'm gonna go to my desktop。 I have a folder here called photos。

 and I'm just going to put them into my project folder。 So here under contents。

 let me just drag all of my photos in there like that then go back to unreal engine and it should prompt me that I have imported something And it is not doing that。

 Okay， what we then have to do is manually import them。 I guess。

 So let's go over to the ads button here on top。 say import to game。

 and I'm gonna locate my project folder photos and here just select all of my photos and hit open。

 there we go， let's put them in a folder。 It's so weird that it didn't want to sing up。

 That's the thing real。 you never know what you get。 Okay photos。 wait， here it is。

 the photos folder。 but it's empty。 Okay， I'm not sure what just happened anyways。

 that was a good tip as well。 it didn't automatically import。

 Then you're gonna have to do it automaticallyically。

 So let's put it all in there in the photos folder move there。Here we go。 Photo。

 Photo will always be seen as textures。 and we know that Unve Engine actually works with materials。

 which could exist out of multiple textures。 But that's okay。

 All that happens automatically in the background。 we could actually just straight away。

 use these textures。 And let me just show you how that works。

 I'm gonna create a new box under the geometry option here。 drag that into my scene。 There we go。

 And let's go to the options。 Let just move decal here and make that a little bit thinner。

 something like five note， always doing it wrong。 on the X axis。 There we go。

 And let's just try and make a surface that fits here into my picture frame。

 Im actually should have not made these picture frames slanted just yet。

 because now I have a lot of trouble trying to fit it in there。

 It's always better to first work straight。 have your two objects on top of each other and then start rotating them together Always better。

 Okay， let's further try and match this。😊，Surface here into my picture frame。

 I might need to move my picture frame a little more。Upplay thats。Alright， looking good。 Allright。

 my box sits in the frame。 We can now go ahead and actually add the texture to it。 And you know what。

 I have this beautiful picture of myself。 as you can see。 But let's start with something serious。

 These horses。 I'm just going drag that onto the surface。 And as you can see here。

 automatically unreal will create a material， and it's going to apply a material to it。

 if you open up that material。 you can see it did something with notes that more advanced thing that I was talking about。

 but it's all doing that automatically in the background so that it' great。

 we don't have to worry about that at all。 So there we have it some horses and we can go ahead as we know。

 we can ban that or move that to a different position。 All right。

 this is actually looking pretty good。 Now， I want to do a couple of things with that painting。

 First of all， we want to make sure that the photo itself is part of the frame。

 So we're going to attach them or link them together。

 And I also want to make sure that the decal this dirt right is not applied onto the painting itself。

 Now， in order to do。😊，That we are first going to have to transform our geometry into a shape。

 a static mesh。 I've already shown you how that's done， but let's do that one more time。

 I have my box here， my brush selected my geometry and in the options we can choose to create a static mesh and we're going to call that。

The horses。Mesh hits create mesh is going to add that into my folder。 But now since that is a mesh。

 we can now also find options in here like under decals， receive decals， yes or no。

 This is an option that we didn't when it was a geometry。

 So maybe the same thing here as well with the frame maybe not receive that dirt。 It's a nice photo。

 we want to see it and our scene there we go， good。

 Now there's is gonna be a problem when we want to attach this photo to the frame because if you noticed。

 we can't really drag that into the frame。 as there are so many layers in my project already。

 So how do we get started with that。 Well， easy， We just select the picture itself。

 And I'm going to right click， I hear on the horse's mesh。 And I'm going say attach to right here。

 and we could like search for that layer somewhere right here or we can just use the picker。

 click on that， And now we can click here on that frame， there we go and it's now part of it。😊。

If we now select that frame again， you will see that my horse's mesh is attached to it。

 So if we take the picture itself now and move that to a different spot。

 they will always be linked or attached to each other， they are now one。 All right。

 I'm going do that as well now for the other picture frames that I have right here and over there also take a photo in there。

 I definitely want to have my own face， just look at it。

 I want to have that in my scene somewhere is going be gorgeous。 All right。

 then the next lesson we're going to create a metahu。 and that is something really cool。

 something really fun to play around to it。 And after that。

 we're going to light out our interior scene。 Now the reason why we're first going to make that metahuman so that we have a person standing in that scene。

 which is going be a little bit more easier to create our interior lighting。 Allright。😊。



![](img/11323e752b98b484addd786b6ff1e9bf_1.png)

I'll see you in the next lesson。I eat coffee。