# PrismaticaDev【中英⚡虚幻引擎开发｜5-Minute Materials】 p20 P20 地形自动悬崖 [BV1SwAPzEEHL_p20]

🎼Com here。过来。🎼Hello and welcome back to fivemin Mater Land editionition。

 the show where we demystify every node in the Unreal Engine material graph to do with landscapes Today we're talking about how to set up an auto material based on the slope of your landscape in the various methods that we'll be using today we will be using the heightlerp function we will be using the vertex normal worldspace node we will be using the pixel normal worldspace node and also the linear interpolate node so if at any point you want to know what these nodes actually doing you can check out my fivemin materials videos which will pop up in this corner so with that being said let's jump straight into it here we have our landscape from the previous video and you can see these hills they just look a bit。

😊，🎼Well they just don't look right aside from the fact that they're blue。

 let's go into our landscape material and have a little poke around so my first method of doing this is using the vertex normalmal weld space and the pixelormal weld space。

🎼We then put an ad node after each of these。🎼And also a multiply node after these as well。

 and then what we do is we get some parameters we then saturate each of these so after we make sure our hardness values default are set out one。

🎼We add these together and then we subtract one Now the reason we do that is because these have a maximum value of one each so when we add them together they have a maximum value of two and by subtracting one we bring it down into the range of the lu so then what we do with this is out of here we go linear interpolate。

🎼And we can interpolate between the grass and a dirt color or a rock color or whatever your textures are for your grass and your cliff。

🎼And we plug that into the grass layer and then put that into the base color so you might want to rename this to。

🎼Grass slash cliff or something for now I'm just going to call mine grass but it might be worth denoting that this is an automate for you know your artists or for yourself so we have a look at this it's pretty underwhelming at first but if we've created a material instance of our landscape material and assign that to the landscape we can now edit these parameters in real time so I'm going to just doodle with this for a couple of minutes until I get it sitting how I want it to。

🎼So with values of 1。5 negative 0。28 and negative 0。75， we end up with。

🎼A blend that looks like this now is pretty good and depending on the style of your game this might be more than enough。

 but one thing that you might notice is that the normals haven't changed because we haven't done a normal work so if we were to go into our landscape and just quick and dirty。

🎼Lurp between our rock texture and our grass texture using the same calculation that we've just made above。

🎼And we put that into our grass layer everything's going to explode it's going to say no I'm not happy it's not even going to throw an error for some reason。

 but the reason this is going poorly is because we're using the pixel normalmal world space node in a calculation to do with generating normal maps so you can imagine the pixel normal world space is using the normal map in its calculation then it's feeding that into here changing the normal and it just makes this feedback loop where everything just explodes so what we're going to do instead is just grab a node off of the vertex normal calculation and use that instead and you can see we've got our rock texture and our grass texture with a bit of blending now obviously I would want to readjust this so that it's happier and you know we could roll with this but this is where this method can be a tiny bit underwhelming it works really well with color changes。

🎼But not so well with normal changes an alternative method that we can use is to use a heightLp function so if I was to get the inbuilt heightLp material function you can see it's got a lot of dude ads on it it's got a lot of extra shit going on but you know we don't want that so I've just stripped out what we need from it and so if your material has a height map in it usually a height map would be stored in the alpha of the base colour for me it's stored in the blue channel of my normal maps because I don't use base color so I'm just gonna grab this out。

🎼We're going to slap it into here。🤢，🎼The transition phase is going to be our vertex slope calculation。

🎼And in the contrast， I'm just going to set this to 10 for now。

🎼And then this would go into the lurp here。🎼And also into the normal lup so at this point we're not even using the pixelixel normalmal worldl Space section at all。

 so if we go ahead and hit save，🎼Then you'll see that we get this nice kind of。

🎼Transition between the rock and the grass based on the height of this texture。

 and now if we lower the hardness of the slope，🎼And maybe we'll put the。🎼Being back up a bit。

🎼Then you can see we start to get this really nice transition， very clean。

 so this might be a lot more suitable for your project。🎼And we can go one step further。

 albeit with a bit more performance cost and instead of putting this straight into ourers。

 we can put the output of this into the ad that we had before。

🎼and then subtract one and then saturate that and that goes into there but not the normal Lrp obviously because we're using the pixelixormal world space node so combining both those two methods we can get some results like this where you know it transitions based on you know the grass is normal as well and does the height Lp here so now if we go to our landscape edit tool we go to sculpt and we just start sculpting some stuff you can see that。

🎼You know， wherever there is a slope， there will be cliff and you know， we can do it down this way。

🎼And that's looking pretty fantastic， so now you have full creative freedom to just。😊。

🎼Paint whatever you want and this will take care of most of it and it will look。

🎼Quite nice Now one thing that we've neglected is our grass inputs where we've painted our grass layer。

 there is grass which is great but it's also on these slopes which is not ideal whatsoever so the solution to this problem and I'm just going to move our grass up here nearer to our calculations is to simply multiply。

🎼The output of our vertex slope calculation To。🎼By this sample。🎼So we've put that in there。

🎼And wait for it。🎼Now， if your grass doesn't fully disappear from your cliffs like this。

 what you might want to do？🎼Is basically grab a copy of this。

🎼And chuck it up here and let's call this our grass slope exclusion offset and our grass slope exclusion。

Hardness。🎼And then we're gonna put that into the multiply of this grass sample terrain texture sample node and then all we have to do is play around in our instance with these two values until the grass is doing what we want it to do so let's go a tiny bit further here tiny bit back there we go that looks pretty good to me we're not getting any grass on our cliff at all so those two values are five for the hardness and negative 0。

8 for the offset as a side note if you do want to learn how to make your grass get shorter as it gets towards you know a specific landscape layer or a slope here or if you want to stop your grass clipping through you know rocks and foliage on your landscape I have a tutorial here that you can look at but aside from that that concludes our video for the day so what did we learn we learned two methods of creating automate all of the methods that we looked at today are relatively cheap especially if you choose not to use the pixel normal in the calculations at all we're lurping between two colors and also。

🎼to normal maps we're using a height texture and we also learned how to exclude grass from the slope of our landscape so if you found this video educational or entertaining make sure that you give it a like and make sure you subscribe to the channel to stay up to date with all the videos that are to come especially regarding landscapes and as a little aside we just added a $1 tier to our Patreon so if you would like to say thank you for all the content that is being produced。

🎼Then that is the perfect way to do so and we would really greatly appreciate it as always if you need any clarification on any of these tutorials or just unrealal Engine in general。

 make sure you join the Prismatic discord in the description we have an 100% answer rate even if they are you know I don't know or it's impossible and so with that。

😊，We say goodbye。Goodbye。

![](img/92a14709b27d68046cc2215bb00fcce2_1.png)