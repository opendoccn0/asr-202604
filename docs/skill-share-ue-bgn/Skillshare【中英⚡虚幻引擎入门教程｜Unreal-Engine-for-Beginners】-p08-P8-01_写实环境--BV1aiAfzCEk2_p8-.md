# Skillshare【中英⚡虚幻引擎入门教程｜Unreal Engine for Beginners】 p08 P8 01_写实环境 [BV1aiAfzCEk2_p8]

So the problem is that the engine is starting to have a little bit of trouble。

 but that is because we've done poor optimization。 So that's something that we're going to work on right now。

 Here's a landscape that we created prior。 And as you can see things are still running okay but that's because of the beast computer。

 However I do that once I'm going to add more stuff in here that it's going get really troublesome for my little PC over there。

 So let's work on the optimization。 Now， the first thing that I'm going do is actually start creating a camera。

 We haven't done that before， because I actually want to see like which things can I remove from this scene。

 And I'm going to make a shot from here， for example， maybe do like a little bit of travel like that。

 Well， then all of the grass here behind me doesn't make any sense。

 So to get a better understanding of what we actually need in our scene。

 we're going to create that camera。 And there are two ways of doing that。

 I'm going show you both the ways Of course， one of them is going be a better way to do it。😊。

The first one is to go back to that ads menu here on top and from there go over to cinemainetic and right to here we can find the Sini camera actor。

 We are always going to work with the Sini camera actor as we are planning to make animations render goes out or to use it in a virtual production environment So let's drag this one here into the scene there we go and I haven't enabled my widget so I'm just gonna press geo my keyboard and there you can see the camera now let me just bring it up a little bit there we go so here we get a view of what the camera is seeing now and already you can see that my computer is having a little bit more trouble as I place that camera in there which is probably because the second viewport that we get here if we select by the way something else like these rocks that viewport is gone but if we then select the camera back we can again see that viewport and here on the bottom we can actually pin the preview of that So by doing that we can now select a rock and it can actually like move it up and down now while seeing how it looks through the eye of the camera So there is one way of creating a camera guys we can go ahead。

roteate this to get a different viewer something we are used to these controls by now。

 but it's still a little tedious to work in such a way。

 So I'm just gonna to delete that camera like that。

 And what I'm gonna do here is actually just use my normal view the way that we've been working here the entire time to creative framing that I like。

 So for example， something like this perhaps and from this view we're going to create a camera。

 And so what I can do now is go here up to this menu all the way the left these three lines click on that on the bottom here you should find create camera here and we're gonna create a s camera a and I clicking on that right now it will create a new camera from where I was standing right there So that is a much more convenient way of creating that virtual camera。

 It's the same camera by the way guys All right so now we have a better understanding of what can be removed。

 So let's do that。 I'm going go over to my landscape to my foliage mode right here and I'm going take the race or the remove tool and。

😊，Select here all of my foages that I have loaded in Like even if you want to remove certain plants。

 you also have to select them that way and real knows like which plants do you want to remove because maybe you only want to take out all of these flowers in here but keep the grass。

 Well then you can make sure to only select the flowers and deselect all of the rest and then use the remove tool to remove those we can now take the erase tool and I actually talking about the wrong one。

 we don't use the remove tool， but the erase tool， of course。

 and we can go ahead and like kind of remove all of these plants here in the back making it a bit more optimized as we don't see them we don't use them anyway ways。

 make sure to definitely get everything like everything here on this mountain。

 None of this is being used and that is just giving poor performance to the computer definitely when we're going to add more stuff in later on。

 also see some weird patches right here。 I don't even know what these are。

 probably when I was trying to explain what these tools do。 All right， looking much better guys。

 I mean， it looks the same， but maybe remove these here as well。 it looks the same。

 but the performance will definitely be better。 All right there are a couple more things that I want to do if I go back here to my select modeat and look at my camera here we can see that we get these weird lines here in the back。

 that is where my grass stops and that is again not really looking so good。

 So what I want to do here is also make the grass kind of like thin out。

 so we get more of a gradient from the grass and everything over to nothing。

 So let's go back to the foliage modeat right here。

 and I'm going to increase here the erase density and as I do that I actually have to make multiple stroke in order to remove an entire patch of grass it will see that if I do this now like still lot these plants will still stay there because if my eraser tool not working that well anymore。

 but that is good this way we can create more of a gradient So we can play around with that density and kind of like try to。

😊，The edge out of there。 So that is already starting to look a little bit better。

 You definitely want to make sure to not see these lines right here from where your brush is actually ending。

 So we'll try to remove that here as well。Decrease that density again。

And really work on those edges right here。Try to remove them。

 but this is starting to look a whole lot much better guys。

 I don't care too much about this line right here as you probably don't see it。

 But if we go back to our normal mo， select that camera。

We should not really see that heart edgech anymore here in the back as we can see。

 So that is a different way to optimize your scene， not only for better performance。

 but also just for better and more realistic looks。

 when I can highly re is if you're creating one of these landscapes is to just work with a reference photo。

 go on Google or maybe just walk in a forest yourself or in a park take some photos。

 bring that with you to unreal。 just try to recreate that scene and really look at the details like where is the grass。

 like where are the flowers， where are the rocks and everything， Try to recreate that。

 It's a really good practice。 Now I think that we can all agree about the surface or the material of the landscape。

 not really looking so good。 It looks like a cheap video game。

 And that's also the reason why we will never just use one material onto a landscape and just go with that。

 You always want to use either foliage or3 d models to create your landscape。

 The only reason why we have a material applied to this is so that we can see。😊。

Something underneath the grass。 Now， very often， we're going to work with a technique called stacking。

 And basically， what we're going to do is just kind of make a landscape out of 3D models。

 Let me just show you guys how that is done。 We already downloaded a bunch of 3D assets from the megacans library prior。

 And we've got a bunch of rocks here。 let me just use some of those have I already use this。

 I'm not even sure I'm just gonna drag that into my scene。 There we go。

 So basically what we can do now is kind of like start stacking these。

 So I will move them into a certain place。 There we go。Rotate them， perhaps make them bigger。

And definitely when you're stacking objects like this。

 it might be a good idea to disable the grit for rotation and the scale and everything so that you get more finer control over these objects。

There we go。 Looking good。 I might want to take like a different kind of boulder now。

 Let's take this one。Rotate that and put it in the back， also perhaps scale it up。

This is again a very good practice to get used to the controls of placing objects and everything。

 But as you can see what I'm doing here is really like stacking all of these objects， these meshes。

 and I'm not really leaving much place left for the material texture of the landscape to come true。

 which is exactly what it wants。 If we're gonna take a look now through the camera。

 You can see that this is starting to look really good。

 And what I want to do here is actually plays a whole lot more of these rocks here on the site to really cover up this ugly mountain perhaps So let's go further with that。

 we can make a duplication of any of these rocks as well by holding down the altski on your keyboard you can see here that we made a duplication。

 So let me just move that into a different spot and like weve see with the trees as well if you want to make sure that you don't see repetition in your scene。

 always kind of like rotate your objects like this like the back of these rocks is something completely new So you can definitely work with that。

 and also a good idea to make different scalings that also makes them look very different from each other。

😊，And you don't have to be afraid that they overlap like this。 Just always look through your camera。

 your virtual camera and see that it still looks natural and that weird like a rock sticking out of a different rock。

 But usually with all of these details。 you're never gonna know it as that。 Okay。

 what else do we have here。 I see that we have another boulder right there。

 we drag that into the scene as well。 make that big。

 usually like big boulders or big rocks go in the back。All right， let's take something else again。

 perhaps dispatch right here， alt drag to make a duplication。Rotate that。Perhaps scale it up。

There we go。 And you can definitely stick them into the floor as you can see。

 like this rock still works really well with the grass around it。

 even though that its surface is actually inside of the ground。

 So definitely don't be afraid to do that or to like leave out certain patches here as you can see the floor of that object here coming through the landscape。

 All right， let's have a look here through the camera。 See how that looks。

 let me in that view again so they can see what I'm actually doing。

 Maybe this rock here is a little bit too prominent。 So let's move that a little bit back。😊。

Like this， This is looking good。 There we go。 And you know what this decal here that we created prior。

 I'm just gonna delete that because it's not making much sense anymore。

 but you get the idea of decals。 We're gonna work with these more。

 once we're going to create an indoor scene when it's going to make much more sense。 Allright。

 maybe one last thing here in the back。 I want to have like a bigger boulder here。

 I could download something new。 But for the sake of this course。 Let me just reuse one of these。

 Perhaps this big rock over here。 Let me just make a copy of that。😊，To the back。

 mature or even where the back is。There it is， we see it here in the viewport。And you scaled it up。

 that's the big rock in the back， look at it。Maybe like bring that a little bit more to the back to really create some depth in there。

 there we go。 This is starting to look really good guys。

 We are getting a nice landscape with some rocks in there that we've stacked and also the composition。

 it's starting to look really good。 So maybe from a top view or something it's not going make much sense or it looks really weird。

 but from the view of our camera， it actually does， which we can see here through the viewport。

 it's looking really good。 And if we select that camera。

 we can see how it travel looks like if we are doing this or something you can see that we get this nice parallax with these rocks in the scene looks really good。

 The one last thing that I can show you guys is when we're going to go back to our foliage mode right here let me just uncheck or unpin the view of the camera and we're going to paint new foliage again。

 So I'm going to take here my paint brush。 maybe make that brush a little bit smaller and what we can actually do now is also paint onto these rocks。

 So let me just add some flowers or grass or whatever I'm doing here。😊。

Onto the rock and you can see here that they are now applied to it。

 So we're not only limited to the landscape itself。

 we can also draw them on top of models and this could be particularly very handy if we're going to make a closeup of a tree or something you can see here where the tree actually aligns with the landscape it doesn't really look good So we might want to add a few grass patches or something in there For that I'm going to make my brush really thin like that and it's kind of like draw around it。

Draw around the tree like that。 And this way， the tree kind of like blends in way better into the scene。

 Now unfortunately， we cannot really paint foliage on a vertical space。

 but we can like really paint them well around a tree like that。

 we could if you really want to like add a piece of grass here on a more horizontal piece like here。

 we could paint them on a branch or something。 like that could work。 I mean。

 there's also foliage of leaves that way you can kind like paint your own leaves to a tree that is up to you。

 But just know that you could add foliage to 3 models as long as they are on top of them and not on the site。

 And this is a technique that you guys can practice。

 And that's also something I want you to do now before you're going to hop into the next lesson。

 And that is to start stacking all of these different objects that you download it off from thequisel library。

 See if you can create an interesting landscape without actually showing the surface underneath。

 know some art works have been made without even creating a landscape。

 but just by stacking 3d models on top of。😊，It's a very easy way to add a lot of detail onto your surface。

 as you can see right here here we can see much more things going on as we look right here。

 And that's of course， because all of these rocks and everything， these trees。

 they are made with real photos。 And that is why these graphics look so realistic。

 All And that is in a nutshell how you could optimize both your computer by just removing stuff that isn't in your camera frame。

 but also to optimize your scene to make it look more realistic。

 perhaps think about adding these rocks or trees all the way in the background and your scene。

 maybe your mountain is looking too squared。 you want to take the etch off from that。

 So go ahead and practice that now， create a nice little environment and once you're done。

 once you feel comfortable about the look of your scene then come back for the next lesson when you're going to talk about both processing and actually do things like color grading a little bit giving it a specific look we're going to create God race。

 which everyone is excited about。 So I'll see you guys in the next lesson。😊。

