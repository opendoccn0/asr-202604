# Skillshare【中英⚡虚幻引擎入门教程｜Unreal Engine for Beginners】 p25 P25 01_电影渲染 [BV1aiAfzCEk2_p25]

Rendering。The last step of the engine and the last step。

Of your creative process and this final lesson， we're going to export our creation into an actual movie so that we can share it with friends or upload to the web going over to my content browser。

 we have a few sequences right here is the folder where we have the life animation sequence and my animation。

 Maybe I should have named them better。 But anyways these are the two level sequences that we created previously in this class The first one was my animation。

 And when I double click on that。 you'll actually see that we can't really play this back anymore。

 and most of these layers are now in red。 That is because we have the wrong level open。

 these work created， I think in lesson 18。 So if you go back to content browser go to levels where I have all the different levels in here and they are numbered by each lesson。

 So when you download to this project， you can also easily open up each level specifically to the lesson。

 Anyways， I'm going to open up lesson 18 right here。 Do click on that There we go。

 let's go back to sequences and open up。😊。

![](img/52ba4b5a3b09b393d01f3345c84c0180_1.png)

animation and now you will see that everything is working so we can enable here the viewport for the camera cuts and play back the animation that we created previously。

 So even though you can have multiple timelines or multiple sequences they are always bound to a certain world or to a certain level when you create a new level and a new sequence that is built within that level you have to make sure to always open up that level So now we have this beautiful animation right here as well as the other life animation and we also we did that real life recording with the green screen studio over there。

 we want to render those out， export them as an actual video how do we do that Well there are two ways of doing that first we go back to the sequencer And from here we can actually find a button on top that says render this movie to a video Now when you're doing that make sure to first click here on these three dots open that menu and make sure to choose movie render a queue Now I believe that in the future。

 they are going to remove the movie scene capture because。😊。



![](img/52ba4b5a3b09b393d01f3345c84c0180_3.png)

Don't actually use that。 It's a very quick way of rendering something。

 but we can't really get the good quality out of that option。

 So make sure that movie render queue is enabled right here and then you can click on that icon or a second way is also by going up to the menu on top window go to cinematics and there you also have the movie render queue right here if you open it up through here you actually have an empty render queue but if you open that window up through this button right here then it will add this sequence automatically into the queue already if you want to add more level sequences in here you can click on the render button on top and then you can select the sequences that you would like to add to the queue such as the life animation。

 let's also add that one and also this one here， the scene one take one level sequence which was created with the take recorder from the previous lesson All right so we've got three sequences in the movie render queue so that means that we can actually render three different videos out from this very important like I said before every sequence here is linked to a different level of course。

It's not always the case， but the way that I worked it is that way because I created a new level for every new lesson for you to easily follow better so for my life any nation I know that we actually worked in lesson 19。

And then for the scene1， take one capture that was for the last lesson。

 So that's going to be less than 23 down here。 So that' is going be very important that you set the map correctly All right so now it's going to ask us for the settings。

 Of course， just like any other program where we can render out from it's going to ask us like what format do you want。

 What's the resolution。 The frame rate and all those kind of stuff。 Well。

 from that we're gonna have to click here on unsafeed confi， So just click on that。

 which is going to open up a new window and from here we can set the settings。

 first of all comes the export format。 It's currently by default set to JPac。

 which we can change by going up to the menu on top。

 click on settings and add any kind of settings in there that we would like to change or add And there are mostly two different kind of settings that I would look at one is either the Apple progress and the other is the ER sequence Now normally you should always take that Er sequence。

 Er is a raw photo format。 So that means。Wing to render it out as a photo sequence。

 just like if you render to a P and G sequence。 you get the highest possible quality plus the big benefit of exporting to a photo sequence is that whenever your render crashes let's say frame 55 you can restart to render starting from frame 55 and you don't need to render those frames before that's definitely going be very useful if you have to render four hours or even for days Apple Proress is a great alternative。

 but keep in mind that if your render crashes， you need to re your entire movie because you are exporting it as a single movie file iPhone times take a pros format if I know that my export will just take around like five minutes or 10 minutes or something for example I will just take that the Apple Pros right here so that means that I can either disable the Jp sequence I can enable that as well so that we have double exports that's up to you or we can also just delete that export setting that's the same as disabling it right moving on so we have set the format that is good within the Apple。

Proress， we have some more options such as the Kodak。 for example。

 if4 to2 is enough for you then you can just pick that。 Next up。

 we're going to add a very important setting to our confi right here。

 go back to the plus settings button on top and this time we're going to add the antialliaing option to it。

 antialliasing is going to give us a couple of options。 First of all。

 we can overwrite the default antialliasing So check that box and from there we can choose a different method。

 this year on the bottom are all kind of like real time antialliasing methods and those are great for playing games。

 But when you are going to render out your movie you don't need to have that realtime capability。

 I mean you can go grab a coffee while you are rendering。

 So that's the reason why we're going to set that to none and define a temporal sample count of ourselves。

 For instance， 64 sample count this is what's used the most if you rendering is taking way too long you can change that to something like 32 which is still pretty good。

For steak of this lesson I will also just put it at 32 All right so that is antialliasing a very important setting。

 but then we have one more super important setting， which can be found down here。

 although in the bottom we have the used camera cut for warm up and before I'm going to explain this is let me first expand the advanced options and talk about the render warmup count But default its set to 32 we can increase that or even bring that all the way down to0。

 which I would not recommend you can just leave that at 32 Basically what that means is that the engine will render the first 32 frames。

 but don't actually export that And why is that important Well there are so many things going on inside the engine such as lumen。

 which need some time to make sure that everything looks right if you export your remove you without a warm up you might see flickering going on on your scene or even your camera position might be completely off somewhere That's the crazy thing about Un engine and that's why it kind of needs this warm up。

 So that it' good that we have that set right here But then there is one more important setting let me just make a little bit more space here。

We have different camera cuts here in our sequence。 Now， with every camera cuts。

 that same problem would occur again。 If we cut here from the balcony camera over to the stairs camera。

 we might see a sudden flicker for a couple of frames。

 for your lighting is going to act very weird or even your camera position might be through the floor or something。

 That's something you never know what unreal。 but luckily， the option is there。

 And we just have to enable to use camera cuts for warm up。

 So now it's going to prerender every single camera cuts here for 32 frames。 Allright。

 And those were the most important settings。 Now let's go to the last thing here， outputput。

 which is going to be pretty selfexplanatory。 We can set a resolution。 For instance。

 Let's go for a 4K resolution。😊，There we go。 We can choose where we would like to export that。

 Let me just choose my desktop。 There we go。 Finally。

 we can give it a name or just going to take the sequence name。

 Let's just leave it at that that's fine for me。 we can set a custom frame rate if we want to we can enable that right here set something else like I like 30 frames per seconds。

 Perhaps you want to have some handle bars that is all up to you。

 But finally something pretty important here and that is used custom playback range。

 If this is disabled， it will just rendered out to the entire sequence。 if you have that enabled。

 you can actually set a starting frame count， for example。

 we want to start at frame 55 because maybe your exporting was crashed at that point so you can continue from frame 55 But for now I'm just going to disable that option and just rendered out the entire sequences。

 Allright everything is looking good。 the last thing that I'm want to do is go up here to the top right and say save preset。

 I'm gonna click here and save as preset that's going to be a preset file。

 I'm just going call it like Prore。😊。

![](img/52ba4b5a3b09b393d01f3345c84c0180_5.png)

![](img/52ba4b5a3b09b393d01f3345c84c0180_6.png)

。Grendering。Hit safe。And then hit except here on the bottom。

 And you'll see here that that preset has been added to my first level sequence。

 And so we can also set the same preset for the otherer sequences。 So this one and this one as well。

 All right and that is all there is to it。 we can now hit the render local button to render on your own computer and not use a network or something that's where the remote setting is for。

 click on that and you'll start to see a preview。 if everything went right。

 this is the hard part of the engine。 we have to keep an eye on it。

 it won't crash it won't turn red that we don't see smoke。 then as gonna be important。

 but you'll see here now a preview。 This will always be a low quality preview that you see here So there's anything looking weird。

 don't worry too much wait until the end and just see how your final export looks right here on the bottom left you can see the progress。

 So we are at 2% of the first level sequence。 And here you can see the subsample that 32 antiallia thing that we've said So for every frame is going to。



![](img/52ba4b5a3b09b393d01f3345c84c0180_8.png)

![](img/52ba4b5a3b09b393d01f3345c84c0180_9.png)

Make 32 calculations to get good anti aliasing and to get an overall view of at which frame count that we are currently at。

 So that's it。 Now just wait it out and drink a coffee or something。 Where's my muck right here。

 it's empty。 So let me just grab a new coffee。 It's always dangerous outside of the engine。

 So make sure to put on your helmet。

![](img/52ba4b5a3b09b393d01f3345c84c0180_11.png)