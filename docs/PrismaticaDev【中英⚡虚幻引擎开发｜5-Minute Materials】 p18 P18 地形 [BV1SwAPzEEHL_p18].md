# PrismaticaDev【中英⚡虚幻引擎开发｜5-Minute Materials】 p18 P18 地形 [BV1SwAPzEEHL_p18]

🎼Hello and welcome back to5 minute Materials， The show where we demystify every node in the Or ledger material graph today。

😊，🎼We're going to be looking at landscapes What we're going to do to create a landscape is go modes landscape。

😊，🎼And if there isn't currently a landscape in your level。

 it will give you this pop up menu thingo where you can choose how big you want your landscape to be。

 what you want a resolution to be for this example。

 we're just going to be leaving it at default settings and we're going to hit create。🎼Okay。

 we now have a landscape， you know， good for us， so going back up to select mode rather than landscape mode。

🎼We can see that this landscape needs a landscape material down here so what we're going to do we're going to create a new material just a regular material doesn't have to be anything special we're going to call this landscape。

🎼and we're going to assign this to our landscape， even though you we haven't done anything with it yet。



![](img/629a9d268056de1612ca4f4d1a0aba5e_1.png)

🎼Welcome to the material graph you should be very familiar with this so far Now a landscape material is no different to a regular material except it can make use of the landscape layer blend note which is incredibly powerful and the other thing is that it can sample landscape layers with this layer blend。

🎼Over on the left hand side， we're going to click new layerer， we're going to click three new layers。

🎼We're going to expand these out。🎼We're going to call the first one grass。

And we're going to call the second one。🎼Dirt。We're going to call the next one sand。🎼Right，Make sense。

🎼We're going to duplicate this as well。And we're just going to get three colors。

🎼Rather than textures for now， so let's put this into our base colour layer and click saveve。🎼Okay。

 so our landscape is still pitch black if we go back into landscape mode。

 a really annoying kind of bug in the current version of the engine。

 your landscape layers won't actually appear up here until you， I believe reload the map。

🎼And then we're going to go back and then if we go to landscape， yep， paint mode。

 we've got all of our layers down here， yipee。

![](img/629a9d268056de1612ca4f4d1a0aba5e_3.png)

🎼So first thing we need to do is create layer info these are going to be weight blended layers and just click OK。

 it'll make a folder for you。

![](img/629a9d268056de1612ca4f4d1a0aba5e_5.png)

White blended， okay， white blended， okay？

![](img/629a9d268056de1612ca4f4d1a0aba5e_7.png)

🎼So you can see we've now got green。🎼If we were to click on our dirt layer and start painting it。

🎼We now have brown and if we get our sand layer we've got yellow so this is the very basis of what a landscape material is it's a material that you can paint stuff on and the performance benefit of using a landscape material is that the instructions for these individual material layers are only being run on chunks that actually use that。

🎼Layer so imagine you've got a really， really expensive， you know。

 automatic puddle water interaction layer in your landscape。

🎼You'd only want that to be running on the particular chunks that you've actually painted that down in so that's why this is super super powerful because you don't have to run unnecessary instructions on something that's just purely grass over here so next thing we're going do and here's what I prepared earlier we're going to topdown project some normal maps onto our layers and so we've got our normal maps we've got them synced up to their appropriate layer and we're gonna plug that into the normal we hit save then if we have a look we've got our sand normal map here we've got our grass normal map here and we've got our dirt normal map here pretty cool。

 pretty cool so now it's time for us to talk about the blend types over here These can be super important depending on what kind of landscape material you're creating the default is weight blend which we do you find for most things there's also one called alpha blend and there's also one called height blend now。

🎼Hight blend and weight blend are relatively the same and what weight blending is is no matter what you've painted here。

 the sum of all of these layers influence will always equal one right in the middle of these three layers right here each one has an influence of 0。

33 whereas here it is like 50% dirt 50% sand and over here it is 50% dirt 50% grass so with weight painting the combined alpha always ends up being one So if I was to paint dirt you know 100% in the middle here and then I went to eraser。

😡，🎼We would get some funky stuff going on here because the landscape doesn't know that there was sand underneath the dirt。

 it didn't know if it was sand or grass or whatever so if we were to go into our landscape again and add one more thing and we're just going to call this one blue stuff because I've got no idea。

🎼What to call it？🎼And we set it to Alpha blend， and we' give it a funky normal map like some rock or something。

 go back to our landscape material and we're going to give it a nonweight blended layer。

🎼We hit OK and so this blue stuff layer has its own unique independent。

🎼Alpha mask so if I was to subtract this everything underneath it is completely unaltered it knows exactly what's underneath it so for example let's imagine this is snow or something and I wanted to paint it you know here but then when our player comes and walks through the snow and uncovers the ground underneath we want it to still have the data underneath here so this is a way that you could do that and actually cover that in one of my tutorials on landscape deformation interaction right here so that is what Al blend can do now the other option that we have is height blending so if we were to get our sand layer and turn it into a height blend。

🎼AndSa with this one， you can see it's got an extra little node here and what this is asking for is a black and white texture。

🎼That corresponds with the， you know like the height map of the sand。

 so if we go to our sand texture here。🎼And I have this setup so that the blue channel。

🎼iss a height map and we were to get the blue channel put it in there get the blue channel put it in there so when I hit save we should see a difference you can see right now it's like a smooth smooth transition from sand into grass but if we hit save。

🎼It's like a height blended version of that it takes the height mapap texture into account in the blend so using heighte blend can be a really good way of getting extra detail into your transitions something I get asked like a lot is how can I you know paint paths or something on my landscape you know if I was trying to paint something this thin you can see that there's always a little gaps in it and it's never going to be like smooth looking and you know it can end up looking really。

🎼Sort of square I guess so that's where height blending can come in clutch because if we look at this in wire frame mode you can see we don't actually have that much data to play with these are like pretty big triangles and we can only paint the vertices on the landscape so by using the height blend we can kind of。

🎼Take that information and interpolate between using another texture。

 which ends up looking a lot nicer。🎼Now that you know the basics of how to set up a landscape and a landscape material and you know how to use a layer blend。

 you know the benefits of using a layer blend you know what a weight blend and alpha blend and heighte blend is you are ready to tackle the rest of my landscape tutorial tutorials tutorials next time we're going to be looking at how to set up an automatic blending between textures and values depending on the slope of the landscape so you can see as I paint a hill here it will automatically turn into a cliff and it blends quite nicely then we'll also be looking at how to place grass procedurally on particular landscape layers so you can see on my grass layer I've got grass but on my forest undergrowth layer I've got all of this foresty debris and some rocks and some little saplings so even though this was a super basic video I hope that you still learn something and I hope you're looking forward to the rest of the landscape videos so if you did enjoy this make sure you hit。

🎼And if you want to stay up to date with the upcoming videos make sure you hit that subscribe button make sure you ring that little bell icon so you can get notified as soon as I upload a video if you need any help with landscapes or materials or just unrealal Engine in general feel free to join our discord it's very active full of very helpful people and if you love what we do here on the channel together make sure you check out our Patreon below so with that。

I say goodbye。Goodbye。

![](img/629a9d268056de1612ca4f4d1a0aba5e_9.png)

![](img/629a9d268056de1612ca4f4d1a0aba5e_10.png)