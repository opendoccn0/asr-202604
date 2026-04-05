# Skillshare【中英⚡虚幻引擎入门教程｜Unreal Engine for Beginners】 p07 P7 01_导入3D模型 [BV1aiAfzCEk2_p7]

Yeah， I know。 But I have to demonstrate all of this。 I'm sorry。 Oh， I have to hang up。

 My student is back。 Yeah， call you later， bye。That was my boss。 Apparently。

 we've been stressing out the engine， but so far， everything is still running good。

 The engine is going smooth。 so I don't worry about anything。 All right。

 let's have a look at 3D models inside Unreal engine。 So as seen in the previous lesson。

 we're gonna go back to the ads menu here and click on aquixel content to open up Quixel bridge。

 And from here， we can find all bunch of 3D assets if we go here to the menu on the left。

 So there are a whole bunch of categories that we can choose from for our example， the landscape。

 we are going to click here on nature and look what that has to offer to us。

 Now here's the thing Unreal engine is not a 3D modeling software。

 we use dedicated programs like cinema 4D blender， Maya， etc for that。

 the only official options that we have is to create a cube and a sphere as we've seen But we don't really use that unless it's for a wall or something。

 So 3D models we either create them in a dedicated program。

 we download them from the Internet or we download them from the。3 quicks a library。

 So let's look here for some interesting rocks that we could make our landscape a little bit more interesting with。

 Maybe this here looks really good。 I'm gonna click on it。 And here on the right side。

 we're going choose something else for the quality。 Now instead of high quality。

 And I'm sorry that this here is a bit buggged。 we can see Tundra what comes from the related collections。

 which is on top of my menu。 But here on the bottom， we can see。 And we're going to select that。

 Now is something that we can only use and unreal Engine5。

 It's one of those biggest new features in the new version。

 Nite is basically the highest quality that you can possibly get。

 And it's going to change its quality， depending on how far away you are from the model。

 I'll show you guys that in a moment how that works。 So for now， just think about it。

 you always choose naite quality。 if that is available， of course。

 not all models have that available， It needs to be specifically built for Unreal Engine 5。

 Allright hit downloads And let's look for some more rocks。 And I think that。😊。

Once you have selected naite， it will be selected by default as well for the next models。

 So we don't have to worry about it anymore。 and we can actually just click here on the quick download button on top。

 So let's download this one as well。 perhaps this rock looks really cool to clicking the download button This one too and one last thing here。

 this little patch of rocks Here we go， Allright， what else do we have under nature。

 maybe something else than rocks。 I see some trees here Now the trees is something different we are not going find that back in the quick light just yet。

 maybe it's coming to it for now， there's a different way to look for trees and bring them into a engine。

 but I'm gonna to show you guys that as well later in this lesson For now let's download some like like branches or something to the more interesting scene。

 Perhaps this here download that。😊，Here is a small branch as well。 It's down that too。

 I don't like these half capped trees or half trees。 So'll not download those。

 but I do like branches。 So I'm gonna go download this one as well。

 and that should be enough Now going back here to the menu， we have 3D assets。

 which we are in right now， but you also have 3D plans。

 which we've seen in the previous lesson the foliage and then we've got surfaces。

 Now I won't download any surfaces。 but basically these are materials。

 We've already seen how you can work with materials。

 you just drag them to an object or you assign them in the detail panel if it is for a landscape。

 The starter content pack already has a bunch of things。

 but of course here you have a lot more materials and also much more higher quality materials。

 Now details， you can kind of see them as solo textures you don't really need to apply them to a certain model or something you can just let your texture float and be cast it onto a different models。

 And I'll definitely show you guys how that specifically works。 Let me just get something here。

For example， under vegetation， let me get a detail of some leaves or something。 These are。

 by the way，2D flat objects。 These are nu 3D。 So right here， we've got a bunch of leaves。

 Let me just download that。 Now you can check out the progress of you're download if you go here to the top and click on the download button。

 which gives you the queue of everything and I see that everything has already been downloaded。

 Now it's not that's not true。 There are two more elements here。

 the tundra mustsy boulder and a tundra rock formation are boat still downloading。

 So wait for those to complete。 Now once that is done， we can start importing them into our project。

 So let's go over now to the local folder here on left。

 click on local and from here now we can see the collection of everything that has been downloaded onto our computer。

 Now at a certain point， you will have a lot of 3 in here and then you can use the filter option here on top to look more specifically for certain objects or D models that you w to look for。

 But let's import these now into the project。 just go to Hoover them here you can see the export。😊。

Nite option。 so just click on that to add it to the project。

 I'll do the same thing for this formation。 Also this branch right here。

 We've got this branch as well。 Weve got this dechi right here。

 just add that to got some more branches。 All right， there we go。 Everything should be imported。

 We can now close the bridge and we should see all of these downloads back here in the megacans folder weve got them nicely sorted by 3D assets。

 plans and decs。 So let's start with a 3D assets just open up that folder and we can see a bunch of more folders each representing a model that I've downloaded。

 So let's open up the first one that and you'll see that it always comes with a bunch of different files。

 It's never one3D model。 I'm just going to make this screen or panel a little bit bigger on the bottom here you can see what kind of object that it is So this year is a material instance Then we've got the static mesh we've got3 textures。

 So the way that this is built is that we have our mesh which is the model itself。

 Then we get three texture。

![](img/cb8d0bc05be743d81cc7025a384b70b7_1.png)

Right here and those three textures are being mixed together in a material to create the correct look for the texture。

 actually。 And so this material right here is being applied onto the 3D model。

 So let me just show that to you guys。 I'm going to drag in this that tree into my scene。

 It's going to load everything as I do so。 like the first time you're using a model。

 it will always kind of load pretty slow。 but once it has been done。

 you can much more easily duplicate and import new models， of course， there it is。

 it has been imported and maybe at this point， I might want to decrease the quality a little bit because my beast of a computer is eventually starting to get a little bit of trouble。

 So let me just put this to hire something of a quality setting。

 All right So here is my branch and in the meantime。

 you can see that these thumbnails have also been loaded here are the three textures， by the way。

 you can see that it consists out of a normal texture。

 a normal map and a U map combining these three together creates that material。

 So if I select my branch right。😊，We can see more of it in the details panel。

 you can see here under materials that that material。 this one right here has been applied to it。

 So that is just to understand how these things are built。

 All right so we've got to branch right here。 it's kind like sticking out right now let me just put that flat。

 I'm going to press the arche onomic keyboard to turn that around and to like lay that flat on the ground like in the grass。

 This is actually looking really good we have some more models like here we have this dry kind of thing let's drag that into the scene as well。

 maybe this one is a bit too small So let's increase the size of that and justs going to move this to a different spot there we go。

 We have seen this guys with the chairs like we know how this all works。

 we can just kind of place it wherever we want So let me just look for a one of these rocks right here。

 they always look very good we can just drag them into the scene There we go and position them perhaps somewhere right here rotate them around and just kind like look for a nice spot that kind of make sense。

This is how you kind like want to build out your scene as you put in more objects like these start to look more realistic as you can see right here Now what's up with that naanite guys。

 which I talked about before well we can actually go up here to the menu instead of lit right here we're gonna choose something different all the way on the bottom you can see nanoite visualization and we're gonna to pick out triangles from here this will show all the objects that are nanoite compatible or have that nanoite feature in them if it doesn't have that like the landscape itself you won't see anything it's just black but you can see here how these rocks have all of these triangles and that is kind of like the quality setting of that rock and you can see that the further go away from that rock that these triangles here start to change they get bigger so the further that I get away the more the quality decreases but that's a good thing because after all we're gonna need to work with performance as well I mean we want to have the best quality possible but unfortunately our computers gonna run that that。

Why Un engine needs to do something in terms of performance that we can run smooth or workm and Un engine and that night is a solution。

 It features a high quality asset when you're up close and still a high quality asset from far away although it has been decreasing in quality but we don't notice that it adaptively change this set that the naked diet still recognizes it as a high quality assets。

 All right， let's disable that right and set it back to lifts right the next thing that you guide are the dec。

 so also we have those in a megacans folder decals right here， the leaves and like I said。

 decals are not 3 d models they are just materials actually they are texture that we can project onto other elements so let me just drag it the material itself into the scene there we go and here we have the leaves so we can just kind of like bring it up a little higher to get a better sense of what's going on and we can take the rotation now of that object to rotate that around and that will change its projection as you can see here on the floor。



![](img/cb8d0bc05be743d81cc7025a384b70b7_3.png)

What it's actually doing so we can just kind like rotate that and look for a nice spot that makes sense to cast these leaves on and it will cast its leaves or whatever onto everything on its paths。

 as you can see right here。 Now if the decals are too big， like the leaves in this example。

 we can go into the options right here。 So in the outliner with the leaves selected into the details panel。

 you should find an option here that says decal size and from here we can change its size。

 So let's bring that down like this it looks more natural like leaves and you might need to rotate that object the bit to get the projection right。

 we can see this arrow right here， which stands for that projection。

 So you want to point that down like this there we go， the box itself here around that decal。

 It's not really touching the ground。 So I want to bring that down until it touches the ground and everything else in its path And now you can see that we are getting these leaves。

 sometimes that makes sense like on the ground， it does make sense。

 but here on this like branch it doesn't really make。

Sense that a leaf is kind of like wrapped around it beautifully。

 So what you want to do is then just select that piece of wood right here。

 and we're going to go back to the details panel And instead of scrolling to all of these options right here。

 I'm just going to look for decal。And you should find an option here。 It says receives decals。

 which is set enabled， but we can disable that。 And now it won't receive the decal projection。

 So definitely try and play around with that and see if these decals can bring more life more dynamic into your scenes。

 so that is in a nutshell the megacans quick select dirty but what if you saw something online line some 3D model or a friend of yours made one and said。

 hey can you use that an unreal engine。 Well， of course， yes， we can also do that。

 But there are a few limitations and a few problems that will occur。

 So let me show that to you as well。 I'm gonna go back to my desktop because right here。

 I'm gonna model of a guitar And I'm just going to drag that into my content folder as we've seen before into assets or we also have the hypmap in So I'm just drag the guitar in there and go back to Unal engine and it should prompt me again like hey。

 do you want to import that and let's say say import I's gonna give you a bunch of options like how do you want to import this model9 out of 10。

You just hit import all to import models in there and chances are that you will see some errors as you import some models。

 Oftentimes you can just ignore them。 sometimes it do make sense。

 That's the thing when downloading models off from the internet。

 you never know how optimized they are and specifically how well they are made for Un engine because that is the problem that we're going to run right now。

 let me just go over to my assets folder in which I should find my guitar right here。

 I'm going to drag into my scene And as you can see。

 it doesn't really have a material that is because the material was not baked into the model and that is a problem that you're going to find a lot when just downloading something off from the internet usually textures are given with the model in a separate folder。

 you have your model and you have your textures。 but if you're going to import them into Un engine。

 It's not going to recognize those textures because it needss a material。

 So you're going have to create your own material with those textures which is something more advanced So this is not a solution。

 I'm going delete a guitar。How can we get assets or 3D models off from the Internet for Unal engine Well。

 super easy。 You just look for 3D models that are made for unrealal engine and there's actually a specific place where you can find those let's open up the epic game launcher and from here we can go over to the marketplace This right here is a marketplace with a bunch of projects。

3D assets， blueprints， anything that you can imagine created by people like you and me and we can just go ahead and put them on the marketplace and sell them。

 most downloads in here are paid。 but you also have a bunch of free and every month you also get a bunch of free projects that used to be paid There we go。

 a bike that we can just download and import into unrealal engine and is going to work straight away with the right materials and everything that is a beautiful thing when you're looking for a model specifically for unreal Now before we're going to buy anything guys you do have to check here the supported engine versionins Most assets and。

Moels are built for unreal Engine 4 since5 is still an early access。 However。

 I found out that let's say8 out of 10， anything you buy or download for Un Engine 4 also works an unreal 5。

 So that's definitely a good thing。 And whenever something is free。 you can always just try it out。

 So let's just try that this bicycle let's hit download now and see if it works in unreal 5。

 Okay Ive purchased it。 No let's add it to a project。

 I click on here and it's going to say like hey I didn't found any compatible projects。

 because it's going to look for an unreal  project。

 Well we can just say here on top show all project and then click on our unreal 5 project。

 It's gonna say like hey， that doesn't work。 It's an unreal 5 project。

 Well then you just say okay it's an unreal  project。 but actually it's an unreal 5 project。

 So tricking and then do something there。😊。

![](img/cb8d0bc05be743d81cc7025a384b70b7_5.png)

Allright， let's add this to the project。 click this button and it's going to download and import into your project automatically。

 All right， it's back to Unreal Engine and we should find a folder now bicycle and every project is of course made up differently because these are just made by people like you and me。

 but usually they are organized pretty well and we should find a folder here called meshes。

 these are the 3D models and unreal we talk about meshes。

 to look click on that we should find our bike right in here since this bike has a bunch of animations and such we get some more meshes。

 but we'll just take the standard bike mesh for now and just drag that into the scene and you will see that we get nice materials here on the bike we got the tire there the metal and everything all the colors。

 the textures are in place because it's been made for unreal engine Now I probably don't have the rights to use this bike into my course so I will actually delete it now。



![](img/cb8d0bc05be743d81cc7025a384b70b7_7.png)

Unfortunately， I can't give that with you， but you get the ID guys。 just go through the marketplace。

 see if you can find something interesting and just use that in your project when you're going to delete。

 by the way， entire folder or certain assets from Unre Engine is's gonna say like hey。

 these items will also be deleted from your hard drive。

 So be careful with deleting stuff from your projects。

 All right let's hit for delete because I actually have used a bike in in my project。

 So it's just going to flip it out of there。 I'm gonna go back to the marketplace and this time here go to browse on top and we're gonna go over to mega scans which comes from that library which we were looking into all the downloads from megacans are free。

 you can see that here on the bottom right which is really cool And here you can see this project with trees。

 the megacans trees， it's unfortunately not inside the quick little bridge yet。

 but I think it will come in there anytime soon for now we have to download it through the marketplace。

 but that is no problem we can find it here as well。😊。



![](img/cb8d0bc05be743d81cc7025a384b70b7_9.png)

We just hit here on free and we're gonna run into the same problem when we're gonna say at2 project It's not gonna find our project so we'll just say show all click our Unre 5 project and select version like I know like 4。

27 which is the latest version from four hit at to project which will now all download and be import it into my project they're added to the project so let's go back to unrealal engine and somewhere right here black elder under geometry this time we should find back somewhere simple wind right here here we can find all the trees and we can just drag them into our scene some very realistic trees let's do that and the textures have been loaded there is our tree this actually looks really good in the background so let me just move that back somewhere right here and if we hold down the alt key we can make duplicateplications of that tree perhaps rotate that a little bit like so so that it is not looking exactly the same just go a little bit closer here on that tree there we。



![](img/cb8d0bc05be743d81cc7025a384b70b7_11.png)

We could make like this row of trees or something， and if we're going to take a look from here。

 it actually looks really good。Like a real landscape with trees and everything really awesome guys。

 And by the fold that already has some winds going on right here。

 But there's something really cool that we can do with these trees。 if we actually select them。

 we can go here into the material options。 And as we have a bunch of materials like the actual tree itself。

 then the leaves， the branches and everything。 And if we select leaves for example。

 just double click on that to open up its material。 And like we've seen with the foliage。

 the plans we had wind options in there。 like we also have here， some more advanced winds options。

 But we also have the seasons options。 So we could enable winter from here。

 And if we do that has to load in some new textures。 But as we do that。

 you can see here that this tree lost its leaves because it's now winter How cool is that guys。

 And if we disable that again， the leaves come back as this spring or summer or something。

 So we have a bunch of options in there as well， definitely have a look around them there。

 But this is how you can add。😊，Bre to your scene and just kind of like make your landscape a bit more realistic。

 a bit more vibrant， a bit more alive。 Now it's time to take it to the next level and actually start to create a landscape that looks really good and really realistic。

 It's gonna be important how you place your elements in everything。 But that is for the next lesson。

 Thanks for watching。😊。