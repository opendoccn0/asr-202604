# PrismaticaDev【中英⚡虚幻引擎开发｜5-Minute Materials】 p38 P38 环境艺术必备技巧 - _WPO贴纸_ [BV1SwAPzEEHL_p38]

🎼Hello and welcome back today we're going to be looking at what I call WPO stickers today we're going to be doing something。

😡。

![](img/4b6394d9997d7ff7547c9240e76cea86_1.png)

🎼I wouldn't necessarily say it's advanced but it can have some very advanced applications let's say that I am a human being and we are painting some foliage。

😡，And as an example， let me just get。🎼You know， these sticks， we go to our foliage mode。

🎼We put the sticks in there。🤢，🎼And we want to put sticks here。🎼Wow， it looks amazing except that。

You can see that they kind of。🎼They're kind of going everywhere it's not it's not it's not beautiful now obviously for something like sticks。

 it's not you know it's not the biggest deal because sticks are sticky。

 but if we instead cover this rock in leaves，😡，🎼And you can see that again， we get these weird。

 you know， floating leaves。🤢，🎼It's all a little bit of a nightmare because that's not how leaves work in real life another example would be you know we have a rug or something or like a blanket and we to you know we want to smack it down bam。

😡，🎼And it's like， ah， well。🎼いい know？🎼This sucks the way that we're going to be solving this multitude of issues is going to be using world position offset in combination with a runtime virtual texture height map and or distance field so first let's go over the sort of theory so to start off with let's say that we have a an RVT height map。

😡，🎼which is basically just you know a texture that says how high our like our surface is and it's saying at any given XY coordinate。

 this is the Z coordinate so let's say we've got our rug and we place it down in the world and it' you know it's stiff and it's sticking out and looks terrible。

😡，🎼What we can do is we can get the height of each of these verts also called world position in our shadergraph。

🎼And we can subtract it from the you know， the RVT height， so let's say this point is at 10。😡。

🎼And our rug is you know， at this point is like at 50 units or something。

 so by subtracting this by this， we are going to be left with。😡，🎼Negative 40。

 so this 10 minus 50 is negative 40。🎼So then all we need to do is apply that negative 40 to the height of the vertex and it will essentially snap to our landscape now obviously this would mean that all of the meshes are going to be completely like like flat which you know we may not want because you know our carpet might have like little crinkles in it that are geometry based so we will go over how we you know can alleviate that problem all righty so we've got these these rocks here now obviously like you know with landscapes and stuff landscapes are sort of only。

😡。

![](img/4b6394d9997d7ff7547c9240e76cea86_3.png)

🎼Half a solution and you know you'll be supplementing your landscape with a bunch of meshes you know you might have like interiors that have stuff and whatnot so let's just print this to our height map so we're going to get well position。

🎼Here Z World heightight， save。🎼Minimise， go to this， draw to our runtime virtual texture。

🎼Which is going to be our Prisma escape landscape height if you don't know how to set up。

🎼And use a runtime virtual texture， I do have some videos about runtime virtual textures。

 all we need to know is that we are drawing this to our heightmap。🎼Now in our。😡，🎼Our rug。

 what we need to do。😮，🎼Is we are going to be snapping this bad boy to the ground so let's get our runtime virtual texture sample and we are going to sample that same one from before the Prisma landscape height then we're going to get our world height we're going to subtract the Z height of you know the verts of this mesh。

😡，🎼And then we are going to put this into a make float3 because we only want it to affect the Z position and then we go into the well position offset。

 we click save and now you can see that there are some points where，🎼You know。

 it's not high resolution enough to actually deform to it 100% so we can just create an offset into our thingo。

Until it looks， you know， just a about ride。🎼Now， one problem that we're facing。😡。

🎼Is that this mesh before we you know destroyed it with wheel position offset had some geometry to it it had some sort of some stuff going on it had it going on so in order to preserve our geometry instead of comparing against the world position of the mesh which is the Z height of every individual vertex first we are going to we're going to just compare against the pivot point which means when we select the object this is going to be like the Z height of this mesh and then we're essentially just going to be like okay well compared to this point how much do we need to move it down and that will preserve all of our you know our Z Z word geometry so if we get this we mask。

😡，🎼Component mask。🎼B， and we put that into here instead。🎼Actually。

 you know let me plug this back in first， so it's all you know squished。

 but now if we use this instead of the well position，🎼We now have all of our nice geometry back。

🎼So as you can see if I full screen。🤢，🎼As we start moving this rug around it will deform better to the geometry now obviously you know for really steep angles it's obviously not ideal we're going to get some some leakage you get the sort of gist of it now one other thing you'll need to keep in mind is。

😡，🎼Collliion is just out the window don't even bother with collision you know if you're using this technique for anything you'll also want to disable distance field shadows because as you can see here。

 the real object is up here and so you know that the distance field shadows that it is casting correlate to where the real mesh is。

 not where the WPO is one other limitation of this is that the normals are going to be incorrect。😡。

🎼Because WPO doesn't account for normals， so we go to our buffer visualization。

 we go to the world normal， you can see that even though this should be you know， really steep。😡。

🎼Here's a good example， you know， this should be pink， it is instead。🎼This color but again。

 there are ways we can sort of get around that Now this this rug is a really extreme example because you know it has to conform perfectly and it is one you know。

 big mesh。😡，🎼And it has like a， you know， a surface that we'd expect to stay intact， however。

 if we were to do something like leaves。🎼Which are， you know， they're more scattered。

 leaves are probably a better example。😡，🎼For this effect really you know。

 to u so let's go to our material， we're going to eat that on the leaves。

 we're going to go to here and go to fallen。🎼Leavs texture， we're going to do my little normal dod。

 we're going to chuck you in there。🤢，🎼Our leaves are going to be leaf colored。

🎼Maybe they'll be dead leaf colored or like autumn leaf colored。😮，🎼We chucked that on very good。

 that looks fantastic。🎼I'm pretty sure yeah that has an alpha。

🎼We're going to put that in the opacity mask。🎼We go to the。🎼Msked fella。

🎼That's the wrong leaf texture， I think it's the oak leaves。🎼え。🎼No， that's not it。🎼I am。🎼Is it you？😮。

Hey， there we go， there we go， okay， so we've got our leaves。

🎼And now we're going to apply this little trick right here。

🎼To our leaves you could turn this into a material function。

 but I cannot be bothered for the sake of this video but we can just paint leaves everywhere and you can see that we are running into an issue still with the sort of。

😊，🎼With a leaves sticking out everywhere， that's because we are doing the aligned to normal with our foliage painting。

🤢，🎼Now because we're relying on the pivot point， we don't want our mesh to tilt in any sort of way。

 it has to be a flat mesh。😡，🎼So now when we do this。🎼It would help if I could actually get。Well。

 that's a great example。Let's just do that， there we go。

🎼So now you can see with a more suitable mesh like leaves and stuff。😡。

🎼The leaves are perfectly conforming to the shape of our rock and if we go over here to some more rough terrain and stuff。

 you can see we get some nice leaf。🤢，Sticky。🎼As we might call it。

🎼Now it looks a lot better with the leaves because you know， leaves aren't one solid mesh。

 so you do kind of get artifacts of like you know， it doesn't perfectly cover the sides of steep bits。

 but that almost just makes it look more realistic。😡。

🎼Now you will just have to be careful of extreme stretching like this。😡。

🎼It's kind of unavoidable so just don't， you know， don't place the meshes there。

 you know that one's on you now let's compare to without the shader effect pretty good example because we we didn't have them aligned to the mesh so to be fair。

😡，🎼Let's go back to the foliage mode and switch on a line to normal。

 so you can see now with just you know aligning it to normal， we have leaves floating around。😡。

🎼Everywhere， you know， it almost looks more like bushes。

 which isn't what the mesh is supposed to represent and then if we go back to here and turn the effect on we have some beautiful leafs。

 leafes。😡，🎼That are conforming much better to our。🤢。

🎼Our geometry now obviously we could introduce those sticks as well now you can see that the leaves are sort of overriding the sticks。

 so one thing we could do。😡，🎼Just for a bit of fun is to add some noise to you know the height of the sticks after we've snapped them to you know the position。

 so we could just grab a noise texture， we can world align it tiling size of 1000， why not。😡。

🎼Chuck it in there， get one of the channels， multiply it by some number， you know， 10 or something。

 and then add that and maybe we'll just do that instead of this offset here。😡。

🎼And so that would just introduce some。🎼World space noise to the well position offset that's probably a bit too much There we go some beautiful。

🤢，🎼U what do you call this？Ground coverage， For ground coverage。

🎼Looks pretty solid if I does say so myself。🎼Very cool。

 very cool now another cool benefit is if we add more geometry， like， you know， for example。

 we start putting down。🎼More rocks， we don't have to like you know replace our meshes and stuff。

 we just have unlimited creativity。😡，🎼Which is always good it's always good to be as lazy as possible when it comes to anything game dev related This is all well and good but this is only for。

😡，🎼You know， things in in this direction， in the in the up and the down direction for something like。

😡，🎼What are these called again vines， we would need to rely on distance fields instead now distance fields are a bit。

😡，🎼Funker but also offer us two extra dimensions to the effect compared to this All right so here we have our huge big vines you know multi mesh again this isnt you know this is an ideal you definitely want to use smaller meshes but just for the sake of it and the example we are using the distance field nodes I do have a distance field video I've got two of them actually so go and check them out if you're not really sure you know what the hell' is going on but we can get the distance to near surface we're going to multiply this by negative one because if we are 500 units away we want to move。

😡，🎼Negative 500 units。😡，🎼Compared to the normals of the distance field。

 so this is the distance field gradient， you can normalize this。😡。

🎼But you can get some weird results， I prefer to multiply it by 100 and then clamp native one to one we will switch between these you know different blokes。

 different strokes I don't know what the fucking phrase is anyway so then we're going to multiply our gradient or multiply our you know distance field normals by the distance then we're going to get the normals and just multiply that by some number to produce an offset which we then add to the thinger so without the offset let's just set that to zero actually。

😡，🎼When we plug this into the well position offset and this is well position offset in all three you know。

 dimensions。😡，🎼You can see that it's sort of stuck inside the mesh， not ideal。

 but that's where this offset comes in handy so we can just doodle with this until bam go to like 35 looks pretty good there you go you can see that our huge vine mesh is now conforming closely to our cliff mesh as we start moving this around。

🤢，🎼You'll kind of see you know where the sweet spot is to have it placed it usually right on the mesh now let's also compare this with using normalize instead of multiply。

🎼Again， not much different so this sort of reveals to us one of the downsides of using the distance fields rather than using a you know runtime virtual texture and that is that。

🎼The distance fields or WPO that is affected by distance fields doesn't affect the shadow pass if you're using you know cascade shadow maps it might not even work with virtual shadow maps but I'm not sure you'd have to test it out yourself in the shadow pass this is casting a shadow as though no well position offset has been applied and you can see that because it's casting a shadow on itself so this is one of the reasons that using smaller meshes would be advised so let's actually just see what that looks like first we're going to get this IV here IV number two I have oriented this in a particular way so that it's placeable with the foliage tool but here it is ground slope angle we want the max to be like 90 degrees。

😡，🎼Even even more than 90 degrees so like。🎼180 even， but I think 180 breaks it。

🎼But we do want to be able to put it yet underneath stuff， so put that's to 170。

🎼And then you know it's better to do like singles with this kind of thing rather than like you know a huge batch of it because you can get it in in places that you don't really want it and then if we change the material so now we've got our distance field sticker material on it we'm going to adjust the offset。

🎼maybe to what was it before， like 35 we can probably get away with like 25 now。

 obviously you'd want to have this on as you are painting it just so you don't get any like weird artifacts。

😊，Like that。🎼Okay， so there we have it， that is our distance field mesh WPO's sticker effect。😡。

🎼You can see that all of our vines and stuff are closely sticking。🤢。

🎼To our cliff side and if we disable the effect。😡，🎼You can see what it would look like without yeah。

 you can see that you know this is sticking out， it looks really stiff。

 it's not very natural so something that we came up with on stream the other day when we were experimenting with trees and stuff。

🤢，🎼Is this little effect here where you know a tree falls over and then as the leaves pass under the you know the runtime virtual texture height map。

 they start to stick they start to do the sticking so you know obviously if this tree fell down then。

🤢，All of the leaves just get splattered。🎼Which is a really cool effect， especially you know。

 if you simulate physics on it or something， another little bonus is you can kind of just make really cheap。

😊，Like ground debris。🎼By just flipping a tree upside down。You know， it's a little bit finicky but。

🎼I thought it was kind of funny how simple it was to just get some。

🎼Gett some ripper ground coverage so the way this is achieved is by using a material function that I made which essentially does the exact same thing as our leaves in our sticks you know from earlier in the video except the difference is that we clamp the positive values to zero and we only apply our correction when it dips below below the height map so you know if this was all below here it's going put itself up。

🎼And if it is above， it's not going to do anything and it will also work with， you know。

 uneven terrain and whatnot I might do a distance field version of this。😡。

🎼Particularly for things like houses and。🎼You know， like if a tree falls on a house or， you know。

 is like against a cliff or something。🤢，🎼U you know， we'd want it to squish， but again。

 distance fluids are a little bit more finicky and they also frick up the shadows so it might not even be worth it to do it like that。

 but。Anyway， that's just something that I， I wanted to show off because。

🎼It uses this same effect so that's gonna to be for the video I hope that you learned something useful I hope this comes in handy when you're doing like you know your level design and your environment stuff make sure you like and subscribe and all that blah blah。

 blah if you do want to support monetarily you can do so through Patreon for as little as $1 per month big shout out to all of the existing patrons you guys are thumbs you guys are thumbs up。

🎼And。With that？🎼We say goodbye。Goodbye。🎼。🎼。

![](img/4b6394d9997d7ff7547c9240e76cea86_5.png)

🎼。

![](img/4b6394d9997d7ff7547c9240e76cea86_7.png)